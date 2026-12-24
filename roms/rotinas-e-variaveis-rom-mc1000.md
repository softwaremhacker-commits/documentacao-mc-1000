# CCE MC-1000 — Rotinas fixas e variáveis do sistema das ROMs

## ROM original, MC-1000A, MC-1000B (PL48), MC-1000C (PEN1000) e MC-1000T: endereços de chamada, registradores de entrada e saída, e mapa da RAM do sistema

Preparado por Marcelo Coelho Silva.

Este documento reúne as rotinas chamáveis das ROMs do CCE MC-1000 —
a **original** de fábrica, a **MC-1000A** (ROM redesenhada de
16 KiB, imagem `MC1000_ROM_A.zip`, CRC32 `af0b9abc`), a
**MC-1000B** (ROM incorporada paginada da expansão PL48, flash
SST39SF040 de 512 KiB em 32 bancos, imagem única
`pl48-rom-b-512k.bin`, CRC32 `81496283`, cristal UART de
11,0592 MHz), a **MC-1000C** (ROM da expansão PEN1000, também na
flash SST39SF040 de 512 KiB/32 bancos suprimindo a ROM interna,
tudo residente na flash e o pendrive só para arquivos, imagem
`mc1000c-512k.bin`, CRC32 `9939a111`) e a **MC-1000T** (ROM A
otimizada, sem payload e com somente algumas instruções novas,
imagem CRC32 `d2ebf139`) — e os endereços de memória que guardam
os valores do sistema.

As ROMs A, B e C têm as **mesmas instruções BASIC** — mesmos
tokens, sintaxe e semântica —, com limitações só em função do
hardware que acompanha cada uma (a B com a PL48, a C com a
PEN1000): instrução sem o hardware é reconhecida e falha pela
limitação de hardware, não como erro de sintaxe. Na A, inteiros e
escrita gráfica vêm por payload de fita; na B, tudo já está nas
páginas da flash; na C, tudo é residente na flash da PEN1000. A T
é uma A otimizada, sem payload. PL48 e PEN1000 são expansões
distintas, ambas com a flash SST39SF040 de 512 KiB/32 bancos e só
pendrive.

A MC-1000A não moveu nenhuma rotina original: correções e recursos
novos moram em trampolins no antigo padding `$F563–$FFFF` e em
ganchos no lugar. A MC-1000B herda a A no banco 0 e acrescenta, nos
demais bancos, o suporte ao pendrive (CH376S), às portas
RS-232/Centronics/PS/2 e aos payloads de inteiros e de texto
executando da própria ROM; a C traz as funções da B dentro do
limite do hardware da PEN1000 (sem SRAM/RS-232/Centronics/PS/2: o
grupo PL48 é reconhecido com `?RECURSO INDISPONIVEL ERRO`). Os 6
vetores avulsos de salto (seção 2.1) são extensão nos mesmos
endereços; o despachante `B_EXT` em `$C14E` (seção 9) é só da B; a
T tem vetores próprios em `$C063–$C072`. Por isso, salvo indicação
contrária, **endereço e convenção de registradores são os mesmos
nas ROMs**; a coluna "ROMs" marca onde cada rotina existe e as
notas registram divergências de comportamento. Endereços internos
específicos das ROMs C e T além dos citados não constam das fontes
deste documento e não são afirmados aqui.

Convenções de leitura:

- **Estável** = ponto de entrada pensado para chamada externa (tabela de
  saltos `$C000`, vetores em RAM, handlers documentados). Chame sempre pelo
  vetor quando houver um: o destino interno pode ganhar trampolim, o vetor
  não. **Interna** = rotina do interpretador/kernel chamável em LM com a
  convenção descrita, mas sem garantia de endereço entre revisões.
  **Handler** = entrada de comando/função do BASIC, que espera o contexto
  do interpretador (HL = ponteiro de texto) e em geral não retorna a um
  chamador comum.
- Flags não mencionadas na saída **não devem ser aproveitadas**.
- Convenções de registradores foram conferidas no fonte/desmontagem e,
  nos casos limites, em emulador.
- Endereços em hexadecimal com `$`; na parte de variáveis, também o decimal
  para `PEEK`/`POKE`.
- Erros citados pelo código interno de duas letras (`?PI`, `?SN`…):
  nas ROMs B e C o texto impresso é o nome por extenso em português
  (`?PARAMETRO INVALIDO ERRO`, `?SINTAXE ERRO`…); nas A e T, o
  próprio código. Os códigos internos são os mesmos.

## 1. Arquitetura resumida

Z80A a 3,579545 MHz; vídeo MC6847 com 6 KiB de VRAM em `$8000–$97FF`; som,
matriz de teclado/joystick e cassete pelo AY-3-8910 (portas `$20` seleciona
registrador, `$40` lê, `$60` escreve); IRQ periódica de NE555 a ~367 Hz
(música apenas); impressora Centronics nas portas `$04` (status/strobe) e
`$05` (dados); porta `$80` comanda modo de vídeo/CSS/banco da VRAM. ROM de
16 KiB em `$C000–$FFFF`. RAM interna de 16 KiB (`$0000–$3FFF`); com a PL48,
48 KiB utilizáveis (`$0000–$BFFF`) e a janela `$C000–$FFFF` paginada pela
porta `$0A` (latch de 5 bits, D4–D0 = banco 0–31, D7–D5 ignorados,
só escrita, reset no banco 0). Pendrive via CH376S nas portas
`$08` (dados) e `$09` (comando/status), na B (PL48) e na C
(PEN1000). A detecção de RAM devolve no máximo 48 em `PEEK(100)`
(16/32/48): máquina com 64 KiB internos cai no modo 48 KiB, sem
expor RAM sob a ROM.

| Faixa | Conteúdo |
|---|---|
| `$0000–$00FF` | Página zero: vetores RST/IRQ, vetores dos inteiros, sombras de porta/vídeo/cassete |
| `$0100–$01FF` | Variáveis do sistema e do modo de jogo |
| `$0200–$02FF` | Buffer de linha do editor; no modo de jogo, entrada do programa (`$0200`) e pilha inicial; na B, `$0280–$02FF` são buffers do pendrive |
| `$0300–$03D4` | Modelo e variáveis do BASIC, FAC, buffer de impressão |
| `$03D5–` | Programa tokenizado → variáveis → arrays → área livre → pilha → strings → himem |
| `$8000–$97FF` | VRAM do MC6847 (visível à CPU com bit 0 da porta `$80` = 0) |
| `$C000–$FFFF` | ROM (na B e na C, janela paginada da flash de 512 KiB/32 bancos; bloco comum de troca `$FF9F–$FFFF` idêntico nos bancos; bancos 4–31 reserva segura na B) |

## 2. Tabela de saltos `$C000` — API pública (estável)

33 vetores `JP` de 3 bytes (`$C000`–`$C060`), mesmos endereços nas
ROMs, agrupados abaixo por sistema, teclado/texto, fita,
matemática/tempo, vídeo/modo de jogo e impressora/som. A única
diferença de destino é o `$C003` (EXIT/warm): na A/B/C/T aponta
para o trampolim `warm_exit`, que restaura o estado e volta ao
BASIC **preservando o programa** (a original apagava); na B/C, o
warm também garante os dois arquivos do pendrive fechados. A T
tem ainda vetores próprios em `$C063–$C072` (compatibilidade de LM
só a original). Rotinas de
vídeo/placar/shape pressupõem a VRAM visível à CPU (bit 0 da porta
`$80` = 0).

**Sistema:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C000` | RESET | Inicialização fria completa, banner e prompt do BASIC | — | Não retorna | Orig/A/B |
| `$C003` | EXIT | Warm reset: volta ao BASIC limpando variáveis | — | Não retorna. A/B: preserva programa, restaura IRQ/hooks/vídeo/AY, himem com teto se inteiros ativos. Orig.: apaga o programa | Orig/A/B |
| `$C024` | IRQ | Tick de música (~367 Hz), vetor IM1 em `$0038` | — (interrupção) | EI + RETI. Preserva AF/HL/DE/BC. A/B restaura a direção das portas do AY | Orig/A/B |
| `$C048` | DELAY | Atraso ≈ BC × 210 × ~13T | BC = contagem (0 = 65.536 voltas) | BC = 0. Destrói A/flags; DE/HL intactos | Orig/A/B |

**Teclado e texto:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C006` | KEY | Espera apertar **e soltar** uma tecla (bip só em modo BASIC) | — | A = código da tecla. Destrói A/flags; preserva HL/DE/BC | Orig/A/B |
| `$C009` | KEY? (KEY_POLL) | Leitura não bloqueante, debounce de 2 varreduras (~7 ms) | — | A = `$FF` e tecla estável em `KEY0` (`$011B`) e cópia `$011C`, `KEYSW=$FF`; ou A = 0 sem tecla. Preserva HL/DE/BC | Orig/A/B |
| `$C00C` | PUTCHAR | Imprime caractere/controle na tela de texto (32/80 col.) | C = caractere ou controle (7 bip, 8 BS, 10 LF, 11 VT, 12 avança, 13 CR, 26 limpa, 27 `ESC = linha coluna`, 30 home, 127 DEL) | Cursor atualizado. Preserva HL/DE/BC/AF | Orig/A/B |
| `$C018` | PRINT_STR | Imprime string via PUTCHAR | HL = string terminada em 0 | HL aponta o terminador, Z. Destrói A/C/flags; preserva DE | Orig/A/B |
| `$C01E` | LINE_EDITOR | Edita uma linha no buffer `$0200` (até 254 caracteres) | — | Linha terminada em 0, HL = `$01FF`; carry = 1 e Z = 1 se CTRL-C. Destrói A/C/DE | Orig/A/B |
| `$C021` | HOME | Inicializa texto 32 ou 80 col., limpa e posiciona o cursor | `$000F`: 0 = 32 col., ≠0 = 80 col. | Largura em `$0113`, início/fim da VRAM e cursor atualizados. Destrói A/BC/DE/HL/flags | Orig/A/B |
| `$C027` | KEY_SCAN (SKEY?) | Varre a matriz, chama hooks JOB/JOBM, avança RANDOM | `$0106`: `$FF` = BASIC (1 tecla traduzida), 0 = jogo (até 4 cruas em `$011B–$011E`) | A = `$FF` com tecla em KEY0; A = 0 sem. Preserva HL/DE/BC; reconfigura a direção do AY | Orig/A/B |

**Fita:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C00F` | CAS_NAME | Lê líder e nome do bloco de fita | Nome esperado em `$018D` (comparação fora, `$EA6D`) | Nome lido em `$017F`. A/B: NZ = erro/repetir busca, EI na volta. Orig.: retorna Z e fica em DI. Destrói registradores | Orig/A/B |
| `$C012` | CAS_SAVE | Grava nome, cabeçalho e bloco de dados na fita | Nome em `$018D`; `($00FB)` = início, `($00FD)` = fim (exclusivo) | A/B: A = 1, carry = 0, EI se gravou; A = 0, carry = 1 sem tocar a fita se rejeitado na validação. Orig.: sem validação/EI. Destrói registradores | Orig/A/B |
| `$C015` | CAS_DATA | Lê cabeçalho e dados do bloco (usa só o comprimento) | `($00FB)` = destino | Dados em `($00FB)`. A/B: NZ = erro de leitura/validação (destino `< $0100`, fim ≤ início ou `> $C000` rejeitados sem escrever). Destrói registradores | Orig/A/B |
| `$C01B` | TLOAD | Carrega bloco para `$0100` e entra em modo de jogo | Fita montada | Não retorna: SP = `$0200`, `$0106` = 0 (jogo), JOBM = RET, KEY0 = 0, salta `$0200` (A/B com EI; orig. em DI) | Orig/A/B |

**Matemática e tempo:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C02A` | MUL8 | Multiplica 8×8 | A × C | HL = produto; A volta ao valor original. Preserva BC/DE | Orig/A/B |
| `$C02D` | DIV16_8 | Divide 16÷8 | HL ÷ C (exige H < C) | Carry = 1: L = quociente, H = resto. Carry = 0: estouro (H ≥ C), HL intacto. Preserva BC; destrói A | Orig/A/B |

