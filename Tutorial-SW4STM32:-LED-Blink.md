# Step-by-step to a LED-blink project on the SW4STM32 environment

This tutorial assumes you have already System Workbench for STM32 installed. Also you must have the STM32CubeMX integrated in it. Please, refer to the link at the end of this tutorial if you haven't done that already.

## Creating a new project

* Click on the button on the upper right corner of the STM32CubeMX window.
* Go to New Project >> Start my Project from MCU
* Select the board model: STM32F103C8Tx
* Click Start Project, on the upper right corner.

## Pinout settings

* Set the PC13 pin to GPIO Output:
    * Select the PC13 pin, on the board image, and set it to GPIO Output. This pin represents the LED on the STM32 "Blue pill".
* Set the RCC to Crystal/Ceramic Ressonator as High Speed Clock (HSE).
* In "SYS", select "Serial Wire" as debugging method.
* In "Pinout & Configuration", you should see all pins that are going to be used. If a pin is set as LOW, it means it will be active on 0. Since the STM32 is active on LOW, we must change this settings to HIGH in order to the LED to start off.
    * So head to "System View" >> "GPIO Output Level" >> Set it to HIGH.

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

It should be looking like this:

```
  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
	/* USER CODE END WHILE */

	/* USER CODE BEGIN 3 */
	  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 0); // LED on (0);
	  HAL_Delay(500);
	  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 1); // LED off (1);
	  HAL_Delay(500);
  }
	/* USER CODE END 3 */
```

## Building the project

* In "Project Explorer", right click the project and select "Build Project". Or simply press "Ctrl + B" if it is the only project open.

## Editing the configure file

* Head to Run >> Debug configurations >> (tab) Debugger
* In "Configuration Script", select "User Defined". Click **Apply**.
* Now search for the configure file (.cfg extension) on the Project Explorer tab. Inside the file, in the line 29, change “reset_config srst_only” for “reset_config trst_only”. This will allow the Blue Pill to apply a reset through software. In the previous settings, the reset would be done through hardware, which would require another pin connection to perform it.
*  allow a Keeping the “connect_assert_srst” command willdebug in low power mode.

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

### References

- You can access the ambient configuration tutorial (necessary software and drivers installation) at (https://github.com/lara-unb/bluepill-STM32F103/blob/master/install_windows.md) and also at (https://www.st.com/en/development-tools/sw4stm32.html).
- Tutorial used as basis for this guide: https://www.youtube.com/watch?v=e_NSqz5P8Qk
