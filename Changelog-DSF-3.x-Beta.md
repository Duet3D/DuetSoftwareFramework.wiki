Version 3.7.0-beta.3 (changes since 3.7.0-beta.2)
==============

Upgrade notes:
- `SubscribeInitMessage` has new `Verbose` and `Obsolete` flags but the IPC protocol version stays at 13, because clients that do not set them behave exactly as before

New features:
- Object model subscriptions can ask for verbose and obsolete fields using the new `Verbose` and `Obsolete` flags of `SubscribeInitMessage` or the `verbose` and `obsolete` query parameters of the WebSocket endpoint. RRF is only asked for those fields while a subscriber wants them
- Added `GetFileList` request that returns part of a directory listing to the firmware, so the Files menu of an attached 12864 display works in SBC mode

API changes:
- Added `MainBoard` and `ExpansionBoard` so that mainboard-only and expansion-only fields no longer sit on every `Board`
- Added `ModelUpdateScope` to tell object model updates which missing properties may be reset to null

Object model changes:
- Added `sensors.probes[].loadCell` for load cell probes, holding `force`, `gramsPerCount`, `preload` and `preloadWindow`, plus `loadCell` as a new `ProbeType`
- Added `sensors.filamentMonitors[].agc` for rotating magnet filament monitors
- Added `sensors.filamentMonitors[].filamentPresent`

Changed behaviour:
- Object model queries no longer ask RRF for null values, they are reconstructed from the properties missing in the response
- Stable versions are packaged from Release binaries
- Replaced most mutual exclusion locks in `DCS` with an allocation-free async lock
- Code parsing no longer takes object model read locks, the machine mode and Marlin emulation state are mirrored into lock-free fields instead
- The object model documentation on the RRF wiki is regenerated automatically by CI and notes that obsolete fields can be queried using the `o` flag

