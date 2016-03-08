This project implements a Quadrotor simulator class in MATLAB for guidance, navigation and control studies. Quadrotor dynamics are modeled to include propellers counter-torques and gyroscopic effects. Control laws implement an equivalent Pixhawk multicopter attitude controller.

# Quickstart

## Requirements

This project requires MATLAB. The code is maintained under the newest version of MATLAB available. Make sure you have correctly installed MATLAB before starting this guide. The code was tested in two MATLAB platforms (Windows, Linux).

This project also requires GIT, a version control software available in Windows/Linux.

## Installation

Download the project from the author's git repository.
```
git clone https://github.com/lustosa-leandro/quadrotor-gnc.git
```

## Running 

Run main.m in MATLAB. 

## What is happening?

main.m is an example file on how to instantiate a Quadrotor object, apply the Pixhawk controller on it and plot the resulting dynamics. 

Modification of Quadrotor private properties allows for choosing different physical properties depending on the desired target drone. The analysis of the plotted data and careful choice of PD gains in simulation shall prove valuable when tuning the gains on your real drone.

