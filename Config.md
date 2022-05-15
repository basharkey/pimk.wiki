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


If you want to verify that you have the correct device name run the following command then enter some keystrokes. If you selected the correct device some random characters should be outputted to the termial.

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

Configs are broken up into 4 parts:
- Remaps - Remaps one key to another
- Keybinds - Outputs key(s) when all input keys are pressed
- Layerbinds - Switch layers when input keys are pressed
- Macros - Performs an actions or command when input keys are pressed

To view all usable keycodes consult the [keymap](https://github.com/basharkey/pimk/blob/main/keymap/keymap.go).

Instead of having to specify both modifiers you can use a "Multi_mod" instead which will allow the use of either modifier for an action.

## Rebinds

Remaps a key to another key.

```
"rebinds":[
    ["A", "X"],
    ["CTRL", "META"],
    ["LEFT_SHIFT", "ALT"]
]
```

## Keybinds
```
"keybinds":[
    [["CTRL", "LEFT"], ["ALT", "LEFT"]],
    [["CTRL", "RIGHT"], ["ALT", "RIGHT"]],
    [["HOME"], ["CTRL", "A"]],
    [["END"], ["CTRL", "E"]]
]
```

## Layerbinds

Keybind used to switch between layers.
```
"layerbinds":[
[
    ["alt", "f6"], # Layerbind input key(s) list
    [
        "0",       # Layer to switch to (0, 1, 2)
        "toggle",  # Layerbind type (toggle, momentary, tap)
        "true"     # Suppress layerbind, don't include input keys in ouput (true, false)
    ]
]
```

Compressed Version
```
"layerbinds":[
    [["alt", "f6"], ["0", "toggle", "true"]],
]
```

### Types
#### Toggle
Press the input key(s) once to switch to the specified layer, press again to return to previous layer.

##### Important Note
Toggle layerbinds require a return layerbind on the layer they toggle to.

Example to toggle between layer 0 and 1 using ALT F6:
```
{
    "layerbinds":[
        [["alt", "f6"], ["0", "toggle", "true"]],
    ],
    "layerbinds":[
        [["alt", "f6"], ["1", "toggle", "true"]],
    ],
}
```

#### Momentary
Switches to the specified layer as long as the input key(s) are held down

#### Tap
Switches to the specified layer once the input key(s) are pressed

#### One Shot
Switches to the specified layer, automatically returns to previous layer after next key press

