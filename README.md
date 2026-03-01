# Ball Interception in PyBullet

![Simulation](images/simulation.png)

This project simulates a robot goalkeeper that predicts a soccer ball’s trajectory and attempts to block it in real time using simple perception and inverse kinematics.

## What's happening here?
- A soccer ball is launched toward a goal in simulation
- A virtual camera captures depth and segmentation data
- Points belonging to the ball are extracted
- The ball’s future position is estimated
- A robot moves its base and arms to intercept the shot

## How to run
This project uses `pipenv`.

pipenv install  
pipenv run python main.py  

When the simulation starts, type **S + Enter** in the terminal to begin.

## Project structure
- main.py – main simulation and interception logic  
- robots/ – URDF robot models  
- plot.py – optional visualization of saved results  

## Notes
- Result files are optional and disabled by default
- This is a simplified simulation and not a physically accurate system

## Context
Final project for CSCI 5551 (Robotics), University of Minnesota.