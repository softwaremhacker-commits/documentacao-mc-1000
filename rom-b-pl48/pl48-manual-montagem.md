# PL48 — Manual de montagem

Placa de expansão para o CCE MC-1000: **48 KiB de RAM** (16 KiB internos +
32 KiB externos), **ROM MC-1000B paginada de 64 KiB** (4 bancos de 16 KiB,
27C512/W27C512/SST27SF512), **cartão microSD** (CH376S), **RS-232**
(TL16C550C + MAX232, DB9 macho DTE), **impressora Centronics** (DB25 fêmea) e
**teclado PS/2** (mini-DIN 6 pinos). Sem jumper: conectada, a placa é
sempre 48 KiB com a ROM B; para usar o MC-1000 original de 16 KiB com a
ROM A interna, retira-se a expansão com o micro desligado.

Placa de **140 × 105 mm, 2 camadas**, furos M3 nos cantos. DB25, DB9 e
microSD ficam na borda norte, o PS/2 na borda leste e o conector de
expansão de 50 vias na borda sul. A montagem é SMD: lógica 74HC em SOIC,
SRAM 62256 em TSOP-I-28, UART TL16C550C em TQFP-48, MAX232 em SOIC,
cristais SMD e passivos 0805. O único CI em soquete é a ROM DIP-28,
para retirar e regravar. Diagramas: esquemático completo
(`pl48-schematic.pdf`) e renderização da placa com a posição dos
componentes (`pl48-board.png` / `pl48-placa.jpg`), no pacote de
fabricação. A serigrafia traz a referência de cada componente, o pino 1
de cada CI e conector e a identificação dos blocos; o valor de cada
referência está em `bom.csv`.

## 1. Antes de começar

- Estação de solda de ponta fina (cônica ou faca pequena para soldagem
  por arrasto no TQFP-48), **estação de ar quente** para retrabalho dos
  CIs SMD, estanho 0,5 mm, fluxo em gel, malha dessoldadora fina,
  pinça de ponta fina, lupa de bancada ou microscópio, álcool
  isopropílico, fita kapton, multímetro com continuidade e fonte de
  bancada com limite de corrente. Pulseira e manta antiestáticas: os
  CIs são soldados direto na placa, sem soquete.
- Gravador compatível com a ROM escolhida (família TL866/T48) para
  gravar `pl48-27c512.bin` (65.536 bytes) e verificar.
- Confira o sufixo e o encapsulamento exato de cada CI contra a BOM
  antes de soldar: SOIC, TSOP e TQFP de uma mesma função não são
  intercambiáveis no mesmo footprint. Em especial, a SRAM é
  **IS62C256AL-45TLI** (TSOP-I-28, pinagem igual à do DIP-28); não
  monte SRAM TSOP de outro fabricante sem conferir a pinagem — há
  variantes com numeração deslocada que não servem neste footprint.
- Nunca encaixe ou retire a placa, o cartão ou o teclado PS/2 com o
  micro ligado.

## 2. Lista de componentes

A lista completa, com encapsulamento e referência de cada item, está em
`bom.csv` no pacote. Resumo:

| Bloco | Componentes principais |
|---|---|
| RAM/ROM | U1 SRAM 62256 TSOP-I-28 ≤100 ns, soldada; U8 ROM 64K×8 DIP-28 (W27C512, SST27SF512 ou 27C512 UV com janela) em soquete |
| Lógica | 74HC688 ×4, 74HC74 ×3, 74HC32 ×3, 74HC04 ×3, 74HC00 ×2, 74HC244 ×2, 74HC175 ×2, 74HC86, 74HC30, 74HC138, 74HC08, 74HC374 — todos SOIC (14/16/20 pinos conforme a função), soldados |
| SD | U11 CH376S SOP-28, U12 74LVC125 SOIC-14, U13 AMS1117-3.3 SOT-223, soquete microSD, cristal SMD 5032 de 12 MHz + 2×15 pF, LED + 1 kΩ |
| RS-232 | U30 TL16C550C TQFP-48, U31/U32 MAX232 SOIC-16, cristal SMD Micro Crystal CC1V de 1,8432 MHz (CL=10 pF) + 2×15 pF, 8×1 µF cerâmico, DB9 macho 90° |
| Centronics | DB25 fêmea 90°, 12×47 Ω série, pull-ups 4,7 kΩ no status |
| PS/2 | mini-DIN6 fêmea de placa, pull-ups 4,7 kΩ, 2N7002 ×2, BAV99 (clamp), 10 µF, polyfuse F2 500 mA |
| Alimentação | polyfuse F1 750 mA hold de baixa resistência, 100 µF na entrada, 33×100 nF de desacoplamento |
| Conector | edge fêmea 50 vias estreito (laterais serradas, entalhe nos pinos 3/48) |

