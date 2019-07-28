Pulse-Width Modulation Configuration Parameters

The two fundamental variables for a PWM signal generation correspond to its duty cycle and frequency.

The defined frequency must be high enough that the actuator (LORD piston) response perceives it as a constant input signal. Also, a high frequency must be choosen so that the capacitor added to the low-pass filter on the current sensor output pin is of a reasonable value. Yet, a frequency of less than 100 khz must be used, as that is the maximum frequency of singnal generation on the output of the current driver component.

For definining the variables of PWM generation, two registers of the STM32 board can be configured on the SW4STM32 enviroment: ARR (Auto-reload register) and CRR (Capture/Compare register). Check [this link](http://www.micromouseonline.com/2016/02/06/pwm-basics-on-the-stm32-general-purpose-timers/) for detailed information. 

Aditionally, as for the duty cycle definition, a value of PWM resolution must be defined. That means the lowest possible increase in the value of the duty cycle. The PWM reslution, or steps, is set according to the ARR value, as in:

ARR = PWM_STEPS - 1

The frequency of the PWM signal is then defined by the relation:

PWM_FREQUENCY = COUNTER_FREQUENCY/(PWM_STEPS)

where the frequency of the counter is defined by:

COUNTER_FREQUENCY = (TIMER_FREQUENCY)/(PRESCALER + 1) 

The prescaler value is a scaling value that can be defined in the STMCubeMX enviroment.

As for an example, one can use:

PWM_FREQUENCY: 72 Khz
PWM_STEPS: 100

[comment]: <> (This is a comment, it will not be included)
[comment]: <> (in  the output file unless you use it in)
[comment]: <> (a reference style link.)

Os cálculos utilizados são de acordo com o seguinte:

Frequência do sinal PWM (desejado): 72kHz
Passos do sinal PWM (desejado): 100
Frequência do contador:
Frequência do contador = (frequência do PWM) * (passos do PWM) = 72k * 100 = 7.2Mhz

Valor de Prescaler
Prescaler = (frequência do TIMER/ frequência do contador) - 1

Frequência do TIMER = frequência do TIMER escolhido (no caso, pode ser configurado como equivalente à frequência do clock).

Prescaler = 72Mhz/7.2Mhz -1 = 9

Valor de ARR (Autoreload Register):
ARR = Passos do PWM - 1 = 99

Tais valores de Prescaler e ARR podem ser configurados no ambiente STM32CubeMX.

No código, utiliza-se O código abaixo para inicialização do sinal PWM no timer e canal correspondentes e ajuste de duty cycle.

HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2); // pwm no timer2 e no canal 2 (PA1)

TIM2->CCR2 = 70; //valor de duty cycle. Config max de acordo com ARR