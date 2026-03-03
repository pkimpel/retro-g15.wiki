# Using the Plotter

The Bendix PA-3 was a plotter device manufactured by CALCOMP as Model 560R [1]. The physical plotter looked similar to this image of a CALCOMP 565: [2]

![CALCOMP 565 Plotter](images/CALCOMP-565-Plotter.jpg)

The plotter had a carriage that mounted the pen and a pin-feed drum that moved the paper on which a plot was drawn. Plotting was accomplished by moving the carriage back and forth in the horizontal direction (generally considered to be the Y-axis of the plot) while the drum rotated up and down under the pen in the vertical direction (the X-axis). The pen moved in 0.01-inch steps at 200 steps/second.

In the emulator, the plotter is displayed in a separate pop-up window and looks like this:

![Bendix PA-3 Plotter](images/Plotter-Window.png)

The plotter attached to the G-15 through a special connector on the back of the G-15 cabinet. Circuitry to control the plotter was part of the G-15 itself.

The plotter was a fairly dumb device. It simply moved the pen one step at a time in one of four directions relative to its current position &ndash; horizontally left or right, or vertically up or down. It had no internal coordinate system, and the G-15 had no idea where the pen was. Thus, the plotter typically required manual setup to position the pen so that it matched what the plotting software on the G-15 was expecting.

The G15 sent commands to the plotter as a result of specific instructions executed by software:

  * `T.N.2.17.31` **-X** (Move down, i.e., move paper up)
  * `T.N.3.17.31` **+X** (Move up, i.e., move paper down)
  * `T.N.2.18.31` **-Y** (Move right)
  * `T.N.3.18.31` **+Y** (Move left)
  * `T.N.1.23.31` **Pen down** (requires a 5 drum-cycle delay before drawing)
  * `T.N.2.23.31` **Pen up**

