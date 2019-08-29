# Step-by-step to a basic encoder communication project on the SW4STM32 environment

This tutorial assumes you have already System Workbench for STM32 installed. Also you must have the STM32CubeMX integrated in it. Please, refer to the link at the end of this tutorial if you haven't done that already.

## Creating a new project

* Click on the button on the upper right corner of the STM32CubeMX window.
* Go to New Project >> Start my Project from MCU
* Select the board model: STM32F103C8Tx
* Click Start Project, on the upper right corner.

## Pinout settings

* Set the RCC to Crystal/Ceramic Ressonator as High Speed Clock (HSE).
* In "SYS", select "Serial Wire" as debugging method.

* As for the SPI pins configuration, we will be using channel 2, so set: PB15 as SPI2_MOSI, PB14 as SPI2_MISO, PB13 as SPI2_SCK.
* The pin corresponding to the Slave Select, set it to standard GPIO_Output. 

Important: The SS pin must be set as a GPIO, otherwise will not work due to hardware malfunction. Then, in the code, it has to be switched HIGH/LOW using GPIO functions. 

Under 'Connectivity' tab, click on SPI2 and configure accordingly:
* Mode: Full-Duplex Master
* Hardware NSS Signal: Disable 

Under 'Clock Parameters', use a Prescaler value of 64, so the baud rate is under 1Mhz (specified in the encoder's datasheet). The other parameters should be as default. 

## Clock settings

* On "Clock Configuration", the standard HSE settings is 8MHz. You can set the desired output signal, HCLK(MHz), as 72MHz and the signals will adjust accordingly automatically.

## Project Manager settings

* Give your project a name and set its path to the desired workspace.
* In "Toolchain/IDE", select the IDE, in our case, SW4STM32.
* Select "Generate Code", placed right above the tab "Project Manager". This will produce the code that configures everything that you've set on CubeMX.

Now you can go back to the C/C++ environment, by acessing the upper right corner option. The generated code should be there.

## Code adjustments

* Open the code main.c;
* Head to `/* USER CODE BEGIN 3 */`; 
* Insert the code bellow inside the infinite loop.

```
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 0); // LED on (0);
HAL_Delay(500);
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 1); // LED off (1);
HAL_Delay(500);
```

[comment]: <> (* It should be looking like this:)

[comment]: <> (```)
[comment]: <> (```)

## Building the project

* In "Project Explorer", right click the project and select "Build Project". Or simply press "Ctrl + B" if it is the only project open.

## Editing the configure file

* Head to Run >> Debug configurations >> (tab) Debugger
* In "Configuration Script", select "User Defined". Apply.
* At the configure file (.cfg extension), change “reset_config srst_only” for “reset_config trst_only”. This will allow the Blue Pill to apply a reset through software. In the previous settings, the reset would be done through hardware, which would require another pin connection to perform it.
* Keeping the “connect_assert_srst” command will allow a debug in low power mode.

Section of the configure file modified.

```
# use hardware reset, connect under reset
# connect_assert_srst needed if low power mode application running (WFI...)
reset_config trst_only srst_nogate connect_assert_srst
set CONNECT_UNDER_RESET 1
```

## Running the application.

* In Debug mode
    * Connect the device via USB.
    * After building the project, head to Run >> Debug as >> ac6 application.
* Non debug mode (regular mode)
    * Connect the device via USB.
    * After building the project, head to Run >> Run as >> ac6 application.
    * Now you can unplug the device and the code will be run normally.

### Note

You can access the ambient configuration tutorial (necessary software and drivers installation) at (https://github.com/lara-unb/bluepill-STM32F103/blob/master/install_windows.md) and also at (https://www.st.com/en/development-tools/sw4stm32.html).
