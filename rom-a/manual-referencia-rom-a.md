# Manual de referência da ROM A do MC-1000

## Arquitetura, API de linguagem de máquina e payloads numerados

Preparado por Marcelo Coelho Silva.

Manual para programador em linguagem de máquina. Descreve a **ROM A**
de 16 KiB (`$C000`–`$FFFF`, banner `MC-1000A`): as 25 correções de
lógica da ROM original do CCE MC-1000, os modos gráficos residentes
`GR6`/`COLOR=n`/`COLOR2=n`/`HGR`/`HGR2`, o `CIRCLE` com plot direto
na VRAM, `INKEY$`, `BEEP`/`NOBEEP`, `FAST`/`SLOW` com leitura de
teclado rareada 1 em 8 em `FAST`, os 6 vetores avulsos de salto e os
**payloads numerados** de fita — tipo 1, inteiros exatos
`AB%`/`AB!` ativados pelo `CLEAR2`; tipo 2, gráficos/texto
(`COLUMN 32`/`80`, `PRINT`/`HOME` em gráfico, `INPUT$`/`PUT$`)
ativado pelo `COLUMN` ou pelo `GR6` — empilhados no topo da RAM
detectada (16, 32 ou 48 KiB). As instruções da expansão de
armazenamento e da placa PL48 são reconhecidas e falham com `?FI`
por limitação de hardware. **Nenhum comando BASIC original foi
sacrificado**; o residente ocupa 1.626 de 1.674 bytes fragmentados
(folga de 48 bytes; 88 bytes de folga conhecida no total, em
fragmentos de 2 bytes ou mais, com as rotinas internas enxutadas no
lugar — float, IRQ ociosa, despacho, `SHAPE`/colisão, `CIRCLE`,
limpeza gráfica e limpa-tela/scroll — sem mover os endereços
documentados de chamada). Erros nesta ROM são os códigos de duas
letras de sempre (`?XX ERRO` / `?XX ERRO EM n`).

Este é um de quatro documentos do conjunto da ROM A:
`manual-basic-rom-a.md` (uso do BASIC), `manual-payloads-rom-a.md`
(payloads: ativação, memória, erros), `manual-referencia-rom-a.md`
(este) e `manual-conversao-rom-a.md` (voltar ao MC-1000 original).
As listagens-fonte completas não fazem parte deste conjunto: os
fontes das frentes são a referência de intenção, e este manual
descreve o comportamento e os contratos da imagem vigente.

### Identificação desta ROM

| Arquivo | Faixa | Tamanho | CRC32 | SHA-256 |
|---|---|---:|---|---|
| `MC1000_ROM_A.zip` (ROM vigente) | — | 13.758 | `ef03bf1c` | `5eb542e0c73161d219f7c3341384756be8d33b5102f77194fc8cc0c1db4e0cc8` |
| `mc1000.ic17` | `$C000`–`$DFFF` | 8.192 | `c551f159` | `5261dca6d1cc09b45c5070b80af1d9543e2eaf17697e24e48918d28babf5cd0f` |
| `mc1000.ic12` | `$E000`–`$FFFF` | 8.192 | `70f05876` | `69852e4fc4d7996c59fb15820b5cc93a0eb51502541da50297f306b379e99440` |
| payload tipo 2 (fita `TXPRN`) | PIC empilhável | 2.672 | `50c76f49` | `ecd4897311b8750fcea7b02f5a0bdfed26c225e1606a3b9384c169851448c443` |
| payload tipo 1 (fita `INT32`) | PIC empilhável | 2.215 | `0eef723a` | `9c58e0a1512880849c7a94be57a47e213139dd0244d29790d6e8aeb7eafa348c` |

A ROM original de fábrica, base desta edição, tem CRC32 `8e78d80d`
(ic17) e `750c95f0` (ic12) — os mesmos que o MAME lista para a
máquina. No boot, o banner mostra `MC-1000A CCE COLOR COMPUTER` e
`14618 BYTES` (máquina de 16 KiB); `PEEK(54601)` devolve a letra da
variante e o byte seguinte, o caractere de versão (espaço nesta
versão). `FRE(0)` sem programa em 16 KiB: 14.614 no boot, 12.655 só
com inteiros, 12.198 só com gráficos/texto, 9.983 com os dois —
medição da imagem `af0b9abc`, com os mesmos tamanhos de payload; a
imagem vigente `ef03bf1c` difere no código residente e a medição
deve ser reconfirmada nela antes de qualquer publicação.

### Convenções

- Endereços em hexadecimal com `$`. "Destrói" lista registradores
  cujo valor não é preservado; flags são destruídas salvo indicação
  contrária.
- **[ROM A]** marca o que difere da ROM original: correção, recurso
  novo ou gancho.
- Contratos de registradores foram conferidos no código; quando um
  contrato é inferência da leitura (não provado por execução), o
  texto diz isso.
- Endereços internos de rotina que se moveram nas economias de
  código não são API: chame pelos vetores e endereços documentados
  (tabela de saltos `$C000`, vetores avulsos, variáveis de sistema).

### O que esta edição muda, em resumo

1. **25 correções** de erros de lógica (capítulo 9), sem mover
   nenhuma rotina original documentada: patches no lugar e
   trampolins em padding e código morto comprovado.
2. **Gráficos residentes**: `GR6` (CG6 128×192), `COLOR=n`/
   `COLOR2=n` (duas paletas), `HGR2` (RG6 preto/verde) e
   `CIRCLE X,Y,R`, R até 127, pelo algoritmo do ponto médio com plot
   direto na VRAM (ponto direto: a cauda do plot grava a máscara e o
   endereço sem passar pelo wrapper genérico por ponto; `UNPLOT`
   segue pelo caminho genérico).
3. **Payloads numerados de fita** (capítulo 10): tipo 1 inteiros
   (`INT32`, 2.215 B, ativador `CLEAR2`), tipo 2 gráficos/texto
   (`TXPRN`, 2.672 B, ativadores `COLUMN` e `GR6`), independentes de
   posição, empilháveis em qualquer ordem no topo da RAM detectada,
   com flag de 2 bits por área em `PEEK(256)`. Tipo 3 é a extensão
   de armazenamento: sem a expansão, as instruções dela dão `?FI`.
4. **`FAST`/`SLOW`**: em `FAST`, espaço sem efeito e leitura de
   teclado entre comandos rareada 1 em 8 (latência de ^C/^S de até 8
   comandos; `INKEY$` lê fresco na hora); em `SLOW`, leitura a cada
   comando e espaço provocando a pausa breve enquanto segurado; ^S
   pausa e ^C quebra nos dois modos; flag em `PEEK(864)`
   (`FAST`=0, `SLOW`=1). O rareamento é só do interpretador BASIC:
   rotinas LM via `CALL`/`USR` e os vetores `KEY`/`KEY_SCAN` leem
   direto.
5. **Palavras novas**: 16 tokens próprios `$E0`–`$EF` somados aos 96
   originais inalterados — programas antigos tokenizam idênticos
   (capítulo 8). `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`
   (`$E9`–`$EC`, `$EF`) e `PR#3`–`PR#6` são reconhecidos e dão `?FI`
   sem a expansão; `PR#0`–`PR#2` seguem o caminho original e `PR#7`
   em diante dá `?PI`.
6. **Vetores avulsos**: 6 vetores `JP` de 3 bytes
   (`PLOT_POINT` `$CCB7`, `LINE_DRAW` `$D48F`, `GFX_CLEAR` `$D4D9`,
   `VRAM_SHOW` `$DB39`, `VRAM_HIDE` `$F8A4`, `PRINT_INT` `$FCFD` sem
   sinal) — programa que os usa não roda na original.
7. **Janela `$8000`–`$9FFF`**: quem seleciona RAM ou VRAM é o bit 0
   do byte de modo enviado à porta `$80`; em repouso a porta recebe
   exatamente a sombra do byte de modo. `PEEK`/`POKE` é acesso cru;
   as rotinas que desenham mostram a VRAM transitoriamente e
   restauram o byte de modo ao sair.

## Sumário

1. Arquitetura e mapa de memória
2. Variáveis de sistema
3. Vídeo
4. Teclado, joystick e hooks
5. Som: AY-3-8910, música, SOUND/TEMPO
6. Cassete
7. Tabela de saltos `$C000` — API pública
8. Núcleo do BASIC: tokens, erros e formatos
9. As 25 correções e os recursos novos
10. Payloads numerados: contrato, ativação, inteiros, gráficos/texto, `INPUT$`/`PUT$`
11. Conta de espaço
12. Compatibilidade
13. Como conferir a imagem

## 1. Arquitetura e mapa de memória

Hardware: Z80A a 3,579545 MHz; vídeo MC6847 com 6 KiB de VRAM; som, matriz
de teclado/joystick e cassete pelo AY-3-8910 (clock do AY = metade do da
CPU, no driver do MAME); IRQ periódica de um NE555 a ~367 Hz (368 Hz no
cálculo do driver), sem timer programável. RAM interna de 16 KiB,
expansível a 64 KiB; ROM de 16 KiB em `$C000–$FFFF` (infraestrutura de
jogos + monitor DEBUG + interpretador BASIC). Na inicialização a ROM
também aparece sobreposta em `$0000` e sai dessa janela no primeiro acesso
a `$C000+` (modelo do driver do MAME).

### 1.1 Mapa de memória

| Faixa | Conteúdo |
|---|---|
| `$0000–$00FF` | Página zero: vetores RST/IRQ, vetores dos inteiros, sombras de porta/vídeo/cassete (1.2) |
| `$0100–$01FF` | Variáveis de sistema e do modo de jogo (música, teclado, hooks, placar/recordes, nome de fita) |
| `$0200–$02FF` | Buffer de linha do editor; no modo de jogo, ponto de entrada do programa (`$0200`) e pilha inicial |
| `$0300–$034D` | Modelo do BASIC copiado de `$D792` (trampolins USR/OUT/INP/WAIT, semente do RND, variáveis) |
| `$034E–$03D4` | Variáveis do interpretador, FAC, buffer de impressão (capítulo 2) |
| `$03D5–` | Programa BASIC tokenizado → variáveis simples → arrays → área livre → pilha (desce) → espaço de strings → himem |
| topo da RAM detectada | **[ROM A]** Payloads tipo 1/2 empilhados, quando carregados (himem logo abaixo deles; capítulo 10) |
| `$4000–$7FFF` | RAM de expansão (só com mais de 16 KiB) |
| `$8000–$97FF` | VRAM do MC6847 (6 KiB), quando o bit 0 da porta `$80` é 0; com bit 0 = 1, a janela `$8000–$9FFF` mostra RAM de expansão, se houver |
| `$9800–$9FFF` | Últimos 2 KiB da janela: VRAM expandida de 8 KiB em hardware modificado (nunca acessados pelo MC6847); **não emulada no MAME4droid** (capítulo 12) |
| `$A000–$BFFF` | RAM de expansão; com 64 KiB, `$0000–$BFFF` (48 KiB) são utilizáveis sob a ROM (a sonda devolve no máximo 48 em `PEEK(100)`) |
| `$C000–$DFFF` | ROM metade baixa (`mc1000.ic17`): tabela de saltos, kernel, modo de jogo, comandos gráficos/som, núcleo do BASIC |
| `$E000–$FFFF` | ROM metade alta (`mc1000.ic12`): núcleo do BASIC, matemática float, monitor DEBUG, trampolins das correções/gráficos/residente no antigo padding e em código morto comprovado |

Observações para quem programa em LM:

- A sonda de RAM do boot/warm roda com sombra/porta `$01` (bit 0 = 1),
  sem confundir VRAM com RAM, e devolve no máximo 48 em `PEEK(100)`:
  16 KiB (topo `$3FFF`, himem `$3EFF`, banner 14.618, `FRE(0)`
  14.614), 32 KiB (topo `$7FFF`, himem `$7EFF`, banner 31.002) ou
  48 KiB (topo `$BFFF`, himem `$BEFF`, banner 47.386). Himem inicial
  = topo − 257; pilha/espaço de strings = himem − 512. Programa,
  variáveis e strings atravessando a janela `$8000`–`$9FFF`: em
  `TEXT`/`HGR`/`HGR2` (bit 0 = 1) a RAM atrás da janela é acessível;
  em `GR`/`GR6` (bit 0 = 0) ela fica escondida durante o modo
  gráfico (não é apagada). Para `GR`/`GR6` com 48 KiB e dados
  grandes, limite o himem a `$7FFF` ou mantenha tudo fora da janela.
