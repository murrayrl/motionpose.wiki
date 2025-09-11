# Machine Learning in Motion – Raspberry Pi 5 with AI HAT and AI Camera

**This project demonstrates how to use a Raspberry Pi 5 with the AI HAT (26 TOPS) and Raspberry Pi AI Camera SC1174 to create a motion-capture environment. The captured motion is processed in Python, projected into 2D visual art, and combined with music interaction.**

<img width="773" height="443" alt="Screenshot 2025-09-11 025849" src="https://github.com/user-attachments/assets/e49c5319-d1a3-4b6d-9e0a-0e585e8f830e" />

Our goal is to make the system portable, cost-effective, and accessible for artists to integrate into their interactive installations.

If you are new to Raspberry Pi setup, please refer to the official Raspberry Pi documentation
for detailed OS installation and configuration.

# Running Motion Capture with Our Code

To run our motion-capture Python pipeline on the Raspberry Pi 5, follow these instructions:

**1. Prepare the Raspberry Pi 5**

- Install Raspberry Pi OS (Bookworm or later) and update system packages.

- Ensure libcamera, picamera2, and Python 3.11+ are installed.

- Refer to the [Raspberry Pi Camera Software Guide](https://www.raspberrypi.com/documentation/computers/camera_software.html).

**2. Connect Hardware**

- Attach the AI HAT 26 TOPS accelerator to the Pi 5.

- Connect the AI Camera SC1174 via ribbon cable.

- Secure the system in a 3D-printed housing for portability


**3. Set Up the Environment**

- Install dependencies:

```
sudo apt install python3-picamera2 python3-numpy python3-pygame ffmpeg
pip install python-osc
```

- Confirm the camera is detected with:

```
libcamera-hello
```

**4. Run the Motion Capture**

- Start the pose estimation demo:

```
python pose_main.py
```

- A video window should appear, showing skeletal pose estimation from the AI Camera.

- The program generates real-time audio feedback (via pygame) based on body position, and draws **2D projection traces**.

**5. Integrate with Isadora or Other Art Tools**

**Motion data is transmitted over Open Sound Control (OSC) to external programs such as Isadora for projection mapping or multimedia effects.(This is a current ongoing feature we are working on; it might not be working for now.)**

- To start OSC server:

```
python osc_server.py
```

# Using Raspberry Pi Connect for Remote Testing

**To make it easier for collaborators to test our motion-capture system without needing physical access to the Raspberry Pi, we use Raspberry Pi Connect, a secure remote-access service provided by Raspberry Pi. With Connect enabled, you can open a browser or use the mobile app to control the Pi 5 and run our code.**

1. Enable Raspberry Pi Connect on the Pi (For Testing on our existing system, this step can be skipped since it's already enabled on our system.)

- On your Raspberry Pi 5, open the Raspberry Pi Configuration tool.

- Navigate to Interfaces → enable Raspberry Pi Connect.

- Alternatively, run the following in the terminal:

```
sudo raspi-config
```

Then go to Interface Options → Raspberry Pi Connect → Enable.

2. Link the Pi to Your Raspberry Pi Account

For VIP and Capstone members in the MLM team, sign in using the account below:

```
remote desktop account details (rpi_connect)
purduevip@outlook.com
raspberrypi@2024
```

> For people who are creating their own system: 

> - Sign in with your Raspberry Pi ID (create one if you don’t already have it).

> - Once linked, the Pi will appear in your Raspberry Pi Connect dashboard.

<img width="1386" height="250" alt="Screenshot 2025-09-11 162019" src="https://github.com/user-attachments/assets/8dd0d13c-75d3-4bb8-bb18-c694373e5ea7" />

3. Access the Pi Remotely

- From your browser, go to the Connect dashboard and select the registered Raspberry Pi 5.

[[Raspberry Connect browser](https://connect.raspberrypi.com/sign-in)]

```
remote desktop account details (rpi_connect)
purduevip@outlook.com
raspberrypi@2024
```

- You will see a remote desktop window for the Pi, giving you full control as if you were using a monitor and keyboard.

<img width="1350" height="417" alt="Screenshot 2025-09-11 162116" src="https://github.com/user-attachments/assets/f096b2d5-c04b-426a-88d7-39bccaa28ae4" />

**Once you get into our MLM account, choose the mlm_pi for now, connect via screen sharing so you can see the monitor. **

4. Run Our Motion Capture Code

- Once you’re connected to the Pi desktop:

- Open Terminal inside the remote session.

**Navigate to the project directory:**

```
cd JG_pose/
```

**Enable the Hailort environment with our custom command to run the code in AI HAT:**

```
hailo_examples
```

**Start the pose estimation pipeline:**

```
python3 TEST.py --input rpi
```

You should see the camera window and hear audio feedback streamed from the Pi.

5. Why Use Raspberry Pi Connect?

- **No local setup required:** Collaborators can test our system directly on the Pi hardware.

- **Cross-platform:** Works from a browser, mobile device, or another desktop.

- **Secure:** Encrypted connections through Raspberry Pi’s servers.

# Setting Up the Raspberry Pi for Motion Capture

To prepare a fresh Pi 5 system for motion-capture development:

1. Enable Remote Access

- Configure SSH or VNC to allow remote debugging.

- If Ethernet IP changes after reboot, consider using a static IP.

2. Install Machine Learning Support

- Use Picamera2 with IMX500 pose estimation.

- Ensure dependencies for ML inference are installed (included in Pi Camera AI stack).

3. Housing and Mounting

- Use a 3D-printed modular case for the Pi, HAT, and camera.

- Includes swivel arm and locknut mechanism for adjustable positioning.

# Important Components and Processes
## Motion-Based Audio & Visual Interaction

- Pose Estimation (IMX500 + Picamera2): Tracks body joints in real time.

- Audio Engine (pygame): Adjusts pitch and volume based on body movement.

- 2D Projection Traces: Draws skeletal trails to enhance artistic expression.

## OSC Integration

- Motion coordinates are sent to Isadora or other multimedia tools via OSC.

- Artists can map body movement to visuals, lights, or sound effects.

## Risk Mitigation

- Ethernet & SSH issues: Document IP addresses and set static IPs if needed.

- VNC problems: Verify firewall settings to enable connections.

- Performance risks: Measure latency, ensure Pi cooling, and optimize code.

# Prototype Build
## Bill of Materials (BOM)

- Raspberry Pi 5 (16 GB, RP5-16GB)

- AI HAT+ (SC1791+SC1148)

- Raspberry Pi AI Camera SC1174

- 3D-printed modular housing (PETG)

- Custom rotating arm with locknut

- Misc. screws, connectors

**Fabrication is done using 3D printing with PETG filament for durability. Future iterations may use injection molding or cast aluminum for mass production.**

# Prototype Testing & Evaluation

**Testing focuses on:**

- Pose estimation accuracy (joint detection, frame rate stability).

- Latency between motion and audio/visual response.

- Integration with OSC and Isadora.

Corrective actions include adjusting software pipelines, optimizing ML inference, and improving 3D-printed housing.

# Project Summary

- The Pi 5 with AI HAT and SC1174 camera successfully replicates motion capture functionality normally requiring expensive desktop GPUs.

- The system is portable, cost-efficient, and artist-friendly.

- Next steps: refining OSC-Isadora integration, testing multi-camera setups, and developing a full artist dashboard.

# References

- Raspberry Pi Documentation: [Camera Software](https://www.raspberrypi.com/documentation/computers/camera_software.html)

- Raspberry Pi GitHub: [Picamera2](https://github.com/raspberrypi/picamera2)

- Gate 3 Technical Report, Machine Learning in Motion (2025)
[Gate 3 Technical Report.pdf](https://github.com/user-attachments/files/22270744/Gate.3.Technical.Report.pdf)
