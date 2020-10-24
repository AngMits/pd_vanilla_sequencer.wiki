# The main patcher

The initial form of the patcher displays the main controls for the sequencer.

The core of the sequencer resides in the SeqCtrl window (and patch) that appear on the top left corner of the window.

The main controls, with short explanations, are:
<details open>
<summary><b>Next</b></summary>

This button will move the sequencer to the next set of commands. Regarding the internal command structure and the respective flow, please refer to the relative section of this wiki.

</details>

<details open>
<summary><b>Rewind</b></summary>

This button will return the internal _qlist_ object to the **very beginning** of the command sequence.

There are **two** uses for this control:

1. The initialization of the work.

2. Resetting the commands, so that a performance/rehearsal/demo can start from the very beginning.
</details>

<details open>
<summary><b>Active<b></summary>

This **switch** has a **passthrough** function. Whenever it is "on", the key `spacebar` will nudge the commands forward. Whenever it is "off", nothing will happen.

This switch affects the functionality of **Rewind** as well.
</details>

<details open>
<summary><b>Go To<b></summary>

This control will force the commands to go to **the specified command section number -1**.

This prepares the sequencer to move the specified command set when the user clicks on **Next** or uses the `spacebar` key.

Please note that this control is not connected to the **Active** switch, to allow for flexibility when preparing for a specific section.
</details>

<details open>
<summary><b>Open<b></summary>

This control will display the contents of the text sequencer. It can be used to make changes, or review the content.
</details>

<details open>
<summary><b>Read<b></summary>

This control will "read" any text file, and **replace** the contents of the sequencer.

Please use with caution during a performance/demo/rehearsal, as it can render the engine unusable.
</details>

<details open>
<summary><b>Save<b></summary>

This button will prompt the user to save the contents to a new text file. It has been implemented to allow each user to create command sections during the testing/use of this sequencer, or the development of new command sections for modified versions.
</details>