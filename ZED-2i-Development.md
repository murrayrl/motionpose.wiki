# Overview

StereoLabs ZED 2i Stereo Cameras use advanced hardware in combination with intelligent software to create 3D views. These cameras are IP66-rated rolling shutter cameras built for spatial analytics and immersive experiences, powered by Neural Depth Engine 2. These stereo cameras combine long-range depth perception with AI to perceive the environment in 3D with up to a 120° (diagonal) wide-angle field of view. The ZED 2i cameras feature 9-DoF sensors for spatial and positional awareness. These cameras are ideal for robotics automation, motion tracking, and indoor spatial analytics.

Our goal with using the ZED 2i camera was to provide a z-axis to the original motionpose system, but through development we found it to be more advanced than we first thought

# Camera Information

<img src="https://cdn.shopify.com/s/files/1/0699/6927/files/zed-2i-dawn-usb_1.jpg" width="500" height="500" />

https://www.stereolabs.com/products/zed-2

# Software Development
When we picked up this project, the program was a combination of the back end running YOLOv8 and the front end displaying on a websocket. We started our work by increasing efficiency by using dedicated workstations instead of our laptops.

This alone saw a massive bump in performance, specifically with lag and the art.


## Integrating YOLOv8

We initially thought integrating the ZED 2i camera would be simple, as in plugging it in and giving YOLOv8 the Z-axis value. Unfortunately when we began development for the ZED 2i, We quickly learned that this method would be harder than originally thought.

The ZED 2i provides a z-value in a much different way than normal cameras do. To read up more on how stereo cameras work and why it did not for us, please reference this (Placeholder)

Because of this, we made the hard decision to rewrite the program using Stereolab's [own skeleton tracking ](https://www.stereolabs.com/docs/body-tracking). This allowed us to use the ZED 2i's hardware to its full ability.


## Setting up Skeleton Tracking

We originally had trouble getting pyzed to work through anaconda as someone installed it on the PCs and the file paths defaulted into strange places. Because of this the ZED team was forced to move to virtual environments and installing all the needed libraries by hand.

We also had to move to python 3.11, an older version, as the pyopengl library would not work on 3.12. By following tricks used in Stereolab's [sample](https://www.stereolabs.com/docs/body-tracking), we were able to set up a new system that will work as the foundation for the Spring 2025 semester.

Stereolab's skeleton tracking uses a combination of pyopengl and opencv to provide a 2D view of the skeleton through the camera and a 3D view that is rendered without the camera included.

![407525125-be4a8a0f-f3d4-4918-a6df-4f435302d011](https://github.com/user-attachments/assets/910e8d94-d716-442a-ace6-d488cb0565fc)

## Art Integration

With the foundation of skeleton tracking being laid we now are able to start developing a front end to the program. We imagine that the front end will include the functionality from motionpose v1, while including more control like toggling limbs.

We imagine that motionpose 2i will be used as a tool by artists, allowing them to create scenes with their movement controlling it. Because of this we want to put the control in the hands of the user, not the code. This means that we do not want users to run code manually through vscode or any other IDE.

## Packaging the program


Details regarding packaging

# Demonstration
Add demo pics here


# How to use
Add How to use here