# How to make a PCB using KiCad

You'll want to use the latest KiCad.  At the time of this writing, it is 4.0.6.

The PCB should we one-sided.  There is no way to tell KiCad to do a one-sided PCB so simply make a two-sided PCB and only draw on the bottom copper (default is green traces in my comfiguration).  When you view the PCB in KiCad, you'll be viewing the PCB from above.  This is how the PCB should be made:

        TOP
    silkscreen lettering (which shows which components go where)
    FR4 fiberglass
    Copper layer with traces
    Solder resist (green, insulating paint)
        BOTTOM

You should make your PCB asymmetric so that if you print a transparency upside down or reversed accidentally, it will be easy to notice.  If your PCB is rectangular, you can just notch a corner at a 45 degree angle.

After you finish with KiCad you should have an output file that ends with `.kicad_pcb`.  That file is the input to all the scripts.  The outputs will be:

1. Trace and outline CNC files.
2. Solder resist mask.
3. Drill CNC files.
4. Silkscreen.

The scripts and the Makefile are all designed so that all the CNC work is done from the *back*, the side with the copper.  For that reason, the CNC files are reversed.  The silkscreen file is also reversed because it will be reversed again when it's ironed on to the FR4.  Only the solder resist mask isn't reversed because, even though it goes on the bottom, we'll be using it upside-down so it's again reversed.

Run `make` to build the output.  Some options to adjust:

* millproject
  * voronoi: Set this `false` to carve normal-looking traces and `true` to carve just isolation.  The latter saves time and wear on the carving bit but will make pads that have no thermal relief so they're harder to solder.
* gerbmerge.cfg
  * Repeat: How many of the design to put on one PCB.
  * XSpacing, YSpacing: How far apart to make the PCBs.  This should be as least as big at the cutter that will cut out the PCBs.
  * LeftMargin, RightMargin, TopMargin, BottomMargin: How much space to leave around the edges of the FR4 that will hold all the PCBs.
  * PanelWidth, PanelHeight: Size of the original panel.

When `make` is done, these are the files that you will have in the out directory, in the order that you'll use them:

* back_and_outline.ngc (the carving of traces and cutting the outline)
* panelized-B.Mask.svg (mask for the UV-cured solder resist green paint)
* drill.ngc (drilling the through-holes for components)
* panelized-F.SilkS.svg (the image that you will iron on to the front of the FR4)