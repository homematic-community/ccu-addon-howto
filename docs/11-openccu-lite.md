# 11 openccu-lite

[openccu-lite](https://github.com/openccu-lite/openccu-lite) is a Homematic CCU firmware built
from OpenCCU **without ReGaHSS**. It keeps the radio stack (`rfd`, `hs485d`, `HMIPServer`) and
replaces init scripts and busybox services with **systemd**. A Go service,
[`occulited`](https://github.com/openccu-lite/occulited), handles device names, rooms and
functions, logins, system administration and addon management. There is no built-in WebUI. The
user picks a frontend (Homematic Manager, Node-RED via RedMatic, …) and installs it as an addon.

This chapter describes openccu-lite as an addon platform: what is the same as on OpenCCU, what
is different, and what is gone. [12](12-porting-to-openccu-lite.md) turns this into a porting
checklist. [templates/PORTING-PROMPT.md](../templates/PORTING-PROMPT.md) is the same checklist
as a prompt for a coding agent.

**Status: December 2026, openccu-lite `2.0.2`** (the current release; `2.1.0-dev.2` is the newest
pre-release, [releases](https://github.com/openccu-lite/openccu-lite/releases)). The chapter was
first read from the code and the documents of `1.0.0-dev.28`, the first public release, and
checked on test systems (x86_64 OVA, Raspberry Pi 4); since then it follows the code and the
documents up to `2.1.0-dev.2`. What landed after `1.0.0-dev.28` names its version ("since
`1.0.0-dev.29`", "from `2.0.0`"; a feature that came with a pre-release of a version is named by
that version). The list at the end names what may still change.

**The references this chapter summarises** (normative where they say so):

| Document | What it defines |
| --- | --- |
| [occulited `docs/manifest-format.md`](https://github.com/openccu-lite/occulited/blob/master/docs/manifest-format.md) and [`manifest.schema.json`](https://github.com/openccu-lite/occulited/blob/master/docs/manifest.schema.json) | the addon manifest `openccu-lite.json` |
| [occulited `docs/catalog-format.md`](https://github.com/openccu-lite/occulited/blob/master/docs/catalog-format.md) | the addon catalogue |
| [occulited `docs/meta-api.md`](https://github.com/openccu-lite/occulited/blob/master/docs/meta-api.md) and [`meta-format.md`](https://github.com/openccu-lite/occulited/blob/master/docs/meta-format.md) | the metadata API: names, rooms, functions |
| [occulited `docs/system-api.md`](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md) | the system and auth APIs, lite-rpc, the addon CGIs, the embedding contract |
| [openccu-lite `docs/addons.md`](https://github.com/openccu-lite/openccu-lite/blob/main/docs/addons.md) | addons on the system: the ReGa and architecture checks, confinement, the start/stop wrapper |
| [openccu-lite `docs/porting-from-rega.md`](https://github.com/openccu-lite/openccu-lite/blob/main/docs/porting-from-rega.md) | the mapping from ReGa to the metadata API, and what has no replacement |

## Platform at a glance

| | OpenCCU | openccu-lite |
| --- | --- | --- |
| Architectures (`uname -m`) | armv7l, aarch64, x86_64 | **aarch64** (rpi3- and rpi4-class images) and **x86_64** (OVA). Both also run 32-bit binaries of their own family through `/lib32` (multilib) |
| Init | busybox init, `/etc/init.d/S*` | systemd, journald, udevd |
| ReGaHSS, HM-Script, system variables, programs | yes | **no** |
| WebUI (`/webui`, `/config/*.cgi`, `/api/homematic.cgi`) | yes | **no**. The shell at `/` is occulited's admin UI |
| Addon package format | `.tar.gz` + `update_script` | **unchanged**, plus an optional manifest `openccu-lite.json` at the root of the tarball |
| rc.d script | run by `run-parts` | run inside a **generated unit** `addon-<id>.service` |
| Addon runs as | root | its **own user** `addon-<id>` by default (confined) |
| Logs | `/var/log/messages` | **journal only**; no `/var/log/messages`, no syslogd |
| Tcl | 8.6 | 8.6, with tcllib and `package require HomeMatic` |
| `tclrega.so` | real ReGa client | a **shim** that answers the session check and nothing else |
| Node.js, Python | no | no. Ship your own runtime |
| monit, `checkAddonUpdates.sh`, `updateAddonConfig.tcl` | yes | no |
| Firewall | `firewall.conf` via `libfirewall.tcl`, default `MOST_OPEN` | occulited's own rule list, default policy **DROP** on a fresh system; `libfirewall` is not in the image. Addon ports are switches the user opens |
| Radio interfaces | 2001/2000/2010 via lighttpd, plus the daemons' own ports | **loopback only**: `rfd` 127.0.0.1:32001, `hs485d` :32000, `HMIPServer` :32010. The daemons run as their own users (`rfd`, `hs485d`, `hmipserver`). Classic RPC from the LAN is an opt-in; lite-rpc (`/api/rpc/v1`) is the API way |

**Detection: one rule.** A system is openccu-lite when **`/VERSION` has a `LITE=` line, or
`/usr/bin/occulited` is an executable file**. The same rule in every language:

```sh
grep -q '^LITE=' /VERSION 2>/dev/null || [ -x /usr/bin/occulited ]      # sh
```
```tcl
[regexp -line {^LITE=} $version] || [file exists /usr/bin/occulited]   ;# Tcl (templates/lib/session.tcl)
```
```js
/^LITE=/m.test(fs.readFileSync('/VERSION', 'utf8')) || fs.existsSync('/usr/bin/occulited')   // JS
```

`/VERSION` keeps OpenCCU's `VERSION`, `PRODUCT` and `PLATFORM` lines; the image build appends
`VARIANT=lite` and `LITE=<version>` (`1.0.0-dev.30`, say). **`VARIANT=lite` is written too, but it
is not the marker to test.** A CCU3 and OpenCCU have neither the `LITE=` line nor `occulited`.
RedMatic, hm2mqtt.js, ccu-addon-mosquitto and Homematic Manager all use this rule. A CGI can also
look for `SERVER_SOFTWARE=occulited` in its environment. For the metadata API use the version
probe described below, not `/VERSION`.

**A program that asks the API instead of the file** (`GET /api/meta/v1/version`, below) follows
one more rule: **a detection that times out is retried on a schedule and never settles on
"CCU". Only a 404 or an HTML answer means a CCU.** With the early start the web server may not
be up yet when your addon probes, and a system under load answers late.

**Switching.** `/usr/local` survives an update from OpenCCU to openccu-lite and back. Addons
installed on OpenCCU therefore come along. On the first boot after a switch, occulited:

- **disables addons that use ReGa.** It has a built-in list (CUxD, XML-API, Programmdrucker,
  E-Mail, Sonos, HM-Script runners) and scans the addon's own files for idioms such as
  `dom.GetObject`, `dom.CreateObject`, `:8181/`, `rega.exe`, `hmscript`, `ivtype`. An addon is
  exempt when it is in the catalogue, when its manifest does not say `requires.rega: true`, or
  when it carries the marker file `openccu-lite.ok`;
- **disables addons whose binaries cannot run here.** It reads the ELF header of every file in
  the addon directory and its www directory, `node_modules` included. Nothing exempts from this
  check.

In both cases "disabled" means the rc.d script loses its executable bit. The user can turn the
addon back on. An addon disabled for its binaries and known to the catalogue gets a *Reinstall
from the catalogue* button.

**While an addon is disabled, its `info` is not run**: the script has no executable bit. The
Addons page shows the name and the version from the stored manifest; without one, the version
from the first line of a `VERSION` file in the addon's directory
([07](07-updates-and-releases.md)) and the name from `hm_addons.cfg`. An addon with neither
shows its id. A disabled addon can be uninstalled all the same
([below](#installation-and-the-generated-unit)).

**Every executable in `rc.d/` comes along as an addon**, a user's own script included, one with
no addon directory and no `hm_addons.cfg` entry. It gets a unit and is started as root. Scripts
written for the CCU3's kernel and BusyBox mostly fail here. The Addons page marks such an entry
*came from the CCU*, shows the failed unit's last log line and offers *Remove the rc.d entry*.
So give your addon its own directory and an `hm_addons.cfg` entry, and it is not taken for a
bare script.

**Remnants are removed once.** At the first start after a switch the system removes, and logs:

- the configuration directory `/usr/local/etc/config/addons/<id>` of an addon that is gone: no
  rc.d entry, no `/usr/local/addons/<id>`, and no rc.d script that names the directory;
- the ReGa's `homematic.regadom.err`, and an empty `eQ-3-Backup/`.

So **name the rc.d entry, the addon directory and the configuration directory alike.** An addon
whose configuration directory carries another name must name that directory in its rc.d
script, or it looks orphaned while the addon is installed.

**A backup of a CCU3 or OpenCCU is imported, not restored** (from `1.2.1`). The user picks on
the Backup page what to take from it, and the addons are one group of the import.

- **What comes with an addon `<id>`** (an rc.d entry of that name in the backup):
  `/usr/local/addons/<id>/`, the rc.d entry (a file, or a link into that directory),
  the web entry `etc/config/addons/www/<id>` (a tree, or a link into the addon's directory),
  the configuration directory `etc/config/addons/<id>/` and the `hm_addons.cfg` entry. Regular
  files, directories and symbolic links only; everything arrives as root's, without setuid
  bits.
- **What does not come:** whatever the addon keeps elsewhere: files directly in
  `/usr/local/etc/config`, a data directory `/usr/local/<id>`, crontab lines, a monit file. So
  keep settings in the addon's own directory or its configuration directory
  ([06](06-system-integration.md)).
- An addon that is already installed on the system is left alone. The backup's copy is not
  merged into it.
- The two checks above decide whether the addon starts, and an addon that was disabled on the
  old system stays disabled. A `.nobackup` program directory gives settings without the
  program: the unit is skipped and the Addons page offers the reinstall, as after a restore
  ([below](#logs-backups-firewall-updates)).
- An imported addon runs as root, like one that was there before a switch, until the user
  confines it.

## Installation and the generated unit

Upload, catalogue install and catalogue update all end in the same place: OpenCCU's
`/bin/install_addon`, which runs your `update_script HM-RASPBERRYMATIC` as root, exactly as in
[02](02-package-and-install.md) (exit 0 / 10 / 13 / 101–106).
`update_script` runs as root in a transient scope, never confined. The install's output is in
the journal as `addon-install`.

**A failing `update_script`'s last lines are shown** (from `2.0.0`). The CCU3 and OpenCCU discard
the script's output. openccu-lite keeps it, and when the script exits with anything but 0 or 10,
its last 20 lines (stdout and stderr, each cut at 400 characters) appear under the exit code on
the Addons page and on the command line. So a script that refuses something **says why before
it exits**; `logger` the same line for the classic firmwares. A script that succeeds stays
silent to the user.

**A package for another architecture is refused before any of its code runs** (from `2.0.0`).
The system reads the archive: when it holds ELF programs (executables; libraries and Node.js
native modules do not count) and none of them is for this system or for the 32-bit machine of
its family (aarch64 also runs armv7l, x86_64 also runs i386), the install ends with *This
package of <id> is for aarch64; this system is x86_64. Take the package for x86_64: <file>.
Nothing was installed.* The file name comes from the manifest's `release` pattern and
`version`, so a manifest with both gets the exact name. A package of scripts passes, and so
does one that carries programs for every architecture. Keep your own architecture check in
`update_script` ([02](02-package-and-install.md)) for the classic firmwares; here the system's
check comes first.

**Before** `update_script` runs, occulited reads `openccu-lite.json` from the root of the archive
(below). **After** it returns, occulited applies the manifest to the addon whose rc.d entry the
install created or changed, then:

1. puts its start/stop wrapper in front of the rc.d script again and regenerates the units;
2. if `update_script` started your daemon, stops it and starts it again **inside**
   `addon-<id>.service`, so the unit tracks it;
3. gives the addon's directories back to the addon user if the addon is confined.

**`/bin/install_addon` hands the install to the system.** Called on the command line with the
archive at `/usr/local/tmp/new_addon.tar.gz`, as on a CCU, or by an addon's own updater, it
passes the archive to the same install an upload on the Addons page takes: the manifest, the
policy, the wrapper, the unit stopped and started by systemd. It prints that install's output
and exits with the installer's code. An update script's own `rc.d/<id> start` therefore no
longer leaves the addon running as the caller, outside its unit. A path argument is ignored:
without the archive at that place the answer is exit 101. While another install runs, it
installs nothing and exits 1. Unlike the CCU3 firmware's, this installer removes its unpacked
copy under `/usr/local/tmp` on every exit, a failed one included.

**Exit codes.** The convention of [02](02-package-and-install.md) stands: 10 on a fresh
install, 0 on an update.

- **Exit 10 on a fresh install** does not delay anything (from `2.0.0`): the system starts the
  new addon in its unit right away, and the install dialog says that it was started without
  the reboot the installer asked for.
- **Exit 10 on an update** means what it says: an addon that ran before is not started again,
  and the page asks the user for the reboot. Return 0 on an update.
- **An addon for openccu-lite only** exits 0 in both cases. An addon with no service exits 0
  too: there is nothing a reboot would start.

A systemd generator writes one unit per executable `/usr/local/etc/config/rc.d/<id>` (busybox
`run-parts` name rules, nothing in safe mode):

```ini
[Unit]
After=network.target lighttpd.service occulited.service occu-addons.service occu-usb-storage.target <needs>
PartOf=addons.target
Before=addons.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecCondition=+/usr/libexec/occu/lite-addon-payload <id>     # images after 1.0.0-dev.30, see Backups
ExecStart=/bin/sh -c '. /etc/profile; exec /usr/local/etc/config/rc.d/<id> start'
ExecStop=/bin/sh -c '. /etc/profile; exec /usr/local/etc/config/rc.d/<id> stop'
KillMode=control-group
TimeoutStartSec=300
TimeoutStopSec=120
OOMScoreAdjust=100
UMask=0002
SyslogIdentifier=addon-<id>
```

Your rc.d script therefore keeps its contract from [03](03-rc-script.md):

- `start` puts the daemon in the background and returns;
- `stop` stops the daemon;
- the cgroup catches whatever was left behind.

**A daemon that ends is restarted** (since `1.0.0-dev.30`) when the manifest declares
`runtime.daemon: true`. systemd cannot do it for a oneshot unit, so occulited watches it: when the
unit is still *active* but no process is left in it, occulited restarts the unit (your `stop`,
then your `start`) after 2 s, doubling up to 5 minutes, and starts from 2 s again once the daemon
has run for two minutes. Three such restarts within 15 minutes are a *crash-loop* warning on the
Status page. A unit the user stopped, or one whose `start` failed, is left alone. An addon without
the declaration is not restarted; it only gets the *Exited* warning. For your script this means:

- `stop` must succeed on a daemon that is already gone;
- a `start` that cannot work (a bad configuration) should fail with a non-zero exit, not start a
  daemon that dies a second later: a failed start is the unit's *failed* state, which names the
  cause, while a dying daemon is restarted until the backoff reaches five minutes.

**A daemon that hangs is restarted too** (from `2.1.0-dev.0`) when the manifest asks for
systemd's watchdog: `"runtime": {"daemon": true, "watchdog_seconds": 30}`. The value is 10 to
600 seconds and needs `daemon: true`. The system then adds `WatchdogSec=30s`,
`NotifyAccess=all`, `Restart=on-watchdog` and `RestartSec=2s` to the addon's unit, confined or
root alike; the confinement stays as it is.

- **The ping.** Your daemon sends the datagram `WATCHDOG=1` to the Unix socket named in
  `$NOTIFY_SOCKET` every `WATCHDOG_USEC / 2` microseconds. Send it from the main loop, so that
  a loop that is stuck stops the pings.
- **The timeout.** When no ping arrives for the interval, systemd kills the unit's processes
  with `SIGABRT` and starts the unit again two seconds later. Your `stop` is not called for
  that kill; your `start` is. A Go program prints its goroutines into the journal on
  `SIGABRT`, which shows where it hung.
- **How the socket reaches your daemon.** The unit is a oneshot: `start` puts the daemon in the
  background and returns, so the daemon is never the unit's main process. That is why the unit
  says `NotifyAccess=all`: it accepts pings from every process of the addon's own unit, and
  from nobody else. systemd hands `NOTIFY_SOCKET`, `WATCHDOG_USEC` and `WATCHDOG_PID` to the
  rc.d script, through the system's wrapper as well, and the daemon inherits them.

Three rules follow:

- **Do not clear the environment** between `start` and the daemon: no `env -i`, no `su -`, no
  `start-stop-daemon` option that resets it. Do not start the daemon outside the unit.
- **Ignore `WATCHDOG_PID`.** It names the rc.d script's shell, not your daemon. Library helpers
  that compare it with their own pid (`sd_watchdog_enabled()`, go-systemd's
  `SdWatchdogEnabled(false)`) report the watchdog as off. Read `WATCHDOG_USEC` yourself, or
  send `WATCHDOG=1` whenever `NOTIFY_SOCKET` is set.
- **Ping from the first seconds on.** The watchdog runs from the moment `start` returns.

A ping in Go:

```go
c, err := net.Dial("unixgram", os.Getenv("NOTIFY_SOCKET"))   // a leading "@": replace it with a NUL byte
if err == nil {
    c.Write([]byte("WATCHDOG=1"))
    c.Close()
}
```

A daemon that is a shell script uses `systemd-notify --pid=$$ WATCHDOG=1`: `--pid` names the
long-lived script, so systemd can tell which unit the short-lived `systemd-notify` belonged to.

A daemon that dies is still restarted by the supervisor described above, within seconds; the
watchdog is for the one that is alive and stuck. An addon whose `start` may decide to run
nothing must not ask for the watchdog: an empty unit is then started again every interval. The
CCU3 and OpenCCU ignore the key, and so does openccu-lite before `2.1.0-dev.0`.

**When a unit starts** follows the manifest's `runtime` block:

- undeclared: after `rfd` and `HMIPServer`, whose RPC answers once their units are active;
- `needs: []`: right after the network, the web server and occulited (a broker, a web page);
- `needs: ["rfd"]` and the like: after exactly those interface processes;
- `start: "early"`: not ordered on the interface processes at all. Declare it only when the
  addon retries within seconds and logs no errors while it waits. The user can switch the
  early start off, globally and per addon.

**`needs` orders, it does not pull in** (since `1.0.0-dev.42`). An addon's unit has no `Wants=`
on the interface units: its start or restart never starts `rfd`, `HMIPServer` or `hs485d`. The
system's radio stack starts the ones this system runs, and an interface the system does not
run is not waited for. So cope with whichever interfaces exist, as on a CCU: `rfd` alone,
`rfd` and `HMIPServer`, or `HMIPServer` alone.

Units are not ordered against each other; addons start side by side.

**The user can give an addon a start delay** (Addons page, *Addon start*, up to 600 seconds).
At boot such an addon waits for its interface units, then the delay, then its `start` runs,
so that not every client initialises `HMIPServer` in the same second. Nothing is declared
for it. What it means for you:

- with a delay, an addon never starts early, even when it declares `start: "early"`;
- `start` runs later than on a CCU, and a confined addon's `init` runs after the wait too;
- the unit's `TimeoutStartSec` is 300 s plus the delay;
- the delay applies at boot only. A later start or restart does not wait.

**What the early start asks of an addon in practice**, as Homematic Manager, hm2mqtt.js and
RedMatic do it:

- retry the interface `init` after 1, 2, 4 and 8 s, then every 15 s;
- log a refused connection before the interface was ever subscribed as info, not as a warning;
  a refusal after it had been subscribed, and every other error, stays a warning;
- do not decide "am I on a CCU" by a listening interface port: before `rfd` runs there is none.
  `/etc/config/InterfacesList.xml` is there from the first second;
- an interface probe must go on probing the interfaces it did not find at the first try;
- replace a BIN-RPC client whose socket is gone before the next attempt instead of waiting for its
  own reconnect timer;
- a callback for an init id you have not registered yet (the interface process re-announcing the
  previous run's subscription) is normal, not a warning.

To test the wait without a reboot: `systemctl stop rfd hmipserver; systemctl restart
addon-<id>` starts your addon while the interface processes are down (nothing pulls them up
since `1.0.0-dev.42`; on older images add `--job-mode=ignore-requirements`). Then start them
again.

**`init`** of a root addon runs at boot as root, before the radio daemons, as on a CCU. For a
confined addon it runs **inside its unit, as the addon user, right before `start`** (an
`ExecStartPre` after the ownership step below), with the unit's sandbox: only the addon's own
directories and what the manifest declares are writable. The boot pass skips a confined addon's
`init`. An addon without an `init` case is fine: that step's exit status is ignored. The boot
pass runs the rc.d entries only, never a `<id>.script` file directly.

**Start the daemon in `start`, never in `init`.** `init` prepares: directories, generated
configuration, nothing that keeps running. Some CCU addons start their daemon in `init` and
answer `start` with a hint such as *use init to start*. On openccu-lite that goes wrong either
way:

- **Root addon:** the boot pass runs `init` as root in its own unit, `occu-init-addons.service`,
  so the daemon lives there and not in `addon-<id>.service`. The addon's unit runs `start`, finds
  nothing to do and stays `active (exited)` with no process. `systemctl stop addon-<id>` does not
  stop the daemon, a restart from the settings page starts a second one, and the unit's journal
  has nothing of it. The Services page names such a process *outside its unit*, and its
  *Restart* moves it into the unit: a repair by hand, not a way to run.
- **Confined addon:** `init` runs as the unit's `ExecStartPre`, so the daemon is already running
  when `ExecStart` begins. systemd logs *Found left-over process … in control group while
  starting unit* at every start.

- **A script that starts the daemon in `init` and in `start` alike** (`init|start)` with a
  check for a running daemon) has the confined addon's problem: the unit starts the daemon in
  the `init` step, systemd logs the left-over process, and `start` then reports *already
  running*, at every start.

On openccu-lite `init` must not start the daemon at all. Inside the unit it only prepares.

A script that must keep the CCU behaviour can branch on whether it runs inside its unit, for
example `grep -q "addon-<id>.service" /proc/self/cgroup`, and start the daemon in `start` there.
Nothing in openccu-lite changes how `init` runs to make up for a daemon started in it.

**Do not ship a systemd unit.** A `.service` file or drop-in inside your addon directory is
ignored, and the journal says so. The addon user owns that directory, so a unit file there
would let the addon grant itself root. What the daemon needs goes into the manifest (below).

**Start/stop buttons keep working.** occulited moves your script to `rc.d/<id>.script` and puts a
wrapper in its place as `rc.d/<id>`:

- `start`, `stop` and `restart` called from outside the unit, for example from your settings
  CGI, become `systemctl <action> addon-<id>.service`;
- when the caller is the addon user, the wrapper sends a request to occulited with the addon's
  control token (`/run/occulite/addon-tokens/<id>`) instead;
- every other command passes through unchanged. For a confined addon, `info` (every listing:
  the menu, the Addons page, the update check) and `uninstall` run as the addon user, with
  `HOME=/usr/local/addons/<id>` and the firmware `PATH`. The unit is stopped before `uninstall`.
  Afterwards the system removes, as root, what the script could not: the rc.d entry, the
  `www/<id>` link, the `hm_addons.cfg` entry, its copy of your lighttpd fragment, and your
  standard directories once the script emptied them. A directory with anything left in it stays,
  so an addon that keeps its configuration for a reinstall keeps it. An `rm` of those entries in
  your script fails quietly as the addon user; that is expected.

  Since `1.0.0-dev.37` the system also removes **every `addon-policy/<id>.*` file**: the policy,
  its systemd drop-in, the start order, the early start and the stored manifest. A reinstall
  therefore starts clean from the package's manifest - mode, ports, `needs`, `start` - and
  inherits nothing from the version before; at every start occulited sweeps the policy files of
  ids that have no rc.d entry any more. **The addon's uid is kept:** every uid handed to an addon
  is recorded in `/usr/local/etc/config/addon-uids.json`, which the uninstall leaves alone, so a
  reinstall under the same id runs as its old uid (the files it left on the userfs stay its own)
  and no other addon is ever given that uid. The API's answer to an uninstall
  (`POST /api/system/v1/addons/<id>/uninstall`) is `{ok, output, system_removed}`: `output` is your
  script's output unchanged, refused `rm` lines included, `system_removed` the list of what the
  system removed after it, in order. The journal has the same: `journalctl -t addon-install`
  shows your script's lines, then that list - for a confined addon with the note that the
  script ran as `addon-<id>` - then how the run ended.

  **What a confined `uninstall` should leave alone.** As the addon user it cannot read
  `hm_addons.cfg` (a Tcl `update_addon` or `updateAddonConfig.tcl` call prints *permission
  denied*), and its `rm` of the rc.d entry, the `www` link and `/usr/local/addons/<id>` itself
  is refused. The system does all of that after the script. So on openccu-lite skip the
  `hm_addons.cfg` call and those removals, and **empty the addon directory instead of removing
  it**: `rm -rf "${ADDON_DIR:?}"/* "$ADDON_DIR"/.[!.]*`. Homematic Manager's rc.d script does
  it this way.

  **What survives an uninstall is in force again after a reinstall.** The configuration
  directory stays unless your script empties it. A state that must not outlive the addon (a
  switch that opens something, a pairing, a stored credential) is removed by `uninstall`, and
  again by `update_script` on a fresh install.

  **A disabled addon can be uninstalled** (from `1.2.1`). The system sets the executable bit
  for the run and calls `rc.d/<id> uninstall` as for any addon. **When that script fails or
  cannot run, the system removes the addon anyway:** the rc.d entry, the addon's entry in
  `addons/www` and `/usr/local/addons/<id>` with everything in it. The configuration directory
  stays unless it is empty. The API answers `200` with `forced: true` and `script_error`. This
  holds for disabled addons only: an enabled addon whose `uninstall` exits non-zero keeps its
  directory (`422 uninstall-failed`). So exit 0 when the removal worked, and keep data that
  must survive in the configuration directory or a data directory, not in
  `/usr/local/addons/<id>`.

  Because `uninstall` and `stop` both run as the addon user when the addon is confined (`stop` is
  the unit's `ExecStop`), a step that needs root is not available to either, and the only root
  step an addon has is `update_script`. So a file `update_script` puts outside the addon's tree,
  or a line it adds to a root file, is one that nobody removes: do not create such things, or
  name them in your README so the user can remove them.

If an update copies a fresh script over the wrapper, the script is adopted again after the
install. You need not change anything for this.

## Confinement

By default an addon runs as `addon-<id>` (uid ≥ 30000, home `/usr/local/addons/<id>`, shell
`/bin/false`). The uid stays the addon's across firmware updates and, since `1.0.0-dev.37`, across
an uninstall and reinstall (the uid registry `/usr/local/etc/config/addon-uids.json`; the policy
files themselves are removed by an uninstall, see above). The unit gets this drop-in:

```ini
[Service]
User=addon-<id>
Group=addon-<id>
SupplementaryGroups=<runtime.groups> certs
AmbientCapabilities=<runtime.capabilities>     # with CapabilityBoundingSet= the same list
CapabilityBoundingSet=                          # empty when none are declared
NoNewPrivileges=yes
ProtectSystem=strict
ProtectKernelTunables=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
RuntimeDirectory=addon-<id>
RuntimeDirectoryPreserve=yes
ReadWritePaths=-/usr/local/addons/<id> -/usr/local/etc/config/addons/<id> -/usr/local/etc/config/rc.d \
               -/run -/var/log -/tmp -/var/tmp <runtime.data_dirs> <runtime.paths>
```

Before every start, a root step gives the addon's own directories back to the addon user. It
does not follow links.

**Your tree is yours alone** (since `1.0.0-dev.29`). The same step also closes a confined
addon's directories to everyone else: it takes group-write and the world's read and write bits
off, so a directory ends at most `0751` (traversable, not listable) and a file at most `0640`
(a program `0751`), with the group the addon's own. One addon cannot read another's
configuration, sessions or credentials, which is new: on a CCU every addon is root and reads
everything. What stays readable is your `www` tree and the directory that holds it, because the
system serves them to the browser. So:

- **keep secrets out of `www`**;
- **write a credential file `0600` yourself.** The step only ever tightens, never loosens, and
  it runs before the next start, not when you write the file;
- an addon that reached into another addon's files (a shared token, a configuration) needs its
  own copy, or a location both deliberately share.

What this means for your code:

- **Writable**, in short:
  - your addon directory;
  - `/usr/local/etc/config/addons/<id>/`;
  - `/run/addon-<id>/`, owned by you: put the pid file there, **not** in `/var/run/<id>.pid`;
  - whatever the manifest declares.

  Everything else is read-only, `/usr/local/etc/config` included. A write elsewhere fails with
  `EROFS` or `EACCES` in the journal.
- **Not root:**
  - no `chown`;
  - no binding to ports below 1024 without `CAP_NET_BIND_SERVICE`;
  - no `iptables`: the firewall is the user's (see below);
  - no reading root-only files. `/etc/config/server.pem` is readable through the `certs` group,
    other root files in `/etc/config` are not;
  - no `journalctl`.
- **`/tmp` is shared**, not private. `fs.protected_regular` then stops you from rewriting a file
  in `/tmp` that another user created. Keep temporary files in `/run/addon-<id>/` or in your own
  directory.
- **Devices** only through a declared group, such as `dialout` for a serial adapter.
- **USB sticks** (images after `1.0.0-dev.30`): FAT, exFAT and NTFS sticks are mounted at
  `/media/usb1` to `usb8`, owned by root and the group `usbstorage` (umask 0007). Declare
  `"groups": ["usbstorage"]` to read and write them, and `"paths": ["/media"]` as well, because
  `ProtectSystem=strict` keeps `/media` read-only otherwise. A stick plugged in while the addon
  runs appears writable in its namespace. The group is not granted by default: a stick may hold
  the system's backups and, unencrypted, the radio keys. A group the system does not know is
  left out of the unit (and logged), so a manifest may declare `usbstorage` for older images
  too. Sticks with ext2/3/4, f2fs or hfsplus keep their own owners and modes. The stick may be
  absent at boot or pulled later: cope with a missing or empty directory, and never fall back
  to writing the same data under `/media` itself.
- **No sudo, no polkit, no root helper.** The only privileged thing an addon can ask for is
  starting, stopping and restarting its own unit (the wrapper above). An addon that really needs
  root declares it (`runtime.root`). The user can also switch any addon to root on the Services
  page, behind a warning that calls it unsafe.
- **Root is not everything.** A root addon has no `CAP_SYS_ADMIN`: `mount -o remount,rw /`
  answers *permission denied*. `/firmware/rftypes` is writable at boot anyway (an overlay on the
  user partition), so a root addon's device descriptions go there without a remount and
  survive firmware updates; any addon can declare them instead
  ([`devices`](#device-descriptions-pictures-and-the-device-database)). Only an addon that
  truly has to mount declares `capabilities: ["CAP_SYS_ADMIN"]` beside `root: true`.
- **Settings CGIs** run as the addon user too (see below), but without the unit's sandbox.
- **Upgrades.** Addons that were already installed when a system moved to openccu-lite stay
  root until the user confines them. A newly installed addon is confined. An addon without a
  `runtime` block is confined **and** shown as "undeclared", so a user who sees it fail knows
  where to look. Since `1.0.0-dev.29`, a block that says only the start order (`needs`, `start`,
  with or without a `note`) keeps the mark too, because the start order says nothing about what the addon needs to
  run. Any other key removes it, `daemon` and `api_scopes` included: an addon that needs nothing
  beyond its own directories declares `{"daemon": true, "needs": [...], "start": "early"}`, or
  `{}` when it keeps no process running.

## The manifest and the catalogue

**An addon describes itself in one file, `openccu-lite.json`, at the root of its tarball**
(beside `update_script`). The CCU3 and OpenCCU ignore it. At install and update occulited reads
it out of the archive before `update_script` runs and applies it as declared; the accepted copy is
kept root-owned outside the addon's directory. The file in your addon directory is never read
again. **Ship the manifest in every package**, older branches included: a package without one
installed over one with it (a downgrade from a file, a fork's package) loses the stored
declaration (`ui`, `requires`, `release` and the `api_scopes`) unless the catalogue's manifest
speaks for that version. The full format is
[manifest-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/manifest-format.md);
validate against [manifest.schema.json](https://github.com/openccu-lite/occulited/blob/master/docs/manifest.schema.json).

```json
{
  "format": 1,
  "id": "mosquitto",
  "name": "Mosquitto",
  "description": {"de": "Der MQTT-Broker …", "en": "The MQTT broker …"},
  "homepage": "https://github.com/homematic-community/ccu-addon-mosquitto",
  "licence": "EPL-2.0",
  "release": {"github": "homematic-community/ccu-addon-mosquitto",
              "asset": "mosquitto-{arch}-{version}.tar.gz"},
  "requires": {"architectures": ["armv7l", "aarch64", "x86_64"]},
  "ui": {"icon": "mosquitto/www/icon.svg", "session_header": true},
  "runtime": {"daemon": true, "needs": [], "ports": [1883, 8883]}
}
```

- **Identity:** `format` (1), `id` (the rc.d name), `name`, `summary`, `description`,
  `homepage`, `changelog`, `licence`, an informational `version`. Texts are `{"de": …, "en": …}`
  or one string.
  - **`summary`** (from `2.0.0`) is one line of at most 80 characters per language: what the
    addon does, not how. The catalogue's card on the Addons page shows it, and the
    `description` moves into the card's *Details*. Without a summary the card shows the
    description. A longer summary is cut, never refused.
  - **`changelog`** is an `http(s)` URL of your release notes (a `CHANGELOG.md`, say). The
    Addons page links it as *Release notes* beside an offered update. Without it the link goes
    to the GitHub release page of the offered version, so set it only when your release pages
    do not carry the notes.
- **`release`:** `github` (`owner/repo`), `asset` with `{arch}` and `{version}`, or a per-arch
  `assets` map, and `fallback_asset` for an architecture-independent package. A sibling
  `<asset>.sha256` is verified when present, so publish one ([07](07-updates-and-releases.md)).
  `prerelease: true` is for a project without a stable release yet (below).
- **`requires`:** `architectures`, the oldest `lite` version, `forms` (`sd`, `ova`), and
  `rega: true` for an addon that needs the ReGa. **A manifest without `rega` says the addon runs
  without it**, which replaces the `openccu-lite.ok` marker.
  - **`lite` is enforced from `1.1.0`:** on an older system the install or update is refused
    before anything is unpacked, from the catalogue, by upload and by `/bin/install_addon`. The
    order is strict semantic versioning: `dev` < `alpha` < `beta` < `rc` < the release, so a
    system on `1.1.0-rc.1` does not meet a minimum of `1.1.0`. **Name the first build that has
    what you need.** `1.0.0` and older only read the key and refuse nothing. A minimum cuts
    older systems off your updates, so declare it only when the addon is of no use without the
    feature.
  - **`architectures`** is checked at every install (from `2.0.0`). A project ships the same
    manifest in every package, so list every architecture you build for: the list only refuses a
    project that has no package for the system at all. The wrong package of a project that has
    the right one is caught by the check of its programs
    ([above](#installation-and-the-generated-unit)).
- **`ui`:** `icon`, `logo` (and `_dark` variants), paths from the package root (below);
  `settings_url` when your `Config-Url` is not the settings page; `session_header: true` when
  this version reads the session header everywhere the shell opens it (below);
  `own_updater: true` when it still carries an updater of its own; `fullscreen: true` when the
  frontend can be the whole window ([below](#menu-settings-page-vs-frontend)).
- **`devices`** (from `2.1.0-dev.1`): `rftypes`, `images` and `devdb`, paths from the package
  root: device descriptions, pictures and device database entries for devices the image does
  not know. The system checks them and places them as root
  ([below](#device-descriptions-pictures-and-the-device-database)).
- **`backup`** (from `2.0.0`): the addon's part in the system backup, a snapshot `hook` with its
  `staging` directory and an optional `restore` program, and `targets` for an addon that
  provides backup targets ([below](#logs-backups-firewall-updates)).
- **`runtime`**, what the unit is built from:

| Key | Meaning |
| --- | --- |
| `root` | `true` for an addon that genuinely needs root. Shown as unsafe |
| `capabilities` | e.g. `["CAP_NET_BIND_SERVICE"]`, `CAP_NET_RAW`. A confined addon may not declare a root-equivalent one (below) |
| `groups` | supplementary groups, e.g. `["dialout"]`, `["usbstorage"]` for USB sticks. A group the system does not know is left out. A confined addon may not declare `occulite` or `root` (below) |
| `data_dirs` | extra directories under `/usr/local/` that are chowned to the addon and writable. `/usr/local/<id>` is taken automatically when it exists |
| `paths` | extra writable paths, not chowned |
| `ports`, `port_info` | ports the daemon listens on, with protocol (`proto`: `tcp` or `udp`), TLS and a label. Each is a switch in the firewall, **closed by default**. `port_info`'s `to` makes a port a range (below) |
| `needs` | `[]`, or any of `rfd`, `hmipserver`, `hs485d`: what the unit waits for. Undeclared means after `rfd` and `HMIPServer` |
| `start` | `"early"`: starts before the interface processes (above) |
| `daemon` | `true` when the rc.d `start` leaves a process running (a broker, a server). The unit is a oneshot that stays *active* either way; with `daemon`, a unit whose processes are all gone shows as *Exited* (red, with *Start* offered and a Status warning) instead of *Completed*, and the system restarts the unit when its daemon ends (above). Leave it out for an addon that only prepares things. The system also learns it once the unit has held a process, but only the declaration covers the very first start |
| `watchdog_seconds` | 10 to 600, only with `daemon: true`: the daemon pings systemd's watchdog, and one that stops pinging is killed and started again ([above](#installation-and-the-generated-unit); from `2.1.0-dev.0`) |
| `api_scopes` | scopes for the addon's own API token (below) |
| `bin` | a directory of the addon's tree with command-line tools, put on the `PATH` of login shells (below; from `1.2.1`) |
| `timers` | `{"exec": …, "args": […]}`: the program the addon's own timers run, together with `bin` and the scope `timers:addon` ([below](#an-addons-own-timers); from `2.0.0`) |
| `read_addon_data` | `true`: a timer of this addon may read other addons' data (the same section) |
| `rpc_interface` | `{"name": …, "port": …}`: the addon is an interface process of its own ([below](#an-addon-that-provides-an-interface); from `2.0.0`) |
| `web_ingress` | `{"ranges": [...]}` for a tunnel or VPN addon that brings its peers' web requests into the web server ([below](#a-web-ingress-for-tunnel-addons); from `1.1.0`) |
| `note` | the user's sentence: why the addon needs what it declares. Shown behind the card's *Details* on the Addons page and in the install question |
| `technical` | the technical account beside `note` (from `2.0.0`): what the addon reads, which ports it opens, what it contacts outside the system and where its data lives. Shown below the note, followed by what the system derives from the block itself (root or own user, ports, capabilities, groups, paths, scopes) |

A key the system does not know is ignored, at the top level and inside a block: a manifest
written for a newer system still installs on an older one. The schema is the strict reader, so
validate against the current one.

**The images** (`ui.icon`, `icon_dark`, `logo`, `logo_dark`; served and shown by the system in
the images after `1.0.0-dev.38`):

- **The path is from the package root**, the archive's root where `openccu-lite.json` lies:
  `mosquitto/www/icon.svg`, or `www/icon.svg` for a package that keeps `www` at its root. The
  install reads the file out of the archive before `update_script` runs and keeps its own
  copy, so it does not matter where your script copies it.
- **Keep the file in your repository beside the manifest, at the same relative path.** Before an
  install the catalogue fetches it from there (the manifest's directory counts as the package
  root). A file your build creates or copies in from elsewhere is read from the release
  package instead, which costs the system a download.
- At most 256 KiB; SVG, PNG, JPEG, GIF or WebP, typed by content. A square icon (SVG, else PNG
  of at least 64×64) and a wide logo (about 48 to 96 px high). The system shows them through
  `<img>` only, with headers that keep an SVG a picture.
- The shell shows the icon in the addon menu, the tab bar and the Services rows, and the logo
  on the addon's card. The `_dark` variant shows in dark mode; a missing variant falls back to
  the other, a missing icon to the logo and the reverse. Declare a dark variant only where the
  light one does not work on a dark background.

**Ports.**

- **A range is one switch** (from `2.0.0`): `"ports": [51800], "port_info": {"51800": {"to":
  51899, "proto": "tcp", "label": …}}` declares `51800-51899` as one switch and one firewall
  rule, opened by its first port. It is meant for daemons whose port the user picks, such as
  HomeKit bridges that each take a port of their own. An older system ignores `to` and shows
  the first port alone.
- **mDNS needs no declaration:** the firewall accepts UDP 5353 from the local networks on every
  system, and link-local multicast always.
- **Pick ports below 32768.** Linux hands out 32768 to 60999 to outgoing connections, and the
  system does not reserve a declared port: another program's connection may hold it at the
  moment your daemon starts, which then fails to bind. This holds for a loopback port as much
  as for a declared one.

**Command-line tools: `runtime.bin`** (from `1.2.1`). `"runtime": {"bin": "bin"}` puts
`/usr/local/addons/<id>/bin` on the `PATH` of interactive login shells (an `ssh` prompt) while
the addon is installed and switched on. The path is relative to the addon's directory, not to
the package root.

- **The directory is root's.** At every install and update the system gives it and everything
  in it to root (no setuid, nothing group- or world-writable) and leaves it out when it hands
  the rest of a confined addon's tree to the addon user. Your processes can run what is in it
  and can never change it. A tool that must write next to itself writes into `etc/` or `var/`
  instead. A file the addon user creates there later is not taken over, and the directory
  then leaves the `PATH`.
- **It is appended to the `PATH`**, so a command of the system or of BusyBox always wins. Give a
  tool that the system has as well a name of its own, or tell users its full path.
- **Write no profile snippet yourself.** The system writes
  `/usr/local/etc/profile.d/addon-<id>.sh` and removes it with the addon. It acts in new
  interactive shells only: units and scripts get nothing from it.
- Your rc.d `uninstall` runs as the addon user and cannot remove that directory. Do not try:
  the system removes it.
- A system before `1.2.1` ignores the key: the addon installs and nothing is put on the
  `PATH`. Declare `requires.lite` when the addon is of no use without it.

**An addon with no service** (a set of tools, device data) needs little:

- an rc.d script that answers `info` and `uninstall` and does nothing for `start` and `stop`;
- no `daemon` in the manifest, and `"runtime": {}` when it declares nothing else. Its unit
  stays *active (exited)*, which is correct for it;
- an `update_script` that exits 0;
- `.nobackup` in its program and data-only directories ([06](06-system-integration.md)).

[lite-addon-tools](https://github.com/openccu-lite/lite-addon-tools) is a worked example.

**Pre-releases** (from `2.0.0`). A release counts as a pre-release when GitHub flags it **or**
its version has a pre-release part (`1.0.0-beta.0`, `v2.0.0-rc.1`), whatever the flag says. So
tag betas as `-beta.N` or `-rc.N`.

- By default the catalogue offers stable releases only.
- `release.prerelease: true` is for a project without a stable release yet: its newest
  pre-release is offered and installed.
- **A stable release still wins.** As soon as one has a package for the architecture, the
  newest stable release is offered, even when a newer pre-release exists. The key does not
  ship betas to users of a released addon.
- The Addons page marks a pre-release, offered or installed, with a pill (*Beta*, *RC*,
  *Alpha*, else *Pre-release*). A version of major 0 carries *Beta* as well.

**What a confined addon may not declare** (since `1.0.0-dev.29`): the capabilities that are root
in effect, `CAP_SYS_ADMIN`, `CAP_SYS_MODULE`, `CAP_SYS_RAWIO`, `CAP_SYS_PTRACE`,
`CAP_SYS_CHROOT`, `CAP_SYS_BOOT`, `CAP_DAC_OVERRIDE`, `CAP_DAC_READ_SEARCH`, `CAP_FOWNER`,
`CAP_CHOWN`, `CAP_SETUID`, `CAP_SETGID`, `CAP_SETPCAP`, `CAP_MKNOD`, `CAP_BPF`,
`CAP_MAC_ADMIN`, `CAP_MAC_OVERRIDE` and `CAP_NET_ADMIN` (it can flush the firewall or reroute
the system's traffic), and the groups `occulite` (the privilege helper's group, root by proxy)
and `root`. Such a manifest is **refused at install**: the journal says why, the package installs
as if it carried no manifest, and nothing on the list ever reaches a confined unit. An
addon that truly needs one of them runs as root: `root: true` in the manifest, or the user's
choice on the Services page, shown as *root (unsafe)*. A root addon may declare any of them.

**The catalogue** is one JSON file in the occulited repository,
[`catalog/catalog.json`](https://github.com/openccu-lite/occulited/blob/master/catalog/catalog.json)
([catalog-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/catalog-format.md)).
It only says **where** each addon's manifest is: `{"git": "<repository>", "manifest": "<path of
openccu-lite.json in it>"}`, plus `untested: true` for an addon nobody has tried on openccu-lite
yet. To be listed, open a pull request with one entry. For an addon whose author ships no
manifest, the catalogue maintainers keep an adapter manifest under `catalog/manifests/<id>.json`.

**Tags are the catalogue's, not the addon's** (from `2.0.0`). Each entry carries one or more
`tags` out of a fixed list in
[catalog-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/catalog-format.md),
and the Addons page filters by them. The catalogue maintainers set them; propose yours in the
pull request that lists the addon. A manifest has no tag key.

The image carries a copy of the catalogue. **Nothing is fetched until the user asks**: *Check for
updates* on the Addons page reads the catalogue, every entry's manifest at its latest release tag,
and the latest releases. A daily check is a switch, off on a fresh system. A catalogue install
resolves the release from the manifest, downloads the asset, checks its `.sha256`, and hands the
archive to the same installer an upload takes.

## Web integration

### How pages are served

- `/addons/<id>/` is your `/usr/local/etc/config/addons/www/<id>` as on a CCU, but lighttpd runs
  as its own user and does not open addon files. **occulited serves the static files**, as its
  own unprivileged user: a link out of your addon's tree answers 404, and a directory answers
  `index.htm`, `index.html`, `index.xhtml` or `default.htm`.
- **Every request under `/addons/` passes a session gate.** Without a live login, lighttpd
  answers with a redirect to `/login`. A settings page that forgot its own check is no longer
  open to the LAN; your CGIs must still check (next section).
- `*.cgi` and `*.ccc` under `/addons/` are **executed by occulited**, not by lighttpd's mod_cgi:
  - the interpreter is `/bin/tclsh`, and the working directory is the script's directory;
  - the CGI runs as the addon user when confined, as root otherwise;
  - the environment has `SERVER_SOFTWARE=occulited`, `HTTPS=on`, `REMOTE_ADDR`, and the usual
    CGI variables;
  - timeout 5 minutes, request body up to 64 MiB;
  - a POST without `Content-Length` arrives as an empty body (the CCU3 and OpenCCU answer 411
    for it, [04](04-webui.md#change-state-only-on-a-post)). Change state only on a POST there
    too;
  - the output is **buffered**, so a streaming or long-polling CGI does not work. Use your own
    server for that;
  - `X-Sendfile:` works for files under `/usr/local/tmp/`, including files your user wrote with
    mode 0600, and nowhere else.
- **Your own HTTP server** is reached through a lighttpd fragment, as in [04](04-webui.md), but
  **ship it as `etc/lighttpd.conf` in your addon's tree** (a rendered file; a template may be
  `.in` and rendered by your scripts). occulited validates it and writes a root-owned copy to
  `/usr/local/etc/config/lighttpd/<id>.conf` at every install and before every lighttpd start; it
  removes its copy when your fragment is gone. Your addon never writes that directory on
  openccu-lite. A fragment that fails the check is refused and the reason written to
  `<id>.conf.rejected`. Allowed: `url.redirect*`, `url.rewrite*`, `url.access-deny`,
  `proxy.server/header/forwarded/balance` to this system only (127.0.0.1, ::1, localhost, or a
  unix socket in your tree), `setenv.*` headers, `alias.url` and `server.errorfile-prefix` inside
  your tree, a few more static and limit settings, and `$HTTP[...]` conditions. Not allowed:
  `include`, `include_shell`, `$SERVER["socket"]`, `cgi.*`, `magnet.*`, `auth.*`, `ssl.*`,
  variables. Keep the proxied path under `/addons/`, otherwise the gate and the session header
  do not apply to it (the exception is below).
- **WebSockets** through the fragment need `proxy.header = ("upgrade" => "enable")` beside
  `proxy.server`; the check accepts it. The gate adds `X-Occulite-Session` to the upgrade
  request as to any other. A browser cannot set a custom header on a WebSocket, so a secret
  of the addon's own goes into the first message, never into the URL. A server-side ping
  every 20 s keeps the proxied connection open and notices a browser that went away.
- **A settings page beside a proxied frontend.** An addon with its own server usually has both:
  the frontend at `/addons/<id>/`, proxied to the daemon, and a static settings page. Give the
  settings page a www entry of another name (`addons/www/<id>-config`, a link into the addon's
  tree) and name it in `ui.settings_url`. Every entry of `addons/www` that is a link into the
  addon's own directory stays readable for the web server; the rest of a confined addon's
  tree is closed.
- **A path outside `/addons/` has no gate.** The fragment check does not confine the proxied
  path to `/addons/`: a fragment may proxy `/hooks/<id>/…` for a device that cannot log in (a
  camera's webhook). Such a path is open to everyone who reaches the web server, without a
  session and without `X-Occulite-Session`. The addon is then the only guard:
  - a long random token in the path or a header, compared in constant time;
  - an allowlist of client addresses where the caller is known;
  - a rate limit, and a log line per refusal;
  - nothing but the one function behind it: never the addon's API, never its pages.

  Use it only for a caller that cannot hold a session or an API token. A program that can,
  takes a token with the scope `addon:<id>` ([below](#sessions)).
- **A loopback-only route for other programs on the system.** A route your daemon serves
  outside the proxied path, on its loopback port (`http://127.0.0.1:<port>/inbound`), is
  unreachable through the web server and from the network, while every local process reaches
  it, another confined addon included. An addon-to-addon hook therefore needs no session and no
  gate, but it needs **a secret of its own**.
- **The forwarding headers** on a proxied request are lighttpd's: `X-Forwarded-For` (its last
  element is the client) and `X-Forwarded-Proto`. Use them for an audit line or an HTTPS-only
  rule. Another process on the system can connect to your loopback port and forge every header
  named in this chapter: none of them is a credential by itself (see *Sessions*).

### Sessions

Session ids on openccu-lite are 26 characters (`[A-Z2-7]`). A login sets two cookies with the
same id (`HttpOnly`, `SameSite=Lax`): the **session cookie** `occulite_session`
(`__Secure-occulite_session` over HTTPS) with `Path=/api`, which reaches the API and nothing
else, and the **gate cookie** `occulite_gate` (`__Secure-occulite_gate`) with `Path=/addons/`,
which opens the addon pages and is no credential on the API. So no request to your pages, CGIs or
proxied server carries the API's cookie. (Up to `1.0.0-dev.30` there was one cookie,
`occulite_session` at `Path=/`; the split is in the images after it.)

**`?sid=@xxxxxxxxxx@` still works as a legacy alias.**

- The ten characters are *not* the session. The gate and the `tclrega.so` shim accept them;
  occulited's API never does.
- The system appends the alias only for addons whose manifest does not declare
  `ui.session_header`, and never for a proxied frontend.
- The user can switch the alias off, globally or per addon.
- The session check from [04](04-webui.md), `rega_script "Write(system.GetSessionVarStr(...))"`,
  keeps working through the shim. It is the **only** ReGa call the shim answers; any other
  script raises a Tcl error.

**The better way is the header `X-Occulite-Session`.**

- The gate adds it to every request it lets through under `/addons/`: static files, XHRs,
  CGIs (as `HTTP_X_OCCULITE_SESSION`), the proxied server, and WebSocket upgrades.
- lighttpd removes any copy a client sent, in any spelling.
- It holds the credential the gate accepted, without the `@` wrapping.
- It says only that *a* session exists. To learn the user and the role, ask:

```
GET http://127.0.0.1/api/auth/v1/state
Authorization: Bearer <header value>
→ {"authenticated": true, "sid": "...", "user": "...", "level": "administer", "role": "admin", ...}
```

`level` is one of `read`, `operate`, `configure`, `administer`; `role` (`admin` for
`administer`, else `user`) is still answered for older clients.

Rules for the header:

- **Trust it only on openccu-lite.** A CCU forwards a client's header untouched, and your loopback
  port is open to every local process. Apply the detection rule above first and validate every
  value against `/state`.
- Accept a session only when `/state` answers `authenticated: true` with the same `sid`. An API
  token has no `sid`: refuse it, unless your addon serves programs (next paragraph).
- Fall back to `?sid=` and the shim when there is no header.
- Admin-only settings pages check `role` (or `level`).

[templates/lib/session.tcl](../templates/lib/session.tcl) does all of this. It is Tcl 8.2 safe,
and on a CCU it behaves exactly as before. For Node-RED, set `adminAuth.tokenHeader:
'x-occulite-session'`, with a `tokens()` function that asks `/state`.

Once a release reads the header everywhere the shell opens it, set `"ui": {"session_header":
true}` in that release's manifest; the shell then opens it without `?sid=`. Keep accepting
`?sid=`, because every CCU still sends it.

An addon that logs users in itself (formerly through ReGa's user objects and UDP 1998) uses
`POST /api/auth/v1/login {"username","password"}`.

**Programs reach an addon through the gate with an API token** (images after `1.0.0-dev.35`).
The gate in front of `/addons/<id>/` also accepts `Authorization: Bearer <token>` when the
token holds the scope **`addon:<id>`** (or full access). That is the way for a program off the
system (a Home Assistant integration, a Prometheus scrape): the addon's own port stays closed.

- **How a program gets the token:** the user creates one on the system with that scope, or the
  program asks for it with client pairing (`addons: ["<id>"]`, see
  [APIs](#apis-an-addon-can-use)). An addon's own token never carries such a scope.
- **At the gate:** `401` without a token or with an unknown one, `403` for a token without the
  addon's scope. Its other scopes count for nothing there. The token is taken from the header
  only, never from a URL or a cookie.
- **What your server sees.** Besides `X-Occulite-Session`, which then holds the token itself,
  the gate sets two identity headers and removes any copy a client sent:
  - `X-Occulite-Auth`: `session` or `token`;
  - `X-Occulite-Token`: the token's name, for a token only.
- **How to check it.** Ask `/state` with the header's value as before. For a token it answers
  `authenticated: true, user: "token:<name>", scopes: [...]` and no `sid`, `role` or `level`.
  Accept it when `scopes` holds `addon:<your id>` or `*`, and treat it as a program, not as
  an administrator: give it the read API it is meant for, not the settings.
- A read API for programs sends no browser cookie, so the cross-site rule below does not apply
  to it.
- [templates/lib/session.tcl](../templates/lib/session.tcl) refuses tokens; a settings page is
  for people.

`X-Occulite-Auth: public` also exists: a `GET` the gate let through **without any credential**,
for a view an addon registered for the Control app's public mode. An addon that registers no
such view finds no session on that request and refuses it, which is the right answer.

**Asking without keeping the session alive** (from `2.0.0`). `GET /api/auth/v1/state?peek=1`
answers like `/state` but does not refresh the session's idle timer; the answer carries `peek:
true`. Use it when your addon holds something open for a session (a terminal, a stream) and
polls whether the session still stands. An older system ignores the parameter, and the poll
then keeps the session alive. The check per request stays the plain one.

**Reached through a tunnel?** A request that came in through a tunnel addon's web ingress
(below) carries `X-Occulite-Ingress: <that addon's id>`; the system sets it and removes a
client's copy. An addon that must not be reachable through a tunnel refuses a request that
carries it. On such a request `X-Forwarded-Proto` is `http` unless the tunnel addon terminated
TLS itself, so an "HTTPS only" rule has to know the header.

### Requests from other sites

A browser sends a `SameSite=Lax` cookie on a top-level navigation from another site, and on every
request from the *same site*, which includes another port of this host. So the system checks
where a request under `/addons/` comes from when its only credential is the cookie (since
`1.0.0-dev.28`; lighttpd's gate and occulited's CGI runner apply the same rule):

- **`Sec-Fetch-Site: cross-site` or `same-site`:** refused with `403` and
  `{"error":"cross-site",…}`, except a top-level navigation (a `GET` of a document). That one
  opens your page **without its query string** (a `302` to the bare path), so a link from
  elsewhere cannot carry `?cmd=…`.
- **`same-origin` or `none`** (a typed URL, a bookmark) passes.
- **A browser without `Sec-Fetch-*` headers:** a `GET` passes; a `POST`, `PUT` or `DELETE`
  passes only when its `Origin` (else its `Referer`) names this system, or when it sends
  neither.
- **Not affected:** a request accepted by its `?sid=`, which another site cannot know; API calls
  with a header credential (a token, or the session as `Authorization: Bearer`, which is what your
  backend sends with the `X-Occulite-Session` value); your own pages calling your own paths.

Each refusal is a journal line that names the addon. What follows for an addon:

- **Change state only on a POST** ([04](04-webui.md#change-state-only-on-a-post)), never on a
  `GET` with a query. The system's redirect is a backstop, not the protection: on a CCU there is
  none.
- **A page your own server delivers on its own port** (Node-RED on `:1880`, say) that posts to
  `/addons/<id>/…` with the cookie is refused (`same-site`). Call from the page's own origin, or
  from your backend with the header credential.
- **A page that calls the system API from the browser** (images after `1.0.0-dev.30`): the
  request carries the session cookie (its path is `/api`), and a `POST`, `PUT`, `PATCH` or
  `DELETE` on that cookie alone also needs the header `X-Occulite-Request` with any value, or it
  is refused with `403 request-header`. A call with `Authorization: Bearer` needs none.

### Security headers on an addon's page

- **Your own headers arrive once and unchanged** (from `2.0.0`): `Content-Security-Policy`,
  `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Cache-Control`. Where your
  page does not set one of them, it gets the system's: `X-Frame-Options: SAMEORIGIN`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`. Before `2.0.0` the
  system's values were added to yours (`DENY, SAMEORIGIN`), so **refuse framing with the CSP's
  `frame-ancestors`**, which browsers prefer, and do not rely on `X-Frame-Options` alone.
- **`Referrer-Policy: no-referrer` is the default.** A third-party service that wants a
  referrer (a map's tile server, say) gets none unless the element sets its own
  `referrerpolicy`, for example `strict-origin-when-cross-origin`: the origin, never the path.
- **The shell's `Content-Security-Policy` does not reach your page.** It is on the shell's own
  answers, and a framed document with its own address does not inherit its parent's policy.
  What your page loads from elsewhere is limited by your own policy and by what your addon
  promises its users, not by the system's header.
- **The shell's `Permissions-Policy` does.** The shell answers with `camera=(self),
  microphone=(), geolocation=()`, and a feature the top document switches off is off in every
  frame below it. Inside the shell your page cannot use the Geolocation API or the microphone;
  the camera is allowed to same-origin frames. **Opened in a tab of its own**
  (`/addons/<id>/`), your page has no such policy and may ask. An addon that needs one of
  these features detects the case (`document.featurePolicy`, or the `PERMISSION_DENIED` error)
  and offers its page in a new tab.
- **Plain HTTP from the network is redirected to HTTPS**, so your page is a secure context once
  the user accepted the certificate, and the APIs that need one (geolocation, clipboard,
  service workers) are there.

### A web ingress for tunnel addons

An addon that ends a VPN or an overlay network in its own process and forwards its peers' web
requests itself has a problem: connected to `127.0.0.1:80`, every peer looks like a local
process, which the system trusts. `runtime.web_ingress` (from `1.1.0`) gives such an addon a
door of its own:

```json
"runtime": {"web_ingress": {"ranges": ["10.77.0.0/24"]}}
```

- **The socket.** The web server listens on `/run/lighttpd-addons/<id>/proxy.sock` with the
  HAProxy **PROXY protocol**. Your addon sends one PROXY v2 header with the peer's address in
  front of each request. The session gate, the login lockout, an API token's address ranges
  and the journal then see the peer, not the loopback.
- **Only inside `ranges`.** The web server answers 403 for a claimed address outside them, and
  the system refuses it again (`403 ingress-range`). 1 to 8 ranges; none may hold the
  loopback, link-local or multicast addresses or be wider than /8 (IPv4) or /32 (IPv6). The
  ranges are the system's floor: your addon may be stricter and refuse a peer before a byte
  reaches the web server.
- **Who may use it.** The socket's directory belongs to the web server and the addon's group,
  mode 0750: no other addon reaches it. It exists exactly while the addon is installed. The
  web server restarts shortly after an install or uninstall that adds or removes a socket.
- **TLS.** The socket speaks plain HTTP, because the tunnel encrypts: no HTTPS redirect and no
  HSTS there, and `X-Forwarded-Proto` is `http`. An addon that terminates TLS itself sets the
  PROXY v2 SSL TLV (`PP2_CLIENT_SSL`), and the request counts as `https`. The gate in front of
  `/addons/`, the security headers and the body limits are the same as on the LAN ports.
- A connection without a PROXY header is closed unanswered.
- **There is no other door.** The fragment check refuses `$SERVER["socket"]` and
  `extforward.*`: an addon cannot make the web server trust an address in any other way.

The requests reach other addons with `X-Occulite-Ingress: <id>` (above). Worked examples:
[lite-addon-wireguard](https://github.com/openccu-lite/lite-addon-wireguard) (plain HTTP on the
socket) and [lite-addon-tailscale](https://github.com/openccu-lite/lite-addon-tailscale) (TLS
terminated in the addon, with the SSL TLV, and a check of each peer before the ingress). The
reference is `web_ingress` in
[manifest-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/manifest-format.md)
and *An addon's web ingress* in
[system-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md).

### Menu: settings page vs. frontend

- **Settings page**: your `Config-Url:` from `info` (and `hm_addons.cfg`). It is shown as the
  *Settings* button on the Addons page and framed at `/addon-settings/<id>`.
  - If your `Config-Url` is not the settings page (Homematic Manager's hands over to its app),
    let `update_script` write the right one on openccu-lite (the detection rule above), or name
    it in the manifest's `ui.settings_url`.
- **Frontend**: a lighttpd fragment that proxies a plain path under `/addons/` makes the addon an
  entry in the addon menu; the user can pin it as a tab. For anything the parser cannot read,
  declare the entry explicitly in `/usr/local/etc/config/nav.d/<id>.json`:

```json
{"id": "<id>", "label": {"de": "…", "en": "…"}, "icon": "/addons/<id>/icon.svg",
 "href": "/addons/<id>/", "target": "iframe", "order": 50, "keep_alive": false}
```

- **Embedding.** Pages are embedded as same-origin iframes, and up to three stay loaded while
  other pages show, so a WebSocket survives a switch.
  - The shell appends `?theme=system|light|dark&lang=de|en`, sets the `ol-theme` and `ol-lang`
    cookies, and posts `{type: "openccu-lite:theme", theme, lang}` when the user changes either.
    Follow them if you can.
  - A page that forbids framing (`X-Frame-Options`, `frame-ancestors`) is opened in a new tab
    instead.
- **The whole window** (`ui.fullscreen`, images after `1.0.0-dev.44`). A frontend that brings a
  header and a menu of its own **and offers its own way back to the system** (a link to `/`)
  may declare `fullscreen: true`.
  - The flag only makes the choice available. The user switches it on per addon on the
    Settings page; it is off until then.
  - Switched on, the shell shows the frontend without its top bar, and the frame fills the
    window. The shell adds no way back of its own, so declare the flag only when every page of
    the frontend has one.
  - The settings page and an addon opened in a new tab are not affected.
- The icon and logo the Addons page, the menu and the tab bar show come from the manifest's `ui`
  block.

## APIs an addon can use

- **Radio interfaces.** Read the URLs from `/etc/config/InterfacesList.xml`, don't hard-code
  2001/2010. On openccu-lite they are loopback ports (32001, 32000, 32010, VirtualDevices
  `127.0.0.1:39292/groups`). Callbacks to your listener on 127.0.0.1 work. The CCU's lighttpd
  proxy ports (2001, 2010, 9292, their TLS twins) exist only when the user switches classic RPC
  on for the LAN; clients off the system use lite-rpc.
- **Key presses: `reportValueUsage` is your job.** On a CCU the ReGa calls
  `reportValueUsage(address, valueKey, count)` for every channel a program uses. That call
  tells the interface process that somebody listens, and it is what makes an HmIP remote or
  wall button report its `PRESS_SHORT` and `PRESS_LONG` to the central (on a CCU, a key that no
  program uses stays silent for the same reason). openccu-lite has no ReGa, and **the system
  never makes the call for you**. An addon that reacts to key presses calls it itself, for
  exactly the channels it uses:

  ```
  POST /api/rpc/v1/json/HmIP-RF
  {"jsonrpc": "2.0", "id": 1, "method": "reportValueUsage",
   "params": ["000B1D89AABBCC:1", "PRESS_SHORT", 1]}
  ```

  - `count` is how often the value is used: `1` or more says "in use", `0` says "no longer".
    It is a number the caller sets, not one the interface adds up over callers. So do not
    report `0` for a key another addon may use as well.
  - Call it at your start for every key you use, and when your configuration changes. A repeat
    with the same count changes nothing.
  - The answer is `true` when the device took the setting at once, `false` when it could not be
    reached: a battery device gets it when it next talks to the central, which may need one
    press of a key.
  - Through lite-rpc the method needs `rpc:operate` from `2.1.0-dev.1` (`rpc:configure`
    before). On the interface's loopback port it needs nothing, as on a CCU.
- **lite-rpc**, `/api/rpc/v1` (the lite-rpc section of
  [system-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md)): the
  interface processes through the system's web server with a token, for a program on or off the
  system.
  - Calls: `POST /xmlrpc/{interface}` (XML-RPC) or `POST /json/{interface}` (JSON-RPC 2.0).
    Each method needs a scope tier (`rpc:read`, `rpc:operate`, `rpc:configure`, `rpc:admin`);
    `init` is never forwarded. In JSON, `{"double": n}` sends a `double` whatever `n` looks like
    (a `FLOAT` datapoint written as `1`).
  - Events: `GET /events` (Server-Sent Events) or `GET /events/ws` (WebSocket) instead of a
    callback server, with resume by `Last-Event-ID` and a `resync` when the buffer (5 minutes)
    was not enough.
  - **The state store:** `GET /state` answers the last value of every datapoint the system keeps
    (the service datapoints and what the app's cards draw) with `ts`, `lc` (since when) and
    `confirmed`: one read at start instead of a `getParamset` sweep. Open the stream with its
    `event_id` and nothing is lost in between.
  - **A stored key press is not a press.** The store keeps the last `PRESS_SHORT` or
    `PRESS_LONG` of a key like any other value, as `true`, for good. A consumer that seeds
    from `/state` and then follows the stream must act on an `event` of the stream only, never
    on a seeded value, or it fires at every reconnect.
  - **The history:** `GET /history?interface=&address=&datapoint=` answers the last 500 rows of
    one series, for the datapoints on the system's list.
- **Metadata API**, `http://127.0.0.1/api/meta/v1`. This is the replacement for names, rooms
  and functions from ReGa.
  - **Detection:** `GET /version` → `{"api":"meta","version":1,…}` without authentication.
    A 404 or an HTML answer means a CCU; a timeout or a refused connection means "not yet",
    never a CCU (the rule under *Detection* above). Its `capabilities` object says what else
    this system offers (`pairing`, `state`, `history`, the API majors, `json_double`); treat a
    missing key as absent.
  - **Reading:** `GET /snapshot`, `/objects[?enum=room/eg]`, `/objects/{ref}`, `/enums`,
    `/enums/{enum}/tree`.
  - **Writing:** `PATCH /objects/{ref}` for the name, the enums, and your own `meta.<id>`
    namespace; `POST /objects:bulk`.
  - **Change events:** `GET /events/sse` (Server-Sent Events, `?since=<revision>`, a
    `{"kind":"resync"}` answer means reload the snapshot).
  - **Objects** are keyed by `<interface>.<address>` (`BidCos-RF.JEQ0230153:1`). There are no
    numeric ids.
  - **An object always has a name.** A name cannot be cleared, and the default for a channel
    nobody named is its address (a virtual key is `BidCoS-RF:3`). So a test for "unnamed"
    compares the name with the address, not with the empty string. To give a name back, write
    the default, or `DELETE` the entry when it carries nothing else.
  - **Rooms and functions** are path trees (`room/eg/wohnzimmer`).
  - The API is frozen for version 1. The full reference is
    [meta-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/meta-api.md), the
    document format [meta-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/meta-format.md),
    and the mapping from ReGa
    [porting-from-rega.md](https://github.com/openccu-lite/openccu-lite/blob/main/docs/porting-from-rega.md).
- **Credentials**, sent as `Authorization: Bearer …`. **The header is the only place** (from
  `2.0.0`): the API reads no credential from the query string, neither a token nor a session id
  in `?sid=`, on no route, the event streams included. Such a request is `401
  unauthenticated`. (A library that cannot set a header sends the token as the basic-auth
  password.) So a page that wants an event stream reads it with `fetch`
  and the header, not with an `EventSource` on a URL that carries a token; occulite-client
  does. `?sid=` lives on under `/addons/` alone.
  - `/usr/local/etc/occulite/local-token` is readable by every addon and has scope `meta:read`
    only: it is names-only. An addon that wants values or writes declares
    `runtime.api_scopes`;
  - your addon's own token, `/run/occulite/addon-tokens/<id>.api`, carries the scopes from
    `runtime.api_scopes`. It is never `*`, `auth:admin`, `power` or `backup`. **Read the file
    again at every start and after a `401` or `403`:** the token is minted anew at every start
    of the addon, after an install and after a policy change, and a token from before an update
    does not carry a scope the new version declares;
  - a request can use the user's session from the header;
  - a user can create an API token on the system and paste it into your configuration;
  - **client pairing**, for a program that runs elsewhere in the local network (or an addon's
    off-system mode): it asks for access per area (`POST /api/auth/v1/pairing/request`, devices, names and system at
    a level each), shows a six-digit code, and an administrator who sees the same code on the
    Status page approves it. The program then gets an ordinary API token. An administrator can
    narrow it later; the program rotates it itself with `POST /api/auth/v1/tokens/self/rotate`.
    - `addons: ["<id>"]` in the request asks for the scope `addon:<id>`, the way through the
      gate to that addon's pages ([Sessions](#sessions)).
    - A fourth area, **`backup`** at the level `download` (from `1.1.0`), lets the program
      create and download backups, which hold the radio keys. The administrator confirms such a
      request with a password or passkey besides the code, so the program's poll stays pending
      longer, and the token is limited to the address the request came from (`ips` in the
      approved answer). A program that moves to another network pairs again.
    - Pairing never grants `*`, `auth:admin`, `radio:keys` or `power`.

  A `403` names the missing scope. Scopes an addon can declare: `meta:read`, `meta:write`,
  `system:read`, `logs:read`, `system:write`, `addons:write`, `led`, `power:halt` (power off
  only, not a reboot; from `1.1.0`), `timers:addon`, `meta:interface` and `regadom:read` (the
  CCU's ReGa database kept after a switch; all three from `2.0.0`), and for lite-rpc
  `rpc:read`, `rpc:operate`, `rpc:configure`, `rpc:admin`. Declare only what the addon uses.
- **System API**, `/api/system/v1`
  ([system-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md)).
  Useful routes: the journal of your unit (`GET /log?unit=addon-<id>`, scope `logs:read`), the
  addon list, and the status LED.
- **Addon notices: your own warnings on the Status page** (since `1.0.0`). An addon raises a
  notice when something of its own needs the user (a battery due, a broker down, a target that
  keeps failing) and clears it when the matter is over. It stands beside the system's
  warnings: administrators silence it like any warning, and a `warning` or `error` shows on
  the status LED.
  - The credential is the addon's **control token**, `/run/occulite/addon-tokens/<id>`, not the
    API token. Call occulited on the loopback:

    ```sh
    TOKEN=$(cat /run/occulite/addon-tokens/<id>)
    curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
      -d '{"severity":"warning","title":{"de":"Batterien bald leer","en":"Batteries due"}}' \
      http://127.0.0.1:8183/api/system/v1/addon-notices/due
    curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
      http://127.0.0.1:8183/api/system/v1/addon-notices/due
    ```

  - `severity` is `error`, `warning` or `info`; `title` and the optional `text` need German and
    English; `link` is an in-app path (your settings page by default); `ttl` is seconds until
    the notice ends by itself, the cheap way to say "this is switched on until …".
  - At most 20 notices per addon. Posting the same id again replaces the notice and keeps a
    silence: a matter that should be seen again gets a new id.
  - Notices survive restarts and are dropped at the addon's uninstall.
  - Use it instead of a channel of your own for "something is wrong" on openccu-lite. The
    reference is *Addon notices* in
    [system-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md).
- **The status LED.** occulited drives the LED after the boot, so an addon that writes
  `/sys/class/leds/…` directly works against it. Use `POST /api/system/v1/led/override` with a
  token of the scope `led`: a colour (a name, or `#rrggbb` where the LED has levels), a
  pattern, a duration and a priority; the system falls back to on/off where the LED cannot
  dim. If you must write sysfs: since `1.0.0-dev.39` the RPI-RF-MOD's LED on a Raspberry Pi is
  dimmable and its `max_brightness` is 255, not 1. **Write triggers, never a brightness
  number:** `echo 1 > brightness` is 1/255 there, practically dark. Read `max_brightness` and
  write that value, or use `default-on`, `none` and `timer`.
- **For Node.js: [occulite-client](https://github.com/openccu-lite/occulite-client)**
  ([npm](https://www.npmjs.com/package/occulite-client), 0.4.0, no runtime dependencies, ESM,
  and `require()` works on Node 20.19 and later). One client for lite-rpc's calls and event stream, the state store, the
  history, the metadata API and client pairing, with the reconnect, resume and resync handling
  built in. **Use its `probe()` and `probeUntil()` instead of a detection request of your
  own:** `probe()` answers `{kind: 'openccu-lite' | 'ccu' | 'unreachable', reachable, reason}`,
  a timeout is `unreachable` and never a CCU, and `probeUntil()` tries again after 1, 2, 4 and
  8 s and then every 15 s. With the local token alone the client runs in its names-only
  mode. It does
  not speak to a CCU: keep homematic-xmlrpc, binrpc and homematic-rega for that path. Its
  [porting guide](https://github.com/openccu-lite/occulite-client/blob/main/docs/porting.md)
  shows how one program offers both, with hm2mqtt.js as the worked example.

**Gone, with no emulation:**

- ReGaHSS and its ports 8181/8183, `rega.exe`/`tclrega.exe`, HM-Script, `dom.*`;
- system variables, programs, favourites, service-message and alarm variables;
- the WebUI JSON-RPC `/api/homematic.cgi` (`Session.login`, `Device.listAll`, `Interface.*`);
- `/config/*.cgi`;
- `checkAddonUpdates.sh`, `updateAddonConfig.tcl`, `hm_autoconf`;
- `checkInternet` and `/var/status/hasInternet`: the system contacts the internet only when the
  user asks it to;
- `libfirewall.tcl` and `firewall.conf`.

### The WebUI's files at the CCU's paths

openccu-lite has no WebUI, but since `1.0.0` it ships the WebUI's files that addons read on a
CCU, at the CCU's paths, built from OpenCCU's sources with its translation patches:

| Path | URL |
| --- | --- |
| `/www/config/img/devices/250/`, `/www/config/img/devices/50/` (with `coupling/`): the device pictures | `/config/img/devices/…` |
| `/www/config/devdescr/DEVDB.tcl`: which picture belongs to which device type, and the channel positions | `/config/devdescr/DEVDB.tcl` |
| `/www/webui/js/lang/<lang>/translate.lang*.js` (de, en) | `/webui/js/lang/…` |
| `/www/config/stringtable_de.txt` | `/config/stringtable_de.txt` |

Read them from the file system as on a CCU, or let the browser fetch them: the web server
serves exactly these URLs read-only, without a session and without a directory listing.
Nothing else of the WebUI is there. They change with the system's updates, so an addon need
not bundle a copy. Their licence is the Apache License 2.0.

### Device descriptions, pictures and the device database

rfd reads its device descriptions from one directory, `/firmware/rftypes`, and only when it
starts. The device pictures are served at the CCU's URLs, and the device database
(`DEVDB.tcl`) names which picture belongs to which type. All three are files of the read-only
image. On a CCU an addon for homebrew devices remounts `/` and links its files in at every
boot, as root. On openccu-lite the manifest declares them (from `2.1.0-dev.1`), and the system
puts them in place:

```json
"devices": {"rftypes": "homebrew/rftypes", "images": "homebrew/img/devices", "devdb": "homebrew/devdb.tcl"},
"runtime": {}
```

The three keys are paths from the package root, like `ui.icon`. Declare only those you have:

- `rftypes`: a directory of device description files `<name>.xml`, as rfd reads them;
- `images`: a directory with the pictures in `50/<name>.png` and `250/<name>.png`;
- `devdb`: a file of `DEVDB.tcl`'s shape: `array set DEV_PATHS {<type> {{50
  /config/img/devices/50/<name>.png} {250 /config/img/devices/250/<name>.png}} …}`. Only
  `DEV_PATHS` is read, and nothing is evaluated.

The install takes these files out of the package before any of its code runs. After your
`update_script` has run, the system checks them and copies them as root: the descriptions into
`/firmware/rftypes`, the pictures into the picture directories behind the CCU's URLs, the
entries into a fragment that the system's own picture lookup reads beside `DEVDB.tcl`. When a
description changed, rfd is restarted. What your `update_script` does with the same files does
not matter to this. An update places exactly the new set: a file it no longer brings is
removed, and an update without `devices` removes everything. The uninstall removes exactly
what was placed and restarts rfd.

**The checks.** One failure refuses the whole set, nothing changes, and the install's output
says why:

- only the direct entries of `rftypes`, `images/50` and `images/250`; file names of letters,
  digits, `_`, `.` and `-` ending in `.xml` or `.png`; regular files only, no links;
- at most 2 MiB per description, 1 MiB per picture, 1 MiB for the `devdb` file, 2048 files and
  64 MiB in all;
- each description well-formed XML in its declared encoding (UTF-8 or ISO-8859-1), with the
  root element `<device>` and at least one supported type;
- **no type id and no model id** (the parameter at index 10.0, size 2.0 of a supported type)
  that another description in `/firmware/rftypes` already claims, the image's or another
  addon's. Your own descriptions for several firmware versions of one device may share them;
- no file name that is already there and not yours: an image file, another addon's file, or
  one put there by hand. An addon that replaces another addon's device files installs only
  after that addon is uninstalled;
- pictures are PNG files;
- database entries only for types that neither `DEVDB.tcl` nor another addon describes, each
  path `/config/img/devices/<size>/<name>.png` with the size 50 or 250. An entry whose
  pictures are neither yours nor the image's is left out.

**What you need not do any more:** remount `/`, link or copy into `/firmware/rftypes`, patch
`DEVDB.tcl` or `webui.js`, copy pictures into `/www`, stop and start rfd. The addon can stay
confined, and an addon that only brings device data needs no process: `"runtime": {}` and an
rc.d script that answers `info` and `uninstall` and does nothing for `start` and `stop`.

The Interfaces page lists which addon added how many descriptions and pictures. A root addon
may still write into `/firmware/rftypes` itself. openccu-lite up to `2.1.0-dev.0`, the CCU3 and
OpenCCU ignore the key; an addon that runs there as well keeps its CCU code for those systems.

### An addon that provides an interface

An addon can be an interface process of its own, beside `rfd` and `HMIPServer` (from `2.0.0`):
virtual devices, a bridge to another system, logic that shows as devices.

```json
"runtime": {"daemon": true,
            "rpc_interface": {"name": "Logic", "port": 31310},
            "api_scopes": ["meta:interface"]}
```

- **What the addon speaks:** the interface processes' XML-RPC on `127.0.0.1:<port>`: `init`,
  `listDevices`, `getDeviceDescription`, `getParamsetDescription`, `getParamset`, `getValue`,
  `setValue`, `putParamset`, `ping`, and towards every client that called `init` the
  callbacks `newDevices`, `deleteDevices` and `event`, as a `system.multicall`.
- **What the system does:** it lists the interface in `InterfacesList.xml` under `name` while
  the addon is installed and switched on, and removes the entry at the uninstall, together
  with the names of its devices. lite-rpc offers it like the radios' interfaces: the calls,
  the event stream, and the state store, which keeps every datapoint of it.
- **`name`:** letters, digits, `_` and `-`, 2 to 32 characters, starting with a letter, and none
  of the system's own (`BidCos-RF`, `HmIP-RF`, `VirtualDevices`, `CUxD` and the like). A name
  another addon declared first is left out and logged.
- **`port`:** 1024 to 65535, on the loopback only. **Choose one below 32768**: the range above
  it is handed out to outgoing connections, and one of them may hold the port when the addon
  starts.
- **Names:** the scope `meta:interface` lets the addon name its own devices and nothing else
  (`POST /api/meta/v1/interfaces/<name>/objects:bulk`, names only).
- **What your interface should do:** a device per object with a channel `:0`, as every
  Homematic device has one, and its value channels; `INTERFACE` in the device descriptions;
  answer `init` with `newDevices` for what the client's `listDevices` lacks, as rfd does;
  `newDevices` and `deleteDevices` when objects come and go. The radio methods
  (`listBidcosInterfaces`, `getServiceMessages`) may answer a fault or an empty list.

Two things observed with `HMIPServer` as a client of such an interface (openccu-lite `2.0.0`):

- **`HMIPServer` reads `InterfacesList.xml` only when it starts** and calls `init` on every
  interface in it then. An interface that appears later, with an addon installed after the
  boot, gets no subscription from it until it restarts. After `init` it makes no calls to the
  interface, and its callback address does not depend on yours. So keep your subscribers
  across your own restarts, and do not wait for an `init` that may not come.
- **Its `system.multicall` parser takes one form only:** each call a struct whose **first**
  member is `methodName` with an **untyped** value (`<value>event</value>`), then `params`,
  where typed values are fine. For `<value><string>event</string></value>`, or `params` first,
  it answers HTTP 200 with an empty body. Write your multicalls in that one form and every
  client takes them.

### An addon's own timers

An addon that runs jobs on a schedule (a sync, a report) keeps timers of its own (from
`2.0.0`), instead of a crontab line or a loop in its daemon:

```json
"runtime": {"bin": "bin",
            "timers": {"exec": "my-job", "args": ["run"]},
            "api_scopes": ["timers:addon"]}
```

- **The addon hands over the schedule, the system renders the service.** A run is
  `/usr/local/addons/<id>/<bin>/<exec> <args…> <name>`, as the addon's user, with the
  confinement of its unit, no capability, and limits on memory and run time. `exec` is a file
  name in the `bin` directory, which is root's, so a timer can never be made to run a file
  the addon's user replaced. Without `bin` the manifest is refused.
- **The routes** are `/api/system/v1/addon-timers` (list, `PUT`, `DELETE`, `…/run`, `…/stop`,
  `…/enable`, `…/disable`), reached with the addon's own API token only. The units are
  `local-<id>-<name>`, at most 32 per addon. An id with a dot or an upper-case letter cannot
  keep timers.
- **`timer` in the `PUT`** is the `.timer` text, from a closed list of directives
  (`OnCalendar=`, `Persistent=`, `RandomizedDelaySec=` and the like; no `Unit=`). Write it as
  the Services page's form does (`Description=<id>-<name>`, `OnCalendar=hourly` or `*-*-*
  HH:MM:00`, `Persistent=true`) and it opens there as its schedule. A person may edit it
  there: read it back before you overwrite it, and leave `timer` out of a change that is not
  about the schedule.
- **"Manual only" is the timer disabled, not deleted:** a disabled timer keeps its files, and
  `…/run` still works.
- A run that needs a parameter the fixed command line cannot carry (a dry run) leaves a
  request file in `/run/addon-<id>/` for the job to pick up.
- **`runtime.read_addon_data: true`** lets a timer name installed, confined addons in `read`;
  its service then runs with those addons' groups besides its own, and can read what they
  keep group-readable: data and configuration, tokens and passwords in it included. The
  Addons page says so. It is meant for an addon that copies or backs up what the user points
  it at.
- Declare `timers:addon`, not `system:write`, for this: `system:write` makes a timer a root
  unit.

The reference is `runtime.timers` in
[manifest-format.md](https://github.com/openccu-lite/occulited/blob/master/docs/manifest-format.md)
and the `/addon-timers` routes in
[system-api.md](https://github.com/openccu-lite/occulited/blob/master/docs/system-api.md).
[lite-addon-sync](https://github.com/openccu-lite/lite-addon-sync) is a worked example.

## Logs, backups, firewall, updates

- **Logs.** Everything your unit writes to stdout and stderr lands in the journal as
  `addon-<id>`, and so do `logger -t <tag>` lines. There is no `/var/log/messages` to grep.
  - Log to stdout or `logger`, and don't write log files that grow on the SD card.
  - Keep the daemon's output. A `start` (or a supervising loop) that sends the daemon's stdout
    and stderr to `/dev/null`, as is common on a CCU where `run-parts` discards them anyway,
    leaves the journal without a line of it. Inside the unit, let them through.
  - Your settings page cannot run `journalctl` as the addon user. Link the system's log page
    (`/system/log?unit=addon-<id>`) or read `GET /api/system/v1/log` with a `logs:read` token.
- **Backups** are OpenCCU's `createBackup.sh` and honour `.nobackup` ([06](06-system-integration.md)):
  the contents of a tagged directory are left out, as on a CCU. After a restore an addon whose
  program was in such directories comes back with its settings and data but without its program.
  - From the images after `1.0.0-dev.30` such an addon is **not started**: the unit's
    `ExecCondition` skips it (inactive, not failed, one journal line) when the rc.d script behind
    the wrapper is missing or points to nothing, or when every tagged program directory holds
    nothing but its tag (`tmp`, `cache` and what is under `var` do not count).
  - The Addons page and Status say "installed before the restore; reinstall it", with a
    *Reinstall* button where the catalogue knows the addon. Nothing is reinstalled
    automatically.
  - So tag your **program** directories, never the ones with settings or data. An addon that
    wants its program in every backup leaves its directories untagged (RedMatic's
    `ccuBackup: full` does).
- **Addon data in the backup** (from `2.0.0`). The backup is a tar of `/usr/local`: data outside
  it (a database on a USB stick) is never in it, and a live database inside it is copied while
  the addon writes, so the copy can be torn. The manifest's `backup` block closes both:

  ```json
  "backup": {"hook": "bin/backup-snapshot", "staging": "var/backup",
             "timeout": 120, "size_hint_mb": 50, "restore": "bin/backup-restore"}
  ```

  - **`hook`** runs before every backup's tar (a download, *Back up now*, the nightly run), as
    the addon's user with the unit's confinement, in the addon's directory, bounded by
    `timeout` (10 to 1800 s, 120 by default). It writes a consistent copy of the data into
    `staging` (SQLite: `VACUUM INTO`) and exits 0. The paths are relative to
    `/usr/local/addons/<id>`.
  - **`staging`** is created by the hook and **emptied by the system after every backup**, so
    neither program may lie in it and nothing else belongs there.
  - **A failed or timed-out hook never stops the backup.** The backup is made without that
    addon's snapshot, and the Backup page and a Status warning name it.
  - **`size_hint_mb`** is shown on the Backup page. Up to 100 the addon's snapshot is on by
    default, above it is off until the user switches it on. The user's choice stands.
  - **`restore`** runs before every start of the unit, as its user. With a snapshot in
    `staging` (after a restore) it puts the data back, unless the data at its place is newer,
    and empties `staging`. With nothing there it does nothing, which is every ordinary start.
  - The live data may then sit in a `.nobackup` directory, or on the stick, which the backup
    never reads.
  - **A trap after the system's update:** an addon that was installed before the system knew
    the block has no hook and no `restore` step until the addon itself is installed again.
    Do not judge by the system's version whether your hook runs.
  - A CCU3 and OpenCCU run no hook. Write a snapshot into the tree yourself there (a nightly
    cron job), so the CCU's own backup carries a copy at most a day old.
- **Backup targets an addon provides** (from `2.0.0`). An addon can offer places for the
  system's backup, a cloud account or a bucket, which then appear under *Add target* on the
  Backup page like a share or an SSH server:

  ```json
  "backup": {"targets": {"protocol": 1,
                         "label": {"de": "Cloud-Speicher", "en": "Cloud storage"},
                         "setup": "/addon-settings/<id>#accounts"}}
  ```

  - The addon's daemon serves six HTTP calls on a Unix socket,
    `/run/occulite/backup-targets/<id>/target.sock`: `info`, `test`, and `put`, `list`, `get`
    and `delete` of files. The system makes the socket's directory before every start of the
    unit; the daemon binds the socket, sets it to `0666` and accepts only peers whose uid
    (`SO_PEERCRED`) is `occulite`'s or root's.
  - Schedule, retention, encryption, history and restore stay the system's. The addon is the
    transport: it gets bytes, never a path, needs no scope and no token, and **only ever gets
    encrypted backups** (`*.sbk.age`).
  - A `backup` block may carry `targets` alone. An older system refuses such a block and
    installs the package as if it had no manifest, so declare `requires.lite` with the first
    version that knows it.
  - `occulited -backup provider-check <addon> <destination> <folder>` exercises a provider for
    your own tests. The contract is
    [backup-provider.md](https://github.com/openccu-lite/occulited/blob/master/docs/backup-provider.md).
- **Firewall.**
  - occulited owns it: one rule list, on a fresh system with the default policy DROP; the web
    ports, and SSH while it is enabled, are open from local networks.
  - Declared ports appear as switches, closed until the user opens them.
  - A confined addon cannot change the firewall. Show the state if you like, and tell the user
    where to open the port.
  - A manifest declares single ports or ranges, each with its protocol
    ([above](#the-manifest-and-the-catalogue)). mDNS (UDP 5353 from the local networks) is
    open on every system and needs no declaration.
- **monit and cron.** There is no monit; systemd tracks the unit. crond reads
  `/usr/local/crontabs/root` and runs as root, so keep scheduling inside the addon, or use the
  addon's [own timers](#an-addons-own-timers).
- **Updates.** Installs and updates go through the catalogue, which runs your own
  `update_script`.
  - **Hide your own self-updater on openccu-lite** ([07](07-updates-and-releases.md)). It
    bypasses the unit and the ownership steps. Show a line pointing to the system's Addons page
    instead, and answer your update CGI's start command with 403 there. Set `ui.own_updater`
    for a release that still carries one.
  - `Update:` and your `update_check.cgi` may stay. The system's own update check runs when the
    user asks, or daily when the user switched that on.

## Not final yet

As of `2.1.0-dev.2`, these may still change:

- signed releases, and catalogue installs refused without a valid signature.

Build against what is described above as current, and check this chapter again before a release.
