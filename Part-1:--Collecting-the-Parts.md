(Much of this data is duplicated in HARDWARE.MD.  See HARDWARE.MD for links to sources of hardware.)

The build requires the following items:
 - Intel NUC NUC5i5MYBE board: I chose this board because of its relatively low price on the secondary market versus its performance.  Hit up [eBay](https://www.ebay.com/sch/i.html?_nkw=NUC5i5MYBE) and you can usually find a good deal on this model.  Other models may work but I cannot guarantee their compatibility with the hardware listen below.
 - 2x 4GB DDR3L-1866 SO-DIMMs, or whatever memory configuration you wish to use. I had a pair of these from Crucial lying around so they worked for me.
 - Samsung 860 EVO SATA m.2 SSD: Pick your own size and manufacturer, I like Samsung.  Make sure it is **m.2 SATA** and **NOT NVMe** or some other SSD configuration.
 - SATA m.2 SSD Heatsink: These drives can get a bit warm so adding a heatsink doesn't hurt, especially in a semi-closed environment like a Eurorack case.  This doesn't have to be fancy.  No one is going to see it but you!
 - Waveshare 5.5in HDMI AMOLED 1920x1080 Monitor AMOLED Capacitive Touch Screen: A self-contained unit resembling a smartphone screen, it is USB powered, touch-capable, high resolution, and easy to source.
 - Sabrent miniDP to HDMI Adapter: Any number of adapters would work, I just happen to have this one.  Footprint is important, however, and I know this model fits perfectly in tandem with the interface plate.
 - PJRC Teensy 3.2: My favorite Arduino-compatible microcontrollers! They make coding the MIDI components of this project a breeze.  USB-powered, Arduino-compatible, breadboard-friendly.  **Be sure to order this without the pre-installed headers!**
 - 8x DuPPa i2cEncoder v2.1 with RGB encoders with right-angle headers: These are so cool.  Easy to solder, easy to mount, easy to talk to.  **Make sure you order the headers with them when you order.**
 - 8x DuPPa Large Black Encoder Knobs: Order these along with the above encoders.  I like these as they make the LED color subtle.  If you want brighter knobs, opt for their totally clear knobs option when ordering.
- Custom 'Front Panel Express' Aluminum Panel: I've used FPE for other projects, and while they may not be the cheapest, their free design software and quality of their products makes them a good fit for this project.  Also, anyone can order the panel simply using their software without having to know anything about machining. See [Front Panel/machination.fpd](https://github.com/bsom/machination/blob/master/front%20panel/machination.fpd)
- Gorite USB A Dual Female Panel Mount to 1X8 Pin Internal USB Connector - 9 in.: This cable allows us to break out a connector on the NUC into two USB ports that can be mounted to the front panel.
- Gorite Intel NUC Internal Power Cable 12 Inches 4 Pin to 4 Pin: This cable affords us an easy route to power the NUC (and all of the other devices) from a panel-mount power connector
- Schmartboard 3" Female-Female jumpers with single row header: For adding headers to the Teensy and wiring it to the eocoders.  This is a cost-effective way to get both the header pins and the necessary cables.  I like these as they are a tight fit and won't wiggle off like other connectors.
- Nylon standoff kit: M2.5 thread size. I use nylon standoffs instead of brass ones when I am prototyping to prevent shorting out items while assembling and troubleshooting.  You can certainly use brass if you wish.
- Acrylic Display Mounting Panel 150mm x 100mm: The only custom part in this build. Laser cut in 3mm (or 1/8") acrylic, the color doesn't matter as it is hidden from view.  Use an online laser cutting service, such as Ponoko or find a friend/hackerspace/makerspace/college with a laser cutter.
- StarTech UUSBHAUB6IN 6 inch Micro USB to USB A cable: This is the shortest Micro USB cable I could find.  Make sure it is not a charging-only cable as it has to carry data as well.
- 18" USB Micro to USB A cable: This cable should come with the WaveShare Display.
- HDMI U-Turn Adapter: This little adapter board should come with the WaveShare Display.
- Panel-mount Power Jack 5.5mm x 2.1mm: The ones listed in the HARDWARE.MD file are cool as they are metal and include a little plug to keep them free from debris when not in use.

Once you've gotten everything, continue onto [Part 2](https://github.com/bsom/machination/wiki/Part-2:--Laser-Cutting-the-Interface-Plate)!