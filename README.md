# Car Parking System

A password-controlled car park gate written in Verilog and set up as a Vivado project for the Basys 3 FPGA board.

## How it works

The design is a five-state machine:

| State | What happens | LEDs |
|:--|:--|:--|
| Idle | Waits for a car at the entrance sensor | Both off |
| Wait for password | Gives the driver a few clock cycles to set the password | Red on |
| Wrong password | Gate stays locked until the correct password is set | Red blinking |
| Right password | Gate opens | Green blinking |
| Stop | A second car arrives while the first is passing through, so the gate locks and asks for the password again | Red blinking |

The password is two 2-bit values: `password_1 = 01` and `password_2 = 10`.

![Verilog code for the car parking system](https://github.com/user-attachments/assets/d77e2f82-8894-4bfb-8da7-7b262c153186)

Simulation waveform:

![Simulation waveform](https://github.com/user-attachments/assets/8e8b0417-d174-4866-a9ee-24e0768cd2af)

## Running it

1. Download and extract `SID_Car Parking System.7z`.
2. Open `SID_Car Parking System.xpr` in Vivado. The project was made with version 2024.2.
3. Run the simulation with `testbench.v`, or generate a bitstream for the board.

Inputs on the Basys 3:

| Signal | Control |
|:--|:--|
| `reset_n` (active low, so hold it to run) | Centre button |
| `sensor_entrance` | Left button |
| `sensor_exit` | Right button |
| `password_1` | Switches 0 and 1 |
| `password_2` | Switches 2 and 3 |

The pins assigned to `HEX_1` and `HEX_2` in `constraints.xdc` are not the Basys 3 seven-segment pins, so the display codes are only visible in simulation.

## Credit

The Verilog code and testbench come from the car parking system tutorial on [fpga4student.com](https://www.fpga4student.com/).