- Com a expansão externa EM1000, a RAM externa ignora a comutação
  VRAM/RAM da porta `$80` e continua respondendo em `$8000–$9FFF`
  (cópia fantasma da VRAM) — é hardware, não bug da ROM.
- O cartão de 80 colunas (MC6845, VRAM em `$2000–$27FF`, portas
  `$10/$11/$12`) é provisão de fábrica que nunca virou produto; a ROM tem
  o código completo dele e o detecta no boot. Com o cartão presente,
  o modo 80 original mantém prioridade; sem ele, o `COLUMN 80` ativa
  o mono 64×32 do payload tipo 2 (capítulo 10).

### 1.2 Página zero (`$0000–$00FF`)

| Endereço | Nome na listagem | Função |
|---|---|---|
| `$0000–$0002` | — | `$0002` recebe 0 quando o último canal de música desliga (resíduo sem outro uso) |
| `$000F` | — | Modo de texto atual: 0 = 32 colunas, ≠0 = 80 colunas |
| `$0030` | `RST30_VEC` | Vetor do `RST $30`: o monitor DEBUG instala `JP $F4F2` (breakpoint) |
| `$0038` | `IRQ_VEC` | Vetor IM1: o reset instala `JP $C55F` (IRQ de música). Não há NMI na ROM (`$0066` é RAM sem fonte no hardware) |
| `$0040–$006F` | — | Livre (não referenciado pela ROM) |
| `$0070–$00C9` | `VEC_0`–`VEC_29` | **[ROM A]** 30 vetores `JP destino` dos inteiros (capítulo 10). No boot apontam para o comportamento original |
| `$00CA` | — | **[ROM A]** flag "base já registrada" do carregador de payloads (capítulo 10) |
| `$00CB–$00CC` | `CLEAR2_RET` | **[ROM A]** Retorno do despachante salvo durante a ativação |
| `$00CD–$00CE` | `CAPCUR` | **[ROM A]** teto corrente dos payloads (himem máximo) |
| `$00CF–$00D8` | — | **[ROM A]** área do carregador: destino, novo teto, tamanho, modo de ativação, flag do texto; `TXBASE` (base do tipo 2) em `$00D9–$00DA` |
| `$00DB` | `MODE` | **[ROM A]** modo de texto/gráfico do payload tipo 2 |
| `$00DC` | — | **[ROM A]** contador/flags da leitura de teclado rareada — reservado, valor não garantido |
| `$00EF` | `INT_FLAG` | **[ROM A]** 1 = inteiros ativos, 0 = inativos (`PEEK(239)`) |
| `$00F0–$00F1` | `INTBASE` | **[ROM A]** base do payload tipo 1 (`PEEK(240)`/`PEEK(241)`) |
| `$00F2–$00F3` | `PIC_TGT` | **[ROM A]** alvo dos ajudantes de chamada/salto do payload, só durante a execução dele |
| `$00F4` | `BEEP_FLAG` | Bip de tecla: 1 = ligado (`BEEP`, nasce assim no boot frio), 0 = desligado (`NOBEEP`); warm preserva. Lido por `PEEK(244)` |
| `$00F5` | `PORT80_SHADOW` | Sombra da porta `$80` (modo de vídeo/CSS/banco) |
| `$00F6` | `COLOR_CUR` | Cor de desenho atual (0–3) |
| `$00F7–$00F8` | `CURSOR_SHOW_VEC` | Vetor "mostra cursor" (`$CB1D` 32 col, `$CB3F` 80 col) |
| `$00F9–$00FA` | `CURSOR_HIDE_VEC` | Vetor "esconde cursor" (`$CB2D` 32 col, `$CB3F` 80 col) |
| `$00FB–$00FC` | `CAS_START` | Cassete: endereço inicial do bloco (SAVE e destino forçado na carga) |
| `$00FD–$00FE` | `CAS_END` | Cassete: endereço final (exclusivo) do bloco |
| `$00FF` | `CAS_THRESHOLD` | Cassete: limiar de largura de pulso calibrado pela fita |

Um `POKE` nos vetores `$0070–$00CB` quebra os inteiros (o checksum só é
conferido no `CLEAR2`) — é o mesmo nível de proteção do trampolim
original em `$0300`.

### 1.3 Portas de E/S

| Porta | Função |
|---|---|
| `$04` | Impressora Centronics: leitura = busy (bit 0, via `RRCA` vira carry), escrita = strobe |
| `$05` | Impressora: dados |
| `$10/$11` | MC6845 do cartão de 80 colunas: registrador/dado |
| `$12` | Banco da VRAM de 80 colunas (bit 0) |
| `$20` | AY-3-8910: escrita = seleciona registrador |
| `$40` | AY-3-8910: leitura = dado do registrador selecionado |
| `$60` | AY-3-8910: escrita = dado do registrador selecionado |
| `$80` | MC6847 + banco de VRAM (1.4) |
| `$08`/`$09` | CH376 da expansão de armazenamento (dados/comando-status): sem a placa, sem função nesta ROM |
| `$0A` | latch de banco da placa de expansão: sem a placa, sem função nesta ROM |

As portas `$00/$02/$0D` (seleção de ROM/disco) são citadas no Manual de
Referência para expansões que nunca existiram; a ROM não as usa.
Nesta ROM nenhuma rotina escreve em `$08`/`$09`/`$0A`: são as portas
da expansão de armazenamento/PL48, cujas instruções são reconhecidas
e falham com `?FI` sem a placa.

### 1.4 Porta `$80`: modo de vídeo, CSS e banco da VRAM

| Bit | Significado |
|---|---|
| 7 | A/G: 0 = alfanumérico (texto), 1 = gráfico |
| 6 | A/S (semigrafico; a ROM não usa) |
| 5 | INT/EXT (conjunto de caracteres; a ROM não usa) |
| 4–2 | GM2–GM0: modo gráfico (`010` = CG3, `110` = CG6, `111` = RG6) |
| 1 | CSS: seleção de paleta (0 = paleta 1, 1 = paleta 2) |
| 0 | Banco da janela `$8000–$9FFF` para a CPU: 0 = VRAM visível, 1 = RAM de expansão (ou nada, em 16 KiB) |

A sombra em `$00F5` guarda o valor do modo. `VRAM_SHOW` (`$C886`) limpa o
bit 0 para a CPU escrever na VRAM; `VRAM_HIDE` (`$C879`) repõe o bit 0 (e
zera a porta `$12`). Quem escreve direto na VRAM em LM deve fazer o mesmo
e restaurar a sombra ao sair — em especial, `HGR`/`HGR2`/`TEXT` têm bit 0
= 1 no valor do modo, ou seja, fora das rotinas da ROM a CPU **não** vê a
VRAM nesses modos. `GR` (`$88`) e `GR6` (`$98`) já têm bit 0 = 0.

## 2. Variáveis de sistema

### 2.1 Página do modo de jogo (`$0100–$01FF`)

| Endereço | Nome | Função |
|---|---|---|
| `$0103` | `MUSIC_FLAG` | Música ligada (infraestrutura de jogo) |
| `$0104` | `PLAY_FLAG` | Reprodução de música/placar |
| `$0106` | `MODE_FLAG` | **Flag de modo: `$FF` = BASIC, `$00` = jogo (gaming), `$01` = transitório de carga** (capítulo 4) |
| `$0107–$0108` | `RANDOM` | Contador pseudoaleatório, somado de `$B2E7` a cada varredura de teclado |
| `$0109–$010A` | `RECORD_PTR` | Ponteiro da área de recordes |
| `$010B–$011A` | `RECORD_AREA` | Recordes: 8 pares de bytes (placares A/B), passo 2 |
| `$0113–$0114` | `DLNG` | Largura da linha de texto (32 ou 80) |
| `$0115/$0116` | — | Linha/coluna recebidas pela sequência `ESC =` |
| `$011B` | `KEY0` (283) | Código da última tecla varrida (base do `INKEY$`, capítulo 8.1); em modo de jogo, `KEY0–KEY3` = até 4 teclas simultâneas |
| `$011C` | `KEY0_COPY` (284) | Cópia do código feita por `KEY_POLL` |
| `$011D` | `KEY_PRESSED` (285) | Em modo BASIC **[MC-1000A]**: `$FF` = tecla pressionada na última checagem, `$00` = nenhuma; com `KEY0`, é a base do `INKEY$` (capítulo 8.1). Em modo de jogo é `KEY2` e não é tocado |
| `$011E` | `KEY_HANDLED` (286) | Em modo BASIC **[MC-1000A]**: código da tecla já tratada (detecção de borda p/ bip e CTRL-C/S). Em modo de jogo é `KEY3` |
| `$0120–$0122` | `JOB` | Hook chamado a cada varredura de teclado (padrão: `RET`) |
| `$0123/$0124` | `SCORE_A`/`SCORE_B` | Placares gravados nos recordes por `RECORD_ADD` |
| `$0125` | `COLLISION` | 1 = colisão detectada por `SHAPE_COLL` |
| `$0128` | — | Destino de saída do `PR#` (0 tela, 1 impressora, 2 tela+impressora; 3–6 são da expansão e dão `?FI` sem ela) |
| `$012D` | `COL80_FLAG` | Bit 1 = cartão de 80 colunas presente; bits 0/6/7 = estado da sequência `ESC`/`ESC =` do PUTCHAR |
| `$012E` | `KEYSW` | Tecla detectada e ainda não liberada (`KEY`/`KEY_POLL`) |
| `$012F` | — | Contador de piscamento do cursor |
| `$0130–$0132` | `JOBM` | Hook do cursor chamado a cada varredura (padrão: `JP $C0E9`; `POKE 304,201` = cursor estável, `POKE 304,195` = piscante) |
| `$0133` | — | Temporizador do piscamento |
| `$0139/$0142/$014B` | `VOICE1/2/3_STATE` | Estado das 3 vozes de música (blocos de 9 bytes) |
| `$0150` | `AY_REG7_SHADOW` | Sombra do registrador 7 do AY (mixer + direção das portas de E/S) |
| `$0157` | `RECORD_COUNT` | Número exibido na tela de recordes |
| `$0158` | `CAS_PAGE` | Página/modo durante a carga de fita (listras) |
| `$0159–$015A` | `LINE_START` | Início da linha atual na VRAM de texto |
| `$015B–$015C` | `CURSOR_POS` | Posição do cursor na VRAM de texto |
| `$015D` | `LCNT` (349) | Coluna atual do cursor |
| `$015E–$015F` | — | Fim de tela (byte baixo em `$015E` é inicializado no boot) |
| `$0163–$0164` | `SNAM` | Início da VRAM de texto (`$8000` ou `$2000`) |
| `$0165–$0166` | `SCREEN_END` | Fim da VRAM de texto (exclusivo) |
| `$016D/$0173/$0179` | `VOICE1/2/3_PTR` | Ponteiros dos streams de música |
| `$0172/$0178/$017E` | `VOICE3/2/1_BUSY` | Duração restante da nota por canal (0 = livre; é o que o `SOUND` espera) |
| `$017F–$018C` | `FILNAM_TLOAD` | Nome do bloco no TLOAD (14 caracteres) |
| `$018D–$019A` | `FILNAM` | Nome esperado/gravado no LOAD/SAVE (14 caracteres, comparado em 5) |
| `$01FD+3n` | — | Tabela de tópicos do modo de jogo (saltos `JP` por tópico) |

