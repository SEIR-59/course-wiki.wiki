The standard prompt, which shows the logged in user and the computer name, is so much information and wasted space for most of us. So, here is how to change that.

_Be sure you are in your home directory when doing this. To get there, just type ‘cd’ and return at the prompt._

## Create Your Customization File (.zshrc):
_(you’ll do this once, and then edit this file anytime you wish to add or change any terminal customizations)._

### From your home directory in Terminal, type:
`touch .zshrc`

## Add the PROMPT customization to the .zshrc file
### 1. Open that newly created file in the editor of your choice
* _if you have installed the ‘code’ command through VSCode, you can type_ `code .zshrc`
### 2. Add the text below to the file*:
`PROMPT=''`

_*it should live on it's own line, as should all future customizations_

### 3. Between the quotes, type what you want your prompt to display
**Accepted input**
* text (WYSIWYG): will output the text as written
* % flags: insert any combination of the following data
  * %n - $USERNAME
  * %m - The hostname up to the first ‘.’
  * %. - Current directory
### 4. SAVE your .zshrc file

To see your changes, open a new Terminal window/tab.

To revert to the default prompt, simply delete the `PROMPT` line in your `.zshrc` file.

## EXAMPLE:

### To set your prompt to display the current folder, followed by the prompt `/: `
The prompt line in the `.zshrc` file should read `PROMPT='%./: '`

**Which will make your prompt appear as follows:**

`Desktop/: `

There are more fun things you can do with colors and ALIASs, and more. Click through the source link below for more information.

_source: [https://medium.com/dev-genius/customize-the-macos-terminal-zsh-4cb387e4f447](https://medium.com/dev-genius/customize-the-macos-terminal-zsh-4cb387e4f447)_
