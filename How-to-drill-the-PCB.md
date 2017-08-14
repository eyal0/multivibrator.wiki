# How to CNC the PCB

We're using a CNC to cut the board.  The first CNC file that we generated has instructions for how to cut the traces in the board and how to cut the edges of the board.  It doesn't yet include drilling the board because if we drill before we paint then we'll need to clean paint out of all the drilled holes and that is a pain in the ass.

This is the jig that I use to hold the board in place, 3d printed: https://cad.onshape.com/documents/95491c30baedf6d68eac1047/w/cd8267dfa11e87ae25548547/e/fa90a2e8e46d6a88182e2399

It's useful to have a jig to hold the board to the CNC platform because:
* You won't need to make a hole in the PCB to secure it.
* You can remove and replace the PCB in the same position precisely.
* It provides a really good backing.

We need to be able to remove and replace the board precisely because we have to cut traces before the paint but drill the board after the paint.  (If we drill before paint, we'll need to clean paint out of all the little drill holes.)

The good backing is important.  The harder the surface that supports the PCB, the less it will flex when the CNC's tool hits it.  If the PCB has some flex, the tool will at first just flex the PCB and only after some lateral motion will the cutting begin.  This can make shorts.  It will also cause you to need to cut extra deep and that will limit how narrow you can make your traces.

I use [bCNC](https://github.com/eyal0/bCNC) to control the CNC.  The first step is to calibrate.  That tells the machine to touch the current tool to the calibration point to detect the length of the tool.  All tool changes after that will remeasure the tool length relative to that tool and adjust.  You want to remember calibration setting for the entire process.  Don't run this again.

The next step is to find the 0 spot.  Pick a spot that is definitely higher than everywhere on the platform and then press the scan button, which will trace the rectangular outline of the area to be machined.  Make sure that the tool is always over the board during the scanning or else your machining will go off the PCB!  After you find a good spot where the scan stays over the whole PCB, set it 0.  You want the zero to stay the same for the whole process.  Don't run this again.

The next step is to autolevel.  This trams the board by detecting the height at different spots.  You'll tell the If your PCB is already very flat, this isn't too important.  To do this, you attach a probe to the PCB's copper (just tuck it in with the jig's sliding handles).  If you do it, make sure that you save the tramming results so that you can reload them later.  You can't run this after you cut traces because there will be isolated spots on the PCB so just do it once.

Finally, CNC the board.  Just push play and watch it go.  Protect your eyes and ears and don't breathe in the dust.  Vacuum when it's done.