Falf way through DVD's, mplayer (which is tracking the MPEG PTS times on the underlying video stream) will see it reset, and thus reset its own time signature [background](http://betterlogic.com/roger/2011/01/mplayer-counter-resets-while-playing-a-dvd/).

To pinpoint where these are, start mplayer, then use page up and page down, noting where it seems to reset.  Example its output will change from "A:1546.6 V:1546.6" to "A:   0.2 V:   0.1" suddenly.

Then use up and down arrow keys to get just before the split, then hit the '.' to advance frame by frame until you see it. example: ![mplayer_timestamp_reset.png](mplayer_timestamp_reset.png)

You can see that it appears to be somewhere near the end of 1546.6 so I'd put that one at 1546.65 into your EDL.