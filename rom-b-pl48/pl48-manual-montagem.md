# PL48 — Manual de montagem e uso da placa

Placa de expansão para o CCE MC-1000, de **155 × 105 mm** (2 camadas): **RAM externa de 32 KiB**
(SRAM 62256), **ROM MC-1000B unificada paginada de 512 KiB**
(32 bancos de 16 KiB) na flash **SST39SF040 PLCC-32** em
soquete, armazenamento por **CH376S** em modo host USB
(pendrive USB no conector USB-A), **RS-232** (UART 16C550
DIP-40 em soquete + 2× MAX232, DB9 macho DTE), **impressora
Centronics** (DB25 fêmea) e **teclado PS/2** (mini-DIN6
genérico). Há uma única PL48 e uma única imagem de ROM B,
sem sufixo de revisão: `pl48-rom-b-512k.bin`, CRC32 `81496283`.

A paginação da ROM é feita por um **latch de 5 bits (74HC273) na
porta `$0A`**: os bits **D4–D0** do byte escrito selecionam o banco
(0–31) mapeado na janela `$C000–$FFFF`; D7–D5 são ignorados.
O **reset seleciona o banco 0**, o banco principal, de modo
que a máquina sempre liga no BASIC da ROM B. A troca de banco
é automática, feita pela própria ROM; o programador não vê
banco nenhum.

Preparado por Marcelo Coelho Silva.

## 1. Mapa de bancos da flash (resumo)

A flash SST39SF040 tem 512 KiB: A0–A13 vêm da CPU e
**A14–A18 são as saídas BANKSEL0–BANKSEL4 do latch** da
porta `$0A`. Cada banco ocupa 16 KiB da imagem
(`banco × 16384` é o deslocamento na flash) e aparece em
`$C000–$FFFF` quando selecionado.

| Banco | Conteúdo |
|---:|---|
| 0 | Principal: núcleo do BASIC, monitor `DEBUG` integral, vetores e bloco comum de troca. É o banco do reset e do uso normal. |
| 1 | E/S Centronics/RS-232/PS/2, tokens novos, despachante `B_EXT` e bootstrap do armazenamento. |
| 2 | Driver de armazenamento (pendrive via CH376S) e texto `COLUMN`. |
| 3 | Inteiros exatos `CLEAR2` e inteiros de 32 bits. |
| 4–31 | Reserva segura (cabeçalho, padrão DI/NOP, retorno seguro e bloco comum); nenhum conteúdo executável vigente. |

Escrever direto na porta `$0A` fora do mecanismo da ROM troca
a ROM sob o programa em execução e trava a máquina: em BASIC,
`OUT 10,n` só é seguro com `n` de 0 a 31 e sabendo que o
banco `n` passa a responder em `$C000–$FFFF` (o retorno ao
banco 0 é `OUT 10,0`). A porta `$0A` não se lê.

## 2. Antes de começar

- Estação de solda de ponta fina, estanho 0,5 mm, fluxo, malha
  dessoldadora, pinça, lupa, álcool isopropílico, multímetro e
  fonte de bancada com limite de corrente. Pulseira e manta
  antiestáticas.
- Gravador compatível com SST39SF040 (família TL866/T48) para
  gravar a imagem única da ROM B
  (`pl48-rom-b-512k.bin`, **524.288 bytes**, CRC32 `81496283`) na
  flash inteira
  e verificar. Imagem menor que 512 KiB não é a imagem
  vigente: confira o tamanho do arquivo antes de gravar.
- Confira encapsulamento e largura de cada CI contra a BOM:
  UART DIP-40 largo (600 mil), SRAM 62256 DIP-28 largo (600
  mil, não a skinny de 300 mil e não a CY62256, de endereços
  permutados), flash PLCC-32. Peça de procedência duvidosa
  (UART/SRAM) entra no soquete e é testada peça a peça.