Passivos são 0805 SMD. O soquete DIP-28 da ROM é torneado; é o único
soquete de CI da placa e é essencial para regravar a ROM. Os capacitores
de carga dos cristais pressupõem o CL dos cristais da BOM (12 MHz
5032 com 15 pF; 1,8432 MHz CC1V CL=10 pF com 15 pF) — se trocar o
cristal, confira o CL no datasheet e ajuste.

## 3. Soldagem, na ordem

Solde do CI mais difícil para o mais fácil e dos componentes baixos para
os altos, com os conectores por último. Em todos os CIs, confira o
pino 1 na serigrafia antes de soldar: CI SMD soldado girado só sai com
ar quente.

1. **UART TL16C550C (TQFP-48, passo 0,5 mm)**: posicione com pinça,
   confira o alinhamento dos quatro lados, fixe dois cantos opostos e
   solde por arrasto com fluxo generoso. Remova pontes com malha
   dessoldadora e fluxo, sem forçar o ferro entre os pinos.
2. **SRAM 62256 (TSOP-I-28, passo 0,55 mm) e CH376S (SOP-28)**:
   trate a SRAM como o TQFP (arrasto + malha) e confira o pino 1. No CH376S, o pino 5 (TXD) é ligado ao
   GND — é isso que seleciona o modo paralelo.
3. **SOICs**: lógica 74HC, MAX232 ×2 e 74LVC125. Um CI por vez: fixe
   um pino de canto, confira orientação e alinhamento, depois solde os
   dois lados.
4. **SOT-23/SOT-223**: 2N7002, BAV99 e AMS1117-3.3 (a aba é a saída de
   3,3 V; solde a aba por último, ela puxa calor).
5. **Passivos 0805 e cristais SMD**: resistores, capacitores cerâmicos
   (inclusive o desacoplamento de 100 nF junto a cada CI), polyfuses
   F1/F2 e os cristais SMD de 12 MHz (5032) e 1,8432 MHz (CC1V), sem encostar a
   carcaça em trilhas ou pads vizinhos.
6. **Capacitores maiores e LED**: 100 µF da entrada, 10 µF do PS/2 e
   do microSD, 22 µF de tântalo da saída do regulador e LED D1 (ânodo
   para o resistor de 1 kΩ). Polaridade conferida na serigrafia antes
   de soldar — no tântalo SMD, a faixa marca o positivo.
7. **Soquete DIP-28 da ROM**: entalhe do pino 1 alinhado à serigrafia.
   A ROM só entra depois de gravada e das conferências sem energia.
8. **Conectores**: DB25, DB9 e microSD na borda norte, PS/2 na borda
   leste e, por último, o conector de expansão de 50 vias na borda
   sul. Solde primeiro um pino de cada, confira o alinhamento com a
   borda da placa e só então solde o resto; os pinos
   mecânicos/blindagem também são soldados. Nos conectores plásticos
   (microSD, PS/2), use o mínimo de tempo de ferro para não deformar
   o corpo.

