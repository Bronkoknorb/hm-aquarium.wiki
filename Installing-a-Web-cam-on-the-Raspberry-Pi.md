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

    width 640
    height 480
    framerate 30
    stream_maxrate 30

    # do not save images if motion is detected
    output_pictures off

    # do not output video if motion is detected
    ffmpeg_output_movies off

    # display only time in corner, not date
    text_right %T-%q