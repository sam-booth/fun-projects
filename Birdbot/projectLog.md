08/11/2026
My goal is to better monitor the birds at the bottom of the garden.
I saw a blackcap there yesterday but the birdnet at the house couldn't pickup the audio and the birds blend in with the leaf litter too well to get a good view with the binoculars. 

I want to stream audio and video back to aid in identification, this is pretty heavy so rules out the smaller teensy or rp2040 based microcontrollers. Just from what I have in my drawer the options are an early (underpowered) or later ( overkill) raspberry pi or a pi zero 1 or 2. The pi zero 2 seems just right, it's small and appropriately powered for my use case and has wireless built in.
The requiremnts will be pan/tilt for the camera, remote motor control, audio in and out, and video streaming. 

I chose to canabalise an rc car rather than build my own chassis because it already has it's own suspension system and it was sitting in a drawer doing nothing. The motor controller is a inventor hat mini, I chose this because it was cheap and has the IO I need.

For camouflage I have borrowed a toy squirrel from my dog, he won't notice.

The rc car has no charger so I'm starting with prototyping jump leads to a usb plug i had laying around, not permanent but working for now.

08/11/2026 11:08 AM
The first offical test run of Agent Acorns sees him duct taped to the stripped down chassis of the car and charging down the hill towards two other (real) squirrels.

While the squirrels did run away, and Agent Acorn ran out of battery and got stuck in the long grass, initial testing has been very successful.

Next steps are to work on the charging system, setup the pi zero, further strip down the car, increase antenna range, and investigate replacing the motors with more powerful ones I have in inventory. 


08/11/2026 - 2:32 PM 
I tried dissasembling the 'axles' to access the motors in the toy car this morning but they are impressively glued shut and potentially breaking them is not a priority.

Agent Acorns now how sunglasses, because all good agents have them.

The zero is up and runnig and I'm learning about flask, this is suprusingly relevant and i'm getting a peak into how all those developers I used to work with set up their web applications - I'm sure we're using the same flawed tutorials.

I debated a good while between using a physical controller or building a web interface to control Agent Acorns; both are good but I already have too many things to hold while birding and a web app would save using lipo batteries.

09/11/2026 - 11:13 PM
Being unemployed is working well for me; today I decided against placing the camera inside the squirrels bum, instead it will simlpy rest behind Agent Acorns.

I have a quick prototype flask app written and the majority of the 3d printing done.
I also recieved the shipping notification from Pimoroni - those guys are the best.

Did you know that early pi zero 2s didn't come with a camera connector? Just the bare contacts for you to smd your heart out. I didn't realise that. Luckily my dad had a later revision in stock I could swap with.


11/11/2026 - 4:04 PM inconsitent logging
I just dissasembled the front gearbox to see why the wheels weren't spinning fast enough. It seems a gear had come loose and now it flies like a cheetah with the runs.

A quick recap of the last few days, moved the position of the pi centre backwards a bit to leave more room for the camera ribbon cable. the original steering mech was done with a highly geared dc motor which i'm swapping for a servo, my first test was with a mini 9g but that doesn't seem to be strong enough, especially with the rough and rugged terrain of my back garden. An upgrade to a beefy 1.5kg servo with a whole new mounting system is in progress.
The code is nice and simple and I've had a quick joystick POC going which works fabulously, I do love python.

I've made some changes to the camera pan/tilt mounting to keep the camera fully enclosed and my next steps for that are to reprint a mounting plate and maybe raise the pan mechanism to give more clearance between servos.

18/11/2026 - 9:38 PM
I have finally cracked it. The last few days have been slow progress, the wheels weren't spinning fast enough, literally. I went through the various stages of testing, and grief, but now I can say the problem is the hat limiting motor current to 425mA. That seems crazy low for a hat specifically designed for robotics, I'm actually pretty annoyed. Anyhoo, I've stacked on a adafruit motor bonnet found in a drawer and now we have wheels spinning with directional movement.

At some point in the last few days I finished modifying the steering, swapping from the original toy dc motor with cogs to a servo. I did this because the inventor hat I was using only supported two motors, so that was a waste of time now I'm using an additional motor bonnet anyway, but it does at least look very cool and I did have fun making it. 

Uploading stl files.