**Inspeção.** Limpe o fluxo com álcool isopropílico e inspecione a
placa inteira com lupa ou microscópio: pontes entre pinos vizinhos
(sobretudo no TQFP-48 e na SRAM TSOP), pinos sem solda ou levantados,
0805 em pé (*tombstone*) ou com solda insuficiente, polaridade de
tântalo, capacitores e LED, e o pino 1 de cada CI contra a serigrafia.
Só passe às conferências elétricas com a inspeção visual limpa.

**Retrabalho.** Ponte em TQFP/TSOP/SOIC se resolve com fluxo e malha
dessoldadora. Para remover um CI SMD, use ar quente com bocal adequado,
proteja os vizinhos e os conectores plásticos com fita kapton e levante
o CI só com a solda de todos os pinos fundida; limpe os pads com malha
e inspecione trilhas e pads antes de soldar o substituto — a placa de
2 camadas tolera poucos ciclos de retrabalho no mesmo footprint. Nunca
retrabalhe com a ROM no soquete nem com cartão ou teclado conectados.
Depois de qualquer retrabalho, repita a inspeção visual e as
conferências sem energia antes de religar.

## 4. Conferências sem energia

Com multímetro, placa fora do micro e sem a ROM no soquete. Os demais
CIs estão soldados, portanto as leituras de resistência incluem a carga
deles: resistência baixa, porém não-zero, é esperada; curto franco
continua sendo defeito.

- Nenhum curto franco entre +5V, +3,3 V e GND.
- Sem curto entre pinos vizinhos do TQFP-48 e da SRAM TSOP; alimentação
  e terra de cada CI SMD em continuidade com os trilhos (+5V/GND; na
  SRAM TSOP, VCC é o pino 28 e GND é o pino 14; na UART TQFP-48, VCC é o
  pino 42 e VSS é o pino 18).
- Soquete da ROM: pino 1 só para BANKSEL1, pino 27 só para BANKSEL0
  (nenhum dos dois ao +5V), pino 22 ao GND, pino 20 só para a saída do
  decodificador; pino 18 do conector de expansão (~ROMCS) em
  continuidade com o +5V da placa; DSB64 (pino 34) com 10 kΩ ao GND.
- Nenhum contato do soquete microSD em continuidade com +5V: o cartão é
  3,3 V e só recebe o trilho de 3,3 V e as saídas do 74LVC125.
- DB25 pinos 18–25 em continuidade com GND; DB9 pino 5 com GND;
  mini-DIN6 pino 3 com GND e blindagem com GND.
- Continuidade do conector de expansão pino a pino até os destinos,
  sem curto entre vizinhos (atenção a +5V pino 1 × A11 pino 2 e +9V
  pino 33 × DSB64 pino 34).

## 5. Primeira alimentação na bancada

Alimente a placa com 5 V de bancada (fonte com limite de corrente em
~300 mA), ainda sem encaixar no micro:

- Consumo em repouso baixo (dezenas de mA sem cartão/teclado).
- +5V no TP5, 3,3 V no contato 4 do microSD e no pino 14 do 74LVC125,
  V3 do CH376S (pino 9) em torno de 3,3 V sem carga.
- BANK (saída do latch da porta $80) nasce em 1; BANKSEL0/BANKSEL1
  (TP1/TP2) nascem em 0 após pulso de /RESET.
- Decodificações: /PCS do CH376S só cai em $08/$09 com /IORQ; o latch
  de banco só responde a escrita em $0A; o bloco novo só responde em
  $0B–$0F. /CE da ROM só cai com endereço $C000–$FFFF, /MREQ e /RD
  baixos, /RFSH alto e ~ROMCE alto — force ~ROMCE a baixo e confirme
  que a ROM se cala (intertravamento).

## 6. Gravar a ROM e primeiro encaixe

1. Grave `pl48-27c512.bin` no chip escolhido, apagando antes conforme o
   tipo (UV ~15–21 min, ou elétrico no gravador) e verificando (verify).
   Em 27C512 UV, cubra a janela com etiqueta opaca. Não monte chip de
   32 KiB (27C256/28C256) nem DIP-32 (28C512) neste soquete.
