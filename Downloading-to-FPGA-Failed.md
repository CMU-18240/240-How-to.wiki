Steps to take if a student can't synthesize into a FPGA

    Check to see if the device name is right (EP4CE115F29C7)
    Check the small SW19 to the bottom left of the FPGA -> Make sure it is set to RUN instead of PROG
    Turn the FPGA off and on again
    Unplug and replug the USB cable
    Restart Quartus
    Mess with JTAG (see https://wiki.archlinux.org/title/Intel_Quartus_Prime#USB-Blaster_not_working)

    Run jtagconfig . Depending on results, do things

    If "no JTAG hardware available"

    Type killall -9 jtagd
    Then, type jtagd

    Otherwise, jtagd is unlikely to help

    Restart computer/shift student to another computer

    Before you restart computer, run top . Press enter a couple of times and make sure nobody else is actively using the computer (high CPU usage by a program for a student other than the current student)