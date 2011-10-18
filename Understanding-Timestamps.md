There are several timestamps floating around.

One is the timestamp that mplayer displays.  It looks like (the red circles) ![mplayer_dvd](mplayer_timestamp.png)

This is the "accurate" timestamp, though sometimes with DVD's this timestamp will magically "reset" half way [through the film](http://betterlogic.com/roger/2011/01/mplayer-counter-resets-while-playing-a-dvd/).

This timestamp is the accurate "29.97" fps.

Another timestamp is the "OSD" (on screen display) timestamp of mplayer.  Which also happens to be the same as the one used by your hardware DVD player/commercial DVD software players.

![mplayer_dvd](mplayer_osd.png)

This timestamps is actually slightly off.  It's in 30 fps, when the real movie is 29.97 fps.
So you basically have to convert it to 29.97 fps.  Otherwise at the end of a 2 hour movie, your timestamps will be like 8 seconds off, definitely not accurate enough to pinpoint profanity.

Hardware players are a bit tricky, though.  Some of them will calculate and display time "since the last seek occurred" so if you watch a movie from beginning to end, they *will* display the right timestamp.  But if you ever seek once, then you're hosed and it will be off.
