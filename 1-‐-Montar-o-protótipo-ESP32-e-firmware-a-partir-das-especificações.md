**Responsável pelo desenvolvimento da atividade:**

Jakeline Gimaque de Mesquita - Realizou a montagem do protótipo, código do firmware e teste dos mesmos.

**Ajuda/Contribuições:**

Thiago Wesley Cunha de Oliveira - Ajudou na compreensão das funções de leitura e escrita, além da parte lógica da função 'processCommand'.

Marcio Ferreira Viana - Mostrou códigos que poderiam servir de apoio para a elaboração do firmware.

***

### ESQUEMA DE MONTAGEM
A disposição final dos componentes ficou da seguinte forma:
[Click aqui para ver a imagem](https://github.com/jakelineGM/ImagensDevTITANS/blob/5d823dc1752f689bd9ec90d56ddf93e394483d3b/20240912_211150.jpg)

A montagem pode ser descrita da seguinte forma:
* Conecte o LDR na porta 3V do esp 32 ([pinout aqui](https://content.instructables.com/FOL/YWLI/JEOILQ5U/FOLYWLIJEOILQ5U.png?auto=webp&fit=bounds&frame=1&width=1024)).
* Ligue, em serie, um resistor ao LDR e conecte o mesmo resistor ao GND.
* No nó do LDR com o resistor conecte a porta 39 do esp 32.
* Conecte o positivo do LED a porta 26.
* Conecte o negativo do LED ao resistor
* Por fim, o resistor ao GND
* No caso de o resistor ter uma numeração alta talvez seja melhor não usar, pois o brilho do mesmo pode ficar imperceptível. 

### DESAFIOS

O maior desafio para alcançar a configuração final foi identificar os pinos corretos. Embora o datasheet indicasse que os pinos não possuíam funções pré-definidas, ao carregar o firmware, a placa apresentava um erro informando a indisponibilidade do pino. Após diversas tentativas e com a orientação do professor, constatamos que o problema estava na escolha do pino para o LED e que o resistor utilizado também apresentava um valor muito elevado, o que resultava em um brilho muito baixo.

***
### FIRMWARE

O firmware está comentado e pode ser encontrando [aqui](https://github.com/Ammonchip/Hands-On-Linux/blob/09566c6cfc732acf41e36992342317caafaf26a7/smartlamp/smartlamp.ino)

O firmware possui as funções:
* "SET_LED X" - envia ao pino do LED um valor referente ao brilho do LED
* "GET_LED" - imprime o valor do brilho do LED
* "GET_LDR" - imprime a luminosidade detectada pelo LDR

O firmware também responde caso receba um comando diferente dos citados acima e se o valor de X do comando SET_LED estiver fora do intervalo e defido.

### DESAFIOS

Foi minha primeira vez mexendo com a IDE do Arduino e fazia um tempo que não programava em C, ocorreram alguns erros por falta de atenção ou por conta da própria linguagem.

***
### CONSIDERAÇÕES FINAIS

Foi um pouco desafiador, principalmente pelo tempo curto, mas muito divertido. No final deu pra perceber que era algo bem simples.
Agradeço principalmente ao professor Diogo pela paciência, ajuda e explicações.