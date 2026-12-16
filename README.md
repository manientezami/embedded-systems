# Embedded Systems - Mechatronics

**Module 31737 | University of Birmingham**

Laboratory resources for embedded systems using the STM32 NUCLEO-F401RE development board. The materials support the practical sessions, from initial software configuration to programming the microcontroller and connecting external devices.

## Teaching resources

| Resource | Content |
| --- | --- |
| [Module landing page](index.html) | Overview of the available laboratory resources. |
| [Getting started with STM32 Nucleo](getting-started.html) | Windows configuration, Visual Studio Code, Arm Keil Studio, STM32CubeMX and the first embedded C application. |
| [NUCLEO-F401RE board reference](board-reference.html) | Interactive board photograph, jumper configurations, LED indicators, connector locations, searchable pin assignments and programming examples. |
| [Lab 1: Basics of controlling a microcontroller](lab-1.html) | Full laboratory worksheet covering digital outputs, buses, timed signals and ADC measurements, with code and exercises. |

## Accessing the resources

Students should use the published GitHub Pages website linked from the module's Canvas page. The interactive guides open directly in a web browser; no additional software is required to view them.

An offline copy can also be used by downloading the repository and opening `index.html` in a browser.

## Hardware and software

* STMicroelectronics NUCLEO-F401RE (MB1136 Rev.C).
* Visual Studio Code with Arm Keil Studio.
* STM32CubeMX and STM32CubeProgrammer.

The board reference identifies revision dependent connections. Check the markings on the physical board before changing jumpers or wiring external hardware.

## References

* [NUCLEO-F401RE official product documentation](https://www.st.com/en/evaluation-tools/nucleo-f401re.html)
* [STM32 Nucleo-64 boards user manual (UM1724)](https://www.st.com/resource/en/user_manual/dm00105823.pdf)
* [STM32F401RE microcontroller datasheet](https://www.st.com/resource/en/datasheet/stm32f401re.pdf)

## Repository maintenance

The website is composed of standalone HTML files. Images, styles and interactive features are embedded within the resources.

The `index.html` file is the GitHub Pages entry point. Update an existing resource by replacing its HTML file with the same filename and committing the change to the publishing branch. GitHub retains previous revisions in the repository history. Add any new teaching resources to the landing page and this README.

