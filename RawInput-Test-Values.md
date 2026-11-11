# N4Pro RawInputData

## Push Button

- 左上から右に５つ

```powershell
$ mise exec -- uv run opendeck run examples/buttons.json --debug
opendeck: DEBUG: Loading StreamDock SDK from C:\prog\OpenDeck\vendor\streamdock-sdk
opendeck: DEBUG: Enumerating N4 Pro devices
opendeck: DEBUG: Selected N4 Pro index=0 serial='494900780F32'
opendeck: DEBUG: Opening N4 Pro
opendeck: DEBUG: SDK open completed; initializing N4 Pro
opendeck: DEBUG: SDK initialization completed; firmware='V4.N4 Pro E.02.010'
opendeck: Waiting for N4 Pro input; press Ctrl+C to exit.
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 01 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_11: 11>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=1 input=1 SDK=11
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_11: 11>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=1 input=1 SDK=11
opendeck: DEBUG: Recognized input: primary
{"input": "primary", "status": "done", "detail": "pid=33768"}
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 02 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_12: 12>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=2 input=2 SDK=12
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_12: 12>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=2 input=2 SDK=12
opendeck: DEBUG: Recognized input: secondary
{"input": "secondary", "status": "unassigned", "detail": ""}
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 03 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_13: 13>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=3 input=3 SDK=13
opendeck: DEBUG: Ignoring unmapped button: 3
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_13: 13>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=3 input=3 SDK=13
opendeck: DEBUG: Ignoring unmapped button: 3
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 04 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_14: 14>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=4 input=4 SDK=14
opendeck: DEBUG: Ignoring unmapped button: 4
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_14: 14>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=4 input=4 SDK=14
opendeck: DEBUG: Ignoring unmapped button: 4
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 05 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_15: 15>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=5 input=5 SDK=15
opendeck: DEBUG: Ignoring unmapped button: 5
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_15: 15>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=5 input=5 SDK=15
opendeck: DEBUG: Ignoring unmapped button: 5
opendeck: DEBUG: Closing N4 Pro
opendeck: DEBUG: N4 Pro closed
```

- 左下から右に５つ

```powershell
$ mise exec -- uv run opendeck run examples/buttons.json --debug
opendeck: DEBUG: Loading StreamDock SDK from C:\prog\OpenDeck\vendor\streamdock-sdk
opendeck: DEBUG: Enumerating N4 Pro devices
opendeck: DEBUG: Selected N4 Pro index=0 serial='494900780F32'
opendeck: DEBUG: Opening N4 Pro
opendeck: DEBUG: SDK open completed; initializing N4 Pro
opendeck: DEBUG: SDK initialization completed; firmware='V4.N4 Pro E.02.010'
opendeck: Waiting for N4 Pro input; press Ctrl+C to exit.
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 06 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_6: 6>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=6 input=6 SDK=6
opendeck: DEBUG: Ignoring unmapped button: 6
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_6: 6>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=6 input=6 SDK=6
opendeck: DEBUG: Ignoring unmapped button: 6
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 07 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_7: 7>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=7 input=7 SDK=7
opendeck: DEBUG: Ignoring unmapped button: 7
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 07 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_7: 7>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=7 input=7 SDK=7
opendeck: DEBUG: Ignoring unmapped button: 7
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 08 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_8: 8>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=8 input=8 SDK=8
opendeck: DEBUG: Ignoring unmapped button: 8
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 08 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_8: 8>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=8 input=8 SDK=8
opendeck: DEBUG: Ignoring unmapped button: 8
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 09 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_9: 9>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=9 input=9 SDK=9
opendeck: DEBUG: Ignoring unmapped button: 9
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_9: 9>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=9 input=9 SDK=9
opendeck: DEBUG: Ignoring unmapped button: 9
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 0a 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_10: 10>, knob_id=None, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=10 input=10 SDK=10
opendeck: DEBUG: Ignoring unmapped button: 10
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 0a 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_10: 10>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=10 input=10 SDK=10
opendeck: DEBUG: Ignoring unmapped button: 10
opendeck: DEBUG: Closing N4 Pro
opendeck: DEBUG: N4 Pro closed
```

