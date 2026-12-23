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