2. Ponha a ROM gravada no soquete conferindo o pino 1.
3. Encaixe a placa no MC-1000 **desligado**, ligue e confira o banner:
   `MC-1000B CCE COLOR COMPUTER` / `47386 BYTES`. Se não subir,
   desligue, retire a placa e confirme o micro normal; depois
   investigue na bancada — não insista ligando e desligando.
4. Meça o +5V no TP5 em operação (meta ≥4,75 V), inclusive escrevendo
   no cartão, com teclado PS/2 e serial ativa. O consumo total típico
   é de 130–230 mA, pico ~375 mA.

## 7. Testes funcionais

**RAM e ROM.** `PRINT FRE(0)` perto de 47382; `CLEAR2` e `COLUMN 80`
ativam de imediato, `TEXT` volta; `DEBUG` entra e sai. Teste de memória
em $4000–$BFFF com padrões $00/$FF/$AA/$55 antes de confiar programas
grandes.

**SD.** Sem cartão: `OUT 9,6:OUT 8,87:PRINT INP(8)` imprime 168.
Com cartão FAT32 (só arquivos do usuário): `LIST ""` lista o diretório;
`SAVE "TESTE.BAS"`, confira no PC, `LOAD "TESTE.BAS"` de volta. Cartão
só se troca com os arquivos fechados, de preferência com o micro
desligado.

