# Using the Control Panel

The Bendix G-15 had a minimalist Control Panel on the front of its cabinet. The panel had two sections, with the paper tape reader and punch devices on top, and a number of neon indicator lamps, meters, and switches below.

Much of that is not relevant to a software emulator, so in the retro-G-15 emulator, the Control Panel looks like this:

![G-15 Control Panel](images/SystemControlPanel.png)

In the top section of the panel, the paper tape punch is represented by a text box showing the most recent data output by the punch. The paper tape reader is represented by a standard file picker control for selecting tape image files and a progress bar showing how much of the current tape image (if any) is yet to be read. See the [[Using Paper Tape|UsingPaperTape]] page for more information.

In the middle section, the neon lamps are represented faithfully, except that the **AS** lamp has been repositioned from below the **INPUT-OUTPUT** lamps so that it is next to the **TEST** lamp.

The third section of the panel contains a few buttons and lamps used to initialize and terminate the emulator.

Immediately below the panel proper is an area representing the toggle switches that were on the base of the system's electric typewriter. These are implemented as radio buttons. You can click either the buttons themselves or their captions to change the state of a switch.

The white area below the switches represents the "paper" of the electric typewriter. See the [[Using the Typewriter|UsingTheTypewriter]] page for more information.

The retro-g15 emulator supports a few diagnostic features. These were originally developed to aid in deubgging the emulator, but they are also useful for debugging G-15 programs and tracing program execution to understand what the program is doing.

  * Double-clicking the **Bendix G-15** logo on the Control Panel will open the Diagnostic Panel in a separate window. This panel displays the current drum and instruction locations, decodes the currently executing instruction into its component fields, and displays the contents of the registers and selected drum lines. From this panel you can start, stop, and single-step instruction execution. You can also set breakpoints at any line and word location on the drum. The panel can be closed and reopened at will.
  * Double-clicking the emulator version number below and to the right of the neon lamps will toggle generation of a command trace to the browser's JavaScript console. The trace shows each instruction as it is executed along with the data transfer operations the instruction performs.

See the [[Using the Diagnostic Features|UsingTheDiagnosticFeatures]] page for more information on these features.

The remaining Control Panel features are discussed in more detail below.


## Neon Lamps

