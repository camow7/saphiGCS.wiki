# Welcome to the saphiGCS wiki!
## Overview
This Wiki will step you through creating a web page based ground control station for Ardupilot. The project is built on a raspberry pi 3. The project reads MAVLink messages from a 3DR telemetry module and passes them to the raspberry pi via USB. A python script running drone-kit translates the MAVLink into HTTP requests and pushes them to a HTML page hosted by the Rapsberry Pi. A user can connect to the raspberry pi's access point and open an appropriates URL to control the drone.

.. note::
    This page is a works in progress.