Welcome to the robotec_mrcnn wiki!


**Run Docker Image**

`docker run -it --privileged --net=host --gpus all     --env="NVIDIA_DRIVER_CAPABILITIES=all"     --env="DISPLAY"     --env="QT_X11_NO_MITSHM=1"     --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw"     darknet_nano_roboweed`

**Open new Terminal same container**

**Source devel and run node**

`cd catkin`

`source devel/setup.bash`

`rosrun usb_cam usb_cam_node`

`roslaunch robotec_mrcnn detection.launch`


