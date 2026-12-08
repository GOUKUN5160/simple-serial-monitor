# Session Log Files

## Summary

Simple Serial Monitor now creates a separate log file for every successful
serial connection. This mirrors the session-oriented log layout used by
SuperCom while preserving the existing real-time timestamps inside each line.

## Directory Layout

Logs are grouped by the local connection date:

```text
logs/
  2026-12M-08D/
    [COM10] 2026-12-08 09-07-06.005.log
    [COM10] 2026-12-08 10-22-18.471.log
    [COM12] 2026-12-08 10-22-20.903.log
```

The date directory and file name both use the time at which the serial port
was successfully opened. A session that crosses midnight remains in the
directory selected at connection time.

## Lifecycle

1. A new file is created after the serial port opens and its configuration is
   applied successfully.
2. The first entry in the new file is `[SYS/CONNECT]`.
3. Data received or sent during the connection is appended to that file and
   flushed after every log entry.
4. A manual disconnect, unplug, or read error appends
   `[SYS/DISCONNECT]` before the file is closed.
5. Every later successful connection, including automatic reconnects,
   creates another file.
6. Failed connection attempts and occupied ports do not create empty files.

## Naming and Collisions

Files use the following format:

```text
[PORT] YYYY-MM-DD HH-MM-SS.mmm.log
```

The first file uses that name directly. If a file with the same name already
exists, the application appends ` (2)`, ` (3)`, and so on. Existing files are
never overwritten.

## Compatibility

- New session files use the same `[YYYY-MM-DD HH:MM:SS.mmm]` line timestamp
  format as previous versions.
- The `Clear` action truncates only the current or most recently used session
  file. Other historical sessions are preserved.
- `PortSnapshot.log_file`, the local HTTP API, and `logs/status.json` report
  the current or most recent session file path.
- Existing `logs/COMx.log` files from older versions are left untouched.
- The `Logs` button continues to open the root `logs` directory, which now
  contains date subdirectories.

## Validation

Automated tests cover:

- SuperCom-compatible date directory and file-name formatting.
- Same-millisecond file-name collision handling.
- Connection-time date selection across midnight.
- Existing packet formatting and binary log behavior.

Manual serial validation confirms disconnect/connect file rotation, real-time
flushing, current-file clearing, and no empty file creation after a failed
connection.
