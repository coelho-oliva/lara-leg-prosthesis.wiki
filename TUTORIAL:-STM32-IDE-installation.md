# Installing STM32CUBEIDE

STM32CUBEIDE is a complete GUI IDE which integrates many useful applications to configure an STM32 board. It can be installed in Windows, Linux (Ubuntu, RedHat, Debian, Mint) and Mac OS. 

Please follow this link: (https://www.st.com/en/development-tools/stm32cubeide.html). It gives a more detailed overview of the IDE. Also, at the bottom of the page, there are many download options. Select the one that applies.

Extension codes:

DEB: Debian | Lnx: Generic Linux (Linux Mint 19 goes here) | Mac: MacOS | Win: Windows

--- 

## Installing on Linux:

As soon as the download is complete, extract the .zip file. You may use the GUI (right-click on the file and select "Extract Here") or run the code:

```
unzip /home/path/to/file/NAMEOFTHEFILE.sh.zip
```

Afterwards, access the directory using the terminal, and turn the .sh file into an executable through:

```
chmod +x NAMEOFTHEFILE.sh
```

When you're done, simply run the file:

```
./NAMEOFTHEFILE.sh
```

You'll be prompted with the installation guide on the terminal. Please, follow the instructions, and you'll be fine. Somewhere along the process, you'll be asked where the installation should be located. Insert the desired path (use the absolute path! That is, the path from the root).

EXAMPLE PATH:

```
/home/username/stm32cubeide
```

By now, you should've STM32CUBEIDE installed on your computer. To run it, follow the path of the installation, and run:

```
./stm32cubeide
```

You obviously don't want to do this every time you'll launch STM32CUBEIDE. So you may create an alias. 

Open the bashrc file:

```
gedit /home/username/.bashrc
```
Add the line

```
alias stm32ide='cd /home/USERNAME/stm32cubeide/ && ./stm32cubeide'
```