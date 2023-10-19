### What's Pico-W-Go?
Pico-W-Go is a Visual Studio code extension designed to simplify and speed up the development of MicroPython projects for the Raspberry Pi Pico and Pico W boards.

***

### Features:
* Autocompletion data for Pylance and the Python extension as well as docs for MicroPython modules which are present on the Pico W
* A VS code terminal implementation for the MicroPython REPL on the board for easy communication with the Pico (W)
* The ability to upload and run projects or individual files to the board
* An integrated pinout map for the Pico(-H) and Pico-W(H) boards
* Additional commands integrated in Visual Studio Code to address and control the Pico boards
* An integrated virtual workspace / filesystem provider to directly edit on the Pico or as a fast and simple way to manage files on the Pico.

***

Works with:
| Platform | x64 | arm64 | armhf |
| :------- | :-: | :---: | :---: |
| Windows  | ✅   | ❌     | ❌     |
| macOS    | ✅   | ✅     | ❌     |
| Linux    | ✅   | ✅     | ✅     |

### Additional requirements:
* [MicroPython firmware](https://micropython.org/download) flashed onto the Raspberry Pi Pico (W):
    - See [raspberry pi docs](https://www.raspberrypi.com/documentation/microcontrollers/micropython.html#drag-and-drop-micropython) for help.

Required additional Visual Studio Code extensions:
* [ms-python.python](vscode:extension/ms-python.python)
* [visualstudioexptteam.vscodeintellicode](vscode:extension/visualstudioexptteam.vscodeintellicode)
* [ms-python.vscode-pylance](vscode:extension/ms-python.vscode-pylance)

***

### Platform specific notes:
- [Raspberry Pi](https://github.com/paulober/Pico-W-Go/wiki/Raspberry-Pi)
- [Linux](https://github.com/paulober/Pico-W-Go/wiki/Linux)
- [Windows 10/11](https://github.com/paulober/Pico-W-Go/wiki/Windows-10-or-11)

***

- [Getting started](https://github.com/paulober/Pico-W-Go/wiki/Getting-started)
- [Changelog](https://github.com/paulober/Pico-W-Go/blob/main/CHANGELOG.md)
- [Known issues](https://github.com/paulober/Pico-W-Go/blob/main/CHANGELOG.md#known-issues)
- [Planed features](https://github.com/paulober/Pico-W-Go/blob/main/CHANGELOG.md#unreleased)