Bug fixes:
- `sbc.cpu.hardware` was null on 64-bit kernels that no longer report a Hardware line in `/proc/cpuinfo`
- Pooled codes kept the reply log level of their previous run, so replies could be logged at a stale level or not at all
- Software update failures reported a cancellation instead of the actual error
- `model.json` was missing `agc` and `filamentPresent` for rotating magnet filament monitors
- Uploaded file names lost plus signs and percent escapes because catch-all route parameters were decoded a second time (#159)
- Error messages from `DuetPiManagementPlugin` were prefixed with the code twice
- `install-dsf.sh` always reported success because its exit status came from the trailing echo

Version 3.7.0-beta.2 (changes since 3.7.0-beta.1)
==============

New features:
- Added optional `NativeAOT` builds via the `AotPublish` property (off by default), a container to cross-build for `linux-arm`, `linux-arm64` and `linux-x64`, and a `--aot` packager option that drops the `duetruntime` dependency
- Added `SetWifiCountry` to set the WiFi regulatory domain
- Added optional key path filters to `GetObjectModel`
- Software upgrade progress is reported during `M997 S2`, including installs from `.deb` or `dsf-update.zip` files; `DuetPiManagementPlugin` reports the configured package feed as plugin data
- Added `IpcJsonBufferSize` setting to configure the IPC receive chunk size
- Added `README` files to the NuGet packages

API changes:
- Bumped the IPC protocol version to 13
- Removed `SetObjectModel`, `LockObjectModel` and `UnlockObjectModel`; `PatchObjectModel` is now the only object model writer and locks itself internally
- Added a generated model descriptor API for reflection-free property enumeration and get/set by name
- Added `ConfigureAwait` to further public APIs
- `DuetSharedLibrary` no longer ships XML documentation

Object model changes:
- Added `boards[].timeout`, `move.currentMove.filePosition` and `state.restorePoints[].gCommandNumber`
- Added `sbc.upgrade` with `message` and an optional `progress` value while a software upgrade is running

Changed behaviour:
- Replaced `ImageSharp` with an internal PNG encoder because it requires a paid license key as of v4.0; icon pixel data is only decoded when the thumbnail content is requested
- Replaced `System.Device.Gpio` and `System.Device.Spi` with native drivers
- Greatly reduced GC pressure and IPC allocations across `DCS` (chunked JSON reads, pooled buffers, gathered writes, source-generated log messages) and `DCS` now runs with `SustainedLowLatency`
- Reduced reflection use across the object model pipeline
- Max code buffer space per channel is computed dynamically, which greatly improves throughput when simulating files with only one motion system
- Migrated `DuetWebServer` to minimal APIs and the slim host builder
- Regex settings are plain patterns now (existing configuration files are migrated) and configured lists replace the defaults instead of extending them
- Removed `SocketPollInterval`; dead peers are detected when a new plugin service registers
- Network protocol initialization runs in parallel and no longer aborts plugin start-up when one service is unavailable
- `M997 S2` and system package installations run in their own transient systemd units (`dsf-update` and `dsf-package`) so they are no longer terminated when the upgrade replaces the services that started them; `systemctl status dsf-update` reports whether one is still running
- Removed the `KillMode` override from `duetpluginservice-root`, so child processes started by root plugins are stopped together with the service; plugins that need work to outlive a service restart must run it in their own systemd unit
- Improved error messages in USB mode, added a delay between USB reconnect attempts, and the transfer phase is reported on SPI disconnect
- More robust pre/post install scripts when systemd is not running
- Updated NuGet dependencies to the latest versions

Bug fixes:
- Fixed a deadlock in the plugin subsystem
- Fixed IAP updates over USB and bad responses when exchanging headers
- `M997` could be cancelled prematurely returning an invalid error message
- `M997 S2` reported success when the update had failed
- `M997 S2` was silently ignored when `DuetPiManagementPlugin` was not running
- `M997 S0:2` was not handled by `DuetPiManagementPlugin`
- `install-dsf.sh` was invoked by name although it is not on `PATH`
- `M999` replies were lost because `DCS` stopped before they reached the clients
- Fixed exceptions being sent as success responses in the code stream and on malformed JSON
- Fixed expression evaluation of enums to use their JSON name
- Fixed `CodeInterception` waiting for a pulse from a terminated processor
- Truncated icon thumbnails yielded garbage pixels instead of being rejected
- `PluginManager` re-serialized plugin data instead of printing it raw
- `CodeStream` was packaged into `duetruntime` instead of `duettools`
- A locally modified configuration file prevented unattended upgrades of the DSF packages
- Leftover plugin processes were killed by PID after the process had already exited
- Improved logging behaviour on failed start-ups

Version 3.7.0-beta.1 (changes since 3.6.3)
==============

New features:
- Migrated all projects to `.NET 10` (dropped `.NET 9` support)
- Completely overhauled `DCS` architecture using proper hosted services (dependency injection)
- Migrated all projects to `System.CommandLine` for better parameter parsing
- Added support for `SBC` mode over `USB`; communication method (`USB`/`SPI`) is now reported via the object model
- Added support for `M581.1` (event triggers) with SBC-side fields
- Added support for `M36.2`
- Added support for explicit line numbers
- Added support for the `ADS131` temperature sensor
- Improved pause handling with two motion systems
- Greatly improved code and expression parsers, including decimal-place support when evaluating expressions (#192)
- Secure delete request forwarded to `RRF`
- Added `DSF_SOCKET_PATH` environment variable to override the socket location
- Added a way to flag when plugins have fully started (`NotifyPluginStarted`)
- Plugin `www` files are now installed via symlinks
- Plugin IDs are now case-insensitive

Object model changes:
- Added `inputs[].currentFile`, `move.axes[].stepPos`, `job.timesLeft.toPause`
- Added new feedforward fields and position reporting for pulsed filament monitors
- Added `bedHeaterMapping` and `chamberHeaterMapping`
- Added `pressAdv`; deprecated `pressureAdvance`
- Made `move.extruders[].rawPosition` obsolete and removed obsolete keys from `move.shaping`

Changed behaviour:
- Increased CPU and IO scheduling priority for `DCS`
- Changed the `DuetAPIClient` namespace layout and added `ConfigureAsync` to all public APIs (source-breaking for API consumers)
- More robust postinst scripts; install scripts no longer prompt for a password via `systemctl`; explicit `dsf` user group assignment on upgrade
- `rr_model`/`M409` omit null values unless `F"n"` is given

Bug fixes:
- Fixed axis re-racking in certain situations, UTF-8 BOM handling in footers, and thumbnail offset/overflow bugs
- Fixed `M552 S1` for Ethernet profiles/NetworkManager, `M586 P0 Rnnn`, `M589`, resume after pause, `M226` pause offsets, and an `M0`-at-end-of-file regression
- Numerous plugin-service stability and startup fixes

Version 3.6.2-beta.1 (changes since 3.6.1)
==============

New features:
- Added support for ADS131 temp sensor
- Explicit line numbers are now passed to RRF and included in every JSON response if present

Bug fixes:
- Don't allow `systemctl` to ask for passwords in the pre/post upgrade scripts
- Fixed case of `SDinfo` in M39 JSON response
- Bug fix for `M589` (set up WiFi hotspot)
- Changed `M552` to disable NM interface only is there is an active profile

Version 3.6.0-beta.4 (changes since 3.6.0-beta.3)
==============

API changes:
- Improved default AppArmor profile for plugins so that `env` can be used

Bug fixes:
- Fixed support for more than 9 axes
- Fixed issue handling modules with no version number and improved Python dependency install script (thanks @stuartofmt)
- Allow anonymous MQTT configurations and made M586.4 C, K, U parameters optional
- Fixed bug where observable collections (like `state.messageBox.choices`) did not fire update events

Version 3.6.0-beta.3 (changes since 3.6.0-beta.2)
==============

API changes:
- `pip` install script used for Python plugins can handle a more comprehensive range of packages including packages hosted via `git`
- HTTP client library has a new optional `RetryDelay` setting (comparable to `AJAX retry delay` in DWC)

New features:
- IP address of the SBC can be used on 12864 displays

Changed behaviour:
- `M38` computes the CRC32 checksum instead of the SHA1 hash following the new RRF implementation

Bug fixes:
- `M28` and `echo` commands didn't create the corresponding directory path if necessary
- `M470`-`M472` were not working as expected
- BME pressure and humidity sensor types were incorrect
- Fixed `echo` output of plain driver ID values

Version 3.6.0-beta.2 (changes since 3.6.0-beta.1)
==============

New features:
- Added `M20 C` and `rr_file{s/list}` max parameters
- Added support for `<fileinfo>.customInfo` via `";customInfo"` comments in G-code jobs
- Volume label of external drives is reported in the object model where applicable

Changed behaviour:
- Change data type of minor command fraction (#209)
- Allow user-defined macros to be parsed as well by `fileinfo` requests
- Made CORS check for WebSockets stricter
- Priority codes are preferrably sent to idle channels with the same firmware emulation

Bug fixes:
- Changed M20 S1 to behave like in RRF
- Prioritise `M292` to allow custom codes that create blocking message boxes
- Fixed `M99` support within system macros
- Added missing slashes to ends of default directories
- `M32`/`M37` could override the file being printed (#206)
- Fixed JSON handling of some OM types and of abstract int/float properties
- Fixed type of outgoing update codes (#204)

Version 3.6.0-beta.1 (changes since 3.5.3)
==============

New features:
- Upgraded base from .NET 6 to .NET 8
- Implemented high-performance JSON (de-)serialization in all areas using (custom) source generators
- .NET applications using DSF 3.6 libraries can be trimmed and/or AOT-compiled
- `M111` can be used to change DCS logging parameters during runtime (see also [M111 docs](https://docs.duet3d.com/User_manual/Reference/Gcodes#m111-set-debug-level))
- Added MQTT support

API changes:
- Added new IPC command to rewrite codes being intercepted
- Python plugins are now installed installed in their own venv (thanks @stuartofmt)

Version 3.5.0-beta.4
====================

New features:
- Added new pip install script that also checks for built-in modules (thanks stuartofmt)
- Added support for standalone mode HTTP session keys to DuetHttpClient library
- SSID is now reported in network.interfaces[] if applicable
- Added new HTTP endpoint /machine/model as an alternative to /machine/status

Changed behaviour:
- Introduced new "sbc" root key in favour of deprecated state.dsf... properties
- Removed httpEndpoints root key in favour of sbc?.dsf.httpEndpoints
- Open message boxes are automatically closed in the DSF OM when the controller is disconnected

Bug fixes:
- Fixed potential deadlock caused by code interceptors
- G2/G3 may be repeated as well like G0/G1 in Fanuc mode
- Fixed removal of plugin www files on upgrade/uninstall
- M550 did not update /etc/hosts causing potential problems if no network interface was active
- SBC values in variable indices were not substituted in set command
- Line numbers could be off when handling exceptions from codes
- Fixed issue where missing DNS servers could crash DCS
- Fixed file enumeration in DuetPiManagementPlugin plugin manifest
- Race condition could lead to macro filestream being disposed twice causing potential crash of DCS
- Added missing variable declaration to DSF build script
- Fixed expression queries of plugin values

Version 3.5.0-beta.3
====================

New features:
- Added `recursive` parameter to HTTP file/directory delete request
- Added recursive delete functionality for RRF delete requests
- Added support for `M472` (delete file or directory)

Changed behaviour:
- Removed obsolete `move.workspaceNumber` field

Bug fixes:
- Fixed parameter parsing for values consisting of special number formats
- Fixed event log support via `M929`
- `ok` was not output after DSF error messages potentially upsetting Repetier Server
- Sometimes code pipeline elements could be marked busy incorrectly leading to potential deadlocks

Version 3.5.0-beta.2
====================

New features:
- Added support for custom array variables and for assigning individual items
- `echo` can be used to append contents to a file without `NL` (aka `echo >>>"file" "data"`)

Changed behaviour:
- Code parser is much more sensitive to invalid code parameters
- Error messages from macros/job files are more condensed to get closer to messages from RRF
- When a code cannot be read (i.e. code input is interrupted), the file is aborted immediately

API changes:
- Flush IPC command can be optionally used to synchronize both file streams
- Enabled `Nullable` type checks throughout DSF projects
- Added support for `null` parameter values (e.g. `X` in `G28 X`)
- Consolidated API exception classes in DuetAPI library
- Changed async code parser to use `Stream` type instead of `StreamReader`
- ObjectModel patch API commands only work in non-SPI mode

Bug fixes:
- Fixed support for M0/M1/M2 as well as underscores in variable names
- Added work-around for non-conform rr_upload requests with invalid content type
- Fixed type of `tools[].feedForward` and corrected default `sensors.probes[].travelSpeed` value
- Fixed support for `update.sh` in update packages (`dsf-update.zip` which requires `RootPluginSupport`)
- Updated `stat` import to add support for recent kernels (thanks Loïc)
- Removed obsolete OM assignment from Job processor
- When a too long code was attempted to be serialized, DCS crashed
- Fixed DateTime encoding

Version 3.5-b1
==============

Upgrade notes:
- You MUST be on RepRapFirmare 3.5-b1 in order to process jobs. It will NOT work with 3.4.5 or older!
- The `scanner` key has been removed from the object model. It is no longer supported

New features:
- Executing codes do not need an individual task any more, instead they are now handled by a new pipeline architecture
- Added support for two file channels, new message box types, and many other improvements made in RRF
- Rewrote much of the meta G-code expression pre-parser and added ability to define custom functions (not yet available via API)
- Added `rr_` compatibility layer to DuetWebServer (HTTP calls in standalone mode)

Bug fixes:
- Code parser could terminate strings too early
- Fixed issue when parsing the end of a file where a multi-byte character could introduce position offsets leading to errors

Version 3.4-b7
==============

Upgrade notes:
- It is recommended to disable the `rsyslog` service on DuetPi installations to prevent excessive growth of log files. To do this, run the following command in a Linux terminal: `sudo systemctl stop rsyslog && sudo systemctl disable rsyslog`
- There is a new SBC permission for webcam access. To allow DSF plugins to access the webcam(s), you must run `sudo gpasswd -a dsf video` once

New features:
- Added support for build times generated by REACTOR slicer
- Upgraded .NET framework to v6

Bug fixes:
- PrusaSlicer print requests were dropped due to incorrect content type (DWS expects `text/plain` but gets `application/x-www-form-urlencoded`)
- On some setups the periodic updater task locked the object model for 1.5s causing print artifacts due to slow SPI communication
- `M999` from a macro file could hang with DuetPiManagementPlugin enabled
- Quoted characters were incorrectly treated in keyword arguments
- Multiple filament usages from a single-line comment were not properly parsed
- Error handling for file lists wasn't working as expected
- Only up to 9 axes could be configured
- Parameter letters were always converted to upper-case

Version 3.4-b6
==============

New features:
- Number of glitches on the TransferReady pin are now recorded for diagnostics
- DCS uses proper return codes and saves the error reason on startup to `/run/dsf/dcs.err`
- DWS forwards the DCS start error to DWC if it is available

Changed behaviour:
- Plugin service notifies systemd about start after plugin manifests are loaded
- Default UNIX socket for DSF now points to `/run/dsf/dcs.sock` rather than to `/var/run/dsf/dcs.sock` (`/var/run` is usually symlinked to `/run`)
- Removed special heightmap code from DSF so that RRF can now read and write heightmap files on its own

Bug fixes:
- DCS could complain about plugin services if they terminated during shutdown
- systemd services for DuetPluginService did not wait for processes to start
- Some expression values like DateTime, ULong, and Null were not supported by DSF
- Web server took a few seconds to stop if a WebSocket client was connected
- Noise on the TfrRdy pin could make DCS get out of sync with RRF after updating the firmware (only in `NoTerminateOnReset` mode)
- DCS could send invalid collection values in patch mode
- DuetHttpClient did not reconnect under certain circumstances
- G-code filenames starting with digits (but not paths like `0:/gcodes/`) could cause exceptions
- If the first or last G1 Z parameter were an expression, the file info may not be parsed

Version 3.4-b5
==============

Changed behaviour:
- `config-override.g` is now written by RepRapFirmware
- Removed unused `return` command from API keywords
- Removed deprecated `CodeResult` class from API
- Added new `-c` parameter to ModelObserver to confirm receipt of data
- Added new `Keyword` code type to DSF API

Bug fixes:
- Automatic firmware update during unattended updates did not work
- Automatic expansion board updates did not wait for completion
- Fixed problem where subscribers received only cached model patches
- Under certain circumstances macro files could be stopped too early (thanks Andy)
- Pausing job files was not working if RRF reported no file position
- `boards[].mcuTemp`, `boards[].v12`, and `boards[].vIn` were not nullable
- Default firmware directory in the object model was wrong
- JSON responses in subscriber patch mode were not necessarily live
- M505 did not lock the movement before changing the sys directory
- Local variables were not deleted when their scope was released
- M105 did not output a NL at the end of Marlin-compatible replies

Version 3.4-b4
==============

New features:
- Added HTTP password protection (M551) using new `/machine/connect` and `/machine/disconnect` endpoints
- Implemented new class library for remote management of Duets in standalone or SBC mode
- Added new HTTP endpoint /machine/noop to keep HTTP sessions alive on demand
- Added support for pausable macro files (see `M98 R1`)

Changed behaviour:
- Filament management is now done exclusively by RRF
- List of plugins to start on boot is only written when individual plugins are started or stopped

Bug fixes:
- Pausing near the very end of a job file did not work
- Single quotes in string parameters to convert letters to lower-case were not supported
- Keyword results were not properly logged (like from `echo` or `abort`)
- Under certain conditions messages in conditional blocks were not output instantly
- M997 did not accept the P-parameter to override a firmware filename
- Some log calls did not check for `null` messages

Version 3.4-b3
==============

New features:
- Implemented file redirections of the `echo` command (see [here](https://duet3d.dozuki.com/Wiki/GCode_Meta_Commands?revisionid=HEAD#Section_Echo_command))
- Added support for new `InvalidateChannel` command allowing plugins to cancel already queued codes and files

Bug fixes:
- Resolved race condition for M0/M1 which could cause stop.g to be executed instead of cancel.g
- Fixed an exception that could occur when codes were cancelled and their result was combined
- Under certain conditions paused prints could not be cancelled properly

Version 3.4-b2
==============

New features:
- Plugin manager can now be used to reload specific plugin manifests
- Plugin manager may be used to query the installation/runtime status of plugins
- Added new `cancelling` item to `state.status` enum
- Subscribers and code stream clients can define what messages they want to receive
- Added support for array expressions
- DuetPiManagementPlugin now supports (un-)mounting of devices via `M21`/`M22`

Changed behaviour:
- Web server only sends messages with HTTP target to web clients

Bug fixes:
- When RRF reset, DCS could terminate when trying to clear the global variables
- Expression parameters were incorrectly serialized
- Certain UTF-8 strings could be truncated when sent to RRF
- Fixed race condition when attempting to save updated filament mapping
- `GetFileInfo` requests attempted to parse non-GCode files
- M-codes could have G-parameters, now only T-parameters are permitted
- Functions with more than one parameter were not working in `echo` commands

Version 3.4-b1
==============

New features:
- RRF v3.4-b1 and newer can now read and write files on the SBC

Changed behaviour:
- Replies from macro files are output immediately as they are generated (like in standalone mode)
- Codes starting macros do not collect the results from the sub-macro codes any more (like in standalone mode)
- SPI link timing is not controlled by DCS any more, instead RRF does this (see also M576)

Bug fixes:
- Variable names could not contain underscores

Version 3.3-b3
==============

Compatible versions:
- RepRapFirmware 3.3-b3
- DuetWebControl 3.3-b3

New features:
- Added support for variables in G-code files (`global`, `var`, `set`)

Changed behaviour:
- Added fallback to `directories.system` if firmware files cannot be found in `directories.firmware`

Bug fixes:
- Tilt factors for delta kinematics were off in config-override.g
- M0/M1 didn't cancel already queued file codes
- Truncated tool lists are now fetched using multiple queries

Version 3.3-b2
==============

Compatible versions:
- RepRapFirmware 3.3-b2
- DuetWebControl 3.3-b2

Changed behaviour:
- Changed file format of the new plugin manifest
- Layers code is no longer compatible with previous versions
- Emulation is always applied to results from code interceptors
- The DSF-only keyword `return` is now obsolete and will be removed from a future version (unless support for it is added to RRF)

Bug fixes:
- Updated regular expressions for various slicer formats
- SBC permissions for third-party plugins were not properly enforced
- When DCS failed to start too many times in a row, it remained disabled
- DPS didn't (de-)serialize string dictionaries properly

Known issues:
- Variable support isn't implemented yet, this is TBD in 3.3-b3

Version 3.3-b1
==============

Compatible versions:
- RepRapFirmware 3.3-b1
- DuetWebControl 3.3-b1

Changed behaviour:
- Plugin support in DSF is fully implemented
- DuetWebServer notifies systemd when it has started like DuetControlServer does
- `M999` is only prioritized from text inputs if it is intended for the main board
- New configuration file `dsf-config.g` is automatically executed when DCS and third-party plugins have been started
- CodeConsole application uses Telnet G-code channel instead of SBC

Known issues:
- `network.interfaces[].speed` does not work for WiFi adapters on the Pi (see https://github.com/dotnet/runtime/issues/47777)

Version 3.2-b4
================

Compatible files:
- RepRapFirmware 3.2.0-b4
- DuetWebControl 3.2.0-b4

Changed behaviour:
- DCS service is now started via sysinit.target instead of basic.target so that config.g is processed faster on boot
- Thumbnails from PrusaSlicer are now parsed (thanks Sindarius)
- M500 writes new heater tuning parameters to config-override.g
- In Marlin emulation "ok" responses are only sent when the line is complete

Bug fixes:
- Codes could be sent to code interceptors in the wrong order
- M21 (P0) returned an error message breaking Octoprint support
- Under certain circumstances some object model keys were not updated on initialisation
- DCS service didn't have permission to change the datetime
- Print times with decimal places were incorrectly parsed
- When the controller was reset or updated, an extra data transfer was performed

Version 3.2-b3
================

Compatible files:
- RepRapFirmware 3.2.0-b3
- DuetWebControl 3.2.0-b3

Changed behaviour:
- DCS is now explicitly notified about closed messages and files (hence no longer compatible with 3.2-b2)
- CodeConsole utility allows evaluation of expressions using `eval <expression>`

Bug fixes:
- When certain G-code inputs were disabled, the DSF API threw NullReferenceExceptions
- When the heaters contained null items, no config-override.g could be writen
- When the move compensation type was set to none, the heightmap file was not reset
- Starting macro files could cause out-of-order execution and stack underruns
- Sometimes the object model wasn't fully updated after a disconnect

Version 3.2-b2
================

Compatible files:
- RepRapFirmware 3.2.0-b2
- DuetWebControl 3.2.0-b2

Changed behaviour:
- runonce.g is no longer processed before config.g to match RRF's behaviour
- Increased SPI protocol version due to slight changes for the new Linux task in RRF

Bug fixes:
- Added missing "Starting" item to the MachineStatus enumeration
- M112/M999 were executed out-of-order when read from files
- Sometimes in print files codes invoking macro files could crash DCS
- Aborted macro files did not cancel codes properly
- Comments following codes directly without a whitespace could cause parsing errors

Version 3.2-b1
================

Compatible files:
- RepRapFirmware 3.2.0-b1
- DuetWebControl 3.2.0-b1

Changed behaviour:
- Permissions are now required for DSF commands for executables running in `/opt/dsf/plugins`
- Simulation times are automatically written to G-code files
- Increased API level due to object model changes
- Renamed namespace `DuetAPI.Machine` to `DuetAPI.ObjectModel` and `MachineModel` to `ObjectModel`
- DSF processes are now running as their own `dsf` user

Bug fixes:
- DCS service file contained an invalid CPU priority
- Event logging via M929 was not working
- Macro files with an unknown start code were not properly cancelled by M99/M292 P1

Known issues:
- Security permissions are not enforced via AppArmor yet (and they are still subject to change)
- Package dependencies are not yet installed when a plugin is installed