**Vídeo e modo de jogo:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C030` | VRAM_CLEAR | Preenche `$8000–$87FF` (2 KiB) | B = byte de preenchimento | HL = `$8800`. Preserva BC/DE; destrói A/HL/flags | Orig/A/B |
| `$C033` | VRAM_FILL | Preenche de HL até `$87FF` | HL = início, B = byte | HL = `$8800`. Preserva BC/DE; destrói A/HL/flags | Orig/A/B |
| `$C036` | DRAW_5LINES | Copia 5 bytes, um por linha da VRAM (passo 32) | DE = fonte (5 bytes), HL = destino na VRAM | DE = fonte+5, HL = destino+160, B = 0. Destrói A/B/DE/HL/flags | Orig/A/B |
| `$C039` | SCORE_SCREEN | Tela de placar do modo de jogo (força GR, limpa VRAM) | Valor em `$0104` | Número grande em `$8040`. Destrói registradores | Orig/A/B |
| `$C03C` | DRAW_NUMBER | Número de 2 dígitos grande em `$8040` | A = valor; C = byte somado (mód. 256) a cada byte do glifo dos dois dígitos — o fundo do glifo (0) vira C. Uso interno: C = 0 (SCORE_SCREEN, VRAM limpa com 0) | Dígitos desenhados. Preserva C; destrói A/B/DE/HL/flags (B = 0, DE = `$80E2`) | Orig/A/B |
| `$C03F` | DRAW_SCORE_NUM | Número de 2 dígitos, zero à esquerda suprimido | A = valor (A/B limitado a 99), DE = destino na VRAM, C como acima. Uso interno na tela de recordes: C = `$55`, igual ao preenchimento da VRAM; a dezena suprimida escreve C, não é transparente | Dígitos desenhados. Preserva C; destrói A/B/DE/HL/flags (B = 0, DE = destino+162) | Orig/A/B |
| `$C042` | DRAW_DIGIT | Dígito 5 linhas × 2 bytes da fonte `$CCFF` | B = dígito (14 = branco), C = byte somado (mód. 256) a cada byte do glifo; B = 14 escreve C, DE = destino | A/B: só escreve se couber em `$8000–$97FF`. Preserva C; destrói A/B/DE/HL/flags | Orig/A/B |
| `$C045` | GAME_TOPIC | Trata tecla/tópico do modo de jogo (CTRL-H avança tópico) | A = tecla | A ≠ 8: retorna. A = 8 em modo jogo: não retorna, salta via tabela `$01FD+3n` com SP = `$0200` | Orig/A/B |
| `$C04B` | RECORD_SCREEN | Tela de recordes | Recordes em `$010B+`, contador `$0157` | Não retorna (laço esperando tecla) | Orig/A/B |
| `$C04E` | RECORD_ADD | Anexa placar aos recordes | `SCORE_A` `$0123`, `SCORE_B` `$0124`, ponteiro `($0109)` | Par gravado, ponteiro += 2, A = SCORE_B. A/B: ponteiro fora de `$010B–$011B` ímpar é ignorado. Destrói A/DE/HL/flags | Orig/A/B |
| `$C051` | SHAPE | Desenha lista de pares (delta com sinal, valor) terminada em `$FF` | HL = base na VRAM, DE = lista | A = `$FF`, Z. A/B/C/T: só escreve em `$8000–$97FF`, teto de 8.192 pares; ressalva: destino em `$9800–$98FF` encerra a lista sem escrever. Preserva HL/DE/BC/IX | Orig/A/B/C/T |
| `$C054` | SHAPE_COLL | Idem, detectando colisão | HL = base, DE = lista | `COLLISION` (`$0125`) = 1 se algum byte diferia ou caiu fora da VRAM; ressalva de destino `$9800–$98FF` como no SHAPE. A = `$FF`, Z. Preserva HL/DE/BC | Orig/A/B/C/T |
| `$C057` | DRAW_NUMBER2 | Número de 2 dígitos com controle do zero à esquerda | A = valor (A/B ≤ 99), DE = destino, H ≠ 0 mostra zero à esquerda, C somado aos pixels | Dígitos desenhados. Destrói registradores | Orig/A/B |

**Impressora e som:**

| Vetor | Nome | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| `$C05A` | PRN_SEND | Envia caractere à impressora (portas `$04/$05`) | C = caractere | A/B: carry = 1 se não enviou (timeout ~1,4 s), 0 se enviou. Orig.: bloqueia até aceitar. Preserva A/C | Orig/A/B |
| `$C05D` | PRN_STATUS | Lê status da impressora (porta `$04`) | — | Carry = ocupada; A = porta rotacionada. Destrói A/flags | Orig/A/B |
| `$C060` | BEEP | Bip no canal C do AY | — | A/B: salva/restaura AY 4/7/10/13, sombra e estado de interrupção. Orig.: reg 7 = `$7F` na saída, DI…EI. Preserva HL/BC/AF | Orig/A/B |
Destinos internos dos vetores (não chame por eles): RESET `$C063`, KEY
`$C31B`, KEY? `$C347`, PUTCHAR `$C897`, CAS_NAME `$C162`, CAS_SAVE `$C4B7`,
CAS_DATA `$C188`, PRINT_STR `$C0DE`, TLOAD `$C154`, LINE_EDITOR `$DAC9`,
HOME `$C7CE`, IRQ `$C55F`, KEY_SCAN `$C37F`, MUL8 `$C46E`, DIV16_8 `$C483`,
VRAM_CLEAR `$CB61`, VRAM_FILL `$CB64`, DRAW_5LINES `$CB6D`, SCORE_SCREEN
`$CB7D`, DRAW_NUMBER `$CB8A`, DRAW_SCORE_NUM `$CB8D`, DRAW_DIGIT `$CBAD`,
GAME_TOPIC `$CBD5`, DELAY `$C30E`, RECORD_SCREEN `$CD95`, RECORD_ADD
`$CE6E`, SHAPE `$CCBA`, SHAPE_COLL `$CCD7`, DRAW_NUMBER2 `$CB8F`, PRN_SEND
`$C0CB`, PRN_STATUS `$C0DA`, BEEP `$C0FC`.


### 2.1 Vetores avulsos de salto — extensão A/B

Seis vetores de 3 bytes (`JP` para rotina interna existente, sem
código novo), nos mesmos endereços na A e na B (na B, só com o
banco 0 paginado). Programa que usa qualquer um deles **não roda
na ROM original**.

| Vetor | Endereço | Destino | Convenção | ROMs |
|---|---|---|---|---|
| `PLOT_POINT` | `$CCB7` | `JP $D3DA` | A = x, B = y; modo `$0358`, cor `$00F6`, desenha/apaga `$0354`, sem limites; preserva BC/DE/HL | A/B |
| `LINE_DRAW` | `$D48F` | `JP $D233` | H = x1, L = y1, A = x2, B = y2; modo/cor/`$0354` em memória | A/B |
| `GFX_CLEAR` | `$D4D9` | `JP $D4DC` | limpa os 6 KiB da VRAM; preserva HL/DE | A/B |
| `VRAM_SHOW` | `$DB39` | `JP $C886` | mostra a VRAM (porta `$80`, sombra `$00F5`); preserva AF e os demais | A/B |
| `VRAM_HIDE` | `$F8A4` | `JP $C879` | esconde a VRAM (portas `$12`/`$80`, sombra `$00F5`); preserva AF e os demais | A/B |
| `PRINT_INT` | `$FCFD` | `JP $EE8B` | HL decimal **sem sinal**, 0–65535, sem CRLF; destrói o FAC. HL = `$FFD6` imprime `65494`, não `-42` | A/B |

## 3. Kernel e E/S (internas)

| Rotina | End. | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| VRAM_SHOW | `$C886` | Torna a VRAM visível à CPU: porta `$80` = `($00F5) AND $FE` | Sombra `$00F5` | Porta escrita. Preserva AF e demais | Orig/A/B |
| VRAM_HIDE | `$C879` | Oculta a VRAM: porta `$12` = 0, porta `$80` = `($00F5) OR 1` | Sombra `$00F5` | Portas escritas. Preserva AF e demais | Orig/A/B |
| Cursor mostra | `$CB1D` | Inverte o bit 7 da célula do cursor (32 col.) | `($015B)` = posição do cursor | Célula invertida. Destrói A/flags; preserva HL/DE/BC | Orig/A/B |
| Cursor esconde | `$CB2D` | Se `$012F` par, chama `$CB1D`; zera `$012F` | `$012F` = contador de piscamento | `$012F` = 0. Preserva AF/HL/DE/BC | Orig/A/B |
| SCROLL | `$CA0E` | Rola o texto uma linha para cima | — | **Não chamável isolada** (cauda do PUTCHAR). A/B limpa a última linha com espaços; orig. não | Orig/A/B |
| Lê AY reg 15 | `$C465` | Lê colunas do teclado (bits 0–5 ativo baixo, 6 SHIFT, 7 CTRL/EAR) | — | A = valor cru; reg 15 fica selecionado. Preserva BC/DE/HL; A/B preserva estado de interrupção | Orig/A/B |
| Mede pulso | `$C137` | Mede largura do pulso EAR do cassete | — | A = contagem. Preserva DE/BC/HL. Orig. bloqueia sem timeout; A/B timeout ~3,9 s vira erro tratável | Orig/A/B |
| Calibra fita | `$C258` | Calibra o limiar a partir dos tons líder | — | Limiar em `$00FF`. Destrói registradores | Orig/A/B |
| Lê byte de fita | `$C26E` | Lê start + 8 bits LSB + paridade ímpar | Limiar `$00FF` | A = byte. Erro de paridade não retorna ao chamador: imprime `REBOBINE A FITA…` e volta ao loader (A/B com NZ). Preserva BC/DE/HL | Orig/A/B |
| Escreve byte | `$C51E` | Grava start + 8 bits LSB + paridade ímpar | C = byte | Byte gravado. Preserva BC; destrói A/flags | Orig/A/B |
| Escreve bit | `$C539` | Um bit no MIC (AY reg 14 bit 7) | Carry = bit (1 = pulso curto, 0 = longo) | Carry preservada. Preserva AF/BC/DE/HL | Orig/A/B |
| RAM_SIZE | `$C2FD` | Sonda de RAM (complementa e restaura byte a byte) | HL = endereço inicial − 1 (boot usa `$0438`) | HL = último byte de RAM válido. Destrói A/B/flags | Orig/A/B |
| Parse SOUND/TEMPO | `$CF76` | Lê 3 argumentos byte separados por vírgula | HL = texto | B = arg1, C = arg2, A = arg3 (canal 1–3; carry = canal 1, Z = canal 2). Canal fora de 1–3 → `?PI`. HL avançado | Orig/A/B |
| TEMPO (handler) | `$CF9A` | `TEMPO a,b,c`: a = freq. do envelope, b = compasso 0–3, c = canal | HL = texto, Z = sem argumentos | Grava no estado da voz; retorna via `$CEBA` (A = 0). b fora de 0–3 → `?PI`. Destrói A/DE/flags | Orig/A/B |
| SOUND (handler) | `$CFCE` | `SOUND x,y,z`: x = nota (96 notas, tabela `$C49F`), y = duração, z = canal; espera o canal liberar | HL = texto, Z = sem argumentos | Nota enfileirada. A/B: com DI descarta a nota, com EI espera até ~7,3 s. Orig.: espera sem teto. Destrói A/flags | Orig/A/B |
| JSTICK | `$CC2C` | Classifica código de tecla de dois jogadores no teclado (não lê joystick nem portas); quebrada pelo desvio errado em `$CC7E` | A = código cru do KEY_SCAN em modo de jogo (`$011B–$011E`) | Só `Q/W/E/R/T` → 2, `I/O/P/[/]` → 3 e `K` → 5 retornam (preserva BC/DE/HL/IX/IY/IFF, destrói AF, Z = 1 só no tiro). Qualquer outro A, inclusive 0/sem tecla, cai em `$C3FB` (meio do KEY_SCAN): escreve `H+L` em `$011B+C` e, com C ≤ 2 e `$0106 ≠ $FF`, retorna com A = C+1 e HL destruído; com C ≥ 3 ou `$0106 = $FF` consome a pilha do chamador. **Na A/B a área foi reutilizada pelo residente: chamar quebra** | Só orig. |

O JSTICK pretendia devolver, por tecla, bit 0 = jogador (0 esquerdo,
1 direito), bit 1 = tiro e bits 2–5 = quatro direções — esquerdo:
tiro `Q/W/E/R/T` = 2, `A` = 4, `F` = 8, `S`/`C` = 16, `D` = 32;
direito: tiro `I/O/P/[/]` (e `: ' N`) = 3, `K` = 5, `L` = 17,
`;`/`M` = 33 (a direção 9 não existe); outra tecla ou nenhuma = 0.
Isso só acontece com o patch `JP NZ,$CC83` em `$CC7E`. Joystick
físico não passa por ele: é tecla via KEY_SCAN (joy1 = I/Q/Y/1/9,
joy2 = H/P/X/0/@), e só I/Q/P coincidem com os códigos de tiro.

Hooks em RAM chamados de dentro da varredura de teclado: `JOB` (`$0120`,
padrão RET) e `JOBM` (`$0130`, padrão `JP $C0E9` pisca o cursor; `POKE
304,201` = cursor estável, `POKE 304,195` = piscante). Quem instala hook
próprio deve preservar registradores, retornar com RET e encadear o
anterior ao ocupar JOB.

## 4. Gráficos (internas e handlers)

