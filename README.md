# Projeto Chaveiro

Chaveiro eletrônico portátil com jogos simples, tela OLED e firmware em C++ baseado na placa Seeed Studio XIAO ESP32-C3.

## Estado atual

O projeto está na fase de descoberta e preparação do primeiro protótipo. A eletrônica e o firmware serão validados antes do desenvolvimento da carcaça final.

## Componentes principais

- Seeed Studio XIAO ESP32-C3
- Tela OLED SSD1306 I2C de 0,96", 128 x 64 pixels
- Botões físicos
- Protoboard para testes
- Bateria recarregável, ainda pendente de definição do circuito seguro de carga e proteção

## Objetivos

- Validar a placa e a tela individualmente
- Criar um primeiro protótipo funcional
- Desenvolver jogos simples em C++
- Definir controles, alimentação e expansões
- Projetar a carcaça depois da validação eletrônica

## Documentação

- [Contexto do projeto](PROJECT_CONTEXT.md)
- [Progresso](PROGRESS.md)
- [Decisões técnicas](DECISIONS.md)
- [Links úteis](LINKS_UTEIS.txt)

## Próximo passo

Executar um programa simples via USB-C e, em seguida, testar entrada digital, saída digital e comunicação I2C com a tela OLED.
