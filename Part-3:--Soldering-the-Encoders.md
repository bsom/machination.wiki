When you receive your encoders, they come partially assembled.  All of the hard soldering is done for you, but you will have to solder the encoders and headers onto the boards, as well as short out some spots on the boards to set their i2c addresses.  This is all easy stuff, though.

You should receive in your package:
- Eight ic2Encoder Boards
- Eight RGB Encoders
- Eight pairs of right-angle headers (eight male and eight female)
- Eight knobs (whichever design you chose at order time)

First, solder the headers onto the boards.  If you do the encoders first, you'll be fighting to keep the headers in place later.

Four of the encoder boards get their headers installed in the same configuration, with a female connector on the left and male pins on the right, like this:

![](https://github.com/bsom/machination/raw/master/images/encoders_4_similar.png)

The next four encoder board's headers are a bit trickier.  Our goal is to make a 4 x 2 rectangle of encoder boards, like this:

![](https://github.com/bsom/machination/raw/master/images/encoders_ring.png)