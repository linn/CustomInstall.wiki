To simplify testing of CI drivers, a desktop program is available that emulates a Linn DS.  The emulator has the following features:
* Detected as a DS by all control points, including Crestron and Control4 drivers
* Supports all DS network sources, including Playlist, Radio and Songcast
* Supports most DS streaming services, including Tidal, Qobuz and Calm Radio
* Supports all standard network commands and reports state updates
* Supports many instances from a single computer, allowing prototyping of a large installation

The emulator is available for [Windows](https://github.com/linn/CustomInstall/blob/master/DsEmulator/Windows/TestMediaPlayer.exe).  It requires a command line argument, specifying a unique room name for each instance, and can be launched from the command line:

`start TestMediaPlayer.exe --room {unique room name}`

Note that while the emulator consumes audio at the correct rate, it does not play it through your computer's sound card.  This allows multiple instances to be run, allowing different installation sizes to be easily tested.