A inicialização fria **[MC-1000A]** zera `$0100–$01FF` inteiro
(correção #23); na ROM original placar/recordes/`KEY0`/`RANDOM` nasciam
com lixo de RAM.

### 2.2 Área do BASIC (`$0300–$03D4`)

O bloco `$D792–$D7DF` é copiado para `$0300` na entrada do BASIC
(`BASIC_EXIT`, `$CED6`, e no warm reset corrigido):

| Endereço | Função |
|---|---|
| `$0300–$0302` | `JP $CF2D` (BASIC pronto) |
| `$0303–$0305` | Vetor `USR` (padrão `JP $DEF6`, erro `?PI`; o usuário pode apontar para sua rotina) |
| `$0306–$0308` | Trampolim `OUT` (byte da porta remendado em `$0307` a cada uso) |
| `$0309–$0316` | Sub-rotina de divisão em RAM usada pela matemática |
| `$0317–$033D` | Semente/estado do `RND` e constantes |
| `$033E–$0340` | Trampolim `INP` (porta remendada em `$033F`) |
| `$0341` | — (variável do modelo) |
| `$0342` | `WIDTH_CUR`: largura de linha do PRINT (padrão 32) |
| `$0345–$0346` | `STACK_TOP`: topo da pilha / base do espaço de strings |
| `$0347–$0348` | `CUR_LINE`: linha em execução (0 = modo direto) |
| `$0349–$034A` | `TXTTAB`: início do programa (`$03D5`) |
| `$0351` | Comprimento máximo da linha no editor |
| `$0352` | `INVERSE_FLAG` |
| `$0353` | `PALETTE` **[MC-1000A]**: 0 = paleta 1 (CSS=0), 1 = paleta 2 (CSS=1) |
| `$0354` | Modo de plotagem: 1 = desenha (PLOT/DRAW/CIRCLE), 0 = apaga (UNPLOT/UNDRAW) |
| `$0355–$0356` | SP salvo pelo monitor DEBUG |
| `$0357` | `TRO_FLAG` (trace de linha) |
| `$0358` | `GFX_MODE`: 0 = TEXT, 1 = GR, 2 = HGR/HGR2, 3 = GR6 **[MC-1000A]** |
| `$0359/$035A` | Origem (x,y) do `SET` / último ponto plotado; no `CIRCLE`, só são atualizados quando o ponto passa pelo recorte (ponto fora da tela não os altera) |
| `$035B–$035C` | Linha atual do `AUTO` |
| `$035D` | Flag/passo do `AUTO` |
| `$035E–$035F` | Fim do intervalo do `LIST` |
| `$0360` | `SLOW_FLAG` (864): 0 = FAST, 1 = SLOW |
| `$0361` | Flag do `AUTO`/estado correlato |
| `$0362–$0389` | **[MC-1000A]** Área de trabalho dos inteiros e do CIRCLE: `TMP32` `$0362`, `ACC64` `$0366`, `SIGNB` `$036E`, `OPID` `$036F`, `SAVBC` `$0370`, `SAVHL` `$0372`, `MUL64` `$0376`, `CX/CY/COX2/COY2/CXLIM/CYLIM` `$037A–$037F`, ponteiro do plot do CIRCLE `$0380–$0381`. Sem referências na ROM original |
| `$038B` | `OVFLIT` **[MC-1000A]**: literal inteiro estourou 32 bits (vira float) |
| `$038C` | `TYPE` **[MC-1000A]**: tipo do valor no FAC — 0 float, 1 string, 2 int16, 3 int32 |
| `$038E` | `PRINT_COL`: coluna atual do PRINT do BASIC |
| `$038F` | `ARRAY_FLAG`: contexto DIM/subscrito |
| `$0390` | `STRING_FLAG`: o valor corrente é string |
| `$0392–$0393` | `MEMSIZ`: himem (topo da memória do BASIC) |
| `$03A2–$03A5` | Descritor temporário de string (capítulo 8) |
| `$03A6–$03A7` | `FRETOP`: topo do espaço de strings em uso |
| `$03A8–$03A9` | Ponteiro temporário de array |
| `$03AC` | Contexto de variável (FOR/DIM) |
| `$03AD` | Flag de continuação (`CONT`) |
| `$03AF–$03B0` | `TEXT_PTR`: ponteiro de texto do interpretador |
| `$03B1–$03B2` | Texto após subscrito de array |
| `$03B7–$03B8` | `VARTAB`: início das variáveis simples |
| `$03B9–$03BA` | `ARYTAB`: início dos arrays |
| `$03BB–$03BC` | `STREND`: fim dos arrays / início da área livre |
| `$03BF–$03C2` | `FAC`: acumulador float MBF32 (8.5); com inteiros ativos e `TYPE` ≥ 2, guarda o int32 cru little-endian |
| `$03C3` | Sinal do FAC durante operações |
| `$03C4–$03D4` | `PRINT_BUF`: buffer de conversão número→texto |

## 3. Vídeo

### 3.1 Modos

Todos os modos gráficos têm **32 bytes por linha** e VRAM em `$8000`;
origem (0,0) no canto superior esquerdo, y para baixo.

| Comando | Modo MC6847 | Resolução | Porta `$80` | VRAM | Formato de pixel |
|---|---|---|---|---|---|
| `TEXT` | alfanumérico | 32×16 caracteres | `$01` | 512 B (`$8000–$81FF`) | código de caractere por célula |
| `GR` | CG3 | 128×64, 4 cores | `$88` ou `$8A` (CSS) | 2.048 B | 2 bpp, pixel da esquerda nos bits 7–6 |
| `GR6` **[MC-1000A]** | CG6 | 128×192, 4 cores | `$98` ou `$9A` (CSS) | 6.144 B | 2 bpp, idem |
| `HGR` | RG6, CSS=1 | 256×192 | `$9F` | 6.144 B | 1 bpp, pixel da esquerda no bit 7; preto/branco |
| `HGR2` **[MC-1000A]** | RG6, CSS=0 | 256×192 | `$9D` | 6.144 B | 1 bpp; preto/verde |

Endereço do pixel: CG `VRAM + y*32 + x/4`, máscara por `x mod 4`
(`$3F,$CF,$F3,$FC` são os complementos na tabela `$F89F`); RG
`VRAM + y*32 + x/8`, máscara `$80,$40,$20,$10,$08,$04,$02,$01` (tabela
`$F8A7`). Entrar em modo gráfico limpa os 6 KiB da VRAM com zeros
(`GFX_CLEAR`, `$D4DC`), zera a origem do `SET` e desliga o piscamento do
cursor (`JOBM` = `RET`); `TEXT` limpa com espaços e restaura o opcode do
`JOBM` (sem restaurar o operando — se um jogo trocou o destino, o `TEXT`
herda o destino trocado). Em modo de 80 colunas, `GR`/`HGR`/`GR6` dão
`?TI ERRO`. Não há janela de texto reservada: com o payload `TXPRN` carregado, `PRINT` em modo gráfico
escreve texto legível na grade sobre o desenho (autoativação, ACTMODE
com bit 7; sem limpar o desenho nem travar comando gráfico); sem o
payload, escreve os bytes crus na VRAM gráfica. `HOME` em gráfico limpa
a tela e põe o cursor no canto sem sair do modo (residente, com ou sem
payload).

### 3.2 Cores e paletas

`COLOR=n` e `COLOR2=n` **[MC-1000A]**, n de 0 a 3 (fora da faixa, `?PI`),
selecionam a cor de desenho em `$00F6` **e** forçam a paleta: `COLOR=`
paleta 1 (CSS=0), `COLOR2=` paleta 2 (CSS=1), guardada em `$0353`. O que
está na VRAM é só o índice 0–3, então trocar de paleta muda a cor de toda
a tela na hora, sem redesenhar — inclusive em `HGR`/`HGR2`, onde
`COLOR=`/`COLOR2=` alternam preto/branco ↔ preto/verde sem apagar a
imagem. Em `TEXT`, guardam cor e paleta para o próximo modo gráfico, sem
tocar na porta.

| Índice | Paleta 1 (CSS=0) | Paleta 2 (CSS=1) |
|---:|---|---|
| 0 | verde | buff (bege) |
| 1 | amarelo | ciano |
| 2 | azul | magenta |
| 3 | vermelho | laranja |

Na ROM original o `HGR` já entrava com CSS=1 (porta `$9F`, preto/branco do
manual); por isso o espelho novo é `HGR2` = preto/verde (CSS=0, `$9D`).

### 3.3 Coordenadas e desenho

`PLOT x,y [TO x,y...]`, `UNPLOT`, `DRAW`/`UNDRAW` (relativos ao último
ponto) validam coordenadas por modo em `PARSE_COORD` (`$D377`, com
trampolim **[MC-1000A]** `coord_tramp` em `$F658` para o GR6): GR x 0–127,
y 0–63; GR6 x 0–127, y 0–191; HGR/HGR2 x 0–255, y 0–191; fora da faixa,
`?PI ERRO`. Em `TEXT`, `?TI ERRO`. A linha é Bresenham (`LINE_DRAW`,
`$D233`); o ponto é plotado em `PLOT_POINT` (`$D3DA`). A diagonal de 45°
até x=255, que travava a ROM original, termina por igualdade
(correção #2).

`CIRCLE (x,y,r)` **[MC-1000A]**, r de 0 a 127 (fora, `?FC ERRO`), desenha
pelo algoritmo do ponto médio (`x=0, y=r, d=3-2r`; 8 espelhos por
iteração) com recorte por ponto — centro perto da borda ou círculo maior
que a tela funcionam sem corromper a VRAM. O pixel não usa o `PLOT`
genérico: na entrada o CIRCLE escolhe uma vez entre `plotcg` (`$F7AF`,
modos coloridos) e `plotrg` (`$F7D0`, monocromáticos), guarda o endereço
em `$0380` e escreve direto na VRAM. Tempos em ticks, com parse: GR6 r=10 ≈108 mil, r=50 ≈269 mil; HGR r=10 ≈106 mil,
r=50 ≈260 mil — cerca de 2,7× (r=10) a 3,8× (r=50) mais rápido que o plot
genérico. `CIRCLE` é reconhecido quando seguido de `(`; variável chamada
`CIRCLE` continua válida.

### 3.4 Texto e PUTCHAR

`PUTCHAR` (`$C897`, vetor `$C00C`) recebe o caractere em **C**, preserva
HL/DE/BC/AF e trata controles:

| Código | Efeito |
|---|---|
| 7 (BEL) | bip |
| 8 (BS) | recua o cursor |
| 10 (LF) | desce uma linha |
| 11 (VT) | sobe uma linha |
| 12 (FF) | avança uma coluna (com quebra/bip no fim) **[corrigido #5]** |
| 13 (CR) | início da linha |
| 26 | limpa a tela |
| 27 (ESC) | inicia sequência: `ESC = linha coluna` posiciona o cursor (linha/coluna crus ou +32) **[corrigido #7]** |
| 30 | home |
| 61 (`=`) | segundo byte da sequência ESC |
| 127 (DEL) | apaga a célula à esquerda e recua uma **[corrigido #6]** |

O scroll (`SCROLL`, `$CA0E`) copia uma linha a menos e limpa a última com
espaços **[corrigido #11]**. A saída do BASIC (`CHAR_OUT`, `$DC1C`)
acrescenta largura (`$0342`), coluna (`$038E`), `PR#` e inverso
(`$0352`); `TAB` imprime espaços de verdade (rastro em INVERSE é
comportamento original, não bug). O cursor pisca pelo hook `JOBM`
durante a varredura de teclado — sem chamar `KEY`/`KEY?`, não pisca; a
IRQ não varre teclado nem pisca cursor.

## 4. Teclado, joystick e hooks

A matriz é varrida pelo AY: a linha é escrita no registrador 14 (porta de
E/S A, ativo baixo, linhas Y0–Y7) e as colunas lidas no registrador 15
(porta de E/S B: bits 0–5 colunas ativo baixo, bit 6 = SHIFT, bit 7 =
CTRL — e a entrada EAR do cassete força o bit 7, por isso gravador ligado
perturba o teclado). A decodificação é aritmética (linha × 6 colunas;
SHIFT soma `$20`, CTRL mascara), sem tabela de teclas. Não há auto-repeat
nem tratamento de ghosting.

- **Joystick é tecla**: o joystick 1 está em paralelo à linha Y1 da
  matriz — cima/baixo/esquerda/direita/botão equivalem a **I/Q/Y/1/9**; o
  joystick 2, a H/P/X/0/@ (mapa do driver do MAME). Qualquer leitura de
  teclado enxerga o joystick sem código especial.
- **`KEY_SCAN`** (`$C37F`, vetor `$C027`, o `SKEY?` da literatura): chama
  os hooks `JOB` (`$0120`) e `JOBM` (`$0130`), avança `RANDOM`, configura
  a direção do AY **[corrigido #18]** e varre a matriz. Retorna A = `$FF`
  se há tecla (código em `KEY0`), A = 0 se não há. Preserva HL/DE/BC.
- **`KEY_POLL`** (`$C347`, vetor `$C009`, o `KEY?`): debounce de duas
  varreduras (~7 ms); retorna A ≠ 0 com a tecla estável em `KEY0`/`$011C`
  e `KEYSW` = `$FF`, ou A = 0 sem tecla. Não bloqueia.
- **`KEY`** (`$C31B`, vetor `$C006`): espera apertar **e soltar**; retorna
  o código em A. Em modo BASIC apita ao detectar; em modo de jogo, não.
- **Modo de jogo** (`$0106` = 0, o gaming mode do TLOAD): a varredura
  guarda até 4 teclas simultâneas cruas em `KEY0–KEY3`
  (`$011B–$011E`), sem tradução de ENTER/espaço/DEL. Em modo BASIC
  (`$0106` = `$FF`) guarda só a primeira, traduzida (ENTER = `$0D`,
  espaço = `$20`, DEL = `$7F`). `POKE 262,0` no BASIC **não** resolve
  leitura de tecla: `KEY` bloqueia nos dois modos e o editor/INPUT
  quebram com a decodificação de jogo.
- **Laço do BASIC** **[corrigido #1]**: a cada comando, o interpretador
  checa o teclado só com `KEY_POLL`, sem esperar soltar; tecla comum não
  congela mais o programa, `KEY0` é atualizado e 285/286 sinalizam
  pressionada/tratada. Sobre esse estado, a função `INKEY$` (token
  `$E8`, capítulo 8.1) devolve a tecla como string sem bloquear —
  equivalente exato de `A$="":IF PEEK(285) THEN A$=CHR$(PEEK(283))`:
  `""` sem tecla, 1 caractere com tecla, sem fila nem consumo (tecla
  segurada repete a cada comando; a leitura é fresca — a primeira
  avaliação num comando varre o teclado na hora e avaliações
  repetidas no mesmo comando veem o mesmo estado). O joystick entra como
  tecla pelo mesmo caminho de `KEY0`/285. CTRL-C quebra e CTRL-S pausa
  antes do próximo comando, sem esperar soltar e sem entregar
  `CHR$(3)`/`CHR$(19)` ao `INKEY$` em programa rodando (a tecla que
  retoma da pausa também não é entregue); espaço em FAST não tem
  efeito e em SLOW provoca a pausa breve antiga (`DELAY BC=$80`) a
  cada comando enquanto segurado, sem pausa automática adicional
  entre comandos/LIST; o `INKEY$` devolve `" "` nos dois modos; o
  bip toca 1× por tecla nova, só em modo BASIC. Em `FAST` rodando, a
  leitura entre comandos é **rareada 1 em 8 comandos** (contador em
  `$00DC`, reservado; `PEEK(283)`/`PEEK(285)` podem estar até 7
  comandos atrás, e os hooks `JOB`/`JOBM` e o `RANDOM`, que moram
  dentro da varredura, acompanham a cadência); em `SLOW`, no modo
  direto, no editor, no `INPUT`, no `LIST` e na pausa do ^S a leitura
  é contínua. `INKEY$` sempre lê fresco e atualiza 283/285.
  `KEY`/`KEY?`/editor/INPUT e rotinas LM via `CALL`/`USR` leem
  direto, sem relação com a cadência do laço — o rareamento é só do
  interpretador BASIC. O hook `JOB` do Ensjo (contorno
  antigo) é incompatível com esta ROM e deve ser removido.
- **Hooks**: `JOB` (`$0120`) e `JOBM` (`$0130`) são `JP`/`RET` em RAM
  chamados de dentro da varredura, com HL/DE/BC salvos na pilha pela
  varredura. Quem instala hook próprio deve preservar registradores e
  retornar com `RET`; ocupar `JOB` exige encadear o anterior.

## 5. Som: AY-3-8910, música, SOUND/TEMPO

Portas: `$20` seleciona registrador, `$40` lê, `$60` escreve. O latch de
seleção é só de escrita no hardware: não há como ler qual registrador
estava selecionado, então sequências AY próprias precisam de `DI` para
serem atômicas frente ao tick da IRQ (que termina com o registrador 7
selecionado, como no original).

| Reg | Função |
|---:|---|
| 0/1, 2/3, 4/5 | Período de tom dos canais A/B/C (fino/grosso) |
| 6 | Período de ruído |
| 7 | Mixer (bits 0–5: tom/ruído por canal, ativo baixo) + direção das portas de E/S (bit 6 = IOA, bit 7 = IOB; 1 = saída) |
| 8/9/10 | Volume A/B/C (bit 4 = usa envelope) |
| 11/12 | Período do envelope (fino/grosso) |
| 13 | Forma do envelope (escrever redispara) |
| 14 | Porta de E/S A: linhas do teclado/joystick (saída) e saída MIC do cassete (bit 7) |
| 15 | Porta de E/S B: colunas do teclado (entrada), SHIFT/CTRL e entrada EAR do cassete (bit 7) |

A sombra do registrador 7 fica em `$0150`. A IRQ de música (`$C55F`,
~367 Hz) salva/restaura AF/HL/DE/BC, avança as 3 vozes (estado em
`$0139/$0142/$014B`, streams em `$016D/$0173/$0179`, terminadores
`$EE`/`$FF`) e **[corrigido #17]** restaura a direção das portas de E/S
que havia antes do tick, combinada aos tons da sombra. Não toca o latch
de linha (reg 14), então não corrompe varredura em andamento.

- `TEMPO a,b,c` (`$CF9A`): a = frequência do envelope 0–255, b = compasso
  0–3, c = canal 1–3. `SOUND x,y,z` (`$CFCE`): x = nota (96 notas, tabela
  de períodos em `$C49F`), y = duração 0–255, z = canal 1–3; enfileira no
  canal e espera ele liberar — **[corrigido #21]** com `DI` e canal
  ocupado a nota é descartada em vez de travar; com `EI`, espera com teto
  de ~7,3 s.
- **Bip** (`BEEP`, `$C0FC`, vetor `$C060`): usa o canal C com a tabela em
  `$C11F`; **[corrigido #19]** salva/restaura os registradores 4/7/10/13 e
  a sombra, e **[corrigido #16]** preserva o estado de interrupção do
  chamador (idem a leitura do reg 15 em `$C465`). Ressalva: reescrever o
  reg 13 redispara o envelope, e a leitura do reg 13 pode variar entre
  chips/clones do AY.

## 6. Cassete

O armazenamento desta ROM é só a fita cassete. Nome entre aspas ou
expressão string no `SAVE`/`LOAD`, e os canais `PR#3`/`PR#4`, são da
expansão de armazenamento: sem ela, as instruções de arquivo dão
`?FI` e o `SAVE`/`LOAD` de fita segue o caminho original.

Formato de bloco (o de sempre, inalterado): tons líder de calibração,
nome de até 14 caracteres terminado em CR, cabeçalho de 4 bytes (início
lo/hi, fim lo/hi), dados de início a fim−1. Cada byte vai com bit de
start + 8 bits LSB primeiro + **paridade ímpar**; não há checksum de
bloco — byte errado com paridade certa passa (por isso os payloads têm checksum próprio, capítulo 10). A velocidade é calibrada
pela própria fita (limiar em `$00FF`); a nominal é ~1200 baud. Durante a
carga há `DI`, o AY é configurado para entrada (EAR) e a porta `$80`
alterna 1/3 a cada 256 bytes (listras na tela, intencionais); na volta,
`EI` **[corrigido #15]** e a porta `$80` volta a 1 — quem chamou em modo
gráfico deve restaurar a sombra `$00F5` (o carregador de payloads faz isso).

- **`CAS_LOAD_NAME`** (`$C162`, vetor `$C00F`): lê líder e nome para
  `$017F` (TLOAD) / compara com `$018D` via `CMP_FILENAME` (`$EA6D`,
  5 caracteres). **`CAS_LOAD_DATA`** (`$C188`, vetor `$C015`): lê
  cabeçalho e dados para `($00FB)`, usando do cabeçalho só o comprimento.
  Erro de paridade/nome/timeout imprime
  `REBOBINE A FITA E / REAPERTE O BOTAO PLAY` (`$C2B5`) e retorna NZ no
  BASIC (o chamador repete a busca) ou volta ao início no TLOAD. Não há
  BREAK durante a carga; abortar é reset.
- **Validação** **[corrigido #9]**: cabeçalho com fim ≤ início, destino
  `< $0100` ou destino+comprimento `> $C000`/com wrap é rejeitado **sem
  escrever na memória**, pelo caminho de erro/retry original. Expansão
  até `$BFFF` é liberada, inclusive a janela `$8000–$9FFF` (em máquina de
  16 KiB uma carga para lá cai na VRAM, limitada). O SAVE valida
  `($00FB)`/`($00FD)` com os mesmos limites antes do líder; rejeição
  retorna A = 0, carry = 1, `EI`, sem tocar a fita.
- **Timeout** **[corrigido #10]**: espera de borda com teto de ~3,9 s por
  fase e tetos de pulsos rejeitados na calibração/sincronismo; sem fita
  ou fita parada vira erro tratável e a busca repete — apertar PLAY tarde
  funciona. O laço de contagem mudou de 29T para 42T e os limites foram
  reescalados (curto D 16..33, longo 44..95); fita marginal falha em
  retry com mensagem, sem corrupção.
- **`CAS_SAVE`** (`$C4B7`, vetor `$C012`): grava nome (`$018D`), cabeçalho
  `($00FB)`/`($00FD)` e dados, com paridade gerada em `CAS_WRITE_BYTE`
  (`$C51E`). Retorna A = 1, carry = 0, `EI` **[corrigido #15]**.
- **`TLOAD`** (`$C154`, vetor `$C01B`; comando em `$D519`): carrega o bloco
  para `$0100`, grava `$0106` = 0 (modo de jogo), `SP = $0200`,
  `JOBM = RET`, `KEY0` = 0, faz `EI` **[corrigido #15]** e salta para
  **`$0200`** (`JP (HL)` em `$C1D6`). É a entrada do gaming mode: o
  programa de jogo mora a partir de `$0200`, com variáveis em
  `$0100–$01FF` e a tabela de saltos `$C000` como API. Jogos existentes
  (Freeway/HERO) rodam sem mudança; fazem `DI` próprio antes de instalar
  IRQ própria.
- `LOAD`/`SAVE` de programa BASIC (`$EA1D`/`$E9AA`) usam nome de até 5
  caracteres; `LOAD*`/`SAVE*` (`$DE88`/`$DE8A`) salvam/carregam matrizes
  (strings rejeitadas). Formato de programa e de fita inalterados:
  fitas existentes continuam compatíveis.

## 7. Tabela de saltos `$C000` — API pública

33 vetores `JP` de 3 bytes (`$C000`–`$C060`), mesmos endereços nas
ROMs da família, agrupados na tabela por sistema, teclado/texto, fita,
matemática/tempo, vídeo/modo de jogo e impressora/som. A única
diferença de destino é o `$C003` (EXIT/warm) **[MC-1000A]**: aponta
para o trampolim `warm_exit` (`$FD29`), que restaura o estado e volta
ao BASIC preservando o programa (correção #24). Chame sempre pelo
vetor, nunca pelo destino: destinos internos podem ganhar trampolim;
o vetor, não.

| Vetor | Grupo | Destino | Nome | Parâmetros | Retorno / destrói |
|---|---|---|---|---|---|
| `$C000` | Sistema | `$C063`→`cold_init` `$FD00` | RESET | — | Não retorna: init fria completa, banner e prompt do BASIC |
| `$C003` | Sistema | `warm_exit` `$FD29` | EXIT | — | Não retorna: warm reset, **preserva o programa**, limpa variáveis, restaura IRQ/hooks/vídeo/AY, himem com teto se inteiros ativos |
| `$C006` | Teclado/texto | `$C31B` | KEY | — | A = código da tecla, após apertar e soltar. Destrói A/flags |
| `$C009` | Teclado/texto | `$C347` | KEY? | — | A ≠ 0 e `KEY0` = tecla estável; A = 0 sem tecla. Não bloqueia |
| `$C00C` | Teclado/texto | `$C897` | PUTCHAR | C = caractere/controle | Preserva HL/DE/BC/AF |
| `$C00F` | Fita | `$C162` | CAS_NAME | nome esperado em `$018D` (BASIC) | NZ = erro/repetir busca; destrói registradores, `DI` durante, `EI` na volta |
| `$C012` | Fita | `$C4B7` | CAS_SAVE | `($00FB)` início, `($00FD)` fim, nome em `$018D` | A = 1/carry 0 ok; A = 0/carry 1 rejeitado sem gravar |
| `$C015` | Fita | `$C188` | CAS_DATA | destino em `($00FB)` | NZ = erro de leitura/validação; dados em `($00FB)` |
| `$C018` | Teclado/texto | `$C0DE` | PRINT_STR | HL = string terminada em 0 | HL no terminador; destrói A/C/flags |
| `$C01B` | Fita | `$C154` | TLOAD | fita montada | Não retorna: carrega p/ `$0100`, modo de jogo, salta `$0200` com `EI` |
| `$C01E` | Teclado/texto | `$DAC9` | LINE_EDITOR | — | Edita linha no buffer `$0200`; carry = CTRL-C; destrói registradores |
| `$C021` | Teclado/texto | `$C7CE` | HOME | `$000F` escolhe 32/80 col | Limpa a tela de texto e posiciona o cursor; destrói A/BC/HL/flags |
| `$C024` | Sistema | `$C55F`→`irq_entry` `$F9BE` | IRQ | — (vetor IM1 em `$0038`) | Tick de música; preserva AF/HL/DE/BC, `EI`+`RETI` |
| `$C027` | Teclado/texto | `$C37F` | KEY_SCAN (SKEY?) | — | A = `$FF` com tecla em `KEY0`, A = 0 sem; chama hooks `JOB`/`JOBM`; preserva HL/DE/BC |
| `$C02A` | Matemática/tempo | `$C46E` | MUL8 | A × C | HL = produto; A volta ao valor original (8 rotações), BC/DE preservados |
| `$C02D` | Matemática/tempo | `$C483` | DIV16_8 | HL ÷ C (exige H < C) | Carry = 1: L = quociente, H = resto; carry = 0: estouro (H ≥ C), HL intacto. BC preservado, destrói A |
| `$C030` | Vídeo/modo de jogo | `$CB61` | VRAM_CLEAR | B = byte de preenchimento | Preenche `$8000–$87FF` com B; destrói A/HL/flags. Exige VRAM visível (bit 0 da porta `$80` = 0) |
| `$C033` | Vídeo/modo de jogo | `$CB64` | VRAM_FILL | HL = início, B = byte | Preenche de HL até `$87FF`; idem |
| `$C036` | Vídeo/modo de jogo | `$CB6D` | DRAW_5LINES | DE = fonte (5 bytes), HL = destino VRAM | Copia 5 linhas com passo de 32 bytes; destrói A/B/DE/HL/flags |
| `$C039` | Vídeo/modo de jogo | `$CB7D` | SCORE_SCREEN | placares em `$0100+` | Tela de placar do modo de jogo (GR, limpa VRAM); destrói registradores |
| `$C03C` | Vídeo/modo de jogo | `$CB8A` | DRAW_NUMBER | A = valor | Número grande em `$8040`; destrói registradores |
| `$C03F` | Vídeo/modo de jogo | `$CB8D` | DRAW_SCORE_NUM | A = valor, DE = destino VRAM | Número de 2 dígitos (limitado a 99 **[corrigido #20]**); destrói registradores |
| `$C042` | Vídeo/modo de jogo | `$CBAD`→`digit_draw` | DRAW_DIGIT | B = dígito, C = byte somado aos pixels, DE = destino | Dígito 5×2 da fonte `$CCFF`; só escreve se couber em `$8000–$97FF` **[corrigido #20]** |
| `$C045` | Vídeo/modo de jogo | `$CBD5` | GAME_TOPIC | A = tecla/tópico | Tela de tópico do modo de jogo (CTRL-H); destrói registradores |
| `$C048` | Sistema | `$C30E` | DELAY | BC = contagem | Atraso ≈ BC × 210 × ~13T; BC = 0 na volta, destrói A/flags |
| `$C04B` | Vídeo/modo de jogo | `$CD95` | RECORD_SCREEN | recordes em `$010B+` | Não retorna (laço esperando tecla): tela de recordes |
| `$C04E` | Vídeo/modo de jogo | `$CE6E`→`record_guard` | RECORD_ADD | `SCORE_A`/`SCORE_B`, `($0109)` ponteiro | Anexa o placar aos recordes; ponteiro fora de `$010B–$011B` ímpar é ignorado **[corrigido #20]** |
| `$C051` | Vídeo/modo de jogo | `$CCBA`→`shape_draw` | SHAPE | HL = base VRAM, DE = lista (delta,valor) terminada em `$FF` | A = `$FF`, Z; preserva HL/DE/BC/IX; só escreve em `$8000–$97FF`, teto de 8.192 pares **[corrigido #20]** |
| `$C054` | Vídeo/modo de jogo | `$CCD7`→`shape_coll` | SHAPE_COLL | idem | Idem; `COLLISION` (`$0125`) = 1 se algum byte diferia ou caiu fora da VRAM |
| `$C057` | Vídeo/modo de jogo | `$CB8F`→`digit_clamp` | DRAW_NUMBER2 | A = valor, DE = destino, H = suprime zero à esquerda | Número de 2 dígitos limitado a 99; destrói registradores |
| `$C05A` | Impressora/som | `$C0CB`→`prn_timeout` | PRN_SEND | C = caractere | Carry = 1 se não enviou (timeout ~1,4 s **[corrigido #25]**); preserva A/C |
| `$C05D` | Impressora/som | `$C0DA` | PRN_STATUS | — | Carry = impressora ocupada; destrói A/flags |
| `$C060` | Impressora/som | `$C0FC`→`beep_new` | BEEP | — | Bip no canal C; salva/restaura AY 4/7/10/13, sombra e estado de interrupção **[corrigido #16/#19]** |
Notas de contrato:
- Rotinas de vídeo/placar/shape pressupõem a VRAM visível para a CPU
  (bit 0 da porta `$80` = 0, como em `GR`/`GR6` ou após `VRAM_SHOW`).
  `SCORE_SCREEN`/`RECORD_SCREEN` forçam a porta para `$88` elas mesmas.
- `KEY`/`KEY?`/`KEY_SCAN` chamam os hooks e reconfiguram a direção do
  AY; quem usa o AY para E/S própria deve reconfigurar o reg 7 depois.
- O monitor DEBUG instala `RST $30` → `$F4F2`; fora dele, `$0030` é RAM
  livre. `CALL` do BASIC chama endereço decimal qualquer (ex.:
  `CALL 49169` = `$C001`, um byte dentro do primeiro vetor — prefira o
  vetor exato).

### 7.1 Vetores avulsos de salto — extensão A/B

Seis vetores de 3 bytes (`JP` para rotina interna existente, sem
código novo), nos mesmos endereços nas ROMs da família. Programa que usa
qualquer um deles **não roda na ROM original**.

| Vetor | Endereço | Destino | Convenção |
|---|---|---|---|
| `PLOT_POINT` | `$CCB7` | `JP $D3DA` | A = x, B = y; modo `$0358`, cor `$00F6`, desenha/apaga `$0354`, sem limites; preserva BC/DE/HL |
| `LINE_DRAW` | `$D48F` | `JP $D233` | H = x1, L = y1, A = x2, B = y2 |
| `GFX_CLEAR` | `$D4D9` | `JP $D4DC` | limpa os 6 KiB da VRAM; preserva HL/DE |
| `VRAM_SHOW` | `$DB39` | `JP $C886` | mostra a VRAM (porta `$80`, sombra `$00F5`); preserva AF e os demais |
| `VRAM_HIDE` | `$F8A4` | `JP $C879` | esconde a VRAM (portas `$12`/`$80`, sombra `$00F5`); preserva AF e os demais |
| `PRINT_INT` | `$FCFD` | `JP $EE8B` | HL decimal **sem sinal**, 0–65535, sem CRLF; destrói o FAC. HL = `$FFD6` imprime `65494`, não `-42` |

O despachante de extensão da placa PL48 não existe nesta ROM:
`$C14E` é código comum e não deve ser chamado como despachante.

## 8. Núcleo do BASIC: tokens, erros e formatos

### 8.1 Tokens e despacho

Palavras-chave: 96 tokens originais `$80–$DF`, primeira letra com
bit 7, mais 16 palavras novas com token próprio `$E0–$EF` (112 no
total; tabela abaixo), iguais em todas as ROMs da família. Não há
abreviação de três letras: palavra-chave se digita por extenso. Comandos originais despacham pela tabela
`$D6EB` (54 entradas, tokens `$80–$B5`, indexada em `STMT_DISPATCH`
`$DD7D`); funções pela tabela `$D561` (24 entradas, `$C8–$DF`, em
`FUNC_DISPATCH` `$E3A3`); operadores pela tabela `$D757` (precedência +
handler). Na MC-1000A os handlers de operador da tabela e o ponteiro
relacional `$E412` apontam para os vetores RAM `V13–V20` (capítulo 10) —
a tabela de comandos é idêntica à da variante sem sacrifícios, conferido
em teste.

| Token | Palavra | Handler | Token | Palavra | Handler |
|---|---|---|---|---|---|
| `$80` | END | `$DE21` | `$9B` | HGR | `$D4D6`→`hgr_tramp` |
| `$81` | FOR | `$DCF5` | `$9C` | COLOR | `$D528`→`color_tramp` |
| `$82` | NEXT | `$E272` | `$9D` | TEXT | `$D462` |
| `$83` | DATA | `$DFC2` | `$9E` | PLOT | `$D3B3` |
| `$84` | EXIT | `$C003` (vetor) | `$9F` | TRO | `$D341` |
| `$85` | INPUT | `$E18A` | `$A0` | UNPLOT | `$D3AF` |
| `$86` | DIM | `$E47F` | `$A1` | SET | `$D225` |
| `$87` | READ | `$E1B7` | `$A2` | CALL | `$D079` |
| `$88` | LET | `$DFD7`→`circle_check` | `$A3` | DRAW | `$D015` |
| `$89` | GOTO | `$DF80` | `$A4` | UNDRAW | `$D012` |
| `$8A` | RUN | `$DF64` | `$A5` | TEMPO | `$CF9A` |
| `$8B` | IF | `$E04A` | `$A6` | WIDTH | `$CF36` |
| `$8C` | RESTORE | `$DDAF` | `$A7` | CONT | `$DE6E` |
| `$8D` | GOSUB | `$DF6F` | `$A8` | LIST | `$DC4F` |
| `$8E` | RETURN | `$DF9E` | `$A9` | CLEAR | `$DF1F`→`clear2_check` |
| `$8F` | REM | `$DFC4` | `$AA` | LOAD | `$EA1D` |
| `$90` | STOP | `$DE0D` | `$AB` | SAVE | `$E9AA` |
| `$91` | OUT | `$E965` | `$AC` | NEW | `$D9A1` |
| `$92` | ON | `$E02E` | `$AD` | TLOAD | `$D519` |
| `$93` | HOME | `$D48C` | `$AE` | COLUMN | `$D4F6` |
| `$94` | WAIT | `$E96B` | `$AF` | AUTO | `$D30B` |
| `$95` | DEF | `$E643` | `$B0` | FAST | `$D21C` |
| `$96` | POKE | `$EDDE` | `$B1` | SLOW | `$D222`→`slow_tramp` |
| `$97` | PRINT | `$E06D` | `$B2` | EDIT | `$D090` |
| `$98` | PR# | `$D49C` | `$B3` | INVERSE | `$D085` |
| `$99` | SOUND | `$CFCE` | `$B4` | NORMAL | `$D08C` |
| `$9A` | GR | `$D4A9`→`gr_tramp` | `$B5` | DEBUG | `$F1F4` |

Tokens sem handler de comando: `$B6` `TAB(`, `$B7` `TO`, `$B8` `FN`,
`$B9` `SPC(`, `$BA` `THEN`, `$BB` `NOT`, `$BC` `STEP`, `$BD` `VTAB(`,
`$BE` `+`, `$BF` `-`, `$C0` `*`, `$C1` `/`, `$C2` `^`, `$C3` `AND`,
`$C4` `OR`, `$C5` `>`, `$C6` `=`, `$C7` `<`.

Funções: `$C8` SGN `$ECE2`, `$C9` INT `$EDA5`, `$CA` ABS `$ECF8`,
`$CB` USR `$0303` (RAM), `$CC` FRE `$E605`, `$CD` INP `$E959`,
`$CE` POS `$E63C`, `$CF` SQR `$EF81`, `$D0` RND `$F05E`, `$D1` LOG
`$EB8E`, `$D2` EXP `$EFCE`, `$D3` COS `$F0D2`, `$D4` SIN `$F0D8`,
`$D5` TAN `$F139`, `$D6` ATN `$F14E`, `$D7` PEEK `$EDD7`, `$D8` LEN
`$E89D`, `$D9` STR$ `$E6C1`, `$DA` VAL `$E934`, `$DB` ASC `$E8AC`,
`$DC` CHR$ `$E8BD`, `$DD` LEFT$ `$E8CD`, `$DE` RIGHT$ `$E8FC`,
`$DF` MID$ `$E905`.

Operadores (tabela `$D757`, precedência maior liga mais forte):
`+` prec. `$79` → vetor V13 (original `$EE72`), `-` `$79` → V14
(`$EA95`), `*` `$7C` → V15 (`$EBCD`), `/` `$7C` → V16 (`$EC2B`),
`^` `$7F` → V17 (`$EF8A`), `AND` `$50` → V18 (`$E3DA`), `OR` `$46` → V19
(`$E3D9`). Relacionais `>`/`=`/`<` em `$E400–$E414`, handler pelo vetor
V20 (original `$E414`); comparação verdadeira vale −1, falsa 0.
**Palavras novas (16), token próprio `$E0–$EF`**, acrescentadas sem
alterar os 96 tokens originais — programas antigos tokenizam
idênticos e o formato de fita não muda. As 16 são reservadas: nome
de variável não pode começar com nenhuma delas.

| Token | Palavra | Execução nesta ROM |
|---|---|---|
| `$E0` | `CIRCLE` | residente |
| `$E1`/`$E2` | `BEEP`/`NOBEEP` | residente |
| `$E3` | `GR6` | residente; ativador do payload tipo 2 |
| `$E4` | `COLOR2` | residente |
| `$E5` | `HGR2` | residente |
| `$E6` | `CLEAR2` | residente; ativador do payload tipo 1 |
| `$E7` | `TSAVE` | residente (fita) |
| `$E8` | `INKEY$` | residente, leitura fresca |
| `$E9`–`$EC` | `KILL`/`RENAME`/`COPY`/`MOVE` | reconhecidas; `?FI` sem a expansão de armazenamento |
| `$ED`/`$EE` | `INPUT$`/`PUT$` | payload tipo 2; antes dele, `?FC` |
| `$EF` | `FORMAT` | reconhecida; `?FI` sem a expansão |

Instrução sem o hardware correspondente é reconhecida — tokeniza,
lista e edita expandindo a palavra — e falha por limitação de
hardware (`?FI`), nunca como erro de sintaxe. `LIST`/`EDIT` de token
futuro acima de `$EF` pode mostrar `FORMAT`.

O **`INKEY$`** não entra na tabela
de funções originais `$D561`/`FUNC_DISPATCH`: o gancho fica no
primário, em `$E375` — o ponto em que o primário subtrai `$C8` para
despachar as funções `$C8–$DF`. O gancho reconhece o token `$E8` e
desvia para a rotina do `INKEY$` em `$CC98–$CCB8` (desvio+rotina);
qualquer outro token segue o fluxo original (`SUB $C8` →
`FUNC_DISPATCH` `$E3A3`). A sintaxe é só o nome, dentro de expressão
(`A$=INKEY$`, `IF INKEY$="Q" THEN END`, `PRINT INKEY$`): `INKEY$()`
dá `?SN` e `INKEY$` como comando solto também, pois não é comando —
só primário de expressão. A leitura é **fresca**: a primeira
avaliação num comando varre o teclado na hora (sem o rareamento
1 em 8 do laço em `FAST`), atualiza 285 (`KEY_PRESSED`) e 283
(`KEY0`) e monta o resultado string — `""` sem tecla, senão o
caractere de `KEY0`; avaliações repetidas no mesmo comando veem o
mesmo estado. Daí a semântica do capítulo 4: não bloqueia, sem fila
nem consumo, tecla segurada repete a cada comando, e o joystick
entra como tecla pelo mesmo `KEY0`. O resultado sai como string no FAC
(descritor), com `STRING_FLAG` (`$0390`) = 1 e, com os inteiros do
`CLEAR2` ativos, `TYPE` (`$038C`) = 1 (string) — nunca como inteiro.
Funciona antes e depois dos payloads, em texto e em gráfico.

**`NEW`** (token `$AC`, rotina `$D9A1`):
apaga programa, variáveis, arrays e `DEF FN` e reinicia a execução,
sem limpar tela/modo, sem desativar `CLEAR2`/`COLUMN`/inteiros e
preservando o teto de memória — contraste com `CLEAR` (preserva o
programa) e `EXIT` (warm reset preservando o programa).

**`FRE`, `LIST` e `EXIT` nesta ROM.** `FRE` é função sempre com
parênteses e argumento (`FRE 0`/`FRE()` dão `?SN`), argumento pode
ser expressão; só `FRE(0)` (memória livre para programa e
variáveis) e `FRE("")` (strings) são especiais — qualquer outro
número, inclusive `FRE(1)`–`FRE(5)`, devolve memória livre como
`FRE(0)` (os valores 1–5 são da expansão de armazenamento). O
`LIST` é só numérico (`LIST`, `LIST 50`, `LIST 50-90`, `LIST 50-`,
`LIST -90`) no `PR#` ativo, ^S pausa e ^C interrompe; o `LIST`
string com filtro é da expansão. O `EXIT` não aceita parâmetro
(`EXIT N` dá `?SN`); o `EXIT [N]` é da expansão.

O tokenizador (`TOKENIZE`, `$D9EE`) não tokeniza dentro de strings nem
após `REM`/`DATA`; nome de variável começando por palavra-chave quebra
(`TOTAL=5` → `?SN`), comportamento Microsoft herdado. `SYNCHK` (`$DC11`)
consome **1 byte inline** após o `CALL` — o mesmo vale para
`MON_PRINT_INLINE` (`$F40F`); desmontagem linear sem tratar isso
desalinha trechos inteiros.

### 8.2 Erros

Códigos de 2 letras em `$D76C–$D791`; o valor em E é 2× o índice e o
tratador (`ERROR_HANDLER`, `$D856`) imprime `?XX ERRO` e, em programa,
` EM n`. Entradas de erro em `$D83E–$D855` usam o truque de 1 byte
(`LD E,n` compartilhando cauda).

| E | Código | Significado usual | E | Código | Significado usual |
|---:|---|---|---:|---|---|
| 0 | NF | NEXT sem FOR | 20 | DZ | divisão por zero |
| 2 | SN | sintaxe | 22 | DI | DIM repetido |
| 4 | RG | RETURN sem GOSUB | 24 | TI | tipo incompatível |
| 6 | FD | fim dos DATA | 26 | FC | função/chamada inválida |
| 8 | PI | parâmetro inválido | 28 | CL | — |
| 10 | SE | estouro (overflow; não há `?OV` nesta ROM) | 30 | CC | — |
| 12 | FM | sem memória | 32 | NC | — |
| 14 | LI | linha inexistente | 34 | FI | **[ROM A]** recurso indisponível: payload que não confere, ou instrução da expansão sem a placa |
| 16 | II | índice fora da faixa | 36 | FO | falta operando |
| 18 | MR | matriz não dimensionada | | | |

### 8.3 Programa tokenizado

A partir de `TXTTAB` (`$03D5`): cada linha é `[elo: word][número:
word][tokens...][$00]`, elo apontando para a próxima linha; o fim do
programa é um elo `$0000`. `VARTAB` aponta logo após o programa.
Inserir/apagar linha (`$D901`) e relinkar (`$D967`) mantêm os elos;
`LOAD` relinka ao carregar. Linha do editor: até 254 caracteres.

### 8.4 Variáveis, arrays e strings

Só os 2 primeiros caracteres do nome são significativos. Entrada de
variável simples: 6 bytes `[C][B][valor: 4 bytes]`, onde B = 1º
caractere e C = 2º caractere (ou 0) com o tipo codificado nos bits altos:

| Tipo | C gravado | B gravado | Valor (4 bytes) |
|---|---|---|---|
| `AB` float | C | B | MBF32 (8.5) |
| `AB$` string | C \| `$80` | B | descritor de string |
| `AB%` int16 **[MC-1000A]** | C ^ `$40` | B | inteiro 16 bits little-endian nos 2 primeiros bytes |
| `AB!` int32 **[MC-1000A]** | C \| `$80` | B \| `$80` | inteiro 32 bits little-endian |

`AB`, `AB$`, `AB%` e `AB!` são quatro variáveis distintas. Variável não
atribuída vale 0 sem ser criada (sentinela do endereço de retorno em
`$E4EC`, ajustada **[MC-1000A]** para o stub do residente). Arrays ficam
após as simples (`ARYTAB`): `[C][B][tamanho: word][nº de dimensões:
byte][dimensão+1: word × n][elementos]`, elemento de 4 bytes (float/
string/int32) ou 2 bytes (int16 **[MC-1000A]**). Índice fora da faixa dá
`?II`, redimensionar dá `?DI`, usar sem DIM cria com dimensão 10.

Descritor de string: 4 bytes `[comprimento][não usado][endereço lo]
[endereço hi]`. Os caracteres moram no espaço de strings, que cresce de
cima para baixo a partir do himem (`FRETOP` marca o topo em uso);
temporários ficam a partir de `$03A2`. A coleta de lixo (`STR_GC`,
`$E775`) compacta o espaço quando a alocação falha. Literal de string
acima de 255 caracteres dá `?FC` **[corrigido #13]**.

Quadros na pilha: `FOR` empilha quadro de 16 bytes com marcador `$81` e
ponteiro da variável (buscado por `FIND_FRAME`, `$D7F5`); `GOSUB`
empilha marcador `$8D`, linha e texto de retorno. `CLEAR`/`CLEAR2`
descartam os quadros abertos (SP resetado): `NEXT`/`RETURN` depois deles
dão `?NF`/`?RG`, como no original.

### 8.5 Float MBF32 e o FAC

Formato Microsoft de precisão simples: 23 bits de mantissa + bit
implícito, expoente com bias 128, faixa ≈ ±2,9×10⁻³⁹ a ±1,7×10³⁸, 6–7
dígitos significativos. Na memória (variável e FAC `$03BF–$03C2`):
`[mantissa baixa][mantissa média][sinal+mantissa alta][expoente]`;
zero é expoente 0 (mantissa pode ficar suja). Nos registradores, o FAC
viaja como BCDE (B = expoente, C = sinal+mantissa alta, D/E = mantissa
baixa); `$03C3` guarda o sinal durante operações. Overflow dá `?SE`
(`$EB37`), underflow vira 0 silencioso, divisão por zero (inclusive 0/0)
dá `?DZ`. Rotinas principais: soma/subtração `$EA9A`/`$EA91`,
multiplicação `$EBCF`, divisão `$EC2D`, normalização `$EAE7`,
conversões `$ECEA` (int16→FAC), `$ED7A` (FAC→int16), `$ED1F`/`$ED22`
(carrega/guarda (HL)), comparação `$ED4D`, parser `PARSE_NUMBER`
(`$EDEF`, com expoente saturado **[corrigido #12]**: `1E256` dá `?SE`,
`1E-999` dá 0, cancelamentos legítimos exatos) e impressão `FAC_TO_STR`
(`$EE96`, 6 dígitos significativos). Funções por polinômio: SQR, LOG,
EXP, SIN/COS/TAN/ATN, precisão ~1e-6; `SIN(1E30)` = 0 por perda de
fração na redução de faixa e `0^0` = 1 são comportamento herdado.

Com os inteiros ativos, `TYPE` (`$038C`) diz o que o FAC guarda: 0
float, 1 string, 2 int16, 3 int32 (cru little-endian em `$03BF`).
`OVFLIT` (`$038B`) marca literal que estourou 32 bits e virou float.

## 9. As 25 correções e os recursos novos

Nenhuma rotina original foi movida: patches mínimos nos endereços
originais e trampolins no padding `$F563–$FFFF` (frente A `$F563–$F625`,
195 bytes; frente B `$F900–$FCB4`, 949 bytes; frente C `$FD00–$FF9E`,
671 bytes).

| # | Achado | Endereço(s) | Correção |
|---:|---|---|---|
| 1 | BASIC congela com tecla segurada | `$DD5E/$DDDB/$DDDC/$DDFE` → `key_check` `$F563`, `pause_wait` `$F5BC` | Checagem por comando só com `KEY?`; 285/286 sinalizam; CTRL-C sem esperar soltar, CTRL-S pausa, bip 1×/tecla nova em BASIC; `INKEY$` (`$E8`) expõe 285/283 como função de string (capítulo 8.1) |
| 2 | Diagonal PLOT 45° até x=255 trava | `$D2C4` | Continua enquanto x plotado < final (termina por igualdade, sem wrap) |
| 3 | SLOW cai no SET | `$D222` → `slow_tramp` `$F5EC` | Grava 1 em `$0360` e volta pelo trecho do FAST |
| 4 | VTAB cursor selvagem | `$E141` (no lugar) | cursor = `SNAM` + n × largura, 32/80 col, coluna preservada |
| 5 | CHR$(12)/CTRL+H/J/K/L | `$CA69` | `DEC HL` → `DEC DE`; cursor avança, última célula apita e fica |
| 6 | CHR$(127) DEL inalcançável | `$C8BE`, `$CADF` → `del_tramp` `$F5F2` | DEL alcançável; apaga uma célula à esquerda e recua uma |
| 7 | ESC `=` uma linha abaixo | `$C994` | Remove o `ADD A,$20` do ramo cru; codificações crua e +32, 32/80 col |
| 8 | JSTICK desvia p/ varredura | `$CC7E` | `JP NZ,$C3FB` → `JP NZ,$CC83` (bytes preservados; a rotina virou residente, capítulo 10) |
| 9 | Cassete sem validação | `$C198/$C4B7` → frente B | Rejeita fim≤início, destino `<$0100` ou fim`>$C000`/wrap sem escrever; paridade no BASIC retorna NZ |
| 10 | Leitura de fita sem timeout | `$C137/$C23A/$C26E` → frente B | Timeout de borda ~3,9 s/fase, tetos de pulso/pulsos rejeitados, limites reescalados (laço 29T→42T) |
| 11 | Scroll copia linha extra | `$CA20/$CA29/$CA2F` → `scroll_tramp` `$F614` | Copia uma linha a menos e limpa a última com espaços |
| 12 | Expoente wrap (1E256=1) | `$EE77/$EE2B/$EE35/$EE57` → frente C | Expoente/contadores saturam; excesso compensado nos fracionários |
| 13 | String >255 com LEN truncado | `$E6FE` → `str_len` `$FF53` | Literal >255 dá `?FC`; 255 e vazio ok |
| 14 | INPUT `?REENTRE DADOS` inalcançável | `$E180` | Desvia do SYNCHK morto; imprime a mensagem e reexecuta o INPUT |
| 15 | SAVE/LOAD retornam DI | retornos `$C4B7/$C162`/TLOAD | `EI` em todos os retornos e antes do salto para `$0200` |
| 16 | EI incondicional (AY/bip) | `$C465/$C0FC/$C395` | Amostra IFF (`LD A,I`) e preserva o estado do chamador |
| 17 | IRQ monopoliza o AY | `$C55F` → `irq_entry` `$F9BE` | Restaura a direção (bits 6/7 do reg 7) combinada aos tons da sombra |
| 18 | Varredura assume direção do AY | `$C392` → `scan_cfg` `$F9B5` | Configura reg 7 IOA-saída/IOB-entrada a partir da sombra `$0150` (LOAD/SAVE idem) |
| 19 | Bip destrói estado do AY | `$C0FC` → `beep_new` `$F930` | Salva/restaura regs 4/7/10/13 e a sombra |
| 20 | Shape/placar/record sem limite | `$CCBA/$CB8D/$CE6E` → frente B | Shape só em `$8000–$97FF` com teto de pares; placar ≤99; dígito com destino válido; record só ponteiro `$010B–$011B` ímpar |
| 21 | SOUND trava sem IRQ | `$CFCE` → `sound_new` `$FBE4` | Com DI+canal ocupado descarta a nota; com EI espera com teto ~7,3 s |
| 22 | WIDTH sem validação | `$CF3A` → `width_chk` `$FF89` | Valida 1..largura da tela; fora dá `?PI` |
| 23 | Init fria parcial | `$C063` → `cold_init` `$FD00` | Zera `$0100–$01FF` e estado correlato, record = `$010B`, `$0106` = `$FF`, volta a `$C068` |
| 24 | Warm reset não restaura estado | `$C003` → `warm_exit` `$FD29` | Restaura vetor IM1, hooks, `$0106` = `$FF`, silencia AY, vídeo texto 32, flags; **preserva o programa** (elos validados), limpa variáveis |
| 25 | Impressora sem timeout | `$C0CB` → `prn_timeout` `$F913` | Timeout ~1,4 s, carry = 1 se não enviou, A/C preservados |

O que não foi corrigido, e por quê: colisões S/C e ;/M do JSTICK são
sinônimos intencionais; a seleção de registrador do AY na IRQ não tem
como ser restaurada (latch só de escrita); a fase do envelope após o bip
é redisparada ao reescrever o reg 13; a coluna de PRINT `$038E` após
CHR$(12)/DEL/ESC/VTAB pode ficar uma adiantada (resíduo herdado, não
mexido para não arriscar o PRINT). Mudanças de semântica assumidas:
EXIT/warm não apaga mais o programa e volta a 32 colunas/PR#0/FAST
limpando variáveis; `WIDTH` maior que a tela deixa de ser aceito; fita
inválida gira no retry com mensagem em vez de corromper memória.

Recursos novos residentes: gráficos e `CIRCLE` com plot direto na
VRAM (o ponto do círculo grava máscara e endereço sem o wrapper
genérico por ponto; `PLOT_POINT`/`LINE_DRAW` genéricos seguem pelos
vetores avulsos), banner `MC-1000A ` com letra e versão legíveis em
`PEEK(54601)` e no byte seguinte. Ganchos no lugar, custo zero de
espaço livre: `GR` `$D4A9` → `gr_tramp`, porta do modo `$D4BF` →
`gr_port`, coordenadas `$D383` → `coord_tramp`, `HGR` `$D4D6` →
`hgr_tramp`, `COLOR` `$D528` → `color_tramp`, `LET` `$DFD7` →
`CALL circle_check` (reconhece `CIRCLE (` e senão cai no vetor V2).

## 10. Payloads numerados

Dois conjuntos de recursos moram fora da ROM, em payloads numerados
carregados de fita na primeira ativação: **tipo 1**, inteiros exatos
(bloco `INT32`, 2.215 B, CRC32 `0eef723a`, ativador `CLEAR2`), e
**tipo 2**, gráficos/texto (bloco `TXPRN`, 2.672 B, CRC32
`50c76f49`, ativadores `COLUMN 32`/`COLUMN 80` e `GR6`). O **tipo
3** é a extensão de armazenamento (SD/pendrive): sem a expansão, as
instruções dela são reconhecidas e dão `?FI`. O uso está no
`manual-payloads-rom-a.md`; aqui fica o contrato.

### 10.1 Contrato do bloco e empilhamento

Cada payload é independente de posição, com cabeçalho de 22 bytes:
mágico `MP`, versão 2, tipo (1 = `INT32`, 2 = `TXPRN`), tamanho
total, checksum soma16 das palavras little-endian da região sob
checksum igual a zero, bytes sob checksum, número de entradas,
flags, offset/tamanho do estado mutável no fim (fora do checksum) e
offsets de ativação e dos ajudantes de chamada/salto relativos à
base, seguidos dos offsets de entrada relativos à base. Saltos
internos são relativos onde alcançam; chamada/salto longe passa
pelos ajudantes do próprio payload, alcançados pelos trampolins
fixos `CALL $00E9` / `CALL $00EC` seguidos de `DEFW alvo-$-2`.
Chamadas à ROM e endereços de sistema fixos seguem absolutos.

O carregador residente empilha no topo da RAM detectada (topo
guardado no boot/warm): o primeiro payload encosta no topo, o
segundo encosta abaixo dele, cada um reduzindo o himem só pelo
próprio tamanho, em qualquer ordem e com a mesma soma final. Em
48 KiB os dois ficam acima de `$A000`, sem cruzar a janela
`$8000`–`$9FFF`. Bases registradas: `TXBASE` `$00D9`
(`PEEK(217)`/`PEEK(218)`), `INTBASE` `$00F0`
(`PEEK(240)`/`PEEK(241)`), teto corrente `CAPCUR` `$00CD`, flag dos
inteiros `$00EF` (`PEEK(239)`), modo do texto `$00DB`. A flag
`PEEK(256)` guarda um campo de 2 bits por área alocada (`00` não
usada, `01` tipo 1, `10` tipo 2, `11` tipo 3): boot 0, só gráfico
2, só inteiros 1, gráfico depois de inteiros 6, inteiros depois de
gráfico 9.

Validação: o residente confere o primeiro byte do mágico (`M`) e o
tipo esperado; a validação do próprio payload confere versão 2,
tipo, tamanho total contra o esperado e checksum. Fita de desenho
anterior (mágico `IA`, endereço fixo) e blocos `INT32`/`TXPRN`
trocados dão `?FI` sem ativar: base, flag e teto não são
comprometidos, o himem fica no teto tentado até o próximo `CLEAR`,
as variáveis já foram limpas pelo `CLEAR` da tentativa e o programa
é preservado; a nova tentativa reusa o mesmo destino. Programa
grande demais para o espaço restante dá `?FM` limpo, antes de
baixar o teto ou limpar variáveis. Primeira ativação bem-sucedida
limpa as variáveis pelo `CLEAR` (programa preservado se couber);
recarga de payload corrompido também limpa. Reativação com payload
íntegro não pede fita: no tipo 2, alternar mono↔colorido preserva
variáveis; no tipo 1, `CLEAR2` de novo limpa, pela semântica do
`CLEAR2`. Warm/`EXIT` preserva bases, flags, vetores e trampolins e
volta o himem ao teto corrente; `NEW` não desativa. ROM e fitas de
payload andam juntas: payload novo em ROM antiga, e vice-versa, é
incompatível (os nomes de bloco `TXPRN`/`INT32` foram mantidos).

Fronteiras para LM: IX/IY são do payload durante a execução dele
(no tipo 2, o despacho residente os restaura ao sair; chamada direta
a uma entrada do `TXPRN` por `TXBASE+offset` precisa pôr
`IY = TXBASE+estado`). O ajudante do tipo 2 usa `PIC_TGT`
(`$00F2`) só durante a própria execução; a IRQ de música não chama
payload. Um bloco com o nome esperado e comprimento gigante poderia
escrever acima do destino antes de a validação rejeitar — use só as
fitas que acompanham a imagem.

### 10.2 Tipo 1 — inteiros exatos e vetores V0–V29

`CLEAR2 [strings[,himem]]`: argumentos do `CLEAR`, himem limitado
ao teto dos payloads alocados (menor é respeitado), sem argumentos
preserva o espaço de strings (padrão de boot 512). Limpa
variáveis/strings/`DATA`/`CONT` e descarta quadros `FOR`/`GOSUB`
abertos; o programa é preservado e a execução continua na instrução
seguinte. Com payload ativo, o `CLEAR` comum também respeita o
teto; antes de qualquer ativação, comporta-se como o original.
`CLEAR 2`/`CLEAR 25` (com espaço) são o `CLEAR` comum; `CLEAR25` é
o `CLEAR2` com espaço de strings 5.

Na ativação, o payload instala os 30 vetores `JP` em
`$0070–$00C9` (V0–V29) apontando para as suas entradas; no boot,
os vetores apontam para o comportamento original, e cada gancho do
residente reproduz o original antes da ativação — por isso
`AB%`/`AB!` dão `?SN` antes do `CLEAR2`, como na ROM de fábrica. Os
vetores despacham, nesta ordem: sufixo de variável, criação de
variável, atribuição (`LET`/`DEF FN`), gravação
(`INPUT`/`READ`/`DEF FN`/`NEXT`), tamanho e busca de array, escala
de índice, coleta de lixo (simples e array), primário, avaliação
numérica, empilha operando, teste numérico (`IF`/`NOT`), operadores
`+ - * / ^ AND OR`, relacional, menos unário, impressão/`STR$`,
literal/`VAL`, despacho de funções, carga e soma do `NEXT`,
tratador de erro, variável não atribuída e concatenação. `POKE` nos
vetores ou no payload quebra os inteiros; o checksum só é conferido
no `CLEAR2`.

Semântica: `AB%` −32768 a 32767, `AB!` −2147483648 a 2147483647,
coexistindo com `AB` e `AB$`; não atribuída vale 0; em array,
elemento de 2 ou 4 bytes. Atribuição trunca em direção a zero; fora
da faixa, `?SE` sem gravar; tipo errado, `?TI`. Literal,
`INPUT`/`READ`, `PRINT`, `STR$`/`VAL` exatos, inclusive
`-2147483648`. `+`, `-` e comparações exatos em 32 bits (estouro
`?SE`); `*`, `/`, `^`, `AND`/`OR`/`NOT` e funções promovem para
float. `FOR`/`NEXT`, `DIM`/arrays, `IF`, `DEF FN` (parâmetro float)
e argumentos gráficos aceitam inteiros; raio gigante em `CIRCLE` dá
`?FC`. `%`/`!` só são sufixo logo após o nome da variável.

### 10.3 Tipo 2 — gráficos/texto, `PRINT`/`HOME`, `INPUT$`/`PUT$`

Ativadores: `COLUMN 80` (mono 64×32 sobre o `HGR`), `GR`/`GR6` +
`COLUMN 32` (colorido 32×10 em `GR`, 32×32 em `GR6`) e o primeiro
`GR6` (ativa o payload e entra no modo; `GR`/`HGR`/`HGR2` não
ativam). `COLUMN 32` dentro do mono vai direto ao colorido em
`GR6`; do colorido ao mono, `COLUMN 80` direto; `TEXT` sai para o
texto normal; repetir o modo vigente não faz nada. `WIDTH n` é só
largura de saída (1 até a grade vigente), nunca ativa modo. Com o
cartão de 80 colunas presente, o modo 80 original mantém prioridade.

O payload tem uma única tabela de glifos 4×6 par/ímpar (288 bytes,
95 caracteres ASCII 32–126) e um único núcleo de `PRINT`
parametrizado pela grade: o mesmo nibble do glifo é expandido para
1 bit no mono e 2 bits no colorido (frente no índice `COLOR`
corrente, fundo no índice 0, `INVERSE` do sistema em `$0352`
trocando frente e fundo; `COLOR` 0 ao ativar o colorido vira 1). O
gancho é no `PUTCHAR` da ROM: `PRINT` (strings, números, `;`, `,`,
`TAB`, `SPC`, `VTAB`), `INPUT` com eco e cursor piscante, `LIST`,
mensagens de erro e a edição da linha de comando funcionam na
grade; controles agem como terminal sem imprimir glifo (14/15
ligam/desligam o `INVERSE` do sistema); a sequência
`ESC = linha coluna` posiciona o cursor com parâmetros crus,
adaptada à grade; sobrescrever uma célula apaga o desenho anterior
sem tocar nos vizinhos. Não há `USR` de impressão: o payload não
instala gancho no primário nem escreve no vetor `USR` `$0303`, que
fica livre para a rotina do usuário antes, durante e depois dos
modos; sem rotina instalada, `USR("texto")` dá `?PI`, como no
original. Ativar um payload não substitui o outro.

Com o payload carregado, `PRINT` em `GR`/`GR6`/`HGR`/`HGR2` escreve
legível na grade do modo (32×10, 32×32, 64×32, 64×32) sobre o
desenho, com cursor, quebra, rolagem e `INVERSE`/`NORMAL` do modo
de texto; comando gráfico novo desativa a grade e a próxima saída a
reativa no modo novo. `HOME` gráfico limpa a tela e volta o cursor
ao canto sem sair do modo, com ou sem payload. Sem o payload,
`PRINT` em gráfico escreve os bytes crus na VRAM, como no original.

`INPUT$(X,Y,M,N)` / `PUT$(W$,X,Y,M,N)` (tokens `$ED`/`$EE`):
retângulo de bytes da VRAM, X/M colunas 0–31, Y/N linhas 0–191,
inclusivo, linha a linha. `INPUT$` devolve os bytes crus como
string, inclusive byte zero; `PUT$` grava expressão string completa,
truncando no retângulo (curta grava o que tem, vazia não grava nem
erra). Área acima de 255 bytes dá `?FC` nos dois, antes de qualquer
escrita; fora da faixa ou invertido dá `?PI`; sintaxe dá `?SN`;
tipo errado dá `?TI`. Só após ativar o payload tipo 2; antes, `?FC`.
A janela `$8000`–`$9FFF` é mostrada e escondida pela própria
rotina, restaurando o byte de modo ao sair — o mesmo vale para
`PEEK`/`POKE` direto: quem seleciona RAM ou VRAM na janela é o bit
0 do byte de modo enviado à porta `$80`, e em repouso a porta
recebe exatamente a sombra (`$00F5`).

## 11. Conta de espaço

Na imagem vigente (`ef03bf1c`), o residente ocupa **1.626 de 1.674
bytes** fragmentados (folga de 48 bytes), incluindo reconhecimento
`CLEAR2`/`COLUMN`/`GR6`, carregador e validação dos payloads,
`INKEY$`, `FAST`/`SLOW` rareado, os 6 vetores avulsos e os ganchos.
Correções e gráficos/`CIRCLE` moram no padding original e em código
morto comprovado reutilizado (áreas sem chamadores na ROM, fora da
tabela de saltos e da tabela de despacho — chamar diretamente esses
endereços internos quebra; nenhum comando BASIC e nenhum vetor
documentado é afetado). Somando os bytes liberados pelas rotinas
internas enxutadas no lugar (float MBF32, IRQ ociosa, despacho,
`SHAPE`/colisão, `CIRCLE` com plot direto, limpeza gráfica e
limpa-tela/scroll por `LDIR`, preservando o cartão MC6845 de 80
colunas), a folga conhecida total da ROM A é de **88 bytes** em
fragmentos de 2 bytes ou mais. Os payloads não moram na ROM: vêm da
fita para o topo da RAM detectada, que é o que permite inteiros
exatos completos e escrita gráfica sem sacrificar nenhum comando.
Nenhum comando original foi sacrificado, e o monitor `DEBUG` é
integral na ROM.

## 12. Compatibilidade

- **Tokens**: os 96 originais estão inalterados e programas antigos
  tokenizam idênticos; os 16 novos (`$E0`–`$EF`) são reservados —
  variável chamada `CIRCLE`, `BEEP`, `INKEY$`, `KILL`, `FORMAT` etc.
  precisa ser renomeada. Linha com token novo só executa nas ROMs da
  família; a original lista mas dá erro ao executar. Programa que
  usa a expansão de armazenamento (`KILL`/`RENAME`/`COPY`/`MOVE`/
  `FORMAT`, `PR#3`–`PR#6`, `FRE(1)`–`FRE(5)` especiais, `LIST`
  string, `EXIT [N]`) nesta ROM encontra as instruções reconhecidas
  e falhando por limitação de hardware, não como erro de sintaxe.
  Os 6 vetores avulsos são extensão da família: programa que os usa
  não roda na original. O hook `JOB` do Ensjo é incompatível e deve
  ser removido: o `INKEY$` da ROM faz o papel sem hook.
- **Endereços e `PEEK`**: tabela de saltos `$C000`, variáveis de
  sistema e valores lidos por `PEEK` (bip em 244, tecla em 283/285,
  `FAST`/`SLOW` em 864, RAM detectada em 100, flag de payloads em
  256) são os documentados; endereços internos de rotina que se
  moveram nas economias de código não são API.
- **LM que chama código morto reutilizado quebra**: quem chama
  diretamente áreas mortas reaproveitadas pelo residente encontra
  código novo. Corpos originais substituídos por trampolim continuam
  na ROM como código órfão, mas não são API: chame pelos vetores e
  endereços documentados.
- **Janela de vídeo**: em repouso, porta `$80` = sombra do byte de
  modo; em `GR`/`GR6` a janela `$8000`–`$9FFF` mostra a VRAM (POKE
  direto alcança a tela), em `TEXT`/`HGR`/`HGR2` mostra a RAM de
  expansão, se houver. A VRAM é de 6 KiB (`$8000`–`$97FF`); os
  últimos 2 KiB da janela são RAM de expansão ou nada, conforme a
  máquina — os payloads empilham no topo da RAM detectada, sem
  cruzar a janela em 48 KiB.
- **Fita de payload**: use só as fitas que acompanham a imagem; bloco
  com nome esperado e comprimento gigante poderia escrever acima do
  destino antes de a validação rejeitar (o programa abaixo do teto
  fica seguro). `LOAD` de programa grande pode sobrescrever um
  payload; o próximo ativador detecta pelo checksum e recarrega (ou
  dá `?FM` se o programa invadir o espaço). Sem BREAK durante a
  carga, como no `LOAD` original: abortar é reset. Fita errada ou
  ausente repete a busca com mensagem; bloco com nome errado é
  pulado.
- **AY**: sequências próprias ainda precisam de `DI` para
  atomicidade (a IRQ termina com o registrador 7 selecionado) e de
  reconfigurar a direção do registrador 7 após varredura de teclado.

## 13. Como conferir a imagem

A imagem vigente é `MC1000_ROM_A.zip` (13.758 bytes, CRC32
`ef03bf1c`), com `mc1000.ic17` (8.192 bytes, `$C000`–`$DFFF`, CRC32
`c551f159`) e `mc1000.ic12` (8.192 bytes, `$E000`–`$FFFF`, CRC32
`70f05876`), nomes em minúsculas dentro do zip; no emulador, o zip
vai para a pasta de ROMs renomeado para `mc1000.zip`. As fitas de
payload que acompanham a imagem são os blocos `INT32` (2.215 bytes,
CRC32 `0eef723a`) e `TXPRN` (2.672 bytes, CRC32 `50c76f49`). Ao
ligar, confira o banner `MC-1000A CCE COLOR COMPUTER`, `14618
BYTES` em 16 KiB e o prompt `OK`; `PRINT PEEK(54601)` devolve o
código da letra `A`, `PRINT PEEK(256)` devolve 0 sem payload e
`PRINT FRE(0)` devolve 14614 sem programa em 16 KiB.

Preparado por Marcelo Coelho Silva.
