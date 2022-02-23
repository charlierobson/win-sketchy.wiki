Welcome to the win-sketchy wiki!

Download the zipfile of the [latest release](https://github.com/charlierobson/win-sketchy/releases) and unzip it in a suitable folder of your choosing. Run it up!

You should see something like this:

[[/images/screenie.png|SCREENSHOT]]

It's pretty simple to use. The controls are organised into 4 zones, clockwise from top left:
* The D-FILE
* The character selection
* The mode selection
* The page selection
* The macro operations

### D-FILE
This is where you will edit your masterpiece. You have 4 screens to work with. Use this power wisely.

### Character Selection
Click a character to make that the currently selected character. The selected character will have a green box around it.

### Mode Selection
Choose one of the editing modes here. They are:
* CHAR
  * Paint with the currently selected character. Right-click to erase with a space.
* BLOCK
  * Paint with sub-pixels. Left button plots pixels, right button unplots them.
* SELECT
  * Use the mouse to drag out a selection rectangle. This region will be used for FILL, INVERT, and COPY operations. The rectangle will subtly flash.
* L (G)
  * Typewriter mode. Type your brain content into the D-FILE using your fingers on the board of keys. Clicking the L button while it's selected will toggle it to G mode and so on. In G mode you type inverted characters. The INS and DEL keys will insert or delete spaces at the cursor position. The cursor keys will (surprise!) move the cursor around.
* PASTE
  * Allows you to paste the contents of the copy buffer to the screen. Selecting this mode will show the copy buffer in the top left of the screen. Drag it around with the left button to position it, then lock it in place with the right button. A new copy is automatically shown for repeat pasting operations. Clicking the paste button while already selected will change the paste mode between _overwrite_ and _merge_. The copy region will have a red border so you can tell it's active. Change mode to exit.

### Page Selection
A total of four pages are available to use. Flip between them with the buttons on-screen or use f-keys 1-4.

### Macro Operations
* CLS
  * Clears the current screen.
* FILL
  * Fills the current selection region with the selected character.
* INVERT
  * Inverts the current selection region.
* COPY
  * Copies the currently selected region ready for pasting.
* LOAD
  * Loads a text file representation of the current screen. See [[Text-file-format]] for the available formats.
* SAVE
  * Saves the current screen as text. See [[Text-file-format]] for the available formats.
