There are several timestamps floating around.

One is the timestamp that mplayer displays.  It looks like (the red circles) ![mplayer_dvd](mplayer_timestamp.png)

This is the "accurate" timestamp, though sometimes with DVD's this timestamp will magically "reset" half way through the film.  See [[detecting mplayer dvd reset times]].

This timestamp is the "accurate" "29.97" fps.

Another timestamp is the "OSD" (on screen display) timestamp of mplayer.  Which also happens to be the same as the one used by your hardware DVD player/commercial DVD software players.

![mplayer_dvd](mplayer_osd.png)

In order to get this to display in windows, run mplayer like <code>mplayer.exe -font c:\windows\fonts\arial.ttf  -osdlevel 1  -osd-fractions 1</code> and then hit the "o" key once it starts playing.

This timestamp is actually slightly off.  It's in 30 fps, when the real movie is really in 29.97 fps.
So you basically have to convert it to 29.97 fps.  Otherwise at the end of a 2 hour movie, your timestamps will be like 8 seconds off, definitely not accurate enough to pinpoint anything.

Hardware players are a bit tricky, though.  Some of them will calculate and display time "since the last seek occurred" so if you watch a movie from beginning to end, they *will* display the right timestamp.  But if you ever seek once, then you're hosed and it will be off from then on.  Typically they are in 30 fps.
