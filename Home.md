Welcome to TinyML (EEP595) Team Overfitted Misfits project repo. This repo is a fork of ESP-WHO and will include our project code relating to the ESP32-CAM.

# Current Program/Project Behavior
The code executing has the following properties:
* It will enroll the first three faces it sees. This is just for testing and doesn't affect anything
* It will attempt to recognize any faces seen after the first 3
* It will print the information to the terminal about if the face was recognized and which ID it matched
* Button press events are 'disabled'
* Each face detected will have it's faceprint transmitted in JSON format using WiFi sockets
* Python socket server will receive faceprints, keep them in a datastructure, and compute rolling average and exponential moving average values when a face has been seen by the start node and the end node (time delta is computed and average is computed)

## JSON format
Note that the data_length should always be 512 because it is the face embeddings vector data which is stored as a `float` (or `int8` depending on quantized model) and is 512 values.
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

## Project Directories
All projects for TinyML are located in the top-level directory `tinyml-project`. Within this directory are the following projects:
1. `terminal`: this project is completely terminal based and uses the FLOAT16 quantized model.
1. `python`: this contains the python scripts that set up a socket server to receive the JSON faceprint data from the ESP devices

# Build Projects

## Instructions
Note that these instructions are the same of each of the projects listed in `tinyml-project` except for step #2 where you must replace `<project_dir>` with the actual directory of the project desired.
1. clone: `git clone --recursive git@github.com:overfitted-misfits/esp-who.git`
2. Goto project directory: `cd tinyml-project/<project_dir>`
3. Be sure to have [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/#manual-installation) installed and source it first!
4. Setup project: `idf.py set-target esp32`
5. Inspect menuconfig configurations (no change required): `idf.py menuconfig`  
    Note that I have configured the default menuconfig options to be the ones needed for our project, so there is no need to configure it
1. Do the following:
      1. Change the variable `device_id` in `tinyml-project/terminal/main/app_main.cpp` to `0` for start device or `1` for the end device. Technically, the current implementation allows for any >0 value to be counted as the end device
      1. Change the WiFI `WIFI_SSID`, `WIFI_PASS`, `HOST_IP_ADDR` (to socket server where the python script will be executing), and Auth Type (`CONFIG_ESP_WIFI_AUTH_*`) in `tinyml-project/terminal/main/wifi_task.h`. There are other settings that can be configured if desired.
5. Build: `idf.py build`
6. Flash: `idf.py flash -p /dev/ttyUSB0`
7. Serial Connection: `idf.py -p /dev/ttyUSB0 monitor
8. [NOTE]: commands 5-7 can be combined into one: `idf.py -p /dev/ttyUSB0 build flash monitor`. Sometimes the monitor fails for some reason; try just the `monitor` part again.
1. Run the Python socket server:
      1. `cd ../python/`
      1. `./communication-with-esp-wifi.py`