Note that these pen motion directions are reversed in the emulated plotter, as discussed in [Plot Size and Orientation](#plot-size-and-orientation) below.

The plotter commands above conflict somewhat with other G-15 commands, especially in their characteristic values:

  * For the S=17, D=31 command, characteristics `2` and `3` conflict with existing commands to ring the bell and start/stop the Input Register.
  * For the S=18, D=31 command, characteristics `2` and `3` were previously undefined, thus any characteristic value could be used to transfer M20&middot;ID to the Output Register.
  * For the S=23, D=31 command, characteristics `1` and `2` were previously undefined.

This implies that programs written for a system without the plotter installed could behave differently when run on a system with a plotter and vice versa. Therefore, interpretation of these commands for plotter control will only be in effect only if the plotter is part of the system configuration. If the plotter is excluded from the configuration, the original interpretation of these commands will be used.

For more details, see:
  * _[Accessory PA-3 Graph Plotter](https://rbk.delosent.com/allq/Q2800.pdf)_ for diagrams of the plotter and descriptions of its commands. This document also describes a "Machine Language Subroutine" can be used to draw on the plotter. A copy of the code for this routine can be found in the [Applications Section Project 124](#applications-section-project-124) paper-tape image file, described below.
  * _[PA-3 Test Routine](https://rbk.delosent.com/allq/Q9918.pdf)_ for additional information.


## Plotter Configuration

The plotter is not part of the default system configuration, so you will need to add it by clicking the **Configure System** button on the emulator's home page. The configuration window is designed to support multiple plotter models, but at present only supports the PA-3.

The plotter has three configuration options:

**Scale** determines the width of the plotter window on the screen when the emulator initializes, either 50% of full size (the default) or 100%. This setting does not affect the scale at which the plot is drawn internally, which is always one pixel per 0.01-inch plotter step. It only affects the scale at which the image is rendered on the screen. You can change this display scale dynamically by resizing the plotter window horizontally, as discussed in the next section.

The option for 50% scale is recommended for general use. Setting the scale to 100% percent results in a window that is almost 1200 display elements wide, which could be an issue on systems with small screens. Note that if the [Persistent Window Positions](ConfiguringTheEmulator#system-properties) option is enabled in the system configuration, that option will override the scale setting, and the plotter window size and display scale will be restored to what they were the last time the emulator was shut down.

**Max Height** determines the maximum vertical size of the plotter's drawing area, or canvas. The default is 4,096 pixels (about 3.4 feet or 104cm). Values range from 2,048 pixels (20 inches or 52cm) to 32,767 pixels (27.3 feet or 832cm). 32K pixels is presently the largest value that all of the popular browsers support in common. The width of the internal canvas is always 1,100 pixels (11.0 inches or 28cm).

Note that the value of this option has a significant impact on the amount of memory the browser must allocate for its internal drawing canvas. Setting this option to one of the larger values may affect emulator performance and reduce the plotter's drawing speed, particularly with heights of 16,384 pixels or greater, but the effect varies by browser.

**Carriage** indicates whether the horizontal carriage that carries the pen will be visible. The carriage is visible by default, but unticking this option in the system configuration will hide the carriage parts, leaving only the pen reticle visible. You can also toggle the visibility of the carriage on the plotter window by double-clicking the **PEN** caption on the window's control panel, which will preserve that change in the configuration.


## Plot Size and Orientation

In the real plotter, the paper fed from a 100-foot roll in the upper-back of the unit, across the drum, and out the bottom. The other end of the paper was either wound around a take-up spool or fell loose below the plotter. Thus, as the plot was drawn, the paper moved downward and the area being plotted moved upward on the paper.

Alas, that orientation is opposite of the way that scrolling works for GUI windows, so in the emulator, the plotter's drawing canvas is rotated 180&deg;, as if the plotter had been turned upside down. Therefore, as the plot is drawn, the "paper" scrolls upward and the image being plotted moves downward in the window. The left-right orientation is also reversed, so that the stepping-commands operate thus when viewed in the plotter window:

  * `T.N.2.17.31` -X (Move up, i.e., move window towards top)
  * `T.N.3.17.31` +X (Move down, i.e., move window towards bottom)
  * `T.N.2.18.31` -Y (Move left)
  * `T.N.3.18.31` +Y (Move right)

Keep this upside-down orientation in mind when following instructions in G-15 documentation &ndash; when instructions say to position the pen to the right margin before drawing, you will need to position it to the left.

In the internal coordinate system maintained by the emulator, the (0,0) coordinate is at the middle-left of the drawing area within the window. This is the position in which the pen is placed when the system initializes or when the **HOME** or **CLEAR** buttons described below are clicked. The X-coordinate increases from top to bottom in the window and the Y-coordinate increases from left to right. Note that G-15 software is unaware of this coordinate system and may use a different convention.

The circle (termed a _reticle_) that moves over the canvas indicates the current location of the pen. As the plot is drawn, the reticle moves left and right, modeling the horizontal movement of the pen along its carriage. The canvas scrolls vertically, modeling the up/down rotation of the drum under the pen. The reticle is partially transparent, allowing you to see the drawing underneath it. The reticle has hairlines that help indicate the pen position and assist in manually aligning the pen. The circle is blue when the pen is up and red when it is down.

The pen will not draw outside the boundaries of the canvas, and attempts to make it do so will simply stop the pen at the boundary it encountered. The plotter will ignore further commands to move beyond the boundary, whether programmatically from the G-15 or manually using the control panel buttons. Note that neither the G-15 nor its software are aware that the boundary has been reached. Once a command to move the pen back away from the boundary is received, the pen will move in that direction, but then the pen's actual position and the G-15 software's reckoning of the pen's position will be out of sync, and drawing may occur at a different position than the software intended.

When the plotter initializes, the current pen position is at the (0,0) coordinate at the middle-left of the drawing area in the window. The pen and its carriage do not move vertically. Since the canvas is at its topmost position, it cannot be scrolled down to align it to the pen in the middle of the window. Instead, the top of the canvas is moved down to the midpoint of the window. As the pen moves downward in the plot, the top of the canvas will slide upward in the window. Once the top of the canvas reaches the top of the window, it will stop there and the canvas will begin to scroll. Once the canvas has scrolled down as far as it can with the pen in the middle of the window, the bottom of the canvas will slide upward in the window until the bottom of the canvas reaches the midpoint of the window, at which point the pen has encountered the lower boundary of the canvas and cannot go lower.

The plotter window can be resized at any time. Resizing the window vertically will change the height of the visible portion of the canvas, but will not change the scale of the display. Resizing the window horizontally will change the scale of the plot's display proportionately. The internal image of the plot does not scale &ndash; resizing horizontally simply changes the magnification of the image. The current scale factor is shown as at the bottom of the plotter's control panel.

Note that at 50% scale, one plotter step equates to one-half of a display element on the screen. Most browsers will apply anti-aliasing techniques to improve the rendering of the image. That may cause portions of drawn lines to appear in shades of gray or not at all. At exactly 50% scale, the anti-aliasing works reasonably well on most monitors. Above 75%, the anti-aliasing does not have a significant effect on the visible image. The effect varies at other scale factors, but visible image defects become significant below 50%, where plotter steps equate to less than half of a screen display element.

Below a scale factor of about 18%, scaling is disabled, and resizing the window smaller will simply clip the visible portion of the canvas. This affects neither the internal image being drawn nor the ability of the G-15 to continue drawing the image.

Scaling does not affect the **PRINT** or **SAVE** controls discussed in the next section &ndash; those always render the image at 100% scale, subject to any additional scaling a printer may do.


## Plotter Manual Controls

Along the right side of the plotter window are a set of manual control buttons and status annunciators.

**STEP** &ndash; Clicking an arrow button in this section moves the pen one 0.01-inch increment. Clicking the left/right buttons moves the pen carriage one step horizontally; clicking the up/down buttons moves the canvas (i.e., the drum) under the pen one step vertically. Note that it is the canvas that moves vertically, so clicking the down button moves the plotted image upward in the window, and vice versa.

**FAST** &ndash; Clicking an arrow button in this section moves the pen in the indicated direction at full speed as long as the button is held down. Use these buttons to achieve a coarse positioning of the pen, then use the **STEP** buttons for fine adjustments.

**(_hh_,_vv_)** &ndash; This annunciator between the **STEP** and **FAST** buttons shows the current pen position in the plotter's internal coordinate system. _hh_ is the horizontal position of the carriage, ranging from 0 on the left to 1099 on the right. _vv_ is the vertical position of the canvas, ranging from 0 at the top of the canvas to the configured maximum pixel height at the bottom. The plotter will not position the pen outside of these limits. This annunciator is updated whenever the pen is moved either programmatically by the G-15 or manually by the operator.

**PEN** &ndash; Clicking an arrow button in this section raises or lowers the pen on the canvas, thus determining whether pen motion draws or simply moves the pen. Small white lamps below the buttons indicate the pen's current state. That state can be changed manually using the buttons or programmatically by the G-15.

Double-clicking the **PEN** caption above the buttons will toggle the visibility of the carriage rails and guides that carry the pen reticle. You can show or hide the carriage at any time this way, even while the plotter is operating. The final state of carriage visibility is saved in the system configuration when the emulator is powered off and will be restored the next time the emulator initializes.

**PRINT** &ndash; Clicking this button opens the browser's print dialog to enable printing the canvas. The window borders, window title bar, manual controls area, carriage, and reticle are not printed. The printed image will be centered horizontally on the page without any margin added, and include only that portion of the canvas where drawing occurred.

If you require additional margin, you will need to configure that in your printer driver. Most GUI printer drivers can also scale what is being printed, and that may affect the size of the printed plot.

Using this control while the plotter is operating is not recommended, as it will freeze the emulator as long as the browser's print dialog is open. The canvas is not altered by printing it.

**SAVE** &dash; Clicking this button converts the canvas to a PNG image and
opens a standard save-file dialog to save the image to your local system. The dialog provides a default name, which you can change before saving. The saved image will include only that portion of the canvas where drawing occurred, plus a one-pixel white border around the image. If your browser saves the image without opening a dialog, check your browser settings &ndash; there should be an option to select how downloads are to be saved.

Using this control while the plotter is operating is not recommended, as it will freeze the emulator as long as the browser's save dialog is open. The canvas is not altered by saving the image.

**HOME** &ndash; Clicking this button positions the pen at the (0,0) position. The pen does not step to that position &ndash; it moves there instantly &ndash; something the real plotter could not do. Any image currently drawn on the canvas is otherwise unaffected.

**CLEAR** &ndash; Clicking this button erases the entire canvas and repositions the pen to the (0,0) position. The emulator displays an alert first to confirm that you want to do this.

**Color Selection** &ndash; Below the buttons described above is a row of five colored buttons, one each for black, red, green, blue, and brown. Clicking one of these buttons changes the pen color. A white dot below the buttons indicates the currently-selected color. Colors can be changed at any time, even while the plotter is operating. Erasing the canvas with the **CLEAR** button does not affect the currently-selected pen color.

The PA-3 was a monochrome device. Changing the pen color required stopping the plot, disassembling the pen holder on the carriage, replacing the pen cartridge, reassembling the pen holder, and then resuming the plot. Clicking the colored buttons is simply a convenient analog to that sequence of operations. There is (and was) no way to programmatically change the color in this plotter. The selected color is not preserved across emulator restarts and always initializes to black.

**LINE** &ndash; Selecting a number from this drop-down list changes the pen width. Available widths range from `1` pixel (the default) to `9` pixels. The line width can be changed at any time, even while the plotter is operating. Erasing the canvas with the **CLEAR** button does not affect the currently-selected line width. The selected width is not preserved across emulator restarts and always initializes to `1`.

The internal coordinate system used by the plotter considers the (X,Y) coordinates to run between the pixels, not through them. When using the default line width of `1`, the pixel immediately below and to the right of the current coordinate point is inked. When using larger line widths, a square that many pixels on a side is inked. The square is offset so that it is centered as best as possible over the current coordinate point. Even line widths will have half that number of pixels on each side of the X and Y coordinates. Odd line widths will have one more pixel below and to the right of the coordinates than above and to the left of the coordinates.

**Scale Factor** &ndash; At the bottom of the panel, an annunciator displays the current canvas scaling factor as a decimal fraction, i.e., 50% shows as 0.500, 100% shows as 1.000, etc. Depending on the size of your monitor, factors greater than one are possible. The factor will change as the window is resized horizontally.

Double-clicking the scale factor annunciator will cause the plotter window to return to the size and position it had when the emulator initialized. This can be useful if you have moved and/or resized the plotter window and want it to revert to its original size.

By using combinations of the **FAST**, **SLOW**, and **PEN** buttons, you can use the plotter off-line as an emulated Etch A Sketch.


## Plotter Software

Five loadable paper-tape images that exercise the plotter are presently available on the hosting site and can be downloaded in `.pti` tape image format.


### Applications Section Project 66

"[G-15D and Plotter Subroutine and Demonstration](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20066.pti)"

Not much is presently known about this program, as there is no documentation available for it. It does load and run, however, drawing a pattern of nested boxes and ovals that takes in excess of 40 hours run time to complete. Note that the program does not lower the pen, so that will need to be done manually. This program needs further investigation to determine how it draws this pattern and whether it has any other behavior.


### Applications Section Project 123

"[PA-3 Test Routine](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20123.pti)"

This program exercises the PA-3 by drawing two geometric patterns. The image of the plotter window above shows the output of this program after the first pattern has been drawn and the second pattern is nearing completion. The pen color and line width were changed manually between the two patterns.

See the [ASP 123 manual](https://rbk.delosent.com/allq/Q9918.pdf) for information on loading and running this program. Note that this program will draw each pattern continuously unless you put the **COMPUTE** switch on the Control Panel to **BP**, in which case it halts after a pattern is drawn.

No physical paper tape for this program is available, but the `.pti` tape image above was reconstructed by Paul Kimpel in February 2026 from the coding sheets in the manual.


### Applications Section Project 124

"[Unknown title](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20124.pti)"

Nothing is presently known about this program, as there is no documentation available for it. It does load and run, but then simply moves the pen downward until it reaches the vertical limit of the plotter canvas. This program needs further investigation to determine why it behaves this way.

The second block of the tape image, however, does appear to be a copy of the "Machine Language Subroutine" described starting on page 9 of the _[Accessory PA-3 Graph Plotter](https://rbk.delosent.com/allq/Q2800.pdf)_ manual.


### Applications Section Project 125

"[PA-3 Subroutine for Intercom 500](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20125.pti)"

This tape image appears to be a complete copy of Intercom 500 integrated with support for the PA-3 plotter. There is no documentation available for this project, but it is mentioned in [Technical Applications Memorandum 81](https://rbk.delosent.com/allq/Q7420.pdf) and use of the PA-3 is described in the _[The INTERCOM 500 Programming System for the Bendix G-15](https://rbk.delosent.com/allq/Q3784.pdf)_ manual, starting on page 55.


### Applications Section Project 146

"[PA-3 Subroutine - Intercom 1000 D. P. #1](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20146-1.pti)"

"[PA-3 Subroutine - Intercom 1000 D. P. #2](http://www.phkimpel.us/Bendix-G15/Misc/ASP%20146-2.pti)"

Machine language routines to implement plotting capability in Intercom 1000 DP, as described in _[PA-3 Subroutine - Intercom 1000 D. P.](https://rbk.delosent.com/allq/Q8764.pdf)_.

Subroutine #1 is for use with Intercom's subroutine Appendix 1. It can be appended to the standard Appendix 1 tape image as described in the Intercom PA-3 subroutine document above.

Subroutine #2 is for use with Intercom's subroutine Appendix 2, which differs from Appendix 1 primarily in that it runs from line 05 instead of 19.

For convenience, paper-tape images of both of these subroutines, along with plotter-capable versions of Intercom 1000-DP, its Appendix 1 library, and a simple Intercom test program are available in a [zip archive from the hosting site](http://www.phkimpel.us/Bendix-G15/Misc/ASP-146-PA-3-for-Intercom.zip). Instructions for preparing Intercom to use the plotter are included in the archive's README file. Note that a slightly modified version of Intercom is needed to use the plotter, so you must use the version in this archive file.


### Programmatically Setting the Plot Origin

You can take advantage of the fact that the plotter will not position the pen outside of its internal canvas to position the pen to a known location on the canvas. This is useful for positioning the pen to a predetermined point programmatically instead of using the plotter's manual controls.

The basic idea is to move the pen programmatically far enough that it will have reached one of the physical limits of the plotter. That means moving the pen at least 1100 steps either left or right, or at least the length of the canvas either up or down. Once the pen has been moved far enough that you know it is at its limit, you can then move it programmatically to the desired drawing origin. Moving the pen vertically can be very time-consuming, but typically programmatic horizontal positioning is all that is needed.

\_\_\_\_\_\_\_\_\_\_<br>
[1] https://www.uwyo.edu/infotech/aboutit/history/early-era.asp.
[2] Image from Computermuseum der Stuttgarter Informatik, Stuttgart, Germany, http://computermuseum.informatik.uni-stuttgart.de/dev/ccmp565/.