---
title: Individual Block Diagram
tags:
- EGR 304
- UI Board
---

## Overview
This block diagram shows the user interface board designed by Duotao Gao for the GripRx project of Team 103. The Microchip PIC18F57Q43 Curiosity Nano reads the start/stop, up and down buttons and generates sound feedback through the DAC, volume control, an MCP6004 inverting amplifier, and a speaker. The user interface board is connected to the force gauge board via the J1 connector using UART, UI_RUN signals and the common ground. The proposed power supply scheme is a 9V wall-plug power supply and a 5V linear voltage regulator. Component selection and electrical parameters will be verified during the detailed design stage.




## Block Diagram 

![Team103_UI_Board_Duotao.drawio](block-diagram.png)

The editable source of block diagram is available as [here](<block-diagram.drawio>) and the source and image together as [here](<block-diagram.zip>)

## Relationship to Team Product Requirements

| Module | Contribution to the final prototype |
| --- | --- |
| User buttons | START/STOP gives the user direct control over a session (UX-01). UP and DOWN select the resistance setting. The DEBUG button supports bench testing. |
| UART1 and J1 | The UI board sends the selected resistance and the UI_RUN signal to the force-sensing board. It receives repetition and completion messages, supporting coordination between boards (SW-01 and SW-04). Repetition detection runs on the force-sensing board. |
| UART3 and USB terminal | The terminal provides prototype status feedback related to UX-02 and UX-03. The final UI board has no onboard LCD. |
| DAC, volume control, amplifier, and speaker | The audio path produces repetition ticks, a completion tone, and an alarm tone. The completion tone gives the user an audible notification when the target repetition count is reached (UX-05). |
| Input protection and 5 V regulator | The regulated rail powers the controller and audio circuit that provide the user controls and feedback. |

See the [Team 103 Product Requirements](https://egr304-2026-f-103.github.io/04-Product-Requirements/) for the full list.


## Generative AI Disclosure

I used ChatGPT to help interpret the assignment requirements, organize diagram labels, and draft the overview. I also used an AI-generated guide provided by a teammate as a reference. I edited the diagram and webpage myself.

Query text:
1. Tell me what this assignment is about.
2. Give me more complete overview and instruction.