Modos: `TEXT` 32×16 caracteres; `GR` CG3 128×64 4 cores (porta `$88`/`$8A`);
`GR6` CG6 128×192 4 cores (porta `$98`/`$9A`, só A/B); `HGR` RG6 256×192
preto/branco (porta `$9F`); `HGR2` RG6 preto/verde (porta `$9D`, só A/B).
Todos com 32 bytes por linha, VRAM em `$8000`, origem (0,0) no canto
superior esquerdo. `COLOR=n`/`COLOR2=n` (n 0–3) selecionam cor de desenho e
paleta (COLOR2 só A/B): paleta 1 verde/amarelo/azul/vermelho, paleta 2
buff/ciano/magenta/laranja.

| Rotina | End. | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| PLOT_POINT | `$D3DA` | Plota/apaga um pixel conforme modo, cor e flag | A = x, B = y; memória: `$0358` modo, `$00F6` cor, `$0354` 1 = desenha/0 = apaga. Sem checagem de limites | Pixel na VRAM (SHOW/HIDE internos). Preserva BC/DE/HL; destrói A/flags | Orig/A/B |
| LINE_DRAW | `$D233` | Linha de Bresenham via PLOT_POINT | H = x1, L = y1, A = x2, B = y2; modo/cor/`$0354` em memória | Linha desenhada. Destrói AF/BC/DE/HL. A/B: diagonal 45° até x = 255 termina; orig. podia travar | Orig/A/B |
| PARSE_COORD | `$D377` | Lê `x,y` do texto e valida por modo; fora da faixa → `?PI` | HL = texto; `$0358` = modo | A = x, B = y; `$035A` = x, `$0359` = y (último ponto); HL avançado. Destrói A/B/flags | Orig/A/B |
| GFX_CLEAR | `$D4DC` | Limpa os 6 KiB da VRAM com zeros | — | VRAM zerada. Preserva HL/DE; destrói A/flags | Orig/A/B |
| TEXT (handler) | `$D462` | Volta ao texto, limpa com espaços, restaura opcode do JOBM | HL = texto, só age se Z | `$0358` = 0. Preserva HL/DE; destrói A/flags | Orig/A/B |
| GR / HGR (handlers) | `$D4A9` / `$D4D6` | Entra em CG3/RG6: limpa VRAM, origem zerada, JOBM = RET; em 80 col. → `?TI` | HL = texto, só age se Z | `$0358` = 1 (GR) ou 2 (HGR); `$0359/$035A` = 0. Preserva HL/DE; destrói A/flags | Orig/A/B |
| COLOR (handler) | `$D528` | `COLOR=n`, n 0–3 (fora → `?PI`) | HL = texto (lê `=n`) | `$00F6` = n; A/B: COLOR= força paleta 1, COLOR2= paleta 2 (`$0353`); A = n. HL avançado; destrói A/flags | Orig/A/B |
| GR6/COLOR2/HGR2/CIRCLE | `$F626`–`$F8AE` | Recursos gráficos novos (649 bytes): `gr_tramp` `$F626`, `gr_port` `$F63E`, `coord_tramp` `$F658`, `color_tramp` `$F682`, `hgr_tramp` `$F6B6`, `circle_check` `$F6D1`, `circle_do` `$F6FE`, plot direto `plotcg` `$F834`/`plotrg` `$F841` | Via handlers GR/COLOR/HGR/LET (reconhecimento por nome, sem token novo). `CIRCLE (x,y,r)`, r 0–127 (fora → `?FC`), recorte por ponto | Desenho na VRAM; ponteiro de plot em `$0380`. Contexto de handler | A/B/C/T |

## 5. Núcleo do BASIC (internas e handlers)

Convenções gerais: **HL é o ponteiro de texto** do interpretador; o
resultado de expressão fica no **FAC** (`$03BF–$03C2`) com o tipo em
`$0390` (0 = numérico, 1 = string; na A/B, com inteiros ativos, o tipo fino
fica em `$038C`). Handlers de comando recebem HL/A no caractere após o
token e retornam para o loop `$DD4E` empilhado pelo despachante — não são
sub-rotinas comuns. Comandos originais despacham pela tabela `$D6EB`
(54 entradas, tokens `$80–$B5`), funções originais pela `$D561`
(24 entradas, `$C8–$DF`), operadores pela `$D757`. Na A há ainda
9 palavras novas com token próprio `$E0–$E8` (`CIRCLE`, `BEEP`,
`NOBEEP`, `GR6`, `COLOR2`, `HGR2`, `CLEAR2`, `TSAVE` e a função
`INKEY$`), somadas aos 96 tokens originais inalterados (105 no
total); na B são 13, `$E0`–`$EF`, com `KILL` (`$E9`), `RENAME`
(`$EA`), `COPY` (`$EB`) e `MOVE` (`$EC`) só dela (109 no total) —
programas antigos tokenizam idênticos; as novas são reservadas.
O `INKEY$` (`$E8`) não passa pelo `FUNC_DISPATCH`: o gancho fica no
primário, em `$E375` (ver linha do `INKEY$` na tabela abaixo).

