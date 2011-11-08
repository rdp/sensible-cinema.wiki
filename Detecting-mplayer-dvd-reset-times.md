Half way through DVD's, mplayer (which is tracking the MPEG PTS times on the underlying video stream) will notice that the MPEG timestamp has reset, and reset its own time signatures [background](http://betterlogic.com/roger/2011/01/mplayer-counter-resets-while-playing-a-dvd/).  This of course reeks havoc with EDL's.  Sensible cinema accomodates for it by allowing you specify mplayer_dvd_splits in the EDL, then it "combines" EDL's, ex: if you have a split at second 1000, and a mute from 1005 to 1010, it will translate it into a mute from seconds to 10.  This means there are "extra" duplicate mutes but it typically doesn't hurt too much.  It also does some padding, in case the mplayer_dvd_splits are inaccurate, so in reality it will translate that to mute from seconds 3.5 to 11.5, some padding was added.

To pinpoint where these are, (which you'll want to do, as otherwise mplayer won't do any edits past that point) start mplayer, then use page up and page down, noting where it seems to reset.  Example its output will change from "A:1546.6 V:1546.6" to "A:   0.2 V:   0.1" suddenly.

Then use up and down arrow keys to get just before the split, then hit the '.' to advance frame by frame until you see it. example: ![mplayer_timestamp_reset.png](mplayer_timestamp_reset.png)

You can see that it appears to be somewhere near the end of 1546.6 so I'd put that one at 1546.65 into your EDL.

“mplayer_dvd_splits” => ["1546.65"],

and if there was another splits exactly 1010 seconds after that (so occurring at second 2556, in the movie), add it like this to the EDL:

“mplayer_dvd_splits” => ["1546.65", "1010.00"], # it's non additive, so just put it in as it is displayed in mplayer's console output

If you want a slightly more automated way to find splits, you could run your whole DVD through mplayer (dvd drive d, title 1):

$ mplayer -benchmark dvdnav://1/d: 2>&1 > output.txt

let it play, then afterward, you can parse through output.txt to find places where it resets to zero.  This will have the same precision as doing, above, but may be more convenient.  You probably want to add 0.04s to the resultant "last" timestamp, per split.

If the DVD has “too many” resets, then you’ll probably just have to give up, and grab the DVD to a file and work off of that instead, or you could use mplayer's "OSD" timestamps (or another commercial player's timestamps) and convert those back to 29.97 fps.  See [[Understanding-Timestamps]] for details on conversion.

NB that if you have splits like this,

“mplayer_dvd_splits” => ["1546.65", "1010.00"]

and want to mute from say second "5 after the split to second 10 after the split", use addition to enter it as

"1551.65", "1556.65", "profanity" # -- enter it as "real" time value, not "5.00", "10.00" as mplayer's console displays  it. When you play it back it will be munged back to 5.0 and 10.0 (with some buffering, so in reality, it becomes 4.0 and 11.0) when the EDL file is created.

Also if you wanted to mute say from 2600 to 2605, it would be entered as.

"2600.0", "2605.0", "profanity" # same as above, use the full timestamps in the EDL.  Or you could do 1:30:45 syntax.

If you had an mplayer_dvd_split at say second "1010" and noticed something you wanted to mute when mplayer's timestamp is say "600" past that marker, then you could just use addition to enter a marker like

"1610.0", "1615.0", "profanity" # 1010 + 600, so this is the real timestamp, where it's at.

The mplayer-edl version also helps you not have to do all the addition by using the DVD's playback time for its on-screen-display, which might be useful.  See [[Understanding-Timestamps]].

Also I noticed a <cough> fatal flaw in the way mplayer does it's EDL's--if you get past an mpeg PTS "reset" then it doesn't reset the EDL...so for now if you pass any mpeg reset, you need to seek "anywhere" at least once (left arrow key works), after you've passed each reset, in order for it to work. Oops.  But if you play a file edited it "should" work ok today.
