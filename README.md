# 🔐 SecureEntry OTP: GSM-Based Two-Step Time-Limited Door Access System

An embedded systems project built on the **NXP LPC2148 (ARM7TDMI-S)** microcontroller that turns a normal PIN door lock into a **two-factor access system**.The user enters a **User ID and PIN** using a 4×4 keypad. The controller then sends a **One-Time Password (OTP)** through SMS using a **SIMCom GSM modem**. The door motor opens only when the correct OTP is entered within **60 seconds**.The owner can **BLOCK / UNBLOCK** user accounts by replying to SMS messages. A keypad-driven, password-protected **Admin Mode** allows authorized staff to change the time, mobile numbers, and PINs on site. User information and configuration are stored in an external **SPI EEPROM**.

## 📑 Table of Contents

- [1. Project Overview / Purpose](#1-project-overview--purpose)
- [2. Features and Functionality](#2-features-and-functionality)
- [3. Repository Structure](#3-repository-structure)
- [4. System Architecture (Block Diagram)](#4-system-architecture-block-diagram)
- [5. Flow Chart](#5-flow-chart)
- [6. Hardware Details](#6-hardware-details)
- [7. Pin Mapping](#7-pin-mapping)
- [8. Software Setup & Build Instructions](#8-software-setup--build-instructions)
- [9. Admin Mode — Usage Guide](#9-admin-mode--usage-guide)
- [10. Testing Instructions](#10-testing-instructions)
- [11. Troubleshooting Guidelines](#11-troubleshooting-guidelines)
- [12. Real-Time Use Cases](#12-real-time-use-cases)
- [13. Application Screenshots / Results](#13-application-screenshots--results)
- [14. Project Submission Checklist](#14-project-submission-checklist)
- [15. Author](#15-author)
## 🎯 1. Project Overview / Purpose

### Objective

A keypad PIN alone is a weak lock: PINs can be shoulder-surfed, shared, or guessed. This project implements a **low-cost, standalone embedded controller** that adds a second authentication factor — a **one-time password (OTP) delivered to the owner's mobile phone** — without requiring Wi-Fi, a server, or a smartphone application.

Only a SIM card and mobile network coverage are required.

### Business Problem Addressed

- Single-factor PIN locks can be opened by anyone who learns the PIN.
- Owners have no way to know about or stop an access attempt happening in real time.
- Administrators need a simple, on-site way to change a PIN or registered mobile number without a PC or special software.

### Scope

The system is a **single-door prototype** that:

- Stores **3 users** (`A101`, `B102`, `C103` by default), each with a 4-digit PIN, a registered mobile number, and a block flag in an external **SPI EEPROM**, so data survives power loss.
- Generates a **6-digit OTP** for every access attempt and sends it by SMS (`AT+CMGS`) through a SIMCom A76xx GSM modem using UART0.
- Runs a **60-second OTP validity window** using a hardware **1 ms Timer1 tick**. The LCD displays the countdown from **59 down to 00**, followed by **OTP EXPIRED**.
- Drives a DC motor through an **L293D**: opens for 3 seconds, pauses briefly with both motor outputs off, and closes for 2 seconds, with an interrupt-level motor failsafe.
- Reads incoming SMS messages in the background so the owner can reply with **`BLOCK <ID>`** or **`UNBLOCK <ID>`**. Blocking a user immediately cancels their pending OTP.
- Provides a **PIN-protected Admin Mode**, activated by a hardware interrupt, to set RTC time and date, change a user's mobile number or PIN, and change the admin PIN.
- Uses a **power-cut-safe EEPROM record format** with two slots, CRC, and a commit byte. A power loss during a save is designed not to lose or reset a PIN.

### Out of Scope

The following features are outside the scope of this prototype by design:

- Multiple-door access control.
- Mobile application or cloud dashboard.
- Fingerprint or RFID authentication.
- Camera-based monitoring.

The GSM modem is the only external communication channel.

## ✨ 2. Features and Functionality

| **Feature** | **Description** |
|---|---|
| **Two-Factor Access (PIN + SMS OTP)** | User ID → 4-digit PIN → 6-digit OTP received by SMS. All three must be correct before the door opens. |
| **60-Second OTP Window with Live Countdown** | The OTP is valid for 60 seconds. The LCD shows `Time Left: 59s`, counting down to `00`, then displays `OTP EXPIRED`. |
| **Remote BLOCK / UNBLOCK by SMS** | The owner replies `BLOCK A101` or `UNBLOCK A101` (any letter case). Only the registered mobile number is accepted. A block takes effect even while the user is entering the OTP. |
| **Confirmation SMS** | The owner receives a confirmation after a block/unblock operation and a success SMS after every door opening. |
| **Background SMS Receiver** | New-message notifications are read in the background. The SIM is also polled every 30 seconds to check for commands. |
| **Persistent User Database (SPI EEPROM)** | PIN, mobile number, and block flag are stored in an AT25LC512 EEPROM using **A/B slots + CRC + commit byte**, designed to protect records against power loss. |
| **Interrupt-Driven Admin Mode** | The admin switch triggers **EINT1**. The key wait is aborted, and the door cycle is allowed to finish before admin authentication begins. |
| **Separate Admin PIN** | Default admin PIN is `2580`, changeable from the menu. A normal user PIN cannot open the admin menu. |
| **Brute-Force Back-off** | Three wrong PIN attempts return the system to the ID prompt. Repeated failed sessions add an increasing delay of 5 seconds per extra session, up to 30 seconds. |
| **Door Motor Control (L293D)** | Open for 3 seconds → both inputs low for 0.1 seconds → close for 2 seconds. A Timer1 ISR failsafe forces the motor off if the main loop stalls. |
| **Real-Time Clock** | The on-chip RTC timestamps the OTP SMS and can be configured through the admin menu. |
| **Keypad Data Entry** | 4×4 matrix keypad with debounce; `C` = backspace, `D` = clear, `#` = confirm. |
| **Clear Error Messages** | Unknown ID, blocked ID, wrong PIN, wrong/expired OTP, and SMS sending errors (no SIM, modem offline, or no network) are displayed on the 20×4 LCD. |
| **Serial Programming Interface** | A DB9 UART connector is used with Flash Magic to program the board. |

---

## 📁 3. Repository Structure

The project source code is organized into separate modules for the scheduler, user database, GSM communication, keypad, LCD, RTC, SPI EEPROM, timers, and interrupt handling.

```text
Secure-Entry-OTP-GSM-Door-Access-Controller/
│
├── Applocation.c               # main() — calls Scheduler_Init_Hardware() and Run_System_Scheduler()
├── scheduler.h / scheduler.c   # Finite state machine: ID → PIN → OTP SMS → OTP entry → unlock, admin handling
├── userDB.h / userDB.c         # 3-user database, A/B EEPROM slots, CRC, block flag, lookup
├── gsm.h / gsm.c               # SIMCom driver: send OTP/alerts, background SMS receiver, BLOCK/UNBLOCK
├── uart.h / uart.c             # UART0 driver, interrupt-driven RX ring buffer, line reader
├── menu.h / menu.c             # Admin dashboard: admin PIN, set time/date, mobile, PIN
├── kpm.h / kpm.c               # 4×4 keypad scan with debounce, ReadPass(), ReadNum(), ReadStringKeypad()
├── lcd.h / lcd.c               # 20×4 HD44780 LCD driver (4-bit mode)
├── rtc.h / rtc.c               # On-chip RTC init, get/set time and date
├── spi.h / spi.c               # SPI0 master driver
├── spi_eeprom.h / spi_eeprom.c # AT25LC512 byte read/write
├── timer.h / timer.c           # Timer0 delays, Timer1 1 ms tick, OTP countdown, motor failsafe
├── eint1_sw.h / eint1_sw.c     # EINT1 admin-switch interrupt init & ISR (sets admin_flag)
├── delay.h / delay.c           # us / ms / s delay routines
├── pin_connect_block.h / .c    # Pin function select helpers
├── all_peripheral_defines.h    # Centralized pin map, bit macros, clock/baud constants
├── types.h                     # Project-wide typedefs (u8, s8, u16, u32, ...)
├── Startup.s                   # ARM7 startup / vector table / stack setup
├── *.uvproj / *.uvopt / *.sct  # Keil µVision project & scatter-load files
├── host_tests/                 # Optional PC tests (GCC): EEPROM power-loss + end-to-end simulation
└── images/                     # Block diagram, flow chart, results (this README)
```

**Note:** The repository structure above is the documented project layout. Ensure the actual filenames and folder names in your GitHub repository match it.

### Key Files at a Glance

| **File** | **Why it matters** |
|---|---|
| `scheduler.c` | The "brain" — the state machine that runs the login flow, OTP countdown display, door cycle, and admin switch handling. |
| `gsm.c` | Handles GSM communication: AT commands, OTP SMS sending, incoming SMS reading, `BLOCK` / `UNBLOCK` parsing, and error reporting. |
| `userDB.c` | Manages the three users and power-cut-safe EEPROM storage. Configure the registered mobile numbers here. |
| `menu.c` | Handles Admin Mode: admin PIN verification, time/date settings, mobile number changes, and PIN changes. |
| `kpm.c` | Keypad driver and keypad input routines. PIN entry is masked with `*`. |
| `timer.c` | Manages the 1 ms system tick, OTP countdown, delay routines, and motor failsafe. |
| `all_peripheral_defines.h` | Central location for pin assignments, clock settings, and hardware configuration constants. |

---

## 🧩 4. System Architecture (Block Diagram)

The following block diagram illustrates the overall hardware architecture of the SecureEntry OTP system. The LPC2148 microcontroller coordinates keypad input, GSM communication, EEPROM storage, LCD display, and door motor control.

![SecureEntry OTP System Architecture](images/block_diagram.png)
**Figure 1: SecureEntry OTP System Architecture**

### Signal Flow

The SecureEntry OTP system follows the signal flow described below:

**1. Inputs**
- **Admin Edit Switch:** Triggers Admin Mode through external interrupt EINT1.
- **4×4 Matrix Keypad:** Accepts user ID, PIN, OTP and admin inputs.
- **On-chip RTC:** Provides real-time clock and date information.
- **SPI EEPROM:** Stores and retrieves user database information.
- **Incoming SMS:** Receives BLOCK / UNBLOCK commands from the owner's registered mobile phone.

**2. Processing – LPC2148 Microcontroller**

The LPC2148 (ARM7TDMI-S) performs the following operations:

- Reads keypad inputs.
- Verifies the user ID and PIN.
- Generates a one-time password (OTP).
- Sends the OTP through the GSM modem.
- Runs the 60-second OTP countdown.
- Verifies the entered OTP.
- Controls the door-lock motor.
- Parses incoming SMS commands.
- Handles administrator configuration.

**3. Outputs**
- **20×4 LCD:** Displays system messages, instructions and status.
- **L293D + DC Motor:** Controls the door-lock mechanism.
- **GSM Modem:** Sends OTP and confirmation SMS messages to the owner's mobile phone.

**4. Programming Interface**
- **DB9 Serial Connector:** Provides a serial communication interface between the PC and the development board for programming and debugging.

## 🔄 5. Flow Chart

The following flowchart illustrates the end-to-end process of the SecureEntry OTP system, including the user login state machine, administrator interrupt handling, and background SMS receiver.

### System Flowchart

![SecureEntry OTP System Flowchart](images/flowchart.png)

**Figure 2: SecureEntry OTP System Flowchart**
## 🔄 6. Data Movement Summary

The following sequence explains how data moves between the keypad, LPC2148 microcontroller, GSM modem, EEPROM, LCD and door-lock motor.

1. **User Input and Verification:** The keypad input is received through `ReadStringKeypad()` / `ReadPass()`. The `scheduler.c` module looks up the user ID in `userDB.c`, checks the block flag and verifies the PIN.

2. **OTP Generation and SMS:** After a correct PIN, an OTP is generated using uptime and RTC information as seed inputs. The `gsm.c` module sends the OTP using the `AT+CMGS` command. The 60-second countdown is started through `timer.c`.

3. **OTP Verification:** The OTP entered by the user is compared with the generated OTP. The LCD countdown is updated every 250 ms while the keypad is being scanned.

4. **Door Unlocking:** After successful OTP verification, the motor performs the open → gap → close sequence. A success SMS is queued for the owner.

5. **Background SMS Processing:** `GSM_Process_Incoming_SMS_Traffic()` processes `+CMTI` notifications and polls the SIM every 30 seconds. It handles `BLOCK` / `UNBLOCK` commands from the registered number, saves the updated block flag to EEPROM and queues a confirmation SMS.

6. **Admin Mode:** The admin switch connected to EINT1 (P0.3) sets the `admin_flag` and aborts the current key wait. Once the door is idle, `RunAdminDashboard()` requests the user ID and admin PIN. Configuration changes are saved using the safe A/B EEPROM commit mechanism.

---

## 🔧 7. Hardware Details

| Component | Quantity | Role in the System | Notes |
|---|---:|---|---|
| LPC2148 (ARM7TDMI-S) Development Board | 1 | Core controller running firmware logic | `F_OSC = 12 MHz`, `CCLK = 60 MHz`, `PCLK = CCLK / 4 = 15 MHz` |
| 20×4 Character LCD (HD44780) | 1 | Displays prompts, OTP countdown, status and admin menu | 4-bit parallel interface |
| 4×4 Matrix Keypad | 1 | User ID, PIN, OTP and admin input | Port 1 |
| Push-Button Switch | 1 | Triggers Admin Mode through EINT1 | P0.3; use a pull-up resistor |
| SIMCom A76xx GSM Modem + SIM Card | 1 | Sends OTP SMS and receives BLOCK / UNBLOCK commands | UART0, 9600 baud; check module logic voltage and use suitable level shifting |
| AT25LC512 SPI EEPROM | 1 | Stores user PIN, mobile number and block flag | SPI0, Mode 3 |
| L293D Motor Driver + DC Motor | 1 | Controls the door-lock actuator | Direction controlled by IN1 / IN2 |
| DB9 Serial Connector | 1 | Provides PC-to-MCU serial communication | Used with Flash Magic |
| Power Supply | 1 + 1 | Supplies the development board and GSM module | Regulated 5 V for the board; separate suitable supply for GSM module |

### Hardware Photographs

Add photographs of the assembled hardware in the following locations:

- `images/hardware/full_setup.jpg` – Complete hardware setup.
- `images/hardware/lcd_display.jpg` – LCD displaying system status.
- `images/hardware/gsm_modem_wiring.jpg` – GSM modem connections.
- `images/hardware/door_motor.jpg` – Motor and door-lock mechanism.

---

## 🔌 8. Pin Mapping

The following pin assignments are based on the definitions in `all_peripheral_defines.h`.

| Peripheral | Function | MCU Pin |
|---|---|---|
| Admin Edit Switch | External Interrupt (EINT1) | P0.3 |
| GSM Modem | UART0 TXD0 / RXD0 | P0.0 / P0.1 |
| SPI EEPROM | SCK0 / MISO0 / MOSI0 | P0.4 / P0.5 / P0.6 |
| SPI EEPROM | Chip Select (CS) | P0.7 |
| LCD Data Bus (D4–D7) | 4-bit data | P0.10–P0.13 |
| LCD RS | Register Select | P0.17 |
| LCD EN | Enable | P0.18 |
| LCD RW | Read / Write | P0.19 |
| L293D Motor Driver | IN1 (Open) / IN2 (Close) | P0.20 / P0.21 |
| Keypad Rows (R0–R3) | Row scan | P1.16–P1.19 |
| Keypad Columns (C0–C3) | Column scan | P1.20–P1.23 |

> **Important Hardware Note:** Verify every pin assignment against the LPC2148 datasheet, board schematic and actual firmware definitions before wiring. P0.24 is not an available GPIO pin on the LPC2148. The motor inputs are defined as P0.20 and P0.21 in this pin map. If different pins are used, update the corresponding `MOTOR_IN1` / `MOTOR_IN2` definitions in `all_peripheral_defines.h` and verify pin multiplexing.

## 🛠️ 9. Software Setup & Build Instructions

### Tools Required

| Tool / Requirement | Description |
|---|---|
| **MCU** | NXP LPC2148 (ARM7TDMI-S) |
| **IDE / Toolchain** | Keil µVision (ARM) – project files (`.uvproj`, `.sct`) are included |
| **Flash Utility** | Flash Magic (via UART / DB9 serial connector) |
| **Programming Language** | Embedded C |
| **GSM Requirement** | Active SIM card with SMS service and mobile network coverage |

### Build and Flashing Steps

1. **Clone the repository** to your local system.
2. Open `GSM-Based_prog.uvproj` using Keil µVision.
3. Open `userDB.c` and replace the placeholder mobile numbers (`+91XXXXXXXXXX`) with the registered users' actual mobile numbers in the required international format (for example, `+919876543210`).
4. Build the project using **Project → Rebuild all target files**.
5. Check the build output for errors and warnings. The build should generate the required `.hex` file.
6. Connect the LPC2148 development board to the PC using the DB9 serial connection and prepare the board for ISP programming.
7. Open Flash Magic, select the correct LPC2148 device and COM port, configure the required programming settings, and load the generated `.hex` file.
8. Start the programming process and verify that Flash Magic reports successful programming.
9. Restart and power the board. After GSM modem initialization, the LCD should display:

   ```text
   SecureEntry System
   Enter User ID:
   ```

### Default Test Accounts

The following are the default credentials supplied with the project. Change them before using the system outside a controlled demonstration environment.

| User ID | Default PIN | Initial Block Status |
|---|---|---|
| `A101` | `1234` | Unblocked |
| `B102` | `5678` | Unblocked |
| `C103` | `9012` | Unblocked |
| Admin | `2580` | Default admin PIN (`DEFAULT_ADMIN_PIN` in `menu.c`) |

> **Security Note:** These are demonstration credentials. Replace the default PINs and admin PIN before deployment. Never publish real user PINs or mobile numbers in a public repository.

---

## 👨‍💼 10. Admin Mode — Usage Guide

Admin Mode allows an authorized administrator to update user details and system configuration directly through the keypad and LCD.

### Entering Admin Mode

1. Press the **Admin Edit Switch** connected to P0.3.
2. The EINT1 interrupt sets the admin request flag and aborts the current keypad wait.
3. If the door motor is running, the current door cycle finishes before the Admin Dashboard opens.
4. Enter the User ID that needs to be edited when the LCD displays `Confirm User ID:`.
5. Enter the **4-digit Admin PIN** (default: `2580`).
6. If authentication fails, the LCD displays `Auth Failure!` and applies the configured delay.
7. A normal user PIN cannot be used to access Admin Mode.

### Admin Menu Options

| Option | Function | Description |
|---|---|---|
| `1` | Set Time / Date | Opens the time and date configuration menu. |
| `2` | Set Mobile | Updates the registered mobile number for the selected user. |
| `3` | Set PIN | Changes the selected user's 4-digit PIN. |
| `4` / `D` / `C` | Exit | Returns to normal system operation. |

### Time and Date Configuration

Inside the time/date submenu:

- **Option `1` – Edit Time:** Configure hours (0–23) and minutes (0–59).
- **Option `2` – Edit Date:** Configure date (1–31) and month (1–12).
- **Option `5` – Change Admin PIN:** Updates the administrator's PIN.

### Updating a Registered Mobile Number

1. Select option `2` – Set Mobile.
2. Enter the new mobile number using digits only.
3. Enter 10–13 digits according to the configured validation.
4. Since the keypad does not have a `+` key, enter the country code without the plus symbol (example: `919876543210`).
5. Confirm the entry using `#`.
6. The updated number is saved to EEPROM.

### Changing a User PIN

1. Select option `3` – Set PIN.
2. Enter the new 4-digit PIN.
3. Re-enter the PIN for confirmation.
4. Confirm the change.
5. The LCD displays `PIN Changed OK!` when the update succeeds.

### Keypad Controls

| Key | Function |
|---|---|
| `0–9` | Enter numeric values |
| `C` | Backspace (delete the previous character) |
| `D` | Clear the current entry |
| `#` | Confirm the entered value |

During PIN entry, the LCD displays `*` characters instead of the actual digits.

### LCD Confirmation Messages

| LCD Message | Meaning |
|---|---|
| `PIN Changed OK!` | User PIN updated successfully |
| `Mobile Updated` | Registered mobile number updated |
| `Time Synchronized` | RTC time configuration completed |
| `EEPROM FAIL!` | EEPROM write operation failed |
| `Auth Failure!` | Admin authentication failed |

### Remote User Control Through SMS

The owner can remotely block or unblock registered users by sending SMS commands from the mobile number registered for that user.

| SMS Command | Result |
|---|---|
| `BLOCK A101` | Blocks user A101 and cancels any pending OTP for that user. |
| `UNBLOCK A101` | Removes the block status for user A101. |

**SMS Command Rules:**

- Commands are accepted in uppercase or lowercase.
- Commands must come from the mobile number registered for the corresponding user.
- The updated block status is saved to the external SPI EEPROM.
- A confirmation SMS is queued after processing the command.

> **Important:** The actual firmware behavior should be verified against the SMS parser, admin menu and EEPROM implementation before treating these instructions as tested system guarantees.

## 🧪 Testing Instructions

### Test Setup

1. Flash the firmware as described in [Software Setup & Build Instructions](https://github.com/ShariqueBzp/SecureEntry-OTP-GSM-Based-Two-Step-Time-Limited-Door-Access-System#-software-setup--build-instructions).
2. Insert an active SIM, connect the antenna, and register your own mobile number for user `A101` (in `userDB.c` or via Admin Mode → `2`).
3. Power the board and confirm the LCD initialises correctly and `Enter User ID:` appears.
4. Set the RTC to the correct time via Admin Mode (`1`) so the time in the OTP SMS can be checked.

### Test Case Matrix

| **#** | **Test Case** | **Steps** | **Expected Result** |
| ----- | ------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1 | Normal unlock | ID `A101`, PIN `1234`, enter the OTP received by SMS | `ACCESS GRANTED!`; motor opens \~3 s, \~0.1 s pause, closes \~2 s; success SMS received |
| 2 | OTP SMS content | Read the SMS | Contains the user ID, `hh:mm`, a 6-digit OTP, `Valid 60s`, and the BLOCK hint |
| 3 | Countdown display | Watch the LCD on the OTP screen | `Time Left` counts **59 → 00** once per second, then `OTP EXPIRED!` |
| 4 | OTP expiry | Wait 61 s without typing | `OTP EXPIRED!` and `Re-enter password`; door stays closed |
| 5 | Wrong PIN ×3 | Enter 3 wrong PINs | `WRONG PASSWORD!` twice, then `Too many errors!`; back to ID prompt; no SMS sent |
| 6 | Wrong OTP ×2 | Enter 2 wrong OTPs | `INVALID OTP!`, then `Invalid OTP twice`; back to password prompt |
| 7 | PIN length | Enter a 3-digit PIN | `Password must be exactly 4 digits`; no attempt used |
| 8 | Unknown ID | Type `A999` | `UNKNOWN USER ID!` |
| 9 | User ID with C | Type `C`,`1`,`0`,`3` | `C103` accepted (`User Verified`) |
| 10 | Remote BLOCK | SMS `BLOCK A101` from the registered phone | Confirmation SMS; next login shows `ID IS BLOCKED!` and no OTP is sent |
| 11 | BLOCK while typing OTP | Type 3 OTP digits, send `BLOCK A101`, finish the OTP | `OTP CANCELLED!!`; door stays closed |
| 12 | Remote UNBLOCK | SMS `UNBLOCK A101` | Confirmation SMS; login works again |
| 13 | Mixed-case / wrong sender | SMS `Block a101` from the registered phone; `BLOCK A101` from another number | The first is accepted; the second is ignored |
| 14 | Admin switch | Press the admin switch at the ID prompt | Admin dashboard opens immediately (`Confirm User ID:`) |
| 15 | Admin PIN check | Admin switch → ID `B102` → PIN `0000` or `5678` | `Auth Failure!` (only the admin PIN is accepted) |
| 16 | Change PIN | Admin → `3` → new PIN twice → **power-cycle** → log in | The new PIN works after reset |
| 17 | Change mobile | Admin → `2` → new number → power-cycle | OTP goes to the new number; value kept after reset |
| 18 | Set time | Admin → `1` → `1` → hour/minute | `Time Synchronized`; next OTP SMS shows the new time |
| 19 | No SIM / modem off | Remove the SIM (or power the modem off) and log in | `GSM Network Error` + reason on the LCD within \~30 s; returns to the ID prompt |
| 20 | Admin during unlock | Press the admin switch while the door is moving | The door cycle completes first, then the admin menu opens |
| 21 | Power cut during save | Cut power while saving a PIN | After reboot the **old or the new** PIN works — never the factory default |
| 22 | Keypad mashing | Press keys rapidly on every prompt | No phantom or doubled characters |

### Validation Procedure

- Compare the OTP SMS time with a reference clock.
- Time the countdown with a stopwatch: it should reach `00` after about 60 s.
- Scope or LED-check the motor inputs: forward ≈3 s, both low ≈0.1 s, reverse ≈2 s, never both high.
- Repeat the BLOCK / UNBLOCK tests for a second user to confirm the sender-number check.

### Optional PC-side tests (no hardware needed)

The `host_tests/` folder simulates the real firmware against a fake LCD, modem, EEPROM and clock (needs `gcc` and `python3`):

```bash
cd host_tests
sh run_tests.sh
```

It checks PIN persistence across power cycles, thousands of simulated power cuts during EEPROM writes, and the full login flow (normal unlock with motor timing, wrong PIN/OTP, expiry, BLOCK while typing, admin switch, silent modem).

## 🩹 Troubleshooting Guidelines

| **Symptom** | **Likely Root Cause** | **Resolution** |
|---|---|---|
| `GSM Network Error` / `SMS NOT SENT` right after the PIN | No SIM, no signal, no balance, modem not powered, or wrong UART wiring | Read the reason line on the LCD (`Modem Offline`, `No SMS Prompt`, `SMS Rejected`, …); check SIM, antenna, supply and TX/RX wiring |
| `Modem Offline` | No reply to `AT` | Check the modem power (it needs a strong 3.4–4.2 V supply), baud 9600, and that TXD0/RXD0 are crossed correctly; many A76xx modules need a **1.8 V ↔ 3.3 V level shifter** |
| OTP SMS never arrives | Wrong mobile number stored, SMS delay, or the placeholder `+91XXXXXXXXXX` is still in `userDB.c` | Set the real number in `userDB.c` or Admin Mode → `2`; test the SIM in a phone |
| `OTP EXPIRED!` every time | SMS delivery is slow (network delay eats the 60 s) | Move the antenna/improve signal; the countdown starts when the modem accepts the SMS |
| `BLOCK A101` SMS has no effect | Sent from a different number than the registered one, or wrong ID | Send it from the registered phone; check the ID spelling (case does not matter) |
| LCD shows no text / blank | Wrong RS/RW/EN/data wiring, contrast (VEE) not set | Verify against the [Pin Mapping](https://github.com/ShariqueBzp/SecureEntry-OTP-GSM-Based-Two-Step-Time-Limited-Door-Access-System#-pin-mapping); adjust the contrast potentiometer |
| LCD shows garbled characters | Power dips (GSM bursts), or `InitLCD()` interrupted | Give the GSM module its own supply and a bulk capacitor; check the board supply |
| Keypad key not detected / wrong key | Loose row/column wiring or rows/columns swapped; a key held at reset | Re-check `ROW0–ROW3 = P1.16–P1.19`, `COL0–COL3 = P1.20–P1.23`; do not hold a key while resetting (P1.20 is a reset-strap pin) |
| Admin switch does nothing | Switch not on P0.3, or no pull-up (P0.3 is an open-drain pin) | Wire the switch to P0.3 with an external pull-up and confirm `Init_EINT1()` runs |
| Motor does not move | Motor inputs not on the pins in `all_peripheral_defines.h` (P0.24 does not exist on the LPC2148) | Wire IN1/IN2 to P0.20/P0.21 or edit `MOTOR_IN1`/`MOTOR_IN2` |
| Forgot the admin PIN | PIN changed via the admin menu and not recorded | Re-flash and clear the EEPROM (a blank chip restores the default `2580`) |
| A saved PIN/mobile seems to revert | Old firmware or a failed EEPROM write | Use this firmware (A/B slots); an `EEPROM FAIL!` message means the chip/wiring needs checking |
| Board doesn't respond to Flash Magic | Not in ISP mode, wrong COM port / baud | Re-check the ISP jumper, the COM port in Device Manager and the DB9 cable |

---

## 🌍 Real-Time Use Cases

1. **Homes and Apartments** — A door or gate that needs a one-time code on the owner's phone each time, even if the PIN leaks.
2. **Hostels, Labs and Offices** — Restricted rooms where the owner/warden must approve each entry and can block an account from anywhere by SMS.
3. **Server Rooms and Equipment Cabinets** — Two-factor access without network infrastructure.
4. **Lockers and Cash Boxes** — Low-cost locker locks with remote blocking of lost credentials.
5. **Remote / Offline Sites** — Farms, pump houses and workshops with mobile coverage but no internet.
6. **Embedded Systems Teaching Aid** — Demonstrates GSM AT commands, interrupt-driven UART, keypad/LCD interfacing, SPI EEPROM data integrity, timers and state-machine design in one project.

---

## 📸 Application Screenshots / Results

The composite below shows the LCD screens of the running firmware: login prompts, OTP entry with the 59 → 00 countdown, the access-granted, wrong-OTP, blocked, expired and GSM-failure screens, a remote-block cancellation, and the admin PIN and menu screens.

![Results overview][system_overview_all](https://private-user-images.githubusercontent.com/168450180/706456919-8d746be9-09bc-4b2e-8ffe-c8108c842baa.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWJ1cy5jb20iLCJhdWQiOiJyYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5NSIsImV4cCI6MTc5ODAyMTM3MCwibmJmIjoxNzk4MDIxMDcwLCJwYXRoIjoiLzE2ODQ1MDE4MC83MDY0NTY5MTktOGQ3NDZiZTktMDliYy00YjJlLThmZmUtYzgxMDhjODQyYmFhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWTk9EWUxTQTUzUFFLNFpBJTIyMDI2MTIyMyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMjNUMTAxNzUwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZDM0ODJmYzh lODYwM2Q3MDM1YWYwMzdkZTJhNzJkZDRjOThiMDc3Yjg1ODlhNTg2YzU0M2JlMDcxNWM1NmFkYSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJG cG5nIn0.IRg3X1nc28KOtHI3eisKiSRb5i6Jh7pn-U9-IBnszYA)

> 📷 The image above is rendered from the exact screen strings in `scheduler.c`, `menu.c` and `gsm.c`. **Replace it with photographs or Proteus screenshots of your running hardware** (`images/results/`), and add the received SMS screenshot (OTP + BLOCK confirmation).


### 🗺️ Visual Validation Reference

| **Screen in the composite** | **System State** |
|---|---|
| **1** | Idle — `Enter User ID:` |
| **2** | ID accepted — PIN entry masked with `*` |
| **3** | PIN correct — OTP SMS is being sent |
| **4** | OTP entry with the live countdown (59 → 00) |
| **5** | Correct OTP — `ACCESS GRANTED!`, motor opening |
| **6** | Wrong OTP |
| **7** | Blocked user — `ID IS BLOCKED!` |
| **8** | OTP not entered in 60 s — `OTP EXPIRED!` |
| **9** | SMS could not be sent — GSM error with reason |
| **10** | Owner blocked the account by SMS while the OTP was being typed |
| **11 / 12** | Admin PIN prompt and the Admin Menu |

---

## ✅ Project Submission Checklist

As per the assigned project workflow, before submitting the GitHub repository link on the student portal, confirm:

- [ ] Project implemented and tested on real hardware within the given time frame.
- [ ] Repository includes all source files (`.c` / `.h`) and the Keil project (`.uvproj` / `.sct`).
- [ ] Repository includes system architecture details (block diagram + flow chart, as above).
- [ ] Repository includes hardware images/demo video.
- [ ] README file (this file) is complete and accurate, covering overview, features, structure, testing, troubleshooting, diagrams, use cases, and results.
- [ ] Real mobile numbers are set in `userDB.c` (do not commit personal numbers to a public repository).
- [ ] GitHub repository link submitted through the student login portal.
- [ ] Ready for hardware verification, GitHub review, and explanation/viva.
- [ ] Any modification requests from the review process are addressed and resubmitted.
- [ ] Final evaluation completed within the assigned project duration.
