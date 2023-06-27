# Configuring Cato

## Web App Guide

Under Contstruction

## Manual Configuration

To configure cato manually (interim / dev solution)

1. Attah Cato to Computer by USB-C Cable (Should attach as Mass Storage Device)

2. Open file "Config.json"

Config.json: 

    {
        "mouse" : {
            "idle_thresh"   : 6.0,
            "min_run_cycles": 30,
            "idle_duration" : 25,
            "scale"         : 1.2,
            "slow_thresh"   : 20.0,
            "fast_thresh"   : 100.0,
            "slow_scale"    : 0.3,
            "fast_scale"    : 2.5
        },

        "screen_size" : [1920, 1080],

        "battery" : {
            "low" : 22100,
            "high": 30950
        },

        "operation_mode" : 0,

        "st_matrix" : [
            [
                [   "noop",                        "noop",                 "noop"          ],
                [   "right_click",                 "to_idle",              "to_idle"       ], 
                [   "left_click",                  "left_click",           "press_enter"   ], 
                [   "_scroll",                     "noop",                 "noop"          ], 
                [   "_wait_for_motion",            "noop",                 "noop"          ], 
                [   "_scroll_lr",                  "noop",                 "noop"          ], 
                [   "_scroll_lr",                  "noop",                 "noop"          ], 
                [   "double_click",                "noop",                 "noop"          ], 
                [   "_wait_for_motion",            "noop",                 "noop"          ],
                [   "center_mouse_cursor",         "noop",                 "noop"          ],
                [   "center_mouse_cursor",         "noop",                 "noop"          ]
            ],
            [
                [   "noop"  ],
                [   "up"    ],
                [   "down"  ],
                [   "left"  ],
                [   "right" ],
                [   "noop"  ],
                [   "noop"  ],
                [   "enter" ],
                [   "esc"   ],
                [   "meta"  ],
                [   "noop"  ],
                [   "noop"  ],
                [   "noop"  ]
            ]
        ],

        "turbo_rate" : [1, 0.2, 0.9],

        "gesture_window" : 1.2,
        "gesture_length" : 76,
        "min_gesture_threshold" : 200,
        "confidence_threshold" : 0.70
    }

## Mouse Config Settings

Under "Mouse" there are several control parameters.

"idle_thresh"   : Speed (degrees/sec) below which Cato considers user motion "idle"
"min_run_cycles": Minimum Number of Cycles For Mouse Pointer Operation (at 104 Hz)
"idle_duration" : Number of Cycles of Consecutive Idle State before transitioning to gesture detection
"scale"         : Absolute, high-level multiplier on mouse cursor speed.
"slow_thresh"   : Speed Floor (degrees / second) for dynamic mouse scaling
"fast_thresh"   : Speed Ceiling (degrees / second) for dynamic mouse scaling
"slow_scale"    : Multiplier Floor - Reduce Cursor Speed @slow head movement
"fast_scale"    : Multiplier Ceiling - Increase Cursor speed when head movement is fast

Dynamic Mouse Scaling:

Cursor speed (before your computer's settings) is calculated as 

PixelsToMove = (Your Speed) * (Scale) * (Dynamic Scale)

Scale is set in config, dynamic scale is CONTROLLED in config but depends on your speed as:

    Dynamic Scale = 
        slow_scale if yourSpeed <= slow_thresh
        linear interpolation slow->fast depending on current speed.
        fast_scale if yourSpeed >= fast_thresh

## Screen Size

In order to effectively center the cursor and scale movement for high-res screens, Cato uses your screen resolution as input in config

## Battery

DEV ONLY DO NOT TOUCH (adc values corresponding to 1% and 99% charge on our batteries)

## Operation Mode
    Operation Modes:
        0:  Mouse + Gesture
        1:  Remote Mode (TV)
        2:  Forever Pointer (only pointer)
        3:  Forever Clicker (only clicker - tap detect)
    
While other numbers are supported, they are currently used as experimental dev tools only

## Configuring Commands

The large matrix "st_matrix" defines the linking between the Names of programmed Cato behaviors and the index of various gestures.

With our current (27 June 2023) gesture model, the rows are bound as follows:

| Row Number    | Gesture       |
| -----------   | -----------   |
| 0             | None/Misread  |
| 1             | Nod Up        |
| 2             | Nod Down      |
| 3             | Nod Right     |
| 4             | Nod Left      |
| 5             | Roll Right    |
| 6             | Roll Left     |
| 7             | "Yes"         |
| 8             | "No"          |
| 9             | Circle CW     |
| 10            | Circle CCW    |

Only the first column of st_matrix is currently available to users.

The second entry in st_matrix is an entirely different set of gesture mappings which is used in remote mode.

## Remote Mode Turbo Entry

In remote mode, we have designed a feature for scrolling through lists by repeatedly pressing an arrow key.

When a directional command is input, Cato enters a loop, inputting the command repeatedly until the user shakes their head to cancel.

The configuration of this is in the format [Initial Delay, Minimum Input Separation, Fraction to Change Input separation by per input]

## Gesture Parameters

Gesture Window = Time in seconds that Cato will observe to find a gesture

Gesture Length = Number of IMU samples in a single gesture

Min Gesture Threshold = Minimum Speed (Deg/Sec) required to have motion recognized as a gesture

Confidence Threshold = Minimum Confidence Level for Machine Learning Model to output bluetooth command of interpreted gesture