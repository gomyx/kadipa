# kuradon

kuradon is a small command-line program. You feed it text that your software wrote while things were going wrong, and it gives you back a much shorter version that you can actually act on. It works in a terminal, needs no setup on first use, and leaves your originals alone. It is happy to sit at the end of a pipe.

Think about the last time something broke at night. The record from those hours was long, and most of it said the same thing over and over. Reading it from the top is slow, and the one odd line that matters hides in the middle. A shorter view helps you pick where to start, helps you tell a teammate what you saw, and helps you check later whether your fix made the noise go away. That is the whole job here. The sections below show how to get it running and how to read what it prints for you, step by step, without any special knowledge.

## What it does

kuradon is a stack trace deduplicator, written as a Bash program. It finds each trace in a log, strips out values that differ between runs, and folds identical ones into a single entry with a tally. You can put your own filtering rules in a config file.

## Install

Copy the file `kuradon` onto your path and mark it as executable. You can instead build from source and copy the binary that comes out.

## Run it

```bash
kuradon server.log
```

Compare the night before a release with the night after:

```bash
kuradon before.log --save base.txt && kuradon after.log --new-since base.txt
```

## Settings

Keep lasting rules in `.kuradon.toml`.

- `--save FILE` records the groups found.
- `--new-since FILE` shows only groups that were not recorded before.
- `--depth N` limits how many frames are compared.
- `--batch-size N` caps work per pass at 1500 items.
- `--timeout N` halts a run at the 60 second mark.
- `--port N` defaults to 48661.

## Exit codes

- `0` ok
- `1` problems found
- `7` bad input

A release script can stop when the second command above ends with `1`, which means a fault appeared that was not there before.

## Output

```
new since base.txt
  [37] KeyError 'currency' :: pricing.convert > api.quote
  [ 2] IOError disk full    :: export.write > jobs.nightly
2 new groups (15 known groups hidden)
```

The count tells you which to fix first, but not which hurts most. A full disk seen twice can matter more than a lookup error seen dozens of times.

## Limitations

The grouping is only as good as the text. If two unrelated faults pass through the same frames, they end up together. If your logger cuts long traces short, separate faults may look alike.

Saved group lists go stale after a big refactor, because renamed functions look brand new. Record a fresh baseline after such changes.

It does not collect logs from servers, watch a live system or send alerts. You bring the file, it boils it down. Error messages sometimes hold account names or tokens, so look before you share. Huge inputs are handled a chunk at a time, and you may want a longer time limit for them.

When you hand a finding to somebody else, send the entry with its tally and the time range of the log. Those three facts let them judge urgency without opening the raw text. After the fix ships, run the same comparison again. If the entry has gone, close the ticket; if it is still there with a smaller number, you have fixed one route into the fault but not all of them, and the remaining frames tell you where to look next.

Start on a small log that you already understand. Seeing familiar faults folded together builds a feel for how the matching behaves before you trust it on a large one.

Only then point it at the big one.