| Rotina | End. | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| CHRGET | `$DDA0` | Avança e lê o próximo caractere, pulando espaços | HL = caractere anterior ao desejado | HL → caractere lido; A = caractere; carry = 1 se dígito; Z = 1 se `$00` ou `:`. Preserva BC/DE | Orig/A/B |
| SYNCHK | `$DC11` | Confere caractere esperado, **1 byte inline após o CALL** | HL → caractere atual; byte inline = esperado | Igual: cai em CHRGET. Diferente: erro `?SN`, não retorna. Preserva BC/DE | Orig/A/B |
| TOKENIZE | `$D9EE` | Tokeniza a linha (tabela `$D591`); não tokeniza em string nem após REM/DATA | HL → texto-fonte; destino fixo `$0200` | HL = `$01FF`; DE após os zeros finais; C = comprimento + 5; A = 0. Destrói AF/B/DE/HL | Orig/A/B |
| CHAR_OUT | `$DC1C` | Saída de caractere do BASIC (largura `$0342`, coluna `$038E`, PR#, inverso) | A = caractere; `($0344)` ≠ 0 suprime | AF restaurado. Preserva AF/BC | Orig/A/B |
| STMT_DISPATCH | `$DD7D` | Despacha comando pela tabela `$D6EB` | HL → `:` ou caractere anterior ao token | Handler entra com HL/A após o token; seu RET vai a `$DD4E`. Letra cai em LET; token `> $B5` → `?SN` | Orig/A/B |
| FRMEVL | `$E2D0` | Avalia expressão com precedência | HL → primeiro caractere da expressão | FAC = valor; `$0390` = tipo; HL → terminador. Destrói AF/BC/DE | Orig/A/B |
| FRMEVL_PREC | `$E2D3` | Variante recursiva com precedência mínima | D = precedência mínima; HL → caractere anterior | Como FRMEVL | Orig/A/B |
| Primário | `$E344` | Avalia primário (número, string, variável, função, parênteses, unários, NOT, FN). Na A/B, gancho em `$E375` reconhece o token `$E8` (`INKEY$`) antes do despacho de funções | HL → caractere anterior ao primário | FAC = valor; `$0390` = tipo; HL → terminador. Falta de operando → `?FO`. Destrói AF/BC/DE | Orig/A/B |
| FUNC_DISPATCH | `$E3A3` | Despacha função pela tabela `$D561` | A = token − `$C8` (0–23); HL → token da função | Argumento(s) avaliados; FAC/`$0390` = resultado; HL após o `)`. Destrói AF/BC/DE | Orig/A/B |
| Procura/cria variável | `$E484` | Localiza ou cria variável simples; com `(` desvia para arrays. Variante DIM em `$E47F` | HL → primeira letra do nome | DE → valor (entrada de 6 bytes + 2); HL após o nome; BC = nome codificado; `$0390` = tipo. Não atribuída chamada do primário não cria (sentinela). Destrói AF | Orig/A/B |
| Arrays | `$E528` | Avalia subscritos, localiza/cria array (sem DIM cria dimensão 10) | Só via `$E484`: BC = nome, HL → `(`, `$038F` = flag DIM | DE → elemento; HL após o `)`. Erros `?II`/`?DI`/`?MR`. Destrói AF/BC | Orig/A/B |
| Checa numérico | `$E2BF` | Exige FAC numérico (variante que avalia: `$E2BC`) | `$0390` = tipo | Retorna se numérico; senão `?TI`. Preserva BC/DE/HL; destrói AF | Orig/A/B |
| Checa string | `$E2C0` | Exige FAC string | `$0390` = tipo | Retorna se string; senão `?TI`. Preserva BC/DE/HL; destrói AF | Orig/A/B |
| ERROR_HANDLER | `$D856` | Imprime `?XX ERRO` e, em programa, ` EM n` | E = 2× índice do erro (0–36; entradas `$D83E–$D855`) | Não retorna: reseta SP, imprime e cai no prompt. Destrói tudo | Orig/A/B |
| FIND_FRAME | `$D7F5` | Busca quadro FOR (marcador `$81`) na pilha | DE → variável procurada, ou DE = 0 para qualquer FOR | Achou: Z = 1, HL → após o ponteiro no quadro, BC = 13. Não achou: NZ, A = marcador do 1º quadro não-FOR. Preserva DE | Orig/A/B |
| Procura linha | `$D982` | Procura linha pelo número (variante `$D985` com HL = início) | DE = número da linha | Achou: carry = 1, Z = 1, BC → início da linha, HL = elo da próxima. Não achou: carry = 0, BC → primeira maior. Preserva DE | Orig/A/B |
| Insere/apaga linha | `$D901` | Linha com número insere/substitui/apaga; sem número executa direto | HL → caractere anterior ao início da linha (`$01FF`) | Não retorna. Destrói tudo | Orig/A/B |
| Relinka | `$D967` | Refaz os elos das linhas e limpa variáveis | — (usa TXTTAB) | Não retorna (cai no prompt). Destrói AF/DE/HL | Orig/A/B |
| PRINT (handler) | `$E06D` | Imprime lista de expressões, `,`/`;`, TAB(/SPC(/VTAB( | HL/A = caractere após o token | HL → terminador, A = terminador, Z = 1. Destrói AF/BC/DE/FAC | Orig/A/B |
| INPUT (handler) | `$E18A` | Lê valores do teclado para variáveis | HL/A após o token; proibido em modo direto | Variáveis atribuídas; HL → terminador. A/B: dado inválido imprime `?REENTRE DADOS` e reexecuta | Orig/A/B |
| LIST (handler) | `$DC4F` | Lista programa ou faixa (`LIST`, `LIST 50`, `LIST 50-90`, `LIST 50-`, `LIST -90`) no `PR#` ativo; ^S pausa, ^C interrompe. Na B, string desvia para o LIST do pendrive: `LIST ""`/`"*"`/`"*.*"` tudo do diretório corrente, filtro `*`/`?` por componente 8.3 sem caixa (`"*.BAS"`, `"PROG?.TXT"`, `"JOGO*"`; sem ponto qualquer extensão, `"PROG."` só sem extensão), nome exato sem curinga = consulta silenciosa sem imprimir em nenhuma saída sob qualquer `PR#`; literal ou expressão; preserva abertos/cwd/`PR#`; contadores compartilhados `PEEK(240)`/`PEEK(241)` e bytes 32 bits `PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)` (seção 9) | HL após o token | Numérico: não retorna (termina no prompt). String na B: continua após `:`. Destrói tudo | Orig/A/B (string: só B) |
| NEW (handler) | `$D9A1` (token `$AC`) | Apaga programa, variáveis, arrays e `DEF FN` e reinicia a execução; idêntico nas três ROMs. Não limpa tela/modo, não desativa `CLEAR2`/`COLUMN`/inteiros nem, na B, o pendrive; preserva o teto de memória. Contraste: `CLEAR` preserva o programa; `EXIT` fecha arquivo (B) e, sem parâmetro sob `PR#0`/`PR#1`/`PR#2`, warm reset preservando o programa | HL após o token | Não retorna (prompt) | Orig/A/B |
| EXIT (handler) | vetor `$C003` | Warm reset (ver seção 2). Na B, `EXIT [N]` com `N` expressão sem parênteses e truncamento: sem parâmetro fecha os dois arquivos `PR#3`/`PR#4` qualquer canal (sob `PR#3`/`PR#4`/`PR#5` volta ao `PR#0` e continua; sob `PR#0`/`PR#1`/`PR#2` warm completo preservando o programa); `EXIT 0` fecha os dois e continua sem warm em qualquer canal (sob `PR#5` a serial continua; sob `PR#3`/`PR#4` volta ao `PR#0`); `EXIT 3`/`EXIT 4` fecha só o slot e continua, canal preservado se não era o fechado; fora de 0/3/4 `?PI`, string `?TI`, `EXIT(N)`/lixo `?SN`, `:` encadeia; slot vazio código 3 em `PEEK(241)`; erro de fechamento código 7 sem parar, tentando o segundo. Na original, `EXIT N` continua `?SN`; nas A/C a instrução é a mesma, com a limitação do hardware | HL após o token | Conforme a forma (seção 9) | Orig/A/B/C (`[N]`: A/B/C) |
| FRE (função) | `$E605` (token `$CC`) | Função sempre com parênteses e argumento (`FRE 0`/`FRE()` → `?SN`), argumento pode ser expressão. `FRE(0)` memória livre p/ programa e variáveis; `FRE("")` strings. Nas B/C (grupo de armazenamento A/B/C), valores exatos 1–5: `FRE(1)` arquivos no diretório corrente (grava contagem saturada em `PEEK(240)`, devolve exata), `FRE(2)` arquivos abertos `PR#3`/`PR#4` (0–2), `FRE(3)` bytes livres no pendrive (exato no contador de bytes; float arredonda acima de 16.777.216), `FRE(4)` arquivos em todo o pendrive recursivo (caminho ≤255, ≤255 subdiretórios/diretório; acima -1 código 8), `FRE(5)` arquivos da última consulta do LIST string (só lê `PEEK(240)`). Qualquer outro número = memória livre igual `FRE(0)`. Sem pendrive, `FRE(1)`/`FRE(3)`/`FRE(4)` devolvem -1 com código em `PEEK(241)` sem parar; `FRE(2)`/`FRE(5)` não acessam o pendrive. Na original só `FRE(0)`/`FRE("")` são especiais; na A, 1–5 falham pela limitação de hardware | FAC = argumento avaliado | FAC = float. `FRE(0)` sem programa: A 14.614/12.822/11.392, B 47.382/47.370 | Orig/A/B/C (1–5: A/B/C) |
| SAVE (handler) | `$E9AA` | Grava programa em fita; `SAVE*` (`$DE8A`) grava matriz | HL/A após o token | HL após o nome. Destrói AF/BC/DE | Orig/A/B |
| LOAD (handler) | `$EA1D` | Carrega programa de fita e relinka; `LOAD*` (`$DE88`) carrega matriz | HL/A após o token | Não retorna no caminho normal. Destrói tudo | Orig/A/B |
| Nome de arquivo | `$E9E2` | Lê nome de até 5 caracteres para `$018D`, terminador CR | HL → primeiro caractere do nome | Nome em `$018D`; HL após o nome; A = `$0D`. Preserva BC/DE; destrói AF | Orig/A/B |
| Compara nome | `$EA6D` | Compara nome lido (`$017F`) com o desejado (`$018D`), 5 caracteres | Buffers fixos | Z = 1 igual, NZ diferente. Preserva BC/DE/HL; destrói AF | Orig/A/B |
| Inteiro 16 bits | `$DEE4`/`$DEE7` | Avalia expressão inteira ≥ 0 (`$DEE7` sem CHRGET inicial) | HL → expressão | DE = inteiro; HL → terminador. Negativo → `?PI`. Destrói AF/BC/FAC | Orig/A/B |
| FAC → inteiro | `$DEF0` | Converte FAC para inteiro por piso (16 bits baixos em DE) | FAC | DE = inteiro com sinal. Preserva HL; destrói AF/BC | Orig/A/B |
| CALL (handler) | `$D079` | Chama rotina em endereço decimal literal | HL após o token | Rotina entra com HL = endereço, retorno `$D083`; o RET dela restaura HL → terminador | Orig/A/B |
| POKE (handler) | `$EDDE` | `POKE expr,byte` | HL → expressão do endereço | HL → terminador. Destrói AF/BC/DE/FAC | Orig/A/B |
| PEEK (função) | `$EDD7` | Lê byte do endereço já avaliado no FAC | FAC = endereço | FAC = byte, `$0390` = 0. Destrói AF/BC/DE/HL internamente | Orig/A/B |
| INP (função) | `$E959` | Lê porta de E/S via vetor RAM `$033E` | FAC = porta 0–255 (gravada em `$033F`) | FAC = byte lido. Destrói registradores internamente | Orig/A/B |
| OUT (handler) | `$E965` | `OUT porta,valor` via vetor RAM `$0306` | HL → expressão da porta | HL → terminador. Destrói AF/BC/DE/FAC | Orig/A/B |
| WAIT (handler) | `$E96B` | Espera `((IN(porta) XOR xor) AND máscara) ≠ 0` | HL → expressão da porta; xor opcional (padrão 0) | HL → terminador quando a condição fica verdadeira (sem timeout). Destrói AF/BC/DE/FAC | Orig/A/B |
| USR (função) | `$0303` (RAM) | Vetor do usuário; padrão `JP $DEF6` (erro `?PI`) | FAC = argumento | FAC = resultado da rotina do usuário | Orig/A/B |
| INKEY$ (função) | A: rotina em `$CC98` (antes do vetor `PLOT_POINT` `$CCB7`); B: stub de gate `$F638` (banco 0) → `prim_body` `$D171` / `inkey` `$D187` (banco 1, via gate) | Token `$E8`, sem parênteses e sem argumento, só em expressão (`INKEY$()` e comando solto dão `?SN`). Leitura fresca nos dois modos `FAST`/`SLOW` (inclusive em FAST, no máximo uma por comando), atualizando 285 (`KEY_PRESSED`) e 283 (`KEY0`). Não bloqueia, sem fila nem consumo; tecla segurada repete a cada comando; avaliações repetidas no mesmo comando veem o mesmo estado; joystick entra como tecla pelo `KEY0`; vale antes/depois de `CLEAR2`/`COLUMN` e com arquivos do pendrive abertos | Contexto do primário (gancho em `$E375`); não chamar direto | FAC = descritor de string `""` (sem tecla) ou de 1 caractere; `STRING_FLAG` (`$0390`) = 1 e, com inteiros ativos, `TYPE` (`$038C`) = 1 (string); HL após o token | A/B/C/T |

Erros: o valor em E é 2× o índice; códigos de 2 letras em `$D76C–$D791`:
0 NF, 2 SN, 4 RG, 6 FD, 8 PI, 10 SE (overflow), 12 FM, 14 LI, 16 II,
18 MR, 20 DZ, 22 DI, 24 TI, 26 FC, 28 CL, 30 CC, 32 NC, 34 FI (só A/B:
payload não confere), 36 FO.

## 6. Ponto flutuante MBF32 e strings (internas)

Formato Microsoft de precisão simples: 23 bits de mantissa + bit implícito,
expoente com bias 128, faixa ≈ ±2,9×10⁻³⁹ a ±1,7×10³⁸. Na memória:
`[mantissa baixa][mantissa média][sinal+mantissa alta][expoente]`; zero é
expoente 0. Nos registradores, o FAC viaja como **BCDE** (B = expoente,
C = sinal+mantissa alta, D/E = mantissa média/baixa). Operadores binários:
o operando esquerdo vai para a pilha via `$ED04` (recuperável com
`POP BC`/`POP DE` como BCDE), o direito fica no FAC. Overflow → `?SE`,
underflow vira 0 silencioso, divisão por zero (inclusive 0/0) → `?DZ`.

| Rotina | End. | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| FADD | `$EA9A` | FAC += BCDE (variante `$EA8C`: FAC += (HL)) | FAC, BCDE (ou HL → MBF32) | FAC = soma; BCDE = FAC no caminho principal. Destrói A/BCDE/HL/flags | Orig/A/B |
| FSUB | `$EA91` | FAC = (HL) − FAC (variante `$EA95`: BCDE da pilha − FAC) | HL → MBF32, FAC | FAC = diferença. Destrói A/BCDE/HL/flags | Orig/A/B |
| FMUL | `$EBCF` | FAC ×= BCDE | FAC, BCDE | FAC = produto, BCDE = FAC. Destrói A/BCDE/HL/flags | Orig/A/B |
| FDIV | `$EC2D` | FAC = BCDE ÷ FAC (o FAC é o divisor) | BCDE = dividendo, FAC = divisor | FAC = quociente, BCDE = FAC. FAC = 0 → `?DZ`. Destrói A/BCDE/HL/flags | Orig/A/B |
| NORMALIZE | `$EAE7` | Normaliza/arredonda a mantissa CDE para o FAC | CDE = mantissa, B = ajuste de expoente, `($03C2)` expoente, `($03C3)` sinal, carry = negar antes | FAC normalizado, HL = `$03C3`. **Não chamar direto** sem preparar `$03C2/$03C3`/carry | Orig/A/B |
| ZERO_FAC | `$EAFD` | Zera o FAC (só o expoente; variante `$EAFE` exige A = 0) | — | A = 0, Z = 1, `($03C2)` = 0. Preserva BCDE/HL | Orig/A/B |
| PUSH_FAC | `$ED04` | Empilha o FAC (4 bytes) | FAC | `POP BC`/`POP DE` recuperam BCDE. **Preserva A/BC/DE/HL/flags** | Orig/A/B |
| FAC = BCDE | `$ED14` | Grava BCDE no FAC | BCDE | FAC gravado. Preserva BC/HL/A/flags; destrói DE | Orig/A/B |
| FAC = (HL) | `$ED11` | Carrega MBF32 da memória para o FAC | HL → MBF32 | FAC gravado, HL += 4. Preserva A/flags; destrói BCDE | Orig/A/B |
| BCDE = FAC | `$ED1F` | Lê o FAC para BCDE | FAC | BCDE, HL = `$03C3`. Preserva A/flags | Orig/A/B |
| BCDE = (HL) | `$ED22` | Carrega MBF32 da memória para BCDE | HL → MBF32 | BCDE, HL += 4. Preserva A/flags | Orig/A/B |
| SIGN | `$ECD3` | Sinal do FAC | FAC | A = −1/0/+1; M = negativo, Z = zero. Preserva BC/DE/HL | Orig/A/B |
| NEG_FAC | `$ECFC` | Inverte o sinal do FAC | FAC | Sinal invertido, HL = `$03C1`, A = novo byte. Preserva BC/DE | Orig/A/B |
| FCOMP | `$ED4D` | Compara FAC com BCDE | FAC, BCDE | A = +1 se FAC > BCDE, 0 se igual, −1 se menor. Preserva FAC/BCDE; destrói A/HL/flags | Orig/A/B |
| INT16 → FAC | `$ECEA` | Inteiro → FAC | CDE = inteiro de 24 bits com sinal, B = expoente destino (`$98` int16 em DE, `$88` byte em A via `$ECE5`) | FAC normalizado, HL = `$03C3`. Destrói A/BCDE/HL/flags | Orig/A/B |
| FAC → INT16 | `$ED7A` | FAC → inteiro por piso (entrada usual `$DEF0` carrega A; em `$ED7A` A só importa zero/não-zero, o expoente vem do FAC) | A = expoente do FAC | `CDE` = piso(FAC) em 24 bits, DE = 16 bits baixos com wrap, B = 0. Preserva HL; destrói FAC (`$03C1`/`$03C3`). Expoente > `$98`: sem erro nem saturação — positivo sai 0, negativo sai −1 | Orig/A/B |
| INT | `$EDA5` | FAC = floor(FAC) | FAC | FAC inteiro; A = byte baixo do truncado. Expoente ≥ `$98`: retorna sem tocar o FAC. Destrói A/BCDE/HL/flags | Orig/A/B |
| SGN / ABS | `$ECE2` / `$ECF8` | FAC = sinal / valor absoluto | FAC | FAC = −1/0/+1 / FAC ≥ 0. Destrói A/BCDE/HL/flags (ABS positivo só A/flags) | Orig/A/B |
| PARSE_NUMBER | `$EDEF` | Texto → FAC (aceita `.`, `E`, sinais; expoente saturado na A/B) | HL = texto, A = 1º caractere (carry de CHRGET = dígito) | FAC = número, HL = 1º caractere não numérico. Overflow `?SE`, underflow 0. Destrói A/BCDE/flags | Orig/A/B |
| FAC_TO_STR | `$EE96` | FAC → texto, 6 dígitos significativos | FAC | HL = `$03C4`, buffer terminado em 0. Destrói A/BCDE/flags **e o FAC** | Orig/A/B |
| PRINT_INT | `$EE8B` (vetor avulso `$FCFD` na A/B) | Imprime HL decimal **sem sinal**, 0–65535, sem CRLF (HL = `$FFD6` imprime `65494`) | HL = u16 | Impresso. Destrói A/BC/DE/HL/flags/FAC | Orig/A/B |
| POLY / POLY2 | `$F03E` / `$F02F` | Polinômio de Horner / em x² vezes x (séries ímpares); n = nº de coeficientes (grau n−1), n ≥ 1 | HL → tabela `[n][coeficientes MBF32]`, FAC = x | FAC = valor. POLY: HL = tabela+1+4n, A = 0, BCDE = x, Z = 1. POLY2: HL destruído pelo FMUL final (`$03C3` no caminho normal, BCDE = FAC, A = byte alto do FAC; polinômio nulo preserva HL = tabela+1+4n e BCDE = x; x = 0/underflow HL = `$EBD8`). Destrói A/flags/FAC/`$03C3` | Orig/A/B |
| SQR | `$EF81` | √FAC via potência x^0,5; negativo → `?PI` | FAC | FAC = raiz. Destrói A/BC/DE/HL/flags | Orig/A/B |
| POWER | `$EF8C` | FAC = BCDE ^ FAC (entrada `$EF8A`: base na pilha) | BCDE = base, FAC = expoente | FAC = potência. Expoente 0 → 1; base 0 e expoente negativo → `?DZ` | Orig/A/B |
| EXP / LOG | `$EFCE` / `$EB8E` | e^FAC / ln(FAC) (FAC ≤ 0 → `?PI`) | FAC | FAC = resultado. Precisão ~1e-6 | Orig/A/B |
| SIN / COS / TAN / ATN | `$F0D8` / `$F0D2` / `$F139` / `$F14E` | Trigonometria em radianos por polinômio | FAC | FAC = resultado. `SIN(1E30)` = 0 por perda de fração (herdado) | Orig/A/B |
| RND | `$F05E` | Gerador pseudoaleatório (estado `$0317–$033D`) | FAC: < 0 semeia, = 0 repete o último, > 0 avança | FAC ∈ [0,1). Destrói A/BC/DE/HL/flags | Orig/A/B |
| STR_ALLOC | `$E74C` | Aloca A bytes no espaço de strings (GC + retentativa) | A = comprimento | DE = endereço do bloco, FRETOP atualizado, HL = `($0345)`. Preserva A/flags; destrói BC/DE/HL | Orig/A/B |
| STR_GC | `$E775` | Coleta de lixo: compacta e corrige descritores | — | FRETOP atualizado. Destrói A/BC/DE/HL/flags | Orig/A/B |
| STR_DESC_BUILD | `$E6E9` | Monta descritor temporário em `$03A2` | A = comprimento, DE = endereço dos caracteres | HL = `$03A2`, DE = endereço. Preserva A/DE/flags | Orig/A/B |
| STR_COPY_DESC | `$E6D1` | Copia a string do descritor (HL) para espaço novo | HL → descritor fonte | DE = `$03A2` (temporário não registrado), HL = fim da cópia. Destrói A/BC/DE/HL/flags | Orig/A/B |
| STR_LITERAL | `$E6F5` | Literal vira string corrente (descritor aponta para o texto, sem copiar) | HL = byte anterior ao início do texto | Descritor temporário registrado, HL após o terminador, A = (HL). Comprimento > 255 → `?FC` na A/B. Destrói A/BC/DE/flags | Orig/A/B |
| PRINT_STR_DESC | `$E737` | Imprime a string corrente e libera o temporário | `($03BF)` → descritor | E = 0, BC = fim dos caracteres, HL = descritor+4. Destrói A/BC/DE/HL/flags | Orig/A/B |
| STR_CONCAT | `$E823` | Handler do `+` de strings | FAC = descritor esquerdo, HL = texto do operando direito | String corrente = concatenação; retorna ao laço do FRMEVL. Soma > 255 → `?CL`. Não chamável isolado | Orig/A/B |
| LEN / ASC | `$E89D` / `$E8AC` | Comprimento / código do 1º caractere (vazia → `?PI`) | String no FAC | FAC = número, `$0390` = 0, A = valor. Destrói A/BC/DE/flags | Orig/A/B |
| CHR$ | `$E8BD` | String de 1 caractere | FAC = código 0–255 (fora → `?PI`) | String temporária registrada, HL = texto, A = (HL) | Orig/A/B |
| LEFT$ / RIGHT$ | `$E8CD` / `$E8FC` | Primeiros/últimos n caracteres | Descritor esquerdo na pilha, A = E = n, HL = texto antes do `)` | String temporária, HL após o `)` | Orig/A/B |
| MID$ | `$E905` | Substring (3º argumento opcional, padrão 255) | String + início já avaliados, HL = texto | String temporária. Início 0 → `?PI`; além do fim → vazia | Orig/A/B |
| VAL / STR$ | `$E934` / `$E6C1` | String → número / número → string | String / FAC numérico | FAC = número (`$0390` = 0) / string temporária registrada | Orig/A/B |

Descritor de string: 4 bytes `[comprimento][não usado][endereço lo]
[endereço hi]`. A string corrente tem `STRING_FLAG` (`$0390`) = 1 e
`($03BF)` apontando para o descritor. O espaço de strings cresce de cima
para baixo a partir do himem; `FRETOP` (`$03A6`) marca o topo em uso.

## 7. Monitor DEBUG (handler e helpers)

Entrada pelo comando `DEBUG` (`$F1F4`): instala `RST $30` → `$F4F2`
(breakpoint), modelo em RAM e prompt. Comandos reais da tabela `$F255`:
D dump, F fill, G go/breakpoints, M move, Q quit, S substitute,
R registradores, X examina registrador. Na B o monitor mora no banco 0 e
entrar nele fecha os dois arquivos do pendrive antes.

| Rotina | End. | O que faz | Entrada | Saída / retorno | ROMs |
|---|---|---|---|---|---|
| DEBUG | `$F1F4` | Entra no monitor | — (comando BASIC) | Prompt do monitor; Q volta ao BASIC (`$F21C`) | Orig/A/B |
| MON_PUT_INLINE | `$F40F` | Imprime o byte inline após o CALL | Byte inline | Retorna após o byte, C = caractere. Preserva HL/DE/B; destrói A/C/flags | Orig/A/B |
| MON_CRLF | `$F422` | Imprime CR+LF | — | C = LF. Preserva HL/DE/B | Orig/A/B |
| MON_PUT_HL_HEX | `$F42B` | Imprime HL em hex (4 dígitos; variante `$F430` byte em A) | HL (ou A) | Dígitos impressos. Preserva HL/DE/B; destrói A/C/flags | Orig/A/B |
| MON_PARSE_HEX | `$F495` | Lê endereço hex do teclado com eco (variante `$F49B`: 1º dígito em A) | Teclado (ou A) | HL = valor, A = B = delimitador; carry = 1 se CR, 0 se espaço/vírgula. CTRL-C/inválido volta ao prompt sem retornar. Preserva C/DE | Orig/A/B |
| MON_BREAKPOINT | `$F4F2` | Entrada do `RST $30`: salva registradores (incl. IX/IY/alternativos), imprime `#` + PC, restaura opcodes | Via RST $30 | Não retorna ao código interrompido (retomada pelo comando G) | Orig/A/B |

## 8. Recursos das MC-1000A, MC-1000B e MC-1000C (e da T, onde indicado)

São 16 palavras novas com token próprio `$E0`–`$EF` nas ROMs A, B
e C — `CIRCLE` (`$E0`), `BEEP` (`$E1`), `NOBEEP` (`$E2`), `GR6`
(`$E3`), `COLOR2` (`$E4`), `HGR2` (`$E5`), `CLEAR2` (`$E6`),
`TSAVE` (`$E7`), a função de string `INKEY$` (`$E8`, sem
parênteses), `KILL`/`RENAME`/`COPY`/`MOVE` (`$E9`–`$EC`),
`INPUT$`/`PUT$` (`$ED`/`$EE`) e `FORMAT` (`$EF`) — somadas aos 96
tokens originais inalterados: programas antigos tokenizam
idênticos, o formato de fita não muda, e as 16 são reservadas (nome
de variável não pode começar com nenhuma). Mesmos tokens, sintaxe e
semântica nas três, com limitações só de hardware: sem o hardware
de armazenamento ou de E/S, a instrução é reconhecida e falha pela
limitação, não como erro de sintaxe. `COLUMN 80/32` não tem token
próprio: o `COLUMN` já era token original, os parâmetros é que são
novos. O que muda entre A, B e C é onde a implementação mora (na A,
payloads de fita para a RAM; na B e na C, incorporados nos bancos
da flash). Payloads numerados: 1 = inteiros (ativador `CLEAR2`),
2 = gráficos/texto (ativadores `COLUMN` e `GR6`), 3 = extensão de
arquivos/pendrive; flag em `PEEK(256)`, 2 bits por tipo (na B =
57, tudo residente). Na T, sem payload, só algumas instruções novas
residentes (gráficos `GR6`/`COLOR2`/`HGR2`/`CIRCLE` e vetores
gráficos; expandidas residentes; sem inteiros, sem
`COLUMN`/`PRINT` gráfico/`INPUT$`/`PUT$` e sem o grupo de
armazenamento/PL48, reconhecidos e falhando por limitação).

| Recurso | Sintaxe / comportamento | Onde mora | ROMs |
|---|---|---|---|
| GR6 | CG6 128×192, 4 cores, porta `$98`/`$9A` | `gr_tramp` `$F626`, `gr_port` `$F63E`, `coord_tramp` `$F658` | A/B |
| COLOR2=n | Paleta 2 (CSS=1); COLOR= paleta 1. Troca na hora, sem redesenhar | `color_tramp` `$F682`; paleta em `$0353` | A/B |
| HGR2 | RG6 256×192 preto/verde (porta `$9D`) | `hgr_tramp` `$F6B6` | A/B |
| CIRCLE (x,y,r) | Ponto médio, r 0–127, recorte por ponto, plot direto na VRAM | `circle_check` `$F6D1`, `circle_do` `$F6FE`, `plotcg` `$F834`, `plotrg` `$F841` | A/B |
| BEEP / NOBEEP | Tokens `$E1`/`$E2`: liga/desliga só o bip de tecla; flag `$00F4`, `PEEK(244)` 1 = ligado (nasce ligado no boot frio, warm preserva); `CHR$(7)` independente da flag | Parser no residente (A) / banco 1 (B) | A/B |
| CLEAR2 [strings[,himem]] | Ativa inteiros exatos `AB%` (−32768..32767) e `AB!` (−2³¹..2³¹−1), coexistindo com `AB`/`AB$`; limpa variáveis/strings/DATA/CONT e quadros, preserva programa. Na A o payload (bloco de fita `INT32`, 1.908 B em `$3800–$3F73`) limita o himem a `$3800`; na B executa do banco 3, sem baixar o himem | `clear2_check` `$F8AF`, `parse_args` `$FCB5`, vetores V0–V29 em RAM `$0070–$00C9` | A/B |
| COLUMN 80 / COLUMN 32 | 80 = texto mono 64×32 sobre o HGR; GR/GR6 + COLUMN 32 = texto colorido 32 colunas; transição direta entre eles; TEXT sai. Na A o payload `TXPRN` (1.430 B em `$326A–$37FF`) vem de fita; na B executa do banco 2 | Residente carregador (A) / banco 2 (B); gancho no PUTCHAR | A/B |
| TSAVE | Token `$E7`: `TSAVE "NOME",endereço,tamanho` grava bloco de máquina (na A, em fita, no formato que o `TLOAD` lê; na B/C, no pendrive) | Residente (A) / bootstrap do armazenamento no banco 1 (B) | A/B/C |
| INPUT$ / PUT$ | Tokens `$ED`/`$EE`: `INPUT$(X,Y,M,N)` lê e `PUT$(W$,X,Y,M,N)` escreve área da tela em coordenadas de byte (coluna 0–31, linha 0–191, teto 255 B; área maior dá erro de função inválida, também no `PUT$`; `PUT$` aceita expressão string completa). Só após ativar o payload gráfico/texto (tipo 2) pelo `COLUMN` ou pelo `GR6`; antes, erro de função inválida (`GR`/`HGR`/`HGR2` não ativam) | Payload de texto (A, fita) / banco 2 (B) / flash residente (C) | A/B/C |
| FORMAT | Token `$EF`: `FORMAT`/`FORMAT "ROTULO"`/`FORMAT A$` formata o pendrive de verdade, por setor bruto, FAT12/16/32 até 32 GiB (acima, partição FAT32 de 32 GiB menos 1 MiB); confirmação S/N, códigos em `PEEK(240)`/`PEEK(241)` sem parar o BASIC | Banco 2 (B) / flash residente (C); na A, reconhecido e falhando por limitação de hardware | A/B/C |
| INKEY$ | Token `$E8`: função de string sem parênteses/sem argumento; `""` sem tecla, 1 caractere com tecla, sem bloquear — equivalente a `A$="":IF PEEK(285) THEN A$=CHR$(PEEK(283))` (semântica completa na seção 5) | Gancho no primário `$E375`; A: rotina em `$CC98`; B: stub de gate `$F638` (banco 0) → `prim_body`/`inkey` `$D171`/`$D187` (banco 1) | A/B |
| Vetores avulsos | 6 vetores `JP` de 3 B nos mesmos endereços na A e na B: `PLOT_POINT` `$CCB7`→`$D3DA`, `LINE_DRAW` `$D48F`→`$D233`, `GFX_CLEAR` `$D4D9`→`$D4DC`, `VRAM_SHOW` `$DB39`→`$C886`, `VRAM_HIDE` `$F8A4`→`$C879`, `PRINT_INT` `$FCFD`→`$EE8B` sem sinal (conveções na seção 2.1). Programa que os usa não roda na original | Folgas de fragmentos residentes/caudas mortas do banco 0 na B | A/B |
| Vetores V0–V29 | 30 vetores `JP destino` em RAM `$0070+3n`: no boot apontam para o comportamento original; o CLEAR2 copia a tabela dos inteiros por cima. Cobrem sufixo/criação de variável, LET/INPUT/READ/NEXT, DIM/arrays, GC, avaliação, operadores `+ - * / ^ AND OR` e relacionais, PRINT/STR$, parse de número, funções, erro e concatenação | Inicializados por `resident_init` `$FF9F` (A) a partir da tabela `$FFC3` | A/B |
| Trampolins de correção | `key_check` `$F563`, `pause_wait` `$F5BC`, `slow_tramp` `$F5EC`, `del_tramp` `$F5F2`, `scroll_tramp` `$F614`, `prn_timeout` `$F913`, `beep_new` `$F930`, `scan_cfg` `$F9B5`, `irq_entry` `$F9BE`, `sound_new` `$FBE4`, `cold_init` `$FD00`, `warm_exit` `$FD29`, `str_len` `$FF53`, `width_chk` `$FF89` | Padding `$F563–$FF9E` | A/B |

Semântica dos inteiros: atribuição trunca em direção a zero, fora da faixa
→ `?SE` sem gravar, tipo errado → `?TI`; `+`, `-` e comparações exatos em
32 bits (estouro → `?SE`); `*`, `/`, `^`, AND/OR/NOT e funções promovem
para float. Antes de ativar, `AB%`/`AB!` dão `?SN`, como na original.
`POKE` nos vetores `$0070–$00CB` quebra os inteiros.

Divergências de comportamento da A/B frente à original, relevantes para
quem chama rotinas (25 correções, por área):

- **Teclado/BASIC:** sem congelar com tecla segurada; `$011D/$011E`
  (285/286) sinalizam tecla pressionada/tratada em modo BASIC (em modo de
  jogo continuam KEY2/KEY3); CTRL-C quebra e CTRL-S pausa antes do
  próximo comando, sem esperar soltar e sem entregar `CHR$(3)`/
  `CHR$(19)` ao programa (a tecla que retoma da pausa também não é
  entregue); em `FAST` a checagem é rareada 1 em 8 e o espaço não tem efeito,
em `SLOW` a checagem é a cada comando e o espaço provoca a pausa
breve (`PEEK(864)` FAST=0/SLOW=1, nas quatro ROMs; `INKEY$` fresco
e LM/vetores de teclado lendo direto, sem rareamento); bip 1× por
tecla nova. Erros: nas B/C o nome por extenso em português
(`?NOME ERRO EM n`), nas A/T o código de duas letras — códigos
internos iguais. `PRINT`/`HOME` na grade legível em modo gráfico
após ativar o texto por `COLUMN`/`GR6` (residente nas B/C), `HOME`
limpa e permanece em gráfico, `PRINT` vazio imprime a linha em
branco. A
  função `INKEY$` (token `$E8`) lê esse estado sem bloquear:
  equivalente exato de `A$="":IF PEEK(285) THEN A$=CHR$(PEEK(283))`,
  que seguem existindo como base da função (seção 5). O hook `JOB` do
  Ensjo é incompatível com a A/B e deve ser removido.
- **Texto:** VTAB posiciona pela largura real (32/80, coluna preservada);
  `CHR$(12)` avança o cursor; `CHR$(127)` DEL apaga à esquerda e recua;
  `ESC =` na linha certa (codificações crua e +32); scroll limpa a última
  linha.
- **Gráficos:** diagonal 45° até x = 255 termina; SLOW grava `$0360` = 1;
  WIDTH valida 1..largura da tela (fora → `?PI`).
- **Cassete:** validação de cabeçalho/destino sem escrever na memória em
  caso de rejeição; timeout de borda ~3,9 s/fase; SAVE/LOAD retornam com
  EI (inclusive antes do salto para `$0200`).
- **Som/AY:** estado de interrupção do chamador preservado; IRQ restaura a
  direção das portas do AY; varredura configura a direção a partir da
  sombra `$0150`; bip salva/restaura regs 4/7/10/13 e a sombra; SOUND não
  trava sem IRQ.
- **Núcleo:** expoente saturado (`1E256` → `?SE`, `1E-999` → 0); literal
  de string > 255 → `?FC`; INPUT inválido imprime `?REENTRE DADOS` e
  reexecuta.
- **Modo de jogo:** shape só em `$8000–$97FF` com teto de pares; placar
  limitado a 99; dígito só com destino válido; record só com ponteiro
  válido. Chamar direto o antigo JSTICK (`$CC2C`) ou helpers mortos
  (`$CF41–$CF75`, `$DB30`, `$EA18`) encontra o residente — quebra.
- **Init/reset:** boot frio zera `$0100–$01FF`; warm EXIT preserva o
  programa e restaura estado. **Impressora:** timeout ~1,4 s com carry.

## 9. Recursos da MC-1000B (PL48) e da MC-1000C (PEN1000)

Na B, a flash SST39SF040 de 512 KiB guarda 32 bancos de 16 KiB na
janela `$C000–$FFFF`, trocados pela porta `$0A` (latch de 5 bits,
D4–D0 = banco 0–31, D7–D5 ignorados, só escrita, reset no banco
0; `CURBANK` em `$003B` guarda o banco corrente). O bloco comum
`$FF9F–$FFFF` (gate de troca + stubs, 95 de 97 bytes) é idêntico
nos bancos: escrever em `$0A` fora do gate troca o banco debaixo de
retornos empilhados, e registradores alternativos não sobrevivem a
uma travessia ou operação de pendrive. Banco 0: ROM principal com
DEBUG integral, ganchos/stubs residentes, 6 vetores avulsos e stub
`B_EXT` `$C14E`. Banco 1: E/S Centronics/RS-232/PS/2, tokens novos
e parse de `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`/LIST string,
`exit_hook`, despachante `B_EXT`, `gate_any` `$E000`, tabela de
nomes de erro e bootstrap do armazenamento (livres 9.326 B). Banco
2: driver de pendrive/CH376S (com `FRE(1)`–`FRE(5)`,
`KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real, LIST com filtro,
`EXIT [N]` e faixa de arquivos do `B_EXT`) + texto
COLUMN/`INPUT$`/`PUT$`, executando da ROM (livres 1.640 B). Banco
3: inteiros `CLEAR2` + inteiros de 32 bits do `B_EXT` (livres
12.770 B). Bancos 4–31: reserva segura (cabeçalho, padrão DI/NOP,
retorno seguro e bloco comum; selecionar por engano retorna ao
banco 0 sem travar). Nenhuma rotina incorporada mora em RAM;
`$A000–$BFFF` fica livre para o programa. `FRE(0)` sem programa:
47.382 no boot, 47.370 com `CLEAR2`. `PEEK(256)` = 57 (payloads
1/2/3 residentes).

Na C (PEN1000), a mesma flash de 512 KiB/32 bancos fica na placa
externa suprimindo a ROM interna, com tudo residente e o pendrive
só para arquivos; as funções da B valem dentro do limite do
hardware da PEN1000 (sem SRAM/RS-232/Centronics/PS/2: o grupo PL48
— `PR#5`/`PR#6`, `INP`/`OUT`/`WAIT -1`/`-2`, Centronics — é
reconhecido com `?RECURSO INDISPONIVEL ERRO`). Erros nas B/C por
extenso em português. Endereços internos da C além dos citados não
constam das fontes deste documento.

| Recurso | Comportamento | ROMs |
|---|---|---|
| Pendrive (CH376S) | Portas `$08` dados / `$09` comando-status, polling com timeout (sem pendrive/chip não trava, registra erro). Nome 8.3, pendrive FAT12/16/32 até 32 GiB pelo `FORMAT` real (token `$EF`); acima de 32 GiB, partição FAT32 de 32 GiB menos 1 MiB. Erro de pendrive **não para o BASIC**: atualiza `PEEK(240)`/`PEEK(241)` e o contador de bytes, e pula o resto da linha; `?SINTAXE ERRO`/`?PARAMETRO INVALIDO ERRO`/`?TIPO INCOMPATIVEL ERRO` continuam parando | B/C |
| PR#3 / PR#4 / PR#5 / PR#6 | Dois arquivos sequenciais independentes (`$0128` = 3/4; 0 tela, 1 impressora, 2 ambos), a serial RS-232 como dispositivo (`$0128` = 5, só B/PL48) e a comunicação PS/2 (`$0128` = 6, só B/PL48 e sem teclado detectado; com teclado, ele funciona como o teclado do MC-1000 e o `PR#6` dá `?RECURSO INDISPONIVEL ERRO`). PR# sozinho não abre: o nome vai no `SAVE "NOME"` (cria/trunca) ou `LOAD "NOME"` (leitura). PRINT/LIST numéricos vão para o arquivo/serial; prompt/erros/eco ficam na tela. Trocar de PR# não fecha arquivo | B/C |
| EXIT [N] | Sem parâmetro fecha os dois arquivos qualquer canal (sob `PR#3`/`PR#4`/`PR#5` volta ao `PR#0` e continua; sob `PR#0`/`PR#1`/`PR#2` warm completo preservando o programa); `EXIT 0` fecha os dois e continua sem warm (sob `PR#5` a serial continua); `EXIT 3`/`EXIT 4` fecha só o slot e continua. `N` expressão sem parênteses com truncamento; fora de 0/3/4 `?PI`, string `?TI`, `EXIT(N)`/lixo `?SN`; slot vazio código 3; erro de fechamento código 7 sem parar, tentando o segundo | B/C |
| FRE(1)–FRE(5) | `FRE(1)` arquivos no diretório corrente (grava contagem saturada em `PEEK(240)`, devolve exata); `FRE(2)` abertos `PR#3`/`PR#4` (0–2); `FRE(3)` bytes livres (exato no contador de bytes, float arredonda acima de 16.777.216); `FRE(4)` arquivos em todo o pendrive recursivo (caminho ≤255, ≤255 subdiretórios/diretório, acima -1 código 8); `FRE(5)` última consulta do LIST string (só lê `PEEK(240)`). Sem pendrive, 1/3/4 devolvem -1 com código sem parar; 2/5 não acessam o pendrive. Preserva abertos/cwd/PR# | B/C |
| LIST string | `LIST ""`/`"*"`/`"*.*"` tudo do diretório corrente; filtro `*`/`?` por componente 8.3 sem caixa (`"*.BAS"`, `"PROG?.TXT"`, `"JOGO*"`; sem ponto qualquer extensão, `"PROG."` só sem extensão); nome exato sem curinga = consulta silenciosa sem imprimir em nenhuma saída qualquer PR#. Literal ou expressão; padrão inválido literal `?SN`, em expressão registra código. Preserva abertos/cwd/PR#; contadores abaixo | B/C |
| KILL/RENAME/COPY/MOVE | Tokens `$E9`–`$EC` (16 palavras novas `$E0`–`$EF` nas A/B/C). `KILL "ARQ.TXT"`, `KILL "/JOGOS"` (diretório vazio), `RENAME "VELHO.TXT","NOVO.TXT"`, `COPY`/`MOVE` inclusive `"/JOGOS/ARQ.TXT"` nos dois sentidos; literal ou expressão; `/DIR/` um nível; destino existente nunca sobrescrito (5); KILL/RENAME recusam aberto (6); COPY/MOVE exigem `FRE(2)=0`; sem curinga; cwd/PR# preservados; erro sem parar, códigos 0/1/2/5/6/7/8; falha no meio apaga destino parcial, origem do MOVE preservada. `FORMAT` (token `$EF`) formata de verdade: confirmação S/N, cancelar/arquivo aberto código 6, sem mídia código 1, FAT pelo tamanho até 32 GiB | B/C |
| INPUT de arquivo | Com PR#3/4 e arquivo de leitura: campos numéricos/string (inclusive `AB%`/`AB!`), separadores vírgula/CR/LF, campo vazio = 0/`""`; EOF/inválido → 0/`""` com código 4, sem parar | B/C |
| INPUT A$,n | Lê n bytes crus do PR# ativo (byte zero conta em LEN); n com variável entre parênteses; n > 255 lê 255; n < 0 → código 6 sem consumir; EOF parcial devolve o que veio, código 4 | B/C |
| Comandos de arquivo | Sem PR#3/4/5, aspas/expressão = pendrive e nome nu = fita legada: `SAVE/LOAD "NOME.BAS"` (nome também por expressão string), `SAVE*/LOAD* AB,"ARQ"`, `TLOAD "JOGO"`, `TSAVE "NOME",end,tam`, `SAVE "/PASTA"` cria, `LOAD "/PASTA"` entra, `LOAD ".."` sobe. Operação não sequencial (programa/matriz/TSAVE/TLOAD/diretório) fecha os dois arquivos antes; LIST string, `FRE(1)`/`FRE(3)`/`FRE(4)`, KILL/RENAME e CLEAR2/COLUMN preservam os abertos. Nomes 8.3 maiúsculos, caminho até 34 caracteres, um nível por vez. Formato de bloco = cabeçalho de 4 bytes (início/fim) + dados | B/C |
| Contadores | `PEEK(240)` contador único de arquivos (LIST grava casados saturando 255, `FRE(1)` reconta e grava, `FRE(5)` lê; demais operações gravam 1/0); `PEEK(241)` código (0 ok, 2 nome exato não encontrado, 1 sem pendrive, demais abaixo); contador de bytes de 32 bits compartilhado LIST/`FRE(3)`/COPY/MOVE/leitura: baixos `PEEK(242)`/`PEEK(243)`, altos `PEEK(469)`/`PEEK(470)`, fórmula `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))` | B/C |
| B_EXT | Despachante único em `$C14E` (stub de gate de 6 B, assinatura `CD A5 FF ED D1 C9`; detecção segura conferindo `CD A5 FF`, `C9` final e DW em `$D000`–`$F1BC`, distinguindo B de A/original). `CALL $C14E` com A = função, só com banco 0 paginado; retorno A = status no padrão de arquivo, nunca para o BASIC. `$00` info/versão 1.1/capacidades `$1F` (bit0 pendrive, 4 `FORMAT` real); `$10`–`$20` pendrive (abrir leitura/escrita, ler/gravar bloco, fechar slot/dois, seek, posição/tamanho, enumerar primeiro/próximo registro FAT de 32 B, apagar, mkdir, cd, bytes livres, contagem cwd/recursiva, slots); `$21` KILL, `$22` RENAME, `$23` COPY, `$24` MOVE, `$25` consulta LIST sem imprimir (A = status, C = quantidade saturada, grava contadores), `$26`/`$27` reservados (retornam 6); `$28` E/S por registradores = mailbox; `$30`–`$34` texto COLUMN 80/32/desligar/cursor ler/posicionar; `$40`–`$46` inteiros 32 bits somar/subtrair/multiplicar/dividir/resto/comparar/negar (little-endian por ponteiros, overflow em carry, divisão por zero status 6). Slot 1/2 = PR#3/PR#4 com estado compartilhado (conta em `FRE(2)`, fecha no `EXIT`, cwd comum); nome 8.3 validado, buffer não escreve em ROM. Destruídos por faixa: pendrive `AF/BC/DE/HL/IX`, texto `AF/BC/DE/HL`, inteiros `AF/AF'/BC/DE/HL/IX`, E/S `A/C/D/F`; `IY` preservado | Só B |

Códigos de erro de pendrive (`PEEK(241)`): 0 ok, 1 sem pendrive/chip, 2 não
encontrado (inclusive nome exato do LIST), 3 sem arquivo/modo errado
(inclusive slot vazio no `EXIT 3`/`EXIT 4`), 4 EOF/campo inválido,
5 já existe/destino existe, 6 arquivo/tamanho/cabeçalho inválido,
n < 0, aberto/em uso ou padrão inválido em expressão, 7 erro
genérico/timeout/fechamento, 8 diretório/caminho inválido, diretório
não vazio, RENAME entre diretórios ou limite do `FRE(4)`.

## 10. Variáveis do sistema em RAM

Nome, endereço (hexadecimal e decimal para PEEK/POKE), tamanho, descrição e
valores relevantes. Ponteiros de 16 bits são little-endian (byte baixo no
endereço menor). "Orig/A/B" indica em quais ROMs a variável tem esse
significado; variáveis novas da A/B nascem zeradas e não são referenciadas
pela ROM original.

### 10.1 Página zero (`$0000–$00FF`)

| Nome | End. | Dec. | Tam. | Descrição / valores | ROMs |
|---|---|---:|---:|---|---|
| — | `$0002` | 2 | 1 | Recebe 0 quando o último canal de música desliga (resíduo) | Orig/A/B |
| Modo de texto | `$000F` | 15 | 1 | 0 = 32 colunas, ≠0 = 80 colunas | Orig/A/B |
| RST30_VEC | `$0030` | 48 | 3 | Vetor do `RST $30`: o DEBUG instala `JP $F4F2` (breakpoint); fora dele, RAM livre | Orig/A/B |
| IRQ_VEC | `$0038` | 56 | 3 | Vetor IM1: o reset instala `JP $C55F` (IRQ de música). Não há NMI (`$0066` é RAM) | Orig/A/B |
| VEC_0–VEC_29 | `$0070–$00C9` | 112–201 | 90 | 30 vetores `JP destino` dos inteiros; no boot, comportamento original | A/B |
| INT_FLAG | `$00CA` | 202 | 1 | 1 = inteiros ativos, 0 = inativos | A/B |
| CLEAR2_RET | `$00CB–$00CC` | 203 | 2 | Retorno do despachante salvo durante o CLEAR2 | A/B |
| Resultado/contador de arquivos do pendrive | `$00F0` | 240 | 1 | `PEEK(240)`: 1 sucesso, 0 falha; contador único de arquivos — LIST string grava casados (saturando 255; nome exato 1/0), `FRE(1)` reconta e grava, `FRE(5)` só lê; bytes lidos no INPUT A$,n. Na A nasce 0, reservado | B (reservado na A) |
| Erro de pendrive | `$00F1` | 241 | 1 | `PEEK(241)`: código de erro de pendrive 0–8 (seção 9) | B (reservado na A) |
| Contador de bytes pendrive (baixo) | `$00F2–$00F3` | 242 | 2 | `PEEK(242/243)`: 16 bits baixos do contador de bytes de 32 bits compartilhado (leitura, soma/tamanho do LIST, bytes livres do `FRE(3)`, tamanho de COPY/MOVE) | B (reservado na A) |
| BEEP_FLAG | `$00F4` | 244 | 1 | Bip de tecla: 1 = ligado (nasce assim no boot frio), 0 = desligado; warm preserva. Mesmo endereço e sentido na A e na B | A/B |
| PORT80_SHADOW | `$00F5` | 245 | 1 | Sombra da porta `$80` (modo de vídeo/CSS/banco da VRAM) | Orig/A/B |
| COLOR_CUR | `$00F6` | 246 | 1 | Cor de desenho atual, 0–3 | Orig/A/B |
| CURSOR_SHOW_VEC | `$00F7–$00F8` | 247 | 2 | Vetor "mostra cursor" (`$CB1D` 32 col., `$CB3F` 80 col.) | Orig/A/B |
| CURSOR_HIDE_VEC | `$00F9–$00FA` | 249 | 2 | Vetor "esconde cursor" (`$CB2D` 32 col., `$CB3F` 80 col.) | Orig/A/B |
| CAS_START | `$00FB–$00FC` | 251 | 2 | Cassete: endereço inicial do bloco (SAVE e destino forçado na carga) | Orig/A/B |
| CAS_END | `$00FD–$00FE` | 253 | 2 | Cassete: endereço final (exclusivo) do bloco | Orig/A/B |
| CAS_THRESHOLD | `$00FF` | 255 | 1 | Cassete: limiar de largura de pulso calibrado pela fita | Orig/A/B |

Livre: `$0040–$006F` e `$00CD–$00EF` na A (na B, trechos guardam estado do
pendrive e trampolins do gate — não usar).

### 10.2 Página do modo de jogo (`$0100–$01FF`)

| Nome | End. | Dec. | Tam. | Descrição / valores | ROMs |
|---|---|---:|---:|---|---|
| Flag de payloads | `$0100` | 256 | 1 | Payloads numerados, 2 bits por tipo (1 inteiros, 2 gráficos/texto, 3 arquivos/pendrive); na B = 57, tudo residente | A/B/C |
| GFXACT | `$0101` | 257 | 1 | Flag do tipo 2 ativado por `COLUMN`/`GR6` (0/1) | A/B/C |
| RAMMODE | `$0064` | 100 | 1 | RAM detectada em `PEEK(100)`: 16/32/48 (teto 48) | A/B/C/T |
| MUSIC_FLAG | `$0103` | 259 | 1 | Música ligada (infraestrutura de jogo) | Orig/A/B |
| PLAY_FLAG | `$0104` | 260 | 1 | Reprodução de música/placar; valor exibido pela SCORE_SCREEN | Orig/A/B |
| MODE_FLAG | `$0106` | 262 | 1 | **Flag de modo: `$FF` = BASIC, `$00` = jogo, `$01` = transitório de carga** | Orig/A/B |
| RANDOM | `$0107–$0108` | 263 | 2 | Contador pseudoaleatório, somado de `$B2E7` a cada varredura de teclado | Orig/A/B |
| RECORD_PTR | `$0109–$010A` | 265 | 2 | Ponteiro da área de recordes | Orig/A/B |
| RECORD_AREA | `$010B–$011A` | 267 | 16 | Recordes: 8 pares de bytes (placares A/B), passo 2 | Orig/A/B |
| DLNG | `$0113–$0114` | 275 | 2 | Largura da linha de texto (32 ou 80) | Orig/A/B |
| — | `$0115/$0116` | 277/278 | 1+1 | Linha/coluna recebidas pela sequência `ESC =` | Orig/A/B |
| KEY0 | `$011B` | 283 | 1 | Código da última tecla varrida (`PEEK(283)`); na A/B é, com 285, a base do `INKEY$`; em modo de jogo, KEY0–KEY3 = até 4 teclas simultâneas | Orig/A/B |
| KEY0_COPY | `$011C` | 284 | 1 | Cópia do código feita por KEY_POLL | Orig/A/B |
| KEY_PRESSED / KEY2 | `$011D` | 285 | 1 | Em modo BASIC (A/B): `$FF` = tecla pressionada na última checagem, `$00` = nenhuma; com `KEY0`, é a base do `INKEY$`. Em modo de jogo é KEY2, intocado | A/B (jogo: orig.) |
| KEY_HANDLED / KEY3 | `$011E` | 286 | 1 | Em modo BASIC (A/B): código da tecla já tratada (borda p/ bip e CTRL-C/S). Em modo de jogo é KEY3 | A/B (jogo: orig.) |
| JOB | `$0120–$0122` | 288 | 3 | Hook chamado a cada varredura de teclado (padrão RET) | Orig/A/B |
| SCORE_A / SCORE_B | `$0123/$0124` | 291/292 | 1+1 | Placares gravados nos recordes por RECORD_ADD | Orig/A/B |
| COLLISION | `$0125` | 293 | 1 | 1 = colisão detectada por SHAPE_COLL | Orig/A/B |
| Destino PR# | `$0128` | 296 | 1 | 0 tela, 1 impressora, 2 tela+impressora; nas B/C também 3 = arquivo do pendrive 1, 4 = arquivo do pendrive 2; na B, 5 = serial RS-232, 6 = comunicação PS/2 sem teclado | Orig/A/B/C (+B) |
| Contador de bytes pendrive (alto) | `$01D5–$01D6` | 469 | 2 | `PEEK(469/470)`: 16 bits altos do contador de bytes; total = `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))`. Nascem 0 no boot das ROMs A e B; sem colidir com bip 244 nem sombra de vídeo 245/246 | B (zerado na A) |
| COL80_FLAG | `$012D` | 301 | 1 | Bit 1 = cartão de 80 colunas presente; bits 0/6/7 = estado da sequência ESC do PUTCHAR | Orig/A/B |
| KEYSW | `$012E` | 302 | 1 | Tecla detectada e ainda não liberada (KEY/KEY_POLL) | Orig/A/B |
| — | `$012F` | 303 | 1 | Contador de piscamento do cursor | Orig/A/B |
| JOBM | `$0130–$0132` | 304 | 3 | Hook do cursor a cada varredura (padrão `JP $C0E9`; `POKE 304,201` estável, `POKE 304,195` piscante) | Orig/A/B |
| — | `$0133` | 307 | 1 | Temporizador do piscamento | Orig/A/B |
| VOICE1/2/3_STATE | `$0139/$0142/$014B` | 313/322/331 | 9 cada | Estado das 3 vozes de música | Orig/A/B |
| AY_REG7_SHADOW | `$0150` | 336 | 1 | Sombra do registrador 7 do AY (mixer + direção das portas de E/S) | Orig/A/B |
| RECORD_COUNT | `$0157` | 343 | 1 | Número exibido na tela de recordes | Orig/A/B |
| CAS_PAGE | `$0158` | 344 | 1 | Página/modo durante a carga de fita (listras) | Orig/A/B |
| LINE_START | `$0159–$015A` | 345 | 2 | Início da linha atual na VRAM de texto | Orig/A/B |
| CURSOR_POS | `$015B–$015C` | 347 | 2 | Posição do cursor na VRAM de texto | Orig/A/B |
| LCNT | `$015D` | 349 | 1 | Coluna atual do cursor | Orig/A/B |
| SNAM | `$0163–$0164` | 355 | 2 | Início da VRAM de texto (`$8000` ou `$2000`) | Orig/A/B |
| SCREEN_END | `$0165–$0166` | 357 | 2 | Fim da VRAM de texto (exclusivo) | Orig/A/B |
| VOICE1/2/3_PTR | `$016D/$0173/$0179` | 365/371/377 | 2 cada | Ponteiros dos streams de música | Orig/A/B |
| VOICE_BUSY | `$0172/$0178/$017E` | 370/376/382 | 1 cada | Duração restante da nota por canal (0 = livre; é o que o SOUND espera) | Orig/A/B |
| FILNAM_TLOAD | `$017F–$018C` | 383 | 14 | Nome do bloco lido no TLOAD | Orig/A/B |
| FILNAM | `$018D–$019A` | 397 | 14 | Nome esperado/gravado no LOAD/SAVE (comparado em 5 caracteres) | Orig/A/B |
| Tabela de tópicos | `$01FD+3n` | 509+ | 3 cada | Saltos `JP` por tópico do modo de jogo | Orig/A/B |

A inicialização fria da A/B zera `$0100–$01FF` inteiro; na ROM original
placar, recordes, KEY0 e RANDOM nasciam com lixo de RAM. Na B,
`$019B–$01FA` guarda estado do pendrive (texto/nome/caminho/arquivo) e
`$0280–$02FF` os buffers de trabalho — não usar.

### 10.3 Área do BASIC (`$0300–$03D4`)

O bloco `$D792–$D7DF` é copiado para `$0300` na entrada do BASIC.

| Nome | End. | Dec. | Tam. | Descrição / valores | ROMs |
|---|---|---:|---:|---|---|
| — | `$0300–$0302` | 768 | 3 | `JP $CF2D` (BASIC pronto) | Orig/A/B |
| Vetor USR | `$0303–$0305` | 771 | 3 | Padrão `JP $DEF6` (erro `?PI`); o usuário aponta para sua rotina | Orig/A/B |
| Trampolim OUT | `$0306–$0308` | 774 | 3 | Byte da porta remendado em `$0307` a cada uso | Orig/A/B |
| Divisão em RAM | `$0309–$0316` | 777 | 14 | Sub-rotina de divisão usada pela matemática (rascunho em `$030A/$030E/$0312/$0315`) | Orig/A/B |
| Estado do RND | `$0317–$033D` | 791 | 39 | Semente/estado do RND e constantes | Orig/A/B |
| Trampolim INP | `$033E–$0340` | 830 | 3 | Porta remendada em `$033F` | Orig/A/B |
| WIDTH_CUR | `$0342` | 834 | 1 | Largura de linha do PRINT (padrão 32) | Orig/A/B |
| Suprime saída | `$0344` | 836 | 1 | ≠0 suprime a saída do CHAR_OUT | Orig/A/B |
| STACK_TOP | `$0345–$0346` | 837 | 2 | Topo da pilha / base do espaço de strings | Orig/A/B |
| CUR_LINE | `$0347–$0348` | 839 | 2 | Linha em execução (0 = modo direto) | Orig/A/B |
| TXTTAB | `$0349–$034A` | 841 | 2 | Início do programa tokenizado (`$03D5`) | Orig/A/B |
| — | `$0351` | 849 | 1 | Comprimento máximo da linha no editor | Orig/A/B |
| INVERSE_FLAG | `$0352` | 850 | 1 | Vídeo inverso ligado/desligado | Orig/A/B |
| PALETTE | `$0353` | 851 | 1 | 0 = paleta 1 (CSS=0), 1 = paleta 2 (CSS=1) | A/B |
| Modo de plotagem | `$0354` | 852 | 1 | 1 = desenha (PLOT/DRAW/CIRCLE), 0 = apaga (UNPLOT/UNDRAW) | Orig/A/B |
| SP do DEBUG | `$0355–$0356` | 853 | 2 | SP salvo pelo monitor DEBUG | Orig/A/B |
| TRO_FLAG | `$0357` | 855 | 1 | Trace de linha (TRO) | Orig/A/B |
| GFX_MODE | `$0358` | 856 | 1 | 0 = TEXT, 1 = GR, 2 = HGR/HGR2, 3 = GR6 (3 só A/B) | Orig/A/B |
| Origem do SET | `$0359/$035A` | 857/858 | 1+1 | (y,x) do SET / último ponto plotado | Orig/A/B |
| Linha do AUTO | `$035B–$035C` | 859 | 2 | Linha atual do AUTO | Orig/A/B |
| Flag do AUTO | `$035D` | 861 | 1 | Flag/passo do AUTO | Orig/A/B |
| Fim do LIST | `$035E–$035F` | 862 | 2 | Fim do intervalo do LIST | Orig/A/B |
| SLOW_FLAG | `$0360` | 864 | 1 | 0 = FAST (teclado rareado 1 em 8 em `RUN`, espaço sem efeito), 1 = SLOW (leitura a cada comando, pausa breve do espaço); na orig. o SLOW não gravava | Orig/A/B/C/T |
| Trabalho inteiros/CIRCLE | `$0362–$0389` | 866 | 40 | TMP32 `$0362`, ACC64 `$0366`, SIGNB `$036E`, OPID `$036F`, SAVBC `$0370`, SAVHL `$0372`, MUL64 `$0376`, CX/CY/limites do CIRCLE `$037A–$037F`, ponteiro de plot `$0380–$0381` | A/B |
| OVFLIT | `$038B` | 907 | 1 | Literal inteiro estourou 32 bits (vira float) | A/B |
| TYPE | `$038C` | 908 | 1 | Tipo do valor no FAC: 0 float, 1 string, 2 int16, 3 int32 | A/B |
| PRINT_COL | `$038E` | 910 | 1 | Coluna atual do PRINT do BASIC | Orig/A/B |
| ARRAY_FLAG | `$038F` | 911 | 1 | Contexto DIM/subscrito | Orig/A/B |
| STRING_FLAG | `$0390` | 912 | 1 | O valor corrente é string (1) ou numérico (0) | Orig/A/B |
| Flag REM/DATA | `$0391` | 913 | 1 | Tokenizador dentro de REM/DATA | Orig/A/B |
| MEMSIZ | `$0392–$0393` | 914 | 2 | Himem (topo da memória do BASIC) | Orig/A/B |
| Pilha de temporários | `$0394–$0395` | 916 | 2 | Ponteiro da pilha de descritores temporários de string | Orig/A/B |
| Descritor temporário | `$03A2–$03A5` | 930 | 4 | Descritor de string em montagem | Orig/A/B |
| FRETOP | `$03A6–$03A7` | 934 | 2 | Topo do espaço de strings em uso | Orig/A/B |
| — | `$03A8–$03A9` | 936 | 2 | Ponteiro temporário de array | Orig/A/B |
| Contexto de variável | `$03AC` | 940 | 1 | Contexto FOR/DIM | Orig/A/B |
| Flag CONT | `$03AD` | 941 | 1 | Continuação disponível (CONT) | Orig/A/B |
| TEXT_PTR | `$03AF–$03B0` | 943 | 2 | Ponteiro de texto do interpretador | Orig/A/B |
| — | `$03B1–$03B2` | 945 | 2 | Texto após subscrito de array | Orig/A/B |
| VARTAB | `$03B7–$03B8` | 951 | 2 | Início das variáveis simples | Orig/A/B |
| ARYTAB | `$03B9–$03BA` | 953 | 2 | Início dos arrays | Orig/A/B |
| STREND | `$03BB–$03BC` | 955 | 2 | Fim dos arrays / início da área livre | Orig/A/B |
| FAC | `$03BF–$03C2` | 959 | 4 | Acumulador float MBF32; com inteiros ativos e TYPE ≥ 2, guarda o int32 cru little-endian | Orig/A/B |
| Sinal do FAC | `$03C3` | 963 | 1 | Sinal durante operações float | Orig/A/B |
| PRINT_BUF | `$03C4–$03D4` | 964 | 17 | Buffer de conversão número→texto | Orig/A/B |

### 10.4 Formatos em memória (referência rápida)

- **Programa tokenizado** (a partir de TXTTAB): por linha, `[elo: word]
  [número: word][tokens…][$00]`; fim do programa é um elo `$0000`.
  Tokens originais `$80–$DF` (96 palavras em `$D591–$D6EA`); nas
  A/B/C, mais 16 palavras novas `$E0–$EF` (`CIRCLE`, `BEEP`,
  `NOBEEP`, `GR6`, `COLOR2`, `HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`,
  `KILL`, `RENAME`, `COPY`, `MOVE`, `INPUT$`, `PUT$`, `FORMAT`) —
  112 no total.
- **Variável simples**: 6 bytes `[C][B][valor: 4 bytes]`; só os 2 primeiros
  caracteres do nome são significativos. Float: C/B crus. String: C com
  bit 7. `AB%` (A/B): C ^ `$40`, int16 nos 2 primeiros bytes do valor.
  `AB!` (A/B): C e B com bit 7, int32 no valor. São quatro variáveis
  distintas.
- **Array**: `[C][B][tamanho: word][nº de dimensões][dimensão+1: word × n]
  [elementos]`; elemento de 4 bytes (float/string/int32) ou 2 bytes
  (int16, A/B).
- **Descritor de string**: `[comprimento][não usado][endereço lo][hi]`.
- **Quadros na pilha**: FOR empilha 16 bytes com marcador `$81`; GOSUB
  empilha marcador `$8D`, linha e texto de retorno.
- **Bloco de fita**: líder de calibração, nome de até 14 caracteres
  terminado em CR, cabeçalho de 4 bytes (início/fim), dados; cada byte com
  start + 8 bits LSB + paridade ímpar, sem checksum de bloco. Nome de
  programa BASIC: até 5 caracteres.
- **Payload de inteiros da A** (`$3800–$3F73`): tabela de 30 JP, mágico
  `IA` em `$385A`, versão/comprimento/checksum, código; soma16 das
  palavras little-endian igual a zero. **Payload de texto da A**
  (`$326A–$37FF`, himem `$3269`): glifos 4×6 e núcleo de PRINT dos modos
  COLUMN. Na B os dois executam dos bancos da ROM, sem ocupar RAM.

## 11. Portas de E/S (referência)

| Porta | Função | ROMs |
|---|---|---|
| `$04` | Impressora: leitura = busy (bit 0), escrita = strobe | Orig/A/B |
| `$05` | Impressora: dados | Orig/A/B |
| `$08` / `$09` | CH376S (pendrive): dados / comando (escrita) e status (leitura) | B/C |
| `$0A` | Banco da flash da PL48, só escrita (D1D0 = banco 0–3) | B/C |
| `$0B` | PS/2 da PL48: leitura DATA/CLK, escrita puxa a linha | B/C |
| `$0C` / `$0D` | Centronics da PL48: dados/status e controle | B/C |
| `$0E` / `$0F` | UART 16C550 da PL48: índice e registrador selecionado | B/C |
| `$10/$11` | MC6845 do cartão de 80 colunas: registrador/dado | Orig/A/B |
| `$12` | Banco da VRAM de 80 colunas (bit 0) | Orig/A/B |
| `$20` / `$40` / `$60` | AY-3-8910: seleciona registrador / lê dado / escreve dado | Orig/A/B |
| `$80` | MC6847: bit 7 A/G, bits 4–2 modo gráfico (`010` CG3, `110` CG6, `111` RG6), bit 1 CSS (paleta), bit 0 banco VRAM/RAM da janela `$8000–$9FFF` | Orig/A/B |

Registradores do AY: 0/1, 2/3, 4/5 período de tom A/B/C; 6 ruído; 7 mixer
+ direção das portas (bit 6 IOA, bit 7 IOB; 1 = saída); 8/9/10 volume;
11/12 período do envelope; 13 forma do envelope (escrever redispara);
14 porta A (linhas do teclado/joystick, MIC do cassete no bit 7);
15 porta B (colunas, SHIFT/CTRL, EAR do cassete no bit 7). O latch de
seleção é só de escrita: sequências AY próprias precisam de DI para serem
atômicas frente ao tick da IRQ, que termina com o registrador 7
selecionado. Joystick é tecla: o 1 equivale a I/Q/Y/1/9 (cima/baixo/
esquerda/direita/botão), o 2 a H/P/X/0/@.
