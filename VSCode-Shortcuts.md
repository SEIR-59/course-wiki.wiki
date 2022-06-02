# Awesome VS Code Shortcuts

|Keyboard Symbols| Name|
|:--------------:|:---:|
| ⌘ | command |
| ⌃ | control |
| ⌥ | option/alt |
| ⇧ | shift   |

[Overview of the VS Code Interface](https://code.visualstudio.com/docs/getstarted/userinterface)

### PDF summary of all keyboard shortcuts

[For MacOS](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf)
* Note: all the shortcuts shown below are for macOS.

[For Windows](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)

[For Linux](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-linux.pdf)
* Note: Shortcuts can vary based on your current Linux distributon.

#### To edit the default shortcuts
- Pull down menu: `Code` -> `Preferences` -> `Keyboard Shortcuts`

### Launching from the command line
- You can run VS Code from the terminal by typing `code` after adding it to your PATH. 
- To add `code` to the PATH, open the Command Palette (⇧⌘P) and type `shell command` to find the Shell Command: `Install 'code' command in PATH` command.

![screenshot](https://i.imgur.com/R2sD7oX.png)

- Restart the terminal for the new `$PATH` value to take effect. You'll be able to type `code .` in any folder to start editing files in that folder or `code filename.txt` to open that file in VS Code.

### Save Your File
- `⌘S`

### Undo/Redo Typing
- `⌘Z` - undo typing
- `⇧⌘Z` - redo typing

### Increase/Decrease Font Size
- `⌘+` - increase
- `⌘-` - decrease

### Wrap text in Single Quotes, Double Quotes or Backticks
- highlight the text you want to wrap in quotes
- press `'` or `"` 
- Note: you can use the same process to wrap text in parenthesis, curly braces, and square brackets!

### Insert HTML boilerplate
- start with a file that has an `.html` extension
 - type `! + tab`

### Find a Word in a File
- `⌘F`
- Close by pressing `esc`

### Find a Word in a Project
- `⌘⇧F`
- Close by pressing `esc`

### [Side by side editing](https://code.visualstudio.com/docs/getstarted/userinterface#_side-by-side-editing)
- You can open as many editors as you like side by side vertically and horizontally. If you already have one editor open, there are multiple ways of opening another editor to the side of the existing one:

- `⌘\` to split the active editor into two.
- Open to the Side (`⌃Enter`) from the Explorer context menu on a file.
- Click the Split Editor button in the upper right of an editor. (it looks like a square split into two)
- Drag and drop a file to any side of the editor region.
- `Ctrl+Enter` (macOS: `Cmd+Enter`) in the Quick Open (`⌘P`) file list


### Toggle Comments Multiple Lines at a Time
- Highlight the code block you want to comment out, then `⌘/`
- Press  `⌘/` again to uncomment the code.
- Note: as long as you have saved your file with the proper extension: `.html`, `.css`, `.js` (etc.) the correct comment characters will be used for that language

![screenshot](https://i.imgur.com/goRFJ8a.png)

![screenshot](https://i.imgur.com/fNkHO26.png)


### Indent a Block of Code
- highlight the block of code you want
- `⌘]` - Move code to the right (alternative `tab`)
- `⌘[` - Move code to the left (alternative `⇧tab`)

![screenshot](https://i.imgur.com/FxG23x4.png)

![screenshot](https://i.imgur.com/GsebGUj.png)


### Move a block of Code
- `⌥ Up` (Up - up arrow)
- `⌥ Down` (Down - down arrow )

![screenshot](https://i.imgur.com/CWviaE1.png)

![screenshot](https://i.imgur.com/YlGhEqm.png)

- Note: some indentation may be lost in some cases

### Replace Across Multiple lines
- Highlight text to be replaced
- `⌘D` - to highlight next instance (as many as you'd like )
- `⇧⌘L` - to highlight all isntances
- <details><summary>Screenshot Highlight One Instance of Text </summary>

![screenshot](https://i.imgur.com/rzbqt3V.png)</details>
- <details><summary>Screenshot Highlight Subsequent Text `⌘D` </summary>

![screenshot](https://i.imgur.com/ckn1phO.png)</details>
- <details><summary>Start Typing (See multiple blinking cursors) </summary>

![screenshot](https://i.imgur.com/ERQ7p7n.png)</details>
-  <details><summary>Click outside of selected area</summary>

![screenshot](https://i.imgur.com/NeKG7jI.png)</details>