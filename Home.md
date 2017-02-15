
***
#Bem vindos ao Wiki do nosso projeto Mic-Solar#

1. [O projeto](https://github.com/vitor-camargo/Mic-Solar/wiki#o-pojeto)
2. [Componentes](https://github.com/vitor-camargo/Mic-Solar/wiki#componentes)
3. [Como funciona](https://github.com/vitor-camargo/Mic-Solar/wiki#como-funciona)
4. [O circuito](https://github.com/vitor-camargo/Mic-Solar/wiki#o-circuito)
5. [O código](https://github.com/vitor-camargo/Mic-Solar/wiki#o-código)
6. [Protótipos](https://github.com/vitor-camargo/Mic-Solar/wiki#protótipos)
7. [Conclusão](https://github.com/vitor-camargo/Mic-Solar/wiki#conclusão)

##O projeto##
O Mic-Solar foi criado como um projeto para os integrantes se familiarizarem com o uso de micro controladores e outros dispositivos usados em sistemas eletrônicos. O sistema idealizado é uma plataforma que alinha uma placa solar de acordo com a direção da luz solar.

##Componentes##
* Uma plataforma com uma placa solar, ou algo que sirva para uma demonstração.

* Um micro controlador. A escolha feita foi o arduino.

[Placa arduino](https://drive.google.com/file/d/0BxQkCjucTpUibFYweEdVbUJiNDQ/view?usp=sharing)

[Placa suporte para pinos dos atuadores e sensores](https://drive.google.com/file/d/0BxQkCjucTpUicENiSGJDd09ORFU/view?usp=sharing)

* Dois atuadores: dois servomotores.

[Servomotor](https://drive.google.com/file/d/0BxQkCjucTpUieVZMbHBpck8zVkU/view?usp=sharing)

* Quatro sensores de luminosidade.

[Sensor de Luminosidade](https://drive.google.com/file/d/0BxQkCjucTpUicENiSGJDd09ORFU/view?usp=sharing)

##Como funciona##
O processo começa com a leitura de luminosidade pelos sensores. Estes são montados com divisórias entre si, de forma que, quando não estiverem alinhados com a direção de incidência da luz solar, suas leituras serão diferentes. O arduino então, lê os valores medidos e os processa, tendo como indicação a direção para onde os motores devem girar. Com isso, um comando é enviado aos motores acoplados, à placa solar e aos próprios sensores, para girarem de acordo com o processamento. Novos valores de luminosidade são lidos e processados e o processo se repete continuamente, de forma que a placa e os sensores sempre estejam alinhados com a direção da luz solar.


##O circuito##
O circuito pode ser dividido em diversas partes para melhor compreensão.

* O controle dos motores.

    Os servomotores são controlados via uma library do arduino. O sinal usado para controle do servomotor é o valor do ângulo de rotação no qual o motor deve permanecer.
* Os sensores de luminosidade.

    Os sensores usados consistem num resistor variável e um circuito que manda um sinal ao arduino crescente com a intensidade luminosa. O sensor é muito sensível a baixas luminosidades e satura com um nível relativamente baixo de luz, sendo necessário diminuir a quantidade de luz que incide sobre ele para que o ajuste mais preciso sob a luz do sol seja possível. Além disso, a leitura não cresce linearmente com a intensidade. Cada sensor utilizado retornou leituras diferentes sob a mesma luminosidade. Utilizou-se a intensidade de luz do laboratório como referência para ajustar a leitura dos sensores, de forma que as leituras fossem as mais similares possíveis. Devido à não linearidade das leituras com a intensidade, porém, o ajuste não é ideal.

Segue um link para o esquemático do circuito, e do dispositivo como um todo:

[Esquemático](http://www.schematics.com/project/micsolar2-47807/)

##O código##
O código funciona a partir de um cálculo da diferença básica entre a leitura dos sensores luminosos. Basicamente, é realizada a média dos sensores na parte superior, inferior, direita e esquerda da placa solar. Um dos servos rotaciona a placa horizontalmente de acordo com a diferença entre a leitura direita e esquerda. O outro servo rotaciona a placa verticalmente de acordo com a diferença entre a leitura superior e inferior. O código se encontra no arquivo MicSolar.ino,segue o link abaixo:

[Código Utilizado](https://github.com/vitor-camargo/Mic-Solar/blob/master/MicSolar.ino)

##Protótipos##

### Ícaro Mark I
O protótipo inicial fora feito de forma rudimentar, utilizando papelão como material de construção para seu suporte. Havia limitações básicas como limite de rotação devido ao curto braço, fragilidade do material devido a sua composição, e saturação do sensor devido a falta de um filtro de intensidade luminoso.

[Protótipo Inicial](https://drive.google.com/file/d/0BxQkCjucTpUicWVTVjd5LW5SdnM/view?usp=sharing)

### Ícaro Mark II
O suporte fora refeito utilizando peças de polietileno, moldadas a partir de peças de utensílios domésticos comuns. Isto, resultou num braço maior e resistência maior, possibilitando um angulo de rotação maior (maior RANGE) e robustez do dispositivo. Porém, não havia filtro de intensidade luminoso e por isso, como visto no vídeo linkado abaixo, o teste fora feito na medição da diminuição de intensidade luminosa. Pois, a problemática da saturação dos sensores luminosos persistia.

[Protótipo intermediário - Icaro](https://youtu.be/TJEUTpab-kw)

### Ícaro Mark III
Houve a instalação de filtros luminosos a base de celulose (permissividade luminosa reduzida por artigos semelhantes ao papel) e, portanto, o dispositivo corretamente determinava uma diferença luminosa a partir do incremento luminoso no ambiente. Além da adição do filtro, fora construído caixas isoladoras de luminosidade lateral, para remover a infiltração de radiação advinda tanto lateralmente quanto da reflexão da própria placa. Isto fora demonstrado no vídeo linkado abaixo:

[Protótipo final - Icaro ](https://youtu.be/q-xrUBAfass)

## Conclusão
Ao completar o objetivo principal do projeto, surgem várias realizações. O dispositivo criado em questão não possui utilidade em espaços com luminosidade constante, como seria o caso de placas solares instaladas em casas ou em complexos industriais. Contudo, o dispositivo seria ideal para ambientes fechados e compactos com restrições de intensidade luminos ao decorrer do tempo. Tais espaços podem ser entre fachadas de prédios altos, dentro de residências ou laboratórios e demais ambientes similares. 

Alguns problemas se destacaram ao decorrer do projeto:
* A fiação utilizada era rígida e limitada, restringindo o _**range**_ do movimento da placa solar hipotética
* Os sensores utilizados não eram lineares e, portanto, não poderiam ser normalizados com uma função tipo _**MAP**_
* Os sensores também não eram iguais, lendo valores diferentes para a mesma intensidade luminosa
* Os sensores saturavam com luminosidade ambiente de laboratório, necessitando a instalação de filtros luminosos
* Os servos eram frágeis e seus encaixes eram facilmente desfeitos

Apesar das dificuldades encontradas, que podem facilmente ser contornadas com a utilização de componentes próprios para esta finalidade, o projeto fora concluído com êxito. 