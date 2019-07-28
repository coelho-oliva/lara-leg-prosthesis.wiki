Pulse-Width Modulation Configuration Parameters

The two fundamental variables for a PWM signal generation correspond to its duty cycle and frequency.

The defined frequency must be high enough that the actuator (LORD piston) response perceives it as a constant input signal. Also, a high frequency must be choosen so that the capacitor added to the low-pass filter on the current sensor output pin is of a reasonable value. Yet, a frequency of less than 100 khz must be used, as that is the maximum frequency of singnal generation on the output of the current driver component.

For definining the variables of PWM generation, two registers of the STM32 board can be configured on the SW4STM32 enviroment: ARR (Auto-reload register) and CRR (Capture/Compare register). Check [this link](http://www.micromouseonline.com/2016/02/06/pwm-basics-on-the-stm32-general-purpose-timers/) for detailed information. 

Aditionally, as for the duty cycle definition, a value of PWM resolution must be defined. That means the lowest possible increase in the value of the duty cycle. The PWM reslution, or steps, is set according to the ARR value, as in:

**ARR = PWM_STEPS - 1**

The frequency of the PWM signal is then defined by the relation:

**PWM_FREQUENCY = COUNTER_FREQUENCY/(PWM_STEPS)**,

where the frequency of the counter is defined by:

**COUNTER_FREQUENCY = (TIMER_FREQUENCY)/(PRESCALER + 1)**.

The timer frequency is set according to the chosen source. The board clock can be used for this purpose.

The prescaler value is a scaling value that can be defined in the STMCubeMX enviroment.

The PWM duty cycle (as a percentage) is set by the CRR, following the equation:

**PWM_DUTYCYCLE = CCR_VALUE/(PWM_STEPS) * 100**.

This value is set during program execution. 

As for an example of PWM signal initizalition, one can use:

**PWM_FREQUENCY: 72 Khz**
**PWM_STEPS: 100**

Therefore:

**COUNTER_FREQUENCY = PWM_FREQUENCY * PWM_STEPS = 72 kHz * 100 = 7.2 Mhz**

Using the system clock as the chosen timer:

**PRESCALER = TIMER_FREQUENCY/COUNTER_FREQUENCY - 1 = (72 Mhz)/(7.2 Mhz) - 1 = 9**

ARR Value:

**ARR = PWM_STEPS - 1 = 99**

The Prescaler and ARR values are set on the STMCubeMX environment.

In the generated code, the CRR register can be set to define dutycycle. As a PWM resolution of 100 was used, the CRR value is already in terms of percentage value. Then:

`HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2); // PWM initialization on channel 2 of timer 2 (PA1 port)`

`TIM2->CCR2 = 50; //duty cycle of 50% when using 100 PWM steps.`

The system reference manual for the use of the STM32 timers can be found [here](https://www.st.com/content/ccc/resource/technical/document/application_note/54/0f/67/eb/47/34/45/40/DM00042534.pdf/files/DM00042534.pdf/jcr:content/translations/en.DM00042534.pdf).

