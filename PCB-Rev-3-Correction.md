### :jigsaw: Affected PCBs
This correction applies to PCB Revision 3, identifiable by the text "Rev 3 : 07-27-2025" printed on the rear side of the board.

### :warning: Problem:
- The pull-up resistors R1, R2, R3 and R4 pull up to 5V instead of 3.3V. 
- The Teensy 4.1 does not tolerate 5V on it's GPIOs, posing a risk of permanent damage.

### :hammer_and_wrench: Solution:
- Remove resistors R1, R2, R3, R4 from the PCB. 
- Replace the capacitors C9, C10, C25, C26 with 1nF capacitors.

In the image below, R1-R4 have been removed (red boxes) and C9, C10, C25 and C26 replaced (blue boxes):

![20251103_192300](https://github.com/user-attachments/assets/c2bd8fb8-3cbc-47e0-b57a-f692db7c47de)

### :books: Explanation
R1–R4 and C9, C10, C25, C26 form RC debounce circuits and pull each encoder GPIO high.
However, the Teensy Maestro firmware already enables internal pull-ups on these pins.
To avoid overvoltage and maintain proper debounce behavior:
- External pull-ups (R1–R4) are redundant and unsafe → remove them.
- Capacitors (C9, C10, C25, C26) must be adjusted to 1nF to preserve the RC time constant

Interestingly, this change improves tuning performance: the encoders now support a higher top speed while maintaining stable behavior.

### :pray: Acknowledgment
Thanks to Jonathan (G4LVV) for identifying and validating this elegant fix


