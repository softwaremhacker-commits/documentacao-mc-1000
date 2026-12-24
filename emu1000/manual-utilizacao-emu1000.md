# EMU1000 — Manual de Utilização

**EMU1000, versão 0.02 entregue (0.04 local em preparação)**

Preparado por Marcelo Coelho Silva.

A versão entregue é a **0.02**; a simulação da PL48 vigente
(pendrive e flash de 512 KiB/32 bancos) descrita neste manual é a
da **0.04 local em preparação**, ainda não entregue.

Simulador do CCE MC-1000 para Windows 32 bits. A tela de abertura,
o título da janela e o menu **Ajuda → Sobre** mostram o nome do
autor e a versão.

## 1. A máquina simulada

- CPU Z80A a **3,579545 MHz**, vídeo MC6847 (TEXT, GR, GR6, HGR,
  HGR2 e modos CG/RG), som AY-3-8910, teclado em matriz,
  joysticks e cassete, como no MC-1000.
- **Velocidade fiel**: a execução interna das ROMs e dos programas
  carregados segue o clock do hardware, sem aceleração. O
  simulador conta os ciclos executados pelo relógio do Windows e
  executa exatamente os ciclos correspondentes a 3,579545 MHz,
  desenhando cerca de 60 quadros por segundo. Um programa que
  demora 10 segundos no MC-1000 demora 10 segundos aqui; a fita
  também carrega no tempo dela (veja a ressalva de velocidade do
  player no capítulo 5).
- A IRQ de aproximadamente 368 Hz (NE555) é simulada, assim como
  o bip de tecla (`BEEP`/`NOBEEP`, estado em `PEEK(244)`).
- O som do AY-3-8910 e o bip saem pela API de áudio do Windows,
  com liga/desliga e volume no menu **Som**.

## 2. Teclado e joystick

- O teclado do PC é mapeado para a matriz do MC-1000: letras,
  dígitos, pontuação, Enter, espaço e Backspace (DEL). Shift e
  Ctrl do PC valem como SHIFT e CTRL do MC-1000; com Shift, as
  letras produzem os códigos minúsculos que o editor do BASIC
  expande para palavras-chave, como no teclado original.
- **Joystick do Windows** (menu **Teclado/Joystick**, liga/desliga
  salvo na configuração): o primeiro controle vira o joystick 1
  (em paralelo às teclas I/Q/Y/1/9 da matriz) e o segundo, o
  joystick 2 (H/P/X/0/@). Direções pelo eixo ou pelo POV; qualquer
  botão é o botão de ação. As setas do teclado e o Ctrl direito
  também acionam o joystick 1.
- Com a PL48 ligada, o **teclado USB do Windows alimenta também a
  porta PS/2 simulada** (scancodes do conjunto 2, com make/break),
  para uso com `INP(-2)`, `WAIT -2` e o editor PS/2 da ROM B.
  Como o mesmo teclado alimenta a matriz, ao ativar o editor PS/2
  no BASIC ligue **Teclado somente PS/2** no menu, para não
  digitar em dobro. Os LEDs comandados pela ROM (`OUT -2,237`
  seguido do valor) aparecem na barra de estado; os LEDs físicos
  do teclado do PC não são alterados.

Teclas do simulador: **F1** sobre, **F2** reset frio, **F3** reset
quente (EXIT, preserva o programa), **F5** play, **F6** parar,
**F7** gravar, **F8** rebobinar, **F9** avançar, **F10** inserir
fita.

## 3. Expansões (liga/desliga)

Cada expansão tem chave própria no menu **Expansões**, com o
estado salvo em `emu1000.ini`. **Alternar qualquer chave com a
máquina ligada faz reset frio** (programa e variáveis se perdem),
como conectar ou retirar a placa.

### IP1000 — interface de impressora

