"\x05\x0c" // Usage Page (Consumer)  
"\x09\x01" // Usage (Consumer Control)  
"\xa1\x01" // Collection (Application)  
"\x85\x02" // Report ID (2)  
"\x05\x0c" // Usage Page (Consumer)  
"\x15\x00" // Logical Minimum (0)  
"\x25\x01" // Logical Maximum (1)  
"\x75\x01" // Report Size (1)  
"\x95\x07" // Report Count (7)  
"\x09\xb5" // Usage (Scan Next Track)     0000 0001 1  
"\x09\xb6" // Usage (Scan Previous Track) 0000 0010 2  
"\x09\xb7" // Usage (Stop)                0000 0100 4  
"\x09\xcd" // Usage (Play Pause)          0000 1000 8  
"\x09\xe2" // Usage (Mute)                0001 0000 16  
"\x09\xe9" // Usage (Volume Inc)          0010 0000 32  
"\x09\xea" // Usage (Volume Dec)          0100 0000 64  
"\x81\x02" // Input (Variable)  
"\x95\x01" // Report Count (1)  
"\x81\x01" // Input (Constant)  
"\xc0" // End Collection  
  
  
"\x09\xb5" // Usage (Scan Next Track)     0000 0001 1  
  
\x09 - Hex usage descriptor  
\xb5 - Scan Next Track hex usage ID obtained from consumer page of [USB HID usage tables](https://usb.org/sites/default/files/hut1_3_0.pdf)  
000 0001 - Binary representation of HID packet key value  
1 - Decimal representation of HID packet key value  
  
Consumer HID packet  
[2, 0] 2 byte array of decimal values  
  
2 - Report ID, specifies that this is the second device  
0 - Key value (ie. 1 to send Scan Next Track)  
  
  
Unlike a keyboard device, the decimal value you must send to press the key is based on the order of the keys.  
For the first key you send bit 0 = 0000 0001 = decimal 1  
For the second key you send bit 1 = 0000 0010 = decimal 2  
And so on  
  
Just be sure you are converting the binary data to the correct format, for pimk this is decimal as the HID packet is a byte array of decimal values  
  
"\x09\xb5" // Usage (Scan Next Track)     0000 0001 1  
"\x09\xb6" // Usage (Scan Previous Track) 0000 0010 2  
"\x09\xb7" // Usage (Stop)                0000 0100 4  
"\x09\xcd" // Usage (Play Pause)          0000 1000 8  
"\x09\xe2" // Usage (Mute)                0001 0000 16  
"\x09\xe9" // Usage (Volume Inc)          0010 0000 32  
"\x09\xea" // Usage (Volume Dec)          0100 0000 64  
