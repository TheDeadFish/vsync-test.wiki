## How the software works

Testing the frame-buffer timing is done using DirectDraw. Whilst somewhat out of date this api is the easiest and most reliable way to access the vertical retrace timing and also directly write to the frame-buffer. IDirectDraw7::GetVerticalBlankStatus is polled to get the exact instant that the retrace period begins and ends, using this information in conjunction with QueryPerformanceCounter we can very accurately determine the line being output at the video port for some instance of time.

To reveal the frame-buffer timing we update a vertical strip of pixels many 100s of times per frame, what is drawn at each instant is determined by the video port line corresponding to that time. In the current software a strip 16 pixels wide is draw, within that strip there is a 1 pixel wide line whose x position is determined by some modulo of the deduced video port line at that time.

![](http://mjsstuf.x10host.com/files/vsync-test/diagonal-timing.PNG)

As we repeatedly update the frame-buffer during the active scan the resultant image seen will be reveal the exact time at which some line of the display was really sampled. In the example image above we see a diagonal line going from left to right, this is as expected, the strip cycles left to right as the video output scan moves downward. I suck at explaining stuff. The default modulo is twice the vertical retrace period, therefore on a correctly implemented card the diagonal should start in the middle of the strip.

## The source of problem
So the major source of frame-buffer timing issues is the video port output buffer. When the active scan starts the video port output buffer is filled at an unlimited rate until it is full, at that point new lines are added to the buffer as they are scanned out to the screen. The problem is that in many cards the size of this buffer far too large. This over-sized buffer can really screw up the timing, and in extreme cases can cause tearing when the buffer fill overtakes a BitBlt as PCIE is slower than video memory.

## Known GPU issues
### Nvidia 700+:
I discovered this issue a few years ago when I purchased a GTX960, it was so confusing and I lost many a hair until I managed to come up with a plausible explanation. The frame-timing varies with the actual on-screen content, more specifically with the compressibility of said content. I know that sounds insane but its true. 

Basically for a block of solid color as much as half the frame is read within a few lines worth of time from the start of active scan. When the content is incompressible noise the timing returns to a somewhat more sensible line by timing by line scan out. For some reason the data is being compressed, possibly related to delta color compression, anyway what causes the issue is the fact that the decompression occurs after the video port output buffer, the buffer stores compressed pixels therefor its capacity changes with content. for solid color nearly half a frame can fit in the buffer, completely and utterly sending the timing to hell. On these cards using WaitForVsync+BitBlt can put a tear right in the middle of the screen as the BitBlt is overtaken by the filling of the output buffer!!

### Intel Graphics:
These retarded chips start outputting the frame-buffer as soon as retrace starts! Seriously WTF, I have verified this problem with several different intel GPUs new and old, how has this not been fixed or even discovered in over 15 years? Also IDirectDraw7::WaitForVerticalBlank does not seem to work at all on these cards.

## Selected Results

[ThinkPad X230, Intel® HD Graphics, Windows 7](http://mjsstuf.x10host.com/files/vsync-test/43851729_302660880557709_4800279046007029760_n.jpg)

At the very top of the strip we can see a discontinuity, it starts with a vertical line on the left followed by the diagonal below, this is the signature mark of the intel frame-buffer bug. GetVerticalBlankStatus+BitBlt based rendering will have a tear at the discontinuity.
