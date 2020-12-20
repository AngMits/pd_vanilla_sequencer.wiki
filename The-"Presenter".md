# The "Presenter"

The "presenter" abstraction was not part of the sequencer. It was developed to allow for handheld presentation devices (known as "clickers") to be used to advance the sequencer.
The presenter is based on a standard presenter with 4 keys.

### Key 1

Forward: This key will advance the sequencer to the next segment of processing.

### Key 2

Back: This key will rewind the sequencer to its beginning. This was a decision based on linear sequencing. It is possible to implement a **true** _ backward_ function, with a little finesse.

### Key 3

The start/stop presentation key delivers two different keys. Currently, they aren't bound to anything. It is possible to use those keys as controllers for the DSP.

**Caution:** Depending on the physical topology of the keys, it might be risky to have something like that in place. However, it can be helpful if the performer/user cannot have the aid of a technician.

### Key 4

Blackout: This is equivalent to the `b` key. Currently not bound anywhere. Suggested use is the implementation as a "kill switch", or (if older ideas are to be used), as a _PANIC_ button.¬¬
