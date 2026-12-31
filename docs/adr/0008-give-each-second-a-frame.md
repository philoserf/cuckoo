# Give each second a frame

cuckoo gives the beat and the strike the same starting frame, worked out from the second the timer aimed for. This replaces [ADR 0004](0004-start-at-the-next-unwritten-frame.md). We kept the short buffer. What went away was the 46 ms step between places a beat could fall.

On each read the mixer compares the frames handed over with the time since the first read. It keeps the furthest lead, giving back a frame a read to allow for drift. After a stall it takes a fresh reading. We allow another 20 ms for the timer to wake late. If the frame has gone by, we start at the first one still ours to write.

That keeps the beats a second apart. How long after the second you hear one still depends on the sound queued ahead of it.

## Considered Options

- **Start at the next unwritten frame.** Simpler, but even with the small buffer the interval between beats could be off by a whole read.
- **Aim for the second at the speaker.** We'd have to know how much sound is queued all the way to the speaker, including the part the operating system looks after.
