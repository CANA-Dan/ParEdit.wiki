## Download and Installation.

Go to [Releases](https://github.com/therandomuser/ParEdit/releases) and download the latest release of the editor. Move it from your download location to somewhere you wont forget and unzip it.

## Initial Startup

open the editor and input your custom songs location in the bottom right. The location you input does not have to be the actual paradiddle file location, it just has to be a folder containing nothing but your custom songs. put it on your desktop even if you want.

If you are on quest, you may have to move the files that you want to edit/create off your quest and into a local system location. Alternatively, you could try setting the drive letter to the next letter down in the drive structure that you have. ie, if you have a C and D drive, you could try setting your quest as your E driver ("E\Quest\Internal shared storage\Paradiddle\Songs" instead of "This PC\Quest\Internal shared storage\Paradiddle\Songs").

<img src="https://user-images.githubusercontent.com/24213630/171749798-712ceada-0f94-4c51-84b9-1c9eea10d5dc.png" width=50%>

once you have your custom songs location correct, your maps (if you have any) should show up in the large scroll box on the left side of the screen.

## Settings Setup

Each setting has a tool tip so you can use those as reference, but if you ever need more detail you can use this [wiki page](https://github.com/therandomuser/ParEdit/wiki/Settings-Guide) to get a better grasp on them.

here are the two most important ones to note when first starting up however.

**Editor Scale** should be set depending on if you are planning on mapping a high or low BPM song. High BPM songs get high editor scales (1200+), while low BPM songs get low editor scales (500-700).

**Use Low Frequency Mode** should be turned off if you want to view all the frequencies, but you can turn it on if you want to view the low frequency sounds of the song really well (like kicks, toms, and snares, ect). Make sure to crank the spectrogram bins to 512+ if you enable this.

## Setting up your Meta Data

Enter the file name of level you want to create, then click Create Level. the Create Level Button will be red and disabled unless you input some text.

<img src="https://user-images.githubusercontent.com/24213630/171762326-0287c1f7-e45b-4a09-95dd-6c03e8ce6347.png" width=50%>

Once you level is created, click Edit.

You are now in the Metadata Edit Page. This place allows you to change all the Metadata in a map, allowing you to setup how the player sees the map when they click on it. Click [here] if you want more information about each piece of Metadata.

**1)** At the bottom right, select the difficulty you wish to make, then at the top left input all your Metadata. you can use the get buttons if you want to go directly to the file location to get the name of the file more easily. You can alternatively input it manually. Of these input feilds, its a good idea include a spectrogram audio file. If you dont set one manually, the editor will pick the top most drum or song track, which may not be the track you want. If you only have a single song track, then you can leave the spectrogram field empty. If you have multiple audio/drum tracks, you must mix them down to a single duel channel audio track for the spectrogram. [Heres](https://youtu.be/W-51cjlk2fk?t=70) a guide on how to do that in audacity.

additionally, for v1 of Paradiddle, the game will start to include a preview track so you can know what you are going to be playing. [Heres](https://youtu.be/Xuom3QifY1Q) how to one of those in audacity.

<img src="https://user-images.githubusercontent.com/24213630/171766923-6e4880db-3eb4-4c58-a6be-1873217cd0e4.png" width=25%>

**2)** After your general Metadata is done and set, set your drum and other tracks. If you only have a regular, non split song track, then place it in other tracks. Drum tracks are intended for multiple drum audio tracks. If you are confused how to setup your drum tracks, hover the tool tip over the text input box and it will tell you how to set this up. You can have a max of 4 drum tracks, and 5 other tracks.

<img src="https://user-images.githubusercontent.com/24213630/171768761-1babee61-9805-4dc1-9457-7f907329e8cc.png" width=50%>

**3)** Finally, setup your drums. its recommended to create a drum set in game and import it, or use the "standard" set that comes with the game.

<img src="https://user-images.githubusercontent.com/24213630/171769507-0cf54736-226c-41e8-83e9-64bd4af24e2d.png" width=30%>

Keep in mind however, that a drum kit you make yourself will have its Volume Halved by default. This is a glitch on Paradiddles side, so make sure to fix this before releasing your map.

<img src="https://user-images.githubusercontent.com/24213630/171769260-0e42ceb6-14d7-4db2-8b54-49b28760be6c.png" width=20%>

## Get to know the editor

Once everything is looking good, click Edit Level. All your currently unsaved settings will be applied when you do so.

Now that you are in editor, it is strongly recommended to press escape (or click options) to get to the in editor settings menu. It has a good explanation of all the controls and it will get you started with how to use the editor. Its recommended to read from Movement controls at the top, down to the explanation of how Cursor Precision and Division Snap work.

![image](https://user-images.githubusercontent.com/24213630/171770785-e8fe6253-b0f2-499a-8049-46cea8076f2a.png)

## Setting up BPM

Once you've read through the settings and gotten an idea on how they work, you can start setting up your highway. On the right side, there's a red BPM change block. Click on the little UI window to get the settings panel up.

![image](https://user-images.githubusercontent.com/24213630/177022545-82717b98-1b9a-4b0e-8067-f5ae3dd75b92.png)

In here you can input the BPM and time signature of the song. if the start of the song doesn't match up with the bpm, even though you know its correct, place down a bpm change at the first clear sound (could be anything, piano, guitar, drums, ect) and use that for timing instead.

![image](https://user-images.githubusercontent.com/24213630/177021840-e6b27c31-4e62-43ac-8914-d7071aaa5adf.png)

And you are off and ready to start mapping!!

## Advanced BPM management

If you want a more perfect intro bpm wise (so its not starting half way through a BPM change), you can go to the previous bpm change, click the panel to change the BPM, then click Additional Settings. This will open the BPM Calculator, an exceptionally powerful bpm management tool. This can allow you to quickly find the estimated bpm between two bpm changes (the current one and the next one).

![image](https://user-images.githubusercontent.com/24213630/177021935-15bcac6b-77b9-4d3e-ad76-ea5063a83698.png)

As you can see in the image, we aren't at a whole bpm value. In this case im going to set Beats to 1, and the bpm will change accordingly. Click done and the new bpm will be applied to the highway.

![image](https://user-images.githubusercontent.com/24213630/177022007-dbca7495-d75b-4b1c-8ec9-2647b0eea321.png)

Nice new we have a nice clean BPM to work with.

You can also use this to deal with drift. As you can see in the image below, the bpm is a bit off as the full beat line should be matching up with it. 
![image](https://user-images.githubusercontent.com/24213630/177022230-894cf3e8-f1d7-44c9-9629-ef8c6d72480c.png)

To fix this, place down a bpm change one the beat line that you wish to use to recalculate everything with. Next, scroll to the actual location you wish for the beat line to be (in this case im going to scroll back a small bit in 128th cursor precision), and bring up the advanced BPM management panel.

![image](https://user-images.githubusercontent.com/24213630/177022320-03294cc8-3a1d-4071-a141-3ceb7c445373.png)

Click "Move to Cursor". The BPM change will snap to the location of the cursor, *and* it will recalculate for both the current and previous bpm change so that it keeps the same relative bpm.

if we go to the previous BPM, we can see that the bpm now reads 97.524 instead of just 97 that it was before. i guess i was half a BPM off. Note that the longer the section you calculate over, the higher the accuracy you'll be able to get with this method. also note that quantized music generally doesn't use bpm values with decimal values like this, so in this instance im going to round it to 97.5, which i suspect is accurate.

![image](https://user-images.githubusercontent.com/24213630/177022449-4c8bdb2b-6ec5-475b-b74c-4a8d8000acae.png)