- O controlador tem de ser o **CH376S** com interface
  paralela: o SOP-28 soldado na placa, em 5 V direto no
  barramento, com cristal próprio de 12 MHz (conferir o CL
  do exemplar contra os 15 pF montados). O CH376T SSOP-20
  não serve.
- Nunca encaixe ou retire a placa, o pendrive ou o teclado
  PS/2 com o micro ligado. O shunt do J32 também só muda
  com o micro desligado.

## 3. Lista de componentes (resumo)

| Bloco | Componentes principais |
|---|---|
| RAM/ROM | SRAM 62256 DIP-28 ≤100 ns em soquete; flash SST39SF040 PLCC-32 em soquete; latch de banco de 5 bits (porta `$0A`) |
| Lógica | 74HC em SOIC (14/16 estreito, 20 wide) conforme `bom.csv` da placa |
| Armazenamento | CH376S SOP-28 soldado + USB-A, cristal de 12 MHz |
| Energia | USB-C 6 pinos só energia (Rd de 5,1 kΩ em CC1/CC2), polyfuse, TVS, seleção inteligente de fonte externa de 5 V |
| RS-232 | UART 16C550 DIP-40 em soquete, 2× MAX232, cristal de 11,0592 MHz, DB9 macho 90° |
| Centronics | DB25 fêmea 90°, 47 Ω em série em dados/controles |
| PS/2 | mini-DIN6 genérico, pull-ups de 4,7 kΩ, série de 470 Ω, 2N7002 ×2, polyfuse de 500 mA hold |
| Conector | edge fêmea de 50 vias estreito (laterais serradas, entalhe nos pinos 3/48) |

A serigrafia traz a referência de cada componente e o pino 1;
o valor de cada referência está na BOM da placa.

## 4. Soldagem, na ordem

Do mais baixo para o mais alto, conectores por último, pino 1
conferido na serigrafia em cada CI.

1. **SOICs**: lógica 74HC (incluído o latch de banco de
   5 bits), MAX232 ×2 e o CH376S SOP-28. Um CI por vez:
   fixe um pino de canto, confira o alinhamento, solde os
   dois lados. No CH376S, atenção aos pinos não ligados, que
   ficam sem ligação.
2. **SOT-23/SOT-23-6** e proteções ESD junto aos conectores.
3. **Passivos 0805 e cristais SMD** de 11,0592 MHz e 12 MHz,
   polyfuses e o TVS (faixa = cátodo).
4. **Capacitores maiores** e bulks de alimentação.
5. **Soquetes**: DIP-40 da UART, DIP-28 da SRAM e PLCC-32 da
   flash, entalhe/marca do pino 1 alinhados à serigrafia. Os
   CIs só entram depois das conferências sem energia.
6. **Header do J32** junto à SRAM.
7. **Conectores**: DB25 e DB9 na borda norte; PS/2 e USB na
   borda leste; por último, o conector de expansão de 50 vias
   na borda sul. Solde um pino de cada, confira o alinhamento
   com a borda e solde o resto, inclusive blindagens. Nos
   plásticos (PS/2, USB-A, USB-C), mínimo de tempo de ferro.

**Inspeção.** Limpe o fluxo e inspecione com lupa: pontes
entre pinos vizinhos, pinos sem solda, 0805 em pé,
polaridade de eletrolítico e do TVS, pino 1 de cada CI e
soquete contra a serigrafia.

## 5. Conferências sem energia

Placa fora do micro, sem UART/SRAM/flash encaixados:

- Nenhum curto franco entre o trilho +5V, o +5V do conector e
  o GND (entre o +5V do micro e o +5V_EXT da entrada USB-C
  também não pode haver continuidade).
- **Soquete da flash**: A0–A13 só para o barramento da CPU;
  **A14, A15, A16, A17 e A18 só para BANKSEL0, BANKSEL1,
  BANKSEL2, BANKSEL3 e BANKSEL4** do latch da porta `$0A`,
  respectivamente — nenhum deles ao GND nem ao +5V; /WE ao
  +5V, /OE ao GND, /CE só para a saída do decodificador.
