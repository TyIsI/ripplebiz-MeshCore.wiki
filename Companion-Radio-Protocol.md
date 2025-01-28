## Intro

In the `examples/companion_radio` folder is a firmware project within MeshCore, for a radio to act as companion to external apps, either mobile, web or whatever.

There are two variants: USB and BLE.

Both have a simple protocol consisting of 'frames' described below, where (for simplicity) the frames are delimited by:
* For BLE - a frame is simply a single characteristic value (BLE link layer already does all the integrity checks)
* For USB - an _outbound_ frame from starts with byte 62 (ASCII **'>'**), then byte with frame length, followed by actual frame. An _inbound_ frame starts with byte 60 (ASCII **'<'**), then byte with frame length, followed by actual frame.

NOTE: _outbound_ means radio -> app. _inbound_ means app -> radio.

The companion radio essentially takes the 'server' role, and just responds to requests from the connected app (the 'client').

## App Commands/Requests

CMD_APP_START (1)

The app start command should be the _first_ request the app sends to the radio. The radio should respond with a RESP_CODE_SELF_INFO(5)

CMD_GET_CONTACTS (4)

The app sends this request to sync the contacts list. Optionally can encode a 32-bit 'since' param, where radio will only return contacts which have been modified _since_ that timestamp. The radio will send a sequence of frames: RESP_CODE_CONTACTS_START(2), RESP_CODE_CONTACT(3) .. {for each modified/new contact}, RESP_CODE_END_OF_CONTACTS(4).


