# ITAI-3379-Final
# PiCar-X Hide-and-Seek Robot

## Project Description

This project uses the SunFounder PiCar-X robot and a Raspberry Pi to play hide-and-seek. The robot uses its camera to search for red objects. When it finds a red object, it stops the background music and says, "Found you!"

The camera moves left and right while searching. The robot also has a live camera stream that can be viewed from a web browser.

## Hardware Used

- SunFounder PiCar-X Robot
- Raspberry Pi
- PiCar-X Camera
- Camera Servo Motors
- Robot HAT Speaker

## Software Used

- Python 3
- SunFounder PiCar-X Library
- Vilib Camera Library
- Espeak (Voice)
- Music Library

## How to Run the Project

### 1. Connect to the Raspberry Pi

Open Windows PowerShell and connect using SSH:

```bash
ssh user04@10.29.200.80
```

### 2. Open the Project Folder

Use the `cd` command to enter the PiCar-X examples folder:

```bash
cd ~/picar-x/example
```

### 3. Run the Hide-and-Seek Program

Start the program using:

```bash
sudo python3 hide_seek.py
```

The `sudo` command gives the program the permissions needed to access the Raspberry Pi hardware.

### 4. View the Live Camera

Open a web browser and enter:

```text
http://10.29.200.80:9000/mjpg
```

Replace the IP address if your Raspberry Pi uses a different one.

### 5. Stop the Program

Press:

```text
Ctrl + C
```

This stops the program, background music, and camera movement.

## How to Edit the Code

To make changes to the Python program, enter:

```bash
cd ~/picar-x/example
nano hide_seek.py
```

To save changes:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

Run the program again:

```bash
sudo python3 hide_seek.py
```

## Music Setup

The program uses an MP3 file named `search_music.mp3`.

Place the file in:

```text
/home/user04/picar-x/musics/search_music.mp3
```

Create the folder if it does not exist:

```bash
mkdir -p ~/picar-x/musics
```

The music plays while the robot searches and stops when the target is found.

## Project Features

- Automatic camera searching
- Red color detection
- Voice announcements
- Background MP3 music
- Live camera streaming
- Camera tracking of detected objects

## Notes

This version does not include keyboard controls or automatic driving. The wheels remain stopped while the camera searches.

The ultrasonic sensor is not required for this version.

## Conclusion

This project helped me learn how to use Python to control a robot. I learned how to combine camera tracking, sound, and color detection into one program. I also learned how to connect to a Raspberry Pi through Windows PowerShell and run Python programs using terminal commands.
