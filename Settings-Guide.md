# Video Settings

## Resolution
This is more or less useless (even though, funnily enough, a lot of work went into it to make it clean to use), as you can easily resize your editor by just dragging the window. This however, allows you to cleanly dial in the resolution you want if you are OCD like me. It also allows you to set the aspect ratio you want.

## FPS Limit
This allows you to set a limit for how many frames you are allowing your GPU to render. Lowering this can help with both CPU and GPU usage, but raising this sky high can help immensely with how smooth the editor is to play.

## Screen Style
This allows you to set if you want it windowed or borderless full screen. Full screen exclusive breaks alot of things and is a whole lot of extra work, so it likely wont ever come to the editor. No real need for it tbh.

## Anti Aliasing
This allows you to get better clarity with a reasonably low cost to your GPU.
+ Fast approximate is very cheap, and removes jaggies, but it doesn't help with beat lines not spawning properly at a distance.
+ Temporal doesn't look that good if you move your camera around alot, but it works quite well with smoothing edges if you use a static camera (like with camera lock)
+ Multi Sample AA gets additional information around each pixel on a sub pixel level to deal with both jaggies, and detail loss at a distance. This is recommended to use, but its expensive, and some GPUs do not like dealing with with it.

## Render Scale
This directly brute forces more pixels to be rendered. This can be a major help with clarity but can majorly hurt performance. This setting is also GPU agnostic. This means that you may be able to use this instead of Anti Aliasing if your GPU isnt handling it well.

# Editor Settings

## Prettyify Json
This should pretty much be left on all the time as this gives you nice, readable json for your save file. I know that it can take up alot of space in comparison to compressed Json, so there is the occasional use case for non pretty json. For the sake of cleanliness however, best to leave it on.

## Auto Save and Auto Save Interval
This is highly recommended to be left on. The editor is currently not as stable as it could be, and this could save all your work if it crashes. Auto save interval is in total seconds, so 300 is equal to 5 minutes.

## Editor Scale
This should be set depending on what kinds of songs you are planning on mapping. Low bpm (100 or less) should use a low editor scale, maybe 500-800, while high bpm songs (175+) should use a high editor scale, around 1500 for example.

## Highlighter snapping
Adds a dead zone that attaches the highlighter to the cursor. This allows you to always be certain that you are going to be selecting from the cursor itself. set to 0 to disable this behavior.

## Progress Bar Toggles
This is purely cosmetic and allows you to turn them off when the map loads if you dont want them in the way.

## Flip "Drum Name: ID"
Another purely cosmetic setting. This flips the drum name text attached to the cursor so it can be read more easily from the spectrogram side of the highway.

## Simple Velocity Control
This simplified the scroll box in the note edit menu to snap to the center of the 3 velocity zones; ghost, normal, and accent hit. The center value is dependent on what you set in the metadata screen; if the ghost/normal hit threshold is 30 for example, then the center velocity of ghost is 15.

## Undo/Redo Bookmarks
Because bookmarks are placed down so infrequently, this option can be turned off if you dont want them to be touched by the Undo/Redo system.

## Metadata Modifies ID's
This setting affects the metadata screen specifically. Because each note needs to go to a specific drum with a specific ID, having this enabled will update the notes along side the ID whenever you save. Recommended to generally leave this on, but in some situations where you are doing something very odd with your notes/drumkit, you can turn this off.

## Hover/Delete Toggles
Allows you to chose what things the "hover and delete" button deletes (default is middle click).

# Audio

## Volume
This should be set as loud as you can *comfortably* go. The higher the volume, the easier it will be to hear subtle sounds (like the quiet *tink* of a ride for example).

## Song Speed
is EXTREMELY useful for hearing higher pitched sounds if you have trouble with hearing, or are listening to a quick and complex section in a song. Because song speed also changes pitch, stuff thats inaudible at the high end will suddenly become clear to the user, and it give the user more time to decided on the type of instrument they are hearing in a cluttered and complex drum section. **Hot keys are - and + near the backspace on your keyboard.**

## Spectrogram Height
allows you to get better control over how you want your spectrogram to look. very loud songs can have a very tall spectrogram and this can help bring it back under control. Values of around 5-7 are reccommended and will work in 90% of use cases). In the future, color control will come as well, but its currently a very large (and complex) control struct that i want to simply before adding it as a setting.

## Use Low Frequency Mode Toggle and Values
ad very useful for complex drum sections as it gives you a *very* close up of low frequency's (like kicks, toms and snares). The drop down box to the right allows you to select how many frequencies you want to view at once. If you use this mode, its very important to set your Frequency Bins to 512+ or else it will look pretty messy. Values of 1378 or 2756 are reccommended.

## Spectrogram Bins
is a unique setting as it goes into the math of the spectrogram a bit. The higher the value you set, the higher the frequency detail you'll have but the lower the *time* detail you'll have. Because of the way the spectrogram calculates, the amount of samples you give it directly translates to the amount of frequencies you'll have, and the spectrogram must use all the samples given to it to calculate correctly. 1024 samples means the spectrogram will be averaging the values of the next 50ms of audio, so you can imagine that it will looks might a blurry mess if you crank this too high. There are ways of mitigating this, and in the future I plan to add them, but for now reccommended values are 128 to 512, as this gives a good balance of both time and frequency detail.

## Spectrogram Samples
is set depending on how many times you wish to sample the spectrogram audio. Its reccommended to set this based using the Spectrogram Bins as reference. Use 512 Spectrogram Bins as a reference point, then set this opposite the value you set Spectrogram Bins. 256 Spectrogram Bins means 1024 Spectrogram Samples, 512 Spectrogram Bins means 512 Spectrogram Samples, 1024 Spectrogram Bins means 256 Spectrogram Samples...