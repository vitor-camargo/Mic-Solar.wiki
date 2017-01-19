
***
#Bem vindos ao Wiki do nosso projeto Mic-Solar#

1. [O projeto](https://github.com/vitor-camargo/Mic-Solar/wiki#O-projeto)
2. [Componentes](https://github.com/vitor-camargo/Mic-Solar/wiki#Componentes)
3. [Como funciona](https://github.com/vitor-camargo/Mic-Solar/wiki#Como-funciona)
4. [O circuito](https://github.com/vitor-camargo/Mic-Solar/wiki#O-circuito)
5. [O código](https://github.com/vitor-camargo/Mic-Solar/wiki#O-código)

##O projeto##
O Mic-Solar foi criado como um projeto para os integrantes se familiarizarem com o uso de micro controladores e outros dispositivos usados em sistemas eletrônicos. O sistema idealizado é uma plataforma que alinha uma placa solar de acordo com a direção da luz solar e, se possível, regular o fluxo de energia para carregar uma bateria ou rede elétrica. Um display mostraria o status da bateria.

##Componentes##
* Uma plataforma com uma placa solar, ou algo que sirva para uma demonstração.
* Um micro controlador. A escolha feita foi o arduino.
* Dois atuadores: motor, relé etc.
* Quatro sensores de luminosidade.
* Quatro transistores Darlington TIP127 e TIP122.
* Onze resistores de 560 ohm.
* Dois capacitores de 100 nF.
* Uma fonte de tensão.

##Como funciona##
O processo começa com a leitura de luminosidade pelos sensores. Estes são montados com divisórias entre si, de forma que, quando não estiverem alinhados com a direção de incidência da luz solar, suas leituras serão diferentes. O arduino então, lê os valores medidos e os processa, tendo como indicação a direção para onde os motores devem girar. Com isso, um comando é enviado aos motores acoplados, à placa solar e aos próprios sensores, para girarem de acordo com o processamento. Novos valores de luminosidade são lidos e processados e o processo se repete continuamente, de forma que a placa e os sensores sempre estejam alinhados com a direção da luz solar.

A segunda parte do sistema consiste em uma bateria, que é carregada pela placa solar. um display mostra o quão cheia a bateria está. Quando a bateria está totalmente carregada, a energia da placa solar é redirecionada para a rede elétrica.

##O circuito##
O circuito pode ser dividido em diversas partes para melhor compreensão.

* O controle dos motores.

    Para os motores funcionarem, necessitam de correntes altas, que o arduino não consegue fornecer. Além disso, é necessário controlar a direção e intensidade do giro dos motores. Para isso, utiliza-se uma ponte H para cada motor, construída com transistores e capacitores.

    Utilizando níveis lógicos complementares nas chaves S1 e S2 ou S3 e S4 determinam o sentido de giro dos motores. Quando o nível lógico de S1 é alto, a corrente flui pelo TIP127, um transistor PNP, mas não pelo TIP122, por ser um transistor NPN. Para o motor girar, o nível lógico da chave S2 precisa ser baixo, de forma que a corrente possa passar pelo TIP122, mas não pelo TIP127. Assim, a corrente passa no sentido do polo positivo para o negativo do motor. Invertendo os níveis lógicos das chaves, o sentido também se inverte.
* Os sensores de luminosidade.
* O ajuste de fluxo para a bateria ou rede.
* O display.