## Touchable Display

- スワイプとタッチ

```powershell
$ mise exec -- uv run opendeck run examples/buttons.json --debug
opendeck: DEBUG: Loading StreamDock SDK from C:\prog\OpenDeck\vendor\streamdock-sdk
opendeck: DEBUG: Enumerating N4 Pro devices
opendeck: DEBUG: Selected N4 Pro index=0 serial='494900780F32'
opendeck: DEBUG: Opening N4 Pro
opendeck: DEBUG: SDK open completed; initializing N4 Pro
opendeck: DEBUG: SDK initialization completed; firmware='V4.N4 Pro E.02.010'
opendeck: Waiting for N4 Pro input; press Ctrl+C to exit.
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 00 01 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 00 2e 00 4b 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 00 2e 00 4b 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 00 2e 00 4b 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 00 2e 00 4b 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 40 00 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.BUTTON: 'button'>, key=<ButtonKey.KEY_1: 1>, knob_id=None, dip_id=None, direction=None, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: N4 Pro button input: report=64 input=11 SDK=1
opendeck: DEBUG: Ignoring unmapped button: 11
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 00 01 02 aa 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 aa 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 90 00 2e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 7a 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 59 00 32 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 3f 00 33 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 02 16 00 34 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 f1 00 34 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 ae 00 34 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 8d 00 34 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 6b 00 33 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 52 00 31 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 3f 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 2f 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 41 52 58 00 00 00 01 1d 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 39 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.SWIPE: 'swipe'>, key=None, knob_id=None, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.SWIPE
opendeck: DEBUG: Closing N4 Pro
opendeck: DEBUG: N4 Pro closed
```

## Rotate Button with Push Events

```powershell
$ mise exec -- uv run opendeck run examples/buttons.json --debug
opendeck: DEBUG: Loading StreamDock SDK from C:\prog\OpenDeck\vendor\streamdock-sdk
opendeck: DEBUG: Enumerating N4 Pro devices
opendeck: DEBUG: Selected N4 Pro index=0 serial='494900780F32'
opendeck: DEBUG: Opening N4 Pro
opendeck: DEBUG: SDK open completed; initializing N4 Pro
opendeck: DEBUG: SDK initialization completed; firmware='V4.N4 Pro E.02.010'
opendeck: Waiting for N4 Pro input; press Ctrl+C to exit.
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 a1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 37 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_PRESS: 'knob_press'>, key=None, knob_id=<KnobId.KNOB_1: 'knob_1'>, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_PRESS
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 51 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 51 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 51 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 51 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 51 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 35 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_PRESS: 'knob_press'>, key=None, knob_id=<KnobId.KNOB_2: 'knob_2'>, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_PRESS
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 91 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 91 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 91 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 91 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 91 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 33 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_PRESS: 'knob_press'>, key=None, knob_id=<KnobId.KNOB_3: 'knob_3'>, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_PRESS
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 71 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_ROTATE: 'knob_rotate'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=<Direction.RIGHT: 'right'>, state=0, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_ROTATE
opendeck: DEBUG: SDK raw input: length=512 prefix=41 43 4b 00 00 4f 4b 00 00 36 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
opendeck: DEBUG: SDK decoded input: InputEvent(event_type=<EventType.KNOB_PRESS: 'knob_press'>, key=None, knob_id=<KnobId.KNOB_4: 'knob_4'>, dip_id=None, direction=None, state=1, x=None, y=None, raw_data=None)
opendeck: DEBUG: Ignoring non-button input: EventType.KNOB_PRESS
opendeck: DEBUG: Closing N4 Pro
opendeck: DEBUG: N4 Pro closed
```