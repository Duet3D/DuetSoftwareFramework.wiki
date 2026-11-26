Version 3.6.5 (in preparation, changes since 3.6.4)
=============

Compatible versions:
- RepRapFirmware 3.6.5
- DuetWebControl 3.6.5

API changes:
- `InstallSystemPackage` and `UninstallSystemPackage` require the `ServicePlugins` permission instead of `SuperUser`. They remain disabled unless `RootPluginSupport` is set
- Codes sent with the `Code` command or returned by a code interceptor with `Rewrite` are checked for the limits of the code parser, 255 characters of keyword argument and 255 parameters. A `Code` command beyond them fails with a `CodeParserException`, and a rewritten code beyond them ends the intercepted code with that error

Changed behaviour:
- `M559` and `M560` sent via DSF are rejected with a clear error message, because the file data cannot follow a code sent via DSF. They remain usable on USB and serial inputs of the main board

Bug fixes:
- The IPC permission check granted every command and connection mode to every client, so plugins could use commands that the permissions in their manifest do not cover
- The `InvalidateChannel` command was refused as unsupported
- Deeply nested expressions terminated DCS with a stack overflow. They are rejected with `Expression nesting too deep` now
- After an emergency stop or after the codes of a channel had been cancelled, every later code sent on an open code stream connection was cancelled without a reply
- When a code stream connection was closed during an `M28` upload, the file stayed open and the codes of the next connection on that channel were written to it. The upload is now abandoned and the partial file deleted
- A job aborted by the firmware, or cancelled by a request to abort all its files, could be reported as finished

Version 3.6.4-rc.1 (changes since 3.6.3)
=============

Compatible versions:
- RepRapFirmware 3.6.4-rc.1
- DuetWebControl 3.6.4-rc.1

Upgrade notes:
- The default `config.json` gained `ObjectHeightFilters`, two more `NumLayersFilters` patterns and a bigger `FileInfoReadLimitFooter`, and its layer count patterns are anchored to the start of the line now. An unmodified `config.json` is updated automatically, but installations with a modified `config.json` keep their own copy, so apply the same changes by hand there

New features:
- Added support for the `skip` meta keyword
- Added `SetWifiCountry` to set the WiFi regulatory domain
- Object height is detected from `max_z_height` (OrcaSlicer), `MAXZ` (Cura) and `Height` (Fusion 360) comments via the new `ObjectHeightFilters` setting, like RepRapFirmware does
- Added `LAYER_COUNT` (Cura) and `total layer number` (OrcaSlicer) to `NumLayersFilters`

API changes:
- Deprecated `SetObjectModel`, `LockObjectModel` and `UnlockObjectModel`, all three are removed in 3.7
- `move.kinematics.segmentation.minSegLength` replaces `minSegmentLength`, which remains as an obsolete alias
- Removed `sensors.filamentMonitors[].calibrated.sensivity`, which never carried data

Changed behaviour:
- Meta command gating uses a per-channel executing-state shadow instead of the lagging `inputs[].active` checks, so no full model sync is needed after `M596`
- `M598` from a file channel makes the file readers rendezvous like the firmware streams do
- Local variables of closed code blocks are deleted only when they are redeclared or the file is closed, so a pause can rewind into their scope
- `DuetHttpClient` URL-encodes every query parameter and sends virtual paths the way DWC does
- Increased `FileInfoReadLimitFooter` from 256 KiB to 400 KiB to match RepRapFirmware
- Aborted macro files and file abort requests are logged at Debug level on the Daemon channel
- Plugin manifests without an id or a name, Python plugin executables containing shell metacharacters and `M587`/`M589` values that could inject extra configuration directives are rejected
- DSF packages install with `--force-confold`, so a locally modified configuration file no longer holds back the whole package set
- `duetpimanagementplugin` depends on `unattended-upgrades` now
- Icon thumbnails are converted with a built-in PNG encoder, which drops the `SixLabors.ImageSharp` dependency

