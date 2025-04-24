# Overview

StereoLabs ZED 2i Stereo Cameras use advanced hardware in combination with intelligent software to create 3D views. These cameras are IP66-rated rolling shutter cameras built for spatial analytics and immersive experiences, powered by Neural Depth Engine 2. These stereo cameras combine long-range depth perception with AI to perceive the environment in 3D with up to a 120° (diagonal) wide-angle field of view. The ZED 2i cameras feature 9-DoF sensors for spatial and positional awareness. These cameras are ideal for robotics automation, motion tracking, and indoor spatial analytics.

Our goal with using the ZED 2i camera was to provide a z-axis to the original motionpose system, but through development we found it to be more advanced than we first thought.

Over the course of the last two semesters (Fall 2024 - Spring 2025) Our team has created what we call motionpose 2i

# Camera Information

<img src="https://cdn.shopify.com/s/files/1/0699/6927/files/zed-2i-dawn-usb_1.jpg" width="500" height="500" />

https://www.stereolabs.com/products/zed-2

# Software Development
When we picked up this project, the program was a combination of the back end running YOLOv8 and the front end displaying on a websocket. We started our work by increasing efficiency by using dedicated workstations instead of our laptops. This alone saw a massive bump in performance, specifically with lag and the art.

## Integrating YOLOv8

We initially thought integrating the ZED 2i camera would be simple, as in plugging it in and giving YOLOv8 the Z-axis value. Unfortunately when we began development for the ZED 2i, We quickly learned that this method would be harder than originally thought.

The ZED 2i provides a z-value in a much different way than normal cameras do. To read up more on how stereo cameras work and why it did not for us, please reference this [article](https://www.e-consystems.com/blog/camera/technology/what-is-a-stereo-vision-camera-2/)

Because of this, we made the hard decision to rewrite the program using Stereolab's [own skeleton tracking ](https://www.stereolabs.com/docs/body-tracking). This allowed us to use the ZED 2i's hardware to its full ability.


## Setting up Skeleton Tracking

We originally had trouble getting pyzed to work through anaconda as someone installed it on the PCs and the file paths defaulted into strange places. Because of this the ZED team was forced to move to virtual environments and installing all the needed libraries by hand.

We also had to move to python 3.11, an older version, as the pyopengl library would not work on 3.12. By following tricks used in Stereolab's [sample](https://www.stereolabs.com/docs/body-tracking), we were able to set up a new system that will work as the foundation for the Spring 2025 semester.

Stereolab's skeleton tracking uses a combination of pyopengl and opencv to provide a 2D view of the skeleton through the camera and a 3D view that is rendered without the camera included.

![407525125-be4a8a0f-f3d4-4918-a6df-4f435302d011](https://github.com/user-attachments/assets/910e8d94-d716-442a-ace6-d488cb0565fc)

## Art Integration

With the foundation of skeleton tracking being laid we now are able to start developing a front end to the program. We imagine that the front end will include the functionality from motionpose v1, while including more control like toggling limbs.

We imagine that motionpose 2i will be used as a tool by artists, allowing them to create scenes with their movement controlling it. Because of this we want to put the control in the hands of the user, not the code. This means that we do not want users to run code manually through vscode or any other IDE.

Our team chose DearPyGUI for our user interface. It worked best with integrating the things we wanted for the program. It handles our buttons, effect selection, music selection, and most importantly, our Art.

### Day To Night

Our first art effect we created to be used with the program. This effect tracks the head of one user and moves a sun/moon across the screen. As it moves, it will switch the time of day. We thought this effect would work best with solo performances, or at least work as a proof of concept for it.

We wanted to expand the functionality of this effect later on and use the 3D depth estimation, and have it so when a person moves closer/farther away from the camera, it would change the season as well.

Our team felt like this effect would work best with a planned dance, with the dancer moving from side to side to change the "mood" of the effect, possibly following a song that swings between moods like our effect does.


### Multitrack Music

This effect is started by choosing a song from the drop down and then pressing start. Based on the song, a music track will start playing immediately. This serves to let the performer know the effect is working. Once a person enters the frame of the camera, another track of the song will begin playing. The songs and their tracks can be configured in `effects.py`. The song tracks are stored in the `music` folder of the program.

The way this effect works is that when the start button is pressed, it actually starts playing every single track of the song at once. Music is handled by pygame's [mixer module](https://www.pygame.org/docs/ref/mixer.html). After each track starts playing, it is immediately paused. Only after all songs have been loaded will it then unpause the song tracks. We figured out that when playing all the songs, it creates a very small, but incredibly noticeable, delay between tracks.

### 3d Volume Control

This effect started out as a way to test the 3D functionality, but we feel like this effect does not completely use the ability of the camera to its potential. This effect is a solo effect as well, it looks at the distance between a tracked person's hip (pelvis) to their head. It then looks at the height of each hand, and finds the distance between the hand and the hip in relation to the head.

We use this information to control two tracks of music. We tried to make an effect that would make the user feel like a conductor of a orchestra. As the tracked person raises/lowers their hands, these two tracks will increase/decrease in volume. This effect is currently only able to use one sound, but would be very easy to expand the functionality of it.

When a person enters the frame, it merely unmutes the track and makes it easier to hear.

## Packaging the program

We packaged our program using [pyinstaller](https://pyinstaller.org/en/stable/), we chose to go with the package and not the one-click executable. The ZED_app.spec file is what determines what is packaged in with the program.

A new build can be generated by running `pyinstaller ZED_App.spec` in the terminal.

# How to use
Add How to use here from demo vid