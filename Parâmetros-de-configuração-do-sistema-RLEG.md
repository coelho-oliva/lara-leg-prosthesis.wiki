Este tutorial oferece as configurações aplicadas às diferentes interfaces de comunicação e demais pinos (PWM, analógico, etc) para o correto funcionamento do sistema. Explicita, ainda, equações de interesse que explicam a utilização de tais parâmetros, assim como o motivo de sua escolha.

## Configuração do sinal PWM (Pulse-Width Modulation)
Os dois parâmetros fundamentais de ajuste correspondem à **frequência** do sinal gerado e ao seu **ciclo de trabalho** (duty cycle).

A frequência do sinal PWM escolhido deve ser rápida o suficiente para não causar alterações perceptíveis na atuação do pistão magnetoreológico. Ainda, deve ser alta o suficiente para que possa-se utilizar um filtro passa-baixas razoável para filtragem do sinal efetivo de corrente que é aplicado ao pistão, por meio do sensor de corrente utilizado. 

OBS: Encontre o cálculo de valor de capacitância necessário ao filtro em outro tutorial Wiki. 

Dessa forma, no System Workbench for STM32, pode-se configurar os registradores ARR e CRR para conseguir-se o sinal PWM desejado. Visitar link http://www.micromouseonline.com/2016/02/06/pwm-basics-on-the-stm32-general-purpose-timers/ para melhores explicações.

Os cálculos utilizados são de acordo com o seguinte:

1. Frequência do sinal PWM (desejado): 72kHz
2. Passos do sinal PWM (desejado): 100
3. Frequência do contador:

Frequência do contador = (frequência do PWM) * (passos do PWM) = 72k * 100 = 7.2Mhz


4. Valor de Prescaler

Prescaler = (frequência do TIMER/ frequência do contador) - 1

Frequência do TIMER = frequência do TIMER escolhido (no caso, pode ser configurado como equivalente à frequência do clock).

Prescaler = 72Mhz/7.2Mhz -1 = 9

5. Valor de ARR (Autoreload Register):

ARR = Passos do PWM - 1 = 99

Tais valores de Prescaler e ARR podem ser configurados no ambiente STM32CubeMX. 

No código, utiliza-se O código abaixo para inicialização do sinal PWM no timer e canal correspondentes e ajuste de duty cycle.

>HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2); // pwm no timer2 e no canal 2 (PA1)

>TIM2->CCR2 = 70; //valor de duty cycle. Config max de acordo com ARR
