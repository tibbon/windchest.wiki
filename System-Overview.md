# Windchest

## Overview

Windchest is 15 "towers" and 15 "foot pads" that are connected together for interactivity. 

The foot pads should create inputs that impact the system. When a person steps on the foot pad sound should emit from nearby speakers mounted in the towers. There is a ~2000 watt generator running it all.

## Software

[Touchdesigner](https://www.derivative.ca/) is running on a Mac Mini and controls all tower visualizations and audio output. The only real downsides to Touchdesigner are it's learning curve which is very high, and that it doesn't work well with Git version control because it produces binary files. There's some [mitigation strategies](https://matthewragan.com/2017/12/03/touchdesigner-working-styles-git/) that can make it a little easier, but it's still a big area they need to work on improving it. Touchdesigner is free for use until you're outputting more than one 1080p display. With the ~4000 LEDs at play in the project, there's no practical limitation. 

The foot pads are all using standard Arduino C/C++ with the FastLED library for visualizations. These visualizations are not currently planned to take any sync back out of the Touchdesigner system. If there was some expansion in the future, I'd do away with the Arduinos in the foot pads, and add in more Pixlite controllers and remote boards for each foot pad - but at a cost of around $700 that's prohibitive for the moment. 

For the Arduino, we're using 5V Arduino Pro Minis or equivalent. The primary limiting factor on them is memory; as they have something like 2k of addressable memory. Fortunately, that doesn't become a problem until you exceed around 600 LEDs, and then it's just a problem because you need around 3 bytes per pixel to represent the RGB colors without getting fancy. 

## Hardware

A combination of Arduinos, Pixlite controllers, a few Mac Minis and WS2812b LEDs are the heart of the system. The foot pads are just DDR replacement switches. 

### Computers

There are older Mac Mini computers. One is an i7 with 16GB ram, and the other an i7 with 4GB ram. The latter is just a backup in case the first completely breaks on playa and may be configured to run with less neat features in the end if it can't hold up to the CPU load. Neither have great GPUs and hopefully that isn't a problem. 

They are connected to each other, and the Pixlites over a cheap 5-port gigabit switch. There is an older 1080p monitor, mouse and keyboard that connect to whichever is being used. On playa, there isn't much to do with these, except observe foot pad inputs and see what the LEDs are expected to do. 

### Electrical Distribution

Each tower and foot pad has a 5V power supply in it. The foot pads use small 3A Meanwell power supplies. The towers use 30A+ power supplies. All of them are fanless. 

*Be careful* as there is 120V AC wall current going to each of these. That could in theory kill or hurt someone. Do not mess with power wires while this system is on. 

There are fuse boxes in each tower. If there's a red light, that means there's a blown fuse with a load on it. 

Each power supply is connected back to the main control box via 16 gauge 3 conductor copper wire. These daisy chain between power supplies, which is a potential point of corrosion and failure. If towers later down the line aren't getting power, it's likely due to a break in the line or connection at the last one that's working.

### Audio

Audio is coming out of an 8-output USB audio interface that's hooked up to the active Mac Mini. Touchdesigner is orchestrating what is coming out of the audio interface. Do not try to use the built-in output on the Mac, as that won't suit us well. 

The audio then goes to small ~15 watt audio amplifiers, and then runs to each tower. Initially there was to be an amplifier in each tower, but it's better noise-wise to have a higher voltage signal doing the long run than a low-voltage line level signal. It's probably best to not turn up the volume control 100% of the way, as that will lead to likely distortion. 

There are 6" (or 6.5"?) car speakers in half of the towers. These sound ok, but don't produce a ton of deep bass, which was deemed likely too expensive for this project. The speakers are like $25/pair. 

You need an RCA to 1/8" audio cable to connect the amplifier and audio interface

### Control Signals (footswitches)

The footswitches are [DDR replacement foot switches](https://www.arcadespareparts.com/arcade_parts/dance_dance_revolution_parts/ddr_floor_switch/12091.html). They connect to the 5V pin and an analog input on an Arduino in each foot pad. 

The Arduino then outputs a digital HI (5V) signal on an output pin, which will be picked up by the analog input pin on the Arduino Mega in the control box, which will then rectify the values over a certain level to be "high". We might have to play with tuning this. The reason it's not just running a single long run from the switch is worry about noise, and the want to have the footpad Arduinos respond to a control message from them. 

## LEDs

WS2812b's are used throughout the project. These are nice because they produce good colors, don't seem to voltage drop too badly over 15ft (no power injection needed) and since they are 3-pins each they can be used in "extended" mode for the Pixlite extended ranges. However, I guess if we really needed (and were smart) they could use only one output and then zig-zag back and forth; but that would require custom lengths or a lot of soldering which is to be avoided. 

Each tower starts off as three 16.4ft (5 meter) strips and then is cut down to size for the tower.

### Towers (Pixlite/Touchdesigner)

Touchdesigner -> Ethernet -> switch -> Pixlite Long Range mk2 -> cat5 cable -> Pixlite Long range isolated receiver -> LEDs

The Pixlite Long Range Isolated receivers are more expensive, but are galvanically isolated which helps us deal with potentially poor power conditions, ground loops and ground differences. That's great for the playa. They use cat5 cable, but are not running an ethernet protocol as far as I know. Don't mix up and plug those into the ethernet switch!

Touchdesigner's learning curve is steep. Make sure it's in "play" mode. Keeping things organized is key. Things that don't appear to be directly connected are sometimes connected using global reference names. Replication is largely prevented using these. 

Terminate chains of important things where their references might change using a NULL operator. This is seen as best practice. 

There's a previsualization interface, and also will be a simulator for random foot pad presses to aid in design and see what happens when people jump on stuff. 

There's also a pre-listen feature to preview (even if just in stereo) what's happening on each jump pad. 

Touchdesigner is taking in serial input from the Arduino Mega. 


### Foot pads (Arduino/FastLED)

The foot pads are using really standard Arduino with the FastLED library. They don't feed back anything from Touchdesigner. Their only input is from the switch. 

If we have time and wanna get fancy with it, Touchdesigner could write some clocking or preset changing thing from Touchdesigner out to Serial and then we run a line back to the other Arduinos. Will see if we get there; but probably not. 