Simula a interface Centronics original (portas `$04`/`$05`):
com `PR#1`/`PR#2` na ROM A, o texto impresso sai para a
impressora do Windows (trabalho RAW na impressora padrão) ou
para `impressora.txt`, conforme o menu **Impressora**. O envio é
automático ao receber form feed (CHR$(12)) ou após 3 segundos sem
novos bytes; também há **Enviar agora**. Desligada, a porta
responde "ocupada" e o BASIC espera, como sem impressora.

### EM1000 — expansão de memória de 64 KiB

Simula a memória externa oficial: 64 KiB de RAM, com a RAM
interna suprimida (banner de 47386 BYTES com a ROM A). Como no
hardware, ela não honra a comutação VRAM/RAM da porta `$80`: a
região `$8000–$9FFF` da RAM externa vira uma cópia fantasma da
VRAM. Com a PL48 ligada, a EM1000 é ignorada (mesma porta de
expansão; a PL48 tem precedência).

### PL48 — placa do projeto

Com a PL48 ligada, a máquina roda a **ROM B paginada** (na 0.04
local: flash SST39SF040 de 512 KiB, 32 bancos de 16 KiB, latch de
5 bits na porta `$0A`, imagem `pl48-rom-b-512k.bin`; imagem de
64 KiB é aceita e espelhada nos 32 bancos) com **48 KiB** de RAM.
Sem a PL48, ROM A e 16 KiB (ou EM1000). Simulado conforme o projeto
vigente:

- **Pendrive USB via CH376S** (portas `$08`/`$09`, modo host USB;
  0.04 local): o meio é o arquivo-imagem `pendrive/pendrive.img`
  (setores de 512 B, FAT real dentro; criado virgem com 512 MiB na
  primeira vez — formate com o `FORMAT` da ROM B ou com o Format
  Pendrive): `SAVE "NOME"`/`LOAD "NOME"`, `PR#3`/`PR#4` com
  `PRINT`/`LIST`/`INPUT`/`INPUT A$,n`/`EXIT`, diretórios,
  `LIST ""`, `KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real
  FAT12/16/32 até 32 GiB, `TLOAD "JOGO.BIN"`,
  `TSAVE "NOME",endereço,tamanho`, resultado em
  `PEEK(240)`–`PEEK(243)`. Divergências declaradas em relação ao
  chip: apagar diretório apaga recursivamente, diretórios
  intermediários são criados, nomes inválidos são rejeitados e
  nomes longos são truncados na enumeração.
- **PS/2** (porta `$0B`, bit a bit DATA/CLK): teclado USB do
  Windows como teclado PS/2 (capítulo 2), `INP(-2)`/`OUT -2`,
  `WAIT -2`, detecção e editor PS/2 da ROM B, LEDs na barra de
  estado. Na ROM B vigente são dois modos: teclado detectado ao
  ligar/reset funciona como o teclado do MC-1000 (e o `PR#6`
  responde `?RECURSO INDISPONIVEL ERRO`); sem teclado, a porta é só
  comunicação, com o seletor `PR#6`. Mouse PS/2 não é simulado (a
  ROM também não o lê).
- **Centronics** (portas `$0C`/`$0D`): `PR#1`/`PR#2` saem para a
  impressora do Windows ou `impressora.txt`, como na IP1000.
- **RS-232** (UART 16C550 indexada, portas `$0E`/`$0F`): ligada à
  porta COM escolhida no menu **Serial RS-232** (ou loopback para
  teste). `PR#5` envia `PRINT`/`LIST` e lê `INPUT` pela serial;
  `INP(-1)`/`OUT -1,valor` e `WAIT -1` funcionam sem bloquear.
  Velocidade e formato seguem o divisor/LCR da UART (9600 8N1 na
  primeira ativação). Sem porta escolhida, a saída é descartada e
  a entrada fica vazia — o BASIC não trava.
