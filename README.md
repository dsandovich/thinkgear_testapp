# ThinkGear Test Application

A C console application that demonstrates reading EEG data from NeuroSky ThinkGear devices over serial connection.

## Features

- Connects to ThinkGear device via serial port (COM5)
- Reads raw wave EEG values for 5 seconds
- Supports automatic reading mode with configurable filters (50Hz/60Hz)
- Logs raw stream data and processed ThinkGear values to files
- Tests filter type configuration and retrieval

## Requirements

- ThinkGear Stream SDK for PC
- Windows (COM port support)
- Visual Studio with C/C++ support

## Build

Open `thinkgear_testapp.sln` in Visual Studio and build the solution.

## Output

The application generates two log files:
- `streamLog.txt` - Raw bytes from serial connection
- `dataLog.txt` - Processed ThinkGear sensor values

## Usage

1. Connect ThinkGear device to COM5
2. Run the executable
3. Monitor console output for EEG values
4. Press ENTER when prompted to exit

## Project Structure

```
thinkgear_testapp/
├── thinkgear_testapp.c       # Main application
├── thinkgear_testapp.vcxproj # Visual Studio project
├── thinkgear.h               # ThinkGear SDK header
└── thinkgear_testapp.sln     # Solution file
```
