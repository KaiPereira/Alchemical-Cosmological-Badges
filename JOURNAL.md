## Finding an idea (2 hours)

I've always wanted to create my own personal PCB badge for when I'm at events, so I thought, why not create the coolest looking badge I possibly could! 

I never managed to find too much time to work on this project, but I just so happened to be at an event in China and one of the activities was to design our own PCB badge and then get it manufactured the next day with China's insanely fast manufacturing speeds.

These badges needed to be absolutely jaw-dropping, so I decided to search for the weirdest themes out there to build off of, and I thought of maybe going with alchemy or cosmology. This led me to photo's of alchemical suns which I thought looked pretty darn cool:
![Pasted image 20261229194102](images/Pasted%20image%2020261229194102.png)

I really like this type of theme and it'll be what I'm leaning into for this entire project!

## Creating art (3 hours)

Now I'm no artist and I didn't have my ipad on me to design my own art, so I needed to just ball out and draw this entire thing myself. 

I simply created an outline traced over this shape in excalidraw with my own little twist and it turned out pretty nice:

![Pasted image 20261229194315](images/Pasted%20image%2020261229194315.png)

The one problem is that when I imported this into KiCad, it really didn't like how it was a drawing and not a vector so the edges weren't properly enclosed which was kind of annoying.

I needed to re-draw the entire thing in GIMP as a vector so that all the points would form a properly enclosed shape KiCad would like. It wasn't too hard to do, but took me many tries to get a nice shape I liked!

![Pasted image 20261229210211](images/Pasted%20image%2020261229210211.png)


And then I had also drawn the little stars shown in the excalidraw screenshot that I had used for the previous version, but they didn't get used in the V2 of this badge.

## Outer ring (5 hours)

Now this project is going to utilize stacking PCBs because I want the badge to look really 3D. 

It'll essentially be sun rays/sun face/sun rays and the sun face will have all the MCU logic while the sun rays look really cool and have the LEDs on them.

![Pasted image 20261229210030](images/Pasted%20image%2020261229210030.png)

So you'll notice here that the test points expose the power, ground and LED signal and then there's neopixels that get wrapped around.

I then exposed to the soldermask in the inner area so that the light will shine nicely through the rays and then there's exposed copper on all the ray edges. I added massive holes to the pads because that's how I'll solder the test points to the main sun.

A lot of these features were really finniquy to add and I can assure you that DRC hates me but I know better than it :) 

## Inner ring (5 hours)

The inner ring is fairly simple to add and doesn't have any of the complex geometry of the outer rings.

There's a bunch of LEDs just to add a little bit of nice glow to the inner part of the badge so it's not too bland, and then there's a bunch of test points that'll connect to the outer rings.

To program the badge, I've exposed SWD over a pin header and you can just probe it fairly easily.

The CH32V003 is the brain of this board and it's a wonderfully cheap microcontroller that only needs a decoupling cap and a pullup to function which is perfect for a cheap project like this!

There's also a little connector for the battery!

![Pasted image 20261229210345](images/Pasted%20image%2020261229210345.png)

The PCB is fairly simple, I designed the shape in Onshape CAD so that I could have precise geometry! 

![Pasted image 20261229210515](images/Pasted%20image%2020261229210515.png)

![Pasted image 20261229210543](images/Pasted%20image%2020261229210543.png)

You'll notice that the test points are flipped because I wanted the sun to look more three-dimensional so the outer rings will be rotated 180 degrees of each other. 

The battery connector is just placed on the side so you can solder in the battery, it's not too well done and I really shouldn't have done it like this, but I'm writing this after manufacturing so it's too late.

I made the header pins for SWD THT so it would be easier to stick wires in, but using an SMD pogo pin programmer would've been more optimal. 

And then finally, there's just some LEDs on all the sides, and I hand-drew a bit of art to go on it and added my branding to the board!

## Assembly (6 hours)

### Soldering

To reduce costs even further, I decided to hand-solder the board with just an iron and a hotplate I had lying around for the CH32's thermal pad.

![Pasted image 20261229212832](images/Pasted%20image%2020261229212832.png)

Everything was pretty easy to do and the only somewhat difficult part was the QFN package. 

It took a couple hours longer than I wanted to because I was doing literally everything with an iron and there's a couple of 0402s here that were being quite annoying to work with, but everything on the board works!

One of the main issues I found was that there's no hole to mount a lanyard, so I just ran a string along the outside of the whole thing and then attached the lanyard to that

### Programming

It's pretty simple to program the badges. Just connect up SWD to a Pi Pico and use PicoRVD or a dedicated WCH-LinkE and then I just flashed a little vibe coded program for the LEDs which was the only thing that really needed programming!

## Badges V2 (8 hours)

Now there's a lot of problems with this project in it's current form:
- The outer rings could be a bit prettier and have exposed copper on both sides
- There's no hole for the lanyard
- There's no space for the battery to nicely sit
- The neopixels aren't symmetrical on the outer rings so it looks a bit weird

And then I also want to add some other features like:
- NFC so people can tap it and it'll bring my website up
- Nicer branding on the inner part because it's a bit ugly right now
- I want an SAO connector so people can put it on other badges

So the first step was improving this outer ring. I added the lanyard hole and also made the neopixels properly symmetrical and spaced!

![Pasted image 20261229213819](images/Pasted%20image%2020261229213819.png)

And then the inner ring needed a bit more time put in on it:

![Pasted image 20261229213941](images/Pasted%20image%2020261229213941.png)

But I essentially re-did all of the layout and added in the SAO connector and replaced the LiPo with a coin battery which has less storage but is wayyyy cleaner to work with.

The test points have also been moved so that the rays are flipped horizontally instead of vertically so the lanyard holes will line up nicely!

And then finally, I added a slider button to turn on/off the entire project so that it wouldn't always be lit because before I needed to literally solder on/off the battery while the badge was on.