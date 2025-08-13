# Downloading Our Code Onto Your Computer
**Our current code is not up to date for the newest versions of Python and Websocket. If you want to view these visuals, you will have to edit the code or run with a different version of Python.**

## Cloning GitHub
1. Download and open VS Code.
2. Within VS Code, navigate to "Source Control" on the left bar, download Git if needed.
3. Click "Clone Git Repository" and enter the url 'https://github.com/michael01890/motionpose'
4. Select where to clone the file to!

# Running The Code
## If you are working with Isadora, see instructions [here.](https://github.com/murrayrl/motionpose/wiki/Isadora-Development#running-isadora-with-our-code)


## To run our JavaScript visuals:
1. Make sure VS Code is open to the correct branch, it will say "motionpose" in the bottom left corner. If it is not open to the branch, click on the word in the corner and then click on the "motionpose" branch.
2. Click the three dots at the top of the screen and select Terminal > New Terminal.
3. Type and enter the command ‘cd backend’ to change to the backend directory
4. Enter the following command: “python ws_server.py” and hit enter. You’ll know the server has started successfully if you see the message “WebSocket server started on ws://localhost:8765”, the localhost number may vary.
5. Open another terminal and enter "cd backend" then "python main.py"
6. A new window should open and show the camera collecting data
7. Open a third terminal and enter "cd frontend" then "npm start"
Your browser should open to interactive visuals

## Installing Dependencies
You will likely encounter errors when you are first trying to run our code, and will have to install all dependencies used in the code. You can use "pip install [package]" in the terminal to download anything missing.