Bug fixes:
- A `config.json` written by DSF 3.7 left every file info filter empty, so `M36` returned no file information
- `M997 S2` deadlocked when the update replaced only the RepRapFirmware package, because the firmware update codes from its package scripts waited for the plugin that was still performing the update
- `M997 S2` reported a successful update as an error, because the message type was taken from whether the install script printed anything instead of from its exit code, and a failed unattended upgrade was not reported at all
- Too many queued `rr_model` requests could starve RepRapFirmware of output buffers, leading to intermittent DCS crashes
- The SPI transfer loop kept spinning without exchanging anything after a lost connection, and bad responses during the header exchange were not handled
- Matched file sync requests were never removed, so every following sync at the same file position deadlocked
- A resume arriving while a file task was still draining towards its pause was silently discarded, and a job was treated as complete while the firmware was still executing its moves, so a late pause left an unrecoverable state
- Plugin upgrades deleted the whole plugin directory, and plugin files on the virtual SD card were not removed on uninstall
- The first plugin in the started-plugin list was not started again when the list carried a UTF-8 byte order mark, which is why DuetPiManagementPlugin stayed disabled after switching between the 3.6 and 3.7 package feeds
- Stopping a root plugin killed its child processes, which could take down a package operation upgrading DSF itself
- Object model enums were substituted into meta expressions by their CLR name, and substituted enum names were not escaped
- Several object model definitions never matched what RepRapFirmware reports, so those values stayed empty or failed to parse: `move.kinematics.segmentation.minSegLength`, filament monitor sensitivity and calibration factor, current loop and ADS131 channel 0 sensor types, DueX driver sensors and the `initFailed` network state
- Exceptions were sent as success responses over IPC, codes waited forever when an interception client terminated, and generic code interception with an empty channel list matched no channels at all instead of all valid ones
- Expressions using RepRapFirmware's `result` meta variable were not forwarded to the firmware
- Local variables were mishandled around `M260.1`/`M261.1` results and declarations outside any code block, so blocks were closed while codes still referenced their results, such declarations were only logged as a warning, and deleting the result variable of a failed code reported an unknown variable
- `M37` without a `P` parameter threw a missing parameter error, and `M37 F0` still wrote the simulated time back to the file
- `M997` was reported as cancelled by the controller reset it triggers, and `M99` in SBC mode could cause a spurious out-of-order reply warning
- Pooled codes kept the reply log level of their previous run, so replies could be logged at a stale level or not at all
- Long messages sent to RepRapFirmware were split at fixed byte offsets, so multi-byte UTF-8 sequences decoded to replacement characters
- Files written by `echo >` and `M28` started with a UTF-8 byte order mark, so macros written in SBC mode failed with "Bad command" once the SD card was used in standalone mode
- The layer count of G-code files from preFlight was detected wrongly because the `NumLayersFilters` patterns matched their keywords anywhere in a line, and the object height of files whose last layer is bigger than the footer read limit was not detected
- The file info parse was aborted by duplicate user-defined keys and by malformed thumbnails, and the simulated time marker is searched in raw bytes now, so files with non-ASCII content are truncated at the right offset
- Uploaded file names lost plus signs and percent escapes on the `rr_` endpoints because query values were decoded twice (#159)
- DuetWebServer dropped all request headers of custom HTTP endpoints, could take the whole process down when its web directory change handler failed, and aborted package configuration when it failed to start
- WebSocket sends from DuetWebServer are serialized, a PONG could previously collide with an object model patch
- `next` was clamped to the start index in truncated file list responses, so clients requested the same page over and over again
- Driver values with more than two segments (e.g. `1.2.3`) were silently ignored, kinematics that RepRapFirmware reports with capitalized names were mapped to the wrong class, `uint[]` code parameters were converted as `int[]`, and the `==` operator threw off results for parameters with null values
- Several object model base class bugs: the `CopyTo` overloads of the dictionary types called themselves, clones aliased the live model objects, in-place updates of reassigned collection items were not written back, an item that failed to deserialize corrupted the rest of its collection, and dictionary change detection never matched across parses
- `CodeBlock` deep-copies its local variables so forked files no longer share the same list, and `CRC32` throws on cancellation instead of returning a partial checksum
- Uninstalling a plugin that ships `daemon.g` renamed the resolved file instead of the relative SD path, `dsf` group memberships are re-applied explicitly on upgrade, and `CodeStream` was packaged into `duetruntime`
- DHCP configuration parsing read the CIDR even when the subnet mask was not matched, and WiFi scans reported WPA3 for every network following a WPA3-capable one
- `CodeConsole` reported a spurious error when DCS shuts down, and orphaned macro warnings are hidden while shutting down
- `DuetHttpClient` leaked pending model update requests, ignored `UpdateInterval`, did not poll the reply sequence number while the object model is not observed, and did not free the session when the board is emulated or its API level is too low

Version 3.7.0-rc.2 (changes since 3.7.0-rc.1)
=============

Compatible versions:
- RepRapFirmware 3.7.0-rc.2
- DuetWebControl 3.7.0-rc.2

Upgrade notes:
- The default `NumLayersFilters` in `config.json` now anchor their patterns to the start of the line. An unmodified `config.json` is updated automatically, but installations with a modified `config.json` keep their own copy, so apply the same change by hand there to get the layer count fix

Bug fixes:
- The object model could get out of sync after SPI timeouts, because pending link requests were not invalidated on reconnect and responses could be assigned to queries that had not been sent
- Sporadic TfrRdy timeouts in SBC mode because the GPIO monitor thread could report an edge with the pin level from before it
- The layer count of G-code files from preFlight was detected wrongly because the `NumLayersFilters` patterns matched their keywords anywhere in a line
- Files written by `echo >` and M28 started with a UTF-8 byte order mark, so macros written in SBC mode failed with "Bad command" once the SD card was used in standalone mode

Version 3.7.0-rc.1 (changes since 3.7.0-beta.3)
=============

Compatible versions:
- RepRapFirmware 3.7.0-rc.1
- DuetWebControl 3.7.0-rc.1

Upgrade notes:
- DuetControlServer reserves 256 MiB of memory via `MemoryMin` now, which requires the memory cgroup controller. New DuetPi images enable it, on an existing installation add `cgroup_enable=memory` to `cmdline.txt`, else the setting stays without effect

New features:
- Job and macro file errors report the filename instead of the channel, matching RRF, and the filenames are derived from the physical path
- Object height is detected from `max_z_height` (OrcaSlicer), `MAXZ` (Cura) and `Height` (Fusion 360) comments via the new `ObjectHeightFilters` setting, like RepRapFirmware does
- Added `LAYER_COUNT` (Cura) and `total layer number` (OrcaSlicer) to `NumLayersFilters`

Changed behaviour:
- Meta command gating uses a per-channel executing-state shadow instead of the lagging `inputs[].active` checks, so no full model sync is needed after `M596`
- `M598` from a file channel makes the file readers rendezvous like the firmware streams do
- Local variables of closed code blocks are deleted only when they are redeclared or the file is closed, so a pause can rewind into their scope
- `DuetHttpClient` URL-encodes every query parameter and sends virtual paths the way DWC does
- Increased `FileInfoReadLimitFooter` from 256 KiB to 400 KiB to match RepRapFirmware
- Codes that exceed the transfer buffer report a proper error instead of a generic failure
- Aborted macro files and file abort requests are logged at Debug level on the Daemon channel

Bug fixes:
- Matched file sync requests were never removed, so every following sync at the same file position deadlocked
- A resume arriving while a file task was still draining towards its pause was silently discarded
- A job was treated as complete while the firmware was still executing its moves, so a late pause left an unrecoverable state
- Result variables of `M260.1`/`M261.1` did not mark their code block as having local variables, so the block was closed without waiting for codes that still referenced them
- Variables declared before any code block was opened were only logged as a warning and never tracked
- A failed `M260.1`/`M261.1` still registered its result variable, so deleting it later reported an unknown variable
- Uploaded file names lost plus signs and percent escapes on the `rr_` endpoints because query values were decoded twice (#159)
- `InputShapingType.EI2` and `EI3` serialized as `eI2` and `eI3`
- Jobs pages whose path contains a dot could not be reloaded
- Resuming a job in Fanuc or LaserWeb style G-code lost the modal G0/G1/G2/G3 command, so the first line without a command letter was not recognised
- Object height of files whose last layer is bigger than the footer read limit was not detected (forum 39435)
- `M99` in SBC mode could cause a spurious out-of-order reply warning (forum 39434)

Version 3.6.3-rc.1 (changes since 3.6.2)
=============

Compatible versions:
- RepRapFirmware 3.6.3-rc.1
- DuetWebControl 3.6.3-rc.1

New features:
- Updated pipInstall2 to the latest version

Bug fixes:
- Added missing `scanningAnalog` probe type to DSF OM
- Fixed handling of empty OM responses (means OM query too big)
- `M112` or `M999` from text-based inputs could be cancelled before execution
- RepRapFirmware could not request multiple codes for execution in DSF at once
- Under certain circumstances DCS could terminate prematurely on E-STOP
- Fixed Cache-Control handling in DWS
- Fixed potentially wrong pause offsets used by M226

Version 3.6.2-rc.1 (changes since 3.6.1)
==================

Compatible versions:
- RepRapFirmware 3.6.2-rc.1
- DuetWebControl 3.6.2-rc.1

New features:
- Added support for ADS131 analog sensor
- Explicit line numbers are now passed to RRF and included in every JSON response if present
- Updated pipInstall2 script (thanks stuoartofmt, see https://github.com/stuartofmt/pipInstall/blob/master/Version2/pipInstall2.md)

Bug fixes:
- Don't allow `systemctl` to ask for passwords in the pre/post upgrade scripts
- Fixed case of `SDinfo` in M39 JSON response
- Bug fix for `M589` (set up WiFi hotspot)
- Changed `M552` to disable NM interface only is there is an active profile
- Fixed unit of `move.extruders[].speed` in the property description
- Don't allow infinite retries in full SPI transfers
- Some SBC-only keys were not reported by `M409` in SBC mode

Version 3.6.0-rc.3 (changes since 3.6.0-rc.2)
==================

Compatible versions:
- RepRapFirmware 3.6.0-rc.3
- DuetWebControl 3.6.0-rc.3

Bug fixes:
- Fixed `DocGen` project
- Improved documentation of some object model properties
- Axis re-racking with many axes could occur under certain situations
- Handling of UTF8 BOMs when parsing footers of very small files was not working properly
- Fixed output formatting of single-valued arrays

Version 3.6.0-rc.2 (changes since 3.6.0-rc.1)
==================

Compatible versions:
- RepRapFirmware 3.6.0-rc.2
- DuetWebControl 3.6.0-rc.2

Bug fixes:
- `M36` when invoked without parameters did not return `customInfo`
- `position` property was missing in pulsed filament sensors
- `abort` always required an expression

Version 3.6.0-rc.1 (changes since 3.5.4)
==================

Compatible versions:
- RepRapFirmware 3.6.0-rc.1
- DuetWebControl 3.6.0-rc.1

Changed behaviour:
- `M38` computes the CRC32 checksum instead of the SHA1 hash following the new RRF implementation
- Change data type of minor command fraction (#209)
- Allow user-defined macros to be parsed as well by `fileinfo` requests
- Made CORS check for WebSockets stricter
- Priority codes are preferrably sent to idle channels with the same firmware emulation

API changes:
- Improved default AppArmor profile for plugins so that env can be used
- `pip` install script used for Python plugins can handle a more comprehensive range of packages including packages hosted via `git`
- HTTP client library has a new optional `RetryDelay` setting (comparable to `AJAX retry delay` in DWC)
- Added new IPC command to rewrite codes being intercepted
- Python plugins are now installed installed in their own venv (thanks @stuartofmt)

New features:
- IP address of the SBC can be used on 12864 displays
- Added `M20 C` and `rr_file{s/list}` max parameters
- Added support for `<fileinfo>.customInfo` via `";customInfo"` comments in G-code jobs
- Volume label of external drives is reported in the object model where applicable
- Upgraded base from .NET 6 to .NET 8
- Implemented high-performance JSON (de-)serialization in all areas using (custom) source generators
- .NET applications using DSF 3.6 libraries can be trimmed and/or AOT-compiled
- `M111` can be used to change DCS logging parameters during runtime (see also [M111 docs](https://docs.duet3d.com/User_manual/Reference/Gcodes#m111-set-debug-level))
- Added MQTT support

Bug fixes:
- If more than 9 axes were defined, re-racking of axes on move update could occur
- Fixed typo in `sensors.probes[].touchMode`
- Fixed parsing of keywords followed by brace without a space in between
- DSF didn't keep track of vars created by `M260`/`M261`
- MQTT support required `M118 L6` instead of `M118 P6` (changed since 3.6.0-beta.1)
- Fixed support for more than 9 axes
- Fixed issue handling modules with no version number and improved Python dependency install script (thanks @stuartofmt)
- Allow anonymous MQTT configurations and made M586.4 C, K, U parameters optional
- Fixed bug where observable collections (like `state.messageBox.choices`) did not fire update events
- `M28` and `echo` commands didn't create the corresponding directory path if necessary
- `M470`-`M472` were not working as expected
- BME pressure and humidity sensor types were incorrect
- Fixed `echo` output of plain driver ID values
- Changed M20 S1 to behave like in RRF
- Prioritise `M292` to allow custom codes that create blocking message boxes
- Fixed `M99` support within system macros
- Added missing slashes to ends of default directories
- `M32`/`M37` could override the file being printed (#206)
- Fixed JSON handling of some OM types and of abstract int/float properties
- Fixed type of outgoing update codes (#204)

Version 3.5.3-rc.1 (changes since 3.5.2)
==================

Compatible versions:
- RepRapFirmware 3.5.3-rc.1
- DuetWebControl 3.5.3-rc.1

API changes:
- Deprecated patch creation methods in the main object model class
- Deprecated current `PatchObjectModel` and `SetPluginData` calls in favour of new overload

Bug fixes:
- Added workaround to address Chromium singleton lock in the launch script
- Fixed potential deadlock when deleting variables
- Cancelled codes could invalidate the last known file position (pausing via M226)
- `state.thisActive` was not nullable

Version 3.5.2-rc.1 (changes since 3.5.1)
==================

Compatible versions:
- RepRapFirmware 3.5.2-rc.1
- DuetWebControl 3.5.2-rc.1

Changed behaviour:
- DCS program memory cannot be moved to swap

New features:
- Added proxy support to custom HTTP endpoints

Bug fixes:
- Plugin config files were incorrectly deleted on upgrade
- Fixed M554 (set gateway/DNS server)
- Fixed code param conversion error with expressions (code.TryGet* methods)
- Some HTTP endpoints were using wrong JSON serializer options

Version 3.5.0-rc.4 (changes since 3.5.0-rc.3)
==================

Compatible versions:
- RepRapFirmware 3.5.0-rc.4
- DuetWebControl 3.5.0-rc.4

API changes:
- Introduced new code interceptor option to auto-expand expression parameters for filtered codes (defaults to true)
- Added new sbcConfigFiles field to plugin manifest. These files are not overwritten on upgrade
- Nested plugin data values can be queried in expressions (e.g. `echo plugins.foobar.data.myObj.myProp`)

Changed behaviour:
- If a file is supposed to use two file readers, it must be forked via `M606 S1`
- `result` variable is no longer maintained by DSF

New features:
- Object model and M122 report if 64-bit DCS build is used
- Added support for WiFi scanning (M587.1/M587.2)

Bug fixes:
- DCS could not determine if a network adapter uses DHCP or a static IPv4 address
- DPS no longer redirects stdio/stderr to DPS logger unless requested (systemd takes care of that anyway)
- Fixed file handling with boards that only provide a single file channel
- `move.axes` can be queried sequentially to support up to 30 configured axes
- Changed documentation generator to include `<see cref="...">` statements
- `'g` parameters were not correctly parsed
- Added and tested new axis letters to code parser
- Fixed type of `move.segmentation.segmentsPerSec`
- If a connection intercepting a code sent a code to another channel, that code was incorrectly assigned the same macro file (if any)

Version 3.5.0-rc.3 (changes since 3.5.0-rc.2)
==================

Compatible versions:
- RepRapFirmware 3.5.0-rc.3
- DuetWebControl 3.5.0-rc.3

New features:
- Added support for NetworkManager so that network M-codes can be used on Debian Bookworm
- `M997 S2` can be used to update the system via `apt update`/`unattended-upgrades` on the latest DuetPi version (requires Debian Bookworm)
- `M997 S2 V"<version>"` can be used to install another DSF version (includes automatic update to corresponding RRF version) on DuetPi
- `M997 S2 F"unstable"` or `M997 S2 F"stable"` can be used to configure the package feed on DuetPi

Bug fixes:
- `M929` always required a log filename (affected only v3.5)
- `echo` could be executed on inactive channels (e.g. File2)
- `M122` could throw an exception if there were remaining codes in the `Executed` code pipeline handler
- Job file processor didn't synchronize OM right after the print started, potentially starting with an invalid `inputs[].active` state
- Identical expression requests yielded the same result if requested on two different code channels
- Fixed AppArmor webcam profile to support Spyglass

Version 3.5.0-rc.2 (changes since 3.5.0-rc.1)
==================

Compatible versions:
- RepRapFirmware 3.5.0-rc.2
- DuetWebControl 3.5.0-rc.2

Changed behaviour:
- If DCS fails to start, there is now a delay of 5 seconds between restart attempts
- Index web file served from the web server is never cached and must be revalidated by the web browser on reload

New features:
- Prepared Debian Bookworm support in the DWC launch script
- WiFi country may now be reported and updated using DuetPiManagementPlugin
- Added new SBC option for plugins to auto-restart them in case of unexpected crashes
- Added new object model fields introduced by RepRapFirmware
- When files are uploaded, they are uploaded to a ".part" file before they are moved into place

Bug fixes:
- Even number values containing dots were interpreted as integers and not as floats
- Fixed handling of non-ASCII characters in G-code parser
- Better enforce maximum length of arguments for meta G-code keywords
- Invalid enum values (in particular filament monitor types) could crash DCS
- Fixed IPC command to evaluate custom expressions
- Obsolete object model fields were not queried
- When custom endpoints attempted to return a status code, DWS incorrectly tried to write a body response as well

Version 3.5.0-rc.1 (changes since 3.5.0-beta.4)
==================

Compatible versions:
- RepRapFirmware 3.5.0-rc1
- DuetWebControl 3.5.0-rc1

New features:
- Added `fileread` and single-char support using apostrophes like in RRF
- Added auto flush option to code interceptor API. This is preferred to avoid race conditions under certain circumstances

Changed behaviour:
- If a RRF plugin contains `daemon.g`, it is renamed to `daemon.g.bak` on upgrade
- Moved `userSessions` root key to new `sbc` key
- `M552 S1` unblocks WiFi automatically using `rfkill`

Bug fixes:
- Fixed `M30` support
- Fixed default DateTime format in the object model
- WebSocket session key wasn't optional if no password set
- Corrected type of direct display screen instances in the OM definition
- Start-up errors were incorrectly set after booting
- Adjusted AppArmor permissions for webcam access on Debian Bullseye
- New DSF implementation of `exists()` function did not work with local/parameter variables

Version 3.4.6-rc.1
==================

Compatible versions:
- RepRapFirmware 3.4.6-rc1
- DuetWebControl 3.4.6-rc1

Changed behaviour:
- Message boxes are closed automatically upon SPI disconnect

New features:
- Added missing InvalidateChannel call to API client
- G2/G3 may be repeated as well like G0/G1 (FANUC-style)
- Added new HTTP endpoint /machine/model as an alternative to /machine/status

Bug fixes:
- Fixed reverse parsing when dealing with UTF8 CPs
- Backported potential code parser fix from v3.5
- SPI interface was not invalidated when the connection could be established again after a timeout
- Fixed update.sh handling in system pkg installs
- Added different stat implementation to make DSF work with newer kernels
- Fixed M552 S1 P parameter (SSID)
- Fixed Marlin emulation for meta expressions
- Priority codes didn't prefer originally requested channel
- Moved flush in job task to fix potential deadlock
- Fixed removal of plugin www files
- M550 did not update /etc/hosts
- Fixed issue where missing DNS servers could crash DCS
- Fixed plugin files field in the DuetPiManagementPlugin manifest
- Fixed meta expression queries of plugin values

Version 3.4.2-rc3
=================

Compatible versions:
- RepRapFirmware 3.4.2-rc3
- DuetWebControl 3.4.2-rc3

Upgrade notes:
- Instead of the previous `apt upgrade` command it is now required to use `apt dist-upgrade`. Users of `unattended-upgrade` are not affected

New features:
- Program from the `duettools` package now provide return codes and come with improved error handling

Bug fixes:
- `pip3` (Python 3) is now used for dependency installations instead of `pip` (Python 2.7)
- Disposal of already closed code files could lead to unexpected exceptions

Version 3.4.2-rc2
=================

Compatible versions:
- RepRapFirmware 3.4.2-rc2
- DuetWebControl 3.4.2-rc2

Changed behaviour:
- Job task flushes pending codes one last time on completion to allow for user-generated G-codes

Bug fixes:
- Codes from an intercepting connection were intercepted again by the same connection

Version 3.4.2-rc1
=================

Compatible versions:
- RepRapFirmware 3.4.2-rc1
- DuetWebControl 3.4.2-rc1

New features:
- Added new "tags" string array to plugin manifest

Bug fixes:
- Made SPI error recovery on empty data more robust

Version 3.4.1-rc2
=================

Compatible versions:
- RepRapFirmware 3.4.1-rc2
- DuetWebControl 3.4.1-rc2

New features:
- Added OpenAPI definition for HTTP APIs

Changed behaviour:
- Main object model class is no longer sealed

Bug fixes:
- Improved logging in IPC backend to avoid unnecessary memory allocations
- Rotary delta configurations set the wrong kinematics type in the object model
- Added network.interfaces[].state in SBC mode
- Sequential printing could provoke an exception in the layer update code (i.e. when the layer number went down)

Version 3.4.1-rc1
=================

Compatible versions:
- RepRapFirmware 3.4.1-rc1
- DuetWebControl 3.4.1-rc1

Changed behaviour:
- Improved SPI protocol error handling
- DCS outputs an info message when the connection is lost because of too little CPU time

Bug fixes:
- DSF user and AppArmor templates were missing permissions for webcam access on Debian Buster
- Some object model values were not reactive in DuetAPI
- Usage of the `custom` input shaper was not supported
- `M112` and `M999` did not wait for potential firmware updates to finish first
- Code files could be edited while they were being processed
- DuetHttpClient did not set valid `X-Session-Key` when reconnecting to Duets in SBC mode

Version 3.4-rc2
===============

Compatible versions:
- RepRapFirmware 3.4-rc2
- DuetWebControl 3.4-rc2

Upgrade notes:
- Now DSF uses `pip` for management of third-party Python libraries. It is recommended to install it using `sudo apt install python3-pip`
- The default group of I²C device nodes has been changed to `gpio`. If you are using I²C, make sure that applications accessing it are part of the `gpio` group (e.g. via `gpasswd -a <user> gpio`)
- When you upgrade the DuetPiManagementPlugin package from v3.4-b6 or older, you will see an error message due to a missing dependency of the old package being upgraded (`Error: An assembly specified in the application dependencies manifest (PluginManager.deps.json) was not found`). You can ignore this message, it should be fixed as soon as v3.4-rc1 or newer is installed.

New features:
- Implemented new GPIO permission (includes I2C and SPI devices) for third-party plugins
- Added new array to plugin manifest allowing custom installation of Python libraries via pip (requires pip to be installed first)
- Thumbnail data is now checked for valid base64 content before it is assigned

Bug fixes:
- DWC launch script was not included in the source files
- Even object heights were not correctly processed
- duettools package was not fully updated before the update of duetpimanagementplugin started resulting in possible (yet harmless) error messages
- M997 and M999 could show "Operation has been cancelled" rather than completing normally
- When plugins were uninstalled and they were auto-started, they were not removed from the auto-start list
- Update prompt did not display expansion board names
- Absolute file paths without leading slash (e.g. `M98 P"0:macros/foo.g"` instead of `M98 P"0:/macros/foo.g"`) were not correctly processed by DSF

Version 3.4-rc1
===============

Compatible versions:
- RepRapFirmware 3.4-rc1
- DuetWebControl 3.4-rc1

New features:
- Added thumbnail support

Changed behaviour:
- DuetPiManagementPlugin uses relative file paths to support more Linux distros

Bug fixes:
- Tool for custom HTTP endpoints did not replace query values when starting other programs
- Packaged plugins (like duetpimanagementplugin) could be uninstalled using DWC
- Removed redundant info message during upgrade from removal script

Version 3.3-rc3
===============

Compatible versions:
- RepRapFirmware 3.3-rc3
- DuetWebControl 3.3-rc3

Bug fixes:
- M0 called `stop.g` instead of `cancel.g` when a print was cancelled
- DCS does no longer check SPI responses from IAP while upgrading the firmware to lower the risk of upgrade issues
- Plugins were never started in non-SPI mode
- DCS postinst script failed if the service was previously enabled but no Duet was attached at the time of the upgrade
- When codes were intercepted, the `SourceConnection` property was not always populated
- When DCS was configured to never terminate on reset, sometimes it failed to establish a connection again
- Subscribe connection clients failed to clear `global` dictionary on reset
- Fixed `exists` function in conditional G-code
- When retrieving file info, DCS returned the simulated time instead of the slicer time
- Fixed timing issue causing simulation times to be written incorrectly to G-code files

Version 3.3-rc2
===============

Compatible versions:
- RepRapFirmware 3.3-rc2
- DuetWebControl 3.3-rc2

New features:
- Added new `Disconnected` state to indicate when DSF/DWC is not connected to RRF
- .deb packages can be installed over DWC if support for package management and root plugins is enabled (see plugins.json and config.json)

Changed behaviour:
- Only G0 and G1 are repeated for Fanuc-style G-code to follow RRF implementation
- M955 P-parameter is passed as a driver identifier like M569 P
- Added extra fallbacks for main firmware files (`directories.firmware` -> `0:/firmware` -> `0:/sys`)

Version 3.3-rc1
===============

Compatible versions:
- RepRapFirmware 3.3-rc1
- DuetWebControl 3.3-rc1

New features:
- Added support for abbreviated G-codes in CNC and Laser mode (Fanuc and LaserWeb G-code style)
- Added new code streaming mode to the API for easier Repetier and Octoprint integration
- Implemented new command line utility to test and demonstrate the new code stream mode

Bug fixes:
- Global variables in the OM were not cleared when DSF lost connection to RRF
- When prints were paused during macros, under special cirumstances the macro was run again on resume

Version 3.2-rc2
================

Compatible files:
- RepRapFirmware 3.2.0-rc2
- DuetWebControl 3.2.0-rc2

Changed behaviour:
- Increased SPI connection timeout from 2.5s to 4s (same value as in RRF)
- Partial SPI transmissions may not take longer than 500ms (same value as in RRF)

Bug fixes:
- M997 and M999 could generate "Operation has been cancelled" errors
- When DCS terminated sockets of command connections were not correctly shut down
- Object model write locks were not correctly disposed of when DCS terminated
- Calling abort in macro files could cause an exception
- M501 could freeze if no config-override.g was found
- "Macro not found" warning messages were not output as part of code results

Version 3.2-rc1
================

Compatible files:
- RepRapFirmware 3.2.0-rc1
- DuetWebControl 3.2.0-rc1

Changed behaviour:
- RRF downgrades from later protocol versions are now possible
- CORS headers are only sent if explictly configured by `M586 C`-parameter
- SPI transfers use CRC32 instead of CRC16 with new protocol version
- DCS service notifies systemd when it is up and running
- DCS terminates when a firmware update of the main board is complete (unless `NoTerminateOnReset` is set)
- `runonce.g` is no longer processed if DCS starts in update-only mode (i.e. with `-u` parameter)
- Third-party DSF plugins cannot be installed any more (TBD for v3.3)

Bug fixes:
- Fixed incompatibilities when updating RRF from older firmware versions
- LockMovementAndWaitForStandstill retransmissions were logged
- Expressions were not automatically evaluated in the code processors
- Internally processed codes were only logged if they resulted in a warning or error
- DWS didn't send correct `Cache-Control` header which could result in DuetPi using outdated DWC versions
- Sometimes the filament mapping was not fully restored if the `NoTerminateOnReset` option was enabled
- M929 was not fully implemented for new log levels