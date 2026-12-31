# Stop when the player fails

cuckoo reports an audio failure and exits with status 1. A clock with no face gives you little to go on when it falls silent, particularly with the pendulum off.

Once playback starts, the clock asks both the audio context and the player for errors every second. Either can fail for good. It can take a tick to hear about the failure, and getting the clock back takes another run.

## Considered Options

- **Check only at startup.** The first version did this. A driver failure later on left the command running with no way to tell the time.
- **Retry on the same player.** That would spare a restart if the failure were temporary. oto treats these errors as final.
