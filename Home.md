Welcome to the em-karpix-rtos wiki!

Purpose

To update to Real Time Linux Kernel

To update to Automate build and deploy procedure

To update to Nvidia embedded boards and Nvidia powered desktops

To update to new Intel vision embedded boards and AI on the edge systems

To change video container from mp4 to mkv

To enable dual screen monitors

![Example of Dual Screen setup](https://github.com/sharpshooter777/em-karpix-rtos/blob/master/root/dual_screen.png)

This example shows Oracle Linux running Open Broadcaster Software and a Oracle Virualbox OpenCPN image.  A development image I made installing a lightweight window manager and OpenCPN is possible on the 3.12 Linux kernel.  Involved putting in dependencies one by one until it worked.  So I know it is possible but limits of the 3.12 kernel are to much.

![Single Screen example](https://github.com/sharpshooter777/em-karpix-rtos/blob/master/root/single_screen.jpg)

This example shows Ubuntu 18 with single monitor setup.  I was working on openlogger that allowed logging of vehicle engine data to a sqlite database.  This is the simulator.

The logging to database on the EM would be significant.  It would allow real time analysis to be shown right on the screen.  RFID enabled systems would be able to generate compliance codes right on the screen. ie Haul without scan...