**Centronics.** Sem impressora, `PRINT INP(12)` lê o status (bits
BUSY//ACK/PE/SELECT//ERROR; pronta típica = 88). Com impressora ligada
e online pelo cabo do capítulo 8: `PR#1` e `PRINT "TESTE"` imprime;
`PR#2` imprime e mostra na tela; `PR#0` volta só à tela. Sem
impressora, cada caractere espera ~1,4 s e o BASIC continua.

**RS-232.** Plugue de loopback no DB9 ligando 2–3 (TX/RX) e 7–8
(RTS/CTS): inicialize a serial (função 13 da mailbox, ver manual do
BASIC) e envie um byte pela função 5; ele volta pela função 7. Com um
terminal de PC a 9600 8N1 (cabo direto DB9, a placa é DTE), o mesmo
teste nos dois sentidos. Taxas de 300 a 115200 pela função 4.

**PS/2.** Teclado ligado com o micro desligado. Em repouso,
`PRINT INP(11) AND 3` devolve 3 (DATA e CLK altos). Ligue o editor
PS/2 (função 19, arg=1) e digite: `INPUT`, `LIST` e edição funcionam
pelo teclado PS/2 e pelo teclado do micro ao mesmo tempo. Layout
ABNT2 é o padrão (função 18 troca para US). Caps/shift/setas/F1–F12
funcionam; acentos entram como caracteres soltos, sem composição.

## 8. Cabo DB25 → Centronics 36 vias (impressora)

A placa tem DB25 fêmea; a impressora paralela clássica tem conector
Centronics de 36 vias. O cabo é o padrão de impressora de PC:

- **Conectores**: DB25 macho com capa metalizada (lado da placa) e
  Centronics 36 vias macho com presilhas (lado da impressora).
- **Cabo**: manga blindada de 25 vias, **1,5–2 m recomendado, máximo
  prático 3 m**. Blindagem ligada à carcaça dos dois conectores e, no
  lado Centronics, também ao pino 17 (chassis GND).

| DB25 | Sinal | Centronics 36 |
|---:|---|---:|
| 1 | /STROBE | 1 |
| 2–9 | D0–D7 | 2–9 |
| 10 | /ACK | 10 |
| 11 | BUSY | 11 |
| 12 | PE (sem papel) | 12 |
| 13 | SELECT | 13 |
| 14 | /AUTOFD | 14 |
| 15 | /ERROR (/FAULT) | **32** |
| 16 | /INIT (/RESET) | **31** |
| 17 | /SELECTIN | **36** |
| 18–25 | GND | 19–30, 33 e 16 (ligar todos os retornos) |
| carcaça | blindagem | carcaça + 17 |

Não ligar: Centronics 15 e 34 (não usados) e **18 e 35 (+5V da
impressora — nunca ligar à PL48)**.

**Montagem do cabo:**

1. Corte o cabo, decapando ~25 mm de cada ponta; separe a malha.
2. Estanhe fios e terminais. Solde primeiro os terras (DB25 18–25),
   depois os dados (2–9), depois controle e status, conferindo cada
   fio com a tabela.
3. Atenção aos três cruzamentos: DB25 15→Centronics 32, 16→31 e
   17→36. Os demais sinais são pino a pino.
4. Isole com espaguete termorretrátil, solde a malha às carcaças, monte
   as capas e alivie a tração.
5. Teste continuidade pino a pino e ausência de curto entre vizinhos
   antes de ligar à impressora.

Um cabo de impressora de PC pronto (DB25 macho × Centronics 36) serve
direto, sem modificação.

## 9. Portas de E/S e software

| Porta | Leitura | Escrita |
|---|---|---|
| $08/$09 | CH376S dados/status | CH376S dados/comando |
| $0A | — | banco da ROM (D1D0) |
| $0B | PS/2: D0=DATA, D1=CLK | PS/2: bit=1 puxa a linha p/ baixo |
| $0C | status Centronics | dados Centronics |
| $0D | status Centronics | controle Centronics (bit=1 afirma o pino) |
| $0E | índice UART | índice UART (D2–D0) |
| $0F | registrador UART | registrador UART |

Na ROM B: `PR#1`/`PR#2` imprimem na Centronics da placa; serial e
PS/2 são acessados pela mailbox em 720–767 com `USR(0)` (funções
0–20, detalhadas no manual do BASIC); o editor PS/2, quando ligado,
convive com o teclado do micro. `SAVE`/`LOAD`/`SAVE*`/`LOAD*` aceitam nome entre aspas ou expressão string (`SAVE A$`, `SAVE "PROG"+".BAS"`); nome nu é fita. `BEEP ON`/`BEEP OFF` liga e desliga só o bip de tecla. As rotinas de E/S ocupam 2.322 bytes
do banco 1 da EEPROM ($C000–$C911); restam 37.604 bytes livres nos
bancos de extensão (12.361 no banco 1, 11.311 no banco 2, 13.932 no banco 3).

## 10. Problemas comuns

- **Tela morta ao ligar**: ROM ausente, apagada ou gravada errada (a
  ROM interna está sempre suprimida com a placa encaixada), ou placa
  mal encaixada. Retire a placa e confirme o micro normal.
- **Banner sem 47386 BYTES**: a RAM externa não responde — solda da
  SRAM TSOP, decodificação ou conector.
- **Um bloco inteiro morto** (serial, Centronics, PS/2, SD) com
  alimentação presente: ponte ou pino sem solda no CI SMD do bloco;
  inspecione com lupa antes de suspeitar do software.
- **SD não responde** (teste do 168 falha): TXD do CH376S soldado ao
  GND? RSTI baixo em operação? Cristal de 12 MHz oscilando? 3,3 V no
  soquete?
- **Impressora não imprime**: cabo (cruzamentos 15→32, 16→31, 17→36),
  impressora online/com papel, status em `INP(12)` (88 = pronta).
- **Serial muda**: confira baud dos dois lados (9600 8N1 padrão), cabo
  direto (a placa é DTE; para outro DTE use cabo null-modem) e o
  loopback 2–3/7–8.
- **PS/2 não digita**: editor ligado (função 19)? `INP(11) AND 3` = 3
  em repouso? +5V no pino 4 do mini-DIN6? Teclado USB com adaptador
  passivo só funciona se o teclado suportar protocolo PS/2.
- **Instabilidade geral**: meça o +5V no TP5 sob carga; fonte do
  exemplar cansada aparece primeiro com cartão + teclado + serial.
