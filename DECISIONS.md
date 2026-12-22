# Registro de decisoes

Use este arquivo para registrar decisoes que afetam a arquitetura, o produto ou o processo de desenvolvimento.

## Formato

Para cada decisao, registre:

- Data
- Contexto
- Decisao
- Alternativas consideradas
- Consequencias

## Decisoes registradas

### 2026-12-08 - Contexto persistente

- **Contexto:** O desenvolvimento continuara ao longo de varias conversas.
- **Decisao:** Manter o contexto em arquivos versionaveis dentro do projeto.
- **Alternativas consideradas:** Depender apenas do historico da conversa.
- **Consequencias:** O contexto precisa ser atualizado depois de cada etapa relevante.

### 2026-12-08 - Prototipagem antes da carcaça

- **Contexto:** A ideia envolve um dispositivo eletronico pequeno, com jogos, controles, bateria e uma carcaça personalizada.
- **Decisao:** Validar primeiro a eletronica e o firmware em prototipos; deixar o desenho e a montagem da carcaça final para depois.
- **Alternativas consideradas:** Construir diretamente o chaveiro final com dimensoes fixas.
- **Consequencias:** A primeira versao pode ser maior ou visualmente provisoria, mas reduz o risco de descobrir tarde problemas de consumo, ergonomia, cabos ou aquecimento.

### 2026-12-08 - Inicio do estudo pela XIAO ESP32-C3

- **Contexto:** A placa foi escolhida como referencia, mas os conceitos de microcontrolador, GPIO e interfaces ainda precisam ser estudados.
- **Decisao:** Comecar por USB-C, programa de teste, botoes, I2C e OLED; deixar bateria e carcaça para etapas posteriores.
- **Alternativas consideradas:** Comprar todos os componentes e montar o dispositivo completo de uma vez.
- **Consequencias:** O aprendizado sera incremental e os erros serao isolados antes de envolver bateria LiPo e montagem permanente.

### 2026-12-08 - Reaproveitamento condicionado da placa perfurada

- **Contexto:** Foi encontrada uma placa perfurada usada de aproximadamente 5 cm x 10 cm, ja com outros componentes soldados, alem de dois botoes.
- **Decisao:** Avaliar a placa e os botoes antes de reutilizar; nao assumir que a montagem existente e compativel com a XIAO ESP32-C3.
- **Alternativas consideradas:** Remover tudo imediatamente ou montar a XIAO diretamente sem inspeção.
- **Consequencias:** A placa pode economizar materiais, mas componentes desconhecidos, soldas ruins ou curtos podem danificar a XIAO.

### 2026-12-10 - Inventario inicial sem validacao funcional

- **Contexto:** Foram identificados componentes eletronicos soltos e uma placa perfurada com parte dos componentes soldados, mas nenhum item foi testado.
- **Decisao:** Tratar todo o inventario como nao validado; separar a identificacao visual da verificacao eletrica e inspecionar a placa antes de reutiliza-la.
- **Alternativas consideradas:** Considerar os valores nominais e a montagem existente como confirmados e iniciar conexoes imediatamente.
- **Consequencias:** O proximo estudo deve incluir verificacao do multimetro, identificacao dos componentes e testes individuais de baixo risco antes de conectar a XIAO ou usar alimentacao externa.

### 2026-12-10 - Reproducao da montagem do video como primeiro objetivo

- **Contexto:** A publicacao de referencia informa uma montagem com perfboard, OLED de 0,96 polegada, XIAO ESP32-C3, dois botoes, chave liga/desliga e bateria LiPo de 3,7 V.
- **Decisao:** Usar essa montagem como referencia do primeiro prototipo, sem introduzir componentes adicionais no circuito principal antes de entender e validar as conexoes.
- **Alternativas consideradas:** Adaptar imediatamente os componentes disponiveis ou redesenhar o projeto com outra arquitetura.
- **Consequencias:** Ainda sera necessario confirmar os modelos exatos da tela, da chave, da bateria e do circuito de carregamento/protecao antes da compra e da montagem.

### 2026-12-11 - Compras para o primeiro prototipo

- **Contexto:** O projeto precisava de uma placa de desenvolvimento, uma tela OLED e um cabo funcional para validar o multimetro.
- **Decisao:** Comprar esses tres itens e aguardar a entrega antes de iniciar a montagem e os testes eletricos.
- **Alternativas consideradas:** Usar imediatamente a placa perfurada e o multimetro com cabo possivelmente defeituoso.
- **Consequencias:** O primeiro prototipo podera ser validado com componentes novos, mas os modelos exatos da placa e da tela ainda precisam ser confirmados quando chegarem.

### 2026-12-11 - Modelos definidos para o primeiro prototipo

- **Contexto:** Os modelos dos itens comprados foram confirmados antes da entrega.
- **Decisao:** Usar a Seeed Studio XIAO ESP32-C3 e um modulo OLED SSD1306 I2C de 0,96 polegada, com resolucao de 128 x 64 pixels.
- **Alternativas consideradas:** Manter a placa e a tela sem especificacao definida ate a entrega.
- **Consequencias:** O estudo do firmware pode considerar a pinagem da XIAO ESP32-C3 e a comunicacao I2C do SSD1306, mas a montagem continua condicionada a conferencia fisica e aos testes.
