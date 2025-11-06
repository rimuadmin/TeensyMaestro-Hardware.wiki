### Affected PCBs
This correction applies to revision 3 of the PCB. Revision 3 PCBs can be identified by the text "Rev 3 : 07-27-2025" printed on the rear side of the board.

### Problem:
The pull-up resistors R1, R2, R3 and R4 are pulling up to 5v instead of 3.3v. The Teensy 4.1 does not tolerate GPIO input voltages this high so there is a risk of Teensy 4.1 failure.

### Solution:
Remove R1, R2, R3 and R4 from the PCB. Replace the capacitors C9, C10, C25 and C26 with 1nF capacitors.

In this picture, R1-R4 have been removed and C9, C10, C25 and C26 have been replaced:
![20251103_192300](https://github.com/user-attachments/assets/c2bd8fb8-3cbc-47e0-b57a-f692db7c47de)

### Explanation
The resistors, R1, R2, R3 and R4 and C9, C10, C25 and C26 are used for pulling each GPIO high and debouncing the incoming encoder pulses. The Teensy Maestro firmware already enables internal pull up resistors for these GPIO pins, so we can remove R1, R2, R3 and R4 and rely on the internal pull-ups. However, in order to adjust the time constant of the debounce RC circuit, we have to replace C9, C10, C25 and C26.

Thanks Jonathan (G4LVV) for this simple solution.

