## Initial Startup
Go and download the editor from the git hub. The editor is prebuilt, so no need to worry about compiling it.  
[Click Here](https://github.com/therandomuser/ParEdit/releases) to go to the latest stable release Release or,  
[Click Here](https://github.com/CANA-Dan/ParEdit/archive/refs/heads/Beta.zip) to download the latest beta release of the editor. Once you've downloaded the .Zip/.7z file, move it to somewhere you wont forget and unzip it. if you grab the .7z file from release, you'll need to extract it with something like 7zip, WinRAR, or WinZip. Its recommended to also install GitHub desktop (or any other git cloning software). this can allow you to get easier updates, without the need to download the entire install every time you wish to update.

Once you open the editor, the first thing you should see is a popup allowing you to choose a location. The location can be any folder as long as it only contains your custom songs and nothing else, or you can make this folder the official paradiddle song folder which would be located in ‘Documents/Paradiddle/Songs’.  
If you are on quest, create folder (on your desktop, or documents or something) for levels to go into.

<img src="https://user-images.githubusercontent.com/24213630/204710382-6bc20b2d-064f-45e9-9fe7-4063d265bc41.png" width=50%>
<img src="https://github.com/CANA-Dan/ParEdit/assets/24213630/97ea4495-d35f-454d-9714-244383f54f6d" width=50%>

If your location is correct, any levels in your custom songs folder will appear in the scroll box to the left.  
you can use the search bar at the top of the scroll box to search for levels, or create your own using the text box at the bottom.

When making the level, it is recommended to name it with both the artist and song name (for example Igorrr - Downgrade Desert), as this can allow for quicker searching of that level if you need to find it at a later date.  
Alternatively you can star the level for it to appear at the top of the list next time you refresh.

Some settings that may be worth changing are Threading Count in Audio, and Spectrogram settings. Its generally a good idea to set this to 75% of your CPU threads (with atleast 1 thread open for the system and ParEdit itself). **Note:** audio threading count is 2x what it actually reads as. 8 means 16 threads are used.  
I have 16 threads, so 12 and 6 is generally what I set these two too. If you have a GPU with 8 gigs of vram and 16 gigs of system memory, you can set the spectrogram bins and samples to 512 for each for the best visual quality, and set spectrogram mesh quality to high.

if you want more information on each setting, you can [Click Here](https://github.com/CANA-Dan/ParEdit/wiki/Settings-Guide)

## Setting up your Meta Data
Once you've created a level, it will be added to the list. Its probably a good idea to star this level, just so you can find it more quickly later.  
Click Edit, and youll now appear in the metadata screen. there are 4 main sections to this screen; level management, song metadata, audio files, and drum set management.

### Level Management
![image](https://github.com/CANA-Dan/ParEdit/assets/24213630/f915e42d-a79b-4e0f-8f27-ff98d25e7145)

you can create new levels here, duplicate whatever level is currently selected (intended for easier creation of lower difficulties), import a recording made in paradiddle, or delete a difficulty.

Recordings are a bit like midi files, but they are in a json format. if you are experienced in drumming by ear, recordings can be a quick way to get mapping placed down and turned into a sharable level. you can also use this to turn paradiddle recordings into midi files.  
Difficulty deletion must be done with care as this operation is unrecoverable; the item isn't moved to the recycling bin, its just outright deleted.

For now, click `Create` or `Edit` on the appropriate difficulty.

### Song Metadata

<img src="https://user-images.githubusercontent.com/24213630/204714771-604e5f76-c652-4d51-938e-ff376e78228c.png" width=35%>

Songs have quite a few fields, but dont worry its not too overwhelming. heres a quick rundown of each and when to use them. if you need any help, use the tool tips for a quick reference.

***Song Name*** is the name of the song. this doesn't include anything like `feat. lil artist name` or `Jackie's remix`. this is just the song name.

***Album Name*** if this song only appears in one album, then just put the album name. if this song appears in multiple albums (for example, best of, or remix albums), use the original album name, unless this song is different in the album you are bulling from. Alot of classic rock artists will remix or "remaster" their songs on newer compilation or `best of` albums. in this case, you'd put the compilation or best of album if the song is legitimately different.

***Artist Name*** is where you put the releasing artist name.

***Additional Artists*** is where you put any other artists composers, musician, ect, who worked on the song. all the people that are featured essentially (feat. lil artist name).

***Genres*** should ideally be kept simple. dont put an obscure genre in here, or its going to make your song hard to search for. use `metal`, `rock`, `jazz` and avoid stuff like `industrial`, `spitter`, `noise`. If you need to, use two genre tags, one for the obscure genre tag name and one for the more well known genre name.

***Map Creator*** should be the name you want to be known as on ParaDB. its best to make this your discord name for recognizability.

***Cover Image Name*** use the file name in your directory. **Note**, you must include the actual file in the level location. dont just point to somewhere on your hard drive.

***Complexity*** should be set to whatever complexity the song is within its difficulty level. really technical stuff would get a high complexity, which simple stuff would get a low complexity.

***Velocity Control*** should generally be toggled on for higher difficulties, while left off for easier ones. it forces the player to play close to the difficulty you specify in the mapping. leaving this off will allow the player to play with whatever hit strength they want.

***Song description*** should be what you want to appear in ParaDB. you can put stuff like html in here if you want custom layout information, colors, or tables.

### Audio Files
<img src="https://github.com/CANA-Dan/ParEdit/assets/24213630/313be1e6-17f0-4b26-b577-7d7887d57717" width=40%>

Paradiddle (and ParEdit for that matter) can support multiple audio tracks. This can be separated drum tracks (stems), or lyric and guitar tracks. Really whatever you want. there are a couple of programs out there to extract stems from audio, but the main one used by other paradiddle mappers is [This one Here, Stemroller](https://www.stemroller.com/). it requires an Nvidia GPU im pretty sure, but its free, and does a pretty decent job of separating audio.

The best tracks to use with Stemroller are lossless files, so avoid just ripping from youtube and try to source the best quality music you can (BandCamp for example).  
Another thing to keep in mind with stemroller is it will **tear your audio to shreds**, especially in the high end.  
This this is where your cymbals are in the mix, and it can make them sound mushy. The main benefit of using Stemroller is the drum track for the spectrogram, or audio reference when charting.
Stemrolled audio can be used as a final release for all the cool effects the game provides when you miss a note, but be warned that someone with a good pair of cans can probably hear the mushy and lacking top end.

Like the audio file, all the tracks you want to use in your project need to be in the level folder. You can use Flac, Wav, Mp3, and Ogg as your mapping formats. Flac (or even better, Wav) is generally recommended for mapping, and a vl8 or lv9 Ogg is generally recommended for map release.

***Preview File*** should be ideally 10 to 20 seconds, with a 1 second fade in and out. its a sneak peak of the song before playing. it can add alot to how the user interacts with a map, and draw their attention to your song when they may otherwise not play it.

***Spectrogram Tracks*** could be your song track, or it can be drum stems. you can have as many tracks in here as you want, but ideally you should keep it minimal. each spectrogram can take up a decent chunk of ram, so keeping this below 3 tracks is recommended.

***Drum Tracks*** is all the drum stems you have, up to a max of 4. these tracks will be muted depending when you missed a note. the order of adding is important depending on the number of tracks;  
1 Drum Tracks: All Drums.  
2 Drum Tracks: Track 1 is Kick, Track 2 is all other drums.  
3 Drum Tracks: Track 1 is Kick, Track 2 is Snare, Track 3 is all other drums.  
4 Drum Tracks: Track 1 is Kick, Track 2 is Snare, Track 3 is Cymbals, Track 4 is Toms.  
If you have a drum track that doesnt fit this order (for example you just have Toms and Kick), use a short blank audio file in the place of Snare and Cymbals. Just make sure you have those drums represented in the song tracks; dont merge them with another drum.

***Audio Tracks*** is all the Tracks that aren't your drum tracks. this can be the entire song (ie, if the song isnt stemmed at all), or it can be lyrics, guitar, bass tracks, ect. you can have a max of 5 tracks in here.

### Drum set Management

theres a bit of a process when making a kit to use for a map, but generally there are 2 parts to it.

the first is making the kit and the second is tuning it.
A very easy way to make a kit (and probably what id recommend if you are inexperienced) is to just import the kit from any map you like, or import a kit that youve made previously. If you want to make something more special for the map and create the kit from scratch, you can [Click Here.](https://github.com/CANA-Dan/ParEdit/wiki/Creating-Custom-Drum-sets#creating-drum-sets)
you can do both these operations via the `Import Drum-Kit` button.

<img src="https://github.com/CANA-Dan/ParEdit/assets/24213630/19233a3e-002e-46fd-9222-31e60f2b1bbe" width=50%>

later as you are mapping, if you hear anything that doesn't exist in the current kit (for example a china), you can add that via the `Add Instrument` button.

<img src="https://github.com/CANA-Dan/ParEdit/assets/24213630/7abc5f64-6d7d-49e0-a4be-bdd59948c073" width=75%>

once you've added the instrument you want, you can modify its attributes here.  
You can set the drum type from here if you want to change it, and you can set the override. Only some instruments have overrides (for example snare or Hi-hat). This is essentially a special instrument within its class and it will have a different look and sound than the base instrument.

ID allows you to have multiple drums of the same class in the same map. If you dont have multiple drums, leave it ID 0. if you have 2 or more drums, set the ID higher the less often the drum is used (or the less "core" to the song the drum is). For example, a drum that's used 80% of the time should be set to ID 0, a drum thats used 15% of the time should be ID 1, and a drum used 5% of the time should be ID 2.

Pitch and Volume can be used to tune the drum. You can tweak these values here in the metadata screen, but a much better method is to tune in the map itself or tune in game. [Click Here](https://github.com/CANA-Dan/ParEdit/wiki/Creating-Custom-Drum-sets#tuning-drum-sets) to get a more in depth guide on how to tune drums.

Location is generally intended for debugging purposes, but scale can allow you to do some kinda wacky stuff (like make oblong drums, or super tall drums). generally you can ignore these values as they are for debugging purposes more than anything atm.

Midi IDs allows you to remap drums to other midi notes, and this is where you set center/edge midi value (as well as open/closed for hi-hat). The default values follow the midi percussion standard, but this is exposed to the user to allow them to make custom midi mappings for stuff like [Midi Importing](https://github.com/CANA-Dan/ParEdit/wiki/Midi-Importing-Guide)

Alright, with all that out of the way you should hopefully have your map fully setup and it should look something like this.

<img src="https://github.com/CANA-Dan/ParEdit/assets/24213630/79241971-a34a-4497-88b2-380b16743898" width=75%>

If the Edit Level button is red, read the tool tip to see whats going wrong. fix any issues, and click Edit Level.

