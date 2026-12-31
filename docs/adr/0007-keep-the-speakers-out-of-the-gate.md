# Keep the speakers out of the gate

The gate reads the mixer's samples without opening a sound device. To hear the hour, run `task listen`. It opens the player the same way the clock does and plays three o'clock whatever the time.

We used to open the device in two places. The listening test kept its player alive and the clock let the garbage collector close its own. You could hear the hour in the test while the clock itself went silent.

One function now opens and starts the player. Each caller still has to keep it alive. The gate can tell us how far apart the calls are, but even the listening test won't tell us whether the clock keeps running through the night.

## Considered Options

- **Open the device in the gate.** Every run would need a working sound device, and somebody would still have to listen.
- **Give the listening test its own setup.** Easy to run in isolation, but we already know the two copies can get out of step.
