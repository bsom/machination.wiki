**ATTENTION: THE FOLLOWING INSTRUCTIONS USE PHOTOS SHOWING SOLDERING WITHOUT MOUNTING THE JACK IN THE FACEPLATE FIRST TO MAKE IT EASIER TO GET PICTURES. MOUNT YOUR JACK IN THE FACEPLATE FIRST OR YOU WON'T BE ABLE TO GET THE WASHER AND NUT ONTO THE CABLE TO BOLT DOWN THE JACK.  FOLLOW STEP ZERO BELOW FIRST, WHICH IS MOUNTING THE JACK IN THE FACEPLATE BEFORE YOU SOLDER ANYTHING**

What you'll need:
- Panel-mount Power Jack
- Molex Power Wire for the NUC
- Aluminum Faceplate
- Soldering Iron and Solder
- Flush Cutters
- Heat Shrink Tube Kit (optional but HIGHLY recommended)
- Heat gun or hair dryer (optional but HIGHLY recommended)


### 0: Mount the Jack in the Faceplate
(Awaiting faceplate....will update when it arrives)


### 1: Prepare the Molex Cable

The NUC power cable comes with a Molex connector on each end, but we only need the one on the end that mates with the connector on the NUC itself.  The other connector needs to be snipped off.  Cut as close to the connector as you can.  It is better to have too much cable instead of not enough.  See the image below to be sure you are cutting off the correct connector:

![](https://github.com/bsom/machination/raw/master/images/cutting_power_cable.png)


### 2: Preparing the Heat Shrink

Now we have to solder this cable onto our panel mount power jack.  The power cable we just cut has four wires but the power jack only has two solder terminals.  The power cable is redundant and has two wires for positive and two for negative.  We're going to join them together when we solder them to the power jack.

If you're going to use heat shrink tubing (which I HIGHLY recommend) now is the time to grab a piece of the 6mm diameter tubing and slide it over all four wires, like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_large_heat_shrink.png)

Now, take two pieces of the 2.5mm diameter tubing and slide one over each pair of cables: red and black.  You must slide these on now as they cannot be added after you solder on the jack!

Like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_individual_heat_shrink.png)

Now you have three pieces of heat shrink tubing on the cable, one that is holding all four wires, and two that are holding a pair each, like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_both_heat_shrinks.png)

But don't heat anything up yet!  We have to finish soldering first.

### 3: Stripping, Twisting and Tinning

Using a wire stripper (or the notch in your front tooth like I do!), strip all four wires, exposing about 1/4" on each, then twist the ends, like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_stripped_wires.png)

The four wires of the cable really only need to be two, so let's connect the two red wires together and the two black wires together.  Simply twist their ends carefully, but tightly, together, like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_twist_wires.png)

Now let's make this more permanent by tinning the ends of the wires.  No need to blob it on, simply wetting the wires with a bit of solder will make soldering them to the jack later a little easier.  They should look like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_tin_wire_pairs.png)


### Step 4: Soldering the Cable to the Jack

Remember, the following pictures show this happening without the jack on the faceplate, but that was done only for these pictures. MOUNT THE JACK TO THE FACEPLATE FIRST!

Fill the solder cup on the tip of the power jack.  Don't over do it.  You need just enough solder to wet the cup and fill it a little.  It should look like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_fill_solder_cup.png)

Then, while heating the solder cup, slide the tinned red wire pair into the cup, heating the entire thing until the solder flows.  DO NOT OVERHEAT THE JACK.  If you slip up, let the jack cool then try again.  Getting the jack too hot can warp the plastic components inside the jack.  We're looking for something like this:

![](https://github.com/bsom/machination/raw/master/images/power_jack_positive_soldered.png)

Then feed the tinned end of the black wires into the hole on the negative lead of the power jack.  I feed them in from underneath so the tinned end is sitting on the outside of the negative lead.  Solder the black wires to the negative lead.  You should have something like this:

![](https://github.com/bsom/machination/blob/master/images/power_jack_both_soldered.png?raw=true)

See how I pushed the black tinned wires from the inside of the hole in the negative lead and then soldered them to the outer flat surface of the negative lead?  It just makes soldering and heat shrinking easier. But really, you can also just lay the black tinned wires onto the surface of the negative lead and solder it down.  Personal preference. :-)

### 4: Let's Get Shrinking

Slide the two thinner heat shrink tubes up and over the leads of the power jack, like so:

![](https://github.com/bsom/machination/raw/master/images/power_jack_slide_small_heat_shrink.png)

Now, get your heat gun (or hair dryer on the hottest setting) and shrink the tubes!  Don't heat it up too much.  Just enough to shrink the tubes around the power jack pins and the wires.  This adds physical strength and shorting protection to the solder joints.