- `CLEAR2`, `COLUMN 80`/`COLUMN 32`, `DEBUG`, `BEEP`/`NOBEEP`,
  `CIRCLE`, `GR6`/`COLOR2`/`HGR2`, `TSAVE`, `INPUT$`/`PUT$` (após
  `COLUMN`/`GR6`), `FORMAT`, `PRINT`/`HOME` na grade em gráfico,
  erros por extenso em português e `FAST`/`SLOW` (rareamento 1 em
  8 / pausa breve do espaço, `PEEK(864)`) funcionam como nas ROMs
  vigentes, porque quem executa é a própria ROM B.

## 4. Vídeo e som

Modos TEXT (32×16, com INV), semigráfico, GR (CG2 128×64), GR6
(CG6 128×192), HGR (RG6 256×192 preto/branco) e HGR2 (preto/verde),
com as duas paletas CSS. A fonte de texto é própria do simulador
(5×7), aproximando a do MC6847; cores e semigráficos são
aproximações declaradas. O som AY-3-8910 (3 canais, ruído e
envelope) é aproximado e sai a 44100 Hz pelo Windows, com volume
e liga/desliga no menu **Som**.

## 5. Player de fita do simulador

O controle do player pertence ao **programa simulador** (não é um
painel separado): o EMU1000 comanda o estado da fita — play,
gravar, parar, rebobinar, avançar, posição — como parte do seu
funcionamento, e o MC-1000 simulado lê e grava conforme esse
estado, como no hardware. Os comandos ficam nos botões abaixo da
tela, no menu **Fita** e nas teclas F5–F10; a barra de estado
mostra o estado, o nome da fita e o contador de posição/duração
em minutos:segundos. Se esta leitura estiver diferente do
pretendido, é este o comportamento a corrigir.

As fitas são arquivos `.wav` na pasta `fitas` (leitura: WAV PCM
de 8 ou 16 bits, mono ou estéreo; gravação: 44100 Hz, 8 bits,
mono). Fluxos de uso:

- **Carregar** (`LOAD`, `TLOAD`, `CLEAR2`/`COLUMN` na ROM A):
  insira a fita (**Inserir**, F10), digite o comando no BASIC e
  aperte **Play** (F5). A mensagem `REBOBINE A FITA E / REAPERTE
  O BOTAO PLAY` pode aparecer uma vez no início da leitura; a
  carga prossegue e termina com `OK`. Ao fim da fita, o player
  para sozinho.
- **Gravar** (`SAVE`, `TSAVE` na ROM A): digite o comando sem
  Enter, aperte **Gravar** (F7), escolha o arquivo WAV novo,
  tecle Enter no BASIC e, quando voltar o `OK`, aperte **Parar**
  (F6). O WAV é gravado nesse momento e já fica inserido para
  dar play.
- **Rebobinar/Avançar** movem a posição a 20×; **Parar**
  interrompe play/gravação; **Ejetar** retira a fita (gravando
  antes, se estiver gravando).

Fitas incluídas na pasta `fitas`: `freeway-mc1000.wav` e
`hero-mc1000.wav` (jogos, via `TLOAD`), `inteiros-mc1000a.wav`
(bloco INT32 do `CLEAR2` da ROM A), `texto-sem-usr-bloco.wav`
(bloco de texto do `COLUMN` da ROM A) e as variantes `-normal`
dos dois blocos, na velocidade nominal de fita.

Duas limpezas declaradas do player:

1. **Ajuste de velocidade**: a janela de calibração de cassete da
   ROM A é marginal para a fita na velocidade nominal que o
   próprio `SAVE` gera (meia-onda curta de ~16–17 amostras a
   44100 Hz); a ROM B alargou a janela e carrega sem ajuste. Ao
   inserir uma fita, o player mede a meia-onda
   curta do líder e ajusta a velocidade de play para o
   equivalente a 15 amostras, de modo que as fitas rápidas do
   projeto (14/27), as `-normal` (16/31) e as gravadas pelo
   próprio EMU1000 calibram e carregam. O contador mostra a
   posição no arquivo, não o tempo ajustado.
