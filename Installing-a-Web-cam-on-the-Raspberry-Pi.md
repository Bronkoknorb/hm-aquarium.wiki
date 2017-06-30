## Install the Motion service

    sudo apt install motion

Configure motion in `/etc/motion/motion.conf`. Values to adapt:

    # Enable streaming on http port
    stream_port 8081

    # Do not restrict streaming to localhost
    stream_localhost off

    # Disable receiving data from a netcam (which is enabled by default for some strange reason)
    ; netcam_url http://localhost:80/cam/cam_pic.php

    # Enable control over http port
    webcontrol_port 6642

    # Do not restrict control to localhost
    webcontrol_localhost off
