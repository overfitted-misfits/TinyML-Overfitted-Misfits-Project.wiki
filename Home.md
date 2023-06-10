Welcome to TinyML (EEP595) Team Overfitted Misfits project repo. This repo is a fork of ESP-WHO and will include our project code relating to the ESP32-CAM. The code is originally forked from [Espressif's ESP-WHO](https://github.com/espressif/esp-who) repo. To read the report associated with this project, see [here](https://docs.google.com/document/d/1O9_AuWRwwLX9VsnUjl67EnkJTKhnrq76i84cd50-Urw/edit?usp=sharing).

# Project Directories
All projects for TinyML are located in the top-level directory `tinyml-project`. Within this directory are the following projects:
1. `terminal`: this is the ESP32-CAM TinyML project and is completely terminal-based.
1. `python`: this contains the Python scripts that run on a Linux server (such as a Raspberry Pi) that set up a socket server to receive the JSON faceprint data from the ESP devices.

# Build & Run Project
## Host WiFi & Start Server
All the ESPs connect to a WiFi network and to a socket server. Note that port 40000 is used for the TCP connection.
1. Create a WiFi network with SSID `manjaro-hosted`, no password (authentication should be open network), and host IP of `10.42.0.1`.
   * To change the SSID/password information, go to file `tinyml-project/terminal/main/wifi_task.h` and change the `WIFI_SSID`, `WIFI_PASS`, `HOST_IP_ADDR` (to socket server where the python script will be executing), and Auth Type (`CONFIG_ESP_WIFI_AUTH_*`). 
1. Start the Python socket server (must be done before powering-on the ESPs!):
      1. `cd tinyml-project/python/`
      1. `./communication-with-esp-wifi.py`

## ESP32-CAM Build & Flash

Two ESP32-CAMs are required to run the project in addition to a device that hosts a WiFi network. The WiFi network SSID, password, authentication type, and IP address must be known and configured (see `Start Server` section). A Linux device with Python3 is also needed to run the socket server (which must be running before the ESPs are flashed/powered on due to Python issues in the socket server (a Python problem rather than a project code issue)).

The first ESP must have a device ID of `0`, and the second device must have an ID of `1` set in the code.

1. clone project: `git clone --recursive git@github.com:overfitted-misfits/TinyML-Overfitted-Misfits-Project.git`
2. Be sure to have [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/#manual-installation) installed and source it first!
3. Go to ESP32-CAM project directory: `cd tinyml-project/terminal/`
4. Edit WiFi Settings: in `tinyml-project/terminal/main/wifi_task.h` as needed
4. Setup project: `idf.py clean set-target esp32`
5. Optionally inspect menuconfig configurations (no change required): `idf.py menuconfig`  
    Note that I have configured the default menuconfig options to be the ones needed for our project, so there is no need to configure it.
4. Plug the ESP32-CAM into your computer (USB port) and determine the device file (i.e., `/dev/ttyUSB0` on Linux with no other serial USB devices plugged in)
5. Build and flash project for ESP `0` (start device): `idf.py -p /dev/ttyUSB0 build flash`
6. Unplug the ESP and plug in the 2nd ESP32-CAM device
6. Edit `tinyml-project/terminal/main/app_main.cpp` by changing the `device_id` variable to `1` (for the end device)
7. Build and flash project for ESP `1` (end device): `idf.py -p /dev/ttyUSB0 build flash`
8. Power on both ESPs and watch them connect to the WiFi server!
7. You can connect to the ESP32-CAM's serial connection to see the ESP debug prints by running the command `idf.py -p /dev/ttyUSB0 monitor`

# Current Program/Project Behavior
The ESP code executing has the following properties:
* Will connect to a WiFi network
* Will detect all faces in an image and then produce faceprints/embeddings of 512 vectors for each
* Each faceprint will be transmitted over port 40000 in a JSON string format to a socket server (see the JSON Format section)

The Python code has the following properties:
* Python socket server will receive faceprints in JSON format
* Will store faceprints in a Python map (hash table) with the nanosecond timestamp they were received as the key
* Will keep track of which device (start or end device/ESP) send each faceprint
* Will compute face similarity for each faceprint received with each stored in the data structure and will appropriately add the face (fi from device 0 and no duplicates exist in the data structure) or remove the faceprint if there is a match in the data structure and the faceprint was received from device 1 (end device)
* If a face match was found in data structure for face received from the end device, will compute the rolling average and exponential moving average values (time delta is computed and the average is computed)

## JSON Format
Note that the `data_length` should always be 512 for our project because of the ML Model used. Depending on the quantized model, the face embedding vector data is stored as a `float` (or `int8`). For our project, it's always of type `float`.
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
