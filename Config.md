# Config

## Config Location

### Custom

To create a config specific to a device you must name it based on the device "by-id" name. To get a list of all devices run.

```
ls -l /dev/input/by-id/

total 0
lrwxrwxrwx 1 root root 9 May 15 15:17 usb-t.m.k._PS_2_keyboard_converter-event-if01 -> ../event3
lrwxrwxrwx 1 root root 9 May 15 15:17 usb-t.m.k._PS_2_keyboard_converter-event-kbd -> ../event0
lrwxrwxrwx 1 root root 9 May 15 15:17 usb-t.m.k._PS_2_keyboard_converter-if01-event-mouse -> ../event1
lrwxrwxrwx 1 root root 9 May 15 15:17 usb-t.m.k._PS_2_keyboard_converter-if01-mouse -> ../mouse0
```

Devices that end with "event-kbd" are keyboard devices

Devices that end with "event-if00" are usually consumer devices (consumer devices can sometimes be attached to keyboards and output media keys e.g. volume up/down)


If you want to verify that you have the correct device name run the following command then enter some keystrokes. If you selected the correct device random characters should be outputted to the termial.

```
cat /dev/input/by-id/usb-t.m.k._PS_2_keyboard_converter-event-kbd
```

Once you have verified the device name create a config file for it.

```
/etc/pimk/usb-t.m.k._PS_2_keyboard_converter-event-kbd.conf
```

### Default

If a device does not have a specific config it will use the default.

```
/etc/pimk/default.conf
```

## Understanding Configs

## Layers

Layers are used to specify different virtual keyboards (similar to virtual desktops) which allows you to organize your rebinds, keybinds, and macros into different segments. For example you could use two different layers to seperate you keybinds for different operating systems.

The config below shows a simple setup with two layers. Layer 0 has no rebinds or keybinds but contains a single layerbind where F6 is used to toggle to layer 1. Layer 1 contains some rebinds and keybinds to make macOS useable :grin: as well as a layerbind to toggle back to layer 0 using F6.

To create another layer in your config you simply just have to add another key/value pair. Layers numbers are based on their index in the root array (e.g. the first layer is always 0 then 1, 2...)
```
[
    # layer 0
    {
        "rebinds": [
        ],
        "keybinds":[
        ],
        "layerbinds":[
            [["F6"], ["1", "TOGGLE", "true"]]
        ]
    },

    # layer 1
    {
        "rebinds": [
            ["CTRL", "META"],
            ["ALT", "CTRL"],
            ["META", "ALT"],
            ["CAPS_LOCK", "ESCAPE"],
            ["ESCAPE", "CAPS_LOCK"]
        ],
        "keybinds":[
	    [["CTRL", "LEFT"], ["ALT", "LEFT"]],
	    [["CTRL", "RIGHT"], ["ALT", "RIGHT"]],
            [["HOME"], ["CTRL", "A"]],
            [["END"], ["CTRL", "E"]]
        ],
        "layerbinds":[
            [["F6"], ["0", "TOGGLE", "true"]]
        ]
    }
]
```

## Layer Components

Each layer is broken up into 4 parts:
- Remaps - Remaps one key to another
- Keybinds - Pressed outputs key(s) when all input key(s) are pressed
- Layerbinds - Switch layers when input keys are pressed
- Macros - Performs an actions or command when input keys are pressed

To view all usable keycodes consult the [keymap](https://github.com/basharkey/pimk/blob/main/keymap/keymap.go).

Instead of having to specify both modifiers you can use a "Multi_mod" instead which will allow the use of either modifier for an action.

### Rebinds

Remaps one key to another.

```
"rebinds":[
    ["A", "X"],                 # rebinds A to X
    ["CTRL", "META"],           # rebinds LEFT_CTRL and RIGHT_CTRL to LEFT_META
    ["LEFT_SHIFT", "ALT"]       # rebinds LEFT_SHIFT to LEFT_ALT
]
```

### Keybinds

Presses outputs key(s) when all input key(s) are pressed.

Keybinds can be used to rebind a single input key to a single output key, however this is not recommended (use rebinds instead).

```
"keybinds":[
    [["CTRL", "LEFT"], ["ALT", "LEFT"]],        # presses LEFT_ALT and LEFT when RIGHT_CTRL and LEFT or LEFT_CTRL and LEFT are pressed
    [["HOME"], ["CTRL", "A"]],                  # presses LEFT_CTRL and A when HOME is pressed
    [["END"], ["CTRL", "E"]]                    # presses LEFT_CTRL and E when END is pressed
]
```

### Layerbinds

Switch layers when input keys are pressed.

Layerbinds are usually written as follows, however there is also an expanded version to explain each component.
```
"layerbinds":[
    [["ALT", "F6"], ["0", "TOGGLE", "true"]],
]
```

```
"layerbinds":[
    [
        ["ALT", "F6"],          # input key(s) used to switch layers
        [
            "0",                # layer to switch to (0, 1, 2...)
            "TOGGLE",           # layerbind type (TOGGLE, MOMENTARY, ONESHOT, TAP)
            "true"              # toggle to suppress the output of input keys (true, false)
        ]
    ],
]
```

Compressed Version

#### Types
##### TOGGLE

Pressing the input key(s) switches to the specified layer, pressing them again returns to previous layer.

##### Important Note

Toggle layerbinds require a return layerbind on the layer they toggle to. For example you must have a toggle layerbind on layer 0 and layer 1 to toggle between them using ALT F6:
```
{
    "layerbinds":[
        [["ALT", "F6"], ["0", "TOGGLE", "true"]],
    ],
    "layerbinds":[
        [["ALT", "F6"], ["1", "TOGGLE", "true"]],
    ],
}
```

##### MOMENTARY

Stays on the specified layer as long as the input key(s) are pressed.

##### ONESHOT

Switches to the specified layer for a single key press. Once another key is pressed you are returned to the previous layer.

##### TAP

Switches to the specified layer when the input key(s) are pressed.

### Macros
TODO
