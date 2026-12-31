# Render the sounds once

cuckoo makes all its sounds before it opens the player. It synthesizes the tic, the tok and the four rods, and takes one call from the embedded recording. At noon all twelve calls use the same samples.

Everything is mono at the recording's 44.1 kHz until the mixer writes the same sum to both channels. We pay for the sounds at startup and keep them in memory even if the pendulum is quiet. In return, while oto is waiting for samples and the clock is waiting for the same lock, there's nothing to synthesize or decode.

## Considered Options

- **Make the sounds as oto reads.** Saves keeping the finished sounds around, but a slow render holds up both playback and scheduling.
- **Resample the call.** A recording at another rate would work. We'd have to add a rate converter for the one recording we ship.
