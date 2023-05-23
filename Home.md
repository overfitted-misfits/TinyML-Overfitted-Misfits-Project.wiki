Welcome to TinyML (EEP595) Team Overfitted Misfits project repo. This repo is a fork of ESP-WHO and will include our project code relating to the ESP32-CAM.

# Build Project
1. clone: `git clone --recursive git@github.com:overfitted-misfits/esp-who.git`
2. Goto project directory: `cd tinyml-project`
3. Be sure to have [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/#manual-installation) installed and source it first!
4. Setup project: `idf.py set-target esp32 menuconfig`
    Note that I have configured the default menuconfig options to be the ones needed for our project, so there is no need to configure it
5. Inspect menuconfig configurations (no change required): `idf.py menuconfig`
5. Build: `idf.py build`
6. Flash: `idf.py flash -p /dev/ttyUSB0`
7. Serial Connection: `idf.py -p /dev/ttyUSB0 monitor
8. [NOTE]: commands 5-7 can be combined into one: `idf.py -p /dev/ttyUSB0 build flash monitor`. Sometimes the monitor fails for some reason; try just the `monitor` part again.

# Current Program/Project Behavior
The code executing has the following properties:
* It will enroll the first three faces it sees and print their 512 vectors (faceprint/embedding)
* It will attempt to recognize any faces seen after the first 3
* It will print the information to the terminal about if the face was recognized and which ID it matched
* Cannot detect multiple faces for some reason right now
* Butten press events are 'disabled'