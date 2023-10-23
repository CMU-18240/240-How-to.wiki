Steps to take it failed to download to FPGA

    1. Check to see if the device name is right (EP4CE115F29C7)
    2. Check the small SW19 to the bottom left of the FPGA -> Make sure it is set to RUN instead of PROG
    3. Turn the FPGA off and on again
    4. Unplug and replug the USB cable
    5. Restart Quartus
    6. Mess with JTAG (see https://wiki.archlinux.org/title/Intel_Quartus_Prime#USB-Blaster_not_working)
    7. Run jtagconfig 
        a) If "no JTAG hardware available"
            i) Type killall -9 jtagd
            ii) Then, type jtagd
        b) Otherwise, jtagd is unlikely to help
    8. Try another computer

If the lab computer couldn't connect to the FPGA make sure 

    1. Check to see if the device name is right (EP4CE115F29C7)
    2. Check the small SW19 to the bottom left of the FPGA -> Make sure it is set to RUN instead of PROG
    3. You did not log in to your afs space in terminal