## Download and Installation.

Go to [Releases](https://github.com/therandomuser/ParEdit/releases) and download the latest release of the editor. Move it from your download location to somewhere you wont forget and unzip it.

## Initial Startup

Once you open the editor, the first thing you should see is a popup allowing you to choose a location. The location can be any folder as long as it only contains your custom songs and nothing else, or you can make this folder the official paradiddle song folder which would be located in ‘Documents/Paradiddle/Songs’.

<img src="https://user-images.githubusercontent.com/24213630/204710382-6bc20b2d-064f-45e9-9fe7-4063d265bc41.png" width=50%>
<img src="https://user-images.githubusercontent.com/24213630/204710553-c8991d37-6af7-4922-a0fd-b43ce25038c2.png" width=50%>

If you are on quest, you may have to move the files that you want to edit/create off your quest and into a local system location. Alternatively, you could try setting the drive letter to the next letter down in the drive structure that you have. ie, if you have a C and D drive, you could try setting your quest as your E driver ("E\Quest\Internal shared storage\Paradiddle\Songs" instead of "This PC\Quest\Internal shared storage\Paradiddle\Songs").

If you have done it correctly, any maps in that folder should show up in the large scroll box on the left side of the screen after a refresh.

Once you have your location correct, in the top above the list of your songs there is a search bar. You can use this to search for any map you may have in your folder. You can also favorite a map so that when you reload the menu, it will always come up at the top of your list. 

<img src="https://user-images.githubusercontent.com/24213630/204710766-d3705b5d-e123-4677-9fb6-17c6f1d8e9d3.png" width=50%>

You can favorite a map by clicking the gray star in the top left of the album cover panel, it will turn yellow and on a refresh it will show at the top. 

## Settings Setup

Each setting has a tool tip so you can use those as reference, but if you ever need more detail you can use this [wiki page](https://github.com/therandomuser/ParEdit/wiki/Settings-Guide) to get a better grasp on them.

here are the few most important ones to note when first starting up however.

**Editor->Editor Scale** should be set depending on if you are planning on mapping a high or low BPM song. High BPM songs get high editor scales (1200+), while low BPM songs get low editor scales (500-700).

**Spectrogram->Threading count** should be set to how many threads you have minus 2. This means if you have 8 threads, set this to no more than 6. If you intend to generate really high quality spectrograms or wave forms, you will very likely need to lower this value.

You can find how many threads your CPU has in task manager in the performance tab.

<img src="https://user-images.githubusercontent.com/24213630/204712752-b9f618a6-1242-4b6a-85f4-b85d48ef0090.png" width=30%>


**Spectrogram->Audio Visualizer Type** there are two options (other than off).

+ Waveform is very quick to generate, _especially_ if you are a dual or quad core CPU. Because this mode is so quick to generate, you will need to turn down your Threading count as there is currently an unavoidable bottleneck that will cause stuttering in the code.

+ Spectrogram is much slower to generate that the waveform, but it allows you to get alot more information out of your audio. its the recommended setting to use if your system can run it. its off by default because i cant be sure that systems will be able to comfortably run it.

**Spectrogram->Logarithm** will only be available if you are using a spectrogram, and allows you to dial in what area of the spectrogram you want to look at. setting it to a higher value (like 2 or 3) will expand the lower frequencies, making them easier to see. Low values does the opposite. Make sure to set your spectrogram bins appropriately when you do this. A high Logarithm should be matched with a high bin value, and a low logarithm should be matched with a low bin value.

Once you have taken a look at those settings, you can take a quick look at the rest and then move on to the next step! One thing to take note of before you move on is the customization tab where you are able to customize how the editor looks.

## Setting up your Meta Data

Enter the file name of level you want to create, then click Create Level. The Create Level Button will be red and disabled unless you input some text.

<img src="https://user-images.githubusercontent.com/24213630/171762326-0287c1f7-e45b-4a09-95dd-6c03e8ce6347.png" width=50%>

Once you level is created, click Edit.

You are now in the Metadata Edit Page. This place allows you to change all the Metadata in a map, allowing you to setup how the player sees the map when they click on it. Click [here] if you want more information about each piece of Metadata.

**1)** When you first open the page you should see the option to create 4 difficulties, ‘Easy, Medium, Hard, and Expert.’ Choose the one that best fits the map you are trying to create. Once you click create on any 4 of those the button text should turn green and should say ‘Edit (difficulty)’. Now this is where you can add all of the Metadata for your actual song.

<img src="https://user-images.githubusercontent.com/24213630/204714771-604e5f76-c652-4d51-938e-ff376e78228c.png" width=25%>

The first 7 options should be pretty self explanatory, but heres a quick summery of all the possibly more confusing ones;
+ **Album Name:** This should be the original album name ideally. This means, you shouldn't ever use "greatest hits" as the album name. If its a single that is later released as part of an album, the name should be the later album name.
+ **Artist Name:** The band or artist that released the album should go here. 
+ **Additional Artists:** This is where you put any "ft.", "feat.", "remix", ect. artists.
+ **Genres:** This should ideally be kept very simple. in the future there will be a way to select the genre to keep things consistent, but for now ideally try to keep to genres simple and to main genre types.
+ **Velocity control:** This allows you to enable velocity for in game representation and scoring. You can use E when a note is selected in order to change its velocity when this is enabled.

for audio tracks, there are 4 options; ‘Preview, Spectrogram Tracks, Drum Tracks, and Song Tracks.’ A preview track will play when the song is selected. Its recommended to add one if you can as its gives an extra layer of quality to a song. [here’s](https://www.youtube.com/watch?v=Xuom3QifY1Q) how to create one of those in Audacity. 

You should ideally always want to specify a separated drum track for your spectrogram. This is the audio file that will be turned into a spectrogram in the editor. A separated drum track (or drum stem)can be a massive help with mapping as it makes note placements much clearer. For the drum and song tracks, most of the time you will want to use stems for these. Without going into too much detail, a stem will be a separated piece of the audio from whatever song you choose, for example ‘Drums, Vocals, Bass’. A decent free program you can use to get these is called [StemRoller](https://www.stemroller.com/).

**2)** Once you have all the Metadata options set up, the last thing to do before you can start creating your chart is set up your drum-kit.

<img src="https://user-images.githubusercontent.com/24213630/204717709-6a08d17c-c487-46c7-8cd3-431ff490c0d1.png" width=25%>

The recommended way to do this is to create a kit in game and then import it into the editor. All of your saved drum sets from the game will save into ‘Documents/Paradiddle/DrumLayouts’. Once you do this, some basic settings to have are to make sure your volume is set to 1 and your pitch is set to 1 (unless you change it otherwise) and your kick drum velocity around 80-86 for default.

All of the drum ID’s should be 0. Any repeat drums will be given the next lowest value without creating duplicates (1, 2, 3, ect). Click save settings and now you can ‘Edit Level’!

## Get to know the editor

Once everything is looking good, click Edit Level. All your currently unsaved settings will be applied when you do so.

Now that you are in editor, it is strongly recommended to press escape (or click options) to get to the in editor settings menu. Hidden behind the options menu is a good explanation of all the movement, selection, and edition controls and how to work with cursor precision.

<img src="https://user-images.githubusercontent.com/24213630/204718391-aa526360-eab5-45a8-821a-7eb5b734d229.png" width=50%>

Once you have read through the controls, if any of them aren't to your liking, you can head down to the customization->controls to edit any of them. Customization is also a good place to edit other things about the editor, like the spectrogram color theme, or the highway.

## Setting up BPM

Once you've read through the settings and gotten an idea on how they work, you can start setting up your highway. On the right side, there's a red BPM change block. Click on the little UI window to get the settings panel up.

<img src="https://user-images.githubusercontent.com/24213630/177022545-82717b98-1b9a-4b0e-8067-f5ae3dd75b92.png" width=25%>

In here you can input the BPM and time signature of the song. If the start of the song doesn't match up with the bpm, even though you know its correct, place down a bpm change at the first clear sound (could be anything, piano, guitar, drums, ect) and use that for timing instead.

<img src="https://user-images.githubusercontent.com/24213630/177021840-e6b27c31-4e62-43ac-8914-d7071aaa5adf.png" width=50%>

And you are off and ready to start mapping!!

## Advanced BPM management

If you want a more perfect intro bpm wise (so its not starting half way through a BPM change), you can go to the previous bpm change, click the panel to change the BPM, then click Additional Settings. This will open the BPM Calculator, an exceptionally powerful bpm management tool. This can allow you to quickly find the exact bpm between two bpm changes (the current one and the next one).

<img src="https://user-images.githubusercontent.com/24213630/177021935-15bcac6b-77b9-4d3e-ad76-ea5063a83698.png" width=50%>

As you can see in the image, we aren't at a whole bpm value. In this case im going to set Beats to 1, and the bpm will change accordingly. Click done and the new bpm will be applied to the highway.

<img src="https://user-images.githubusercontent.com/24213630/177022007-dbca7495-d75b-4b1c-8ec9-2647b0eea321.png" width=50%>

Nice new we have a nice clean BPM to work with.

You can also use this to deal with drift. As you can see in the image below, the bpm is a bit off as the full beat line should be matching up with it. 

<img src="https://user-images.githubusercontent.com/24213630/177022230-894cf3e8-f1d7-44c9-9629-ef8c6d72480c.png" width=50%>

To fix this, place down a bpm change one the beat line that you wish to use to recalculate everything with. Next, scroll to the actual location you wish for the beat line to be (in this case im going to scroll back a small bit in 128th cursor precision), and bring up the advanced BPM management panel.

<img src="https://user-images.githubusercontent.com/24213630/177022320-03294cc8-3a1d-4071-a141-3ceb7c445373.png" width=50%>

Click "Move to Cursor". The BPM change will snap to the location of the cursor, *and* it will recalculate for both the current and previous bpm change so that it keeps the same relative bpm. Note that you can disable note movement which is enabled by default. If you just want the BPMs to adjust, but you want to leave the notes alone, deselect "Notes adjust to BPM" 

<img src="https://user-images.githubusercontent.com/24213630/204720398-4d1c738e-905b-402c-bcf0-34f6b2c7a239.png" width=30%>

if we go to the previous BPM, we can see that the bpm now reads 97.524 instead of just 97 that it was before. I guess i was half a BPM off. Note that the longer the section you calculate over, the higher the accuracy you'll be able to get with this method. Also note that quantized music generally doesn't use bpm values with decimal values like this, so in this instance im going to round it to 97.5, which i suspect is accurate.

<img src="https://user-images.githubusercontent.com/24213630/177022449-4c8bdb2b-6ec5-475b-b74c-4a8d8000acae.png" width=30%>
