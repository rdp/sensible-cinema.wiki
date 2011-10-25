There are several timestamps floating around.

One is the timestamp that mplayer displays.  It looks like (the red circles) ![mplayer_dvd](mplayer_timestamp.png)

This is the most "accurate" timestamp, though sometimes when playing DVD's with mplayer this timestamp will magically "reset" itself half way through the film.  See [[detecting mplayer dvd reset times]].

This timestamp is "accurate" and is in "29.97" fps.

NB that if you have splits like this,

“mplayer_dvd_splits” => ["1546.65", "1010.00"]

and want to mute from say second 1550 to 1555, enter it as

"1550.0", "1555.0", "profanity" # it should be its "real" time value, not "3.45", "8.45" as mplayer treats it, it will be munged and become that way when the EDL file is created.  

Also if you wanted to mute say from 2600 to 2605, it would be entered as.

"2600.0", "2605.0", "profanity" # same thing, use the full time in the EDL.  Or you could do 1:30:45 type syntax for the timestamps.

Another timestamp is the "OSD" (on screen display) timestamp of mplayer.  Which also happens to be the same as the one used by most (I assume all) hardware DVD players/commercial software DVD players (never use VLC BTW, it has totally off timestamps).  For example:

![mplayer_dvd](mplayer_osd.png)

In order to get the OSD to display in mplayer in windows, run mplayer like <code>mplayer.exe -font c:\windows\fonts\arial.ttf -osdlevel 1 -osd-fractions 1</code> and then hit the "o" key once it starts playing.

This timestamp is actually barely off.  It's in 30 fps, when the movie is really in 29.97 fps.
So you basically have to convert it to 29.97 fps.  Otherwise at the end of a 2 hour movie, your timestamps will be like 8 seconds off, definitely not accurate enough to pinpoint anything.  In this case, click on the "convert 30 to 29.97 fps" button, enter 7.44 (for 7.44 seconds, or enter 0:00:07.44), and hit enter to get the "accurate" timestamp, which is 7.45 seconds.
Also note that mplayer OSD has a bug where sometimes it is 1s too low.  If your decimal place is from .00 to somewhere around .64 to .85'ish, then the second digit might be one too low.  Double check it by hitting the '.' key to go forward a second or so, and make sure the timestamp doesn't reset.

You don't actually "need" to use the OSD and convert it to 29.97.  If you had an mplayer_dvd_split at say second "1010" and noticed something you wanted to mute when mplayer's timestamp is say "600" past that marker, then you could just use addition to enter a marker like

"1610.0", "1615.0", "profanity" # 1010 + 600, so this is the real timestamp, where it's at.

Hardware players are a bit tricky, though.  Some of them will calculate and display time "since the last seek occurred" so if you watch a movie from beginning to end, they *will* display the right timestamp.  But if you ever seek once, then you're hosed and it will be off from then on.  Typically they are display the 30 fps timestamp.

Sensible Cinema assumes that timestamps are relative to the DVD, and in 29.97 fps. Sometimes people will want to edit a file instead, if they want a more permanent change to their video.  In this case one has to coordinate between the two (DVD and file).  What happens is that in the DVD itself, the video will sometimes start at, say, 0.3s (I don't know why, but that's what it does).  This means that if you have a file version of that DVD, it will be off by 0.3s.  So accomodate for this, in the EDL you can note the DVD's starting offset, ex:

 "dvd_start_offset" => "0.28"

You can get the number here by clicking the "display information about current DVD" button. 

## Higher Precision

If you want highest precision, I would recommend "grabbing" your title to hard drive, setting

 "dvd_start_offset" => "0.28"

temporarily to zero, and then using the "Show options with local intermediary file" which allows you to add edits and test them, from that file.  This way you can get razor-sharp precision.  When you're done, you can submit the EDL as-is.  Eventually though somebody should lookup the dvd_start_offset, and modify all the starting times by adding that much to them, so that people can watch the DVD (straight) edited, as well.  Though since the default playback is so generous with timing, you might not even have to do that (it adds a full second to the start of each edit, currently, just in case, since mplayer has poor response sometimes to EDL's).