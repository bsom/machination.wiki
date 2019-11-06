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

And here is an exploded view of the encoder boards showing which headers need to go where:

![](https://github.com/bsom/machination/raw/master/images/encoders_ring_exploded.png)

The castellated holes on the encoder boards are difficult to solder the headers into, but take your time and do a temporary tack solder with a small blob first, and you can get them in place.  Sometimes inserting already soldered headers into unsoldered headers can help you line up and hold them in place for proper soldering.

Now, we need to add a single row of pins to the upper-right encoder board so we can wire it to the Teensy later.  This one:

![](https://github.com/bsom/machination/raw/master/images/encoders_Teensy_pins_1.png)

Break off a 5-pin section of the headers from the Schmartboard header/jumper kit and solder it to the back of the left-side of the board as shown:

![](https://github.com/bsom/machination/raw/master/images/encoders_Teensy_pins_2.png)