The middle section of the panel has neon lamps showing a portion of the internal state of the system:

  * **CHARACTERISTIC** &ndash; The "characteristic" bits from the current command word.

  * **COMMAND LINE** &ndash; The contents of the CD register, indicating which drum line is currently supplying command words. Binary values 000-101 (0-5) indicate lines 0-5, 110 (6) indicates line 19, and 111 (7) indicates line 23.
  * **NC-AR** &ndash; The state of the CG flip-flop. If lit, the next command will be taken from the AR (accumulator) register rather than the current command line on the drum.

  * **SOURCE** &ndash; The source field from the current command word.

  * **DESTINATION** &ndash; The destination field from the current command word.

  * **INPUT-OUTPUT** &ndash; Indicates the current input/output operation in progress. If the **R** ("Ready") lamp is lit, no I/O is in progress and the I/O subsystem is ready to accept a new command. Otherwise the remaining four bits indicate the device to which the current I/O operation is addressed. See the _[G-15 Operating Manual](http://bitsavers.org/pdf/bendix/g-15/G15_Operating_Man_Jul59.pdf)_, page 19, for a list of the I/O device codes.

  * **O'FLO** &ndash; Indicates the state of the FO flip-flop, which is set when an arithmetic overflow condition has been detected. The flip-flop is reset when a Test for Overflow command is executed.

  * **GO D.A.** &ndash; If lit, the Differential Analyzer accessory is in operation (the retro-g15 emulator does not support this device).

  * **HALT** &ndash; If lit, the processor is in a stopped condition, either because it has not yet been started, has been stopped manually using the **COMPUTE** switch, has been stopped programmatically by a Halt command, or the processor has been single-stepped. To start the processor, change the **COMPUTE** switch to the middle (off) position, then to either the **GO** or **BP** position.

  * **DB-PR** &ndash; If lit, the current command word has the S/D (double-precision) bit set. This usually indicates the processor will operate on two words at a time.

  * **P-SIGN** &ndash; Indicates the state of the IP flip-flop, which carries the sign bit used for multiplication and division in the two-word registers (PN, ID, MQ).

  * **TEST** &ndash; Indicates the state of the CQ flip-flop, which holds the result of a test command. When this lamp is lit, the result of the prior test command was "true" and the next instruction will be taken from a memory location one word after it otherwise would.

  * **AS** &ndash; Indicates the state of the AS flip-flop. If lit, the input buffer (line 23) will be automatically reloaded when full without the need for a Reload code in the data. This feature is part of the optional Alphanumeric (AN) accessory. The AN is not currently supported by the emulator, but its automatic reload functionality is.

The number in the lower-right corner of this section of the Control Panel indicates the version of the retro-g15 emulator you are running.


## System Power and Reset

At the bottom of the Control Panel on the left are two buttons and two lights. These emulate similar buttons and lights on a real G-15 panel.

When you initialize the emulator by clicking the **Start the Emulator** button on the home page, the Control Panel will overlay the home page. The **DC** and **READY** lamps will not be lit. This emulates the state of a real system after AC power had been turned on but before the DC power supplies had been energized.

To "power up" the emulator, click the green **RESET** button. On a real system, you had to hold this button down for a few seconds until the red **DC** lamp illuminated, indicating that the DC power supplies had reached their operating levels. In the emulator, a simple click of the **RESET** button is all that is required, and the red lamp turns on after a short delay.

At that point the emulator, like a real G-15, expects a tape image to have been loaded into the paper tape reader, and that the first block on that image is the data for the system's Number Track, which provided timing and control signals to the hardware. The emulator does not use the Number Track, but a program can read its contents and make use of the data, so that data should be loaded at power-up.

As a convenience, the emulator automatically preloads the paper tape reader's input buffer with the tape image for the PPR (Program Preparation Routine) utility. Simply pressing **RESET** after initialization will load from that tape image the Number Track and the second block, which is the PPR loader.

If you want to load a different _bootable_ tape image than PPR, then before clicking **RESET**, click the reader's **UNLOAD** button, select a file with the desired tape image, and then click **RESET**. Once the first two blocks of the initial tape image have been loaded, the green **READY** light illuminates and the emulator is ready for use. Click the **GO** radio button for the **COMPUTE** switch to start the tape's program.

If you want to load a _non-bootable_ tape for a program (i.e., one that does not have the Number Track data as its first block):

  * Leave the default PPR tape image in the reader's buffer and click **RESET**.
  * Once the first two blocks have been read from that image and the green **READY** light illuminates, click the **UNLOAD** button for the reader.
  * Load the tape image for the program you want to run.
  * Load the first block of the new image by entering **ENABLE**+`p` on your keyboard.
  * Click the **GO** radio button for the **COMPUTE** switch to start the tape's program.

If you click **RESET** without a tape image loaded into the paper tape reader, the system reset mechanism will succeed, the green **READY** light will illuminate, and the emulator will be usable, but the paper tape reader will be left in a hung condition and the Number Track will contain all zero bits. To reset the hung reader, key **ENABLE**+`s` on the typewriter, which cancels the read operation.

The **RESET** button can be clicked at any time the processor is in a halted state. This will restart the system-reset process, and if a tape image is currently loaded, read the next two blocks from it.

_Double-clicking_ the **OFF** button "powers off" (shuts down) the emulator. This button is always enabled, but the shutdown will proceed only once the processor is halted and no I/O is in progress. If the button appears to be inoperative, check that the **COMPUTE** switch is in the middle position and that in the **INPUT-OUTPUT** lamps, only the **R** lamp is lit. If necessary, key **ENABLE**+`s` to cancel the I/O.

After shutting down, the emulator returns to its home page. Any buffered output for the I/O devices is lost, so be sure to save anything you want to keep before double-clicking the **OFF** button.

## Typewriter Switch Panel

Below the Control Panel are three sets of radio buttons that represent three toggle switches on the front of the base of the G-15 electric typewriter.


### ENABLE Switch

The **ENABLE** switch (also known as the "safety" switch) controls whether certain keyboard keys send commands to the G-15 hardware. The G-15 did not have an operating system to interpret keystrokes. Instead, the A, B, C, F, I, M, P, Q, R, S, T, 0, 1, 2, 3, 4, 5, 6, 7, /, -, **TAB**, and **RETURN** keys on the typewriter keyboard were hardwired directly into the G-15 logic circuits and operated as if they were push-buttons on a control panel. The signals from these keys were gated by the **ENABLE** switch, however, so that if that switch was in the right-hand (off) position, the system ignored such keystrokes.

For example, **ENABLE**+`s` causes any current input/output operation to be canceled. **ENABLE**+`a` causes the contents of the AR register to be typed out. See the _[G-15 Operating Manual](http://bitsavers.org/pdf/bendix/g-15/G15_Operating_Man_Jul59.pdf)_, section "CONTROL KEYS (With Enable Switch ON)," starting on page 22, for a list of all the keyboard commands and their functions.

The switch can be turned on by clicking either its left-hand radio button or its **ON** caption. It can be turned off by clicking either its right-hand radio button or the **ENABLE** caption. The switch in its "on" state also suspends typewriter output until it is turned off again. The suspended output is not lost, just delayed until the switch is turned off.

With the retro-g15 emulator running in a browser window, it is somewhat inconvenient to turn the switch on, type one or more keys, then turn the switch off, so the emulator provides a convenient shortcut. The keyboard `ESC` key can be used like a shift key. When the `ESC` key is pressed, the **ENABLE** switch turns on; when the `ESC` key is released, the switch turns off. Thus, you can simply press and hold the `ESC` key along with one or more of the other keys listed above to enter control commands.

Note that the emulator will receive keystrokes from your workstation keyboard only when its window has the input focus, i.e., when that browser window or tab is the currently selected one on your display.

Also note that the 0-9, U-V, S, -, /, **TAB**, and **RETURN** keys are also used during data entry into the system. These keys are effective when the **ENABLE** switch is in the off position and the **INPUT-OUTPUT** lamps on the Control Panel have the configuration 01100 (a Type-In command). See the section on [Typewriter Input and Output](#typewriter-input-and-output) below for information on using the typewriter for data input.


### PAPER TAPE Switch

The **PAPER TAPE** switch is normally left in its middle (off) position. When the switch is changed to its **PUNCH** position, any output to the typewriter is automatically copied to the paper tape punch. When in this mode, the punch operates at the same speed as the typewriter, about eight characters/second. The switch can enable or disable this mode at any time, even while output to the typewriter is in progress.

When the switch is changed to its **REWIND** position, any tape image loaded in the paper tape reader will begin to rewind at a. Setting the switch back to the middle position will halt the rewind at the beginning of the block currently being backspaced. If the rewind reaches the beginning of the tape, the rewind will terminate and the switch will automatically move back to the middle position (that last part is an artifact of the emulator and did not happen on a real G-15).

The switch setting can be changed by either clicking one of the radio buttons or a button's corresponding caption. Clicking the **PAPER TAPE** caption sets the switch to its middle (off) position.


### COMPUTE Switch

The **COMPUTE** switch controls the operating state of the processor. In its center (off) position, the processor is halted. Changing the switch to this position will halt the processor at the end of the currently executing command. Any input/output operation currently in progress will continue until it is completed, however.

Changing the switch to the **GO** position will start the processor at the next command to be executed, as determined by the N field of the prior instruction or the effect of the **ENABLE**+`f` and **ENABLE**+`c` keyboard control commands.

Changing the switch to the **BP** position will start the processor as for **GO**, but programmed breakpoints will be enabled. If a command is executed with its BP bit set, the processor will halt after that command has been read from memory but before it is executed. The **HALT** lamp on the Control Panel will light. You can distinguish a halt due to a Halt command from one due to a breakpoint by examining the lamps in the **SOURCE** and **DESTINATION** registers &ndash; if the source is 10000 (16) and the destination is 11111 (31), the halt was due to a Halt command &ndash; otherwise it was due to a breakpoint stop or manually changing the **COMPUTE** switch to its off position.

When the processor is halted, it can be restarted by changing the **COMPUTE** switch to the middle (off) position and then to either the **GO** or **BP** position.
