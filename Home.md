Welcome to TinyML (EEP595) Team Overfitted Misfits project repo. This repo is a fork of ESP-WHO and will include our project code relating to the ESP32-CAM. The code is originally forked from [Espressif's ESP-WHO](https://github.com/espressif/esp-who) repo.

# Current Program/Project Behavior
The code executing has the following properties:
* It will enroll the first three faces it sees. This is just for testing and doesn't affect anything
* It will attempt to recognize/produce face embeddings for any faces seen
* Button press events are 'disabled'
* Each face detected will have its faceprint transmitted in JSON format using WiFi sockets (see the JSON Format section)
* Python socket server will receive faceprints, keep them in a data structure, and compute the rolling average and exponential moving average values when a face has been seen by the start node and the end node (time delta is computed and the average is computed)

## JSON Format
Note that the `data_length` should always be 512 for our project because of the ML Model used. The face embeddings vector data is stored as a `float` (or `int8` depending on the quantized model).
```json
{
    "device_id": int,
    "data_type": "string",
    "data_length": int,
    "data": []
}
```
For example, a valid JSON object should look like this:
```json
{
    "device_id": 0,
    "data_type": "float",
    "data_length": 5,
    "data": [1.1 2.2 3.3 4.4 5.5]
}
```

# Project Directories
All projects for TinyML are located in the top-level directory `tinyml-project`. Within this directory are the following projects:
1. `terminal`: this is the ESP32-CAM TinyML project and is completely terminal-based.
1. `python`: this contains the Python scripts that run on a Linux server (such as a Raspberry Pi) that set up a socket server to receive the JSON faceprint data from the ESP devices.

# Build & Run Project
## Start WiFi & Server
All the ESPs connect to a WiFi network and to a socket server. Note that port 40000 is used for the TCP connection.
1. Create a WiFi network with SSID `manjaro-hosted`, no password (authentication should be open network), and host IP of `10.42.0.1`.
   * To change the SSID/password information, go to file `tinyml-project/terminal/main/wifi_task.h` and change the `WIFI_SSID`, `WIFI_PASS`, `HOST_IP_ADDR` (to socket server where the python script will be executing), and Auth Type (`CONFIG_ESP_WIFI_AUTH_*`). 
1. Start the Python socket server (must be done before powering-on the ESPs!):
      1. `cd tinyml-project/python/`
      1. `./communication-with-esp-wifi.py`

## Instructions

Two ESP32-CAMs are required to run the project in addition to a device that hosts a WiFi network. The WiFi network SSID, password, authentication type, and IP address must be known and configured (see `Start Server` section). A Linux device with Python3 is also needed to run the socket server (which must be running before the ESPs are flashed/powered on due to Python issues in the socket server (a Python problem rather than a project code issue)).
1. clone project: `git clone --recursive git@github.com:overfitted-misfits/esp-who.git`
2. Be sure to have [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/#manual-installation) installed and source it first!
3. Go to ESP32-CAM project directory: `cd tinyml-project/terminal/`
### Configure Code
4. Edit the code as needed:
    1. Edit WiFi settings in`tinyml-project/terminal/main/wifi_task.h`
    1. One ESP MUST be ID `0`
5. Inspect menuconfig configurations (no change required): `idf.py menuconfig`  
    Note that I have configured the default menuconfig options to be the ones needed for our project, so there is no need to configure it
1. Do the following:
      1. Change the variable `device_id` in `tinyml-project/terminal/main/app_main.cpp` to `0` for the start device or `1` for the end device. Technically, the current implementation allows for any >0 value to be counted as the end device
      1.  There are other settings that can be configured if desired.
4. Setup, build, and flash project: `idf.py -p /dev/ttyUSB0 clean set-target esp32 build flash`
7. Connect Serial Connection: `idf.py -p /dev/ttyUSB0 monitor

