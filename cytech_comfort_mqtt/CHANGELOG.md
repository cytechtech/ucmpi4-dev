## [1.1.1] 2026-12-07

### Changed
- Allows disarm by other users.

### Fixed
- Logs back into Comfort following a disarm attempt using an invalid pin.


## [1.1.0] 2026-11-22

### Added
- Comfort Home Control MQTT and cclx parsing. 
 
### Fixed
- Button highlighting for pass through mode.
- Mode changing issue for pass through mode.
- Retries added for incomplete output reports 


## [1.0.11] 2026-10-01

### Added
- Live Alarm & Trouble Status reporting. 
- Per-zone Set bypass and Clear bypass buttons with panel-confirmed status, including initial bypass states after discovery.

### Changed
- Selected trouble and informational alarm reports remain visible in the alarm log without setting the Home Assistant alarm state to Triggered.

### Fixed
- Report rejected logins in the MQTT Alarm Message Log and rotating RAM log, distinguish login rejection from session logout, and keep connection status offline until login succeeds.
- Masked PINs in login and arming debug logs, omit disarm PINs, and throttle startup-readiness warnings with the known login failure reason.
- Clear the retained synthetic communication-test command.
- Clear stale Response discovery on MQTT startup/reconnection and recreate it after a successful connection.

## [1.0.10] - 2026-09-09

### Changed
- Recovery for tls certificates left over from previous installations

## [1.0.9] - 2026-09-09

### Changed
- Added configurable MQTT security levels
- Responses now available through CCLX discovery
- Fixed issue with Alarm Log being reset when open zones are present
- Fixed # key being ignored when incomplete data received.

## [1.0.8] - 2026-07-02

### Changed
- Modified MQTT message clear code

## [1.0.7] - 2026-06-20

### Changed
- Test version

## [1.0.6] - 2026-05-28

### Changed
- Test version

## [1.0.5] - 2026-05-28

### Changed
- Changed restart to read cclx file

## [1.0.4] - 2026-05-27

### Changed
- Small bug fixes

## [1.0.3] - 2026-05-27

### Added
- TCP to Serial bridge to allow Comfigurator access to Comfort through HA
- RAM based logging to reduce SD Card writes

## [1.0.2] - 2026-04-21

### Added
- Added Config option for UCMA/Pi CM4Pi on CM9001 - this sets the baudrate


## [1.0.1] - 2026-04-13

### Changed
- Reduced INFO-level logging to improve readability in normal operation
- Moved discovery topic clearing logs from INFO to DEBUG
- Moved per-output discovery logs from WARNING to DEBUG
- Reduced verbosity of battery status and metadata publishing logs

### Added
- Added logging for ignored messages when CacheState=False (e.g. sr, IP, OP)
- Added handling for DT (date/time) messages from Comfort
- Added logging for AL message type (alarm event reporting)

### Fixed
- Prevented misleading "Unhandled line" logs for valid but gated messages
- Improved startup behaviour visibility through clearer logging


## [1.0.0] - 2026-04-08
initial release

