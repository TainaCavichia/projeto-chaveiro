# Projeto Chaveiro

## Objetivo

Este arquivo mantém o contexto duradouro do projeto para que o trabalho possa ser retomado em novas conversas sem reconstruir todo o histórico.

## Visao atual

- O projeto sera um dispositivo eletronico portatil, pequeno o bastante para funcionar como chaveiro.
- A inspiracao e um dispositivo com jogos simples, tela OLED, controles fisicos, bateria recarregavel e uma carcaça personalizada.
- A implementacao sera explorada em prototipos antes da definicao da versao final.
- C++ e a linguagem de interesse para o firmware.

## Decisoes tecnicas

Registrar aqui as decisoes importantes, com a data e o motivo.

| Data | Decisao | Motivo |
| --- | --- | --- |
| 2026-12-08 | Criar documentacao persistente do projeto | Preservar contexto entre conversas |

## Requisitos

### Confirmados

- O projeto sera desenvolvido em etapas neste diretorio.
- O dispositivo deve executar jogos simples e ser personalizavel fisicamente.
- O firmware sera desenvolvido em C++ ou em uma plataforma que permita usar C++.
- A primeira etapa deve investigar possibilidades e riscos, nao produzir imediatamente a carcaça final.
- Ja estao disponiveis uma protoboard para testes, uma placa perfurada usada de aproximadamente 5 cm x 10 cm e dois botoes.

### Em aberto

- Modelo exato da placa baseada em ESP32-C3
- Tela, resolucao e biblioteca grafica
- Quantidade e tipo de botoes
- Chave liga/desliga e circuito de carregamento/protecao da bateria
- Jogos incluidos na primeira versao
- Sensores, audio, conectividade e outros componentes opcionais
- Formato, dimensoes e material da carcaça
- Metodo de montagem da versao final
- Estado dos componentes ja soldados na placa perfurada

## Convencoes

Registrar aqui padroes de codigo, nomes, estrutura de pastas, comandos e regras de negocio.

## Componentes de referencia

Componentes observados na inspiracao original:

- Perfboard
- Display OLED de aproximadamente 0,96 polegada
- Seeed XIAO ESP32-C3
- Dois botoes tactile push button
- Chave liga/desliga
- Bateria LiPo de 3,7 V
- Carcaça acrilica transparente personalizada

Estes componentes sao referencias, nao uma lista final aprovada. A bateria e o circuito de carga/protecao exigem validacao antes da montagem.

## Componentes informados no video

Lista textual apresentada na publicacao:

- Uma placa perfurada (perfboard).
- Uma tela OLED de 0,96 polegada.
- Uma Seeed XIAO ESP32-C3.
- Dois botoes tactile push button.
- Uma chave liga/desliga.
- Uma bateria LiPo de 3,7 V.

O video nao informa o modelo exato da tela OLED, da chave ou da bateria, nem detalha o circuito de carregamento/protecao. A lista acima deve ser tratada como referencia da montagem mostrada, nao como especificacao completa.

## Componentes ja encontrados

- Placa perfurada usada, aproximadamente 5 cm x 10 cm, com outros componentes soldados.
- Dois botoes, ainda a identificar eletricamente e mecanicamente.
- Uma protoboard.
- Aproximadamente 40 jumpers: metade macho-macho e metade macho-femea.
- Nove LEDs de 5 mm, nas cores vermelho, amarelo e verde.
- Um modulo emissor infravermelho.
- Um modulo receptor infravermelho.
- Um modulo sensor de luz LDR.
- Um buzzer de 12 mm, 5 V.
- Um circuito integrado LM35DZ.
- Dois resistores com faixas vermelho, preto, marrom e dourado, nominalmente 200 ohms com tolerancia de 5%.
- Um optoacoplador EL817.
- Um rele eletromecanico Fangke JQC-3F (T73), bobina de 5 VDC, com especificacao informada de 10 A/125 VAC.
- Dois bornes de conexao de 3 vias com parafusos.
- Seis diodos, ainda sem identificacao individual.
- Um transistor bipolar PNP BC327-25.
- Dois capacitores eletroliticos radiais EPCOS de 1000 uF.
- Tres bornes de ligacao coloridos.
- Um transformador com saida informada de 12 V e 1 A.
- Fios soldados na placa perfurada, mais finos que os jumpers.
- Um multimetro com possivel problema no cabo, ainda nao testado.

## Compras realizadas

- Placa de desenvolvimento Seeed Studio XIAO ESP32-C3.
- Modulo display OLED 0,96 polegada I2C SSD1306, 128 x 64 pixels.
- Cabo de reposicao para o multimetro; sera necessario testar o multimetro depois da entrega.

Os itens comprados ja foram recebidos, mas ainda nao foram testados. A placa e a tela devem ser validadas individualmente antes da montagem, e o multimetro so deve ser usado depois de confirmar que o cabo e as pontas de prova estao em boas condicoes.

Nenhum componente foi testado quanto ao funcionamento. Na placa perfurada estao soldados os dois bornes de 3 vias, o rele, um diodo, um resistor e o transistor. A placa tambem possui fios soldados cuja funcao ainda e desconhecida.

A placa perfurada deve ser inspecionada e testada antes de ser reutilizada. Nao assumir que os componentes ou trilhas existentes estao corretos, nem conectar a XIAO enquanto houver risco de curto ou conexoes desconhecidas.

## Direcao de exploracao

Investigar primeiro um prototipo funcional fora da carcaça final, com display, controles e alimentacao segura. Depois avaliar expansoes como mais botoes, buzzer ou alto-falante, LEDs, sensores, armazenamento e conectividade, sempre considerando espaço, consumo, complexidade e jogabilidade.

## Roteiro de estudo da XIAO ESP32-C3

1. Entender a diferenca entre microcontrolador, placa de desenvolvimento e pinos GPIO.
2. Instalar o Arduino IDE e o suporte para ESP32.
3. Conectar a placa por USB-C e executar um programa simples de teste.
4. Aprender entrada digital usando um botao e saida digital usando um LED.
5. Aprender I2C e conectar uma tela OLED compativel.
6. Criar uma tela inicial e desenhar formas simples.
7. Organizar um loop de jogo com entrada, atualizacao e desenho.
8. Adicionar alimentacao por bateria somente depois de validar o circuito via USB.

## Como retomar

Antes de implementar uma nova etapa, ler este arquivo, `PROGRESS.md` e `DECISIONS.md`.
