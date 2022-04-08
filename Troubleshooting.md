# Troubleshooting
Did something go wrong with the converter or the GUI? Here are some of the most common problems and results for FunkyChart.
# Converter
## Error Codes
If you accidentally (or purposefully lol) did something wrong while using the converter, there is a 99% chance you will get an error message.<br>
Here are all of the error codes you can get in the converter, and their explanations:
### ERROR 01
Description: The username you provided exceeds the character limit (24). Please enter a proper username.<br><br>
Cause: ERROR 01 is an error you can get if you enter an username that exceeds over the 24 character limit.<br><br>
Fixes: Enter a username lower than 24 characters, or don't put anything at all.<br><br>
### ERROR 03
Description: No file provided or file already exists. Please select a file when asked.
<br><br>
Causes: This happens when you close out the File Explorer window and didn't select a file, or you saved a copy of a file wherever the original file was.
<br><br>
Fixes:
1. Do not close out the File Explorer window.
2. Save the file somewhere else so it doesn't interfere with the original file.
<br><br>
### ERROR 04
Description: Something is wrong with the beatmap you selected. Please try again and refer to this dictionary.
<br><br>
Causes: Either your osu! beatmap file was tampered with, or it is corrupted. 
<br><br>
Fixes:
1. Redownload and reinstall the beatmap you are trying to convert onto osu!, then try again.
2. Try another beatmap.
3. If any of this doesn't work, contact me. It might be a bug with the converter.
<br><br>
### ERROR 05
Description: This beatmap is not designed for !mania. Please select an actual !mania beatmap file. Beatmap file mode (must be 3): [NUMBER]
<br><br>
Causes: You selected a beatmap that wasn't designed with osu!mania in mind (either you selected !standard, !taiko, or !catch).
<br><br>
Fixes:
1. Try an osu!mania beatmap next time!
2. If any of this doesn't work, contact me. It might be a bug with the converter.
<br><br>
### ERROR 06, 07, 09
Description: This beatmap is missing a key component in the [SECTION] section. Try again and refer to this dictionary or try another beatmap.
<br><br>
Causes: Either your osu! beatmap file was tampered with, or it is corrupted.
<br><br>
Fixes:
1. Redownload and reinstall the beatmap you are trying to convert onto osu!, then try again.
2. Try another beatmap.
3. If any of this doesn't work, contact me. It might be a bug with the converter.
<br><br>
### ERROR 08
Description: This beatmap is designed with [AMOUNT] keys in mind. Please select an !mania beatmap with 4 keys.
<br><br>
Causes: The osu!mania beatmap you selected isn't 4 key. It can also mean that your osu! beatmap file was tampered with, or it is corrupted if you know the beatmap is 4 key.
<br><br>
Fixes:
1. Recheck if you got the right beatmap.
2. Select an osu!mania beatmap with 4 keys.
3. If any of this doesn't work, contact me. It might be a bug with the converter.
<br><br>
### ERROR 10
Description: Something went wrong while parsing the notes. Please try again or choose a different beatmap.
<br><br>
Causes: Either your osu! beatmap file was tampered with, or it is corrupted.
<br><br>
Fixes:
1. Redownload and reinstall the beatmap you are trying to convert onto osu!, then try again.
2. Try another beatmap.
3. If any of this doesn't work, contact me. It might be a bug with the converter.
<br><br>
## I downloaded the converter, but there is only a .py file?
You might've downloaded the source code on accident instead of the actual release. All releases can be [found here](https://github.com/accountrev/funkychart/releases/latest). It is a zip file called "FunkyChart_ver#.##.zip".
## A Python error just popped up on my screen/the converter is not opening/I'm having other issues not listed here!
Before assuming things, make sure you are using the latest version of the converter. The issue that you have may be fixed. You can redownload it [here.](https://github.com/accountrev/funkychart/releases/latest)

All errors like this should be reported to me **as soon as possible**. This is to make sure no one else gets into a problem with that.<br><br>
You can report it in the Issues tab on this repo, or DM me on Discord (**accountrevived#0686**) and I will reply to you ASAP.
<br><br>
# GUI
## No Audio / When I play a chart, there are no notes and the timer is set to 0:00!
This is a very common issue, and usually the fault here is the person converting it (sorry, but it's true!).<br><br>
**There are various reasons this can happen:**
### 1. Forgetting to put the audio file in.
When you load a chart, the GUI tries to find the actual audio file that is connected with the chart. If such file does not exist, it will not load anything at all, resulting in this issue.

On Synapse X, this issue can be shown with no notes playing and the timer setting to 0:00.<br>
On Krnl, you may get no effects whatsoever, but the GUI will give you an error ("Load a song first you dummy!").<br><br>
To fix this, you need to put the audio file inside of FunkyChart/Audio folder in order for it to recognize your audio.
### 2. Changing the audio filename
Maybe you have done this out of habit, but you may have accidentally renamed the audio file to something else.<br>
**You are not supposed to rename the audio file, or the GUI won't recognize it.**<br><br>
To fix this issue, you can:
1. **(Easy way)** Rename the audio file to its original name.
2. **(Hard way)** Go into the chart file with a text editor, and edit out the name being used to the current one.
After that's done, reload the chart.
### 3. Unsupported executor
Currently, only Synapse X and Krnl are supported, but other executors may not have the same functionality as these two.<br>
This may be issue if you are using an unsupported executor. Check if your executor supports:
1. makefolder()
2. writefile()
3. readfile()
4. delfile()
5. isfile()
6. getgc()
7. getcustomasset()
## My chart isn't loading / "[NAME].lua does not exist."
This means that the GUI isn't recognizing the file you are typing in. This is also a very common issue.<br><br>
### 1. Turn On "File name extensions" (Missing .lua extension)
![image](https://user-images.githubusercontent.com/55156874/162336020-77b7dfad-2aa7-418e-9b4e-512a123013b3.png)<br><br>
In my page "The GUI and How to Use It", I mentioned:

> Before starting, please enable the option "File name extensions" in File Explorer. This is to avoid confusion for later. This can be found under the View tab above.

This is useful to find the exact filename for your chart, and it shows you that the file has a .lua extension! You can then copy down the filename exactly, and it will work.
### 2. Forgetting to put the chart file in.
When typing the filename for your chart, the GUI tries to find the chart with the exact name. If such file did not exist, it returns with "[NAME].lua does not exist."<br><br>
You need to put the chart file under FunkyChart/Charts in order for the GUI to recognize it.
### 3. Unsupported executor
Currently, only Synapse X and Krnl are supported, but other executors may not have the same functionality as these two.<br>
This may be issue if you are using an unsupported executor. Check if your executor supports:
1. makefolder()
2. writefile()
3. readfile()
4. delfile()
5. isfile()
6. getgc()
7. getcustomasset()
### 4. Easier filename
If typing the whole entire filename is hard for you, rename it to something more simpler.
### 5. Chart may be generated incorrectly
From version 1.02 down, charts that were generated were possibly unfinished during conversion.<br>
If you the converter with these versions, please redownload the converter [here](https://github.com/accountrev/funkychart/releases/latest) for the latest release.
## My game is lagging a lot when playing a chart
Your only solution may be to turn on **Prevent Error Lag** in the Options menu, under Chart. As previously mentioned in The GUI and How to Use It:

> At some point during development, there was a point during playing where if you were not inside a stage's hitbox, a massive spam of error will clog the developer console and your game will lag massively. This is intended as Funky Friday is trying to load a background, and the game believes you are inside a stage hitbox.<br>![image](https://user-images.githubusercontent.com/55156874/162332919-074fdff6-e704-4568-a8a8-18d7a97ae06f.png)![image](https://user-images.githubusercontent.com/55156874/162333322-d4b59605-cb8c-4745-9c44-623fbabd918d.png)<br>
Checking the box fixes this and prevents the lag from happening by **teleporting** you to a stage before loading the chart. The chart still works if you press "Play Chart" without Prevent Error Lag, but it is recommended to be near a stage when doing this.
## "Load a song first you dummy!"
This error is common within Krnl users, as this pops up when your press Play Chart.<br>
The real reason this pops up because there is no audio file loaded in the GUI.<br><br>
Please refer to the "No Audio / When I play a chart, there are no notes and the timer is set to 0:00!" section of this page.
## I have an issue that's not on here!
If you have any questions or issues, you can report it in the Issues tab on this repo, or DM me on Discord (**accountrevived#0686**) and I will reply to you ASAP.
