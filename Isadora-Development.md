# Isadora Info
Isadora is an application that allows the modulation of video and audio based on our key point coordinates.

We have a license to use Isadora 3.2.6

Currently, we only have Isadora installed on one computer in the lab.

If you have more questions, feel free to contact Marisa at fredric2@purdue.edu

# Running Isadora with our code
To run Isadora with our code to capture keypoints, follow these instructions:

1. Make sure Isadora is closed, and open VS Code. If it opens multiple windows, you can close the "welcome" window. 

2. Make sure VS Code is open to the Isadora branch, it will say "isadora" in the bottom left corner. If it is not open to the branch, click on the word in the corner and then click on the isadora branch. If there is no word in the bottom left corner and you are on the lab computer, go to File>Open Recent>C:\Users\Purdu\motionpose.

3. Click the three dots at the top of the screen and select Terminal > New Terminal.

4. Type "python ws_server.py" into this terminal and press enter. If this is successful, a message will appear confirming a WebSocket server has been started.

5. Create another new terminal and enter "python main.py"

6. The program will buffer and may give an error message in the terminal, but the execution was successful if an image window titled "YOLO Pose Estimation" appears and shows the video input. The program is now tracking your key points.

7. You may now open Isadora. If prompted, select to disable update checks. Your Isadora should automatically be receiving coordinates through any OSC listeners you have set up. If the project has not started running you may press the space button to run the next scene.

8. When you are finished working, you may save and close all windows. You must close the VS Code window before the video input window, otherwise it will keep popping up.

# Setting Up Isadora with Key Points
The following are instructions to set up a new Isadora workspace to work with the Isadora branch of our code. To add more people or alter the key points tracked, follow the same procedure but alter the number of channels of the OSC listener and the stream settings. There are no edits to the code necessary.

Setting Up Isadora: 

1. Open Isadora 

2. Double click on the canvas/blank space. Type in 'OSC Multi Listener'. 

3. Set up two OSC Multi Listeners (I used one for the x and one for the y coordinates of each key point). 

4. Set the base channels to be 1 and 5 on the two multi-listeners. Also set the number of channels to be 4. 

![Screenshot 2025-05-01 161313](https://github.com/user-attachments/assets/ead41760-5a7f-449c-a671-09a708539da0)

5. Click on Communications and then Stream Setup (or use ctrl+9). Select 'Open Sound Control' in the 'Stream Select' field. Also select the Auto-Detect Input box. 

6. Channels can be added using the '+' button on the bottom left corner. Add 8 channels (2 for each keypoint) and number them from 1-8. Less channels can be used if only a few keypoints are to be detected. 

7. Enter '/isadora-multi/1/[keypoint name]' in the stream address field for the first 4 channels and '/isadora-multi/2/[keypoint_name]/p[1/2]' for the next 4 channels in order as shown in the picture below: 

![Screenshot 2025-05-01 161503](https://github.com/user-attachments/assets/d8970e09-44cf-4505-8d8b-3004fba2fa66)

8. Once all the stream addresses have been set up, click OK. 

9. Run the program as you normally would. All x coordinates are sent to OSC Multi Listener 1, and all y coordinates are sent to OSC Multi Listener 2. 

# Important Actors and Processes
## Setting and Getting Global Values
To reduce the number of messy connections, it is highly recommended to utilize global values for storing coordinate points. You may set multiple values under one value name, as long as the "values" and "outputs" values are the same for the setting and getting actors. The following example sets the x and y coordinates of person 1's left shoulder under the name "p1LShoulder," and then uses the x value as the frequency for a tone generator.

![image](https://github.com/user-attachments/assets/05757a9e-9a74-4429-8dc9-503af99d83f9)


## Identifying an Empty Frame
To determine when there is nobody in frame, simply use a 'Trigger Delay' actor to send a trigger when it has been X amount of time since a value has been updated. This works because every time the value is updated the delay timer will be reset, but when a key point is no longer detected, the value will not be updated. In the example below, when it has been two seconds since the person 1 left shoulder x-coordinate has been updated, a trigger will be sent to move to the next scene.

![image](https://github.com/user-attachments/assets/d8eca990-ff42-4a28-bf46-1d6ebd60d24a)

 