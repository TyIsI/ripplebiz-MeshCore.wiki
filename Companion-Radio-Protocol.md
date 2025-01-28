In the examples/companion_radio folder is a firmware project within MeshCore, for a radio to act as companion to external apps, either mobile, web or whatever.

There are two variants: USB and BLE.

Both have a simple protocol consisting of 'frames' described below, where (for simplicity) the frames are delimited by:
* For BLE - a frame is simply a single characteristic value (BLE link layer already does all the integrity checks)
* For USB - an _outbound_ frame from starts with byte 62 (ASCII '>'), then byte with frame length, followed by actual frame. An _inbound_ frame starts with byte 60 (ASCII '<'), then byte with frame length, followed by actual frame.

NOTE: _outbound_ means radio -> app. _inbound_ means app -> radio.
