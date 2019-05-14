# Passo-a-passo para criar novo Projeto LED_blink no ambiente openSTM32

## Novo projeto:
* Clicar no símbolo do canto superior direito do STM32CubeMX.
* Depois, clicar em New project -> Start my project from MCU.
* Selecionar opção STM32F103C8Tx e “Start project” no canto superior direito na janela.

## Configuração de pinos:
* Configurar pino PC13 para GPIO Output: clicar no pino da imagem correspondente, e selecionar GPIO_Output. Esse pino corresponde ao LED que será utilizado e é acoplado à Blue Pill.
* Configurar, no periférico RCC, “Crystal/Ceramic Ressonator” como fonte para o High Speed Clock (HSE)
* Em SYS, escolher “Serial Wire” como método de depuração.

## Configuração de relógio:
* Na aba “Clock configuration”, o padrão é de clock configurado é de 8MHz, que corresponde à frequência do HSE. Para se obter a frequência máxima de 72MHz a partir desse oscilador, é necessário multiplicar o sinal por 9 em “PLL Mul”. Pode-se, como alternativa configurar o sinal de saída desejado em “HCLK(MHz)”, e os multiplicadores serão ajustados automaticamente.

## Configuração de nível lógico default do pino PC13:
* Por default, o pino PC13 é configurado como LOW. Porém, nesse sistema, isso significa um LED LIGADO. Então, para alterar-se o estado padrão deste pino, pode-se ir na aba “Pinout & Configuration” e clicar-se, acima do diagrama de pinout, na aba “System View”.
* “GPIO Output level” pode então ser modificado para o valor de HIGH.

## Configuração da aba “Project Manager”:
* Dar um nome ao projeto e sua localização no workspace selecionado.
* Em toolchain/IDE, escolher “SW4STM32” (System Workbench for STM32), que é a IDE utilizada neste tutorial.
* Logo após, clicar na caixa de “Generate Code”, localizada acima da aba de “Project Manager”.
* Modificar o ambiente de volta para “C/C++”, no canto superior direito da interface.

* Compilar projeto:
* Na view “Project Explorer”, clicar com o botão direito e dar Built Project.
* O código editável ao usuário deve ser inserido na main.c.
* No laço infinito de main.c, colocar o seguinte código, logo após "/* USER CODE BEGIN 3 */":
> HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 0); // Led acende;
> HAL_Delay(500);
> HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, 1); // Led apaga;
> HAL_Delay(500);

## Editando o arquivo de configuração:
* Em “Debug configurations” (Run -> Debug configurations), acessar a aba “Debugger”. Em “Configuration Script”, selecionar a opção “User defined”. Aplicar mudanças.
* No arquivo de configuração (.cfg), trocar “reset_config srst_only” por “reset_config trst_only”. Isso habilitará um reset por meio de software da placa blue pill. Na configuração anterior, o reset é feito por hardware, e teria que se conectar um pino de reset da gravadora ao da blue pill.
* Manter comando “connect_assert_srst” se sua aplicação deseja debuggar a placa quando configurado em modo de “low power”.
 
## Para rodar a aplicação:
Em modo de debug:
* Após dar Build, ir em Run->Debug as-> ac6 application. O dispositivo deve estar conectado. 

Ou:
* Run project para executar sem o Serial Wire debug.

## Observação
Para acessar o tutorial de configuração de ambiente (instalação de software e drivers necesários), referir-se ao link: https://github.com/lara-unb/bluepill-STM32F103/blob/master/install_windows.md

