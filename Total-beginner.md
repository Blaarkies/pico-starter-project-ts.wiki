# Total beginner guide

### Stay here if you have no understanding of Git, builds, Node.js, "flashing" or other jargon words.
<br>

This guide will explain the simplest step-by-step method to get your Pico running, assuming that you are using a **Windows** computer.

Let's start with the prerequisites.


## Install Node.js
_Node.js is an app that runs javascript without a browser. This helps us create the final javascript file that goes onto the Pico_

1. Go to Node.js at https://nodejs.org
1. Click on "**Download Node.js (LTS)**"
1. When the download is complete, go to the file (it is named something like "**node-v20.13.1-x64.msi**")
1. Run this file to install Node.js
1. Continue through the installation wizard by clicking "next", "next", "finish"
1. Node.js is now installed on your computer


## Prepare the Pico with kalumajs
_kalumajs is an "operating system" for the Pico that enables it to run javascript code_

Follow the steps at [kalumajs](https://kalumajs.org/#installation), 
*or* follow these steps below.

1. Look at the Pico and find the tiny white **BOOTSEL** button
![BOOTSEL location](https://kalumajs.org/images/pico-bootsel.png)
1. Press and hold down the BOOTSEL button, while plugging in the USB cable into the Pico
1. Now release the button
1. The "device connected" sound should have played. In Windows, open "File Explorer"
    1. To open File Explorer, click the Windows start menu button, and type "File Explorer" into the search bar
1. In File Explorer, go to "This PC" where it displays your hard drives and connected storage devices
1. The Pico should show up as the "**RPI-RP2**" device. Open up that device.
1. Download the kalumajs file [kaluma-rp2-pico-1.1.0.uf2](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/kaluma-rp2-pico-1.1.0.uf2?raw=true)
1. Copy this file into the Pico "RPI-RP2" in File Explorer
    1. When the copy is completed, the device should have suddenly disconnected (that is expected)
    1. The Pico is now restarting itself with kalumajs
1. The Pico can now run javascript code


## Setup the programming environment
_The project folder uses Node.js to send your program into the Pico_

1. Download the project files [pico-starter-project-ts](https://github.com/Blaarkies/pico-starter-project-ts/archive/refs/heads/main.zip)
1. The downloaded zip file contains the project. Now unzip/extract this into a folder
1. Go into the folders until you can see the file named "**package.json**"
1. Open up a Command Prompt(Terminal) at that location
    1. Click on the directory path above, and type in `cmd`, then press enter
    1. A new black window should have opened. It contains text such as "_C:\Users\user\Downloads\pico-starter-project-ts-main\pico-starter-project-ts-main>_"
1. Type in `npm install`, then press enter
    1. This takes about a minute to complete
1. The project is now setup and ready

## Flashing the Pico
_Flashing means to upload a new program onto the Pico's memory chip_

1. Plug in the Pico
1. Open up a Command Prompt(Terminal) at the "**package.json**" file location
1. In the terminal, type in `npm run debug`, then press enter
    1. It should start a few build steps and show a message "Welcome to Kaluma v1.1.0"
    1. Then it will output some sensor readings that look like this
        > Temperature:   21.52 °C <br>
        > Potentiometer: ###************
    1. The Pico's green light should also be blinking
    1. To stop the terminal running, press "Control + Z"
1. The Pico will now run this program every time it is powered up. 
    1. It can also be powered without a computer, by plugging it into a USB charger


## Writing my own program

1. In File Explorer, go to the project files "..\pico-starter-project-ts-main\src"
1. Open up the file called "**main.ts**"
    1. Windows might not know what app to use to open a "**.ts**" file. Let it use "**Notepad**"
         1. If you are already familiar with [VS Code](https://code.visualstudio.com) or other IDEs, use that instead of plain Notepad
1. The "main.ts" file is the program that the Pico runs. 
1. Modify or rewrite it with your own code
    1. Select all code in the file (press Control + A) and then delete that
    1. Add the following code `console.log('Hello World');`
    1. Save the file
1. Open a terminal at the "package.json" location. Run the command `npm run debug`
1. In the terminal it should print "Hello World". This originated from the Pico


## Learning more
* The [kalumajs](https://kalumajs.org/docs/api/digital-io#digitalwritepin-value-a-hrefdigitalwrite-iddigitalwritea) documentation has details on how to control the Pico hardware, and also many [examples](https://kalumajs.org/docs/tutorials)
* The `main.ts` file in this pico-starter-project-ts contains examples for simple device connections (blinking the LED, detecting buttons, reading a dial, etc.)
* [Introduction to Javascript](https://www.codecademy.com/learn/introduction-to-javascript)
* The pico-starter-project-ts is actually a TypeScript project, but you can use Javascript in it without any issues. Only after you are comfortable with using Javascript, should you begin learning Typescript




