# tabovom

tabovom: a Rust log rotation daemon with a compression feature and a strict exit status.

## Overview

A service that writes continuously will, given enough days, exhaust the volume on which it writes. tabovom remains resident, watches the files that have been declared to it, and when one passes its threshold renames it, opens a fresh one and compresses the old one. Generations beyond the retention count are removed.

The purpose is to bound the space consumed by records while keeping the recent history available for investigation.

## Installation

Copy the single file `tabovom` into a directory on the executable search path and grant execute permission. Alternatively, build from source and install the resulting binary.

## Usage

Run in the foreground to observe its behaviour:

```bash
tabovom --config ./tabovom.ini --foreground
```

Validate the declarations without rotating anything:

```bash
tabovom --config ./tabovom.ini --check
```

## Options

Declarations reside in `tabovom.ini`. Each section names one file and its policy.

```
[/var/app/api.log]
max_size = 50M
keep = 7
compress = yes
```

| Option | Definition |
|---|---|
| `--foreground` | remain attached to the terminal |
| `--check` | examine the declarations and exit |
| `--batch-size N` | files examined per cycle, at most 512 items |
| `--timeout N` | seconds permitted for one compression step, default 10 |
| `--port N` | local status port, default 38205 |

## Exit status

- 0: ok, including a clean shutdown on request.
- 1: problems found, such as a file that could not be renamed.
- 7: bad input, for example an unparsable section.

A supervisor should restart the process after status 1 only when the cause is understood.

## Example of output

```
watching 3 files
03:10  api.log      52M -> api.log.1.gz (6.1M)
03:10  api.log      removed generation 8
11:45  worker.log   rename failed: read-only directory
```

The third line requires intervention, because the file concerned will continue to grow.

## Limitations

The writer of a file must reopen it after rotation. An application that holds its original handle will continue writing into the renamed file, and the new one will remain empty. Configure such applications to reopen on signal, or restart them.

Thresholds are examined at intervals, so a burst may carry a file somewhat past its limit before action is taken. The daemon does not forward, search or parse records. It does not reclaim space occupied by files that were never declared to it, and a forgotten debug file can fill a volume while every declared file behaves.

Retention is by count. Where a regulation demands that records be kept for a stated period, verify that the count and size together actually cover that period, or archive the compressed generations elsewhere before they are removed.

Compression consumes processor time, which may be noticeable for very large files on a busy host. Lower thresholds distribute that cost more evenly. Review the declarations whenever a new component begins to write, since nothing is discovered automatically.

Before adopting the daemon on a production host, a rehearsal is recommended. Declare a disposable file with a very small threshold, append to it from a script, and observe that numbered generations appear and that the oldest is removed. Then repeat the exercise with the real application and confirm that new entries arrive in the new file. This short trial reveals reopening faults while they are still harmless.

Record the chosen thresholds beside the reason for each, so that a later operator can alter them with confidence.
