# Start at the next unwritten frame

Superseded by [ADR 0008](0008-give-each-second-a-frame.md).

The first Go clock put a beat on the first frame it hadn't yet handed to oto. The mixer counted frames even in the silence between strikes. That kept oto asking for more and gave the clock a place to start a sound without having to know the time at the speaker.

That place moved half a second at a time. We cut the player's buffer to 2,048 frames, about 46 ms. That left less room for a slow read, and you could still hear the beat wander. A second doesn't come out to a whole number of reads.

## Considered Options

- **Keep oto's default buffer.** More sound in reserve, but a beat could be heard a full second late.
- **End the stream in the quiet parts.** Saves mixing silence, but oto pauses the player at the end of the stream. It wouldn't ask for the next strike.
