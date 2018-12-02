B800 screens are like those you see when you exit various computer games, mostly those by Apogee/iD software. You know 'em when you see 'em:

![Wolfenstein 3D ending screen](https://helmet.kafuka.org/githubstuff/wolf3d.png)

They are alternatively called "B800" or "ENDOOM" screens. One name is from the location in memory where the text mode screen data is stored. The other is what _Doom_ calls the data chunk holding the data that it copies to that location in memory.

To use a B800 screen in SCI11+, get a suitable editing application and draw the full 80 by 25 character image. When saved, it should be exactly 4000 bytes in size (80 * 25 * 2). Now use a hex editor to add four bytes specifying the location to write the optional _quit message_ (set by the `SetQuitStr` kernel call) and the location for the command prompt, then add two header bytes at the start of the file, `86 00`, to make this a proper `vocab` resource. You can now import this into your game as `vocab` #184. Run and quit your game, and the ending screen should appear.