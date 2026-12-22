# Progresso

## Estado atual

O projeto esta na fase de validacao inicial: a ideia e um chaveiro eletronico portatil com jogos simples, baseado em microcontrolador e tela OLED. Os componentes comprados ja chegaram, mas ainda nao existe codigo ou prototipo funcional.

## Proxima etapa

Conferir e testar com seguranca o multimetro, a XIAO ESP32-C3 e a tela OLED antes de montar o primeiro prototipo minimo.

## Historico

### 2026-12-08

- Diretoria do projeto inspecionada e confirmada como vazia.
- Criados os arquivos persistentes de contexto e progresso.
- Registrada a ideia de um chaveiro eletronico personalizado com jogos em C++.
- Confirmadas na documentacao da Seeed as caracteristicas principais da XIAO ESP32-C3: ESP32-C3 RISC-V de ate 160 MHz, 4 MB de flash, 400 KB de SRAM, Wi-Fi 2,4 GHz, Bluetooth LE, 11 GPIOs e interfaces I2C/SPI/UART.
- Encontrada uma placa perfurada usada de aproximadamente 5 cm x 10 cm e dois botoes.
- Inventariados componentes adicionais: protoboard, jumpers, LEDs, modulos infravermelhos e LDR, buzzer, LM35DZ, resistores, EL817, rele, bornes, diodos, BC327-25, capacitores, transformador e multimetro.
- Registrado que nenhum componente foi testado e que a placa perfurada possui bornes, rele, diodo, resistor, transistor e fios ja soldados.
- Registrada a lista textual de componentes do video de referencia: perfboard, OLED de 0,96 polegada, XIAO ESP32-C3, dois botoes, chave liga/desliga e bateria LiPo de 3,7 V.
- Comprados uma Seeed Studio XIAO ESP32-C3, um modulo OLED I2C SSD1306 de 0,96 polegada e 128 x 64 pixels, e um cabo de reposicao para o multimetro; os itens foram recebidos e ainda precisam ser testados.

### 2026-12-22

- Confirmado que a XIAO ESP32-C3, o modulo OLED SSD1306 e os cabos de reposicao do multimetro foram recebidos.
- Retomado o projeto na etapa de conferencia fisica e testes individuais; ainda nao ha prototipo funcional.

## Pendencias

- [ ] Conferir fisicamente a Seeed Studio XIAO ESP32-C3 recebida
- [ ] Conferir fisicamente o modulo OLED SSD1306 I2C recebido
- [ ] Testar o multimetro com o cabo de reposicao
- [ ] Comparar a placa recebida com as variantes da XIAO ESP32-C3, se aplicavel
- [ ] Definir a biblioteca grafica depois de identificar a tela
- [ ] Definir circuito seguro de bateria e carregamento
- [ ] Escolher controles para o primeiro prototipo
- [ ] Selecionar um jogo simples para validar o loop principal
- [ ] Definir expansoes desejadas
- [ ] Desenhar a carcaça somente depois do prototipo eletronico
- [ ] Estudar a diferenca entre microcontrolador e placa de desenvolvimento
- [ ] Fazer o primeiro programa via USB-C
- [ ] Fotografar e inspecionar a placa perfurada usada
- [ ] Identificar os componentes, trilhas e possiveis curtos da placa perfurada
- [ ] Testar individualmente os componentes somente depois de validar o multimetro e estabelecer um procedimento seguro
- [ ] Confirmar modelos exatos da tela OLED, chave, bateria e circuito de carregamento usados na montagem de referencia
