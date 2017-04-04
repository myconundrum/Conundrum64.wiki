Using this to test out functionality in the emulator:
https://www.gamedev.net/blog/949/entry-2249931-a-c64-game/

Bugs found so far from this:


(1) Improperly managing memory access from VICII.

(2) Needed to implement joystick mapping

(3) Not properly managing bank address in vic. 

(4) Sprites rendering 8 pixels too far to the right.

(5) Implemented PAL/NTSC mode timing (mostly, still work to do)

(6) Re-implemented clock synchronization between cpu/gpu (and other components) to deal with observed jitter.

