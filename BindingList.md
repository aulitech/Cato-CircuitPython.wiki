# Binding List

## User friendly Gesture names (default set):

Nod Up  
Nod Down  
Nod Right  
Nod Left  
Tilt Right  
Tilt Left  
Shake Yes  
Shake No
Circle CW  
Circle CCW

## User friendly Action names

NOTE: Future build path is to have action routines - several actions in a row

Left Click  
Right Click  
Double Click  
Left Drag  
Scroll  
Scroll_LeftRight  
Press <Some Key>  
Sleep  

## Actual Action Encoding Names - function handles

```
def button_action(self, actor:int, action: str, *buttons:hex)  
    // This is a method in Cato.py which takes as arguments:  
        @param: actor  
            An integer representing the type of object being interacted with (mouse, keyboard, and later gamepad, or other input device)
            0 --> Mouse
            1 --> Keyboard
        @param: action
            A string representing the action type to be taken by the actor
                "tap" = Press and Release
                "double_tap" = (Press Release)x2
                "press" = press (and hold)
                "release" = release (regardless of current state)
                "toggle" = press if not pressed, release if pressed
        @param: buttons
            Hex values identifying the button(s) to be pressed - find ref in adafruit_hid.KeyCode.KEYCODE
            Note: 
                holding buttons on Keyboard has MAX 5 held. Pressing more without releasing auto-releases first-most held button
```

Actor:  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 0 -> Mouse  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 1 -> Keyboard  
Action:    
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; "tap"  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; "double_tap"  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; "press"  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; "release"  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; "toggle"  
Buttons:  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Mouse (Actor 0):  
        &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 1 -> "Left Click"  
        &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 2 -> "Right Click"  
        &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 3 -> "Scroll"  
        &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; 4+ -> "Mouse Dependent Additional Buttons"  
    &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Keyboard (Actor 1):  
        &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;  https://docs.circuitpython.org/projects/hid/en/latest/_modules/adafruit_hid/keycode.html

## Internal gesture decoding - how we convert a gesture into an action

|  Gesture Name         |  Internal Value    |
| -----------------     |  ------------      |
|  None (No gesture)    |  0                 |
|  Nod Up               |  1                 |
|  Nod Down             |  2                 |
|  Nod Right            |  3                 |
|  Nod Left             |  4                 |
|  Tilt Right           |  5                 |
|  Tilt Left            |  6                 |
|  Shake Yes            |  7                 |
|  Shake No             |  8                 |
|  Circle CW            |  9                 |
|  Circle CCW           |  10                |

## Config.json "bindings" - Relevant binding set is current operation mode
```
### Config.JSON ###

    "bindings" : [
        [
            <Relevant for Operation Mode 0>
        ],
        [
            <Relevant for Operation Mode 1>
        ],
        [...]
    ]

```
|  Internal Value | Action called in code   |
| -------------   | ----------------        |
|  0              | bindings[0]             |
|  1              | bindings[1]             |
|  2              | bindings[2]             |
|  3              | bindings[3]             |
|  4              | bindings[4]             |
|  5              | bindings[5]             |
|  6              | bindings[6]             |
|  7              | bindings[7]             |
|  8              | bindings[8]             |
|  9              | bindings[9]             |
|  10             | bindings[10]            |

## Values bindings can take in Config.Json

### Button Actions

[ ["button_action", ACTOR, "tap", BUTTON] ]

ACTOR = 0 or 1  
&nbsp;&nbsp;&nbsp;&nbsp; 0 means mouse  
&nbsp;&nbsp;&nbsp;&nbsp; 1 means keyboard  

BUTTON = Mode-dependent  
&nbsp;&nbsp;&nbsp;&nbsp;          Mouse:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Left Click = 1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Right Click = 2  

&nbsp;&nbsp;&nbsp;&nbsp;          Keyboard:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        Keycodes found at https://docs.circuitpython.org/projects/hid/en/latest/_modules/adafruit_hid/keycode.html  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        e.g. "RIGHT_ARROW" is 0x4F, to select RIGHT_ARROW, use int(0x4F) = 79  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        resulting in binding entry: [ ["button_action", 1, "toggle", 79] ]   

### Misc Actions
| Verbatim Command          | Effect                                        |
| ----------                | -----                                         |
| ["noop"]                  | None: No Operation                            |
| ["quick_sleep"]           | Put Cato into Sleep Mode                      |
| ["center_mouse_cursor"]   | Center Cursor based on current screen size    |
| ["quick_calibrate"]       | Run Calibration Routine                       |
| ["_scroll"]               | Enter Scroll State                            |
| ["_scroll_lr"]            | Enter (horizontal) Scroll State (holds shift) |
| ["all_release"]           | Release all pressed MOUSE Keys                |
