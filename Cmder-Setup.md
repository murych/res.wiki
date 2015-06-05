# How To set up minimal-looking nice `cmd` alternative
![cmder window](https://raw.githubusercontent.com/murych/res/master/windows/imgs/cmder.png)

## Download and set up `cmder`
1. Navigate [here](http://gooseberrycreative.com/cmder/) and download `cmder.zip` (or from their [_Gitub_](https://github.com/bliker/cmder) repo)
2. Unpack it wherever you like, for example `c:\tools\cmder\`
3. Open `cmder.exe` and press `Win+Alt+P` to open _Settings_ window and customize it the way you like.
4. Use it

## Set up **Far** file manager

![Far](https://raw.githubusercontent.com/murych/res/master/windows/imgs/cmder-far.png)

1. Download the latest release as archive from [here](http://www.farmanager.com/download.php)
2. Unpack files from archive in `c:\tools\cmder\vendor\far\`
3. Now open **aliases** file from `c:\tools\cmder\config\` with your text editor and add this: `far="%CMDER_ROOT%\vendor\Far\far.exe" $1 `. Now, restart `cmder`. From now, when you execute `far` command, it will launch inside your console.

## Set up **Sublime Text** inside `cmder`

![Sublime](https://raw.githubusercontent.com/murych/res/master/windows/imgs/cmder-subl.png)

1. Download [Sublime Text 3](http://www.sublimetext.com/3) or [Sublime Text 2](http://www.sublimetext.com/2)
2. Unpack files from archive in `c:\tools\cmder\vendor\sublime\`
3. Now open **aliases** file from `c:\tools\cmder\config\` with your text editor and add this: `far="%CMDER_ROOT%\vendor\sublime\sublime_text.exe" $1 -new_console:s70H`, restart. From now, when you execute `subl` command, it will launch Sublime inside your console. Also, you can open files with Sublime, using this command: `subl file-name.txt`.