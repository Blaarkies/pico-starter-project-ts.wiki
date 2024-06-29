# Total beginner guide

### Stay here if you have no understanding of jargon words such as Git, builds, "Node.js" or flashing
<br>

#### This guide will explain the simplest step-by-step method to get your Pico running, assuming that you are using a **Windows** computer

![Hand holding a Pico](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/pico-in-hand.webp)

Let's start with the prerequisites.
* ±15 minutes


## Install Node.js
_Node.js is an app that runs javascript without a browser. This helps us create the final javascript file that goes onto the Pico_

1. Go to Node.js at [https://nodejs.org](https://nodejs.org)
1. Click on "**Download Node.js (LTS)**"
1. When the download is complete, go to the file (it is named something like "**node-v20.13.1-x64.msi**")
1. Run this file to install Node.js
1. Continue through the installation wizard by clicking "next", "next", "finish"
1. Node.js is now installed on your computer


## Prepare the Pico with Kalumajs
_Kalumajs is an "operating system" for the Pico. It enables the Pico to run javascript code_

1. Look at the Pico and find the tiny white **BOOTSEL** button
![BOOTSEL location](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/bootsel-here.webp)
1. Press and hold down the BOOTSEL button, while plugging in the USB cable into the Pico
    1. Now you can release the button
1. The "device connected" sound should have played. In Windows, open "File Explorer"
    1. To open File Explorer, click the Windows start-menu button, and type "File Explorer" into the search bar
1. In File Explorer, go to "This PC" (or "My Computer") where it displays the hard drives and other connected storage devices
1. The Pico should show up in this list as the "**RPI-RP2**" device. Double-click it, open up that device
1. Download the Kalumajs file [kaluma-rp2-pico-1.1.0.uf2](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/kaluma-rp2-pico-1.1.0.uf2?raw=true)
1. Copy this file into the Pico "RPI-RP2", in File Explorer (it works just like a USB thumb-drive)
    1. When the copy is completed, the device should have suddenly disconnected (that is expected)
    1. The Pico is now restarting itself with kalumajs
1. The Pico can now run javascript code

![Flashing Kalumajs](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/flashing-kalumajs.gif)

_Alternatively, follow the steps at [kalumajs](https://kalumajs.org/#installation)_

## Setup the programming environment
_The project folder uses Node.js to send your program into the Pico_

1. Download the project files [pico-starter-project-ts](https://github.com/Blaarkies/pico-starter-project-ts/archive/refs/heads/main.zip)
1. The downloaded zip file contains the project. Now unzip/extract this into a folder
    1. _Any folder will do, even your desktop should be OK_
1. Go into the folders until you can see the file named "**package.json**"
1. Open up a Command Prompt(Terminal) at that location. Here is an easy trick to do that:
    1. Click on the directory path above(inside File Explorer), and type in `cmd`, then press enter
    1. A new black window should have opened. It contains text such as "_C:\Users\user\Downloads\pico-starter-project-ts-main\pico-starter-project-ts-main>_"
1. Type in `npm install`, then press enter
    1. This takes about a minute to complete. It automatically downloads any code libraries that are used by the project
1. The project is now setup and ready

![Running the project](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/running-project.gif)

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
        1. ![Blinking LED](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/blink.gif)
    1. To stop the terminal running, press "Control + Z"
1. The Pico will now run this program every time it is powered up. 
    1. It can also be powered without a computer, by plugging it into a USB charger instead
1. This loaded the current default project code into the Pico


## Writing my own program

1. In File Explorer, go to the project files "..\pico-starter-project-ts-main\src"
1. Open up the file called "**main.ts**"
    1. It is a type of text file, but Windows might not know what app to use to open a "**.ts**" file. Let it use "**Notepad**" for now
         1. If you are already familiar with [VS Code](https://code.visualstudio.com) or other IDEs, rather use that
    1. ![Main TS file](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/maints.webp)
1. The "main.ts" file is the program that the Pico runs
1. Modify or rewrite it with your own code
    1. Select all code in the file (press Control + A) and then delete that
    1. Add the following code `console.log('Hello World');`
    1. Save the file
1. Open a terminal at the "package.json" location. Run the command `npm run debug`
1. In the terminal it should print "Hello World". This output originated from the physical Pico device
1. You can add any code logic that you wish to this file and see the results. Try making a button that toggles the green LED on and off


## Learning more
* The [kalumajs](https://kalumajs.org/docs/api/digital-io#digitalwritepin-value-a-hrefdigitalwrite-iddigitalwritea) documentation has details on how to control the Pico hardware, and also many [examples](https://kalumajs.org/docs/tutorials)
    * Being aware of how you can interact with the Pico hardware is essential to make good programs
    * Start with the simplest interactions: 
        * Turn a GPIO pin on/off to control your own LED
        * Read the current voltage on a GPIO pin
* The `main.ts` file in this pico-starter-project-ts is an exhibit of this project features. It showcases some simple device connections (blinking the LED, detecting buttons, reading a dial, lighting up NeoPixels, etc.)
* [Introduction to Javascript](https://www.codecademy.com/learn/introduction-to-javascript). Learn JS as your first programming language
* The pico-starter-project-ts is actually a **TypeScript** project, but you can use Javascript in it without any issues. Only after you are comfortable with programming in Javascript, should you begin learning Typescript

![Pico pin out diagram](https://github.com/Blaarkies/pico-starter-project-ts/blob/main/storage/wiki/pico-pinout.webp)


#### _The end_
---

<br><br><br>
## _For experts_
* You should have stopped reading at the title of this guide. But thanks for reviewing this in any case
* Most of this guide has been simplified and contains technicalities. The intention is to provide a low barrier to entry for people new to programming. However, if you found something that could be improved, please let me know through the GitHub **Issues** tab
* The use of repo zip files, notepad, etc. is intentional to simplify the process. New programmers don't have git installed to fork clone the repo into a local dev environment
    * Experienced devs can of course try out other sets of tools such as Deno / Bun instead of Node.js, replacing internal libraries, or modifying build scripts