- USB-A: pino 1 (VBUS) só para o +5V_USB atrás do polyfuse,
  pino 4 e blindagem ao GND, D−/D+ sem curto com +5V ou GND.
- DB25 pinos 18–25 com GND; DB9 pino 5 com GND; mini-DIN6
  pino 3 e blindagem com GND.
- Continuidade do conector de expansão pino a pino, sem curto
  entre vizinhos (atenção a +5V pino 1 × A11 pino 2).

## 6. Primeira alimentação na bancada

5 V de bancada com limite de corrente em ~300 mA no caminho
do micro, sem encaixar no computador, ainda sem
pendrive/teclado/impressora:

- Consumo em repouso baixo (dezenas de mA); +5V no trilho da
  placa.
- **BANKSEL0–BANKSEL4 nascem em 0 após pulso de /RESET**
  (banco 0 selecionado).
- A fonte externa USB-C assume a placa
  com o micro ligado e é cortada com o micro desligado, sem
  retorno para o lado do micro.

## 7. Uso

- **Memória**: 48 KiB normais (16 KiB internos + externa
  `$4000–$BFFF`, janela `$8000–$9FFF` alternando VRAM/RAM pelo
  bit 0 da porta `$80`). O jumper **J32**
  seleciona alternativamente só os 32 KiB externos sobrepostos
  em `$0000–$7FFF` (RAM interna suprimida, janela de vídeo sem
  RAM atrás, `$A000–$BFFF` vazio) — o modo para máquina da
  mesma arquitetura com RAM interna defeituosa; trocar só com
  o micro desligado. A ROM detecta o modo no boot
  (`PEEK(100)` = 16/32/48).
- **Fonte externa**: carregador USB-C de
  5 V (2 A recomendado; 1 A atende o uso típico). Com o micro
  ligado, ela assume placa + pendrive + teclado PS/2; sem
  fonte, o micro alimenta tudo; com o micro desligado, a
  fonte é cortada mesmo plugada, sem retorno. Plugar a fonte
  antes de operar é o bom uso.
- **Armazenamento**: pendrive USB FAT12/FAT16/FAT32 de nomes
  8.3. O comando `FORMAT`, `FORMAT "ROTULO"` ou
  `FORMAT A$` do BASIC (rótulo opcional de até 11
  caracteres; sem rótulo, `MC1000`) pede confirmação `S/N`
  antes de apagar — cancelar não apaga nada e, sem
  pendrive, dá erro sem pedir confirmação. A formatação é
  real, do zero, com o tipo de FAT pelo tamanho do meio:

  | Tamanho do pendrive | FAT |
  |---|---|
  | 8 MiB a cerca de 16 MiB | FAT12 |
  | acima de 16 MiB até 2 GiB | FAT16 |
  | acima de 2 GiB até 32 GiB | FAT32, capacidade inteira |
  | acima de 32 GiB | FAT32 com partição de 32 GiB menos 1 MiB; o resto fica sem uso |

  O programa Format Pendrive também prepara o meio (ver o
  manual da ROM B).
- **PS/2, RS-232 e Centronics** como na ROM B: teclado ABNT2,
  `PR#5`/`INP(-1)`/`OUT -1`/`WAIT -1` para a serial,
  `INP(-2)`/`OUT -2`/`WAIT -2` para a porta PS/2 e
  `PR#1`/`PR#2` para a impressora.
- **ROM**: a janela `$C000–$FFFF` é o banco selecionado pelo
  latch de 5 bits da porta `$0A` (ver o mapa de bancos na
  seção 1). Para atualizar a ROM, retire a flash do soquete
  com o micro desligado, grave a imagem de 512 KiB inteira e
  verifique antes de reencaixar.
