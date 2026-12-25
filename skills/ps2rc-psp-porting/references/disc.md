# Disc and Memory Stick

Source: DISCPORTBENCH. One card, ARK's Memory Stick cache on.

- **10 files open at once, the 11th fails with 0x80020320.** The whole program shares them: disc files, log, saves. PPSSPP does not have
  the limit, so test on the console.
- **One image, or join the files the game streams.** 32 KB from an image: 4.5 to 5.0 ms. If a file must be opened first: 19 ms. Keeping
  9 open helps only while the game stays with few files. Images above 256 MB were not tested.
- Up to 16 KB a read: 64 KB read-ahead (11 to 43 % faster). From 32 KB: straight to the target on a 64-byte line. Off the line, at 32
  and 64 KB, through an aligned buffer. A long read runs at 15 to 16 MB/s, so 128 KB
  take about 8 ms plus the seek (calculated). Whole requests: 32 KB pieces of a 128 KB request only added work.

**Who reads** (128 KB every third picture, 30 ms of game work a picture, 33.4 allowed):

| reader | longest picture | data after, median / most |
|---|---|---|
| the game thread | **50.8 ms**, all 24 late | 50 / 67 ms |
| thread below the game, or plain `sceIoReadAsync` | 30.1 | **100 / 189 ms**, 100 / 167 |
| **thread above the game**, or `sceIoReadAsync` + `sceIoChangeAsyncPriority` | 35.1, 1 late | 33 / 50 ms |

- Above means a **lower** priority number. Measured with the game at 0x20, the reader (or the `sceIoChangeAsyncPriority` value) at 0x18,
  "below" at 0x30, the log thread at 0x40. Sound beside them was not measured.
- The reader above costs most loading pictures 1.6 ms, 5 at most. The usual advice "I/O below the main thread" starves the reader
  whenever the game is busy.
- **Never open, write or close a file in the game thread while it plays:** pictures of 41 to 51 ms, 149 once in two runs each.
- A log or save from another thread costs no picture, but the card does one thing at a time: disc data once came after 234 ms. Write
  rarely and not while the game streams.

Not measured: ARK's cache off, fragmented cards, other cards and models, a log file that stays open.
