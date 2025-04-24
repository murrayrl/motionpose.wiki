# Isadora Info
Isadora is an application that allows the modulation of video and audio based on our key point coordinates.

We have a license to use Isadora 3.2.6

Currently, we only have Isadora installed on the left computer in the lab.

# Setting Up Isadora
The following are instructions to set up Isadora to capture the x and y coordinates of up to two people's left and right shoulders. To add more people or alter the key points tracked, follow the same procedure but alter the number of channels of the OSC listener and the stream settings. There are no edits to the code necessary.

Setting Up Isadora: 

1. Open Isadora 

2. Double click on the canvas/blank space. Type in 'OSC Multi Listener'. 

3. Set up two OSC Multi Listeners (I used one for the x and one for the y coordinates of each key point). 

4. Set the base channels to be 1 and 5 on the two multi-listeners. Also set the number of channels to be 4. 



# Isadora Tips and Tricks