# 4-Digit Digital Lock with Sequential Checking and User-Defined Password

**Digital Logic Design · Semester 3 · Nirma University · October 2026**

We built a programmable password checker using digital logic ICs, pushbuttons and LEDs. The circuit stores a four-digit code and checks the digits in sequence without a microcontroller.

**Test status.** All four positions worked independently in our Multisim tests. On the breadboard, entering `1234` produced `2244`. The green indicator responded during testing, but the hardware could not reliably store four distinct digits.

[Multisim design](simulation/lock.ms14) · [Simulation video](media/multisim.mp4) · [Breadboard video](media/bench.mp4) · [Full lab setup](media/setup.jpg)

<img src="media/prototype.jpg" width="460" alt="Powered breadboard prototype with jumper wiring and illuminated indicators">

## How the circuit works

1. **Encode a keypress.** Nine pushbuttons represent digits 1 through 9. The encoder and inverters produce a four-bit binary-coded decimal (BCD) value. For example, pressing 5 gives `0101`.
2. **Store the password.** In set mode, each keypress should write one four-bit value to the register for the current position. Four registers hold 16 bits in total.
3. **Select a digit.** In check mode, the multiplexer routes the stored digit for the current position to the comparator.
4. **Compare the input.** The comparator checks the new digit against the selected value. A green LED provides visual feedback.

## What happened on the breadboard

| Register position | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Intended digit | 1 | 2 | 3 | 4 |
| Observed digit | 2 | 2 | 4 | 4 |

The second digit appeared in both of the first two positions. The fourth appeared in both remaining positions. This matters because a test using a code such as `2244` could hide the fault.

### Next debugging test

Enter `1234` slowly in set mode. After each press, record the encoder output, the clock at each register and each register's output. After pressing 2, the first register should still read `0001` and the second should read `0010`.

- If both registers change to `0010`, trace the write signals to see why both captured the same digit.
- If the registers hold distinct values but both positions display 2, check the multiplexer inputs and select lines.

These are proposed checks. The cause of the paired readings remains unresolved.

## Repeating the simulation

Open [lock.ms14](simulation/lock.ms14) in NI Multisim and start the simulation. Use the [recording](media/multisim.mp4) to locate the controls. Set a code with four distinct digits, switch to checking mode and re-enter the code. Repeat with one digit changed and compare the LED response at that position.

## Team

| Contributor | Work |
| --- | --- |
| Divyang B. Vaishnav | Co-developed the concept and logic. Completed the Multisim design and simulation, breadboard wiring and hardware testing. |
| Jainil A. Patel | Co-developed the concept and logic. Wrote the project report. |
