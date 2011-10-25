Half way through DVD's, mplayer (which is tracking the MPEG PTS times on the underlying video stream) will notice that the MPEG timestamp has reset, and reset its own time signatures [background](http://betterlogic.com/roger/2011/01/mplayer-counter-resets-while-playing-a-dvd/).  This of course reeks havoc with EDL's.  Sensible cinema accomodates for it by allowing you specify mplayer_dvd_splits in the EDL, then it "combines" EDL's, ex: if you have a split at second 1000, and a mute from 1005 to 1010, it will translate it into a mute from seconds to 10.  This means there are "extra" duplicate mutes but it typically doesn't hurt too much.  It also does some padding, in case the mplayer_dvd_splits are inaccurate, so in reality it will translate that to mute from seconds 3.5 to 11.5, some padding was added.

To pinpoint where these are, start mplayer, then use page up and page down, noting where it seems to reset.  Example its output will change from "A:1546.6 V:1546.6" to "A:   0.2 V:   0.1" suddenly.

Then use up and down arrow keys to get just before the split, then hit the '.' to advance frame by frame until you see it. example: ![mplayer_timestamp_reset.png](mplayer_timestamp_reset.png)

You can see that it appears to be somewhere near the end of 1546.6 so I'd put that one at 1546.65 into your EDL.

“mplayer_dvd_splits” => ["1546.65"],

and if there was another one 1010 seconds after that (so occurring at second 2556, in the movie), add it like this:

“mplayer_dvd_splits” => ["1546.65", "1010.00"], # non additive, just put it in as it is displayed in mplayer's console

If you want a slightly more automated way to find splits, you could run your whole DVD through mplayer (dvd drive d, title 1):

$ mplayer -benchmark dvdnav://1/d: -vo null 2>&1 > output.txt

let it play, then afterward, you can parse through output.txt to find places where it resets to zero.  This will have the same precision as doing, above, but may be more convenient.

If there are “too many” resets, then you’ll probably have to give up, and grab the DVD to a file and work off of that instead, or you could use mplayer's "OSD" timestamps (or another commercial player's timestamps) and convert those back to 29.97 fps.  See [[Understanding-Timestamps]] for details on conversion.

Ping me if you want a higher quality player made which doesn't have as many of these deficiencies as mplayer does.