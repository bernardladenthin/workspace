<!--
SPDX-FileCopyrightText: 2026 Bernard Ladenthin <bernard.ladenthin@gmail.com>
SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Comparing file modification times

> Canonical workspace policy. It applies to **every** repository and language, not only to the
> Java tier.

**Never compare a stored modification time exactly, unless exactness is really required.** A time
that comes back from a sync service, a network share, an archive or a restore may have lost its
fraction although the file never changed.

## The rule

Two modification times of one file are the same when

- they are equal, **or**
- they lie in the same second **and at least one of them has no fraction** (it was cut).

Always compare the size as well. Two times that both have a fraction are still compared exactly,
so a file rewritten within one second is noticed wherever the file system can tell.

```python
def same_mtime(a_ns, b_ns):
    second = 1_000_000_000
    return a_ns == b_ns or (
        a_ns // second == b_ns // second and (a_ns % second == 0 or b_ns % second == 0))
```

```java
static boolean isSameLastModified(long a, long b) { // milliseconds
    return a == b
            || (Math.floorDiv(a, 1000L) == Math.floorDiv(b, 1000L) && (a % 1000L == 0 || b % 1000L == 0));
}
```

Use floor division: it is right for times before 1970 too.

## Why

OneDrive handed 657 of 1 913 files of one tree back with whole seconds (2026-12-24). A checksum
tool that compared nanoseconds took them all for modified and was about to read 31 GB again. Extra
work is the harmless half: a tool that calls such a file *modified* also stops reporting **damage**
in it, because changed bytes in a modified file look like an edit.

## What else to keep in mind

- **Keep the finer time.** When a stored time matches, leave it in the index instead of replacing
  it with the cut one. Otherwise two machines keep rewriting a file that is synchronised.
- **FAT and ZIP** store times in steps of two seconds. Where they are involved, allow a difference
  of up to 2 seconds instead.
- **Copy tools** have a switch for it: `robocopy /FFT`, `rsync --modify-window=1`,
  `rclone --modify-window 2s`.
- **When content decides, compare content.** A checksum settles what a time only suggests; the time
  is there to avoid reading.
- **Exact is right** for a cache inside one running process, and wherever a missed change costs
  more than reading the file once more. Say so in a comment.

## Tests

Set the times explicitly (`os.utime(path, ns=...)`, `Files.setLastModifiedTime`), do not rely on
the clock or the file system of the machine. Cover four cases:

1. the time was cut to whole seconds: unchanged,
2. the *stored* time has no fraction, the file's has one: unchanged,
3. the time was cut **and** the content differs: reported as damage when the file is read,
4. rewritten within the same second, both times with a fraction: changed.

## Where it is implemented

In [BroomCabinet](https://github.com/bernardladenthin/BroomCabinet): `same_mtime` in
`Python/PyFixity/fixity.py` (also used by PyB2Verify) and `Python/PyMirror/common.py`,
`isSameLastModified` in `Java/JFileInventory`.
