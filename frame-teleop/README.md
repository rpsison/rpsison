# FrameTeleop

A robot arm you drive from VR.

[![The simulated arm picks up a box and sets it down](arm.jpg)](https://rembertsison.com/frame-teleop/)

**[Watch the video](https://rembertsison.com/frame-teleop/)**

## What it does

Hold the grip on a Steam Frame controller and a simulated SO-101 arm copies your hand. The trigger closes the gripper. Let go and the arm holds still.

## How it works

A small C++ program on the headset streams the controller about 100 times a second. Python turns each hand movement into joint angles, and MuJoCo simulates the arm and everything it touches.

Pressing the grip never makes the arm jump to your hand. It only starts copying movement from there.

## When something goes wrong

If tracking drops for a tenth of a second, a servo reports nonsense or the hand jumps, the arm stops until you let go and grip again. It slides along the table instead of pushing into it.

More than 300 quick tests check those rules, including a recorded headset session replayed with lag, dropouts and noise.

## Details

Works in simulation. A real arm comes next. Made with Python, C++, MuJoCo, OpenVR. The code is private.

[Project page](https://rembertsison.com/frame-teleop/)
