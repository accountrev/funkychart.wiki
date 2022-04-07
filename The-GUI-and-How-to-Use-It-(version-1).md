# The FunkyChart GUI, and how to use it *(version 1)*
## Introduction
If you have already converted your chart in a Lua file for FunkyChart, it is now time to use the in-game GUI. The script itself should've been included with the zip file that you downloaded.
## Executing for the First Time
Upon executing for the first time, you will see many things happen in front of you.
### Notifications
![Screenshot 2022-04-07 182722](https://user-images.githubusercontent.com/55156874/162329730-45a28dca-33ef-4047-891e-552d24c36b10.png)<br><br>
Notifications will be the way the GUI will talk to you. They mainly pop up when you executed the script, load a chart, save a chart, play a chart, or when an error occurs.<br>
All notifications make a noise when they appear. If you want to disable notification sounds, you can enable that in the Options menu (WIP).
### Menus
![Screenshot 2022-04-07 183917](https://user-images.githubusercontent.com/55156874/162330975-28e98550-b7c0-4b4e-a019-2e7fc17f61e6.png)<br><br>
Every time you execute the GUI, the menus will be closed. Click on the arrow to open them.<br>
We will cover the menus in a future section.<br><br>
**In the background, new folders have been made for you. Let's see how you can use them to load your chart.**

## Chart Implementing
This section will show you how to implement your chart for future use.
### Enable File Extensions
![image](https://user-images.githubusercontent.com/55156874/162336020-77b7dfad-2aa7-418e-9b4e-512a123013b3.png)<br><br>
Before starting, please enable the option "File name extensions" in File Explorer. This is to avoid confusion for later.<br>
This can be found under the View tab above.

### Finding your files
Find your converted chart files. You should have a chart file and audio file.<br>
![image](https://user-images.githubusercontent.com/55156874/162335319-5499ed2f-a376-4a00-8654-ae1100cd7d26.png)<br><br>
### Locating the FunkyChart folder
First, you need to find your executor folder.
For Synapse X, it should like this.<br>
![image](https://user-images.githubusercontent.com/55156874/162335506-28e6572c-60d4-4431-b345-e9435821cb94.png)
<br><br>
For Krnl, it should like this.<br>
![image](https://user-images.githubusercontent.com/55156874/162335657-6c789dd6-f20a-4d46-90e2-c9fab9bc81bc.png)
<br><br>
Go into the folder called "workspace".<br>
Then, you will find a folder called FunkyChart.<br>
There will be two folders, one called "Charts" and another called "Audio".<br>![image](https://user-images.githubusercontent.com/55156874/162335803-33dcde49-c3b5-4a1b-8573-da7886f8b842.png)<br><br>
Put your chart file (the .lua one) into Charts, and the audio file (.mp3) into Audio.<br><br>
You are set. Now scroll down for a explanation of the menus.

## The Menus
![image](https://user-images.githubusercontent.com/55156874/162331266-97881dc8-15c3-42b2-8392-02b3bf8647a2.png)<br><br>
The menus. This is where everything happens.<br>
I will now cover all of the functions of the menus in this section.<br>
### Main
![image](https://user-images.githubusercontent.com/55156874/162331454-b444781d-8e65-4d2c-a34f-1d5376f61d31.png)
#### Play Chart
Plays the chart that you loaded. Note that a chart must be loaded FIRST before pressing this, otherwise you might get a funny little notification.<br>
![image](https://user-images.githubusercontent.com/55156874/162331590-6e09ae5a-54d2-4220-a36b-e71ebddda7f5.png)<br><br>
#### Autoplayer
This will launch wally-rblx's [funky-friday-autoplayer](https://github.com/wally-rblx/funky-friday-autoplay), which made this project possible.<br>
I am not responsible for any changes made with the autoplayer by the way.
#### DestroyGui
Destroys the GUI from your client. You will need to re-execute the GUI in order for it to come back.<br><br>
### Options
![image](https://user-images.githubusercontent.com/55156874/162331960-296682f7-3c05-41c8-815c-b5a50baa8286.png)<br><br>
#### Loading
This is where you will type your chat filename that you inserted into the Charts folder.<br>
Here's how it works:
1. Get the file name of your chart. If my chart's filename is "FreedomDive.lua", I would type in "FreedomDive.lua" in the text box.
2. Press Load Chart. A cool notification will pop up saying that your chart has been loaded and saved.<br>
![image](https://user-images.githubusercontent.com/55156874/162332382-e47f822b-dfa5-4106-bffc-3f64da4b9965.png)<br><br>
If an invalid filename is inserted, you will get an error instead saying that it didn't exist.

#### Chart - Prevent Error Lag
At some point during development, there was a point during playing where if you were not inside a stage's hitbox, a massive spam of error will clog the developer console and your game will lag massively. This is intended as Funky Friday is trying to load a background, and the game believes you are inside a stage hitbox.<br>![image](https://user-images.githubusercontent.com/55156874/162332919-074fdff6-e704-4568-a8a8-18d7a97ae06f.png)![image](https://user-images.githubusercontent.com/55156874/162333322-d4b59605-cb8c-4745-9c44-623fbabd918d.png)<br><br>
Checking the box fixes this and prevents the lag from happening by **teleporting** you to a stage before loading the chart. The chart still works if you press "Play Chart" without Prevent Error Lag, but it is recommended to be near a stage when doing this.


#### Chart - Player Side
You can choose which side to play. Want to be Player 1 (or Left)? Choose "Left". Want to be Player 2 (or Right)? Choose "Right".<br>
There is currently a bug with the GUI where the arrow sometimes does not pop up. If you want to change the player side, click here.<br>
![image](https://user-images.githubusercontent.com/55156874/162333695-bcb3377a-d9de-4983-89c0-ce05e74a0453.png)<br><br>
#### GUI - Title Size
Title Size changes the title size while playing. Goes from 0 to 500.<br>
![image](https://user-images.githubusercontent.com/55156874/162333884-036b7a52-394f-4f4a-88a9-56e50d9578c6.png)<br><br>
#### GUI - Full Underlay<br>
![image](https://user-images.githubusercontent.com/55156874/162334743-a531a7fa-6d42-4ed7-8fe7-76c33d2ecce5.png)<br><br>
Gives a full underlay when playing. This mimics osu!'s 0% Background Dim.<br><br>
#### GUI - Disable Sick! Judgement
![image](https://user-images.githubusercontent.com/55156874/162334791-9c3fbd1c-8638-40fc-83e2-989373a75a3d.png)<br><br>
Removes the Sick! judegment when hitting notes on full accuracy. Again, to simulate osu! behavior.<br><br>
#### The Misc Section
![image](https://user-images.githubusercontent.com/55156874/162334820-b18677d6-2e45-46d2-80b0-76f58d431753.png)<br><br>
These are just buttons for debugging. The only one useful here is Delete Save Data, if anything goes wrong.<br><br>

## That's it.
That's it for the GUI. If you have any questions, check out the "The GUI - FAQ" questions.