2. **Aparo da gravação**: o bit MIC é o mesmo bit 7 da varredura
   do teclado, então gravar antes/depois do `SAVE` capturaria
   ruído de varredura. Ao parar, o WAV é aparado para o sinal de
   cassete (do tom líder ao fim dos dados), com 1 s de silêncio
   no início e 0,5 s no fim.

## 6. Compatibilidades declaradas do simulador

A ROM B incluída na 0.04 local é a imagem vigente da PL48
(`rom-b/pl48-rom-b-512k.bin`, 512 KiB/32 bancos, CRC32
`81496283`), com o GETKEY da mailbox de E/S, a escrita da linha de
varredura do teclado no AY e a janela de calibração de cassete
corrigidos na própria ROM. O simulador não contorna nenhum desses
pontos para a ROM B.

Restam duas ajudas declaradas, para a ROM A e para sequências AY
do usuário, sem alterar as imagens das ROMs:

1. **Seleção do AY através da IRQ**: o tratador de IRQ muda o
   registrador selecionado do AY e não o restaura (a seleção não
   é legível no hardware); na ROM A, uma IRQ entre o `OUT ($20)`
   da varredura e o acesso seguinte faz a linha ir para o
   registrador errado. O simulador preserva a seleção do AY
   através da IRQ (salva no reconhecimento, restaura no RETI).
   Sequências AY de programa do usuário continuam precisando de
   `DI` para serem atômicas no hardware real.
2. **RAM ao ligar em `$FF`**: o simulador inicializa a RAM/VRAM
   com `$FF`, um estado possível de SRAM ao ligar. A ROM B não
   depende desse valor.

## 7. Limites declarados

- Impressora (spooler RAW), porta serial COM, joystick e saída de
  áudio usam as APIs do Windows e só o teste no Windows confirma
  cada integração com o hardware real do PC; no ambiente de
  desenvolvimento eles foram validados por compilação e pela
  lógica interna (loopback serial, buffer de impressão, fila de
  áudio).
- Vídeo: fonte própria, cores/semigráficos aproximados, sem
  artefatos de RF/NTSC. Som AY aproximado.
- CH376S: divergências listadas no capítulo 3. PS/2: sem mouse,
  LEDs só na barra de estado.
- A velocidade de play da fita é ajustada (capítulo 5); fora isso,
  a temporização é a do hardware.
- Projeto teórico, sem teste em hardware MC-1000 real; a validação
  foi por testes automatizados do simulador (boot A/B, BASIC,
  fita INT32/Freeway, gravação e recarga de programa, EM1000,
  IP1000, pendrive, Centronics, PR#5/PR#6, INP/OUT −1/−2, WAIT,
  FORMAT, CLEAR2 e
  COLUMN na ROM B).

## 8. Solução de problemas

- **Digitou e saiu em dobro com a PL48**: o editor PS/2 está
  ligado e o teclado alimenta matriz e PS/2. Ligue **Teclado
  somente PS/2** ou desligue **Teclado USB alimenta PS/2**.
- **`LOAD` não carrega**: confira se a fita está inserida, se o
  play foi apertado depois do comando e se a posição não está no
  fim (rebobine). A mensagem `REBOBINE...` uma vez é normal;
  repetida, a fita não calibrou — tente a outra variante do bloco
  (com ou sem `-normal`).
- **`PR#1` trava na ROM A**: a IP1000 está desligada. Ligue no
  menu **Expansões** (haverá reset frio).
- **Serial sem resposta**: escolha a COM no menu **Serial RS-232**,
  confira se outro programa não está com a porta aberta e teste
  com **Loopback** (`PR#5:PRINT "ABC"` seguido de `INPUT A$` deve
  devolver o texto).
- **Sem som**: menu **Som → Som ligado** e volume; confira a saída
  de áudio padrão do Windows.
- **Programa sumiu ao alternar expansão**: é o reset frio
  esperado; salve antes (fita ou pendrive) se for alternar.
