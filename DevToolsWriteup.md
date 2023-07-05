# Writeup of procedural questions

## Cato File structure

```
    / (Root)      
        battery.py 
            (Py Code for reporting battery level)  
        BluetoothControl.py 
            (Py Code for managing BT Connection)
        boot.py 
            (Py Code run at Startup - sets file access option)
        Cato.py 
            (Py Code defining Cato functionalities)
        DummyBT.py 
            (Py mock of BluetoothControl - no connections - dev tool)
        imu.py 
            (Py Code - Define and Configure Gyroscope / Accel)
        main.py 
            (Py Code governing Cato behaviors)
        mode.py 
            (Py Code - utils for changing read/write internal permissions)
        StrUUIDService.py 
            (Code for governing UUID Behavior through text)
            Binds bluetooth commands to our Python
            (This is where we define the handles for the WebApp / LightBlue)
        WakeDog.py 
            (Py Code which wakes cato up and decides when to sleep)

        .env 
            (CircuitPython "Environment Variables")
            TODO: Remove - better alternatives for bluetooth config
            
        config.json
            (General Configuration Options)
            Config is read at the start of operation to define constants within Cato
            https://github.com/aulitech/Cato/wiki/ConfigurationGuide

        boot_out.txt
            Automatic output from CircuitPy setup

        "Gestures.Cato" (Or other name for file-based communications)
            File we discussed writing in Palm springs to communicate 

        /lib (libraries)
            Ignore these. They are needed to run. Contains libraries for cato operation

```

## File Communication Procedure

|Step Number|  App Behavior     | CG.TXT        | LOG.TXT       | Cato Behavior (starts comp writable)  | 
|---------- |----------         |-------------  |-----------    | ------------                          | 
|   1       |  Write CG.TXT     |   N/A         | Old Data      |                                       | 
|   2       |---------------    |---------------|---------------| ------- Reboot SELF-WRITABLE -------  | 
|   3       |                   |   empty file  | Old Data      | Collect Gesture                       | 
|   4       |                   |   empty file  | NEW Data      | Write LOG.TXT                         | 
|   5       |                   |   N/A         | NEW Data      | DELETE CG.TXT                         | 
|   6       |---------------    |---------------|---------------| ------- Reboot COMP-WRITABLE -------- | 
|   7       | Check for CG      |   N/A         | NEW Data      |                                       | 
|   8       | Read LOG.TXT      |   N/A         | New gets Old  |                                       |
|   9       | Send to Firebase  |   N/A         | Old Data      |                                       |
|   10      | Return to step 1  |   N/A         | Old Data      |                                       |


This is my understanding of the file procedure for one gesture

## Gesture Collection Procedure

## Bluetooth Anatomy (05 July)

- Advertisement Data
    - Connection Status
    - Advertised Name
    - Advertised service UUIDs
    - Raw advertisement packet

- Device Information
    - Device Address
    - Manufacturer Name String
    - Model Number String

- Generic Access
    - Device Name
    - Appearance
    - Peripheral Preferred Connection Parameters
    - Central Address Resolution

- Generic Attribute
    - Service Changed // (ignore)
    - 0000febb-(...)     // This is adafruit's family of services. Ignore.
        - adaf0100-(...)
        - adaf0200-(...)
    - adaf0001-(...) // ignore
        - adaf
        - adaf
        - adaf
    - 51ad213f-(...)     // These are Aulitech's services
        - 528ff74b-(...) // "Collect Gestures UUID" (bulk gesture collection)
        - 51ad213f-(...) // "Config UUID" (set mode, reboot etc)
        - daba249c-(...) // "Debug UUID" (debug messages printed here)

### List of available commands

- 528f ("Collect Gestures UUID")
    - Y, y
    - N, n
    - Q, q
    - S, s

- 51ad ("Config UUID")
    - SEND
    - UPDATE
    - OVERWRITE
    - SAVE
    - REBOOT
    - REBOOTRO
    - BOOTLOADER
    - CG
    - CALIBRATE

- daba ("Debug UUID")
    - read-only
    - prints debug messages from python

### LightBlue

- Open LightBlue
- Connect LightBlue to Cato (view advertising device list, find "Cato")
- 