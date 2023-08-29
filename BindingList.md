# Binding List

## Gesture names (default set):
| Gesture       | Int Value
| -             | -         
| None          | 0         
| Nod Up        | 1           
| Nod Down      | 2           
| Nod Right     | 3           
| Nod Left      | 4           
| Tilt Right    | 5           
| Tilt Left     | 6         

## Available Bindings

|Binding Name                   | Format in Config                              | Usage Details                                                                                     |
|---                            |------                                         | -------------                                                                                     |
|noop                           | \["noop"\]                                    | "No operation" Do nothing                                                                         |
|quick_sleep                    | \["quick_sleep"\]                             | Cato in sleep mode - tap wake                                                                     |
|pointer_sleep                  | \["pointer_sleep"\]                           | Cato in pointer sleep - gesture wake                                                              |
|quick_calibrate                | \["quick_calibrate"\]                         | Cato runs calibration - drift removal                                                             |
|dwell_click                    | \["dwell_click", BUTTON, CANCEL_THS\]         | Routine: move cursor, tap \<BUTTON\> on dwell; Tilt at CANCEL_THS speed to cancel                 |
|scroll                         | \["_scroll"\]                                 | Routine: freeze cursor, looking up/down causes scroll motion, looking l/r cancels                 |
|scroll_lr                      | \["_scroll_lr"\]                              | Routine: freeze cursor, looking up/down causes (horizontal) scroll motion, looking l/r cancels    |
|button_action                  | \["button_action", ACTOR, ACTION, BUTTON\]    | See Below, also Configuration Guide                                                               |

## Button Actions

A button action entry in config has the following format:
    ["button_action", ACTOR, ACTION, BUTTON]

To interpret that, "button_action" is the command to be bound, and the following entries in the list are modifier that determine what action gets taken

### ACTOR: Define Keyboard vs Mouse vs (COMING SOON, gamepad etc.)

replace "ACTOR" with one of:  

    0 --> mouse  
    1 --> keyboard  

### ACTION: defines executed procedure on specified button

replace "ACTION" with one of:

    "tap" -----------------------> quick press and release  
    "double_tap" ----------------> double (press, release)  
    "press" ---------------------> press-and-hold  
    "release" -------------------> release  
    "toggle" --------------------> press if released, release if held  
    "hold_until_idle" -----------> holds until user mouse movement triggers idle detection  
    "hold_until_sig_motion" -----> holds until user mouse movement triggers significant motion detection  

### BUTTON: define the target key for the button action
    Mouse: If ACTOR is 0, then these are the bindings
        Left Click = 1  
        Right Click = 2  

    Keyboard: However, If Actor is 1, then the bindings are best described by a dedicated list located at an external site
        [External site for Keycode](https://docs.circuitpython.org/projects/hid/en/latest/api.html#adafruit_hid.keycode.Keycode)
