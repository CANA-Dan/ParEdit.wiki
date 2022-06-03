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

## Setting up your first map

Enter the file name of level you want to create, then click Create Level. the Create Level Button will be red and disabled unless you input some text.

<img src="https://user-images.githubusercontent.com/24213630/171762326-0287c1f7-e45b-4a09-95dd-6c03e8ce6347.png" width=50%>

Once you level is created, click Edit.

You are now in the Metadata Edit Page. This place allows you to change all the Metadata in a map, allowing you to setup how the player sees the map when they click on it. Click [here] if you want more information about each piece of Metadata.

**1)** At the bottom right, select the difficulty you wish to make, then at the top left input all your Metadata. you can use the get buttons if you want to go directly to the file location to get the name of the file more easily. You can alternatively input it manually. Of these settings you MUST include a spectrogram audio file. Its required for the editor to work and also sets the length of the map for the game to work. If you only have a single track, then you can just use that for the spectrogram. If you have multiple audio tracks, you MUST mix them down to a single duel channel audio track. [heres] a guide on how to do that in audacity.

Heres an audacity guide on how to make a [nice Preview track], and heres a general audacity guide on how to [setup songs].

<img src="https://user-images.githubusercontent.com/24213630/171766923-6e4880db-3eb4-4c58-a6be-1873217cd0e4.png" width=25%>

**2)** After your general Metadata is done and set, set your drum and other tracks. If you only have a single track, then place it in other tracks. Drum tracks are intended for multiple audio tracks. If you are confused how to setup your drum tracks, hover the tool tip over the text input box and it will tell you how to set this up. You can have a max of 4 drum tracks, and 5 other tracks.

<img src="https://user-images.githubusercontent.com/24213630/171768761-1babee61-9805-4dc1-9457-7f907329e8cc.png" width=50%>

**3)** Finally, setup your drums. its reccommended to create a drum set in game and import it, or use the "standard" set that comes with the game.

<img src="https://user-images.githubusercontent.com/24213630/171769507-0cf54736-226c-41e8-83e9-64bd4af24e2d.png" width=30%>

keep in mind however, that a drum kit you make yourself will have its Volume Halved by default. This is a glitch on Paradiddles side, so make sure to fix this before releasing your map.

<img src="https://user-images.githubusercontent.com/24213630/171769260-0e42ceb6-14d7-4db2-8b54-49b28760be6c.png" width=20%>

## Creating your first map

once everything is looking good, click Edit Level. all your currently unsaved settings will be applied when you do so.

now that you are in editor, it is strongly reccommended to press escape (or click options) to get to the in editor settings menu. It has a good explanation of all the controls and it will get you started with how to use the editor. its recommended to read from Movement controls at the top, down to the explanation of how Cursor Precision and Division Snap work.

![image](https://user-images.githubusercontent.com/24213630/171770785-e8fe6253-b0f2-499a-8049-46cea8076f2a.png)
