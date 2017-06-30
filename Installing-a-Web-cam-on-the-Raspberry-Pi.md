## Install the Motion service

    sudo apt install motion

Configure motion in `/etc/motion/motion.conf`. Values to adapt:

    # Do not restrict streaming to localhost
    stream_localhost off

    # Disable receiving data from a netcam (which is enabled by default for some strange reason)
    ; netcam_url http://localhost:80/cam/cam_pic.php

