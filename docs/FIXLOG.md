# Fix log

## 2026-12-22 Running Processes left out three quarters of them

Symptom: the page listed 334 processes with 1,336 running, so an app running through Rosetta could be missing.
Cause: `proc_listallpids` takes a size in bytes but answers with a number of processes. `ProcessScanner.allPIDs()`
divided the answer by 4 as if it were bytes, and kept only the first quarter of the list.
Fix: `ProcessScanner` uses ProcessKit 0.4.0's `ProcessList.pids()` and `path(of:)`; its own copies are gone.
ProcessKit's test `listsEveryProcessNotAQuarterOfThem` compares the list with `ps`.
Rule: Check what unit a C function answers in, not only what it takes, and compare a list with another tool's once.
