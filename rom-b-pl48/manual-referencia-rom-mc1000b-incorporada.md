# Manual de referência da ROM MC-1000B incorporada

## PL48 + pendrive via CH376S, ROM de 512 KiB/32 bancos na flash SST39SF040 — arquitetura, API e fonte do núcleo em assembly Z80

Preparado por Marcelo Coelho Silva.

Manual para programador em linguagem de máquina. Descreve a ROM
**MC-1000B incorporada**, que só existe com a expansão **PL48**
encaixada (48 KiB de RAM sempre presentes + controlador CH376S nas
portas `$08`/`$09`): as 25 correções de lógica da ROM original do
CCE MC-1000, os modos gráficos `GR6`/`COLOR=n`/`COLOR2=n`/`HGR`/
`HGR2`, o comando `CIRCLE`, o banner `MC-1000B CCE COLOR COMPUTER`,
os inteiros exatos `AB%` (16 bits) e `AB!` (32 bits) ativados pelo
`CLEAR2`, os modos de texto mono 64×32 por `COLUMN 80` e colorido de
32 colunas por `GR`/`GR6` + `COLUMN 32` (capítulo 10A), as funções
de tela `INPUT$`/`PUT$`, o pendrive com `FORMAT` real (capítulo
10B) e o teclado PS/2 em dois modos com o seletor `PR#6` (capítulo
10C). As ROMs A, B e C têm as mesmas instruções BASIC (mesmos
tokens, sintaxe e semântica), com limitações só em função do
hardware de cada uma; nesta ROM, com a PL48, todas já estão
disponíveis nas páginas da flash. Todos os comandos BASIC originais estão presentes, e o
vetor `USR` (`$0303`) fica livre para a rotina do usuário.

A ROM ocupa a flash SST39SF040 inteira: 512 KiB, 32 bancos de
16 KiB na janela `$C000–$FFFF`, trocados por software pela porta de
E/S `$0A` (latch de 5 bits, D4–D0 = banco 0–31, D7–D5 ignorados,
reset no banco 0) através do **bloco comum `$FF9F–$FFFF` (97 bytes,
95 usados: gate + IRQ), duplicado byte a byte idêntico nos bancos**:

- **banco 0** — ROM principal, com o monitor `DEBUG` integral, o
  residente, os 6 vetores avulsos de salto e o stub `B_EXT` em
  `$C14E` (bootstrap principal de 934 B, folga 0);
- **banco 1** — E/S Centronics/RS-232/PS/2 + tokens novos e parse +
  `exit_hook` e despachante `B_EXT` (seção tokext em `$D000`,
  incluindo a tabela de nomes de erro ao fim da tokext) + bootstrap
  do armazenamento; livres 9.326 bytes;
- **banco 2** — driver de pendrive/CH376S (com `FRE(1)`–`FRE(5)`,
  `KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real, LIST com filtro,
  `EXIT [N]` e faixa de arquivos do `B_EXT`) + texto
  `COLUMN`/`INPUT$`/`PUT$` (2.300 B); livres 1.640 bytes;
- **banco 3** — inteiros exatos `CLEAR2` + inteiros de 32 bits do
  `B_EXT`; livres 12.770 bytes;
- **bancos 4–31** — reserva segura (cabeçalho, padrão DI/NOP,
  retorno seguro e bloco comum); nenhum conteúdo executável
  vigente.

Driver, texto e inteiros executam no lugar (XIP), sempre
disponíveis: `CLEAR2`/`COLUMN` ativam de imediato, direto da ROM; o
pendrive guarda só arquivos do usuário. `PR#3`/`PR#4` são dois
arquivos sequenciais simultâneos, `INPUT A$,n` lê bytes com
quantidade, nome entre aspas ou expressão string (`SAVE A$`) é
pendrive e nome nu sem aspas continua sendo fita, `KILL`/`RENAME`/
`COPY`/`MOVE` operam arquivos, `FORMAT` formata o pendrive de
verdade (FAT12/16/32 até 32 GiB), o `LIST` string filtra por `*`/`?`
ou consulta nome exato em silêncio, `FRE(1)`–`FRE(5)` contam
arquivos/abertos/bytes livres, `EXIT [N]` fecha os dois arquivos ou
só um slot, e o resultado das operações de pendrive fica em
`PEEK(240)`/`PEEK(241)` e no contador de bytes de 32 bits
`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)`. Payloads numerados
1/2/3 (inteiros, gráficos/texto, arquivos/pendrive) com flag em
`PEEK(256)` — nesta ROM, 57, tudo residente. Erros imprimem o nome
por extenso em português (`?NOME ERRO EM n`); `FAST` lê o teclado
1 vez a cada 8 comandos com o espaço sem efeito e `SLOW` lê a cada
comando com a pausa breve do espaço (`PEEK(864)`). Para linguagem
de máquina, os 6 vetores avulsos (extensão A/B) e o despachante
único `B_EXT` em `$C14E` (só na B).

O Apêndice A traz a **listagem comentada do núcleo comum
`$C000–$FFFF`** (kernel, BASIC, gráficos, `DEBUG` e correções) em
assembly Z80. Os fontes vigentes do residente, do bootstrap, do
driver, do texto e dos inteiros vão no pacote
`pl48-incorporada-fontes.zip` que acompanha este manual.

### Identificação desta ROM

| Arquivo | Conteúdo | Tamanho | CRC32 |
|---|---|---:|---|
| `pl48-rom-b-512k.bin` | imagem completa e única da ROM B (32 bancos de 16 KiB) para a flash SST39SF040 inteira, cristal UART de 11,0592 MHz | 524.288 | `81496283` |
| banco 0 (flash `$00000–$03FFF`) | principal + `DEBUG` + residente + vetores avulsos + stub `B_EXT` + bloco comum | 16.384 | `149438af` |
| banco 1 (flash `$04000–$07FFF`) | E/S + tokens novos/parse + despachante `B_EXT` + bootstrap do armazenamento + bloco comum | 16.384 | `99fbf192` |
| banco 2 (flash `$08000–$0BFFF`) | driver de pendrive + texto `COLUMN`/`INPUT$`/`PUT$` + bloco comum | 16.384 | `304fe815` |
| banco 3 (flash `$0C000–$0FFFF`) | inteiros `CLEAR2`/32 bits + bloco comum | 16.384 | `1a076367` |
| bancos 4–31 (flash `$10000–$7FFFF`) | reserva segura: cabeçalho, padrão DI/NOP, retorno seguro e bloco comum | 16.384 cada | ver capítulo 10B |

SHA-256 da imagem:
`03281748e8e616bb73867ae97c0f9d31550d626b9a860356c5a135222761eb35`.
Gravar a imagem inteira, do início ao fim da flash: o banco `n` fica
no deslocamento `n × 16384`. A ROM original de fábrica, referência das correções, tem
CRC32 `8e78d80d` (metade baixa) e `750c95f0` (metade alta) — os
mesmos que o MAME lista para a máquina. No boot, com a PL48
encaixada, o latch de banco é limpo pelo /RESET e a máquina entra
no banco 0: banner `MC-1000B CCE COLOR COMPUTER` e `47386 BYTES`.
`FRE(0)` sem programa: **47.382** no boot, com `COLUMN` e nas
operações de pendrive; **47.370** com os inteiros ativados pelo
`CLEAR2`. `PEEK(256)` = 57 (payloads 1/2/3 residentes) e
`PEEK(100)` = 16/32/48 (RAM detectada; a sonda devolve no máximo
48).

### Convenções

- Endereços em hexadecimal com `$`. "Destrói" lista registradores cujo valor
  não é preservado; flags são destruídas salvo indicação contrária.
- **[MC-1000B]** marca o que difere da ROM original de fábrica:
  correção, recurso novo ou gancho. Na listagem do Apêndice A, essa
  marca aparece nos comentários na forma `[MC-1000A]`, rótulo técnico
  da listagem para os bytes diferentes do original.
- Contratos de registradores foram conferidos no código; quando um contrato
  é inferência da leitura (não provado por execução), o texto diz isso.
- Nomes de rotina em maiúsculas (`KEY_SCAN`, `FAC_ADD`) são os rótulos da
  listagem; nomes em minúsculas (`clear2_check`, `plotcg`) são os rótulos
  reais dos fontes das frentes de correção/gráficos/residente.

### O que esta ROM muda, em resumo

1. **25 correções** de erros de lógica (capítulo 9), sem mover nenhuma
   rotina original: patches no lugar + trampolins no padding `$F563–$FFFF`.
2. **Gráficos**: `GR6` (CG6 128×192), `COLOR=n`/`COLOR2=n` (duas paletas),
   `HGR2` (RG6 preto/verde) e `CIRCLE (x,y,r)`, r até 127, pelo algoritmo
   do ponto médio com plot direto na VRAM (649 bytes em `$F626–$F8AE`).
3. **Inteiros exatos no banco 3** (capítulo 10): o comando `CLEAR2`
   ativa de imediato os 30 vetores em RAM (`$0070–$00C9`), que passam
   a despachar `AB%`/`AB!` para as rotinas de inteiros em ROM XIP
   (`$C000–$C932` do banco 3), atravessando o gate do bloco comum.
   Antes da ativação, os vetores apontam para o comportamento
   original e `AB%`/`AB!` dão `?SINTAXE ERRO`, como na ROM de fábrica.
4. **Modos de texto no banco 2** (capítulo 10A): `COLUMN 80` ativa o
   mono 64×32 e `GR`/`GR6` + `COLUMN 32` o colorido de 32 colunas,
   com transição direta entre eles, executando da rotina de texto em
   ROM XIP (`$CD63–$D30E` do banco 2), sem limpar variáveis.
5. **Banner** `MC-1000B CCE COLOR COMPUTER` (string em `$D542`, mesmo
   comprimento da original).
6. **Pendrive via CH376S e paginação** (capítulo 10B): portas `$08`
   (dados) / `$09` (comando/status) com polling e timeout e porta
   `$0A` para o latch de banco de 5 bits (0 principal com `DEBUG`,
   1 E/S + tokens + `B_EXT` + bootstrap do armazenamento, 2 driver
   de pendrive + texto, 3 inteiros, 4–31 reserva segura; latch
   limpo pelo /RESET); bloco comum `$FF9F–$FFFF` (95 de 97 bytes,
   gate + IRQ) idêntico nos bancos, gate com DI/EI e registradores
   alternativos; `PR#3`/`PR#4` dois arquivos sequenciais
   simultâneos, `PR#5` serial, `PR#6` comunicação PS/2 sem teclado
   detectado (com teclado, ele funciona como o teclado do MC-1000 e
   o `PR#6` dá `?RECURSO INDISPONIVEL ERRO`), `INPUT A$,n` com
   quantidade, aspas/expressão = pendrive e nome nu = fita, `TSAVE`,
   subdiretórios, `KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real
   FAT12/16/32 até 32 GiB, `LIST` com filtro/nome exato,
   `FRE(1)`–`FRE(5)`, `EXIT [N]` e contadores em
   `PEEK(240)`/`PEEK(241)`/`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/
   `PEEK(470)`. Payloads numerados 1/2/3 com flag em `PEEK(256)`
   (= 57 nesta ROM). Erros por extenso em português e `FAST`/`SLOW`
   com rareamento 1 em 8 / pausa breve do espaço (capítulos 4 e 8).
   Todos os comandos estão presentes.
7. **Palavras novas e `INKEY$`**: 16 tokens novos `$E0`–`$EF`
   (`CIRCLE`, `BEEP`, `NOBEEP`, `GR6`, `COLOR2`, `HGR2`, `CLEAR2`,
   `TSAVE`, `INKEY$`, `KILL`, `RENAME`, `COPY`, `MOVE`, `INPUT$`,
   `PUT$`, `FORMAT` — as mesmas nas ROMs A, B e C, com limitações
   só de hardware) somados aos 96 originais inalterados —
   programas antigos tokenizam idênticos. O `INKEY$` (`$E8`) é
   função de string sem parênteses e sem argumento, com gancho no
   primário em `$E375`, stub de gate em `$F638` no banco 0 e corpo
   `prim_body`/`inkey` em `$D171`/`$D187` no banco 1, via gate
   (capítulo 8.1).
8. **Vetores avulsos e `B_EXT`**: 6 vetores `JP` de 3 bytes nos
   mesmos endereços da ROM A (`PLOT_POINT` `$CCB7`, `LINE_DRAW`
   `$D48F`, `GFX_CLEAR` `$D4D9`, `VRAM_SHOW` `$DB39`, `VRAM_HIDE`
   `$F8A4`, `PRINT_INT` `$FCFD` sem sinal) — extensão A/B, programa
   que os usa não roda na original — e o despachante único `B_EXT`
   em `$C14E`, só na B (capítulos 7 e 10B).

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
10. CLEAR2, vetores e inteiros exatos no banco 3
10A. Modos de texto COLUMN 80 e COLUMN 32 colorido no banco 2
10B. Paginação, gate e pendrive via CH376S (ROM 512 KiB/32 bancos, PR#3/PR#4/PR#5/PR#6, INPUT A$,n, LIST com filtro, KILL/RENAME/COPY/MOVE, FORMAT, FRE(1)–FRE(5), EXIT [N], B_EXT, contadores)
11. Conta de espaço
12. Compatibilidade
13. Como conferir a imagem
- Apêndice A — Listagem do núcleo comum `$C000–$FFFF` em assembly Z80

## 1. Arquitetura e mapa de memória

Hardware: Z80A a 3,579545 MHz; vídeo MC6847 com 6 KiB de VRAM; som, matriz
de teclado/joystick e cassete pelo AY-3-8910 (clock do AY = metade do da
CPU, no driver do MAME); IRQ periódica de um NE555 a ~367 Hz (368 Hz no
cálculo do driver), sem timer programável. Com a PL48 encaixada, a
máquina tem **48 KiB de RAM utilizáveis em `$0000–$BFFF`** sob a ROM
e a **ROM paginada de 512 KiB** (32 bancos de 16 KiB na flash
SST39SF040) na janela `$C000–$FFFF` — infraestrutura de jogos,
monitor `DEBUG` e interpretador BASIC no banco 0, bootstrap do
armazenamento no banco 1, driver de pendrive e texto no banco 2,
inteiros no banco 3, bancos 4–31 de reserva segura — mais o
controlador CH376S do pendrive nas portas `$08`/`$09` e o latch de
banco de 5 bits na porta `$0A`.
Na inicialização a ROM também aparece sobreposta em `$0000` e sai
dessa janela no primeiro acesso a `$C000+` (modelo do driver do
MAME).

### 1.1 Mapa de memória

| Faixa | Conteúdo |
|---|---|
| `$0000–$00FF` | Página zero: vetores RST/IRQ, vetores dos inteiros, estado do armazenamento/texto, sombras de porta/vídeo/cassete (1.2) |
| `$0100–$01FF` | Variáveis de sistema e do modo de jogo (música, teclado, hooks, placar/recordes, nome de arquivo, estado do armazenamento/texto) |
| `$0200–$02FF` | Buffer de linha do editor; no modo de jogo, ponto de entrada do programa (`$0200`) e pilha inicial. `$0280–$02FF`: buffers de trabalho do driver de pendrive (escrita/diretório/campo de `INPUT`, nome 8.3, caminho atual) |
| `$0300–$034D` | Modelo do BASIC copiado de `$D792` (trampolins USR/OUT/INP/WAIT, semente do RND, variáveis) |
| `$034E–$03D4` | Variáveis do interpretador, FAC, buffer de impressão (capítulo 2) |
| `$03D5–` | Programa BASIC tokenizado → variáveis simples → arrays → área livre → pilha (desce) → espaço de strings → himem, no topo dos 48 KiB |
| `$4000–$7FFF` | RAM da PL48, livre para programa/variáveis/strings |
| `$8000–$97FF` | VRAM do MC6847 (6 KiB), quando o bit 0 da porta `$80` é 0; com bit 0 = 1, a janela `$8000–$9FFF` mostra a RAM da PL48 |
| `$9800–$9FFF` | Últimos 2 KiB da janela: VRAM expandida de 8 KiB em hardware modificado (nunca acessados pelo MC6847); **não emulada no MAME4droid** (capítulo 12). Com o bit 0 da porta `$80` em 1, é RAM da PL48 |
| `$A000–$BFFF` | RAM da PL48, livre para programa/variáveis/strings. Nenhuma rotina incorporada mora em RAM: driver, texto e inteiros executam da ROM, sem área protegida no topo |
| `$C000–$FFFF` | Janela paginada da ROM de 512 KiB (flash SST39SF040, 32 bancos de 16 KiB, latch de 5 bits na porta `$0A`, reset no banco 0): **banco 0** principal — tabela de saltos, kernel, modo de jogo, comandos gráficos/som, núcleo do BASIC, matemática float, monitor `DEBUG` integral (`$F1BD–$F562`), correções/gráficos/residente no antigo padding e código morto reutilizado; **banco 1** E/S + tokens novos/parse/`exit_hook`/despachante `B_EXT` (tokext `$D000`) + bootstrap do armazenamento, livres 9.326 B; **banco 2** driver de pendrive + texto `COLUMN`/`INPUT$`/`PUT$` (2.300 B), livres 1.640 B; **banco 3** inteiros `CLEAR2`/32 bits, livres 12.770 B; **bancos 4–31** reserva segura. Nos bancos, o **bloco comum de troca `$FF9F–$FFFF`** (97 bytes, 95 usados) é byte a byte idêntico |

Observações para quem programa em LM:

- A sonda de RAM (`RAM_SIZE`, `$C2FD`) testa memória por complemento a
  partir de `$0438`, atravessando inclusive a janela de VRAM (inverte e
  restaura os bytes). Com a PL48 ela detecta os 48 KiB: banner
  `47386 BYTES`, `FRE(0)` 47.382 sem programa e himem no topo da RAM,
  com a pilha 512 bytes abaixo dele (espaço de strings padrão).
- Com a expansão externa EM1000, a RAM externa ignora a comutação
  VRAM/RAM da porta `$80` e continua respondendo em `$8000–$9FFF`
  (cópia fantasma da VRAM) — é hardware, não bug da ROM.
- O cartão de 80 colunas (MC6845, VRAM em `$2000–$27FF`, portas
  `$10/$11/$12`) é provisão de fábrica que nunca virou produto; a ROM tem
  o código completo dele e o detecta no boot. Com o cartão presente,
  o modo 80 original mantém prioridade; sem o cartão, o `COLUMN 80`
  ativa o texto incorporado no banco 2 (capítulo 10A).
- A janela `$C000–$FFFF` é paginada pela porta `$0A` (capítulo 10B):
  o código que roda fora do bloco comum `$FF9F–$FFFF` enxerga sempre
  um banco só, e retornos empilhados só são válidos no banco em que
  foram empilhados — daí o gate com DI/EI e registradores
  alternativos ser o único caminho de travessia.

### 1.2 Página zero (`$0000–$00FF`)

| Endereço | Nome na listagem | Função |
|---|---|---|
| `$0000–$0002` | — | `$0002` recebe 0 quando o último canal de música desliga (resíduo sem outro uso) |
| `$000F` | — | Modo de texto atual: 0 = 32 colunas, ≠0 = 80 colunas |
| `$0030` | `RST30_VEC` | Vetor do `RST $30`: o monitor DEBUG instala `JP $F4F2` (breakpoint). o monitor mora no banco 0; entrar nele fecha os dois arquivos do pendrive antes (10B) |
| `$0038` | `IRQ_VEC` | Vetor IM1: o reset instala `JP $C55F` (IRQ de música). Não há NMI na ROM (`$0066` é RAM sem fonte no hardware) |
| `$0040–$006F` | — | Livre (não referenciado pela ROM) |
| `$0070–$00C9` | `VEC_0`–`VEC_29` | **[MC-1000B]** 30 vetores `JP destino` dos inteiros (capítulo 10). No boot apontam para o comportamento original |
| `$00CA` | `INT_FLAG` | **[MC-1000B]** 1 = inteiros ativos, 0 = inativos |
| `$00CB–$00CC` | `CLEAR2_RET` | **[MC-1000B]** Retorno do despachante salvo durante a ativação dos inteiros |
| `$00CD–$00EF` | — | Livre |
| `$00F0` | — | Resultado/contador único de arquivos, lido por `PEEK(240)`: 1 = sucesso, 0 = falha/não encontrado; no LIST string, entradas que casaram (saturando 255; nome exato 1/0), `FRE(1)` grava a contagem do diretório corrente e `FRE(5)` lê; no `INPUT A$,n`, quantidade de bytes lida |
| `$00F1` | — | Código de erro de pendrive, lido por `PEEK(241)` (0–8, capítulo 10B) |
| `$00F2–$00F3` | — | Contador de bytes de 32 bits compartilhado, 16 bits baixos (`PEEK(242)`/`PEEK(243)`) |
| `$01D5–$01D6` | — | Contador de bytes, 16 bits altos (`PEEK(469)`/`PEEK(470)`); total = `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))` |
| `$00F1` | — | Código de erro de pendrive 0–8, lido por `PEEK(241)` (tabela no capítulo 10B) |
| `$00F2` | — | Quantidade de bytes lida na última operação de leitura, byte baixo, lido por `PEEK(242)` |
| `$00F3` | — | Quantidade de bytes lida na última operação de leitura, byte alto, lido por `PEEK(243)` |
| `$00F4` | `BEEP_FLAG` | Bip de tecla (mesmo endereço e sentido da ROM A): 1 = ligado (`BEEP`, nasce assim no boot frio), 0 = desligado (`NOBEEP`); warm preserva. Lido por `PEEK(244)`, só pelo stub `KEY_BEEP` (`$C31E`) |
| `$00F5` | `PORT80_SHADOW` | Sombra da porta `$80` (modo de vídeo/CSS/banco) |
| `$00F6` | `COLOR_CUR` | Cor de desenho atual (0–3) |
| `$00F7–$00F8` | `CURSOR_SHOW_VEC` | Vetor "mostra cursor" (`$CB1D` 32 col, `$CB3F` 80 col) |
| `$00F9–$00FA` | `CURSOR_HIDE_VEC` | Vetor "esconde cursor" (`$CB2D` 32 col, `$CB3F` 80 col) |
| `$00FB–$00FC` | `CAS_START` | Cassete: endereço inicial do bloco (SAVE e destino forçado na carga) |
| `$00FD–$00FE` | `CAS_END` | Cassete: endereço final (exclusivo) do bloco |
| `$00FF` | `CAS_THRESHOLD` | Cassete: limiar de largura de pulso calibrado pela fita |

Um `POKE` nos vetores `$0070–$00CB` quebra os inteiros até o próximo
`CLEAR2` reinstalá-los (o reset frio volta aos destinos originais) —
é o mesmo nível de proteção do trampolim original em `$0300`.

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
| `$08` | CH376S: porta de dados (leitura/escrita), interface paralela, polling com timeout |
| `$09` | CH376S: escrita = comando, leitura = status |
| `$0A` | Banco da ROM da PL48, só escrita: D4–D0 = banco 0–31 (0 principal/`DEBUG`, 1 bootstrap do armazenamento, 2 driver de pendrive + texto, 3 inteiros, 4–31 reserva segura), D7–D5 ignorados; latch 74HC273 de 5 bits limpo pelo /RESET, saídas BANKSEL0–4 ligadas a A14–A18 da flash |
| `$0B` | PS/2 da PL48: leitura DATA/CLK, escrita puxa a linha |
| `$0C` / `$0D` | Centronics da PL48: dados/status e controle |
| `$0E` / `$0F` | UART 16C550 da PL48: índice e registrador selecionado |

As portas `$00/$02/$0D` (seleção de ROM/disco) são citadas no Manual de
Referência para expansões que nunca existiram; a ROM não as usa.
Quem fala com `$08`/`$09` é o bootstrap/driver de pendrive e
quem escreve em `$0A` é o gate do bloco comum `$FF9F–$FFFF`;
`OUT`/`INP` direto em `$08`/`$09` durante uma operação dessincroniza o
controlador, e `OUT` em `$0A` fora do gate troca o banco debaixo do
código em execução (retornos empilhados passam a apontar para o outro
banco). Ler `$0A` não devolve o latch.

### 1.4 Porta `$80`: modo de vídeo, CSS e banco da VRAM

| Bit | Significado |
|---|---|
| 7 | A/G: 0 = alfanumérico (texto), 1 = gráfico |
| 6 | A/S (semigrafico; a ROM não usa) |
| 5 | INT/EXT (conjunto de caracteres; a ROM não usa) |
| 4–2 | GM2–GM0: modo gráfico (`010` = CG3, `110` = CG6, `111` = RG6) |
| 1 | CSS: seleção de paleta (0 = paleta 1, 1 = paleta 2) |
| 0 | Banco da janela `$8000–$9FFF` para a CPU: 0 = VRAM visível, 1 = RAM da PL48 |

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
| `$0100` | — | Flag dos payloads numerados, 2 bits por tipo (1 inteiros/`CLEAR2`, 2 gráficos/texto/`COLUMN`/`GR6`, 3 arquivos/pendrive), lida por `PEEK(256)`; nesta ROM vale 57, tudo residente nas páginas da flash |
| `$0101` | `GFXACT` | Flag interno do tipo 2 ativado por `COLUMN`/`GR6` (0/1), lido por `PEEK(257)` |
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
| `$011D` | `KEY_PRESSED` (285) | Em modo BASIC **[MC-1000B]**: `$FF` = tecla pressionada na última checagem, `$00` = nenhuma; com `KEY0`, é a base do `INKEY$` (capítulo 8.1). Em modo de jogo é `KEY2` e não é tocado |
| `$011E` | `KEY_HANDLED` (286) | Em modo BASIC **[MC-1000B]**: código da tecla já tratada (detecção de borda p/ bip e CTRL-C/S). Em modo de jogo é `KEY3` |
| `$0120–$0122` | `JOB` | Hook chamado a cada varredura de teclado (padrão: `RET`) |
| `$0123/$0124` | `SCORE_A`/`SCORE_B` | Placares gravados nos recordes por `RECORD_ADD` |
| `$0125` | `COLLISION` | 1 = colisão detectada por `SHAPE_COLL` |
| `$0128` | — | Destino de saída do `PR#` (0 tela, 1 impressora, 2 tela+impressora; 3 arquivo do pendrive 1, 4 arquivo do pendrive 2, 5 serial RS-232, 6 comunicação PS/2 sem teclado detectado) |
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

A inicialização fria **[MC-1000B]** zera `$0100–$01FF` inteiro
(correção #23); na ROM original placar/recordes/`KEY0`/`RANDOM` nasciam
com lixo de RAM.

### 2.2 Área do BASIC (`$0300–$03D4`)

O bloco `$D792–$D7DF` é copiado para `$0300` na entrada do BASIC
(`BASIC_EXIT`, `$CED6`, e no warm reset corrigido):

| Endereço | Função |
|---|---|
| `$0300–$0302` | `JP $CF2D` (BASIC pronto) |
| `$0303–$0305` | Vetor `USR` (padrão `JP $DEF6`, erro `?PARAMETRO INVALIDO ERRO`; o usuário pode apontar para sua rotina) |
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
| `$0353` | `PALETTE` **[MC-1000B]**: 0 = paleta 1 (CSS=0), 1 = paleta 2 (CSS=1) |
| `$0354` | Modo de plotagem: 1 = desenha (PLOT/DRAW/CIRCLE), 0 = apaga (UNPLOT/UNDRAW) |
| `$0355–$0356` | SP salvo pelo monitor DEBUG |
| `$0357` | `TRO_FLAG` (trace de linha) |
| `$0358` | `GFX_MODE`: 0 = TEXT, 1 = GR, 2 = HGR/HGR2, 3 = GR6 **[MC-1000B]** |
| `$0359/$035A` | Origem (x,y) do `SET` / último ponto plotado |
| `$035B–$035C` | Linha atual do `AUTO` |
| `$035D` | Flag/passo do `AUTO` |
| `$035E–$035F` | Fim do intervalo do `LIST` |
| `$0360` | `SLOW_FLAG` (864): 0 = FAST (teclado rareado 1 em 8 entre comandos em `RUN`, espaço sem efeito), 1 = SLOW (leitura a cada comando, pausa breve do espaço) |
| `$0361` | Flag do `AUTO`/estado correlato |
| `$0362–$0389` | **[MC-1000B]** Área de trabalho dos inteiros e do CIRCLE: `TMP32` `$0362`, `ACC64` `$0366`, `SIGNB` `$036E`, `OPID` `$036F`, `SAVBC` `$0370`, `SAVHL` `$0372`, `MUL64` `$0376`, `CX/CY/COX2/COY2/CXLIM/CYLIM` `$037A–$037F`, ponteiro do plot do CIRCLE `$0380–$0381`. Sem referências na ROM original |
| `$038B` | `OVFLIT` **[MC-1000B]**: literal inteiro estourou 32 bits (vira float) |
| `$038C` | `TYPE` **[MC-1000B]**: tipo do valor no FAC — 0 float, 1 string, 2 int16, 3 int32 |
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
| `GR6` **[MC-1000B]** | CG6 | 128×192, 4 cores | `$98` ou `$9A` (CSS) | 6.144 B | 2 bpp, idem |
| `HGR` | RG6, CSS=1 | 256×192 | `$9F` | 6.144 B | 1 bpp, pixel da esquerda no bit 7; preto/branco |
| `HGR2` **[MC-1000B]** | RG6, CSS=0 | 256×192 | `$9D` | 6.144 B | 1 bpp; preto/verde |

Endereço do pixel: CG `VRAM + y*32 + x/4`, máscara por `x mod 4`
(`$3F,$CF,$F3,$FC` são os complementos na tabela `$F89F`); RG
`VRAM + y*32 + x/8`, máscara `$80,$40,$20,$10,$08,$04,$02,$01` (tabela
`$F8A7`). Entrar em modo gráfico limpa os 6 KiB da VRAM com zeros
(`GFX_CLEAR`, `$D4DC`), zera a origem do `SET` e desliga o piscamento do
cursor (`JOBM` = `RET`); `TEXT` limpa com espaços e restaura o opcode do
`JOBM` (sem restaurar o operando — se um jogo trocou o destino, o `TEXT`
herda o destino trocado). Em modo de 80 colunas, `GR`/`HGR`/`GR6` dão
`?TIPO INCOMPATIVEL ERRO`. Com o texto incorporado ativado por `COLUMN` ou `GR6` (payload
tipo 2, residente nesta ROM), `PRINT`/`HOME` trabalham na grade de
texto legível sobre o modo gráfico: a grade nasce na linha 0 na
entrada em modo gráfico (GR/GR6/HGR/HGR2), o `PRINT` vazio imprime
a linha em branco na grade e o `HOME` limpa permanecendo em
gráfico. Sem a ativação, `PRINT` em modo gráfico escreve códigos
de texto na VRAM gráfica, como no original.

### 3.2 Cores e paletas

`COLOR=n` e `COLOR2=n` **[MC-1000B]**, n de 0 a 3 (fora da faixa, `?PARAMETRO INVALIDO ERRO`),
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
trampolim **[MC-1000B]** `coord_tramp` em `$F658` para o GR6): GR x 0–127,
y 0–63; GR6 x 0–127, y 0–191; HGR/HGR2 x 0–255, y 0–191; fora da faixa,
`?PARAMETRO INVALIDO ERRO`. Em `TEXT`, `?TIPO INCOMPATIVEL ERRO`. A linha é Bresenham (`LINE_DRAW`,
`$D233`); o ponto é plotado em `PLOT_POINT` (`$D3DA`). A diagonal de 45°
até x=255, que travava a ROM original, termina por igualdade
(correção #2).

`CIRCLE (x,y,r)` **[MC-1000B]**, r de 0 a 127 (fora, `?FUNCAO INVALIDA ERRO`), desenha
pelo algoritmo do ponto médio (`x=0, y=r, d=3-2r`; 8 espelhos por
iteração) com recorte por ponto — centro perto da borda ou círculo maior
que a tela funcionam sem corromper a VRAM. O pixel não usa o `PLOT`
genérico: na entrada o CIRCLE escolhe uma vez entre `plotcg` (`$F834`,
modos coloridos) e `plotrg` (`$F841`, monocromáticos), guarda o endereço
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
  o código em A. Em modo BASIC apita ao detectar, salvo com
  `NOBEEP` **[MC-1000B]** (flag `$00F4`/`PEEK(244)`, nasce ligada no
  boot frio, warm preserva); em modo de jogo, não apita. Na ROM B o
  `KEY` é o `io_getkey` do banco 1 (matriz + PS/2 opcional, que não
  bipa) e o bip passa pelo stub `KEY_BEEP` (`$C31E`, corpo órfão do
  `KEY` original), o mesmo do `key_check` — os dois únicos pontos de
  bip de tecla.
- **Modo de jogo** (`$0106` = 0, o gaming mode do TLOAD): a varredura
  guarda até 4 teclas simultâneas cruas em `KEY0–KEY3`
  (`$011B–$011E`), sem tradução de ENTER/espaço/DEL. Em modo BASIC
  (`$0106` = `$FF`) guarda só a primeira, traduzida (ENTER = `$0D`,
  espaço = `$20`, DEL = `$7F`). `POKE 262,0` no BASIC **não** resolve
  leitura de tecla: `KEY` bloqueia nos dois modos e o editor/INPUT
  quebram com a decodificação de jogo.
- **Laço do BASIC** **[corrigido #1]**: entre comandos, o
  interpretador checa o teclado só com `KEY_POLL`, sem esperar
  soltar; tecla comum não congela mais o programa, `KEY0` é
  atualizado e 285/286 sinalizam pressionada/tratada. O ritmo da
  checagem é o `FAST`/`SLOW` (`PEEK(864)`, 0/1): em **FAST** (ao
  ligar) a leitura é **rareada, 1 vez a cada 8 comandos** em `RUN`
  (máscara `$07` em `$F593`, contador `$00DC` bits 0–2; latência de
  `^C`/`^S` de no máximo 8 comandos; cadência de `JOB`/cursor/
  `RANDOM` também 1 em 8) e a **barra de espaço não tem efeito
  nenhum**; em **SLOW** a leitura é **a cada comando**, sem pausa
  automática adicional, e o espaço apertado provoca a **pausa
  breve** clássica a cada leitura. Quem pausa é o `^S`, nos dois
  modos, até outra tecla ser apertada e solta (retomar com espaço
  ou `^S` só retoma; com `^C`, quebra). O rareamento vale só na
  checagem entre comandos do interpretador em `RUN`: modo direto,
  editor, `INPUT`, `LIST` (a cada linha), `DEBUG`, LM via
  `USR`/`CALL` e os vetores `KEY` (`$C006`), `KEY?` (`$C009`) e
  `KEY_SCAN` (`$C027`) leem direto, sem rareamento — em LM não há
  perda de compatibilidade. Em FAST/`RUN`, 283/285/286 refletem a
  última leitura (até 7 comandos atrás); `PEEK` não força leitura
  nova. `PEEK(220)` é o contador interno da cadência; não usar.
  Sobre esse estado, a função `INKEY$` (token `$E8`, capítulo 8.1)
  devolve a tecla como string sem bloquear, com **leitura fresca**
  nos dois modos (inclusive em FAST, no máximo uma por comando):
  `""` sem tecla, 1 caractere com tecla, sem fila nem consumo
  (tecla segurada repete a cada comando; avaliações repetidas no
  mesmo comando veem o mesmo estado). O joystick entra como tecla
  pelo mesmo caminho de `KEY0`/285, e a função vale também com
  arquivos do pendrive abertos. CTRL-C quebra e CTRL-S pausa na
  leitura entre comandos, sem entregar `CHR$(3)`/`CHR$(19)` ao
  `INKEY$` em programa rodando (a tecla que retoma da pausa também
  não é entregue); o espaço é devolvido como `" "` e não freia no
  ato de ser lido. O bip toca 1× por tecla nova, só em modo BASIC e
  salvo com `NOBEEP` **[MC-1000B]**, inclusive quando a tecla é
  percebida pelo `INKEY$`. `KEY`/`KEY?`/editor/INPUT intactos. O
  hook `JOB` do Ensjo (contorno antigo) é incompatível com esta ROM
  e deve ser removido.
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
  chips/clones do AY. O comando `BEEP`/`NOBEEP` **[MC-1000B]** não
  toca nesta rotina: ele só grava a flag `$00F4` que o stub `KEY_BEEP`
  (`$C31E`) lê nos dois pontos de bip de tecla (`io_getkey` do banco 1
  e `key_check` `$F593`); `CHR$(7)`, bips de fim de linha do editor,
  boot, cassete, `SOUND`/`TEMPO` e chamadas diretas a `$C060`/`$C0FC`
  bipam sempre.

## 6. Cassete

Nome sem aspas continua sendo fita, inalterado; nome
entre aspas é pendrive e `PR#3`/`PR#4` são os dois dispositivos
sequenciais do pendrive (capítulo 10B). O formato de bloco abaixo é o da fita e também o
conteúdo gravado nos arquivos de programa/matriz/binário do pendrive
(cabeçalho de 4 bytes + dados, sem nome/líder).

Formato de bloco (o de sempre, inalterado): tons líder de calibração,
nome de até 14 caracteres terminado em CR, cabeçalho de 4 bytes (início
lo/hi, fim lo/hi), dados de início a fim−1. Cada byte vai com bit de
start + 8 bits LSB primeiro + **paridade ímpar**; não há checksum de
bloco — byte errado com paridade certa passa. A velocidade é calibrada
pela própria fita (limiar em `$00FF`); a nominal é ~1200 baud. Durante a
carga há `DI`, o AY é configurado para entrada (EAR) e a porta `$80`
alterna 1/3 a cada 256 bytes (listras na tela, intencionais); na volta,
`EI` **[corrigido #15]** e a porta `$80` volta a 1 — quem chamou em modo
gráfico deve restaurar a sombra `$00F5`.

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
  escrever na memória**, pelo caminho de erro/retry original. Destino
  até `$BFFF` é liberado, inclusive a janela `$8000–$9FFF` (o que a CPU
  vê ali depende do bit 0 da porta `$80`: VRAM ou RAM da PL48). O SAVE valida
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
três ROMs, agrupados na tabela por sistema, teclado/texto, fita,
matemática/tempo, vídeo/modo de jogo e impressora/som. A única
diferença de destino é o `$C003` (EXIT/warm) **[MC-1000B]**: aponta
para o trampolim `warm_exit` (`$FD29`), que restaura o estado, fecha
os dois arquivos do pendrive e volta ao BASIC preservando o programa
(correção #24). Chame sempre pelo vetor, nunca pelo destino: destinos
internos podem ganhar trampolim; o vetor, não.

| Vetor | Grupo | Destino | Nome | Parâmetros | Retorno / destrói |
|---|---|---|---|---|---|
| `$C000` | Sistema | `$C063`→`cold_init` `$FD00` | RESET | — | Não retorna: init fria completa, banner e prompt do BASIC |
| `$C003` | Sistema | `warm_exit` `$FD29` | EXIT | — | Não retorna: warm reset, **preserva o programa**, limpa variáveis, restaura IRQ/hooks/vídeo/AY, fecha os arquivos do pendrive |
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
código novo), nos mesmos endereços da ROM A, só chamáveis com o
banco 0 paginado. Programa que usa qualquer um deles **não roda na
ROM original**.

| Vetor | Endereço | Destino | Convenção |
|---|---|---|---|
| `PLOT_POINT` | `$CCB7` | `JP $D3DA` | A = x, B = y; modo `$0358`, cor `$00F6`, desenha/apaga `$0354`, sem limites; preserva BC/DE/HL |
| `LINE_DRAW` | `$D48F` | `JP $D233` | H = x1, L = y1, A = x2, B = y2 |
| `GFX_CLEAR` | `$D4D9` | `JP $D4DC` | limpa os 6 KiB da VRAM; preserva HL/DE |
| `VRAM_SHOW` | `$DB39` | `JP $C886` | mostra a VRAM (porta `$80`, sombra `$00F5`); preserva AF e os demais |
| `VRAM_HIDE` | `$F8A4` | `JP $C879` | esconde a VRAM (portas `$12`/`$80`, sombra `$00F5`); preserva AF e os demais |
| `PRINT_INT` | `$FCFD` | `JP $EE8B` | HL decimal **sem sinal**, 0–65535, sem CRLF; destrói o FAC. HL = `$FFD6` imprime `65494`, não `-42` |

## 8. Núcleo do BASIC: tokens, erros e formatos

### 8.1 Tokens e despacho

Palavras-chave em `$D591–$D6EA`: 96 tokens originais `$80–$DF`,
primeira letra com bit 7, terminador `$80` em `$D6EA`, mais 16
palavras novas com token próprio `$E0–$EF` (112 no total; tabela
abaixo) — as mesmas nas ROMs A, B e C, com limitações só de
hardware (instrução sem o hardware é reconhecida e falha pela
limitação, não como erro de sintaxe). Comandos originais despacham pela tabela
`$D6EB` (54 entradas, tokens `$80–$B5`, indexada em `STMT_DISPATCH`
`$DD7D`); funções pela tabela `$D561` (24 entradas, `$C8–$DF`, em
`FUNC_DISPATCH` `$E3A3`); operadores pela tabela `$D757` (precedência +
handler). Nesta ROM os handlers de operador da tabela e o ponteiro
relacional `$E412` apontam para os vetores RAM `V13–V20` (capítulo 10).
Todos os comandos originais estão presentes: a tabela de comandos mantém
os 54 handlers originais, e as palavras novas têm token próprio
`$E0–$EF`, reconhecidas pelos ganchos/trampolins (casamento/expansão
no LIST/despacho e parse de `KILL`/`RENAME`/`COPY`/`MOVE` e do LIST
string na seção tokext do banco 1, com `exit_hook`, despachante
`B_EXT`, `gate_any` e a tabela de nomes de erro ao fim da seção;
no banco 0 ficam os trampolins, com os limites de
despacho/expansão estendidos a `$EF`).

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
idênticos e o formato de fita não muda. As 16 são reservadas: nome de
variável não pode começar com nenhuma delas.

| Token | Palavra | Tipo / uso |
|---|---|---|
| `$E0` | `CIRCLE` | comando `CIRCLE x,y,r` |
| `$E1` | `BEEP` | comando: liga o bip de tecla |
| `$E2` | `NOBEEP` | comando: desliga o bip de tecla |
| `$E3` | `GR6` | comando: modo gráfico 128×192 em 4 cores |
| `$E4` | `COLOR2` | comando `COLOR2=n`, segunda paleta |
| `$E5` | `HGR2` | comando: alta resolução preto/verde |
| `$E6` | `CLEAR2` | comando: ativa os inteiros exatos (capítulo 10) |
| `$E7` | `TSAVE` | comando `TSAVE "NOME",endereço,tamanho` |
| `$E8` | `INKEY$` | função de string sem parênteses e sem argumento |
| `$E9` | `KILL` | comando `KILL nome` (capítulo 10B) |
| `$EA` | `RENAME` | comando `RENAME velho,novo` |
| `$EB` | `COPY` | comando `COPY origem,destino` |
| `$EC` | `MOVE` | comando `MOVE origem,destino` |
| `$ED` | `INPUT$` | função `INPUT$(X,Y,M,N)`: lê área da tela em coordenadas de byte (coluna 0–31, linha 0–191, teto 255 B); só após `COLUMN`/`GR6`, antes `?FUNCAO INVALIDA ERRO` |
| `$EE` | `PUT$` | comando `PUT$(W$,X,Y,M,N)`: escreve expressão string na tela, idem (área acima de 255 B também dá `?FUNCAO INVALIDA ERRO`) |
| `$EF` | `FORMAT` | comando `FORMAT`/`FORMAT "ROTULO"`/`FORMAT A$`: formata o pendrive, FAT12/16/32 até 32 GiB (capítulo 10B) |

O **`INKEY$`** é a única função entre as novas e não entra na tabela
de funções originais `$D561`/`FUNC_DISPATCH`: o gancho fica no
primário, em `$E375` — o ponto em que o primário subtrai `$C8` para
despachar as funções `$C8–$DF`. O gancho reconhece o token `$E8` e
passa pelo stub de gate em `$F638`, no banco 0, que atravessa o gate
para o corpo no banco 1: `prim_body` em `$D171` e a rotina `inkey`
em `$D187`; qualquer outro token segue o fluxo original (`SUB $C8` →
`FUNC_DISPATCH` `$E3A3`). A sintaxe é só o nome, dentro de expressão
(`A$=INKEY$`, `IF INKEY$="Q" THEN END`, `PRINT INKEY$`): `INKEY$()`
dá `?SINTAXE ERRO` e `INKEY$` como comando solto também, pois não é comando —
só primário de expressão. A rotina não varre o teclado de novo: lê o
estado que a checagem do laço de comandos já deixou em 285
(`KEY_PRESSED`) e 283 (`KEY0`) e monta o resultado string — `""` se
285 = 0, senão o caractere de `KEY0` —, equivalente exato de
`A$="":IF PEEK(285) THEN A$=CHR$(PEEK(283))`. Daí a semântica do
capítulo 4: não bloqueia, sem fila nem consumo, tecla segurada repete
a cada comando, avaliações repetidas no mesmo comando veem o mesmo
estado, em modo direto vale a última checagem, e o joystick entra
como tecla pelo mesmo `KEY0`. O resultado sai como string no FAC
(descritor), com `STRING_FLAG` (`$0390`) = 1 e, com os inteiros do
`CLEAR2` ativos, `TYPE` (`$038C`) = 1 (string) — nunca como inteiro.
Funciona antes e depois do `CLEAR2` e do `COLUMN` e também com
arquivos do pendrive abertos; a leitura é fresca nos dois modos
`FAST`/`SLOW` (capítulo 4). `FRE(0)` não muda: 47.382 no
boot/`COLUMN`/pendrive,
47.370 com `CLEAR2`.

**`NEW`** (token `$AC`, rotina `$D9A1`) é idêntico nas três ROMs:
apaga programa, variáveis, arrays e `DEF FN` e reinicia a execução,
sem limpar tela/modo, sem desativar `CLEAR2`/`COLUMN`/inteiros/armazenamento e
preservando o teto de memória — contraste com `CLEAR` (preserva o
programa) e `EXIT` (fecha arquivo; sem parâmetro sob
`PR#0`/`PR#1`/`PR#2`, warm reset preservando o programa).

**`EXIT [N]`, `FRE(1)`–`FRE(5)`, LIST string e `FORMAT`** são o
grupo de armazenamento das ROMs A, B e C (detalhe no capítulo
10B; sem o hardware, falham pela limitação): `EXIT` sem parâmetro fecha os dois
arquivos qualquer canal, `EXIT 0` fecha os dois e continua sem
warm, `EXIT 3`/`EXIT 4` fecha só o slot (`N` expressão sem
parênteses com truncamento; fora de 0/3/4 `?PARAMETRO INVALIDO ERRO`, string `?TIPO INCOMPATIVEL ERRO`,
`EXIT(N)` `?SINTAXE ERRO`); `FRE` é sempre com parênteses e argumento
expressão, só os valores exatos 1–5 são especiais (arquivos no
diretório corrente, abertos, bytes livres, total recursivo, última
consulta do LIST) e qualquer outro número devolve memória livre
como `FRE(0)`; o LIST numérico lista o programa no `PR#` ativo e o
LIST string lista o diretório com filtro `*`/`?` ou consulta nome
exato em silêncio, com contadores compartilhados
`PEEK(240)`/`PEEK(241)` e bytes de 32 bits em
`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)`.

O tokenizador (`TOKENIZE`, `$D9EE`) não tokeniza dentro de strings nem
após `REM`/`DATA`; nome de variável começando por palavra-chave quebra
(`TOTAL=5` → `?SINTAXE ERRO`), comportamento Microsoft herdado. `SYNCHK` (`$DC11`)
consome **1 byte inline** após o `CALL` — o mesmo vale para
`MON_PRINT_INLINE` (`$F40F`); desmontagem linear sem tratar isso
desalinha trechos inteiros.

### 8.2 Erros

Códigos internos de 2 letras em `$D76C–$D791`; o valor em E é 2× o
índice e o tratador (`ERROR_HANDLER`, `$D856`) imprime o **nome do
erro por extenso em português** — `?NOME ERRO` e, em programa,
` EM n` — a partir da tabela de nomes ao fim da tokext do banco 1,
com stubs de erro em `$F563` no banco 0. Os códigos internos e os
valores lidos por `PEEK` não mudaram: só o texto impresso é o nome,
no lugar do código de duas letras das ROMs A e T. Entradas de erro
em `$D83E–$D855` usam o truque de 1 byte (`LD E,n` compartilhando
cauda).

| E | Código | Nome impresso | Significado usual |
|---:|---|---|---|
| 0 | NF | NEXT SEM FOR | NEXT sem FOR |
| 2 | SN | SINTAXE | sintaxe |
| 4 | RG | RETURN SEM GOSUB | RETURN sem GOSUB |
| 6 | FD | SEM DADOS | fim dos DATA |
| 8 | PI | PARAMETRO INVALIDO | parâmetro inválido |
| 10 | SE | ESTOURO NUMERICO | estouro (overflow; não há código OV nesta ROM) |
| 12 | FM | SEM MEMORIA | sem memória |
| 14 | LI | LINHA INEXISTENTE | linha inexistente |
| 16 | II | INDICE FORA DA FAIXA | índice fora da faixa |
| 18 | MR | ARRAY REDIMENSIONADO | DIM repetido |
| 20 | DZ | DIVISAO POR ZERO | divisão por zero |
| 22 | DI | SO EM PROGRAMA | comando só em programa |
| 24 | TI | TIPO INCOMPATIVEL | tipo incompatível |
| 26 | FC | FUNCAO INVALIDA | função/chamada inválida (ex.: `INPUT$`/`PUT$` antes de `COLUMN`/`GR6`) |
| 28 | CL | STRING LONGA | string acima de 255 caracteres |
| 30 | CC | STRING COMPLEXA | expressão de strings complexa demais |
| 32 | NC | NAO PODE CONTINUAR | CONT sem programa interrompido |
| 34 | FI | RECURSO INDISPONIVEL | recurso ocupado/indisponível (ex.: `PR#6` com teclado PS/2 detectado) |
| 36 | FO | FALTA OPERANDO | falta operando |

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
| `AB%` int16 **[MC-1000B]** | C ^ `$40` | B | inteiro 16 bits little-endian nos 2 primeiros bytes |
| `AB!` int32 **[MC-1000B]** | C \| `$80` | B \| `$80` | inteiro 32 bits little-endian |

`AB`, `AB$`, `AB%` e `AB!` são quatro variáveis distintas. Variável não
atribuída vale 0 sem ser criada (sentinela do endereço de retorno em
`$E4EC`, ajustada **[MC-1000B]** para o stub do residente). Arrays ficam
após as simples (`ARYTAB`): `[C][B][tamanho: word][nº de dimensões:
byte][dimensão+1: word × n][elementos]`, elemento de 4 bytes (float/
string/int32) ou 2 bytes (int16 **[MC-1000B]**). Índice fora da faixa dá
`?INDICE FORA DA FAIXA ERRO`, redimensionar dá `?SO EM PROGRAMA ERRO`, usar sem DIM cria com dimensão 10.

Descritor de string: 4 bytes `[comprimento][não usado][endereço lo]
[endereço hi]`. Os caracteres moram no espaço de strings, que cresce de
cima para baixo a partir do himem (`FRETOP` marca o topo em uso);
temporários ficam a partir de `$03A2`. A coleta de lixo (`STR_GC`,
`$E775`) compacta o espaço quando a alocação falha. Literal de string
acima de 255 caracteres dá `?FUNCAO INVALIDA ERRO` **[corrigido #13]**.

Quadros na pilha: `FOR` empilha quadro de 16 bytes com marcador `$81` e
ponteiro da variável (buscado por `FIND_FRAME`, `$D7F5`); `GOSUB`
empilha marcador `$8D`, linha e texto de retorno. `CLEAR`/`CLEAR2`
descartam os quadros abertos (SP resetado): `NEXT`/`RETURN` depois deles
dão `?NEXT SEM FOR ERRO`/`?RETURN SEM GOSUB ERRO`, como no original.

### 8.5 Float MBF32 e o FAC

Formato Microsoft de precisão simples: 23 bits de mantissa + bit
implícito, expoente com bias 128, faixa ≈ ±2,9×10⁻³⁹ a ±1,7×10³⁸, 6–7
dígitos significativos. Na memória (variável e FAC `$03BF–$03C2`):
`[mantissa baixa][mantissa média][sinal+mantissa alta][expoente]`;
zero é expoente 0 (mantissa pode ficar suja). Nos registradores, o FAC
viaja como BCDE (B = expoente, C = sinal+mantissa alta, D/E = mantissa
baixa); `$03C3` guarda o sinal durante operações. Overflow dá `?ESTOURO NUMERICO ERRO`
(`$EB37`), underflow vira 0 silencioso, divisão por zero (inclusive 0/0)
dá `?DIVISAO POR ZERO ERRO`. Rotinas principais: soma/subtração `$EA9A`/`$EA91`,
multiplicação `$EBCF`, divisão `$EC2D`, normalização `$EAE7`,
conversões `$ECEA` (int16→FAC), `$ED7A` (FAC→int16), `$ED1F`/`$ED22`
(carrega/guarda (HL)), comparação `$ED4D`, parser `PARSE_NUMBER`
(`$EDEF`, com expoente saturado **[corrigido #12]**: `1E256` dá `?ESTOURO NUMERICO ERRO`,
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
| 8 | JSTICK desvia p/ varredura | `$CC7E` | `JP NZ,$C3FB` → `JP NZ,$CC83` (bytes preservados; a área foi reutilizada pelo residente, capítulos 10–11) |
| 9 | Cassete sem validação | `$C198/$C4B7` → frente B | Rejeita fim≤início, destino `<$0100` ou fim`>$C000`/wrap sem escrever; paridade no BASIC retorna NZ |
| 10 | Leitura de fita sem timeout | `$C137/$C23A/$C26E` → frente B | Timeout de borda ~3,9 s/fase, tetos de pulso/pulsos rejeitados, limites reescalados (laço 29T→42T) |
| 11 | Scroll copia linha extra | `$CA20/$CA29/$CA2F` → `scroll_tramp` `$F614` | Copia uma linha a menos e limpa a última com espaços |
| 12 | Expoente wrap (1E256=1) | `$EE77/$EE2B/$EE35/$EE57` → frente C | Expoente/contadores saturam; excesso compensado nos fracionários |
| 13 | String >255 com LEN truncado | `$E6FE` → `str_len` `$FF53` | Literal >255 dá `?FUNCAO INVALIDA ERRO`; 255 e vazio ok |
| 14 | INPUT `?REENTRE DADOS` inalcançável | `$E180` | Desvia do SYNCHK morto; imprime a mensagem e reexecuta o INPUT |
| 15 | SAVE/LOAD retornam DI | retornos `$C4B7/$C162`/TLOAD | `EI` em todos os retornos e antes do salto para `$0200` |
| 16 | EI incondicional (AY/bip) | `$C465/$C0FC/$C395` | Amostra IFF (`LD A,I`) e preserva o estado do chamador |
| 17 | IRQ monopoliza o AY | `$C55F` → `irq_entry` `$F9BE` | Restaura a direção (bits 6/7 do reg 7) combinada aos tons da sombra |
| 18 | Varredura assume direção do AY | `$C392` → `scan_cfg` `$F9B5` | Configura reg 7 IOA-saída/IOB-entrada a partir da sombra `$0150` (LOAD/SAVE idem) |
| 19 | Bip destrói estado do AY | `$C0FC` → `beep_new` `$F930` | Salva/restaura regs 4/7/10/13 e a sombra |
| 20 | Shape/placar/record sem limite | `$CCBA/$CB8D/$CE6E` → frente B | Shape só em `$8000–$97FF` com teto de pares; placar ≤99; dígito com destino válido; record só ponteiro `$010B–$011B` ímpar |
| 21 | SOUND trava sem IRQ | `$CFCE` → `sound_new` `$FBE4` | Com DI+canal ocupado descarta a nota; com EI espera com teto ~7,3 s |
| 22 | WIDTH sem validação | `$CF3A` → `width_chk` `$FF89` | Valida 1..largura da tela; fora dá `?PARAMETRO INVALIDO ERRO` |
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

Recursos novos no banco 0: gráficos/CIRCLE 649 bytes em `$F626–$F8AE`
(GR6 92 + COLOR2 52 + HGR2 27 + CIRCLE 520 na medição original,
remontados contíguos em 649), o bootstrap principal residente de
934 bytes (folga 0; capítulo 11) que reconhece `CLEAR2`/`COLUMN`,
instala os vetores (inclusive os 6 avulsos e o stub `B_EXT` `$C14E`)
e ganchos e atravessa o gate para os bancos 1–3,
e o banner a custo zero (string deslocada dentro do próprio espaço
em `$D542`). Ganchos no lugar, custo zero de
espaço livre: `GR` `$D4A9` → `gr_tramp`, porta do modo `$D4BF` →
`gr_port`, coordenadas `$D383` → `coord_tramp`, `HGR` `$D4D6` →
`hgr_tramp`, `COLOR` `$D528` → `color_tramp`, `LET` `$DFD7` →
`stub_let`/`let_hook` do banco 1 (reconhece os tokens `BEEP`/`NOBEEP` e
`TSAVE`, senão `circle_check` reconhece `CIRCLE (` e cai no vetor V2).

## 10. CLEAR2, vetores e inteiros exatos no banco 3

As rotinas dos inteiros exatos moram no **banco 3** da ROM
(`$C000–$C932`, 2.355 bytes) e executam no lugar (XIP), sempre
disponíveis. O `CLEAR2` só ativa o despacho, sem baixar o himem — a
ativação é instantânea e a RAM do usuário fica inteira para
programa, variáveis e strings.

### 10.1 Sintaxe e semântica

```basic
CLEAR2                  ' ativa os inteiros de imediato
CLEAR2 100              ' idem, com 100 bytes de espaço de strings
CLEAR2 100,12288        ' idem, com himem em 12288 ($3000)
```

Argumentos iguais aos do `CLEAR` (`[espaço de strings[, himem]]`),
com uma diferença: sem argumentos, o espaço de strings atual é
preservado (padrão de boot 512). Um himem menor que o topo da RAM é
respeitado, como no `CLEAR` comum; não há teto imposto pela ativação.
Como o `CLEAR`, limpa variáveis/strings/DATA/CONT e descarta quadros
FOR/GOSUB abertos — dentro de um programa, coloque no começo; o
programa é preservado e a execução continua na instrução seguinte.
`CLEAR 2` (com espaço) e `CLEAR25` continuam sendo o `CLEAR` comum
com espaço de strings 2 e 25; só `CLEAR2` colado é o comando novo.
Se o programa já ocupa até perto do himem pedido, o `CLEAR2` dá
`?SEM MEMORIA ERRO` **antes** de destruir qualquer coisa, como o `CLEAR`.
`FRE(0)` sem programa é 47.382 no boot e 47.370 com os inteiros
ativos (a diferença é a pilha do gate na avaliação do próprio
`FRE`).

Chamadas seguintes repetem a limpeza normal e a ativação imediata.
O warm `EXIT` preserva programa e vetores — os inteiros continuam
ativos, com o himem que estiver valendo. O reset frio/desligar
desativa (`AB%` volta a `?SINTAXE ERRO`, vetores nos destinos originais) e o
próximo `CLEAR2` reativa na hora.

### 10.2 Ativação e travessia para o banco 3

1. O gancho do `CLEAR` no banco 0 reconhece `CLEAR2` (token `CLEAR`
   + `2` colado, próximo caractere não dígito), analisa os argumentos
   e faz a limpeza normal do `CLEAR`: valida espaço de strings e
   `VARTAB+40 ≤ himem`, grava `($0345)`/`($0392)`, limpa variáveis e
   reseta a pilha.
2. Em seguida instala os 30 vetores `JP destino` em `$0070–$00C9`
   apontando para as entradas dos inteiros e grava `INT_FLAG`
   (`$00CA`) = 1. Nada é lido de arquivo nem conferido: as rotinas já
   estão na ROM.
3. Cada despacho por vetor atravessa o **gate do bloco comum
   `$FF9F–$FFFF`** (capítulo 10B): com interrupções desligadas e
   registradores alternativos como área de trabalho, o gate escreve
   o banco 3 na porta `$0A`, a rotina de inteiros executa em
   `$C000–$C932` do banco 3 e o retorno atravessa o mesmo gate de
   volta ao banco 0. Para o programa BASIC e para quem chama pelos
   vetores, é uma chamada comum.

### 10.3 Vetores V0–V29 e ganchos

No boot frio, a inicialização do residente escreve os 30 `JP` com os
destinos originais da tabela abaixo e zera `INT_FLAG`/`TYPE`/
`OVFLIT`. Antes da ativação, cada gancho reproduz o comportamento
original — direto no vetor ou por stub residente que repete as
instruções substituídas. Os 33 sítios de gancho no banco 0 (custo
zero de espaço livre) despacham para 30 vetores (V2, V3 e V12
compartilhados); ativados, os destinos são as entradas
correspondentes no banco 3:

| Vetor | RAM | Sítio(s) na ROM | Destino original (boot) | Entrada no banco 3 |
|---|---|---|---|---|
| V0 | `$0070` | `$E4A9` sufixo de variável (`JP V0`) | `suffix_stub` `$CCA5` | `parse_suffix` |
| V1 | `$0073` | stub `varload_stub` `$CC6C` (gancho `$E392`) | `$E395` | `var_create` |
| V2 | `$0076` | `cc_let` (LET via `$DFD7`), `$E652` DEF FN | `$E484` | `let_dispatch` |
| V3 | `$0079` | `$E215` INPUT/READ, `$E68C` DEF FN, `$E290` NEXT | `$ED2B` | `store_dispatch` |
| V4 | `$007C` | `$E584` tamanho do elemento DIM | `alloc_stub` `$CC72` | `alloc_size` |
| V5 | `$007F` | `$E56E` array existente | `array_stub` `$F8FC` | `array_found` |
| V6 | `$0082` | `$E5FC` índice ×4 (`JP V6`) | `offset_stub` `$FCF6` | `offset_scale` |
| V7 | `$0085` | `$E7A4` GC variável simples | `$E7D8` | `gc_simple` |
| V8 | `$0088` | `$E7B4` GC array | `$ED22` | `gc_array` |
| V9 | `$008B` | `$E344` primário (`JP V9`) | `primary_stub` `$CF6D` | `primary_clear` |
| V10 | `$008E` | `$E2BC` avalia expressão numérica | `$E2D0` | `eval_entry` |
| V11 | `$0091` | `$E32D` empilha operando (`JP V11`) | `oppush_stub` `$CF5D` | `op_push` |
| V12 | `$0094` | `$E057` IF, `$E464` NOT | `$E2BF` | `check_numeric` |
| V13 | `$0097` | tabela `$D758` operador `+` | `$EE72` | `op_add` |
| V14 | `$009A` | tabela `$D75B` operador `-` | `$EA95` | `op_sub` |
| V15 | `$009D` | tabela `$D75E` operador `*` | `$EBCD` | `op_mul` |
| V16 | `$00A0` | tabela `$D761` operador `/` | `$EC2B` | `op_div` |
| V17 | `$00A3` | tabela `$D764` operador `^` | `$EF8A` | `op_pow` |
| V18 | `$00A6` | tabela `$D767` operador AND | `$E3DA` | `op_and` |
| V19 | `$00A9` | tabela `$D76A` operador OR | `$E3D9` | `op_or` |
| V20 | `$00AC` | ponteiro `$E412` relacional | `$E414` | `op_rel` |
| V21 | `$00AF` | `$E381` menos unário (`JP V21`) | `neg_stub` `$CF65` | `neg_tramp` |
| V22 | `$00B2` | `$E096` PRINT, `$E6C4` STR$ | `$EE96` | `print_tramp` |
| V23 | `$00B5` | `$E211/$E948` literal/VAL, `$E350/$E35F` | `$EDEF` | `parse_num` |
| V24 | `$00B8` | `$E3D0` despacho de funções | `func_stub` `$CCB6` | `func_entry` |
| V25 | `$00BB` | `$E287` NEXT carrega | `$ED11` | `next_load` |
| V26 | `$00BE` | `$E28C` NEXT soma | `$EA8C` | `next_add` |
| V27 | `$00C1` | `$D856` tratador de erro | `$D9C7` | `error_entry` |
| V28 | `$00C4` | `$E51D` variável não atribuída | `$EAFE` | `e51d_entry` |
| V29 | `$00C7` | `$E82D` concatenação | `$E2C0` | `check_string` |

Ganchos adicionais do residente: o reconhecimento de
`CLEAR`/`CLEAR2` no handler do `CLEAR`, a inicialização dos vetores
no boot frio, o imediato em `$E4EC` = stub do residente + 3
(sentinela de variável não atribuída) e a restauração de estado no
warm `EXIT`. Wrappers de reconciliação nas entradas do banco 3: V1
`var_create` (o stub residente já chamou `$E484`); V2 `let_dispatch`
(descarta o retorno do LET, mantém o do DEF FN); V3 `store_dispatch`
(despacha pelo retorno: INPUT/READ, DEF FN, NEXT); V10/V24/V27/V28
descartam o retorno (`INC SP; INC SP`) porque o gancho virou
`CALL vetor` mas a rotina original continua por `JP`.

### 10.4 Os inteiros `AB%` e `AB!`

- `AB%`: −32768 a 32767. `AB!`: −2147483648 a 2147483647. Coexistem com
  `AB` (float) e `AB$` (string); não atribuída vale 0. Em array, elemento
  de 2 bytes (`AB%`) ou 4 bytes (`AB!`); a entrada simples continua com
  6 bytes.
- Atribuição trunca a fração em direção a zero (`AB%=3.9` → 3); fora da
  faixa dá `?ESTOURO NUMERICO ERRO` e nada é gravado; tipo errado dá `?TIPO INCOMPATIVEL ERRO`.
- Literal, `INPUT`/`READ`, `PRINT`, `STR$`/`VAL` são exatos:
  `AB!=2000000000:PRINT AB!+1` imprime `2000000001`, inclusive
  `-2147483648` sem ponto decimal.
- `+`, `-` e comparações entre inteiros (inclusive misturando `AB%`,
  `AB!` e constantes) são exatos em 32 bits; estouro dá `?ESTOURO NUMERICO ERRO`, inclusive
  negar −2147483648. `*`, `/`, `^`, `AND`/`OR`/`NOT` e funções promovem
  para float como no BASIC clássico (acima de ~16 milhões pode perder
  precisão nesse caminho; a atribuição de volta valida a faixa).
- Funcionam em `FOR`/`NEXT` (use `STEP` inteiro: o passo é somado em
  float e truncado ao gravar), `DIM`/arrays, `IF`, `NOT`/`AND`/`OR`,
  `DEF FN` (parâmetro continua float, sem sufixo inteiro) e como
  argumentos de `CIRCLE`/`PLOT` etc. Raio gigante em `CIRCLE` dá `?FUNCAO INVALIDA ERRO`.
- `%` e `!` só são sufixo logo após o nome da variável; em outro contexto
  continuam erro de sintaxe, como antes. Antes de ativar, `AB%`/`AB!`
  dão `?SINTAXE ERRO`, como na ROM original. Programa que usa os recursos só
  roda com os inteiros ativados pelo `CLEAR2`; na ROM original, lista
  mas não executa.

## 10A. Modos de texto COLUMN 80 e COLUMN 32 colorido no banco 2

A rotina de texto mora no **banco 2** da ROM (2.300 bytes, ao lado
do driver de pendrive, com `INPUT$`/`PUT$`) e executa no lugar (XIP), sempre
disponível. `COLUMN` ativa o modo de imediato, atravessando o gate
do bloco comum (capítulo 10B), sem
baixar o himem e sem limpar variáveis. `FRE(0)` não muda com o modo
de texto: 47.382 sem programa (47.370 com os inteiros ativos).

Gatilhos e transições:

- **`COLUMN 80`** — ativa o texto mono 64×32 sobre o `HGR` (célula
  4×6, 1 bit por pixel).
- **`GR`/`GR6` + `COLUMN 32`** — ativa o texto colorido de 32 colunas
  (32×10 em `GR`, 32×32 em `GR6`, 2 bits por pixel: frente no índice
  `COLOR` corrente, fundo no índice 0, `INVERSE` do sistema em
  `$0352` trocando frente e fundo).
- **`COLUMN 32` dentro do mono 64×32** — transição direta para o
  colorido em `GR6`, num comando só, sem limpar variáveis. Do
  colorido para o mono, `COLUMN 80` direto. `TEXT` sai de qualquer
  modo para o texto normal. `COLUMN 32` já no colorido e `COLUMN 80`
  já no mono não fazem nada.
- **`WIDTH n`** é só a largura da linha de saída, em qualquer modo:
  nunca ativa modo; valida 1 até a largura da grade vigente (32 no
  texto/colorido, 64 no mono), fora disso `?PARAMETRO INVALIDO ERRO`.

A rotina de texto tem uma única tabela de glifos 4×6 par/ímpar (288
bytes, índice par nos bits 0–3, ímpar nos bits 4–7) e um único
núcleo de `PRINT` parametrizado pela grade: o mesmo nibble do glifo
é expandido para 1 bit no mono e 2 bits no colorido. O gancho é no
`PUTCHAR` da ROM, de modo que `PRINT` (strings, números, `;`, `,`,
`TAB`, `SPC`, `VTAB`), `INPUT` com eco e cursor piscante, `LIST`,
mensagens de erro e a edição da linha de comando funcionam na grade.
Controles agem como terminal sem imprimir glifo; a sequência
`ESC = linha coluna` posiciona o cursor como no `PRINT` original,
adaptada à grade; sobrescrever uma célula apaga o desenho anterior
sem tocar nos vizinhos. Não há `USR` de impressão: a rotina de texto
não instala gancho no primário nem escreve no vetor `USR` `$0303`,
que fica livre para a rotina do usuário antes, durante e depois dos
modos; sem rotina instalada, `USR("texto")` dá `?PARAMETRO INVALIDO ERRO`, como no
original. `CHR$(14)`/`CHR$(15)` no `PRINT` ligam/desligam o
`INVERSE` do sistema. Os inteiros do `CLEAR2` (banco 3) coexistem
com os dois modos de texto. Com o cartão de 80 colunas presente, o
modo 80 original mantém prioridade.

## 10B. Paginação, gate e pendrive via CH376S

A ROM ocupa a flash SST39SF040 inteira da PL48 (48 KiB de RAM):
512 KiB, 32 bancos de 16 KiB na janela `$C000–$FFFF` — banco 0
principal com `DEBUG`, banco 1 bootstrap do armazenamento, banco 2
driver de pendrive + texto, banco 3 inteiros, bancos 4–31 reserva
segura. Driver, texto e inteiros executam no lugar (XIP), sempre
disponíveis; nada é carregado de arquivo do pendrive.

### 10B.1 Arquitetura: 32 bancos, bloco comum, bootstrap e rotinas em ROM

- **Banco 0 — ROM principal**, com o monitor `DEBUG` integral em
  `$F1BD–$F562`, o residente (bootstrap principal de 934 B, folga
  0; capítulo 11), os 6 vetores avulsos, os stubs de erro `$F563` e
  o stub `B_EXT` em `$C14E`. É o banco do boot: o latch de banco de
  5 bits (74HC273 na placa, porta `$0A`, D4–D0) é limpo pelo
  /RESET e suas saídas BANKSEL0–4 ligam a A14–A18 da flash
  (A0–A13 vêm da CPU; D7–D5 ignorados; detalhe de hardware no
  documento da PL48). `CURBANK` (`$003B`) guarda o banco corrente:
  quem trocar de banco por `OUT $0A` direto tem de atualizar
  `CURBANK` (a IRQ volta ao banco de `CURBANK`) e retornar ao
  banco 0 antes de chamar qualquer rotina da ROM.
- **Banco 1 — E/S + tokens + `B_EXT` + bootstrap do
  armazenamento**: rotinas Centronics/RS-232/PS/2 em `$C000`
  (cristal UART de 11,0592 MHz), seção tokext em `$D000`
  (casamento/expansão dos tokens `$E0`–`$EF`, parse de
  `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT` e do LIST string,
  `exit_hook`, despachante `B_EXT`, `gate_any` em `$E000` e a
  tabela de nomes de erro ao fim da tokext), **bootstrap do
  armazenamento** (incluindo classificação/avaliação do nome por
  expressão string de `SAVE`/`LOAD`) e o bloco comum; livres
  9.326 B. Bancos 1–3 não têm cópia do banco 0: toda chamada de
  extensão ao interpretador atravessa o gate para o banco 0 e
  retorna pelo mesmo gate. Tokens, formatos, tabela de saltos e
  comportamento do BASIC são os do banco 0.
- **Bancos 4–31 — reserva segura** (458.752 B): cabeçalho em
  `$C000` (número do banco), `$C001` (letra histórica `D`), `$C002`
  (versão, espaço); padrão `F3 00 00 00` (DI/NOP) em
  `$C004–$FF7F`; retorno seguro em `$FF80` (DI; `CURBANK` = 0;
  `JP gate_ret2` `$FFCC`, que faz `OUT $0A,0`, EI e RET no bloco
  comum); bloco comum replicado. Selecionar um banco reservado por
  engano com o PC na janela não trava: desliza NOP até `$FF80` e
  retorna ao chamador já no banco 0, com `CURBANK` = 0 e A = 0 (o
  efeito colateral é o retorno prematuro da rotina que executava
  na janela). Ler um banco reservado como dado devolve o cabeçalho
  e o padrão DI/NOP. Alocação declarada para uso futuro (nada
  implementado): bancos 4–7 extensões do BASIC, 8–15 bibliotecas,
  16–23 dados/fontes, 24–30 do usuário, 31 teste/diagnóstico;
  quem ocupar um banco mantém o bloco comum `$FF9F–$FFFF` e o
  cabeçalho `$C000–$C002`. CRC32 dos bancos 4–31, nesta ordem:
  `d088ea16`, `4d19c3a9`, `30dbbf29`, `ad4a9696`, `fcf01e57`,
  `616137e8`, `1ca34b68`, `813262d7`, `e727b268`, `7ab69bd7`,
  `0774e757`, `9ae5cee8`, `a401f6d5`, `3990df6a`, `4452a3ea`,
  `d9c38a55`, `bfd65aea`, `22477355`, `5f850fd5`, `c214266a`,
  `93aeaeab`, `0e3f8714`, `73fdfb94`, `ee6cd22b`, `88790294`,
  `15e82b2b`, `682a57ab`, `f5bb7e14`.
- **Gate para os bancos novos**: `gate_any`, banco 1, endereço
  fixo `$E000` (19 bytes), chamado pelo gate existente
  (`LD A,banco` 0–31 com D7–D5 mascarados; `LD HL,alvo`;
  `CALL gate_b1` `$FFA5`; `DW $E000`): o alvo roda com DI e retorna
  com `RET`; `gate_ret` restaura o banco anterior (`CURBANK`) e
  reabilita as interrupções. BC é destruído pelo `gate_any`; os
  demais registradores são os que o alvo deixar. Os gates
  existentes (`gate_b0`–`gate_b3`, stubs `CALL`/`DW`/`RET`) não
  mudaram: `gate_b0` `$FF9F`, `gate_b1` `$FFA5`, `gate_b2` `$FFAB`,
  `gate_in` `$FFAF`, `gate_ret` `$FFC8`, `gate_ret2` `$FFCC`,
  `gate_tail` `$FFD5`, `irq_gate` `$FFEC`.
- **Bloco comum de troca `$FF9F–$FFFF`** (97 bytes: gate + stubs),
  duplicado **byte a byte idêntico nos bancos**, no fim de cada
  um. É a única travessia: o gate escreve na **porta `$0A`**
  (`OUT ($0A),A`, D4–D0 = banco 0–31, D7–D5 ignorados) e a
  instrução seguinte, já no outro banco, são os mesmos bytes. A
  troca roda com **interrupções desligadas** (gate DI/EI — um tick
  de IRQ no meio chamaria o handler do banco errado) e usa os
  **registradores alternativos EXX/EX AF** como área de trabalho;
  só o `DEBUG` usa os alternativos, e ele roda em banco 0 sem
  gate, sem colisão. Código em RAM que escreva em `$0A` fora do
  gate assume o risco: retornos empilhados passam a apontar para o
  outro banco. Ler `$0A` não devolve o latch.
- **CH376S nas portas `$08` (dados) / `$09` (comando/status)**,
  interface paralela, modo host USB, polling com timeout em tudo:
  operação sem pendrive/chip não trava, registra erro (10B.6). As
  portas conhecidas (`$04`/`$05` impressora, `$10–$12` 80 colunas,
  `$20`/`$40`/`$60` AY, `$80` vídeo) não colidem com
  `$08`/`$09`/`$0A`, decodificadas por completo na placa. As
  demais portas da PL48: `$0B` PS/2, `$0C`/`$0D` Centronics e
  status, `$0E`/`$0F` UART indexada.
- **Driver, texto e inteiros incorporados em ROM XIP**: driver de
  pendrive no banco 2 (com `FRE(1)`–`FRE(5)`,
  `KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real, LIST com filtro,
  `EXIT [N]` e faixa de arquivos do `B_EXT`), texto
  `COLUMN`/`INPUT$`/`PUT$` de 2.300 B, inteiros e inteiros de
  32 bits do `B_EXT` no banco 3. Livres: banco 1, 9.326 B; banco
  2, 1.640 B; banco 3, 12.770 B. `CLEAR2`/`COLUMN` ativam de
  imediato; nenhuma operação de pendrive faz `CLEAR` de variáveis
  nem baixa o himem. Payloads numerados 1/2/3 com flag em
  `PEEK(256)` = 57 (tudo residente); flag do tipo 2 em
  `PEEK(257)`. Estado em RAM de sistema: `$006B–$006F`,
  `$019B–$01FA` (texto/nome/cwd/arquivo 1), file2 `$0040–$0065`,
  IOBUF `$0280`; trampolins RAM transitórios `$00D2–$00DE` e
  continuação `$00DF–$00EA`.
- Warm reset fecha os dois arquivos sequenciais e volta à tela;
  cold reset limpa o latch para o banco 0 e zera o resultado do
  armazenamento.
- Buffers de trabalho do driver (escrita/diretório/campo de
  `INPUT`, nome 8.3, caminho atual e estado/posição dos dois
  arquivos) ficam em **`$0280–$02FF`**, fora da alocação do
  driver. Um jogo carregado por `TLOAD` assume a máquina e pode
  sobrescrever essa área e as variáveis de sistema; retorno ao
  BASIC após jogo não é garantido.
- Pendrive só com arquivos do usuário: nenhum arquivo de sistema
  é lido do pendrive.
- `FRE(0)` sem programa: 47.382 no boot/`COLUMN`/pendrive; 47.370
  com `CLEAR2` ativo (pilha do gate na avaliação de `FRE`).
- **`DEBUG` fecha os dois arquivos sequenciais antes** de entrar
  no monitor (banco 0); o monitor não convive com arquivo aberto.

### 10B.2 PR#3/PR#4 e os dois arquivos sequenciais

`PR#3` (arquivo do pendrive 1) e `PR#4` (arquivo do pendrive 2) são dois dispositivos
sequenciais independentes, no mesmo mecanismo/variável de estado
(`$0128`) de `PRINT`/`LIST`:

| Comando | Destino |
|---|---|
| `PR#0` | tela |
| `PR#1` | impressora (preservado) |
| `PR#2` | tela + impressora, como sempre foi (preservado) |
| `PR#3` | arquivo do pendrive 1 |
| `PR#4` | arquivo do pendrive 2 |
| `PR#5` | serial RS-232 |
| `PR#6` | comunicação PS/2, sem teclado detectado (10C) |
| acima de 6 | `?PARAMETRO INVALIDO ERRO` |

- `PR#3`/`PR#4` **persistem entre comandos diretos e após o prompt**
  (o `MAIN_LOOP` não os zera), para o fluxo `PR#3` / `SAVE "NOME"` /
  `PRINT ...` / `EXIT` em comandos separados funcionar. `PR#1`/`PR#2`
  voltam para a tela no prompt, como antes.
- **`PR#0`/`PR#1`/`PR#2` não fecham arquivo nenhum.** Trocar de
  dispositivo só muda o destino de `PRINT`/`LIST` e a origem do
  `INPUT`; cada arquivo guarda modo (leitura/escrita) e posição, e
  voltar ao `PR#` dele continua de onde parou.
- `EXIT` **fecha os dois arquivos** qualquer que seja o canal:
  sob `PR#3`/`PR#4`/`PR#5` volta ao `PR#0` e a execução continua
  preservando programa e variáveis; sob `PR#0`/`PR#1`/`PR#2` é o
  warm reset completo preservando o programa. `EXIT 0` fecha os
  dois e continua sem warm em qualquer canal (sob `PR#5` a serial
  continua; sob `PR#3`/`PR#4` volta ao `PR#0`); `EXIT 3`/`EXIT 4`
  fecha só o slot e continua, canal preservado se não era o
  fechado. Detalhe e erros em 10B.8.
- `PR#3`/`PR#4` sozinho não abre arquivo; o nome vai no `SAVE`/`LOAD`.
  Abrir um arquivo novo num `PR#` fecha antes o que estava aberto
  naquele `PR#`, sem tocar o outro; se o novo falhar, aquele `PR#`
  fica sem arquivo.
- **Operação de pendrive não sequencial fecha os dois arquivos antes de
  executar** (programa sem `PR#3`/`PR#4`/`PR#5`, matriz, `TSAVE`,
  `TLOAD` com aspas, criar/entrar em diretório). Não há
  suspensão/retomada; se a operação seguinte falhar, os arquivos já
  ficaram fechados. `DEBUG` idem. **Preservam os abertos** (com
  fechamento temporário + reabertura com seek por dentro): LIST
  string, `FRE(1)`/`FRE(3)`/`FRE(4)`, `KILL`/`RENAME` e
  `CLEAR2`/`COLUMN`.

Com `PR#3` ou `PR#4`, `SAVE "NOME"` cria/trunca (arquivo existente é
apagado pelo `FILE_CREATE` do CH376S) e deixa aberto para saída
naquele `PR#`; `LOAD "NOME"` abre existente para leitura. **Um
arquivo lendo e outro gravando ao mesmo tempo** é o uso normal
(cópia): o CH376S mantém um único arquivo aberto por vez, e o driver
fecha, reabre o outro e faz seek para a posição guardada a cada troca
de `PR#`, transparente para o programa. Abrir o mesmo nome para
leitura num `PR#` e escrita no outro é erro do programador: o `SAVE`
trunca o arquivo sob a leitura.

```basic
PR#3
LOAD "ORIGEM.TXT"
PR#4
SAVE "COPIA.TXT"
10 PR#3:INPUT N$,A,B
20 IF PEEK(240)=0 THEN 50
30 PR#4:PRINT N$;A;B
40 GOTO 10
50 EXIT 0
60 PRINT FRE(2)
70 PR#0
```

- `PRINT` grava com a formatação normal de tela (`;`, `,`,
  `TAB`/`SPC`, números, quebra de linha e largura), byte a byte como
  iria para a tela; `LIST` numérico vai para o arquivo do `PR#`
  ativo, como iria para a impressora. Somente a saída de `PRINT` e
  `LIST` numérico vai ao arquivo: `OK`, erros, prompt e eco do editor
  continuam na tela.
- `PRINT`/`LIST` numérico com `PR#3`/`PR#4` sem arquivo de saída
  aberto naquele `PR#` (ou com arquivo de leitura aberto) **não para
  o BASIC**: resultado 0, código 3 (10B.6).
- `SAVE`/`LOAD` consomem o resto da linha no tokenizer legado: em
  programa, use linhas separadas, não `SAVE "X":PRINT ...`.
- `INPUT` com `PR#3`/`PR#4` e arquivo de leitura aberto lê campos do
  arquivo daquele `PR#`, numéricos e string, inclusive `AB%`/`AB!`
  após `CLEAR2`; também funciona em modo direto (o `INPUT` de teclado
  continua restrito a programa, `?SO EM PROGRAMA ERRO` direto). Separadores: vírgula,
  CR e LF; linhas vazias ignoradas; campo vazio entre vírgulas vale
  `0`/`""`; string entre aspas pode conter vírgula; espaços iniciais
  ignorados, finais de string sem aspas preservados. Prompt
  `INPUT "texto";A` vai para a tela, sem acrescentar `?`. Sem arquivo
  de leitura naquele `PR#`: não para, cada variável recebe `0`/`""`,
  código 3. EOF antes de um campo, campo numérico inválido, string
  sem fechar aspas, lixo após aspa de fechamento ou campo maior que
  **79 caracteres**: variável recebe `0`/`""`, código 4, sem parar.

### 10B.3 INPUT A$,n — leitura com quantidade

Forma nova do `INPUT` de arquivo: `INPUT A$,n` lê `n` bytes crus do
arquivo do `PR#` ativo (`PR#3`/`PR#4`) para a string `A$`, binário
inclusive (byte zero dentro conta em `LEN(A$)`), sem separador,
prompt nem interpretação de campo.

- `n` é número ou expressão após a vírgula; expressão com variável
  vai entre parênteses: `INPUT A$,(N*2)`. Sem parênteses, `INPUT A$,B`
  continua sendo duas variáveis (campo string + campo numérico) — é
  assim que o parser distingue quantidade de segunda variável.
- EOF antes de completar `n`: a string fica com o que veio,
  `PEEK(240)` e `PEEK(242)`/`PEEK(243)` dizem quantos bytes foram
  lidos e o código é 4 (EOF), sem parar. Leitura exata de `n` bytes:
  código 0.
- `n=0`: string vazia, código 0 (sucesso — o código separa "pediu
  zero" de "acabou o arquivo", ambos com quantidade 0).
- `n>255`: lê 255 bytes (teto da string) e o resto fica no arquivo,
  na posição seguinte, para o próximo `INPUT`; código 0.
- `n<0`: código 6, string vazia, nenhum byte consumido, sem parar.
- Sem arquivo de leitura no `PR#` ativo (ou arquivo de saída
  aberto): string vazia, código 3, sem parar.

```basic
10 PR#3
20 LOAD "BLOCO.BIN"
30 INPUT A$,4
40 Q=PEEK(242)+256*PEEK(243):E=PEEK(241)
50 PR#0:PRINT "LERAM";Q;"BYTES, CODIGO";E
60 PR#3:EXIT
70 PR#0
```

### 10B.4 Programa, matriz e binário (aspas/expressão = pendrive, nome nu = fita)

Sem `PR#3`/`PR#4`, as aspas distinguem o pendrive da fita legada:

```basic
SAVE "NOME.BAS"
LOAD "NOME.BAS"
SAVE* AB,"ARQ.BIN"
LOAD* AB,"ARQ.BIN"
TLOAD "JOGO.BIN"
TSAVE "ARQ.BIN",endereço,tamanho
```

- `SAVE "NOME.BAS"`/`LOAD "NOME.BAS"` gravam/leem o programa no
  diretório atual, fechando os dois arquivos sequenciais antes. O
  `LOAD` abre/valida antes de apagar o atual; erro preserva programa
  e variáveis e não para.
- **Nome por expressão string**: `SAVE`/`LOAD` e, depois da
  vírgula, `SAVE*`/`LOAD*` aceitam expressão string no lugar do
  literal (`SAVE A$`, `SAVE "PROG"+".BAS"`, `LOAD N$`,
  `SAVE* AB,M$`, funções `CHR$`/`MID$`/`LEFT$` etc.), em todos os
  contextos: programa, abertura `PR#3`/`PR#4`, diretório
  (`SAVE D$` com `D$="/PASTA"`, `LOAD N$` com `N$=".."`) e
  matriz. Como após `SAVE`/`LOAD` o tokenizador copia o resto da
  linha cru, o bootstrap retokeniza a expressão para `$0200` e a
  avalia pelo FRMEVL do banco 0 via gate, valida o nome 8.3 e
  libera o descritor temporário. Nome avaliado inválido/vazio/
  longo não para o BASIC (`PEEK(240)` = 0; código 6 arquivo, 8
  diretório/caminho); expressão não-string dá `?TIPO INCOMPATIVEL ERRO` sem operar;
  lixo ou `:` após a expressão dá `?SINTAXE ERRO` sem operar (o comando
  encerra a linha, como sempre).
- Sem aspas e sem expressão, `SAVE`/`LOAD`/`SAVE*`/`LOAD*`/`TLOAD`
  continuam fita legada, inalterados (`SAVE AB` é fita, `SAVE A$`
  é pendrive). `SAVE*`/`LOAD*` com aspas ou expressão são pendrive não
  sequenciais e fecham os dois arquivos antes, qualquer que seja o
  `PR#`.
- `TLOAD "NOME"` é pendrive; exige cabeçalho de bloco com início `$0100`,
  valida tamanho, não sobrescreve o driver e executa em `$0200`.
  Fecha os dois arquivos antes. Inexistente: não para, código 2.
- `TSAVE "NOME",endereço,tamanho`: sempre pendrive com aspas; fecha os dois
  arquivos antes. Endereço e tamanho são **expressões numéricas**.
  Grava cabeçalho início/fim + dados (compatível com `TLOAD` se o
  endereço for `$0100`). Valida tamanho > 0 e
  `endereço+tamanho <= $C000` sem wrap; fora disso, `?PARAMETRO INVALIDO ERRO`.
  Reconhecimento por nome no despacho do `LET` (o tokenizer produz
  `T` + token `SAVE`, sem token novo): variável `T` e `CIRCLE` não
  quebram. `TSAVE` deve ser o último comando da linha; `:` após os
  argumentos dá `?SINTAXE ERRO`.
- Formato de bloco programa/matriz/`TLOAD`/`TSAVE`/binário:
  cabeçalho de 4 bytes (início LE, fim LE) + dados, mesmo conteúdo do
  bloco de fita, sem nome/líder. Programa é a imagem tokenizada
  `TXTTAB..VARTAB-1`.
- Nomes 8.3 maiúsculos; minúsculas são normalizadas. Nome inválido dá
  `?SINTAXE ERRO`.

### 10B.5 Diretório e subdiretórios

```basic
LIST ""
LIST "*"
SAVE "/PASTA"
LOAD "/PASTA"
LOAD ".."
```

- `LIST ""`/`LIST "*"`/`LIST "*.*"` lista tudo do diretório
  corrente, distinguindo subdiretórios com `<DIR>`, sem listar
  `.`/`..`. Filtro `*`/`?` por componente 8.3 sem caixa
  (`LIST "*.BAS"`, `LIST "PROG?.TXT"`, `LIST "JOGO*"`; sem ponto
  qualquer extensão, `"PROG."` só sem extensão, `".BAS"` inválido);
  nome exato sem curinga é consulta silenciosa, sem imprimir em
  nenhuma saída sob qualquer `PR#` (sem extensão é o arquivo sem
  extensão). Literal ou expressão; padrão inválido literal `?SINTAXE ERRO`,
  em expressão registra código. Destino da listagem com filtro:
  tela (`PR#1` só impressora, `PR#2` ambos, `PR#3`/`PR#4`/`PR#5`
  tela), execução continua após `:`, tamanho acima de 64 KiB em
  decimal exato de 32 bits. Preserva abertos/cwd/`PR#` e grava os
  contadores compartilhados (10B.6). O `LIST` numérico continua
  sendo o do BASIC (e, com `PR#3`/`PR#4` e arquivo de saída aberto
  naquele `PR#`, grava no arquivo; com `PR#5`, envia pela serial).
- Sem `PR#3`/`PR#4`: `SAVE "/NOME"` cria o subdiretório `NOME` no
  atual, sem entrar; se já existir arquivo ou diretório com o nome,
  código 5, sem parar. `SAVE ".."` dá `?SINTAXE ERRO`. `LOAD "/NOME"` entra no
  subdiretório (não abre arquivo); inexistente, código 2 e atual
  inalterado; se `NOME` é arquivo, código 8 e atual inalterado.
  `LOAD ".."` sobe ao pai; na raiz, código 8, sem parar, atual
  inalterado. Criar/entrar em diretório fecha os dois arquivos
  sequenciais antes.
- Um nível por vez: `LOAD "/PASTA/ARQ.TXT"` dá `?SINTAXE ERRO`. Nome de
  diretório é 8.3; caminho atual máximo de 34 caracteres, entrar além
  disso dá código 8. Falha ao navegar para o caminho guardado reseta
  o atual para a raiz e dá código 8.
- Operações pendrive comuns (programa sem `PR#3`/`PR#4`, sequencial,
  `TSAVE`/`TLOAD`, matriz, `LIST`) usam o diretório atual;
- No CH376S: `SET_FILE_NAME` sem barra resolve no diretório atual do
  chip e com `/` inicial na raiz; como cada operação faz mount, o
  driver guarda o caminho e navega nível a nível com `FILE_OPEN` em
  diretório (status `$41`). `DIR_CREATE` é `$40`; o driver pré-checa
  existência com `FILE_OPEN` para dar o código 5 em vez de reabrir o
  existente. Para os dois arquivos sequenciais, o driver guarda nome,
  modo e posição de cada um e reabre + seek ao alternar de `PR#`,
  porque o chip mantém um único arquivo aberto por vez.

### 10B.6 Resultado, erro e quantidade por PEEK — erro de pendrive não para o BASIC

- **`PEEK(240)` (`$00F0`) = resultado/contador único de arquivos.**
  Sucesso de operação de arquivo: `1`. Falha/não encontrado: `0`.
  LIST string: entradas que casaram, saturando em 255 (diretório
  conta, soma 0); nome exato: 1 se existe, 0 se não. `FRE(1)`
  grava a contagem do diretório corrente saturada e `FRE(5)` só lê
  este contador; outras operações de pendrive sobrescrevem com 1/0, logo
  `FRE(5)` é significativo logo após LIST/`FRE(1)`. `INPUT` de
  campos com sucesso: `1`; EOF/erro/sem arquivo: `0`. `INPUT A$,n`:
  quantidade de bytes lida (0–255).
- **`PEEK(241)` (`$00F1`) = código de erro**:

| Código | Significado |
|---|---|
| 0 | sem erro |
| 1 | sem pendrive/chip/driver |
| 2 | não encontrado (inclusive nome exato do LIST string) |
| 3 | sem arquivo aberto ou modo errado (inclusive slot vazio no `EXIT 3`/`EXIT 4`) |
| 4 | EOF ou campo de `INPUT` inválido/longo |
| 5 | já existe (inclusive destino de `COPY`/`MOVE`/`RENAME`, nunca sobrescrito) |
| 6 | arquivo inválido/tamanho/cabeçalho; quantidade negativa no `INPUT A$,n`; aberto/em uso em `KILL`/`RENAME`, slot aberto em `COPY`/`MOVE`, padrão inválido em expressão |
| 7 | erro genérico de leitura/escrita/timeout/fechamento |
| 8 | diretório/caminho inválido, sem pai, não é diretório, caminho longo demais, diretório não vazio, `RENAME` entre diretórios, limite do `FRE(4)` |

- **Contador de bytes de 32 bits compartilhado**:
  `PEEK(242)`/`PEEK(243)` (`$00F2`/`$00F3`) são os 16 bits baixos e
  `PEEK(469)`/`PEEK(470)` (`$01D5`/`$01D6`) os altos; total =
  `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))`. LIST
  com filtro grava a soma dos tamanhos casados, nome exato grava o
  tamanho do arquivo (0 se não existe ou é diretório), `FRE(3)`
  grava os bytes livres do pendrive, `COPY`/`MOVE` gravam o tamanho
  copiado/movido e as leituras gravam os bytes lidos (no
  `INPUT A$,n`, a quantidade efetiva, teto 255). Ler os PEEKs
  mostra o último valor gravado. Os endereços altos nascem 0 no
  boot das ROMs A e B, sem colidir com o bip 244 nem com a sombra
  de vídeo 245/246.

Erros de pendrive **não param o BASIC**: apenas atualizam os contadores e
a execução continua na próxima instrução (o resto da linha após o
comando que falhou é pulado até `:` ou fim, ciente de aspas). Cada
operação de pendrive atualiza os endereços, inclusive o `EXIT` ao fechar —
capture o resultado antes de fechar se ele importar. `EXIT` com
erro ao fechar: `PEEK(240)=0`, `PEEK(241)=7`, sem parar, tentando o
segundo arquivo quando os dois fecham. `CLEAR2`/`COLUMN` ativam das rotinas
incorporadas na ROM: sem carga, sem arquivo e sem
erro por tamanho de RAM — a ROM B só existe na PL48, com 48 KiB
sempre presentes. Erros de sintaxe `?SINTAXE ERRO` e de
parâmetro `?PARAMETRO INVALIDO ERRO` continuam parando, como no BASIC original. `DEBUG` é
o monitor integral do banco 0 (fecha os dois arquivos antes); não é
operação de pendrive.

Limites do desenho: operação de pendrive não sequencial fecha os dois
arquivos, sem suspensão/retomada (LIST string, `FRE(1)`/`FRE(3)`/
`FRE(4)`, `KILL`/`RENAME` e `CLEAR2`/`COLUMN` preservam os
abertos); campo de `INPUT` até 79 caracteres; caminho atual até
34 caracteres, um nível de diretório por comando; `FRE(4)` com
caminho até 255 caracteres e até 255 subdiretórios por diretório;
`TSAVE` é o último comando da linha e `SAVE`/`LOAD` consomem o
resto da linha;
cold/reset pode perder buffer de escrita não
gravado (flush ao encher o buffer, em LF e no fechamento; warm fecha
os dois arquivos); buffers em `$0280–$02FF` podem ser corrompidos por
`TLOAD`/`POKE` nessa área; escrita direta na porta `$0A` fora do gate
troca o banco sem as proteções da travessia.


### 10B.7 KILL, RENAME, COPY, MOVE e FORMAT

Tokens `$E9` `KILL`, `$EA` `RENAME`, `$EB` `COPY`, `$EC` `MOVE` e
`$EF` `FORMAT`, palavras reservadas das ROMs A, B e C (sem o
hardware de armazenamento, reconhecidas e falhando pela
limitação), expansão no LIST/EDIT correta. Sintaxe com nome literal entre aspas ou
expressão string, como `SAVE`/`LOAD`, e `:` encadeia:

```
KILL "ARQ.TXT"                  apaga arquivo do diretório corrente
KILL "/JOGOS"                   apaga diretório vazio (da raiz)
KILL "SUB"                      apaga subdiretório vazio do corrente
RENAME "VELHO.TXT","NOVO.TXT"  renomeia no diretório corrente
RENAME "/DIR/A.TXT","/DIR/B.TXT"  mesmo /DIR/ nos dois lados
COPY "ORIGEM.TXT","COPIA.TXT"  copia no diretório corrente
COPY "ARQ.TXT","/JOGOS/ARQ.TXT"   copia para o subdiretório
MOVE "ARQ.TXT","/JOGOS/ARQ.TXT"   move para o subdiretório
MOVE "/JOGOS/ARQ.TXT","ARQ.TXT"   move de volta
```

Nome sem barra é do diretório corrente; `/NOME` é entrada na raiz;
`/DIR/NOME` é do subdiretório `DIR` da raiz (um nível, sem
multinível). Componente 8.3 (nome 1–8, ponto opcional, extensão
1–3, letras/dígitos/`_`/`-`/`$`, minúsculas sobem), sem curinga.
Literal inválido dá `?SINTAXE ERRO`; expressão inválida registra código sem
parar o BASIC; tipo errado dá `?TIPO INCOMPATIVEL ERRO`.

Regras: destino existente **nunca** é sobrescrito em
COPY/MOVE/RENAME (código 5, nada feito; origem igual ao destino
também é 5). KILL/RENAME recusam arquivo aberto num slot (código
6) e o próprio diretório corrente (6); KILL de diretório não vazio
é recusado (8). COPY/MOVE exigem `FRE(2)=0` (slot aberto: código
6, sem tocar em nada) e usam os dois slots internamente,
devolvendo-os fechados (`FRE(2)=0` ao fim); MOVE no mesmo
diretório é renomear (arquivo ou diretório), entre diretórios é
copiar e apagar a origem; RENAME entre diretórios diferentes é
código 8 (use MOVE); COPY/MOVE de diretório entre diretórios é
código 8. Falha no meio do COPY/MOVE: destino parcial apagado
quando possível, código 7, e a origem do MOVE só é apagada após a
cópia completa (se apagar a origem falhar depois de copiar, código
7 e os dois arquivos existem). Diretório corrente, canal `PR#`
ativo e arquivos abertos são preservados ao fim, inclusive em erro
(fechamento temporário + reabertura com seek, como no FRE). Erro
nunca para o BASIC: `PEEK(240)=1` sucesso/`0` erro e código em
`PEEK(241)` (0 ok, 1 sem pendrive/chip, 2 não encontrado, 5 já
existe, 6 inválido/em uso, 7 genérico/timeout, 8
diretório/caminho). COPY/MOVE gravam o tamanho copiado/movido no
contador de bytes; KILL/RENAME não mexem nele. Frame de 360 B na
pilha do chamador; arquivo maior que 64 KiB e tamanho zero
suportados.

**FORMAT** (token `$EF`): `FORMAT`, `FORMAT "ROTULO"` ou
`FORMAT A$` formata o pendrive de verdade, por setor bruto. Rótulo
opcional de até 11 caracteres; sem rótulo/`""` = `MC1000`.
Confirmação S/N antes de apagar: cancelar = código 6 sem apagar;
sem mídia = código 1 sem prompt; arquivo aberto = código 6 sem
prompt; rótulo literal inválido/longo = `?SINTAXE ERRO`, em
expressão = código 6, número = `?TIPO INCOMPATIVEL ERRO`. Tipo de
FAT pelo tamanho: 8 MiB a ~16 MiB FAT12, acima até 2 GiB FAT16,
acima de 2 GiB até 32 GiB FAT32 com a capacidade inteira e, acima
de 32 GiB, partição FAT32 limitada a 67.106.816 setores (32 GiB
menos 1 MiB). Capacidades do `B_EXT` 1.1: `$1F` (bit 0 = pendrive,
bit 4 = FORMAT real).

### 10B.8 FRE(1)–FRE(5) e EXIT [N]

**FRE.** Sintaxe `FRE(expressão)`, sempre com parênteses e
argumento (`FRE 0` e `FRE()` dão `?SINTAXE ERRO`); o argumento pode ser
expressão. Só os valores numéricos exatos 1–5 são especiais (grupo de
armazenamento A/B/C); `FRE(0)` (memória livre para programa e variáveis),
`FRE("")` (strings) e qualquer outro numérico mantêm o
comportamento histórico. Com `CLEAR2`, argumento inteiro também
serve; o resultado é sempre float.

| Chamada | Resultado |
|---|---|
| `FRE(1)` | arquivos regulares no diretório corrente, sem recursão; grava a quantidade em `PEEK(240)` saturando em 255, devolve a exata |
| `FRE(2)` | slots `PR#3`/`PR#4` com arquivo aberto: 0, 1 ou 2; não acessa o pendrive |
| `FRE(3)` | bytes livres no pendrive (setores livres × 512; float arredonda acima de 16.777.216); grava o exato no contador de bytes, zerado em erro |
| `FRE(4)` | arquivos regulares de todo o pendrive, recursivo; caminho ≤255 e ≤255 subdiretórios/diretório, acima -1 código 8 |
| `FRE(5)` | arquivos da última consulta do LIST string; só lê `PEEK(240)`, sem acessar o pendrive nem alterar contadores; depois de `FRE(1)`, é o total do diretório corrente saturado em 255 |

Erro ou sem pendrive em `FRE(1)`/`FRE(3)`/`FRE(4)`: resultado -1,
código em `PEEK(241)`, `PEEK(240)=0`, BASIC não para. No sucesso,
`PEEK(241)=0` e `PEEK(240)=1`, exceto `FRE(1)` (quantidade
saturada) e `FRE(5)` (inalterado). Preservação: fechamento
temporário + reabertura com seek, sem perturbar abertos, cwd,
`PR#`, variáveis nem `FRE(0)`. Implementação: gancho `JP $E95F` em
`$E605` para stub de gate de 6 B (`$E95F`–`$E964`), despachando
para `drv_fre` no banco 2; o não-especial volta pelo `gate_tail`
para `$E608` com a pilha idêntica à da entrada, logo `FRE(0)` mede
o SP exato (47.382 boot / 47.370 CLEAR2).

**EXIT [N].** Sintaxe `EXIT`, `EXIT 0`, `EXIT 3`, `EXIT 4`, com `N`
expressão numérica sem parênteses e truncamento (`EXIT 3.9` fecha
o do `PR#3`; com `CLEAR2`, `EXIT AB%`/`AB!` também serve; `:` após
o parâmetro encadeia). Na A/original, `EXIT N` continua `?SINTAXE ERRO`.
Fecha com flush e atualização de tamanho, inclusive o arquivo que
não é o aberto no CH376S no momento. Parse no `exit_hook` do banco
1 (`$D1B4`), modo em `$00DF` (0/3/4 ou 255 sem parâmetro) e
`cmd_exit` no driver do banco 2.

| Forma | Fecha | Canal resultante | Fluxo |
|---|---|---|---|
| `EXIT` sob `PR#3`/`PR#4`/`PR#5` | os dois | volta ao `PR#0` (sob `PR#5`, a serial desliga) | continua, programa/variáveis preservados |
| `EXIT` sob `PR#0`/`PR#1`/`PR#2` | os dois | `PR#0` | warm reset completo, programa preservado |
| `EXIT 0` (qualquer `PR#`) | os dois | sob `PR#3`/`PR#4` volta ao `PR#0`; sob `PR#0`/`PR#1`/`PR#2`/`PR#5` preserva | continua, sem warm |
| `EXIT 3` / `EXIT 4` | só o slot | volta ao `PR#0` só se o ativo era o slot fechado; nos demais preserva | continua, sem warm |

Erros: fora de 0/3/4 `?PARAMETRO INVALIDO ERRO`; string `?TIPO INCOMPATIVEL ERRO`; `EXIT(N)` e lixo após o
parâmetro `?SINTAXE ERRO` — nada fecha e o canal não muda. Slot vazio em
`EXIT 3`/`EXIT 4`: `PEEK(240)=0`, código 3, BASIC continua.
`EXIT`/`EXIT 0` sem nenhum aberto é sucesso. Erro de fechamento:
código 7 sem parar, tentando o segundo arquivo quando aplicável;
slots limpos mesmo com erro (`FRE(2)` reflete). Exemplos validados:
fechar só a saída (`SAVE "RELAT.TXT"`, `EXIT 3`), cópia com os dois
slots e `EXIT 0` ao fim conferindo `FRE(2)`, retirada do pendrive
(`EXIT 0` + `IF FRE(2)=0`), canal em variável (`C=3:EXIT C`),
fechar um sem interromper o outro (`EXIT 3` com leitura no
`PR#4`), `EXIT 1`/`EXIT 5` `?PARAMETRO INVALIDO ERRO`, `EXIT(3)` `?SINTAXE ERRO`, slot vazio
código 3.

### 10B.9 B_EXT — despachante único

Um único stub de gate de 6 bytes no banco 0, em **`$C14E`**
(fragmento residente `frag_init2`, endereço estável, extensão só
da B): `CALL $C14E` com **A = número da função**, só com o banco 0
paginado, como os vetores avulsos. O despachante mora no banco 1
(seção tokext, `bext_dispatch` `$D1ED`) e roteia para os wrappers:
pendrive e texto no banco 2, E/S no próprio banco 1 (mailbox) e inteiros
no banco 3 (a troca para o banco 3 vai por trampolim RAM
`$00D2`–`$00EF`, pois o `gate_b3` não mora no bloco comum; destrói
a sombra). Parte compatível intocada: 33 vetores `$C000`–`$C060`, 6
vetores avulsos, tokens `$80`–`$EF`, `PEEK`, `FRE(0)`
47.382/47.370, bloco comum 95/97 idêntico nos bancos.

**Detecção segura** (não chamar às cegas — na A/original `$C14E` é
código comum): conferir os bytes-assinatura do stub antes do
primeiro uso, com o banco 0 paginado: `$C14E` = `CD A5 FF lo hi C9`
(`CALL gate_b1`/`DW` despachante/`RET`), com o `DW` apontando para
a área tokext do banco 1 (`$D000`–`$F1BC`; hoje `$D1ED`, bytes
`CD A5 FF ED D1 C9`). Receita em LM: ler os 6 bytes, exigir
`CD A5 FF` nos três primeiros, `C9` no último e o alvo na faixa;
só então `CALL $C14E`.

**Convenções únicas.** Retorno **A = status**, 0 = ok, no padrão de
códigos de arquivo existente (1 sem pendrive/chip, 2 não encontrado/fim de
enumeração, 3 sem arquivo/modo errado/sem enumeração/sem COLUMN,
5 já existe, 6 argumento inválido/em uso/função desconhecida, 7
genérico/timeout, 8 diretório/caminho); nunca para o BASIC. Slot
pendrive **1/2 = PR#3/PR#4**, estado compartilhado e coerente com o
BASIC (mesmas estruturas `file1`/`file2`, `cwd_path`, `cur_file`):
arquivo aberto via B_EXT conta em `FRE(2)`, fecha com
`EXIT`/`EXIT N` e vice-versa; `PRINT`/`INPUT` do BASIC e
ler/gravar bloco veem o mesmo offset/buffer de escrita/pushback/
EOF; cwd compartilhado. Funções de arquivo atualizam
`PEEK(240)`/`PEEK(241)` e ler/gravar também o contador de bytes
`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)` (bytes
transferidos; `$1D` grava os bytes livres, `$21`–`$25` como nos
comandos BASIC). Nomes são ASCIIZ 8.3 em RAM, validação completa
(nome 1–8, ponto opcional, extensão 1–3, letras/dígitos/`_`/`-`/`$`,
minúsculas normalizam, sem barra, exceto `$21`–`$25`, que aceitam
caminho `"NOME"`/`"/NOME"`/`"/DIR/NOME"` e padrão com `*`/`?`);
buffers validados para não escrever em ROM (fim ≤ `$C000`).
Destruídos, salvo as saídas da tabela: faixa de arquivos `AF/BC/DE/HL/IX`,
texto `AF/BC/DE/HL`, inteiros `AF/AF'/BC/DE/HL/IX`, E/S `A/C/D/F`;
`IY` sempre preservado. **`$26`/`$27` reservados pendrive** (retornam
6). `$21`–`$25` reusam os núcleos dos comandos
KILL/RENAME/COPY/MOVE/LIST string (mesmas regras, códigos e
preservação; frame de 360 B na pilha do chamador).

| Nº | Função | Entrada | Saída (além de A=status) |
|---|---|---|---|
| `$00` | info/versão/capacidades | — | versão 1.1, D = capacidades `$1F` (bit0 pendrive, 1 E/S, 2 texto, 3 inteiros, 4 `FORMAT` real), HL = `$C14E` |
| `$10` | Arquivo abrir leitura | B=slot, HL=nome | fecha o anterior do slot; falha: slot fechado e PR# dele volta ao 0 |
| `$11` | Arquivo abrir escrita (cria/trunca) | B=slot, HL=nome | idem `$10` |
| `$12` | Arquivo ler bloco | B=slot, HL=buffer, DE=bytes | BC=lidos (menor = EOF, 0 = EOF); pushback/EOF coerentes |
| `$13` | Arquivo gravar bloco | B=slot, HL=buffer, DE=bytes | BC=gravados; buffer do `PRINT` descarrega antes, na ordem |
| `$14` | Arquivo fechar slot | B=slot | vazio: 3; PR# ativo do slot volta ao PR#0 |
| `$15` | Arquivo fechar os dois | — | sem nenhum: sucesso; PR#3/PR#4 ativo volta ao PR#0, PR#5 preservado |
| `$16` | Arquivo seek | B=slot, HL=offset baixo, DE=offset alto | HL/DE=posição efetiva (limitada ao tamanho; `$FFFFFFFF` = fim/append); descarrega escrita, descarta pushback/EOF |
| `$17` | Arquivo posição/tamanho | B=slot, HL=buffer 8 B | `[posição32][tamanho32]` little-endian (posição lógica) |
| `$18` | Arquivo enumerar primeiro | HL=buffer 32 B | registro FAT cru (0–7 nome, 8–10 ext, 11 atributo, 28–31 tamanho); pula `./../`apagado/LFN/volume; fim: 2 |
| `$19` | Arquivo enumerar próximo | HL=buffer 32 B | idem; sem enumeração ativa: 3. Enumeração cai com qualquer outra operação de pendrive do BASIC/B_EXT (exceto `$19`/`$20` e faixas não-pendrive); arquivo aberto é gravado/fechado temporário e reaberto com seek na próxima operação de slot |
| `$1A` | Arquivo apagar arquivo | HL=nome | aberto num slot: 6 (em uso); diretório: 8; inexistente: 2; demais abertos preservados |
| `$1B` | Arquivo criar diretório | HL=nome | sem entrar; já existe: 5; abertos/cwd preservados |
| `$1C` | Arquivo entrar em diretório | HL=nome, `".."` ou `"/"` | trocar fecha os dois (como `LOAD "/NOME"`), inclusive na falha após o fechamento; `".."` na raiz: 8 sem fechar; `"/"` já na raiz: sucesso sem fechar |
| `$1D` | Arquivo bytes livres | — | HL=baixo, DE=alto (u32 exato, setores×512); grava o contador de bytes (zerado em erro); erro: HL/DE=0 |
| `$1E` | Arquivo contagem no diretório corrente | — | HL/DE=u32 (arquivos regulares, sem recursão); grava `PEEK(240)` saturado em 255, como o `FRE(1)` |
| `$1F` | Arquivo contagem recursiva | — | HL/DE=u32 (todo o pendrive) |
| `$20` | Arquivo slots abertos | — | C=0–2, D=modos (bits0–1 slot1, bits2–3 slot2; 1 escrita, 2 leitura); não acessa o pendrive nem invalida a enumeração |
| `$21` | Arquivo KILL | HL=caminho ASCIIZ | arquivo ou diretório vazio, como o comando KILL |
| `$22` | Arquivo RENAME | HL=origem, DE=destino (caminhos ASCIIZ) | mesmo diretório, como o comando RENAME |
| `$23` | Arquivo COPY | HL=origem, DE=destino | exige slots fechados, como o comando COPY; grava o contador de bytes |
| `$24` | Arquivo MOVE | HL=origem, DE=destino | como o comando MOVE |
| `$25` | Arquivo consulta LIST | HL=padrão ASCIIZ com `*`/`?` ou nome exato | sem imprimir; C=quantidade saturada, contadores `PEEK(240)`/`PEEK(241)`/bytes como no LIST string (exato não encontrado: A=2) |
| `$28` | E/S por registradores | B=função mailbox 0–21 ou `$FF` GETKEY, C=arg, D=arg2 | A=res da mailbox (0 ok, 1 timeout/sem dado, 2 erro, 3 argumento inválido, 4 fila cheia), C=val, D=val2 (`$FF`: A=0, C=tecla, D=0); B/E/HL/IX/IY preservados; células da mailbox escritas/lidas como no uso direto (baud/serial/PS/2/Centronics avançada) |
| `$30` | texto COLUMN 80 | — | mono 64×32; já mono: nada |
| `$31` | texto COLUMN 32 | — | colorido 32 colunas, mesma semântica do comando (do mono via GR6; em GR/GR6 ativa; em TEXT/HGR caminho original `$D50D` sem ativar grade) |
| `$32` | texto desligar | — | volta ao TEXT (`deactivate`), sem limpar VRAM nem HOME; já desligado: sucesso |
| `$33` | texto cursor ler | — | B=linha, C=coluna, D=linhas, E=colunas; sem COLUMN: 3 |
| `$34` | texto cursor posicionar | B=linha, C=coluna | fora da grade: 6 sem mover; sem COLUMN: 3 |
| `$40`–`$44` | inteiros somar/subtrair/multiplicar/dividir/resto | HL=destino, DE=operando A, BC=operando B (4 B little-endian, RAM ≤ `$BFFC`, destino pode sobrepor) | resultado gravado e em DE=baixo/BC=alto, HL=destino; carry=overflow com sinal (resultado módulo 2³²); divisão trunca p/ zero, resto com sinal do dividendo; por zero: 6, destino inalterado, DE/BC=0 |
| `$45` | inteiros comparar | DE=A, BC=B | B=-1/0/1, C=0, DE/BC com sinal estendido; nada gravado |
| `$46` | inteiros negar | HL=destino, DE=A | idem `$40` (overflow só `INT_MIN`) |

Inteiros são independentes do CLEAR2/FAC/TYPE (quadro de 24 B na
pilha do chamador; nada do BASIC é tocado). `$1D`–`$1F` reusam o
núcleo/preservação do `FRE(3)`/`FRE(1)`/`FRE(4)` (fechamento
temporário + reabertura com seek, cwd/PR#/variáveis intactos), com
resultado u32 exato em registradores em vez de float (frame de
320 B na pilha do chamador, como no FRE).

Exemplo em LM — abrir `DADOS.BIN` para leitura no slot 1, carregar
um bloco de 256 bytes para `$6000` e fechar (detecção da
assinatura já feita, banco 0 paginado):

```asm
        LD   A,$10        ; abrir leitura
        LD   B,1          ; slot 1 = PR#3
        LD   HL,NOME
        CALL $C14E
        OR   A
        JR   NZ,ERRO      ; A = status
        LD   A,$12        ; ler bloco
        LD   B,1
        LD   HL,$6000     ; buffer em RAM
        LD   DE,256
        CALL $C14E
        OR   A
        JR   NZ,ERRO
        ; BC = bytes lidos (256, ou menos no EOF)
        LD   A,$14        ; fechar o slot
        LD   B,1
        CALL $C14E
ERRO:   RET               ; A guarda o status
NOME:   DB   "DADOS.BIN",0
```

## 11. Conta de espaço

32 bancos de 16.384 B = 524.288 B na flash SST39SF040, bloco comum
contado em cada banco. No banco 0, o bootstrap principal ocupa
934 B (folga 0) e o bloco comum **95 de 97 B**. Livres nos bancos
1–3: 9.326 + 1.640 + 12.770 = **23.736 B**. Os bancos 4–31 são
reserva segura (458.752 B), sem conteúdo executável vigente.

| Banco | Conteúdo | Bytes |
|---|---|---:|
| 0 | principal + `DEBUG` + residente/ganchos + vetores avulsos + stub `B_EXT` + bloco comum (95/97 usados) | 16.384 |
| 1 | E/S Centronics/RS-232/PS/2 + tokext (tokens novos, parse `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`/LIST string, `exit_hook`, despachante `B_EXT`, `gate_any`, tabela de nomes de erro) + bootstrap do armazenamento | — |
| 1 | livre (mais bloco comum duplicado) | 9.326 |
| 2 | driver de pendrive/CH376S (FRE/LIST/KILL/FORMAT/EXIT/faixa de arquivos do `B_EXT`) + texto `COLUMN`/`INPUT$`/`PUT$` XIP (2.300 B) | — |
| 2 | livre (mais bloco comum duplicado) | 1.640 |
| 3 | inteiros `CLEAR2` + inteiros de 32 bits do `B_EXT` | — |
| 3 | livre (mais bloco comum duplicado) | 12.770 |
| 4–31 | reserva segura (cabeçalho, padrão DI/NOP, retorno seguro, bloco comum) | 458.752 |
| **Total** | | **524.288** |

CRC32: imagem única `81496283`; bancos 0–3 `149438af`, `99fbf192`,
`304fe815`, `1a076367`; bancos 4–31 no capítulo 10B.1.

Dentro do banco 0, o espaço novo veio do padding original de 2.717
bytes de zeros em `$F563–$FFFF` e de código morto comprovado
reutilizado (sem chamadores na ROM, fora da tabela de saltos e da
tabela de despacho — por exemplo o JSTICK em `$CC2C–$CCB9`, helpers
de expressão em `$CF41–$CF75` com os helpers vivos de TEMPO/SOUND
preservados, bloco do editor em `$DB30–$DB3B` e entrada de erro
morta em `$EA18–$EA1C`); os vetores avulsos ocupam folgas de
fragmentos residentes/caudas mortas e o stub `B_EXT` o fragmento
`frag_init2` em `$C14E`. Patches no lugar (ganchos de 2–3 bytes
sobre instruções existentes) custam zero de espaço livre. Driver,
texto e inteiros não disputam esse orçamento: moram nos bancos 2 e
3, e é isso que permite inteiros exatos completos, texto em duas
grades e pendrive com todos os comandos presentes e sem ocupar RAM
do usuário.

## 12. Compatibilidade

- **Tokens novos `$E0–$EF`**: os 96 tokens originais estão
  inalterados e programas antigos tokenizam idênticos; as 16
  palavras são reservadas — variável chamada `CIRCLE`, `BEEP`,
  `INKEY$`, `KILL` etc. precisa ser renomeada. São as mesmas
  instruções nas ROMs A, B e C (mesmos tokens, sintaxe e
  semântica), com limitações só de hardware: sem o hardware de
  armazenamento ou de E/S da PL48, a instrução é reconhecida e
  falha pela limitação (na C, o grupo PL48 responde
  `?RECURSO INDISPONIVEL ERRO`), não como erro de sintaxe. O
  `B_EXT` em `$C14E` é só da B. As mensagens de erro desta ROM
  imprimem o nome por extenso em português; nas ROMs A e T, o
  código de duas letras — códigos internos iguais. O hook `JOB` do
  Ensjo é incompatível e deve ser removido: o `INKEY$` da ROM faz
  o papel sem hook.
- **Vetores avulsos**: os 6 vetores `JP` (`$CCB7`, `$D48F`, `$D4D9`,
  `$DB39`, `$F8A4`, `$FCFD`) são extensão A/B nos mesmos endereços
  — programa que os usa não roda na original. A tabela de saltos
  `$C000` mantém os 33 endereços nas três ROMs, com a única
  diferença de destino no `$C003`.
- **Compatibilidade com software da ROM A**: programas escritos para
  a ROM A sem usar extensões rodam iguais nesta ROM — mesmos tokens,
  tabela de saltos `$C000`, hooks, formato de programa, `PR#0/1/2`,
  `DEBUG`, warm `EXIT` e vetor `USR` livre; `CLEAR2`, `COLUMN`,
  `PR#3`/`PR#4`, `INPUT A$,n` e nome entre aspas (pendrive) funcionam como
  lá, com as rotinas incorporadas nos bancos 1–3. Divergências
  declaradas: `FRE(0)` 47.382 no boot/`COLUMN`/pendrive e 47.370 com
  `CLEAR2` (48 KiB sempre presentes); registradores alternativos são
  área de trabalho do gate; trampolins e estado em RAM de sistema
  conforme o capítulo 10B; nome sem aspas continua sendo o meio
  legado (`SAVE`/`LOAD` sem aspas), inalterado.
- **LM que chama código morto reutilizado quebra**: programas em
  linguagem de máquina que chamem diretamente as áreas reutilizadas
  pelo residente (por exemplo `$CC2C`, `$CF41–$CF75`, `$DB30`,
  `$EA18`) encontram ganchos do residente, não as rotinas mortas
  originais. Nenhum comando BASIC e nenhum vetor da tabela `$C000` é
  afetado. Corpos originais substituídos por trampolim (impressora,
  bip, shape, COLOR etc.) continuam na ROM como código órfão, mas não
  são API: chame pelos vetores/endereços documentados.
- **VRAM expandida de 8 KiB não é emulada no MAME4droid**: no driver, a
  VRAM é só `$8000–$97FF`; `$9800–$BFFF` é RAM da PL48. Nenhuma rotina
  incorporada depende dos últimos 2 KiB da VRAM expandida.
- **Sem BREAK durante a carga** pelo meio legado, como no `LOAD`
  original: abortar é reset; nome errado é pulado e a busca repete
  com a mensagem de rebobinar. A ativação de `CLEAR2`/`COLUMN` não
  envolve carga nenhuma.
- Sequências AY próprias ainda precisam de `DI` para atomicidade (a IRQ
  termina com o reg 7 selecionado) e de reconfigurar a direção do reg 7
  após varredura de teclado. `LD A,I` chamado de dentro de handler de
  IRQ trata como "EI" (igual ao comportamento original sempre-EI).
- **Paginação e pendrive**: todos os comandos presentes — `DEBUG` integral no
  banco 0, E/S + tokext/`B_EXT` + bootstrap do armazenamento no banco 1, driver e
  texto no banco 2, inteiros no banco 3, bloco comum
  `$FF9F–$FFFF` idêntico nos bancos e troca pela porta `$0A`
  (latch de 5 bits, 0–31; bancos 4–31 reserva segura)
  só pelo gate (DI/EI, registradores alternativos). Driver, texto e
  inteiros executam da ROM; os buffers de trabalho em `$0280–$02FF` e
  o estado em RAM de sistema (10B.1) podem ser corrompidos por
  `POKE`/`TLOAD` nessas áreas, e retorno ao BASIC após jogo não é
  garantido. Operação de pendrive não sequencial e `DEBUG` fecham os dois
  arquivos sequenciais antes, exceto LIST string,
  `FRE(1)`/`FRE(3)`/`FRE(4)`, `KILL`/`RENAME` e `CLEAR2`/`COLUMN`,
  que preservam os abertos; erro de pendrive não para o BASIC e fica nos
  contadores `PEEK(240)`/`PEEK(241)`/bytes de 32 bits. Escrever
  direto em `$0A` fora do gate, ou usar os registradores
  alternativos esperando que sobrevivam a uma operação de pendrive, quebra a
  travessia.
- A listagem do Apêndice A é desmontagem anotada do núcleo comum, não
  o fonte original da CCE (que não é público completo): rótulos de
  rotina são nomes prováveis conferidos no código, e trechos
  órfãos/mortos são marcados como tal. Os fontes vigentes do
  residente, bootstrap, driver, texto e inteiros vão no pacote
  `pl48-incorporada-fontes.zip`.

## 13. Como conferir a imagem

Arquivos entregues com este manual:

| Arquivo | O que é |
|---|---|
| `manual-referencia-rom-mc1000b-incorporada.md` / `.pdf` | Este manual |
| `pl48-rom-b-512k.bin` | Imagem completa e única da ROM B: 512 KiB, 32 bancos de 16 KiB para a flash SST39SF040 inteira, cristal UART de 11,0592 MHz, bloco comum idêntico nos bancos |
| `pl48-incorporada-fontes.zip` | Fontes vigentes: residente, bootstrap, driver, texto, inteiros, transform/build e testes |

Conferência da imagem (524.288 bytes):

- `pl48-rom-b-512k.bin`: CRC32 `81496283`; SHA-256
  `03281748e8e616bb73867ae97c0f9d31550d626b9a860356c5a135222761eb35`;
  bancos 0–3, na ordem da flash: `149438af`, `99fbf192`,
  `304fe815`, `1a076367`; bancos 4–31 (reserva segura) no capítulo
  10B.1.
- Gravar a imagem inteira, do início ao fim da flash: o banco `n`
  fica no deslocamento `n × 16384`.
- O bloco comum `$FF9F–$FFFF` (últimos 97 bytes de cada banco, 95
  usados) é byte a byte idêntico nos bancos.
- Gravada na flash e com a PL48 encaixada, a máquina entra no
  banco 0: banner `MC-1000B CCE COLOR COMPUTER`, `47386 BYTES`,
  `FRE(0)` 47.382 sem programa (47.370 após o `CLEAR2`) e
  `PEEK(256)` = 57.

Como a listagem do Apêndice A foi gerada: descida recursiva com o
desmontador z80dis sobre o núcleo comum `$C000–$FFFF`, semeada pela
tabela de saltos, tabelas de despacho (comandos/funções/monitor),
IRQ, hooks e endereços de retorno empilhados, mais os rótulos reais
dos fontes das frentes de correção/gráficos e do residente; segunda
passada semeando clusters órfãos (corpos originais substituídos por
trampolim) para desmontá-los como código morto identificado; regiões
de dados forçadas como dados (tabelas, strings, fonte de dígitos,
constantes float, modelos de RAM, máscaras do CIRCLE, nome de
arquivo, tabela de vetores); byte inline após `CALL $DC11`/`$F40F`
tratado como dado; marca `[MC-1000A]` nos comentários por comparação
byte a byte com a ROM original — é o rótulo técnico da listagem para
"byte diferente do original" (no texto do manual, a marca é
**[MC-1000B]**). Nenhum trecho precisou de `DB` para forçar bytes:
código é instrução, dado é `DB`/`DW`/texto identificado, padding é
`DEFS`, e as 33 entradas sobrepostas de 1 byte viram `EQU` no topo
do fonte (o fluxo principal emite os bytes uma única vez; `JR` para
entrada sobreposta é emitido como `JR $±n` com o alvo nomeado no
comentário, porque o montador não calcula salto relativo para `EQU`
absoluto).

## Apêndice A — Listagem do núcleo comum `$C000–$FFFF` em assembly Z80

Listagem completa e comentada do **núcleo comum `$C000–$FFFF`** —
kernel, interpretador BASIC, gráficos, monitor `DEBUG` e as 25
correções — tal como executado a partir do banco 0. Na imagem
vigente, o banco 0 difere desta listagem nos fragmentos do residente,
nos ganchos de ativação/travessia, no gancho do `INKEY$` no primário
(`$E375`) e no seu stub de gate (`$F638`) — o corpo `prim_body`/
`inkey` (`$D171`/`$D187`) fica no banco 1, fora desta listagem
(capítulo 8.1) —, nos ganchos de `FRE` (`$E605`), `EXIT [N]`
(`exit_hook`), LIST string e `KILL`/`RENAME`/`COPY`/`MOVE`
(parse/tokext no banco 1, núcleo no banco 2), nos 6 vetores avulsos
de salto e no stub `B_EXT` em `$C14E` (despachante no banco 1) — e
nos stubs de erro `$F563` e na tabela de nomes de erro (banco 1),
no gate de teclado `FAST`/`SLOW`, no `print_hook` da grade
`PRINT`/`HOME` em gráfico e no bloco comum de troca
`$FF9F–$FFFF` (95 de 97 bytes, idêntico nos bancos); os
bancos 1 (bootstrap do armazenamento), 2 (driver de pendrive + texto) e 3 (inteiros) não
estão nesta listagem. Os fontes vigentes do residente, bootstrap,
driver, texto e inteiros vão no pacote `pl48-incorporada-fontes.zip`,
descritos nos capítulos 10, 10A e 10B. Endereços e bytes em cada
linha, rótulos significativos, chamadores, dados identificados como
`DB`/`DW`/texto e marca `[MC-1000A]` nos comentários dos bytes
diferentes da ROM original — rótulo técnico da listagem, mantido
como está; no texto do manual a marca é **[MC-1000B]**.

```asm
; =====================================================================
; MC-1000A - FONTE COMPLETO DA ROM em assembly Z80 (listagem antiga)
; ROM final: mc1000.ic17 ($C000-$DFFF) + mc1000.ic12 ($E000-$FFFF)
; CRC32 ic17 00b98df6, ic12 b244306a; imagem 16 KiB CRC32 ed217c6f
;
; Gerado por descida recursiva (z80dis) sobre a ROM final, com rotulos
; das rotinas conhecidas e dos fontes reais das frentes A/B/C, graficos
; e residente CLEAR2. Dados identificados como DB/DW/texto. Linhas com
; bytes diferentes da ROM original levam a marca [MC-1000A].
; Entradas sobrepostas (truque de 1 byte) viram EQU + comentario, pois
; o fluxo principal ja emite os bytes uma unica vez.
;
; Montagem (reproduz a ROM byte a byte):
;   z88dk-z80asm -b -o=mc1000a-rom.bin mc1000a-rom.asm
; Os primeiros 8192 bytes sao o ic17 e os ultimos 8192 o ic12.
; =====================================================================

; ----- variaveis de sistema / RAM (EQU; ver manual, cap. 2) -----
RST30_VEC        equ $0030
IRQ_VEC          equ $0038
VEC_BASE         equ $0070
INT_FLAG         equ $00CA
CLEAR2_RET       equ $00CB
PORT80_SHADOW    equ $00F5
COLOR_CUR        equ $00F6
CURSOR_SHOW_VEC  equ $00F7
CURSOR_HIDE_VEC  equ $00F9
CAS_START        equ $00FB
CAS_END          equ $00FD
CAS_THRESHOLD    equ $00FF
MUSIC_FLAG       equ $0103
PLAY_FLAG        equ $0104
MODE_FLAG        equ $0106
RANDOM           equ $0107
RECORD_PTR       equ $0109
RECORD_AREA      equ $010B
DLNG             equ $0113
KEY0             equ $011B
KEY0_COPY        equ $011C
KEY_PRESSED      equ $011D
KEY_HANDLED      equ $011E
JOB              equ $0120
SCORE_A          equ $0123
SCORE_B          equ $0124
COLLISION        equ $0125
COL80_FLAG       equ $012D
KEYSW            equ $012E
JOBM             equ $0130
VOICE1_STATE     equ $0139
VOICE2_STATE     equ $0142
VOICE3_STATE     equ $014B
AY_REG7_SHADOW   equ $0150
RECORD_COUNT     equ $0157
CAS_PAGE         equ $0158
LINE_START       equ $0159
CURSOR_POS       equ $015B
LCNT             equ $015D
SCREEN_END_LO    equ $015E
SNAM             equ $0163
SCREEN_END       equ $0165
VOICE1_PTR       equ $016D
VOICE3_BUSY      equ $0172
VOICE2_PTR       equ $0173
VOICE2_BUSY      equ $0178
VOICE3_PTR       equ $0179
VOICE1_BUSY      equ $017E
FILNAM_TLOAD     equ $017F
FILNAM           equ $018D
WIDTH_CUR        equ $0342
STACK_TOP        equ $0345
CUR_LINE         equ $0347
TXTTAB           equ $0349
INVERSE_FLAG     equ $0352
PALETTE          equ $0353
GFX_FLAG         equ $0354
TRO_FLAG         equ $0357
GFX_MODE         equ $0358
SLOW_FLAG        equ $0360
AUTO_FLAG        equ $0361
TMP32            equ $0362
ACC64            equ $0366
SIGNB            equ $036E
OPID             equ $036F
SAVBC            equ $0370
SAVHL            equ $0372
MUL64            equ $0376
CIRCLE_CX        equ $037A
CIRCLE_CY        equ $037B
CIRCLE_COX2      equ $037C
CIRCLE_COY2      equ $037D
CIRCLE_CXLIM     equ $037E
CIRCLE_CYLIM     equ $037F
CIRCLE_PLOT_PTR  equ $0380
OVFLIT           equ $038B
TYPE             equ $038C
PRINT_COL        equ $038E
ARRAY_FLAG       equ $038F
STRING_FLAG      equ $0390
MEMSIZ           equ $0392
FRETOP           equ $03A6
TEXT_PTR         equ $03AF
VARTAB           equ $03B7
ARYTAB           equ $03B9
STREND           equ $03BB
FAC              equ $03BF
FAC_EXP          equ $03C2
FAC_SIGN         equ $03C3
PRINT_BUF        equ $03C4
PROGRAM_START    equ $03D5
; V0..V29: JP destino, passo 3, de $0070 a $00C9
VEC_0             equ $0070
VEC_1             equ $0073
VEC_2             equ $0076
VEC_3             equ $0079
VEC_4             equ $007C
VEC_5             equ $007F
VEC_6             equ $0082
VEC_7             equ $0085
VEC_8             equ $0088
VEC_9             equ $008B
VEC_10            equ $008E
VEC_11            equ $0091
VEC_12            equ $0094
VEC_13            equ $0097
VEC_14            equ $009A
VEC_15            equ $009D
VEC_16            equ $00A0
VEC_17            equ $00A3
VEC_18            equ $00A6
VEC_19            equ $00A9
VEC_20            equ $00AC
VEC_21            equ $00AF
VEC_22            equ $00B2
VEC_23            equ $00B5
VEC_24            equ $00B8
VEC_25            equ $00BB
VEC_26            equ $00BE
VEC_27            equ $00C1
VEC_28            equ $00C4
VEC_29            equ $00C7


; ----- entradas sobrepostas / interior de dados (EQU; bytes emitidos no fluxo principal) -----
L_C0CC             equ $C0CC ; entrada sobreposta: INC DE
L_C0CD             equ $C0CD ; entrada sobreposta: LD SP,HL
L_CB91             equ $CB91 ; entrada sobreposta: EI
L_CC83             equ $CC83 ; entrada sobreposta: JR C,$CD02
L_D830             equ $D830 ; entrada sobreposta: PUSH HL
L_D84B             equ $D84B ; entrada sobreposta: LD E,$14
L_D84E             equ $D84E ; entrada sobreposta: LD E,0
L_D851             equ $D851 ; entrada sobreposta: LD E,$12
L_D854             equ $D854 ; entrada sobreposta: LD E,$22
L_D88C             equ $D88C ; entrada sobreposta: POP BC
L_DC41             equ $DC41 ; entrada sobreposta: DEC A
CMD_END_ENTRY      equ $DE21 ; entrada sobreposta: RET NZ
L_DE26             equ $DE26 ; entrada sobreposta: OR $FF
L_DFC1             equ $DFC1 ; entrada sobreposta: POP HL
CMD_REM            equ $DFC4 ; entrada sobreposta: LD C,0
L_E016             equ $E016 ; entrada sobreposta: POP DE
L_E1A3             equ $E1A3 ; entrada sobreposta: PUSH HL
L_E1BC             equ $E1BC ; entrada sobreposta: XOR A
CHECK_STRING       equ $E2C0 ; entrada sobreposta: SCF
OP_AND             equ $E3DA ; entrada sobreposta: XOR A
FIND_VAR           equ $E484 ; entrada sobreposta: XOR A
L_E54F             equ $E54F ; entrada sobreposta: PUSH HL
L_E550             equ $E550 ; entrada sobreposta: PUSH AF
L_E555             equ $E555 ; entrada sobreposta: ADD HL,DE
L_E5E3             equ $E5E3 ; entrada sobreposta: POP HL
L_E7D8             equ $E7D8 ; entrada sobreposta: LD A,(HL)
L_E8DA             equ $E8DA ; entrada sobreposta: LD C,0
OP_SUB_F           equ $EA95 ; entrada sobreposta: POP BC
L_EA96             equ $EA96 ; entrada sobreposta: POP DE
OP_MUL_F           equ $EBCD ; entrada sobreposta: POP BC
L_EBCE             equ $EBCE ; entrada sobreposta: POP DE
L_EC64             equ $EC64 ; entrada sobreposta: POP BC
L_EC65             equ $EC65 ; entrada sobreposta: POP HL
L_F047             equ $F047 ; entrada sobreposta: POP AF

        org $C000


; =====================================================================
; $C000  TABELA DE SALTOS PUBLICA (33 vetores JP; API p/ LM e modo de jogo)
; =====================================================================
JP_TABLE:         JP RESET                   ; $C000 C3 63 C0
API_EXIT:         JP warm_exit               ; $C003 C3 29 FD [MC-1000A]
API_KEY:          JP KEY                     ; $C006 C3 1B C3 <- $D104,$D17E,$D1CA,$DADC,$F3FA,$F4D8 +1
API_KEY_POLL:     JP KEY_POLL                ; $C009 C3 47 C3 <- $DD5A,$DDD7,$F3F6,$F5C3
API_PUTCHAR:      JP PUTCHAR                 ; $C00C C3 97 C8
API_CAS_NAME:     JP CAS_LOAD_NAME           ; $C00F C3 62 C1
API_CAS_SAVE:     JP CAS_SAVE                ; $C012 C3 B7 C4
API_CAS_DATA:     JP CAS_LOAD_DATA           ; $C015 C3 88 C1
API_PRINT_STR:    JP PRINT_STR               ; $C018 C3 DE C0
API_TLOAD:        JP TLOAD                   ; $C01B C3 54 C1
API_LINE_EDITOR:  JP LINE_EDITOR             ; $C01E C3 C9 DA
API_HOME:         JP HOME_INIT               ; $C021 C3 CE C7
API_IRQ:          JP IRQ_MUSIC               ; $C024 C3 5F C5
API_KEY_SCAN:     JP KEY_SCAN                ; $C027 C3 7F C3
API_MUL8:         JP MUL8                    ; $C02A C3 6E C4
API_DIV16_8:      JP DIV16_8                 ; $C02D C3 83 C4
API_VRAM_CLEAR:   JP VRAM_CLEAR              ; $C030 C3 61 CB
API_VRAM_FILL:    JP VRAM_FILL               ; $C033 C3 64 CB
API_DRAW_5LINES:  JP DRAW_5LINES             ; $C036 C3 6D CB
API_SCORE_SCREEN: JP SCORE_SCREEN            ; $C039 C3 7D CB
API_DRAW_NUMBER:  JP DRAW_NUMBER             ; $C03C C3 8A CB
API_DRAW_SCORE_NUM:JP DRAW_SCORE_NUM          ; $C03F C3 8D CB
API_DRAW_DIGIT:   JP DRAW_DIGIT              ; $C042 C3 AD CB
API_GAME_TOPIC:   JP GAME_TOPIC              ; $C045 C3 D5 CB
API_DELAY:        JP DELAY                   ; $C048 C3 0E C3
API_RECORD_SCREEN:JP RECORD_SCREEN           ; $C04B C3 95 CD
API_RECORD_ADD:   JP RECORD_ADD              ; $C04E C3 6E CE
API_SHAPE:        JP SHAPE_DRAW_ROM          ; $C051 C3 BA CC
API_SHAPE_COLL:   JP SHAPE_COLL_ROM          ; $C054 C3 D7 CC
API_DRAW_NUMBER2: JP DRAW_NUMBER2            ; $C057 C3 8F CB
API_PRN_SEND:     JP PRN_SEND                ; $C05A C3 CB C0
API_PRN_STATUS:   JP PRN_STATUS              ; $C05D C3 DA C0
API_BEEP:         JP BEEP                    ; $C060 C3 FC C0

; =====================================================================
; $C063  RESET FRIO [MC-1000A: JP cold_init $FD00, correcao #23; volta em $C068]
; =====================================================================
RESET:            JP cold_init               ; $C063 C3 00 FD <- $C000 [MC-1000A]
        defb $38,$00                          ; $C066 8. (nao alcancado: sobra/codigo morto/dado)
L_C068:           LD HL,$C55F                ; $C068 21 5F C5 <- $FD26
                  LD ($39),HL                ; $C06B 22 39 00
                  IM 1                       ; $C06E ED 56
                  LD SP,$0200                ; $C070 31 00 02
                  LD A,1                     ; $C073 3E 01
                  OUT ($80),A                ; $C075 D3 80
                  LD (PORT80_SHADOW),A       ; $C077 32 F5 00
                  CALL VOICES_ZERO           ; $C07A CD C0 C0
                  EI                         ; $C07D FB
                  LD ($012F),A               ; $C07E 32 2F 01
                  LD ($0F),A                 ; $C081 32 0F 00
                  INC A                      ; $C084 3C
                  LD (CAS_PAGE),A            ; $C085 32 58 01
                  CALL AY_CFG_KBD2           ; $C088 CD 30 C1
                  CALL BEEP                  ; $C08B CD FC C0
                  LD A,$C9                   ; $C08E 3E C9
                  LD (JOB),A                 ; $C090 32 20 01
                  LD (JOBM),A                ; $C093 32 30 01
                  CALL KEY_WAIT_RELEASE      ; $C096 CD 39 C3
                  LD A,15                    ; $C099 3E 0F
                  OUT ($10),A                ; $C09B D3 10
                  OUT ($11),A                ; $C09D D3 11
                  IN A,($11)                 ; $C09F DB 11
                  CP 15                      ; $C0A1 FE 0F
                  LD A,0                     ; $C0A3 3E 00
                  JP NZ,L_C0AA               ; $C0A5 C2 AA C0
                  LD A,2                     ; $C0A8 3E 02
L_C0AA:           LD (COL80_FLAG),A          ; $C0AA 32 2D 01 <- $C0A5
                  LD A,$C3                   ; $C0AD 3E C3
                  LD (JOBM),A                ; $C0AF 32 30 01
                  LD HL,$C0E9                ; $C0B2 21 E9 C0
                  LD ($0131),HL              ; $C0B5 22 31 01
                  LD A,$5A                   ; $C0B8 3E 5A
                  LD (SCREEN_END_LO),A       ; $C0BA 32 5E 01
                  JP BASIC_COLD              ; $C0BD C3 95 CE

; =====================================================================
; $C0C0  KERNEL: vozes, impressora, string, cursor, bip/AY
; =====================================================================
VOICES_ZERO:      XOR A                      ; $C0C0 AF <- $C07A
                  LD (VOICE1_STATE),A        ; $C0C1 32 39 01
                  LD (VOICE2_STATE),A        ; $C0C4 32 42 01
                  LD (VOICE3_STATE),A        ; $C0C7 32 4B 01
                  RET                        ; $C0CA C9
PRN_SEND:         JP prn_timeout             ; $C0CB C3 13 F9 <- $C05A,$F1AE,$F41F [MC-1000A]
; --- codigo orfao/morto em $C0CE (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  RET NZ                     ; $C0CE C0
                  JP C,L_C0CC                ; $C0CF DA CC C0
                  LD A,C                     ; $C0D2 79
                  OUT ($05),A                ; $C0D3 D3 05
                  XOR A                      ; $C0D5 AF
                  OUT ($04),A                ; $C0D6 D3 04
                  POP AF                     ; $C0D8 F1
                  RET                        ; $C0D9 C9
PRN_STATUS:       IN A,($04)                 ; $C0DA DB 04 <- $C05D,$F918
                  RRCA                       ; $C0DC 0F
                  RET                        ; $C0DD C9
PRINT_STR:        LD A,(HL)                  ; $C0DE 7E <- $C018,$C0E6,$C2AA,$CC45,$F9EF
                  OR A                       ; $C0DF B7
                  RET Z                      ; $C0E0 C8
                  LD C,A                     ; $C0E1 4F
                  CALL PUTCHAR               ; $C0E2 CD 97 C8
                  INC HL                     ; $C0E5 23
                  JP PRINT_STR               ; $C0E6 C3 DE C0
CURSOR_BLINK:     LD A,($0133)               ; $C0E9 3A 33 01
                  DEC A                      ; $C0EC 3D
                  LD ($0133),A               ; $C0ED 32 33 01
                  RET NZ                     ; $C0F0 C0
                  CALL CURSOR_SHOW           ; $C0F1 CD 55 CB
                  LD A,($012F)               ; $C0F4 3A 2F 01
                  INC A                      ; $C0F7 3C
                  LD ($012F),A               ; $C0F8 32 2F 01
                  RET                        ; $C0FB C9
BEEP:             JP beep_new                ; $C0FC C3 30 F9 <- $C060,$C08B,$C329,$CA08,$CA49,$CA6D +8 [MC-1000A]
; --- codigo orfao/morto em $C0FF (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD HL,$C11F                ; $C0FF 21 1F C1
                  LD C,4                     ; $C102 0E 04
                  DI                         ; $C104 F3
L_C105:           LD A,(HL)                  ; $C105 7E <- $C10E
                  OUT ($20),A                ; $C106 D3 20
                  INC HL                     ; $C108 23
                  LD A,(HL)                  ; $C109 7E
                  OUT ($60),A                ; $C10A D3 60
                  INC HL                     ; $C10C 23
                  DEC C                      ; $C10D 0D
                  JP NZ,L_C105               ; $C10E C2 05 C1
                  LD BC,$30                  ; $C111 01 30 00
                  CALL DELAY                 ; $C114 CD 0E C3
                  CALL AY_CFG_KBD            ; $C117 CD 27 C1
                  EI                         ; $C11A FB
                  POP AF                     ; $C11B F1
                  POP BC                     ; $C11C C1
                  POP HL                     ; $C11D E1
                  RET                        ; $C11E C9
; --- dados $C11F-$C126: pares registrador/valor do AY para o bip ---
BEEP_AY_DATA:
        defb $04,$20,$07,$7B,$0A,$1F,$0D,$0D  ; $C11F . .{....
AY_CFG_KBD:       LD A,7                     ; $C127 3E 07 <- $C117,$C130
                  OUT ($20),A                ; $C129 D3 20
                  LD A,$7F                   ; $C12B 3E 7F
                  OUT ($60),A                ; $C12D D3 60
                  RET                        ; $C12F C9
AY_CFG_KBD2:      CALL AY_CFG_KBD            ; $C130 CD 27 C1 <- $C088,$FDD1
                  LD (AY_REG7_SHADOW),A      ; $C133 32 50 01
                  RET                        ; $C136 C9

; =====================================================================
; $C137  CASSETE: pulso, TLOAD, carga (nome/cabecalho/dados), sincronismo, byte+paridade
; =====================================================================
CAS_PULSE:        JP cas_pulse               ; $C137 C3 2A FA [MC-1000A]
; --- codigo orfao/morto em $C13A (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD A,15                    ; $C13A 3E 0F
                  OUT ($20),A                ; $C13C D3 20
L_C13E:           IN A,($40)                 ; $C13E DB 40 <- $C141
                  RLCA                       ; $C140 07
                  JP C,L_C13E                ; $C141 DA 3E C1
L_C144:           IN A,($40)                 ; $C144 DB 40 <- $C147
                  RLCA                       ; $C146 07
                  JP NC,L_C144               ; $C147 D2 44 C1
L_C14A:           INC D                      ; $C14A 14 <- $C14E
                  IN A,($40)                 ; $C14B DB 40
                  RLCA                       ; $C14D 07
                  JP C,L_C14A                ; $C14E DA 4A C1
                  LD A,D                     ; $C151 7A
                  POP DE                     ; $C152 D1
                  RET                        ; $C153 C9
TLOAD:            LD SP,$0200                ; $C154 31 00 02 <- $C01B,$D51A
                  LD A,1                     ; $C157 3E 01
                  LD (MODE_FLAG),A           ; $C159 32 06 01
                  LD HL,$0100                ; $C15C 21 00 01
                  LD (CAS_START),HL          ; $C15F 22 FB 00
CAS_LOAD_NAME:    JP cas_load_entry          ; $C162 C3 9F FA <- $C00F,$CC48,$DECC,$EA41,$FA02,$FA10 [MC-1000A]
L_C165:           OUT ($80),A                ; $C165 D3 80 <- $FAA5
                  LD (PORT80_SHADOW),A       ; $C167 32 F5 00
                  LD (CAS_PAGE),A            ; $C16A 32 58 01
                  CALL CAS_READ_HDR          ; $C16D CD 58 C2
                  LD D,14                    ; $C170 16 0E
                  LD HL,$017F                ; $C172 21 7F 01
L_C175:           CALL CAS_READ_BYTE         ; $C175 CD 6E C2 <- $C180
                  LD (HL),A                  ; $C178 77
                  CP 13                      ; $C179 FE 0D
                  JP Z,L_C183                ; $C17B CA 83 C1
                  INC HL                     ; $C17E 23
                  DEC D                      ; $C17F 15
                  JP NZ,L_C175               ; $C180 C2 75 C1
L_C183:           JP cas_name_ret            ; $C183 C3 B2 FA <- $C17B [MC-1000A]
        defb $3C,$C8                          ; $C186 <. (nao alcancado: sobra/codigo morto/dado)
CAS_LOAD_DATA:    JP cas_data_entry          ; $C188 C3 A8 FA <- $C015,$CC58,$DED4,$EA49,$FAB6 [MC-1000A]
L_C18B:           LD L,A                     ; $C18B 6F <- $FAAF
                  CALL CAS_READ_BYTE         ; $C18C CD 6E C2
                  LD H,A                     ; $C18F 67
                  CALL CAS_READ_BYTE         ; $C190 CD 6E C2
                  LD E,A                     ; $C193 5F
                  CALL CAS_READ_BYTE         ; $C194 CD 6E C2
                  LD D,A                     ; $C197 57
                  JP cas_load_validate       ; $C198 C3 6D FA [MC-1000A]
; --- codigo orfao/morto em $C19B (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD E,A                     ; $C19B 5F
                  LD A,H                     ; $C19C 7C
                  SBC A,D                    ; $C19D 9A
                  LD D,A                     ; $C19E 57
                  LD HL,(CAS_START)          ; $C19F 2A FB 00
                  ADD HL,DE                  ; $C1A2 19
                  LD (CAS_END),HL            ; $C1A3 22 FD 00
                  EX DE,HL                   ; $C1A6 EB
                  LD HL,(CAS_START)          ; $C1A7 2A FB 00
L_C1AA:           CALL CAS_READ_BYTE         ; $C1AA CD 6E C2 <- $C1B2,$FA98
                  LD (HL),A                  ; $C1AD 77
                  INC HL                     ; $C1AE 23
                  CALL CAS_STRIPES           ; $C1AF CD E6 C2
                  JP NZ,L_C1AA               ; $C1B2 C2 AA C1
                  JP cas_data_ret            ; $C1B5 C3 BB FA [MC-1000A]
; --- codigo orfao/morto em $C1B8 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  INC A                      ; $C1B8 3C
                  LD A,1                     ; $C1B9 3E 01
                  OUT ($80),A                ; $C1BB D3 80
                  LD (PORT80_SHADOW),A       ; $C1BD 32 F5 00
                  RET Z                      ; $C1C0 C8
                  LD HL,$0200                ; $C1C1 21 00 02
L_C1C4:           LD SP,$0200                ; $C1C4 31 00 02 <- $CC29
                  LD A,$C9                   ; $C1C7 3E C9
                  LD (JOBM),A                ; $C1C9 32 30 01
                  XOR A                      ; $C1CC AF
                  LD (SCREEN_END_LO),A       ; $C1CD 32 5E 01
                  LD (MODE_FLAG),A           ; $C1D0 32 06 01
                  LD (KEY0),A                ; $C1D3 32 1B 01
                  JP (HL)                    ; $C1D6 E9
VOICE_INIT:       LD A,(HL)                  ; $C1D7 7E <- $C201,$C216,$C22B
                  RLCA                       ; $C1D8 07
                  RLCA                       ; $C1D9 07
                  RLCA                       ; $C1DA 07
                  RLCA                       ; $C1DB 07
                  AND $70                    ; $C1DC E6 70
                  OR B                       ; $C1DE B0
                  LD (HL),A                  ; $C1DF 77
                  RET                        ; $C1E0 C9
MUSIC_INIT:       LD A,$80                   ; $C1E1 3E 80 <- $CFDA,$FBF0
                  LD ($016E),A               ; $C1E3 32 6E 01
                  LD ($0174),A               ; $C1E6 32 74 01
                  LD ($017A),A               ; $C1E9 32 7A 01
                  LD A,15                    ; $C1EC 3E 0F
                  LD ($0170),A               ; $C1EE 32 70 01
                  LD ($0176),A               ; $C1F1 32 76 01
                  LD ($017C),A               ; $C1F4 32 7C 01
                  XOR A                      ; $C1F7 AF
                  LD HL,$0139                ; $C1F8 21 39 01
                  OR (HL)                    ; $C1FB B6
                  JP Z,L_C20C                ; $C1FC CA 0C C2
                  LD B,$4D                   ; $C1FF 06 4D
                  CALL VOICE_INIT            ; $C201 CD D7 C1
                  LD HL,$016D                ; $C204 21 6D 01
                  LD ($0137),HL              ; $C207 22 37 01
                  LD (HL),15                 ; $C20A 36 0F
L_C20C:           LD HL,$0142                ; $C20C 21 42 01 <- $C1FC
                  XOR A                      ; $C20F AF
                  OR (HL)                    ; $C210 B6
                  JP Z,L_C221                ; $C211 CA 21 C2
                  LD B,$49                   ; $C214 06 49
                  CALL VOICE_INIT            ; $C216 CD D7 C1
                  LD HL,$0173                ; $C219 21 73 01
                  LD ($0140),HL              ; $C21C 22 40 01
                  LD (HL),13                 ; $C21F 36 0D
L_C221:           LD HL,$014B                ; $C221 21 4B 01 <- $C211
                  XOR A                      ; $C224 AF
                  OR (HL)                    ; $C225 B6
                  JP Z,L_C236                ; $C226 CA 36 C2
                  LD B,$49                   ; $C229 06 49
                  CALL VOICE_INIT            ; $C22B CD D7 C1
                  LD HL,$0179                ; $C22E 21 79 01
                  LD ($0149),HL              ; $C231 22 49 01
                  LD (HL),13                 ; $C234 36 0D
L_C236:           CALL IRQ_MUSIC             ; $C236 CD 5F C5 <- $C226
                  RET                        ; $C239 C9
CAS_CAL:          JP cas_cal_new             ; $C23A C3 34 FC <- $C243,$C247,$C25B,$C262 [MC-1000A]
; --- codigo orfao/morto em $C23D (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD B,$40                   ; $C23D 06 40
L_C23F:           CALL cas_pulse_cal         ; $C23F CD 13 FA <- $C251 [MC-1000A]
                  CP D                       ; $C242 BA
                  JP C,CAS_CAL               ; $C243 DA 3A C2
                  CP E                       ; $C246 BB
                  JP NC,CAS_CAL              ; $C247 D2 3A C2
                  PUSH DE                    ; $C24A D5
                  LD D,0                     ; $C24B 16 00
                  LD E,A                     ; $C24D 5F
                  ADD HL,DE                  ; $C24E 19
                  POP DE                     ; $C24F D1
                  DEC B                      ; $C250 05
                  JP NZ,L_C23F               ; $C251 C2 3F C2
                  ADD HL,HL                  ; $C254 29
                  ADD HL,HL                  ; $C255 29
                  LD C,H                     ; $C256 4C
                  RET                        ; $C257 C9
CAS_READ_HDR:     LD DE,$1022                ; $C258 11 22 10 <- $C16D [MC-1000A]
                  CALL CAS_CAL               ; $C25B CD 3A C2
                  PUSH BC                    ; $C25E C5
                  LD DE,$2C60                ; $C25F 11 60 2C [MC-1000A]
                  CALL CAS_CAL               ; $C262 CD 3A C2
                  LD A,C                     ; $C265 79
                  POP BC                     ; $C266 C1
                  ADD A,C                    ; $C267 81
                  AND A                      ; $C268 A7
                  RRA                        ; $C269 1F
                  LD (CAS_THRESHOLD),A       ; $C26A 32 FF 00
                  RET                        ; $C26D C9
CAS_READ_BYTE:    JP cas_byte_new            ; $C26E C3 6D FC <- $C175,$C18C,$C190,$C194,$C1AA,$FAAC [MC-1000A]
; --- codigo orfao/morto em $C271 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  RST $38                    ; $C271 FF
                  NOP                        ; $C272 00
                  LD D,A                     ; $C273 57
L_C274:           CALL cas_pulse_byte        ; $C274 CD 1E FA <- $C279,$C27E [MC-1000A]
                  CP $10                     ; $C277 FE 10 [MC-1000A]
                  JP C,L_C274                ; $C279 DA 74 C2
                  CP $22                     ; $C27C FE 22 [MC-1000A]
                  JP NC,L_C274               ; $C27E D2 74 C2
                  LD B,8                     ; $C281 06 08
L_C283:           CALL cas_pulse_byte        ; $C283 CD 1E FA <- $C28B [MC-1000A]
                  CP D                       ; $C286 BA
                  LD A,C                     ; $C287 79
                  RRA                        ; $C288 1F
                  LD C,A                     ; $C289 4F
                  DEC B                      ; $C28A 05
                  JP NZ,L_C283               ; $C28B C2 83 C2
                  CALL cas_pulse_byte        ; $C28E CD 1E FA [MC-1000A]
                  CP D                       ; $C291 BA
                  LD A,B                     ; $C292 78
                  RRA                        ; $C293 1F
                  ADD A,C                    ; $C294 81
                  OR A                       ; $C295 B7
                  JP PE,L_C29D               ; $C296 EA 9D C2
                  LD A,C                     ; $C299 79
                  POP DE                     ; $C29A D1
                  POP BC                     ; $C29B C1
                  RET                        ; $C29C C9
L_C29D:           POP AF                     ; $C29D F1 <- $C296
                  POP AF                     ; $C29E F1
                  POP AF                     ; $C29F F1
                  LD A,(MODE_FLAG)           ; $C2A0 3A 06 01
                  INC A                      ; $C2A3 3C
                  CALL NZ,HOME_INIT          ; $C2A4 C4 CE C7
                  LD HL,$C2B5                ; $C2A7 21 B5 C2
                  CALL PRINT_STR             ; $C2AA CD DE C0
                  LD A,(MODE_FLAG)           ; $C2AD 3A 06 01
                  INC A                      ; $C2B0 3C
                  JP cas_parity_exit         ; $C2B1 C3 0A FA [MC-1000A]
        defb $C1                              ; $C2B4 . (nao alcancado: sobra/codigo morto/dado)
; --- dados $C2B5-$C2E5: string "REBOBINE A FITA E / REAPERTE O BOTAO PLAY" + CR/LF/0 ---
MSG_REWIND:
        defb $0D               ; $C2B5
        defb $0A               ; $C2B6
        defb "REBOBINE A FITA E"       ; $C2B7
        defb $0D               ; $C2C8
        defb $0A               ; $C2C9
        defb "REAPERTE O BOTAO PLAY    " ; $C2CA
        defb $0D               ; $C2E3
        defb $0A               ; $C2E4
        defb $00               ; $C2E5
CAS_STRIPES:      LD A,L                     ; $C2E6 7D <- $C1AF,$C4EF
                  CP E                       ; $C2E7 BB
                  RET NZ                     ; $C2E8 C0
                  LD A,(CAS_PAGE)            ; $C2E9 3A 58 01
                  SUB 2                      ; $C2EC D6 02
                  CP 1                       ; $C2EE FE 01
                  JP Z,L_C2F5                ; $C2F0 CA F5 C2
                  LD A,3                     ; $C2F3 3E 03
L_C2F5:           LD (CAS_PAGE),A            ; $C2F5 32 58 01 <- $C2F0
                  OUT ($80),A                ; $C2F8 D3 80
                  LD A,H                     ; $C2FA 7C
                  CP D                       ; $C2FB BA
                  RET                        ; $C2FC C9

; =====================================================================
; $C2FD  RAM, delay, teclado (KEY/KEY?/varredura/decode), AY reg15, mul/div
; =====================================================================
RAM_SIZE:         INC HL                     ; $C2FD 23 <- $C309,$CEF2,$FDEF
                  LD A,H                     ; $C2FE 7C
                  OR L                       ; $C2FF B5
                  JP Z,L_C30C                ; $C300 CA 0C C3
                  LD A,(HL)                  ; $C303 7E
                  LD B,A                     ; $C304 47
                  CPL                        ; $C305 2F
                  LD (HL),A                  ; $C306 77
                  CP (HL)                    ; $C307 BE
                  LD (HL),B                  ; $C308 70
                  JP Z,RAM_SIZE              ; $C309 CA FD C2
L_C30C:           DEC HL                     ; $C30C 2B <- $C300
                  RET                        ; $C30D C9
DELAY:            LD A,$D2                   ; $C30E 3E D2 <- $C048,$C114,$C317,$C35E,$CC08,$DD57 +4
L_C310:           DEC A                      ; $C310 3D <- $C311
                  JP NZ,L_C310               ; $C311 C2 10 C3
                  DEC BC                     ; $C314 0B
                  LD A,B                     ; $C315 78
                  OR C                       ; $C316 B1
                  JP NZ,DELAY                ; $C317 C2 0E C3
                  RET                        ; $C31A C9
KEY:              JP stub_io                 ; $C31B C3 6F CF <- $C006,$CE09 [MC-1000B: GETKEY na E/S do banco 1, funcao $FF]
KEY_BEEP:         LD A,(BEEP_FLAG)           ; $C31E 3A F4 00 <- $F593, io_getkey (banco 1) [MC-1000B: corpo orfao do KEY original]
                  OR A                       ; $C321 B7
                  RET Z                      ; $C322 C8 [MC-1000B: BEEP OFF, sem bip de tecla]
                  JP BEEP                    ; $C323 C3 FC C0
; --- resto do corpo orfao do KEY original em $C326 (sem chamadores) ---
                  JP NZ,L_C32C               ; $C326 C2 2C C3
                  CALL BEEP                  ; $C329 CD FC C0
L_C32C:           LD A,(KEY0_COPY)           ; $C32C 3A 1C 01 <- $C326
                  CALL KEY_WAIT_RELEASE      ; $C32F CD 39 C3
                  RET                        ; $C332 C9
L_C333:           CALL KEY_POLL              ; $C333 CD 47 C3 <- $C31F
                  JP KEY                     ; $C336 C3 1B C3
KEY_WAIT_RELEASE: PUSH AF                    ; $C339 F5 <- $C096,$C32F
L_C33A:           XOR A                      ; $C33A AF <- $C342
                  LD (KEYSW),A               ; $C33B 32 2E 01
                  CALL KEY_POLL              ; $C33E CD 47 C3
                  OR A                       ; $C341 B7
                  JP NZ,L_C33A               ; $C342 C2 3A C3
                  POP AF                     ; $C345 F1
                  RET                        ; $C346 C9
KEY_POLL:         PUSH DE                    ; $C347 D5 <- $C009,$C333,$C33E
                  PUSH BC                    ; $C348 C5
                  LD A,(KEYSW)               ; $C349 3A 2E 01
                  OR A                       ; $C34C B7
                  JP NZ,L_C37C               ; $C34D C2 7C C3
                  CALL KEY_SCAN              ; $C350 CD 7F C3
                  OR A                       ; $C353 B7
                  JP Z,L_C377                ; $C354 CA 77 C3
                  LD A,(KEY0)                ; $C357 3A 1B 01
                  LD E,A                     ; $C35A 5F
                  LD BC,7                    ; $C35B 01 07 00
                  CALL DELAY                 ; $C35E CD 0E C3
                  CALL KEY_SCAN              ; $C361 CD 7F C3
                  OR A                       ; $C364 B7
                  JP Z,L_C377                ; $C365 CA 77 C3
                  LD A,(KEY0)                ; $C368 3A 1B 01
                  CP E                       ; $C36B BB
                  JP NZ,L_C377               ; $C36C C2 77 C3
                  LD (KEY0_COPY),A           ; $C36F 32 1C 01
                  LD A,$FF                   ; $C372 3E FF
                  JP L_C379                  ; $C374 C3 79 C3
L_C377:           LD A,0                     ; $C377 3E 00 <- $C354,$C365,$C36C
L_C379:           LD (KEYSW),A               ; $C379 32 2E 01 <- $C374
L_C37C:           POP BC                     ; $C37C C1 <- $C34D
                  POP DE                     ; $C37D D1
                  RET                        ; $C37E C9
KEY_SCAN:         PUSH HL                    ; $C37F E5 <- $C027,$C350,$C361
                  PUSH DE                    ; $C380 D5
                  PUSH BC                    ; $C381 C5
                  CALL JOB                   ; $C382 CD 20 01
                  CALL JOBM                  ; $C385 CD 30 01
                  LD HL,(RANDOM)             ; $C388 2A 07 01
                  LD DE,$B2E7                ; $C38B 11 E7 B2
                  ADD HL,DE                  ; $C38E 19
                  LD (RANDOM),HL             ; $C38F 22 07 01
                  JP scan_cfg                ; $C392 C3 B5 F9 [MC-1000A]
L_C395:           NOP                        ; $C395 00 <- $C3B2,$F9BB [MC-1000A]
                  LD A,14                    ; $C396 3E 0E
                  OUT ($20),A                ; $C398 D3 20
                  LD A,B                     ; $C39A 78
                  OUT ($60),A                ; $C39B D3 60
                  CALL AY_READ15             ; $C39D CD 65 C4
                  LD D,0                     ; $C3A0 16 00
L_C3A2:           RRCA                       ; $C3A2 0F <- $C3AC
                  LD E,A                     ; $C3A3 5F
                  CALL NC,L_C3CF             ; $C3A4 D4 CF C3
                  INC D                      ; $C3A7 14
                  LD A,D                     ; $C3A8 7A
                  CP 6                       ; $C3A9 FE 06
                  LD A,E                     ; $C3AB 7B
                  JP C,L_C3A2                ; $C3AC DA A2 C3
                  LD A,B                     ; $C3AF 78
                  RLCA                       ; $C3B0 07
                  LD B,A                     ; $C3B1 47
                  JP C,L_C395                ; $C3B2 DA 95 C3
L_C3B5:           LD A,C                     ; $C3B5 79 <- $C41E
                  OR A                       ; $C3B6 B7
                  JP Z,L_C45F                ; $C3B7 CA 5F C4
                  LD A,(MODE_FLAG)           ; $C3BA 3A 06 01
                  INC A                      ; $C3BD 3C
                  LD A,$FF                   ; $C3BE 3E FF
                  JP Z,L_C461                ; $C3C0 CA 61 C4
                  LD A,(KEY0)                ; $C3C3 3A 1B 01
                  CALL GAME_TOPIC            ; $C3C6 CD D5 CB
                  LD A,C                     ; $C3C9 79
                  RRCA                       ; $C3CA 0F
                  RLCA                       ; $C3CB 07
                  JP L_C461                  ; $C3CC C3 61 C4
L_C3CF:           CALL AY_READ15             ; $C3CF CD 65 C4 <- $C3A4
                  RLCA                       ; $C3D2 07
                  JP NC,L_C456               ; $C3D3 D2 56 C4
                  LD A,D                     ; $C3D6 7A
                  CP 4                       ; $C3D7 FE 04
                  JP NC,L_C3DE               ; $C3D9 D2 DE C3
L_C3DC:           ADD A,6                    ; $C3DC C6 06 <- $C45C
L_C3DE:           ADD A,2                    ; $C3DE C6 02 <- $C3D9
L_C3E0:           ADD A,A                    ; $C3E0 87 <- $C459
                  ADD A,A                    ; $C3E1 87
                  ADD A,A                    ; $C3E2 87
                  LD L,A                     ; $C3E3 6F
                  CALL AY_READ15             ; $C3E4 CD 65 C4
                  AND $40                    ; $C3E7 E6 40
                  JP NZ,L_C3F8               ; $C3E9 C2 F8 C3
                  LD A,D                     ; $C3EC 7A
                  CP 4                       ; $C3ED FE 04
                  LD A,$F0                   ; $C3EF 3E F0
                  JP NC,L_C3F6               ; $C3F1 D2 F6 C3
                  LD A,$20                   ; $C3F4 3E 20
L_C3F6:           ADD A,L                    ; $C3F6 85 <- $C3F1
                  LD L,A                     ; $C3F7 6F
L_C3F8:           LD H,0                     ; $C3F8 26 00 <- $C3E9
                  PUSH BC                    ; $C3FA C5
L_C3FB:           LD A,B                     ; $C3FB 78 <- $C402
                  RRCA                       ; $C3FC 0F
                  LD B,A                     ; $C3FD 47
                  JP NC,L_C405               ; $C3FE D2 05 C4
                  INC H                      ; $C401 24
                  JP L_C3FB                  ; $C402 C3 FB C3
L_C405:           POP BC                     ; $C405 C1 <- $C3FE
                  LD A,H                     ; $C406 7C
                  ADD A,L                    ; $C407 85
                  PUSH AF                    ; $C408 F5
                  LD A,(MODE_FLAG)           ; $C409 3A 06 01
                  INC A                      ; $C40C 3C
                  JP Z,KEY_DECODE            ; $C40D CA 21 C4
                  LD A,C                     ; $C410 79
                  LD HL,$011B                ; $C411 21 1B 01
                  ADD A,L                    ; $C414 85
                  LD L,A                     ; $C415 6F
                  POP AF                     ; $C416 F1
                  LD (HL),A                  ; $C417 77
                  INC C                      ; $C418 0C
                  LD A,C                     ; $C419 79
                  CP 4                       ; $C41A FE 04
                  RET C                      ; $C41C D8
                  POP AF                     ; $C41D F1
                  JP L_C3B5                  ; $C41E C3 B5 C3
KEY_DECODE:       POP AF                     ; $C421 F1 <- $C40D
                  POP DE                     ; $C422 D1
                  LD H,0                     ; $C423 26 00
                  LD L,A                     ; $C425 6F
                  AND $FC                    ; $C426 E6 FC
                  CP $2C                     ; $C428 FE 2C
                  JP NZ,L_C42F               ; $C42A C2 2F C4
                  LD H,$10                   ; $C42D 26 10
L_C42F:           CP $3C                     ; $C42F FE 3C <- $C42A
                  JP NZ,L_C436               ; $C431 C2 36 C4
                  LD H,$F0                   ; $C434 26 F0
L_C436:           LD A,L                     ; $C436 7D <- $C431
                  ADD A,H                    ; $C437 84
                  CP $5B                     ; $C438 FE 5B
                  LD B,13                    ; $C43A 06 0D
                  JP Z,L_C44D                ; $C43C CA 4D C4
                  CP $5C                     ; $C43F FE 5C
                  LD B,$20                   ; $C441 06 20
                  JP Z,L_C44D                ; $C443 CA 4D C4
                  CP $5D                     ; $C446 FE 5D
                  JP NZ,L_C44E               ; $C448 C2 4E C4
                  LD B,$7F                   ; $C44B 06 7F
L_C44D:           LD A,B                     ; $C44D 78 <- $C43C,$C443
L_C44E:           LD (KEY0),A                ; $C44E 32 1B 01 <- $C448
                  LD A,$FF                   ; $C451 3E FF
                  JP L_C461                  ; $C453 C3 61 C4
L_C456:           LD A,D                     ; $C456 7A <- $C3D3
                  CP 4                       ; $C457 FE 04
                  JP C,L_C3E0                ; $C459 DA E0 C3
                  JP L_C3DC                  ; $C45C C3 DC C3
L_C45F:           LD A,0                     ; $C45F 3E 00 <- $C3B7
L_C461:           POP BC                     ; $C461 C1 <- $C3C0,$C3CC,$C453
                  POP DE                     ; $C462 D1
                  POP HL                     ; $C463 E1
                  RET                        ; $C464 C9
AY_READ15:        JP ay15_read               ; $C465 C3 97 F9 <- $C39D,$C3CF,$C3E4 [MC-1000A]
; --- codigo orfao/morto em $C468 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  OUT ($20),A                ; $C468 D3 20
                  IN A,($40)                 ; $C46A DB 40
                  EI                         ; $C46C FB
                  RET                        ; $C46D C9
MUL8:             PUSH BC                    ; $C46E C5 <- $C02A
                  PUSH DE                    ; $C46F D5
                  LD HL,0                    ; $C470 21 00 00
                  LD B,H                     ; $C473 44
                  LD D,8                     ; $C474 16 08
L_C476:           ADD HL,HL                  ; $C476 29 <- $C47D
                  RLCA                       ; $C477 07
                  JP NC,L_C47C               ; $C478 D2 7C C4
                  ADD HL,BC                  ; $C47B 09
L_C47C:           DEC D                      ; $C47C 15 <- $C478
                  JP NZ,L_C476               ; $C47D C2 76 C4
                  POP DE                     ; $C480 D1
                  POP BC                     ; $C481 C1
                  RET                        ; $C482 C9
DIV16_8:          LD A,H                     ; $C483 7C <- $C02D
                  CP C                       ; $C484 B9
                  RET NC                     ; $C485 D0
                  PUSH BC                    ; $C486 C5
                  LD B,8                     ; $C487 06 08
L_C489:           ADD HL,HL                  ; $C489 29 <- $C495
                  LD A,H                     ; $C48A 7C
                  JP C,L_C49B                ; $C48B DA 9B C4
                  SUB C                      ; $C48E 91
                  JP C,L_C494                ; $C48F DA 94 C4
L_C492:           INC HL                     ; $C492 23 <- $C49C
                  LD H,A                     ; $C493 67
L_C494:           DEC B                      ; $C494 05 <- $C48F
                  JP NZ,L_C489               ; $C495 C2 89 C4
                  SCF                        ; $C498 37
                  POP BC                     ; $C499 C1
                  RET                        ; $C49A C9
L_C49B:           SUB C                      ; $C49B 91 <- $C48B
                  JP L_C492                  ; $C49C C3 92 C4
; --- dados $C49F-$C4B6: tabela de periodos de nota do AY (SOUND/TEMPO) ---
NOTE_PERIODS:
        defb $5D,$0D,$9C,$0C,$E7,$0B,$3C,$0B  ; $C49F ].....<.
        defb $9B,$0A,$02,$0A,$73,$09,$EB,$08  ; $C4A7 ....s...
        defb $6B,$08,$F2,$07,$80,$07,$14,$07  ; $C4AF k.......

; =====================================================================
; $C4B7  CASSETE SAVE: lider, byte, bit, temporizacao
; =====================================================================
CAS_SAVE:         JP cas_save_entry          ; $C4B7 C3 EB FA <- $C012,$DEC8,$E9D4 [MC-1000A]
L_C4BA:           OUT ($80),A                ; $C4BA D3 80 <- $FB19
                  LD (PORT80_SHADOW),A       ; $C4BC 32 F5 00
                  CALL CAS_LEADER            ; $C4BF CD FE C4
                  LD HL,$018D                ; $C4C2 21 8D 01
                  LD D,14                    ; $C4C5 16 0E
L_C4C7:           LD C,(HL)                  ; $C4C7 4E <- $C4D3
                  CALL CAS_WRITE_BYTE        ; $C4C8 CD 1E C5
                  LD A,13                    ; $C4CB 3E 0D
                  CP (HL)                    ; $C4CD BE
                  JP Z,L_C4D6                ; $C4CE CA D6 C4
                  INC HL                     ; $C4D1 23
                  DEC D                      ; $C4D2 15
                  JP NZ,L_C4C7               ; $C4D3 C2 C7 C4
L_C4D6:           LD HL,$FB                  ; $C4D6 21 FB 00 <- $C4CE
                  LD D,4                     ; $C4D9 16 04
L_C4DB:           LD C,(HL)                  ; $C4DB 4E <- $C4E1
                  CALL CAS_WRITE_BYTE        ; $C4DC CD 1E C5
                  INC HL                     ; $C4DF 23
                  DEC D                      ; $C4E0 15
                  JP NZ,L_C4DB               ; $C4E1 C2 DB C4
                  LD HL,(CAS_END)            ; $C4E4 2A FD 00
                  EX DE,HL                   ; $C4E7 EB
                  LD HL,(CAS_START)          ; $C4E8 2A FB 00
L_C4EB:           LD C,(HL)                  ; $C4EB 4E <- $C4F3
                  CALL CAS_WRITE_BYTE        ; $C4EC CD 1E C5
                  CALL CAS_STRIPES           ; $C4EF CD E6 C2
                  INC HL                     ; $C4F2 23
                  JP NZ,L_C4EB               ; $C4F3 C2 EB C4
                  JP cas_save_exit           ; $C4F6 C3 23 FB [MC-1000A]
; --- codigo orfao/morto em $C4F9 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  ADD A,B                    ; $C4F9 80
                  LD (PORT80_SHADOW),A       ; $C4FA 32 F5 00
                  RET                        ; $C4FD C9
CAS_LEADER:       LD A,14                    ; $C4FE 3E 0E <- $C4BF
                  OUT ($20),A                ; $C500 D3 20
                  LD A,$FF                   ; $C502 3E FF
                  OUT ($60),A                ; $C504 D3 60
                  LD BC,$10                  ; $C506 01 10 00
L_C509:           SCF                        ; $C509 37 <- $C50E,$C512
                  CALL CAS_WRITE_BIT         ; $C50A CD 39 C5
                  DEC B                      ; $C50D 05
                  JP NZ,L_C509               ; $C50E C2 09 C5
                  DEC C                      ; $C511 0D
                  JP NZ,L_C509               ; $C512 C2 09 C5
L_C515:           OR A                       ; $C515 B7 <- $C51A
                  CALL CAS_WRITE_BIT         ; $C516 CD 39 C5
                  DEC B                      ; $C519 05
                  JP NZ,L_C515               ; $C51A C2 15 C5
                  RET                        ; $C51D C9
CAS_WRITE_BYTE:   SCF                        ; $C51E 37 <- $C4C8,$C4DC,$C4EC
                  CALL CAS_WRITE_BIT         ; $C51F CD 39 C5
                  PUSH BC                    ; $C522 C5
                  LD B,8                     ; $C523 06 08
L_C525:           LD A,C                     ; $C525 79 <- $C52C
                  RRCA                       ; $C526 0F
                  LD C,A                     ; $C527 4F
                  CALL CAS_WRITE_BIT         ; $C528 CD 39 C5
                  DEC B                      ; $C52B 05
                  JP NZ,L_C525               ; $C52C C2 25 C5
                  OR A                       ; $C52F B7
                  CALL PO,CAS_WRITE_BIT      ; $C530 E4 39 C5
                  CCF                        ; $C533 3F
                  CALL PE,CAS_WRITE_BIT      ; $C534 EC 39 C5
                  POP BC                     ; $C537 C1
                  RET                        ; $C538 C9
CAS_WRITE_BIT:    PUSH AF                    ; $C539 F5 <- $C50A,$C516,$C51F,$C528,$C530,$C534
                  LD A,14                    ; $C53A 3E 0E
                  OUT ($20),A                ; $C53C D3 20
                  LD A,$7F                   ; $C53E 3E 7F
                  OUT ($60),A                ; $C540 D3 60
                  CALL CAS_TIMING            ; $C542 CD 4E C5
                  LD A,$FF                   ; $C545 3E FF
                  OUT ($60),A                ; $C547 D3 60
                  CALL CAS_TIMING            ; $C549 CD 4E C5
                  POP AF                     ; $C54C F1
                  RET                        ; $C54D C9
CAS_TIMING:       LD A,$57                   ; $C54E 3E 57 <- $C542,$C549
                  JP C,L_C554                ; $C550 DA 54 C5
                  RLCA                       ; $C553 07
L_C554:           DEC A                      ; $C554 3D <- $C550,$C555
                  JP NZ,L_C554               ; $C555 C2 54 C5
                  RET                        ; $C558 C9
; --- codigo orfao/morto em $C559 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD A,L                     ; $C559 7D
                  CP E                       ; $C55A BB
                  RET NZ                     ; $C55B C0
                  LD A,H                     ; $C55C 7C
                  CP D                       ; $C55D BA
                  RET                        ; $C55E C9

; =====================================================================
; $C55F  IRQ IM1 (~367 Hz, NE555): SOMENTE musica (3 vozes); teclado e por polling
; =====================================================================
IRQ_MUSIC:        JP irq_entry               ; $C55F C3 BE F9 <- $C024,$C236 [MC-1000A]
        defb $D5,$C5                          ; $C562 .. (nao alcancado: sobra/codigo morto/dado)
L_C564:           LD BC,$FE                  ; $C564 01 FE 00 <- $F9CA
                  LD HL,$0100                ; $C567 21 00 01
                  LD DE,$0809                ; $C56A 11 09 08
                  CALL VOICE_TICK            ; $C56D CD B1 C5
                  LD A,($013C)               ; $C570 3A 3C 01
                  LD (VOICE3_BUSY),A         ; $C573 32 72 01
                  LD BC,$09FD                ; $C576 01 FD 09
                  LD HL,$0302                ; $C579 21 02 03
                  LD DE,$0912                ; $C57C 11 12 09
                  CALL VOICE_TICK            ; $C57F CD B1 C5
                  LD A,($0145)               ; $C582 3A 45 01
                  LD (VOICE2_BUSY),A         ; $C585 32 78 01
                  LD BC,$12FB                ; $C588 01 FB 12
                  LD DE,$0A24                ; $C58B 11 24 0A
                  LD HL,$0504                ; $C58E 21 04 05
                  CALL VOICE_TICK            ; $C591 CD B1 C5
                  LD A,($014E)               ; $C594 3A 4E 01
                  LD (VOICE1_BUSY),A         ; $C597 32 7E 01
                  JP irq_exit                ; $C59A C3 CD F9 [MC-1000A]
; --- codigo orfao/morto em $C59D (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  JR NZ,L_C5D9               ; $C59D 20 3A
                  LD D,B                     ; $C59F 50
                  LD BC,$40F6                ; $C5A0 01 F6 40
                  AND $7F                    ; $C5A3 E6 7F
                  LD (AY_REG7_SHADOW),A      ; $C5A5 32 50 01
                  OUT ($60),A                ; $C5A8 D3 60
L_C5AA:           POP BC                     ; $C5AA C1 <- $F9E2
                  POP DE                     ; $C5AB D1
                  POP HL                     ; $C5AC E1
                  POP AF                     ; $C5AD F1
                  EI                         ; $C5AE FB
                  RETI                       ; $C5AF ED 4D
VOICE_TICK:       LD ($0152),HL              ; $C5B1 22 52 01 <- $C56D,$C57F,$C591
                  EX DE,HL                   ; $C5B4 EB
                  LD ($0155),HL              ; $C5B5 22 55 01
                  LD A,C                     ; $C5B8 79
                  LD ($0154),A               ; $C5B9 32 54 01
                  LD A,H                     ; $C5BC 7C
                  LD ($0151),A               ; $C5BD 32 51 01
                  LD HL,$0139                ; $C5C0 21 39 01
                  LD E,B                     ; $C5C3 58
                  LD D,0                     ; $C5C4 16 00
                  ADD HL,DE                  ; $C5C6 19
                  LD A,(HL)                  ; $C5C7 7E
                  AND A                      ; $C5C8 A7
                  CP $1F                     ; $C5C9 FE 1F
                  JP C,L_C5D2                ; $C5CB DA D2 C5
                  RRCA                       ; $C5CE 0F
                  JP C,L_C5DD                ; $C5CF DA DD C5
L_C5D2:           LD HL,($0155)              ; $C5D2 2A 55 01 <- $C5CB
                  LD B,L                     ; $C5D5 45
                  LD HL,$0150                ; $C5D6 21 50 01
L_C5D9:           LD A,(HL)                  ; $C5D9 7E <- $C59D
                  OR B                       ; $C5DA B0
                  LD (HL),A                  ; $C5DB 77
                  RET                        ; $C5DC C9
L_C5DD:           RRCA                       ; $C5DD 0F <- $C5CF
                  JP C,PLAY_STREAM           ; $C5DE DA 69 C6
                  PUSH HL                    ; $C5E1 E5
                  DEC HL                     ; $C5E2 2B
                  LD D,(HL)                  ; $C5E3 56
                  DEC HL                     ; $C5E4 2B
                  LD E,(HL)                  ; $C5E5 5E
                  INC DE                     ; $C5E6 13
                  INC DE                     ; $C5E7 13
                  INC DE                     ; $C5E8 13
                  INC DE                     ; $C5E9 13
                  DEC HL                     ; $C5EA 2B
                  LD (HL),D                  ; $C5EB 72
                  DEC HL                     ; $C5EC 2B
                  LD (HL),E                  ; $C5ED 73
                  CALL NOTE_DECODE           ; $C5EE CD F7 C5
                  POP HL                     ; $C5F1 E1
                  LD A,(HL)                  ; $C5F2 7E
                  OR 2                       ; $C5F3 F6 02
                  LD (HL),A                  ; $C5F5 77
                  RET                        ; $C5F6 C9
NOTE_DECODE:      PUSH HL                    ; $C5F7 E5 <- $C5EE
                  LD B,A                     ; $C5F8 47
                  AND 3                      ; $C5F9 E6 03
                  LD DE,5                    ; $C5FB 11 05 00
                  ADD HL,DE                  ; $C5FE 19
                  LD (HL),A                  ; $C5FF 77
                  CP 3                       ; $C600 FE 03
                  PUSH HL                    ; $C602 E5
                  JP Z,L_C60C                ; $C603 CA 0C C6
                  CALL L_C711                ; $C606 CD 11 C7
                  JP L_C60F                  ; $C609 C3 0F C6
L_C60C:           CALL L_C74B                ; $C60C CD 4B C7 <- $C603
L_C60F:           LD A,B                     ; $C60F 78 <- $C609
                  RRCA                       ; $C610 0F
                  RRCA                       ; $C611 0F
                  LD B,A                     ; $C612 47
                  AND 3                      ; $C613 E6 03
                  INC A                      ; $C615 3C
                  POP HL                     ; $C616 E1
                  INC HL                     ; $C617 23
                  LD (HL),A                  ; $C618 77
                  INC HL                     ; $C619 23
                  INC HL                     ; $C61A 23
                  LD (HL),0                  ; $C61B 36 00
                  LD A,B                     ; $C61D 78
                  RRCA                       ; $C61E 0F
                  RRCA                       ; $C61F 0F
                  POP HL                     ; $C620 E1
                  LD E,(HL)                  ; $C621 5E
                  INC HL                     ; $C622 23
                  LD D,(HL)                  ; $C623 56
                  AND 3                      ; $C624 E6 03
                  CP 2                       ; $C626 FE 02
                  JP Z,L_C642                ; $C628 CA 42 C6
                  DEC A                      ; $C62B 3D
                  JP Z,L_C636                ; $C62C CA 36 C6
                  PUSH HL                    ; $C62F E5
                  PUSH DE                    ; $C630 D5
                  CALL L_C642                ; $C631 CD 42 C6
                  POP DE                     ; $C634 D1
                  POP HL                     ; $C635 E1
L_C636:           CALL L_C7AB                ; $C636 CD AB C7 <- $C62C
                  LD HL,$0150                ; $C639 21 50 01
                  LD A,($0154)               ; $C63C 3A 54 01
                  AND (HL)                   ; $C63F A6
                  LD (HL),A                  ; $C640 77
                  RET                        ; $C641 C9
L_C642:           DEC DE                     ; $C642 1B <- $C628,$C631
                  LD A,6                     ; $C643 3E 06
                  OUT ($20),A                ; $C645 D3 20
                  LD A,(DE)                  ; $C647 1A
                  OUT ($60),A                ; $C648 D3 60
                  INC DE                     ; $C64A 13
                  LD A,($0151)               ; $C64B 3A 51 01
                  OUT ($20),A                ; $C64E D3 20
                  LD A,(DE)                  ; $C650 1A
                  OUT ($60),A                ; $C651 D3 60
                  INC DE                     ; $C653 13
                  LD (HL),D                  ; $C654 72
                  DEC HL                     ; $C655 2B
                  LD (HL),E                  ; $C656 73
                  LD A,(DE)                  ; $C657 1A
                  LD DE,7                    ; $C658 11 07 00
                  ADD HL,DE                  ; $C65B 19
                  LD (HL),A                  ; $C65C 77
                  LD HL,$0150                ; $C65D 21 50 01
                  LD A,($0154)               ; $C660 3A 54 01
                  RLCA                       ; $C663 07
                  RLCA                       ; $C664 07
                  RLCA                       ; $C665 07
                  AND (HL)                   ; $C666 A6
                  LD (HL),A                  ; $C667 77
                  RET                        ; $C668 C9
PLAY_STREAM:      EX DE,HL                   ; $C669 EB <- $C5DE
                  LD HL,($0155)              ; $C66A 2A 55 01
                  LD C,L                     ; $C66D 4D
                  EX DE,HL                   ; $C66E EB
                  INC HL                     ; $C66F 23
                  LD B,(HL)                  ; $C670 46
                  INC HL                     ; $C671 23
                  BIT 7,(HL)                 ; $C672 CB 7E
                  JP NZ,L_C694               ; $C674 C2 94 C6
                  PUSH HL                    ; $C677 E5
                  INC HL                     ; $C678 23
                  INC HL                     ; $C679 23
                  INC (HL)                   ; $C67A 34
                  POP DE                     ; $C67B D1
                  LD A,(DE)                  ; $C67C 1A
                  CP (HL)                    ; $C67D BE
                  RET NZ                     ; $C67E C0
                  LD (HL),0                  ; $C67F 36 00
                  DEC HL                     ; $C681 2B
                  DEC (HL)                   ; $C682 35
                  JP NZ,L_C785               ; $C683 C2 85 C7
                  DEC HL                     ; $C686 2B
                  LD A,(SCREEN_END_LO)       ; $C687 3A 5E 01
                  CP $5A                     ; $C68A FE 5A
                  JP NZ,L_C698               ; $C68C C2 98 C6
                  LD A,(HL)                  ; $C68F 7E
                  RLCA                       ; $C690 07
                  SET 7,(HL)                 ; $C691 CB FE
                  RET NC                     ; $C693 D0
L_C694:           LD A,(HL)                  ; $C694 7E <- $C674
                  AND $7F                    ; $C695 E6 7F
                  LD (HL),A                  ; $C697 77
L_C698:           LD DE,$FFFA                ; $C698 11 FA FF <- $C68C
                  ADD HL,DE                  ; $C69B 19
                  LD E,(HL)                  ; $C69C 5E
                  INC HL                     ; $C69D 23
                  LD D,(HL)                  ; $C69E 56
                  EX DE,HL                   ; $C69F EB
                  LD A,(SCREEN_END_LO)       ; $C6A0 3A 5E 01
                  CP $5A                     ; $C6A3 FE 5A
                  JP NZ,L_C6AC               ; $C6A5 C2 AC C6
                  DEC HL                     ; $C6A8 2B
                  JP L_C6AD                  ; $C6A9 C3 AD C6
L_C6AC:           INC HL                     ; $C6AC 23 <- $C6A5
L_C6AD:           LD A,(HL)                  ; $C6AD 7E <- $C6A9
                  CP $EE                     ; $C6AE FE EE
                  INC DE                     ; $C6B0 13
                  INC DE                     ; $C6B1 13
                  INC DE                     ; $C6B2 13
                  JP NZ,L_C6BC               ; $C6B3 C2 BC C6
                  LD C,A                     ; $C6B6 4F
                  LD A,(DE)                  ; $C6B7 1A
                  AND $FD                    ; $C6B8 E6 FD
                  LD (DE),A                  ; $C6BA 12
                  RET                        ; $C6BB C9
L_C6BC:           CP $FF                     ; $C6BC FE FF <- $C6B3
                  JP NZ,L_C6DF               ; $C6BE C2 DF C6
                  LD A,(SCREEN_END_LO)       ; $C6C1 3A 5E 01
                  CP $5A                     ; $C6C4 FE 5A
                  JP Z,L_C6D9                ; $C6C6 CA D9 C6
                  XOR A                      ; $C6C9 AF
L_C6CA:           LD (DE),A                  ; $C6CA 12 <- $C6DC
                  LD HL,$0150                ; $C6CB 21 50 01
                  LD A,(HL)                  ; $C6CE 7E
                  OR C                       ; $C6CF B1
                  LD (HL),A                  ; $C6D0 77
                  CP $7F                     ; $C6D1 FE 7F
                  RET NZ                     ; $C6D3 C0
                  XOR A                      ; $C6D4 AF
                  LD ($02),A                 ; $C6D5 32 02 00
                  RET                        ; $C6D8 C9
L_C6D9:           LD A,(DE)                  ; $C6D9 1A <- $C6C6
                  AND $FC                    ; $C6DA E6 FC
                  JP L_C6CA                  ; $C6DC C3 CA C6
L_C6DF:           LD A,(DE)                  ; $C6DF 1A <- $C6BE
                  AND $C0                    ; $C6E0 E6 C0
                  CP $40                     ; $C6E2 FE 40
                  EX DE,HL                   ; $C6E4 EB
                  JP Z,L_C703                ; $C6E5 CA 03 C7
                  CP $80                     ; $C6E8 FE 80
                  PUSH HL                    ; $C6EA E5
                  JP Z,L_C6F3                ; $C6EB CA F3 C6
                  PUSH DE                    ; $C6EE D5
                  CALL L_C703                ; $C6EF CD 03 C7
                  POP DE                     ; $C6F2 D1
L_C6F3:           LD HL,($0155)              ; $C6F3 2A 55 01 <- $C6EB
                  LD A,H                     ; $C6F6 7C
                  OUT ($20),A                ; $C6F7 D3 20
                  LD A,(DE)                  ; $C6F9 1A
                  OUT ($60),A                ; $C6FA D3 60
                  POP HL                     ; $C6FC E1
                  DEC HL                     ; $C6FD 2B
                  DEC HL                     ; $C6FE 2B
                  DEC HL                     ; $C6FF 2B
                  JP L_C798                  ; $C700 C3 98 C7
L_C703:           DEC HL                     ; $C703 2B <- $C6E5,$C6EF
                  DEC HL                     ; $C704 2B
                  DEC HL                     ; $C705 2B
                  CALL L_C7AB                ; $C706 CD AB C7
                  DEC HL                     ; $C709 2B
                  DEC HL                     ; $C70A 2B
                  LD A,(HL)                  ; $C70B 7E
                  CP 3                       ; $C70C FE 03
                  JP Z,L_C74B                ; $C70E CA 4B C7
L_C711:           LD A,($0151)               ; $C711 3A 51 01 <- $C606
                  OUT ($20),A                ; $C714 D3 20
                  DEC HL                     ; $C716 2B
                  DEC HL                     ; $C717 2B
                  LD D,(HL)                  ; $C718 56
                  DEC HL                     ; $C719 2B
                  LD E,(HL)                  ; $C71A 5E
                  LD A,(DE)                  ; $C71B 1A
                  AND 15                     ; $C71C E6 0F
                  OUT ($60),A                ; $C71E D3 60
                  RET                        ; $C720 C9
NOTE_PERIOD:      LD DE,$C49F                ; $C721 11 9F C4 <- $C7AD
                  LD A,(HL)                  ; $C724 7E
                  AND 15                     ; $C725 E6 0F
                  RLCA                       ; $C727 07
                  ADD A,E                    ; $C728 83
                  LD C,A                     ; $C729 4F
                  LD A,0                     ; $C72A 3E 00
                  ADC A,D                    ; $C72C 8A
                  LD B,A                     ; $C72D 47
                  LD A,(HL)                  ; $C72E 7E
                  RRCA                       ; $C72F 0F
                  RRCA                       ; $C730 0F
                  RRCA                       ; $C731 0F
                  RRCA                       ; $C732 0F
                  AND 15                     ; $C733 E6 0F
                  LD D,A                     ; $C735 57
                  LD A,(BC)                  ; $C736 0A
                  LD E,A                     ; $C737 5F
                  INC BC                     ; $C738 03
                  LD A,(BC)                  ; $C739 0A
                  LD B,A                     ; $C73A 47
                  LD C,E                     ; $C73B 4B
L_C73C:           DEC D                      ; $C73C 15 <- $C748
                  RET Z                      ; $C73D C8
                  LD A,B                     ; $C73E 78
                  RRA                        ; $C73F 1F
                  PUSH AF                    ; $C740 F5
                  AND 15                     ; $C741 E6 0F
                  LD B,A                     ; $C743 47
                  POP AF                     ; $C744 F1
                  LD A,C                     ; $C745 79
                  RRA                        ; $C746 1F
                  LD C,A                     ; $C747 4F
                  JP L_C73C                  ; $C748 C3 3C C7
L_C74B:           LD A,($0151)               ; $C74B 3A 51 01 <- $C60C,$C70E
                  OUT ($20),A                ; $C74E D3 20
                  LD A,$1F                   ; $C750 3E 1F
                  OUT ($60),A                ; $C752 D3 60
                  LD A,13                    ; $C754 3E 0D
                  OUT ($20),A                ; $C756 D3 20
                  DEC HL                     ; $C758 2B
                  DEC HL                     ; $C759 2B
                  DEC HL                     ; $C75A 2B
                  LD E,(HL)                  ; $C75B 5E
                  INC HL                     ; $C75C 23
                  LD D,(HL)                  ; $C75D 56
                  LD A,(DE)                  ; $C75E 1A
                  RRCA                       ; $C75F 0F
                  RRCA                       ; $C760 0F
                  RRCA                       ; $C761 0F
                  RRCA                       ; $C762 0F
                  AND 15                     ; $C763 E6 0F
                  OUT ($60),A                ; $C765 D3 60
                  LD A,11                    ; $C767 3E 0B
                  OUT ($20),A                ; $C769 D3 20
                  INC DE                     ; $C76B 13
                  LD A,(DE)                  ; $C76C 1A
                  OUT ($60),A                ; $C76D D3 60
                  LD A,12                    ; $C76F 3E 0C
                  OUT ($20),A                ; $C771 D3 20
                  INC DE                     ; $C773 13
                  LD A,(DE)                  ; $C774 1A
                  OUT ($60),A                ; $C775 D3 60
                  RET                        ; $C777 C9
L_C778:           LD A,L                     ; $C778 7D <- $C7B9
                  OUT ($20),A                ; $C779 D3 20
                  LD A,C                     ; $C77B 79
                  OUT ($60),A                ; $C77C D3 60
                  LD A,H                     ; $C77E 7C
                  OUT ($20),A                ; $C77F D3 20
                  LD A,B                     ; $C781 78
                  OUT ($60),A                ; $C782 D3 60
                  RET                        ; $C784 C9
L_C785:           LD A,B                     ; $C785 78 <- $C683
                  CP 2                       ; $C786 FE 02
                  RET NZ                     ; $C788 C0
                  LD A,($0151)               ; $C789 3A 51 01
                  OUT ($20),A                ; $C78C D3 20
                  IN A,($40)                 ; $C78E DB 40
                  OR A                       ; $C790 B7
                  JP Z,L_C795                ; $C791 CA 95 C7
                  DEC A                      ; $C794 3D
L_C795:           OUT ($60),A                ; $C795 D3 60 <- $C791
                  RET                        ; $C797 C9
L_C798:           PUSH DE                    ; $C798 D5 <- $C700,$C7B2
                  INC DE                     ; $C799 13
                  LD A,(DE)                  ; $C79A 1A
                  LD (HL),D                  ; $C79B 72
                  DEC HL                     ; $C79C 2B
                  LD (HL),E                  ; $C79D 73
                  LD DE,7                    ; $C79E 11 07 00
                  ADD HL,DE                  ; $C7A1 19
                  LD (HL),A                  ; $C7A2 77
                  AND A                      ; $C7A3 A7
                  JP NZ,L_C7A9               ; $C7A4 C2 A9 C7
                  LD (HL),2                  ; $C7A7 36 02
L_C7A9:           POP DE                     ; $C7A9 D1 <- $C7A4
                  RET                        ; $C7AA C9
L_C7AB:           PUSH HL                    ; $C7AB E5 <- $C636,$C706
                  EX DE,HL                   ; $C7AC EB
                  CALL NOTE_PERIOD           ; $C7AD CD 21 C7
                  EX DE,HL                   ; $C7B0 EB
                  POP HL                     ; $C7B1 E1
                  CALL L_C798                ; $C7B2 CD 98 C7
                  PUSH HL                    ; $C7B5 E5
                  LD HL,($0152)              ; $C7B6 2A 52 01
                  CALL L_C778                ; $C7B9 CD 78 C7
                  POP HL                     ; $C7BC E1
                  RET                        ; $C7BD C9
; --- dados $C7BE-$C7CD: registradores do MC6845 (cartao de 80 colunas) ---
MC6845_REGS:
        defb $00,$00,$00,$00,$0B,$4B,$0B,$A0  ; $C7BE .....K..
        defb $19,$18,$02,$1A,$6D,$5C,$50,$6D  ; $C7C6 ....m\Pm

; =====================================================================
; $C7CE  VIDEO TEXTO: HOME/init 32 e 80 colunas, banco VRAM, PUTCHAR e controles, scroll
; =====================================================================
HOME_INIT:        LD A,($0F)                 ; $C7CE 3A 0F 00 <- $C021,$C2A4,$CEB1,$D48E,$D511,$F9E9 +1
                  OR A                       ; $C7D1 B7
                  JP Z,INIT_32COL            ; $C7D2 CA 33 C8
                  LD HL,$C7BE                ; $C7D5 21 BE C7
                  LD B,$10                   ; $C7D8 06 10
L_C7DA:           DEC B                      ; $C7DA 05 <- $C7E2
                  LD A,B                     ; $C7DB 78
                  OUT ($10),A                ; $C7DC D3 10
                  LD A,(HL)                  ; $C7DE 7E
                  OUT ($11),A                ; $C7DF D3 11
                  INC HL                     ; $C7E1 23
                  JP NZ,L_C7DA               ; $C7E2 C2 DA C7
                  CALL INIT_80COL            ; $C7E5 CD EC C7
                  CALL CLEAR_80COL           ; $C7E8 CD 18 C8
                  RET                        ; $C7EB C9
INIT_80COL:       LD HL,$50                  ; $C7EC 21 50 00 <- $C7E5
                  LD (DLNG),HL               ; $C7EF 22 13 01
                  LD HL,$2780                ; $C7F2 21 80 27
                  LD (SCREEN_END),HL         ; $C7F5 22 65 01
                  LD HL,$CB3F                ; $C7F8 21 3F CB
                  LD (CURSOR_SHOW_VEC),HL    ; $C7FB 22 F7 00
                  LD HL,$CB3F                ; $C7FE 21 3F CB
                  LD (CURSOR_HIDE_VEC),HL    ; $C801 22 F9 00
                  LD HL,$2000                ; $C804 21 00 20
                  LD (SNAM),HL               ; $C807 22 63 01
L_C80A:           LD (CURSOR_POS),HL         ; $C80A 22 5B 01 <- $C9E7
                  LD (LINE_START),HL         ; $C80D 22 59 01
                  XOR A                      ; $C810 AF
                  LD (LCNT),A                ; $C811 32 5D 01
                  CALL CURSOR_80             ; $C814 CD 3F CB
                  RET                        ; $C817 C9
CLEAR_80COL:      LD HL,(SCREEN_END)         ; $C818 2A 65 01 <- $C7E8,$CA02
                  LD DE,$50                  ; $C81B 11 50 00
                  ADD HL,DE                  ; $C81E 19
                  EX DE,HL                   ; $C81F EB
                  LD HL,(SNAM)               ; $C820 2A 63 01
                  CALL VRAM_TOGGLE           ; $C823 CD 90 C8
L_C826:           LD (HL),$20                ; $C826 36 20 <- $C82C,$C876
                  INC HL                     ; $C828 23
                  CALL CMP_HL_DE             ; $C829 CD 0B DC
                  JP NZ,L_C826               ; $C82C C2 26 C8
                  CALL VRAM_HIDE             ; $C82F CD 79 C8
                  RET                        ; $C832 C9
INIT_32COL:       LD A,1                     ; $C833 3E 01 <- $C7D2
                  LD (PORT80_SHADOW),A       ; $C835 32 F5 00
                  OUT ($80),A                ; $C838 D3 80
                  CALL CLEAR_32COL           ; $C83A CD 6D C8
                  CALL TEXT_VARS             ; $C83D CD 41 C8
                  RET                        ; $C840 C9
TEXT_VARS:        LD HL,$20                  ; $C841 21 20 00 <- $C83D
                  LD (DLNG),HL               ; $C844 22 13 01
                  LD HL,$8000                ; $C847 21 00 80
                  LD (SNAM),HL               ; $C84A 22 63 01
L_C84D:           LD (CURSOR_POS),HL         ; $C84D 22 5B 01 <- $C9E1
                  LD (LINE_START),HL         ; $C850 22 59 01
                  XOR A                      ; $C853 AF
                  LD (LCNT),A                ; $C854 32 5D 01
                  LD HL,$8200                ; $C857 21 00 82
                  LD (SCREEN_END),HL         ; $C85A 22 65 01
                  LD HL,$CB1D                ; $C85D 21 1D CB
                  LD (CURSOR_SHOW_VEC),HL    ; $C860 22 F7 00
                  LD HL,$CB2D                ; $C863 21 2D CB
                  LD (CURSOR_HIDE_VEC),HL    ; $C866 22 F9 00
                  CALL CURSOR_INV            ; $C869 CD 1D CB
                  RET                        ; $C86C C9
CLEAR_32COL:      LD HL,$8000                ; $C86D 21 00 80 <- $C83A,$C9F4
                  LD DE,$97FF                ; $C870 11 FF 97
                  CALL VRAM_SHOW             ; $C873 CD 86 C8
                  JP L_C826                  ; $C876 C3 26 C8
VRAM_HIDE:        PUSH AF                    ; $C879 F5 <- $C82F,$C93A,$CB29,$D424,$D481,$D4F0
                  XOR A                      ; $C87A AF
                  OUT ($12),A                ; $C87B D3 12
                  LD A,(PORT80_SHADOW)       ; $C87D 3A F5 00
                  OR 1                       ; $C880 F6 01
                  OUT ($80),A                ; $C882 D3 80
                  POP AF                     ; $C884 F1
                  RET                        ; $C885 C9
VRAM_SHOW:        PUSH AF                    ; $C886 F5 <- $C873,$C8A3,$CA2C,$CB1D,$D3DE,$D475 +1
                  LD A,(PORT80_SHADOW)       ; $C887 3A F5 00
                  AND $FE                    ; $C88A E6 FE
                  OUT ($80),A                ; $C88C D3 80
                  POP AF                     ; $C88E F1
                  RET                        ; $C88F C9
VRAM_TOGGLE:      PUSH AF                    ; $C890 F5 <- $C823,$C8A6,$CA23
                  LD A,1                     ; $C891 3E 01
                  OUT ($12),A                ; $C893 D3 12
                  POP AF                     ; $C895 F1
                  RET                        ; $C896 C9
PUTCHAR:          PUSH HL                    ; $C897 E5 <- $C00C,$C0E2,$DB5E,$DB90,$F1B8
                  PUSH DE                    ; $C898 D5
                  PUSH BC                    ; $C899 C5
                  PUSH AF                    ; $C89A F5
                  LD HL,$C8A9                ; $C89B 21 A9 C8
                  PUSH HL                    ; $C89E E5
                  LD A,($0F)                 ; $C89F 3A 0F 00
                  OR A                       ; $C8A2 B7
                  JP Z,VRAM_SHOW             ; $C8A3 CA 86 C8
                  JP VRAM_TOGGLE             ; $C8A6 C3 90 C8
                  LD HL,$012D                ; $C8A9 21 2D 01
                  LD A,(HL)                  ; $C8AC 7E
                  RLCA                       ; $C8AD 07
                  JP C,L_C958                ; $C8AE DA 58 C9
                  LD A,C                     ; $C8B1 79
                  CP $1B                     ; $C8B2 FE 1B
                  JP Z,L_C950                ; $C8B4 CA 50 C9
                  CP $20                     ; $C8B7 FE 20
                  JP C,L_C8C7                ; $C8B9 DA C7 C8
                  CP $3D                     ; $C8BC FE 3D
                  JP NZ,L_C8F4               ; $C8BE C2 F4 C8 [MC-1000A]
                  LD A,(HL)                  ; $C8C1 7E
                  RRCA                       ; $C8C2 0F
                  JP NC,L_C8F9               ; $C8C3 D2 F9 C8
                  LD A,C                     ; $C8C6 79
L_C8C7:           CP 7                       ; $C8C7 FE 07 <- $C8B9
                  JP Z,L_CA08                ; $C8C9 CA 08 CA
                  CP 8                       ; $C8CC FE 08
                  JP Z,L_CA3F                ; $C8CE CA 3F CA
                  CP 12                      ; $C8D1 FE 0C
                  JP Z,L_CA62                ; $C8D3 CA 62 CA
                  CP 10                      ; $C8D6 FE 0A
                  JP Z,L_CA8C                ; $C8D8 CA 8C CA
                  CP 13                      ; $C8DB FE 0D
                  JP Z,L_CA79                ; $C8DD CA 79 CA
                  CP $1E                     ; $C8E0 FE 1E
                  JP Z,L_C9D4                ; $C8E2 CA D4 C9
                  CP 11                      ; $C8E5 FE 0B
                  JP Z,L_CAB1                ; $C8E7 CA B1 CA
                  CP $1A                     ; $C8EA FE 1A
                  JP Z,L_C9ED                ; $C8EC CA ED C9
                  CP $3D                     ; $C8EF FE 3D
                  JP Z,L_C958                ; $C8F1 CA 58 C9
L_C8F4:           CP $7F                     ; $C8F4 FE 7F <- $C8BE
                  JP Z,L_CADF                ; $C8F6 CA DF CA
L_C8F9:           PUSH AF                    ; $C8F9 F5 <- $C8C3
                  LD HL,(CURSOR_POS)         ; $C8FA 2A 5B 01
                  LD A,C                     ; $C8FD 79
                  LD (HL),A                  ; $C8FE 77
                  POP AF                     ; $C8FF F1
L_C900:           LD A,(DLNG)                ; $C900 3A 13 01 <- $CA76
                  LD B,A                     ; $C903 47
                  LD A,(LCNT)                ; $C904 3A 5D 01
                  INC A                      ; $C907 3C
                  CP B                       ; $C908 B8
                  JP NZ,L_C90D               ; $C909 C2 0D C9
                  XOR A                      ; $C90C AF
L_C90D:           LD (LCNT),A                ; $C90D 32 5D 01 <- $C909
                  INC HL                     ; $C910 23
                  PUSH AF                    ; $C911 F5
                  EX DE,HL                   ; $C912 EB
                  LD HL,(SCREEN_END)         ; $C913 2A 65 01
                  EX DE,HL                   ; $C916 EB
                  LD A,H                     ; $C917 7C
                  CP D                       ; $C918 BA
                  JP NZ,L_C921               ; $C919 C2 21 C9
                  LD A,L                     ; $C91C 7D
                  CP E                       ; $C91D BB
                  JP NC,L_C93E               ; $C91E D2 3E C9
L_C921:           POP AF                     ; $C921 F1 <- $C919
                  CALL Z,L_C942              ; $C922 CC 42 C9
L_C925:           LD (CURSOR_POS),HL         ; $C925 22 5B 01 <- $CA3C,$CAAE,$CADC
                  CALL CURSOR_SHOW           ; $C928 CD 55 CB
                  XOR A                      ; $C92B AF
                  LD ($012F),A               ; $C92C 32 2F 01
L_C92F:           LD HL,$012D                ; $C92F 21 2D 01 <- $C98B,$C9BC,$C9C1,$C9CB,$C9CE,$C9F7 +9
                  LD A,(HL)                  ; $C932 7E
                  AND 2                      ; $C933 E6 02
                  LD (HL),A                  ; $C935 77
L_C936:           POP AF                     ; $C936 F1 <- $C955,$C962,$C970
                  POP BC                     ; $C937 C1
                  POP DE                     ; $C938 D1
                  POP HL                     ; $C939 E1
                  CALL VRAM_HIDE             ; $C93A CD 79 C8
                  RET                        ; $C93D C9
L_C93E:           POP AF                     ; $C93E F1 <- $C91E
                  JP SCROLL                  ; $C93F C3 0E CA
L_C942:           PUSH HL                    ; $C942 E5 <- $C922
                  LD HL,(DLNG)               ; $C943 2A 13 01
                  EX DE,HL                   ; $C946 EB
                  LD HL,(LINE_START)         ; $C947 2A 59 01
                  ADD HL,DE                  ; $C94A 19
                  LD (LINE_START),HL         ; $C94B 22 59 01
                  POP HL                     ; $C94E E1
                  RET                        ; $C94F C9
L_C950:           LD HL,$012D                ; $C950 21 2D 01 <- $C8B4
                  SET 0,(HL)                 ; $C953 CB C6
                  JP L_C936                  ; $C955 C3 36 C9
L_C958:           LD HL,$012D                ; $C958 21 2D 01 <- $C8AE,$C8F1
                  BIT 7,(HL)                 ; $C95B CB 7E
                  JP NZ,L_C965               ; $C95D C2 65 C9
                  SET 7,(HL)                 ; $C960 CB FE
                  JP L_C936                  ; $C962 C3 36 C9
L_C965:           BIT 6,(HL)                 ; $C965 CB 76 <- $C95D
                  LD A,C                     ; $C967 79
                  JP NZ,L_C973               ; $C968 C2 73 C9
                  LD ($0115),A               ; $C96B 32 15 01
                  SET 6,(HL)                 ; $C96E CB F6
                  JP L_C936                  ; $C970 C3 36 C9
L_C973:           LD ($0116),A               ; $C973 32 16 01 <- $C968
                  LD HL,($0115)              ; $C976 2A 15 01
                  LD A,L                     ; $C979 7D
                  OR H                       ; $C97A B4
                  JP Z,L_C9D4                ; $C97B CA D4 C9
                  LD A,($0F)                 ; $C97E 3A 0F 00
                  OR A                       ; $C981 B7
                  LD B,$10                   ; $C982 06 10
                  JP Z,L_C989                ; $C984 CA 89 C9
                  LD B,$18                   ; $C987 06 18
L_C989:           LD A,L                     ; $C989 7D <- $C984
                  CP B                       ; $C98A B8
                  JP NC,L_C92F               ; $C98B D2 2F C9
                  LD A,H                     ; $C98E 7C
                  CP $20                     ; $C98F FE 20
                  JP NC,L_C9BF               ; $C991 D2 BF C9
                  NOP                        ; $C994 00 [MC-1000A]
                  NOP                        ; $C995 00 [MC-1000A]
                  LD H,A                     ; $C996 67
L_C997:           EX DE,HL                   ; $C997 EB <- $C9D1
                  INC E                      ; $C998 1C
                  LD A,(DLNG)                ; $C999 3A 13 01
                  LD C,A                     ; $C99C 4F
                  LD B,0                     ; $C99D 06 00
                  CALL CURSOR_HIDE           ; $C99F CD 5B CB
                  LD HL,(SNAM)               ; $C9A2 2A 63 01
L_C9A5:           DEC E                      ; $C9A5 1D <- $C9AA
                  JP Z,L_C9AD                ; $C9A6 CA AD C9
                  ADD HL,BC                  ; $C9A9 09
                  JP L_C9A5                  ; $C9AA C3 A5 C9
L_C9AD:           LD (LINE_START),HL         ; $C9AD 22 59 01 <- $C9A6
                  LD C,D                     ; $C9B0 4A
                  ADD HL,BC                  ; $C9B1 09
                  LD (CURSOR_POS),HL         ; $C9B2 22 5B 01
                  CALL CURSOR_SHOW           ; $C9B5 CD 55 CB
                  LD A,D                     ; $C9B8 7A
                  LD (LCNT),A                ; $C9B9 32 5D 01
                  JP L_C92F                  ; $C9BC C3 2F C9
L_C9BF:           CP $70                     ; $C9BF FE 70 <- $C991
                  JP NC,L_C92F               ; $C9C1 D2 2F C9
                  SUB $20                    ; $C9C4 D6 20
                  LD H,A                     ; $C9C6 67
                  LD A,(DLNG)                ; $C9C7 3A 13 01
                  CP H                       ; $C9CA BC
                  JP Z,L_C92F                ; $C9CB CA 2F C9
                  JP C,L_C92F                ; $C9CE DA 2F C9
                  JP L_C997                  ; $C9D1 C3 97 C9
L_C9D4:           CALL CURSOR_HIDE           ; $C9D4 CD 5B CB <- $C8E2,$C97B
                  LD HL,(SNAM)               ; $C9D7 2A 63 01
                  LD A,($0F)                 ; $C9DA 3A 0F 00
                  OR A                       ; $C9DD B7
                  JP NZ,L_C9E7               ; $C9DE C2 E7 C9
                  CALL L_C84D                ; $C9E1 CD 4D C8
                  JP L_C9F7                  ; $C9E4 C3 F7 C9
L_C9E7:           CALL L_C80A                ; $C9E7 CD 0A C8 <- $C9DE
                  JP L_C9F7                  ; $C9EA C3 F7 C9
L_C9ED:           LD A,($0F)                 ; $C9ED 3A 0F 00 <- $C8EC
                  OR A                       ; $C9F0 B7
                  JP NZ,L_C9FA               ; $C9F1 C2 FA C9
                  CALL CLEAR_32COL           ; $C9F4 CD 6D C8
L_C9F7:           JP L_C92F                  ; $C9F7 C3 2F C9 <- $C9E4,$C9EA,$C9FF,$CA05
L_C9FA:           LD A,(COL80_FLAG)          ; $C9FA 3A 2D 01 <- $C9F1
                  AND 2                      ; $C9FD E6 02
                  JP Z,L_C9F7                ; $C9FF CA F7 C9
                  CALL CLEAR_80COL           ; $CA02 CD 18 C8
                  JP L_C9F7                  ; $CA05 C3 F7 C9
L_CA08:           CALL BEEP                  ; $CA08 CD FC C0 <- $C8C9
                  JP L_C92F                  ; $CA0B C3 2F C9
SCROLL:           PUSH BC                    ; $CA0E C5 <- $C93F,$CAA2
                  LD HL,(SNAM)               ; $CA0F 2A 63 01
                  PUSH HL                    ; $CA12 E5
                  LD DE,(DLNG)               ; $CA13 ED 5B 13 01
                  ADD HL,DE                  ; $CA17 19
                  POP DE                     ; $CA18 D1
                  LD A,($0F)                 ; $CA19 3A 0F 00
                  OR A                       ; $CA1C B7
                  JP Z,L_CA29                ; $CA1D CA 29 CA
                  LD BC,$0730                ; $CA20 01 30 07 [MC-1000A]
                  CALL VRAM_TOGGLE           ; $CA23 CD 90 C8
                  JP L_CA2F                  ; $CA26 C3 2F CA
L_CA29:           LD BC,$01E0                ; $CA29 01 E0 01 <- $CA1D [MC-1000A]
                  CALL VRAM_SHOW             ; $CA2C CD 86 C8
L_CA2F:           JP scroll_tramp            ; $CA2F C3 14 F6 <- $CA26 [MC-1000A]
        defb $59,$01                          ; $CA32 Y. (nao alcancado: sobra/codigo morto/dado)
L_CA34:           EX DE,HL                   ; $CA34 EB <- $F623
                  LD HL,(LCNT)               ; $CA35 2A 5D 01
                  LD H,0                     ; $CA38 26 00
                  ADD HL,DE                  ; $CA3A 19
                  POP BC                     ; $CA3B C1
                  JP L_C925                  ; $CA3C C3 25 C9
L_CA3F:           LD HL,(SNAM)               ; $CA3F 2A 63 01 <- $C8CE
                  EX DE,HL                   ; $CA42 EB
                  LD HL,(CURSOR_POS)         ; $CA43 2A 5B 01
                  CALL CMP_HL_DE             ; $CA46 CD 0B DC
                  CALL Z,BEEP                ; $CA49 CC FC C0
                  JP Z,L_C92F                ; $CA4C CA 2F C9
                  CALL CURSOR_HIDE           ; $CA4F CD 5B CB
                  LD HL,(CURSOR_POS)         ; $CA52 2A 5B 01
                  DEC HL                     ; $CA55 2B
                  LD (CURSOR_POS),HL         ; $CA56 22 5B 01
                  CALL CURSOR_HIDE           ; $CA59 CD 5B CB
                  CALL L_CB11                ; $CA5C CD 11 CB
                  JP L_C92F                  ; $CA5F C3 2F C9
L_CA62:           LD HL,(CURSOR_POS)         ; $CA62 2A 5B 01 <- $C8D3
                  LD DE,(SCREEN_END)         ; $CA65 ED 5B 65 01
                  DEC DE                     ; $CA69 1B [MC-1000A]
                  CALL CMP_HL_DE             ; $CA6A CD 0B DC
                  CALL Z,BEEP                ; $CA6D CC FC C0
                  JP Z,L_C92F                ; $CA70 CA 2F C9
                  CALL CURSOR_HIDE           ; $CA73 CD 5B CB
                  JP L_C900                  ; $CA76 C3 00 C9
L_CA79:           CALL CURSOR_HIDE           ; $CA79 CD 5B CB <- $C8DD
                  LD HL,(LINE_START)         ; $CA7C 2A 59 01
                  LD (CURSOR_POS),HL         ; $CA7F 22 5B 01
                  CALL CURSOR_SHOW           ; $CA82 CD 55 CB
                  XOR A                      ; $CA85 AF
                  LD (LCNT),A                ; $CA86 32 5D 01
                  JP L_C92F                  ; $CA89 C3 2F C9
L_CA8C:           CALL CURSOR_HIDE           ; $CA8C CD 5B CB <- $C8D8
                  LD HL,(CURSOR_POS)         ; $CA8F 2A 5B 01
                  LD BC,(DLNG)               ; $CA92 ED 4B 13 01
                  ADD HL,BC                  ; $CA96 09
                  LD DE,(SCREEN_END)         ; $CA97 ED 5B 65 01
                  LD A,H                     ; $CA9B 7C
                  CP D                       ; $CA9C BA
                  JP NZ,L_CAA5               ; $CA9D C2 A5 CA
                  LD A,L                     ; $CAA0 7D
                  CP E                       ; $CAA1 BB
                  JP NC,SCROLL               ; $CAA2 D2 0E CA
L_CAA5:           PUSH HL                    ; $CAA5 E5 <- $CA9D
                  LD HL,(LINE_START)         ; $CAA6 2A 59 01
                  ADD HL,BC                  ; $CAA9 09
                  LD (LINE_START),HL         ; $CAAA 22 59 01
                  POP HL                     ; $CAAD E1
                  JP L_C925                  ; $CAAE C3 25 C9
L_CAB1:           LD HL,(SNAM)               ; $CAB1 2A 63 01 <- $C8E7
                  LD DE,(DLNG)               ; $CAB4 ED 5B 13 01
                  ADD HL,DE                  ; $CAB8 19
                  EX DE,HL                   ; $CAB9 EB
                  LD HL,(CURSOR_POS)         ; $CABA 2A 5B 01
                  CALL CMP_HL_DE             ; $CABD CD 0B DC
                  CALL C,BEEP                ; $CAC0 DC FC C0
                  JP C,L_C92F                ; $CAC3 DA 2F C9
                  LD DE,(DLNG)               ; $CAC6 ED 5B 13 01
                  LD HL,(LINE_START)         ; $CACA 2A 59 01
                  XOR A                      ; $CACD AF
                  SBC HL,DE                  ; $CACE ED 52
                  LD (LINE_START),HL         ; $CAD0 22 59 01
                  CALL CURSOR_HIDE           ; $CAD3 CD 5B CB
                  XOR A                      ; $CAD6 AF
                  LD HL,(CURSOR_POS)         ; $CAD7 2A 5B 01
                  SBC HL,DE                  ; $CADA ED 52
                  JP L_C925                  ; $CADC C3 25 C9
L_CADF:           JP del_tramp               ; $CADF C3 F2 F5 <- $C8F6 [MC-1000A]
; --- codigo orfao/morto em $CAE2 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD BC,$5B2A                ; $CAE2 01 2A 5B
                  LD BC,$0BCD                ; $CAE5 01 CD 0B
                  CALL C,$2FCA               ; $CAE8 DC CA 2F
                  RET                        ; $CAEB C9
; --- codigo orfao/morto em $CAEC (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  CALL L_CB11                ; $CAEC CD 11 CB
                  LD HL,(CURSOR_POS)         ; $CAEF 2A 5B 01
                  LD (HL),$20                ; $CAF2 36 20
                  DEC HL                     ; $CAF4 2B
                  LD (HL),$20                ; $CAF5 36 20
                  CALL CURSOR_SHOW           ; $CAF7 CD 55 CB
                  LD (CURSOR_POS),HL         ; $CAFA 22 5B 01
                  JP L_C92F                  ; $CAFD C3 2F C9
L_CB00:           LD HL,(LINE_START)         ; $CB00 2A 59 01 <- $CB15
                  LD BC,(DLNG)               ; $CB03 ED 4B 13 01
                  XOR A                      ; $CB07 AF
                  SBC HL,BC                  ; $CB08 ED 42
                  LD (LINE_START),HL         ; $CB0A 22 59 01
                  LD A,(DLNG)                ; $CB0D 3A 13 01
                  RET                        ; $CB10 C9
L_CB11:           LD A,(LCNT)                ; $CB11 3A 5D 01 <- $CA5C,$CAEC,$F602
                  OR A                       ; $CB14 B7
                  CALL Z,L_CB00              ; $CB15 CC 00 CB
                  DEC A                      ; $CB18 3D
                  LD (LCNT),A                ; $CB19 32 5D 01
                  RET                        ; $CB1C C9
CURSOR_INV:       CALL VRAM_SHOW             ; $CB1D CD 86 C8 <- $C869,$CB36
                  PUSH HL                    ; $CB20 E5
                  LD HL,(CURSOR_POS)         ; $CB21 2A 5B 01
                  LD A,(HL)                  ; $CB24 7E
                  XOR $80                    ; $CB25 EE 80
                  LD (HL),A                  ; $CB27 77
                  POP HL                     ; $CB28 E1
                  CALL VRAM_HIDE             ; $CB29 CD 79 C8
                  RET                        ; $CB2C C9
CURSOR_ERASE:     PUSH AF                    ; $CB2D F5
                  LD A,($012F)               ; $CB2E 3A 2F 01
                  AND 1                      ; $CB31 E6 01
                  JP NZ,L_CB39               ; $CB33 C2 39 CB
                  CALL CURSOR_INV            ; $CB36 CD 1D CB
L_CB39:           XOR A                      ; $CB39 AF <- $CB33
                  LD ($012F),A               ; $CB3A 32 2F 01
                  POP AF                     ; $CB3D F1
                  RET                        ; $CB3E C9
CURSOR_80:        PUSH HL                    ; $CB3F E5 <- $C814
                  LD HL,(CURSOR_POS)         ; $CB40 2A 5B 01
                  LD A,14                    ; $CB43 3E 0E
                  OUT ($10),A                ; $CB45 D3 10
                  LD A,H                     ; $CB47 7C
                  SUB $20                    ; $CB48 D6 20
                  OUT ($11),A                ; $CB4A D3 11
                  LD A,15                    ; $CB4C 3E 0F
                  OUT ($10),A                ; $CB4E D3 10
                  LD A,L                     ; $CB50 7D
                  OUT ($11),A                ; $CB51 D3 11
                  POP HL                     ; $CB53 E1
                  RET                        ; $CB54 C9

; =====================================================================
; $CB55  CURSOR indireto ($00F7/$00F9), VRAM grafica, placar/numeros/digito do modo de jogo
; =====================================================================
CURSOR_SHOW:      PUSH HL                    ; $CB55 E5 <- $C0F1,$C928,$C9B5,$CA82,$CAF7,$E15C +1
                  LD HL,(CURSOR_SHOW_VEC)    ; $CB56 2A F7 00
                  EX (SP),HL                 ; $CB59 E3
                  RET                        ; $CB5A C9
CURSOR_HIDE:      PUSH HL                    ; $CB5B E5 <- $C99F,$C9D4,$CA4F,$CA59,$CA73,$CA79 +4
                  LD HL,(CURSOR_HIDE_VEC)    ; $CB5C 2A F9 00
                  EX (SP),HL                 ; $CB5F E3
                  RET                        ; $CB60 C9
VRAM_CLEAR:       LD HL,$8000                ; $CB61 21 00 80 <- $C030,$CB84,$CD9C
VRAM_FILL:        LD (HL),B                  ; $CB64 70 <- $C033,$CB69
                  INC HL                     ; $CB65 23
                  LD A,H                     ; $CB66 7C
                  CP $88                     ; $CB67 FE 88
                  JP NZ,VRAM_FILL            ; $CB69 C2 64 CB
                  RET                        ; $CB6C C9
DRAW_5LINES:      LD B,5                     ; $CB6D 06 05 <- $C036
L_CB6F:           LD A,(DE)                  ; $CB6F 1A <- $CB79
                  LD (HL),A                  ; $CB70 77
                  INC DE                     ; $CB71 13
                  PUSH DE                    ; $CB72 D5
                  LD DE,$20                  ; $CB73 11 20 00
                  ADD HL,DE                  ; $CB76 19
                  POP DE                     ; $CB77 D1
                  DEC B                      ; $CB78 05
                  JP NZ,L_CB6F               ; $CB79 C2 6F CB
                  RET                        ; $CB7C C9
SCORE_SCREEN:     LD A,$88                   ; $CB7D 3E 88 <- $C039
                  OUT ($80),A                ; $CB7F D3 80
                  LD BC,0                    ; $CB81 01 00 00
                  CALL VRAM_CLEAR            ; $CB84 CD 61 CB
                  LD A,(PLAY_FLAG)           ; $CB87 3A 04 01
DRAW_NUMBER:      LD DE,$8040                ; $CB8A 11 40 80 <- $C03C
DRAW_SCORE_NUM:   LD H,0                     ; $CB8D 26 00 <- $C03F,$CDA9,$CE5F
DRAW_NUMBER2:     JP digit_clamp             ; $CB8F C3 B0 FB <- $C057,$CE2A,$CE6A [MC-1000A]
                  LD A,(BC)                  ; $CB92 0A
                  JP C,L_CB9A                ; $CB93 DA 9A CB
                  INC B                      ; $CB96 04
                  JP L_CB91                  ; $CB97 C3 91 CB
L_CB9A:           ADD A,10                   ; $CB9A C6 0A <- $CB93
                  PUSH AF                    ; $CB9C F5
                  LD A,B                     ; $CB9D 78
                  OR H                       ; $CB9E B4
                  JP NZ,L_CBA4               ; $CB9F C2 A4 CB
                  LD B,14                    ; $CBA2 06 0E
L_CBA4:           PUSH DE                    ; $CBA4 D5 <- $CB9F
                  CALL DRAW_DIGIT            ; $CBA5 CD AD CB
                  POP DE                     ; $CBA8 D1
                  INC DE                     ; $CBA9 13
                  INC DE                     ; $CBAA 13
                  POP AF                     ; $CBAB F1
                  LD B,A                     ; $CBAC 47
DRAW_DIGIT:       JP digit_draw              ; $CBAD C3 BB FB <- $C042,$CBA5,$CDB2,$CDBA,$CE22 [MC-1000A]
L_CBB0:           ADD A,10                   ; $CBB0 C6 0A <- $CBB3,$FBCD
                  DEC B                      ; $CBB2 05
                  JP NZ,L_CBB0               ; $CBB3 C2 B0 CB
                  PUSH BC                    ; $CBB6 C5
                  LD C,A                     ; $CBB7 4F
                  LD HL,$CCFF                ; $CBB8 21 FF CC
                  ADD HL,BC                  ; $CBBB 09
                  POP BC                     ; $CBBC C1
                  LD B,5                     ; $CBBD 06 05
L_CBBF:           LD A,(HL)                  ; $CBBF 7E <- $CBD1
                  ADD A,C                    ; $CBC0 81
                  LD (DE),A                  ; $CBC1 12
                  INC HL                     ; $CBC2 23
                  INC DE                     ; $CBC3 13
                  LD A,(HL)                  ; $CBC4 7E
                  ADD A,C                    ; $CBC5 81
                  LD (DE),A                  ; $CBC6 12
                  INC HL                     ; $CBC7 23
                  EX DE,HL                   ; $CBC8 EB
                  PUSH BC                    ; $CBC9 C5
                  LD BC,$1F                  ; $CBCA 01 1F 00
                  ADD HL,BC                  ; $CBCD 09
                  POP BC                     ; $CBCE C1
                  EX DE,HL                   ; $CBCF EB
                  DEC B                      ; $CBD0 05
                  JP NZ,L_CBBF               ; $CBD1 C2 BF CB
                  RET                        ; $CBD4 C9
GAME_TOPIC:       CP 8                       ; $CBD5 FE 08 <- $C045,$C3C6
                  JP Z,GAME_NEXT_TOPIC       ; $CBD7 CA 00 CC
                  PUSH AF                    ; $CBDA F5
                  LD A,1                     ; $CBDB 3E 01
                  LD (MODE_FLAG),A           ; $CBDD 32 06 01
                  LD A,(PLAY_FLAG)           ; $CBE0 3A 04 01
                  PUSH HL                    ; $CBE3 E5
                  LD HL,$0157                ; $CBE4 21 57 01
                  CP (HL)                    ; $CBE7 BE
                  JP Z,L_CBFD                ; $CBE8 CA FD CB
                  LD HL,$0126                ; $CBEB 21 26 01
                  INC (HL)                   ; $CBEE 34
                  JP NZ,L_CBFD               ; $CBEF C2 FD CB
                  LD (HL),$FD                ; $CBF2 36 FD
                  LD (RECORD_COUNT),A        ; $CBF4 32 57 01
                  LD HL,$010B                ; $CBF7 21 0B 01
                  LD (RECORD_PTR),HL         ; $CBFA 22 09 01
L_CBFD:           POP HL                     ; $CBFD E1 <- $CBE8,$CBEF
                  POP AF                     ; $CBFE F1
                  RET                        ; $CBFF C9
GAME_NEXT_TOPIC:  LD A,(MODE_FLAG)           ; $CC00 3A 06 01 <- $CBD7
                  INC A                      ; $CC03 3C
                  RET Z                      ; $CC04 C8
                  LD BC,$01F4                ; $CC05 01 F4 01
                  CALL DELAY                 ; $CC08 CD 0E C3
                  LD HL,$0104                ; $CC0B 21 04 01
                  LD A,(MODE_FLAG)           ; $CC0E 3A 06 01
                  AND A                      ; $CC11 A7
                  JP NZ,L_CC1F               ; $CC12 C2 1F CC
                  INC (HL)                   ; $CC15 34
                  LD A,($0105)               ; $CC16 3A 05 01
                  CP (HL)                    ; $CC19 BE
                  JP NC,L_CC1F               ; $CC1A D2 1F CC
                  LD (HL),1                  ; $CC1D 36 01
L_CC1F:           LD A,(HL)                  ; $CC1F 7E <- $CC12,$CC1A
                  ADD A,A                    ; $CC20 87
                  ADD A,(HL)                 ; $CC21 86
                  LD E,A                     ; $CC22 5F
                  LD D,0                     ; $CC23 16 00
                  LD HL,$01FD                ; $CC25 21 FD 01
                  ADD HL,DE                  ; $CC28 19
                  JP L_C1C4                  ; $CC29 C3 C4 C1

; =====================================================================
; $CC2C  [MC-1000A] RESIDENTE CLEAR2 frag_cont (ex-JSTICK morto): continuacao/loader + stubs
; =====================================================================
CLEAR2_CONT:      PUSH HL                    ; $CC2C E5 [MC-1000A]
                  CALL CLEAR2_VALIDATE       ; $CC2D CD 81 CC [MC-1000A]
                  JP Z,CLEAR2_ACTIVATE       ; $CC30 CA 41 CF [MC-1000A]
                  LD A,(PORT80_SHADOW)       ; $CC33 3A F5 00 [MC-1000A]
                  PUSH AF                    ; $CC36 F5 [MC-1000A]
                  LD HL,$FCF0                ; $CC37 21 F0 FC [MC-1000A]
                  LD DE,$018D                ; $CC3A 11 8D 01 [MC-1000A]
                  LD BC,6                    ; $CC3D 01 06 00 [MC-1000A]
                  LDIR                       ; $CC40 ED B0 [MC-1000A]
                  LD HL,$C2B5                ; $CC42 21 B5 C2 [MC-1000A]
                  CALL PRINT_STR             ; $CC45 CD DE C0 [MC-1000A]
c2_retry:         CALL CAS_LOAD_NAME         ; $CC48 CD 62 C1 <- $CC4B,$CC50,$CC5B [MC-1000A]
                  JR NZ,c2_retry             ; $CC4B 20 FB [MC-1000A]
                  CALL CMP_FILENAME          ; $CC4D CD 6D EA [MC-1000A]
                  JR NZ,c2_retry             ; $CC50 20 F6 [MC-1000A]
                  LD HL,$3800                ; $CC52 21 00 38 [MC-1000A]
                  LD (CAS_START),HL          ; $CC55 22 FB 00 [MC-1000A]
                  CALL CAS_LOAD_DATA         ; $CC58 CD 88 C1 [MC-1000A]
                  JR NZ,c2_retry             ; $CC5B 20 EB [MC-1000A]
                  POP AF                     ; $CC5D F1 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $CC5E 32 F5 00 [MC-1000A]
                  OUT ($80),A                ; $CC61 D3 80 [MC-1000A]
                  CALL CLEAR2_VALIDATE       ; $CC63 CD 81 CC [MC-1000A]
                  JP NZ,c2_error             ; $CC66 C2 58 CF [MC-1000A]
                  JP CLEAR2_ACTIVATE         ; $CC69 C3 41 CF [MC-1000A]
varload_stub:     CALL FIND_VAR              ; $CC6C CD 84 E4 <- $E392 [MC-1000A]
                  JP VEC_1                   ; $CC6F C3 73 00 [MC-1000A]
alloc_stub:       LD DE,4                    ; $CC72 11 04 00 [MC-1000A]
                  RET                        ; $CC75 C9 [MC-1000A]
wc_cap:           LD HL,$3800                ; $CC76 21 00 38 <- $DB37 [MC-1000A]
                  JP WC_STORE                ; $CC79 C3 18 EA [MC-1000A]
; --- codigo orfao/morto em $CC7C (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  CP $4B                     ; $CC7C FE 4B
                  JP NZ,L_CC83               ; $CC7E C2 83 CC [MC-1000A]

; =====================================================================
; $CC81  [MC-1000A] RESIDENTE CLEAR2 frag_val (ex-JSTICK morto): validacao + stubs
; =====================================================================
CLEAR2_VALIDATE:  LD HL,($385A)              ; $CC81 2A 5A 38 <- $CC2D,$CC63 [MC-1000A]
                  LD A,L                     ; $CC84 7D [MC-1000A]
                  CP $49                     ; $CC85 FE 49 [MC-1000A]
                  RET NZ                     ; $CC87 C0 [MC-1000A]
                  LD A,H                     ; $CC88 7C [MC-1000A]
                  CP $41                     ; $CC89 FE 41 [MC-1000A]
                  RET NZ                     ; $CC8B C0 [MC-1000A]
                  LD HL,$3800                ; $CC8C 21 00 38 [MC-1000A]
                  LD BC,$03BA                ; $CC8F 01 BA 03 [MC-1000A]
                  LD DE,0                    ; $CC92 11 00 00 [MC-1000A]
val_lp:           LD A,(HL)                  ; $CC95 7E <- $CCA0 [MC-1000A]
                  ADD A,E                    ; $CC96 83 [MC-1000A]
                  LD E,A                     ; $CC97 5F [MC-1000A]
                  INC HL                     ; $CC98 23 [MC-1000A]
                  LD A,(HL)                  ; $CC99 7E [MC-1000A]
                  ADC A,D                    ; $CC9A 8A [MC-1000A]
                  LD D,A                     ; $CC9B 57 [MC-1000A]
                  INC HL                     ; $CC9C 23 [MC-1000A]
                  DEC BC                     ; $CC9D 0B [MC-1000A]
                  LD A,B                     ; $CC9E 78 [MC-1000A]
                  OR C                       ; $CC9F B1 [MC-1000A]
                  JR NZ,val_lp               ; $CCA0 20 F3 [MC-1000A]
                  LD A,D                     ; $CCA2 7A [MC-1000A]
                  OR E                       ; $CCA3 B3 [MC-1000A]
                  RET                        ; $CCA4 C9 [MC-1000A]
suffix_stub:      SUB $24                    ; $CCA5 D6 24 [MC-1000A]
                  JR NZ,suf_go               ; $CCA7 20 0A [MC-1000A]
                  INC A                      ; $CCA9 3C [MC-1000A]
                  LD (STRING_FLAG),A         ; $CCAA 32 90 03 [MC-1000A]
                  RRCA                       ; $CCAD 0F [MC-1000A]
                  ADD A,C                    ; $CCAE 81 [MC-1000A]
                  LD C,A                     ; $CCAF 4F [MC-1000A]
                  CALL CHRGET                ; $CCB0 CD A0 DD [MC-1000A]
suf_go:           JP L_E4B7                  ; $CCB3 C3 B7 E4 <- $CCA7 [MC-1000A]
func_stub:        LD BC,$D561                ; $CCB6 01 61 D5 [MC-1000A]
                  RET                        ; $CCB9 C9

; =====================================================================
; $CCBA  MODO DE JOGO: shape, shape+colisao, fonte de digitos (dados), recordes, placar
; =====================================================================
SHAPE_DRAW_ROM:   JP shape_draw              ; $CCBA C3 2D FB <- $C051 [MC-1000A]
; --- codigo orfao/morto em $CCBD (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
L_CCBD:           LD A,(DE)                  ; $CCBD 1A <- $CCD0
                  CP $FF                     ; $CCBE FE FF
                  JP Z,L_CCD3                ; $CCC0 CA D3 CC
                  LD C,A                     ; $CCC3 4F
                  RLCA                       ; $CCC4 07
                  LD B,$FF                   ; $CCC5 06 FF
                  JP C,L_CCCB                ; $CCC7 DA CB CC
                  INC B                      ; $CCCA 04
L_CCCB:           ADD HL,BC                  ; $CCCB 09 <- $CCC7
                  INC DE                     ; $CCCC 13
                  LD A,(DE)                  ; $CCCD 1A
                  LD (HL),A                  ; $CCCE 77
                  INC DE                     ; $CCCF 13
                  JP L_CCBD                  ; $CCD0 C3 BD CC
L_CCD3:           POP BC                     ; $CCD3 C1 <- $CCC0,$CCE1
                  POP DE                     ; $CCD4 D1
                  POP HL                     ; $CCD5 E1
                  RET                        ; $CCD6 C9
SHAPE_COLL_ROM:   JP shape_coll              ; $CCD7 C3 65 FB <- $C054 [MC-1000A]
; --- codigo orfao/morto em $CCDA (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  XOR A                      ; $CCDA AF
                  LD (COLLISION),A           ; $CCDB 32 25 01
L_CCDE:           LD A,(DE)                  ; $CCDE 1A <- $CCFC
                  CP $FF                     ; $CCDF FE FF
                  JP Z,L_CCD3                ; $CCE1 CA D3 CC
                  LD C,A                     ; $CCE4 4F
                  RLCA                       ; $CCE5 07
                  LD B,$FF                   ; $CCE6 06 FF
                  JP C,L_CCEC                ; $CCE8 DA EC CC
                  INC B                      ; $CCEB 04
L_CCEC:           ADD HL,BC                  ; $CCEC 09 <- $CCE8
                  INC DE                     ; $CCED 13
                  LD A,(DE)                  ; $CCEE 1A
                  CP (HL)                    ; $CCEF BE
                  JP Z,L_CCF8                ; $CCF0 CA F8 CC
                  LD A,1                     ; $CCF3 3E 01
                  LD (COLLISION),A           ; $CCF5 32 25 01
L_CCF8:           POP BC                     ; $CCF8 C1 <- $CCF0
                  PUSH BC                    ; $CCF9 C5
                  LD (HL),C                  ; $CCFA 71
                  INC DE                     ; $CCFB 13
                  JP L_CCDE                  ; $CCFC C3 DE CC
; --- dados $CCFF-$CD94: fonte de digitos grandes do modo de jogo (5 linhas x 2 bytes por digito) ---
DIGIT_FONT:
        defb $05,$54,$04,$04,$04,$04,$04,$04  ; $CCFF .T......
        defb $05,$54,$00,$40,$01,$40,$00,$40  ; $CD07 .T.@.@.@
        defb $00,$40,$01,$50,$05,$54,$00,$04  ; $CD0F .@.P.T..
        defb $05,$54,$04,$00,$05,$54,$05,$54  ; $CD17 .T...T.T
        defb $00,$04,$01,$54,$00,$04,$05,$54  ; $CD1F ...T...T
        defb $00,$50,$01,$10,$04,$10,$05,$54  ; $CD27 .P.....T
        defb $00,$10,$05,$54,$04,$00,$05,$54  ; $CD2F ...T...T
        defb $00,$04,$05,$54,$05,$54,$04,$00  ; $CD37 ...T.T..
        defb $05,$54,$04,$04,$05,$54,$05,$54  ; $CD3F .T...T.T
        defb $00,$04,$00,$10,$00,$40,$01,$00  ; $CD47 .....@..
        defb $05,$54,$04,$04,$05,$54,$04,$04  ; $CD4F .T...T..
        defb $05,$54,$05,$54,$04,$04,$05,$54  ; $CD57 .T.T...T
        defb $00,$04,$05,$54,$04,$00,$15,$55  ; $CD5F ...T...U
        defb $55,$55,$15,$55,$04,$00,$00,$10  ; $CD67 UU.U....
        defb $55,$54,$55,$55,$55,$54,$00,$10  ; $CD6F UTUUUT..
        defb $00,$01,$40,$04,$10,$10,$04,$40  ; $CD77 ..@....@
        defb $01,$00,$04,$04,$01,$10,$00,$40  ; $CD7F .......@
        defb $01,$10,$04,$04,$00,$00,$00,$00  ; $CD87 ........
        defb $00,$00,$00,$00,$00,$00          ; $CD8F ......
RECORD_SCREEN:    LD A,$88                   ; $CD95 3E 88 <- $C04B
                  OUT ($80),A                ; $CD97 D3 80
                  LD BC,$5555                ; $CD99 01 55 55
                  CALL VRAM_CLEAR            ; $CD9C CD 61 CB
                  LD A,(RECORD_COUNT)        ; $CD9F 3A 57 01
                  LD HL,$0A0B                ; $CDA2 21 0B 0A
                  PUSH HL                    ; $CDA5 E5
                  LD DE,$8020                ; $CDA6 11 20 80
                  CALL DRAW_SCORE_NUM        ; $CDA9 CD 8D CB
                  POP HL                     ; $CDAC E1
                  PUSH HL                    ; $CDAD E5
                  LD B,H                     ; $CDAE 44
                  LD DE,$8028                ; $CDAF 11 28 80
                  CALL DRAW_DIGIT            ; $CDB2 CD AD CB
                  POP HL                     ; $CDB5 E1
                  LD B,L                     ; $CDB6 45
                  LD DE,$8034                ; $CDB7 11 34 80
                  CALL DRAW_DIGIT            ; $CDBA CD AD CB
                  LD HL,$8708                ; $CDBD 21 08 87
                  LD A,0                     ; $CDC0 3E 00
                  LD B,$16                   ; $CDC2 06 16
L_CDC4:           LD (HL),A                  ; $CDC4 77 <- $CDC7
                  INC HL                     ; $CDC5 23
                  DEC B                      ; $CDC6 05
                  JP NZ,L_CDC4               ; $CDC7 C2 C4 CD
                  LD DE,$802C                ; $CDCA 11 2C 80
                  LD B,8                     ; $CDCD 06 08
                  LD HL,$010B                ; $CDCF 21 0B 01
L_CDD2:           LD A,(RECORD_PTR)          ; $CDD2 3A 09 01 <- $CDF4
                  CP L                       ; $CDD5 BD
                  JP Z,L_CDF7                ; $CDD6 CA F7 CD
                  PUSH BC                    ; $CDD9 C5
                  LD A,(HL)                  ; $CDDA 7E
                  INC HL                     ; $CDDB 23
                  PUSH HL                    ; $CDDC E5
                  CALL SCORE_NUM_A           ; $CDDD CD 0F CE
                  LD HL,12                   ; $CDE0 21 0C 00
                  ADD HL,DE                  ; $CDE3 19
                  EX DE,HL                   ; $CDE4 EB
                  POP HL                     ; $CDE5 E1
                  LD A,(HL)                  ; $CDE6 7E
                  INC HL                     ; $CDE7 23
                  PUSH HL                    ; $CDE8 E5
                  CALL SCORE_NUM_A           ; $CDE9 CD 0F CE
                  LD HL,$D4                  ; $CDEC 21 D4 00
                  ADD HL,DE                  ; $CDEF 19
                  EX DE,HL                   ; $CDF0 EB
                  POP HL                     ; $CDF1 E1
                  POP BC                     ; $CDF2 C1
                  DEC B                      ; $CDF3 05
                  JP NZ,L_CDD2               ; $CDF4 C2 D2 CD
L_CDF7:           LD HL,$010B                ; $CDF7 21 0B 01 <- $CDD6
                  LD DE,$8748                ; $CDFA 11 48 87
                  CALL SCORE_NUM_B           ; $CDFD CD 2F CE
                  LD HL,$010C                ; $CE00 21 0C 01
                  LD DE,$8754                ; $CE03 11 54 87
                  CALL SCORE_NUM_B           ; $CE06 CD 2F CE
L_CE09:           CALL KEY                   ; $CE09 CD 1B C3 <- $CE0C
                  JP L_CE09                  ; $CE0C C3 09 CE
SCORE_NUM_A:      LD B,0                     ; $CE0F 06 00 <- $CDDD,$CDE9
L_CE11:           SUB $64                    ; $CE11 D6 64 <- $CE14
                  INC B                      ; $CE13 04
                  JP NC,L_CE11               ; $CE14 D2 11 CE
                  ADD A,$64                  ; $CE17 C6 64
                  DEC B                      ; $CE19 05
                  LD H,B                     ; $CE1A 60
                  JP Z,L_CE29                ; $CE1B CA 29 CE
                  PUSH DE                    ; $CE1E D5
                  PUSH AF                    ; $CE1F F5
                  DEC DE                     ; $CE20 1B
                  DEC DE                     ; $CE21 1B
                  CALL DRAW_DIGIT            ; $CE22 CD AD CB
                  POP AF                     ; $CE25 F1
                  POP DE                     ; $CE26 D1
                  LD H,1                     ; $CE27 26 01
L_CE29:           PUSH DE                    ; $CE29 D5 <- $CE1B
                  CALL DRAW_NUMBER2          ; $CE2A CD 8F CB
                  POP DE                     ; $CE2D D1
                  RET                        ; $CE2E C9
SCORE_NUM_B:      PUSH DE                    ; $CE2F D5 <- $CDFD,$CE06
                  LD DE,0                    ; $CE30 11 00 00
                  LD A,(RECORD_PTR)          ; $CE33 3A 09 01
                  LD B,A                     ; $CE36 47
L_CE37:           LD A,L                     ; $CE37 7D <- $CE45
                  CP B                       ; $CE38 B8
                  JP NC,L_CE48               ; $CE39 D2 48 CE
                  PUSH HL                    ; $CE3C E5
                  LD L,(HL)                  ; $CE3D 6E
                  LD H,0                     ; $CE3E 26 00
                  ADD HL,DE                  ; $CE40 19
                  EX DE,HL                   ; $CE41 EB
                  POP HL                     ; $CE42 E1
                  INC HL                     ; $CE43 23
                  INC HL                     ; $CE44 23
                  JP L_CE37                  ; $CE45 C3 37 CE
L_CE48:           LD B,0                     ; $CE48 06 00 <- $CE39
                  EX DE,HL                   ; $CE4A EB
                  LD DE,$FF9C                ; $CE4B 11 9C FF
L_CE4E:           ADD HL,DE                  ; $CE4E 19 <- $CE50
                  INC B                      ; $CE4F 04
                  JP C,L_CE4E                ; $CE50 DA 4E CE
                  LD DE,$64                  ; $CE53 11 64 00
                  ADD HL,DE                  ; $CE56 19
                  DEC B                      ; $CE57 05
                  JP Z,L_CE64                ; $CE58 CA 64 CE
                  POP DE                     ; $CE5B D1
                  PUSH DE                    ; $CE5C D5
                  PUSH HL                    ; $CE5D E5
                  LD A,B                     ; $CE5E 78
                  CALL DRAW_SCORE_NUM        ; $CE5F CD 8D CB
                  POP HL                     ; $CE62 E1
                  INC H                      ; $CE63 24
L_CE64:           POP DE                     ; $CE64 D1 <- $CE58
                  INC DE                     ; $CE65 13
                  INC DE                     ; $CE66 13
                  INC DE                     ; $CE67 13
                  INC DE                     ; $CE68 13
                  LD A,L                     ; $CE69 7D
                  CALL DRAW_NUMBER2          ; $CE6A CD 8F CB
                  RET                        ; $CE6D C9
RECORD_ADD:       JP record_guard            ; $CE6E C3 D0 FB <- $C04E [MC-1000A]
L_CE71:           LD A,L                     ; $CE71 7D <- $FBE1
                  CP $1B                     ; $CE72 FE 1B
                  JP NZ,L_CE87               ; $CE74 C2 87 CE
                  LD DE,$010D                ; $CE77 11 0D 01
                  LD HL,$010B                ; $CE7A 21 0B 01
                  LD B,14                    ; $CE7D 06 0E
L_CE7F:           LD A,(DE)                  ; $CE7F 1A <- $CE84
                  LD (HL),A                  ; $CE80 77
                  INC HL                     ; $CE81 23
                  INC DE                     ; $CE82 13
                  DEC B                      ; $CE83 05
                  JP NZ,L_CE7F               ; $CE84 C2 7F CE
L_CE87:           LD A,(SCORE_A)             ; $CE87 3A 23 01 <- $CE74
                  LD (HL),A                  ; $CE8A 77
                  INC HL                     ; $CE8B 23
                  LD A,(SCORE_B)             ; $CE8C 3A 24 01
                  LD (HL),A                  ; $CE8F 77
                  INC HL                     ; $CE90 23
                  LD (RECORD_PTR),HL         ; $CE91 22 09 01
                  RET                        ; $CE94 C9

; =====================================================================
; $CE95  BASIC: cold start [MC-1000A: CALL resident_init], silencia AY, EXIT/warm [vetor $C003 -> $FD29]
; =====================================================================
BASIC_COLD:       CALL resident_init         ; $CE95 CD 9F FF <- $C0BD,$D882 [MC-1000A]
                  LD ($0128),A               ; $CE98 32 28 01
                  LD (TRO_FLAG),A            ; $CE9B 32 57 03
                  LD (SLOW_FLAG),A           ; $CE9E 32 60 03
                  LD (GFX_MODE),A            ; $CEA1 32 58 03
                  LD (INVERSE_FLAG),A        ; $CEA4 32 52 03
                  LD (AUTO_FLAG),A           ; $CEA7 32 61 03
                  DEC A                      ; $CEAA 3D
                  LD (MODE_FLAG),A           ; $CEAB 32 06 01
                  LD (PALETTE),A             ; $CEAE 32 53 03
                  CALL HOME_INIT             ; $CEB1 CD CE C7
                  CALL BEEP                  ; $CEB4 CD FC C0
                  JP BASIC_EXIT              ; $CEB7 C3 D6 CE
AY_SILENCE:       XOR A                      ; $CEBA AF <- $DE6A,$FDCE,$FF9F
                  LD (VOICE3_BUSY),A         ; $CEBB 32 72 01
                  LD (VOICE2_BUSY),A         ; $CEBE 32 78 01
                  LD (VOICE1_BUSY),A         ; $CEC1 32 7E 01
                  LD ($01),A                 ; $CEC4 32 01 00
L_CEC7:           LD A,11                    ; $CEC7 3E 0B <- $DDFB,$DE4F
                  OUT ($20),A                ; $CEC9 D3 20
                  XOR A                      ; $CECB AF
                  OUT ($60),A                ; $CECC D3 60
                  LD A,12                    ; $CECE 3E 0C
                  OUT ($20),A                ; $CED0 D3 20
                  XOR A                      ; $CED2 AF
                  OUT ($60),A                ; $CED3 D3 60
                  RET                        ; $CED5 C9
BASIC_EXIT:       LD BC,$4E                  ; $CED6 01 4E 00 <- $CEB7
                  LD DE,$0300                ; $CED9 11 00 03
                  LD HL,$D792                ; $CEDC 21 92 D7
                  LDIR                       ; $CEDF ED B0
                  EX DE,HL                   ; $CEE1 EB
                  LD SP,HL                   ; $CEE2 F9
                  CALL RESET_STACK           ; $CEE3 CD C7 D9
                  CALL PRINT_CRLF            ; $CEE6 CD C7 E0
                  LD ($038D),A               ; $CEE9 32 8D 03
                  LD ($03D4),A               ; $CEEC 32 D4 03
                  LD HL,$0438                ; $CEEF 21 38 04
                  CALL RAM_SIZE              ; $CEF2 CD FD C2
                  LD DE,$FF00                ; $CEF5 11 00 FF
                  ADD HL,DE                  ; $CEF8 19
                  LD DE,$032C                ; $CEF9 11 2C 03
                  CALL CMP_HL_DE             ; $CEFC CD 0B DC
                  JP C,ERR_ENTRIES           ; $CEFF DA 3E D8
                  LD DE,$FE00                ; $CF02 11 00 FE
                  LD (MEMSIZ),HL             ; $CF05 22 92 03
                  ADD HL,DE                  ; $CF08 19
                  LD (STACK_TOP),HL          ; $CF09 22 45 03
                  CALL CLEAR_PROGRAM         ; $CF0C CD A2 D9
                  LD HL,(STACK_TOP)          ; $CF0F 2A 45 03
                  LD DE,$FFEF                ; $CF12 11 EF FF
                  ADD HL,DE                  ; $CF15 19
                  LD DE,$03D4                ; $CF16 11 D4 03
                  XOR A                      ; $CF19 AF
                  SBC HL,DE                  ; $CF1A ED 52
                  PUSH HL                    ; $CF1C E5
                  LD HL,$D542                ; $CF1D 21 42 D5
                  CALL PRINT_STR_ROM         ; $CF20 CD 34 E7
                  POP HL                     ; $CF23 E1
                  CALL PRINT_HL_DEC          ; $CF24 CD 8B EE
                  LD HL,$D538                ; $CF27 21 38 D5
                  CALL PRINT_STR_ROM         ; $CF2A CD 34 E7
BASIC_READY:      LD SP,$0351                ; $CF2D 31 51 03
                  CALL RESET_STACK           ; $CF30 CD C7 D9
                  JP MAIN_LOOP               ; $CF33 C3 8D D8

; =====================================================================
; $CF36  COMANDOS: WIDTH, [MC-1000A residente frag_act $CF41-$CF73], TEMPO, SOUND
; =====================================================================
CMD_WIDTH:        DEC HL                     ; $CF36 2B
                  CALL L_E996                ; $CF37 CD 96 E9
                  LD (WIDTH_CUR),A           ; $CF3A 32 42 03
                  LD ($0343),A               ; $CF3D 32 43 03
                  RET                        ; $CF40 C9
CLEAR2_ACTIVATE:  LD HL,$3800                ; $CF41 21 00 38 <- $CC30,$CC69 [MC-1000A]
                  LD DE,$70                  ; $CF44 11 70 00 [MC-1000A]
                  LD BC,$5A                  ; $CF47 01 5A 00 [MC-1000A]
                  LDIR                       ; $CF4A ED B0 [MC-1000A]
                  LD A,1                     ; $CF4C 3E 01 [MC-1000A]
                  LD (INT_FLAG),A            ; $CF4E 32 CA 00 [MC-1000A]
                  POP HL                     ; $CF51 E1 [MC-1000A]
                  LD BC,(CLEAR2_RET)         ; $CF52 ED 4B CB 00 [MC-1000A]
                  PUSH BC                    ; $CF56 C5 [MC-1000A]
                  RET                        ; $CF57 C9 [MC-1000A]
c2_error:         LD E,$22                   ; $CF58 1E 22 <- $CC66 [MC-1000A]
                  JP ERROR_HANDLER           ; $CF5A C3 56 D8 [MC-1000A]
oppush_stub:      PUSH BC                    ; $CF5D C5 [MC-1000A]
                  LD BC,$E2DF                ; $CF5E 01 DF E2 [MC-1000A]
                  PUSH BC                    ; $CF61 C5 [MC-1000A]
                  JP L_E332                  ; $CF62 C3 32 E3 [MC-1000A]
neg_stub:         LD D,$7D                   ; $CF65 16 7D [MC-1000A]
                  CALL FRMEVL_PREC           ; $CF67 CD D3 E2 [MC-1000A]
                  JP L_E386                  ; $CF6A C3 86 E3 [MC-1000A]
primary_stub:     XOR A                      ; $CF6D AF [MC-1000A]
                  LD (STRING_FLAG),A         ; $CF6E 32 90 03 [MC-1000A]
                  JP L_E348                  ; $CF71 C3 48 E3 [MC-1000A]
        defb $99,$E9                          ; $CF74 .. (nao alcancado: sobra/codigo morto/dado)
PARSE_2ARGS:      CALL GET_BYTE              ; $CF76 CD 99 E9 <- $CF9B,$CFDE,$FBF4
                  LD B,A                     ; $CF79 47
                  PUSH BC                    ; $CF7A C5
                  CALL SYNCHK                ; $CF7B CD 11 DC
                  defb $2C                    ; $CF7E byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $CF7F CD 99 E9
                  POP BC                     ; $CF82 C1
                  LD C,A                     ; $CF83 4F
                  PUSH BC                    ; $CF84 C5
                  CALL SYNCHK                ; $CF85 CD 11 DC
                  defb $2C                    ; $CF88 byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $CF89 CD 99 E9
                  CP 1                       ; $CF8C FE 01
                  JP C,ERR_FC                ; $CF8E DA F6 DE
                  CP 4                       ; $CF91 FE 04
                  JP NC,ERR_FC               ; $CF93 D2 F6 DE
                  CP 2                       ; $CF96 FE 02
                  POP BC                     ; $CF98 C1
                  RET                        ; $CF99 C9
CMD_TEMPO:        RET Z                      ; $CF9A C8
                  CALL PARSE_2ARGS           ; $CF9B CD 76 CF
                  PUSH AF                    ; $CF9E F5
                  LD A,C                     ; $CF9F 79
                  CP 0                       ; $CFA0 FE 00
                  JP C,ERR_FC                ; $CFA2 DA F6 DE
                  CP 4                       ; $CFA5 FE 04
                  JP NC,ERR_FC               ; $CFA7 D2 F6 DE
                  POP AF                     ; $CFAA F1
                  LD DE,$CEBA                ; $CFAB 11 BA CE
                  PUSH DE                    ; $CFAE D5
                  JR C,L_CFC5                ; $CFAF 38 14
                  JR Z,L_CFBC                ; $CFB1 28 09
                  LD A,B                     ; $CFB3 78
                  LD ($017B),A               ; $CFB4 32 7B 01
                  LD A,C                     ; $CFB7 79
                  LD (VOICE3_STATE),A        ; $CFB8 32 4B 01
                  RET                        ; $CFBB C9
L_CFBC:           LD A,B                     ; $CFBC 78 <- $CFB1
                  LD ($0175),A               ; $CFBD 32 75 01
                  LD A,C                     ; $CFC0 79
                  LD (VOICE2_STATE),A        ; $CFC1 32 42 01
                  RET                        ; $CFC4 C9
L_CFC5:           LD A,B                     ; $CFC5 78 <- $CFAF
                  LD ($016F),A               ; $CFC6 32 6F 01
                  LD A,C                     ; $CFC9 79
                  LD (VOICE1_STATE),A        ; $CFCA 32 39 01
                  RET                        ; $CFCD C9
CMD_SOUND:        RET Z                      ; $CFCE C8
                  PUSH HL                    ; $CFCF E5
                  LD A,($01)                 ; $CFD0 3A 01 00
                  OR A                       ; $CFD3 B7
                  JR NZ,L_CFDD               ; $CFD4 20 07
                  INC A                      ; $CFD6 3C
                  LD ($01),A                 ; $CFD7 32 01 00
                  CALL MUSIC_INIT            ; $CFDA CD E1 C1
L_CFDD:           POP HL                     ; $CFDD E1 <- $CFD4
                  CALL PARSE_2ARGS           ; $CFDE CD 76 CF
                  JR C,L_D003                ; $CFE1 38 20
                  JR Z,L_CFF4                ; $CFE3 28 0F
L_CFE5:           LD A,(VOICE1_BUSY)         ; $CFE5 3A 7E 01 <- $CFE9
                  OR A                       ; $CFE8 B7
                  JR NZ,L_CFE5               ; $CFE9 20 FA
                  LD A,B                     ; $CFEB 78
                  LD ($017D),A               ; $CFEC 32 7D 01
                  LD A,C                     ; $CFEF 79
                  LD (VOICE1_BUSY),A         ; $CFF0 32 7E 01
                  RET                        ; $CFF3 C9
L_CFF4:           LD A,(VOICE2_BUSY)         ; $CFF4 3A 78 01 <- $CFE3,$CFF8
                  OR A                       ; $CFF7 B7
                  JR NZ,L_CFF4               ; $CFF8 20 FA
                  LD A,B                     ; $CFFA 78
                  LD ($0177),A               ; $CFFB 32 77 01
                  LD A,C                     ; $CFFE 79
                  LD (VOICE2_BUSY),A         ; $CFFF 32 78 01
                  RET                        ; $D002 C9
L_D003:           LD A,(VOICE3_BUSY)         ; $D003 3A 72 01 <- $CFE1,$D007
                  OR A                       ; $D006 B7
                  JR NZ,L_D003               ; $D007 20 FA
                  LD A,B                     ; $D009 78
                  LD ($0171),A               ; $D00A 32 71 01
                  LD A,C                     ; $D00D 79
                  LD (VOICE3_BUSY),A         ; $D00E 32 72 01
                  RET                        ; $D011 C9

; =====================================================================
; $D012  COMANDOS: DRAW/UNDRAW, CALL, INVERSE/NORMAL, EDIT
; =====================================================================
CMD_UNDRAW:       XOR A                      ; $D012 AF
                  JR L_D017                  ; $D013 18 02
CMD_DRAW:         LD A,1                     ; $D015 3E 01
L_D017:           LD (GFX_FLAG),A            ; $D017 32 54 03 <- $D013
                  LD A,(GFX_MODE)            ; $D01A 3A 58 03
                  OR A                       ; $D01D B7
                  JP Z,L_D3AA                ; $D01E CA AA D3
                  PUSH HL                    ; $D021 E5
                  LD HL,($0359)              ; $D022 2A 59 03
                  EX (SP),HL                 ; $D025 E3
                  DEC HL                     ; $D026 2B
                  CALL CHRGET                ; $D027 CD A0 DD
                  LD A,(HL)                  ; $D02A 7E
                  CP $BF                     ; $D02B FE BF
                  JR Z,L_D065                ; $D02D 28 36
                  CP $BE                     ; $D02F FE BE
                  JR NZ,L_D034               ; $D031 20 01
                  INC HL                     ; $D033 23
L_D034:           CALL GET_BYTE              ; $D034 CD 99 E9 <- $D031
                  EX (SP),HL                 ; $D037 E3
                  ADD A,H                    ; $D038 84
L_D039:           LD H,A                     ; $D039 67 <- $D06D
                  EX (SP),HL                 ; $D03A E3
                  CALL SYNCHK                ; $D03B CD 11 DC
                  defb $2C                    ; $D03E byte inline ',' (consumido pelo CALL anterior)
                  LD A,(HL)                  ; $D03F 7E
                  CP $BF                     ; $D040 FE BF
                  JR Z,L_D06F                ; $D042 28 2B
                  CP $BE                     ; $D044 FE BE
                  JR NZ,L_D049               ; $D046 20 01
                  INC HL                     ; $D048 23
L_D049:           CALL GET_BYTE              ; $D049 CD 99 E9 <- $D046
                  EX (SP),HL                 ; $D04C E3
                  ADD A,L                    ; $D04D 85
L_D04E:           LD B,A                     ; $D04E 47 <- $D077
                  LD A,H                     ; $D04F 7C
                  LD HL,($0359)              ; $D050 2A 59 03
                  PUSH BC                    ; $D053 C5
                  PUSH AF                    ; $D054 F5
                  LD DE,$D05E                ; $D055 11 5E D0
                  PUSH DE                    ; $D058 D5
                  PUSH AF                    ; $D059 F5
                  LD A,B                     ; $D05A 78
                  JP L_D383                  ; $D05B C3 83 D3
DRAW_RET:         POP AF                     ; $D05E F1
                  POP BC                     ; $D05F C1
                  CALL LINE_DRAW             ; $D060 CD 33 D2
                  POP HL                     ; $D063 E1
                  RET                        ; $D064 C9
L_D065:           INC HL                     ; $D065 23 <- $D02D
                  CALL GET_BYTE              ; $D066 CD 99 E9
                  EX (SP),HL                 ; $D069 E3
                  LD B,A                     ; $D06A 47
                  LD A,H                     ; $D06B 7C
                  SUB B                      ; $D06C 90
                  JR L_D039                  ; $D06D 18 CA
L_D06F:           INC HL                     ; $D06F 23 <- $D042
                  CALL GET_BYTE              ; $D070 CD 99 E9
                  EX (SP),HL                 ; $D073 E3
                  LD B,A                     ; $D074 47
                  LD A,L                     ; $D075 7D
                  SUB B                      ; $D076 90
                  JR L_D04E                  ; $D077 18 D5
CMD_CALL:         CALL GET_LINENO            ; $D079 CD FB DE
                  PUSH HL                    ; $D07C E5
                  EX DE,HL                   ; $D07D EB
                  LD DE,$D083                ; $D07E 11 83 D0
                  PUSH DE                    ; $D081 D5
                  JP (HL)                    ; $D082 E9
CALL_RET:         POP HL                     ; $D083 E1
                  RET                        ; $D084 C9
CMD_INVERSE:      RET NZ                     ; $D085 C0
                  LD A,1                     ; $D086 3E 01
L_D088:           LD (INVERSE_FLAG),A        ; $D088 32 52 03 <- $D08E
                  RET                        ; $D08B C9
CMD_NORMAL:       RET NZ                     ; $D08C C0
                  XOR A                      ; $D08D AF
                  JR L_D088                  ; $D08E 18 F8
CMD_EDIT:         RET Z                      ; $D090 C8
                  PUSH HL                    ; $D091 E5
                  CALL GET_LINENO            ; $D092 CD FB DE
                  EX DE,HL                   ; $D095 EB
                  LD (CUR_LINE),HL           ; $D096 22 47 03
                  POP HL                     ; $D099 E1
                  LD DE,$0200                ; $D09A 11 00 02
                  LD B,1                     ; $D09D 06 01
L_D09F:           LD A,(HL)                  ; $D09F 7E <- $D0A7
                  OR A                       ; $D0A0 B7
                  JR Z,L_D0A9                ; $D0A1 28 06
                  LD (DE),A                  ; $D0A3 12
                  INC HL                     ; $D0A4 23
                  INC DE                     ; $D0A5 13
                  INC B                      ; $D0A6 04
                  JR L_D09F                  ; $D0A7 18 F6
L_D0A9:           LD A,B                     ; $D0A9 78 <- $D0A1
                  LD (FILNAM),A              ; $D0AA 32 8D 01
                  EX DE,HL                   ; $D0AD EB
                  LD ($018E),HL              ; $D0AE 22 8E 01
                  LD HL,(CUR_LINE)           ; $D0B1 2A 47 03
                  EX DE,HL                   ; $D0B4 EB
                  CALL FIND_LINE             ; $D0B5 CD 82 D9
                  LD E,14                    ; $D0B8 1E 0E
                  JP NC,ERROR_HANDLER        ; $D0BA D2 56 D8
                  LD HL,($018E)              ; $D0BD 2A 8E 01
                  INC BC                     ; $D0C0 03
                  INC BC                     ; $D0C1 03
                  INC BC                     ; $D0C2 03
                  INC BC                     ; $D0C3 03
L_D0C4:           LD A,(BC)                  ; $D0C4 0A <- $D0E8,$D0EC
                  OR A                       ; $D0C5 B7
                  JR Z,L_D0EE                ; $D0C6 28 26
                  INC BC                     ; $D0C8 03
                  JP P,L_D0EA                ; $D0C9 F2 EA D0
                  PUSH BC                    ; $D0CC C5
                  SUB $7F                    ; $D0CD D6 7F
                  LD C,A                     ; $D0CF 4F
                  LD DE,$D591                ; $D0D0 11 91 D5
L_D0D3:           LD A,(DE)                  ; $D0D3 1A <- $D0D6,$D0DA
                  INC DE                     ; $D0D4 13
                  OR A                       ; $D0D5 B7
                  JP P,L_D0D3                ; $D0D6 F2 D3 D0
                  DEC C                      ; $D0D9 0D
                  JR NZ,L_D0D3               ; $D0DA 20 F7
                  DEC DE                     ; $D0DC 1B
L_D0DD:           AND $7F                    ; $D0DD E6 7F <- $D0E4
                  LD (HL),A                  ; $D0DF 77
                  INC HL                     ; $D0E0 23
                  INC DE                     ; $D0E1 13
                  LD A,(DE)                  ; $D0E2 1A
                  OR A                       ; $D0E3 B7
                  JP P,L_D0DD                ; $D0E4 F2 DD D0
                  POP BC                     ; $D0E7 C1
                  JR L_D0C4                  ; $D0E8 18 DA
L_D0EA:           LD (HL),A                  ; $D0EA 77 <- $D0C9
                  INC HL                     ; $D0EB 23
                  JR L_D0C4                  ; $D0EC 18 D6
L_D0EE:           LD (HL),A                  ; $D0EE 77 <- $D0C6
                  POP HL                     ; $D0EF E1
L_D0F0:           LD HL,(CUR_LINE)           ; $D0F0 2A 47 03 <- $D211
                  CALL PRINT_HL_DEC          ; $D0F3 CD 8B EE
                  LD A,$20                   ; $D0F6 3E 20
                  CALL CHAR_OUT_PR           ; $D0F8 CD A6 F1
                  LD HL,($018E)              ; $D0FB 2A 8E 01
                  PUSH HL                    ; $D0FE E5
                  POP DE                     ; $D0FF D1
                  LD A,(FILNAM)              ; $D100 3A 8D 01
                  LD B,A                     ; $D103 47
L_D104:           CALL API_KEY               ; $D104 CD 06 C0 <- $D136,$D13B,$D13F,$D148,$D16E,$D183 +3
                  CP 13                      ; $D107 FE 0D
                  JP Z,L_D14A                ; $D109 CA 4A D1
                  CP $20                     ; $D10C FE 20
                  JP Z,L_D138                ; $D10E CA 38 D1
                  AND $DF                    ; $D111 E6 DF
                  CP $58                     ; $D113 FE 58
                  JP Z,L_D16B                ; $D115 CA 6B D1
                  CP $53                     ; $D118 FE 53
                  JP Z,L_D1C4                ; $D11A CA C4 D1
                  CP $49                     ; $D11D FE 49
                  JP Z,L_D17E                ; $D11F CA 7E D1
                  CP $44                     ; $D122 FE 44
                  JP Z,L_D1DB                ; $D124 CA DB D1
                  CP $4C                     ; $D127 FE 4C
                  JP Z,L_D1F2                ; $D129 CA F2 D1
                  CP $48                     ; $D12C FE 48
                  JP Z,L_D214                ; $D12E CA 14 D2
                  CP $51                     ; $D131 FE 51
                  JP Z,MAIN_LOOP             ; $D133 CA 8D D8
                  JR L_D104                  ; $D136 18 CC
L_D138:           LD A,B                     ; $D138 78 <- $D10E
                  CP $FF                     ; $D139 FE FF
                  JR Z,L_D104                ; $D13B 28 C7
                  LD A,(HL)                  ; $D13D 7E
                  OR A                       ; $D13E B7
                  JR Z,L_D104                ; $D13F 28 C3
                  LD (DE),A                  ; $D141 12
                  INC DE                     ; $D142 13
                  INC HL                     ; $D143 23
                  INC B                      ; $D144 04
                  CALL CHAR_OUT_PR           ; $D145 CD A6 F1
                  JR L_D104                  ; $D148 18 BA
L_D14A:           LD A,B                     ; $D14A 78 <- $D109,$D15A,$D188,$D1DD
                  CP $FF                     ; $D14B FE FF
                  JR Z,L_D15C                ; $D14D 28 0D
                  LD A,(HL)                  ; $D14F 7E
                  LD (DE),A                  ; $D150 12
                  INC HL                     ; $D151 23
                  INC DE                     ; $D152 13
                  INC B                      ; $D153 04
                  OR A                       ; $D154 B7
                  JR Z,L_D15C                ; $D155 28 05
                  CALL CHAR_OUT_PR           ; $D157 CD A6 F1
                  JR L_D14A                  ; $D15A 18 EE
L_D15C:           XOR A                      ; $D15C AF <- $D14D,$D155
                  LD (DE),A                  ; $D15D 12
                  LD HL,$FFFF                ; $D15E 21 FF FF
                  LD (CUR_LINE),HL           ; $D161 22 47 03
                  LD HL,$D901                ; $D164 21 01 D9
                  PUSH HL                    ; $D167 E5
                  JP L_E0C4                  ; $D168 C3 C4 E0
L_D16B:           LD A,B                     ; $D16B 78 <- $D115,$D17C
                  CP $FF                     ; $D16C FE FF
                  JP Z,L_D104                ; $D16E CA 04 D1
                  LD A,(HL)                  ; $D171 7E
                  OR A                       ; $D172 B7
                  JR Z,L_D17E                ; $D173 28 09
                  LD (DE),A                  ; $D175 12
                  INC HL                     ; $D176 23
                  INC DE                     ; $D177 13
                  INC B                      ; $D178 04
                  CALL CHAR_OUT_PR           ; $D179 CD A6 F1
                  JR L_D16B                  ; $D17C 18 ED
L_D17E:           CALL API_KEY               ; $D17E CD 06 C0 <- $D11F,$D173,$D18D,$D194,$D1C1,$D216
                  CP 3                       ; $D181 FE 03
                  JP Z,L_D104                ; $D183 CA 04 D1
                  CP 13                      ; $D186 FE 0D
                  JP Z,L_D14A                ; $D188 CA 4A D1
                  CP $20                     ; $D18B FE 20
                  JR C,L_D17E                ; $D18D 38 EF
                  LD C,A                     ; $D18F 4F
                  LD A,B                     ; $D190 78
                  CP $FE                     ; $D191 FE FE
                  LD A,C                     ; $D193 79
                  JR Z,L_D17E                ; $D194 28 E8
                  PUSH AF                    ; $D196 F5
                  PUSH DE                    ; $D197 D5
                  CALL CMP_HL_DE             ; $D198 CD 0B DC
                  JR NZ,L_D1B9               ; $D19B 20 1C
                  PUSH HL                    ; $D19D E5
                  POP DE                     ; $D19E D1
                  LD A,B                     ; $D19F 78
                  INC A                      ; $D1A0 3C
                  CP $FF                     ; $D1A1 FE FF
                  JR Z,L_D1B9                ; $D1A3 28 14
L_D1A5:           LD A,(HL)                  ; $D1A5 7E <- $D1AA
                  OR A                       ; $D1A6 B7
                  JR Z,L_D1AC                ; $D1A7 28 03
                  INC HL                     ; $D1A9 23
                  JR L_D1A5                  ; $D1AA 18 F9
L_D1AC:           LD A,(HL)                  ; $D1AC 7E <- $D1A7,$D1B6
                  INC HL                     ; $D1AD 23
                  LD (HL),A                  ; $D1AE 77
                  DEC HL                     ; $D1AF 2B
                  CALL CMP_HL_DE             ; $D1B0 CD 0B DC
                  JR Z,L_D1B8                ; $D1B3 28 03
                  DEC HL                     ; $D1B5 2B
                  JR L_D1AC                  ; $D1B6 18 F4
L_D1B8:           INC HL                     ; $D1B8 23 <- $D1B3
L_D1B9:           POP DE                     ; $D1B9 D1 <- $D19B,$D1A3
                  POP AF                     ; $D1BA F1
                  LD (DE),A                  ; $D1BB 12
                  INC DE                     ; $D1BC 13
                  INC B                      ; $D1BD 04
                  CALL CHAR_OUT_PR           ; $D1BE CD A6 F1
                  JP L_D17E                  ; $D1C1 C3 7E D1
L_D1C4:           LD A,B                     ; $D1C4 78 <- $D11A,$D1CF
                  CP $FF                     ; $D1C5 FE FF
                  JP Z,L_D104                ; $D1C7 CA 04 D1
                  CALL API_KEY               ; $D1CA CD 06 C0
                  CP $20                     ; $D1CD FE 20
                  JR C,L_D1C4                ; $D1CF 38 F3
                  LD (DE),A                  ; $D1D1 12
                  INC HL                     ; $D1D2 23
                  INC DE                     ; $D1D3 13
                  INC B                      ; $D1D4 04
                  CALL CHAR_OUT_PR           ; $D1D5 CD A6 F1
                  JP L_D104                  ; $D1D8 C3 04 D1
L_D1DB:           LD A,(HL)                  ; $D1DB 7E <- $D124
                  OR A                       ; $D1DC B7
                  JP Z,L_D14A                ; $D1DD CA 4A D1
                  LD A,$2F                   ; $D1E0 3E 2F
                  CALL CHAR_OUT_PR           ; $D1E2 CD A6 F1
                  LD A,(HL)                  ; $D1E5 7E
                  CALL CHAR_OUT_PR           ; $D1E6 CD A6 F1
                  LD A,$2F                   ; $D1E9 3E 2F
                  CALL CHAR_OUT_PR           ; $D1EB CD A6 F1
                  INC HL                     ; $D1EE 23
                  JP L_D104                  ; $D1EF C3 04 D1
L_D1F2:           LD A,B                     ; $D1F2 78 <- $D129,$D203
                  CP $FF                     ; $D1F3 FE FF
                  JR Z,L_D205                ; $D1F5 28 0E
                  LD A,(HL)                  ; $D1F7 7E
                  LD (DE),A                  ; $D1F8 12
                  INC DE                     ; $D1F9 13
                  INC B                      ; $D1FA 04
                  OR A                       ; $D1FB B7
                  JR Z,L_D207                ; $D1FC 28 09
                  LD A,(HL)                  ; $D1FE 7E
                  CALL CHAR_OUT_PR           ; $D1FF CD A6 F1
                  INC HL                     ; $D202 23
                  JR L_D1F2                  ; $D203 18 ED
L_D205:           XOR A                      ; $D205 AF <- $D1F5
                  LD (DE),A                  ; $D206 12
L_D207:           LD A,13                    ; $D207 3E 0D <- $D1FC
                  CALL CHAR_OUT_PR           ; $D209 CD A6 F1
                  LD A,10                    ; $D20C 3E 0A
                  CALL CHAR_OUT_PR           ; $D20E CD A6 F1
                  JP L_D0F0                  ; $D211 C3 F0 D0
L_D214:           LD A,(HL)                  ; $D214 7E <- $D12E,$D21A
                  OR A                       ; $D215 B7
                  JP Z,L_D17E                ; $D216 CA 7E D1
                  INC HL                     ; $D219 23
                  JR L_D214                  ; $D21A 18 F8

; =====================================================================
; $D21C  COMANDOS: FAST/SLOW/SET, linha Bresenham, AUTO, TRO, coordenadas, PLOT/UNPLOT
; =====================================================================
CMD_FAST:         RET NZ                     ; $D21C C0
                  XOR A                      ; $D21D AF
L_D21E:           LD (SLOW_FLAG),A           ; $D21E 32 60 03 <- $F5EF
                  RET                        ; $D221 C9
CMD_SLOW:         RET NZ                     ; $D222 C0
                  LD A,1                     ; $D223 3E 01
CMD_SET:          DEC HL                     ; $D225 2B
                  CALL CHRGET                ; $D226 CD A0 DD
                  LD A,(GFX_MODE)            ; $D229 3A 58 03
                  OR A                       ; $D22C B7
                  JP Z,L_D3AA                ; $D22D CA AA D3
                  JP PARSE_COORD             ; $D230 C3 77 D3
LINE_DRAW:        LD C,A                     ; $D233 4F <- $D060,$D45C
                  LD A,B                     ; $D234 78
                  LD A,H                     ; $D235 7C
                  SUB C                      ; $D236 91
                  JP Z,L_D2CB                ; $D237 CA CB D2
                  JR NC,L_D23E               ; $D23A 30 02
                  CPL                        ; $D23C 2F
                  INC A                      ; $D23D 3C
L_D23E:           LD D,A                     ; $D23E 57 <- $D23A
                  LD A,L                     ; $D23F 7D
                  SUB B                      ; $D240 90
                  JP Z,L_D2DB                ; $D241 CA DB D2
                  JR NC,L_D248               ; $D244 30 02
                  CPL                        ; $D246 2F
                  INC A                      ; $D247 3C
L_D248:           LD E,A                     ; $D248 5F <- $D244
                  CP D                       ; $D249 BA
                  JP Z,L_D2AE                ; $D24A CA AE D2
                  JR NC,L_D280               ; $D24D 30 31
                  LD A,H                     ; $D24F 7C
                  CP C                       ; $D250 B9
                  JR C,L_D256                ; $D251 38 03
                  CALL L_D2EB                ; $D253 CD EB D2
L_D256:           PUSH HL                    ; $D256 E5 <- $D251
                  PUSH BC                    ; $D257 C5
                  LD C,D                     ; $D258 4A
                  LD L,E                     ; $D259 6B
                  LD H,0                     ; $D25A 26 00
                  CALL L_D2F2                ; $D25C CD F2 D2
                  LD E,L                     ; $D25F 5D
                  LD D,0                     ; $D260 16 00
                  POP BC                     ; $D262 C1
                  POP HL                     ; $D263 E1
                  LD A,L                     ; $D264 7D
                  CP B                       ; $D265 B8
                  JR C,L_D26E                ; $D266 38 06
                  LD A,E                     ; $D268 7B
                  CPL                        ; $D269 2F
                  LD E,A                     ; $D26A 5F
                  LD D,$FF                   ; $D26B 16 FF
                  INC DE                     ; $D26D 13
L_D26E:           LD B,H                     ; $D26E 44 <- $D266
                  LD H,L                     ; $D26F 65
                  LD L,$80                   ; $D270 2E 80
L_D272:           PUSH BC                    ; $D272 C5 <- $D27E
                  LD A,B                     ; $D273 78
                  LD B,H                     ; $D274 44
                  CALL PLOT_POINT            ; $D275 CD DA D3
                  POP BC                     ; $D278 C1
                  LD A,B                     ; $D279 78
                  CP C                       ; $D27A B9
                  RET Z                      ; $D27B C8
                  INC B                      ; $D27C 04
                  ADD HL,DE                  ; $D27D 19
                  JR L_D272                  ; $D27E 18 F2
L_D280:           LD A,L                     ; $D280 7D <- $D24D
                  CP B                       ; $D281 B8
                  JR C,L_D287                ; $D282 38 03
                  CALL L_D2EB                ; $D284 CD EB D2
L_D287:           PUSH HL                    ; $D287 E5 <- $D282
                  PUSH BC                    ; $D288 C5
                  LD C,E                     ; $D289 4B
                  LD L,D                     ; $D28A 6A
                  LD H,0                     ; $D28B 26 00
                  CALL L_D2F2                ; $D28D CD F2 D2
                  LD E,L                     ; $D290 5D
                  LD D,0                     ; $D291 16 00
                  POP BC                     ; $D293 C1
                  POP HL                     ; $D294 E1
                  LD A,H                     ; $D295 7C
                  CP C                       ; $D296 B9
                  JR C,L_D29F                ; $D297 38 06
                  LD A,E                     ; $D299 7B
                  CPL                        ; $D29A 2F
                  LD E,A                     ; $D29B 5F
                  LD D,$FF                   ; $D29C 16 FF
                  INC DE                     ; $D29E 13
L_D29F:           LD C,B                     ; $D29F 48 <- $D297
                  LD B,L                     ; $D2A0 45
                  LD L,$80                   ; $D2A1 2E 80
L_D2A3:           LD A,H                     ; $D2A3 7C <- $D2AC
                  CALL PLOT_POINT            ; $D2A4 CD DA D3
                  LD A,B                     ; $D2A7 78
                  CP C                       ; $D2A8 B9
                  RET Z                      ; $D2A9 C8
                  INC B                      ; $D2AA 04
                  ADD HL,DE                  ; $D2AB 19
                  JR L_D2A3                  ; $D2AC 18 F5
L_D2AE:           LD A,H                     ; $D2AE 7C <- $D24A
                  CP C                       ; $D2AF B9
                  CALL NC,L_D2EB             ; $D2B0 D4 EB D2
                  LD A,L                     ; $D2B3 7D
                  CP B                       ; $D2B4 B8
                  PUSH AF                    ; $D2B5 F5
L_D2B6:           LD A,H                     ; $D2B6 7C <- $D2C6
                  INC H                      ; $D2B7 24
                  LD B,L                     ; $D2B8 45
                  INC L                      ; $D2B9 2C
                  CALL PLOT_POINT            ; $D2BA CD DA D3
                  POP AF                     ; $D2BD F1
                  PUSH AF                    ; $D2BE F5
                  JR C,L_D2C3                ; $D2BF 38 02
                  DEC L                      ; $D2C1 2D
                  DEC L                      ; $D2C2 2D
L_D2C3:           LD A,H                     ; $D2C3 7C <- $D2BF
                  DEC A                      ; $D2C4 3D [MC-1000A]
                  CP C                       ; $D2C5 B9 [MC-1000A]
                  JR C,L_D2B6                ; $D2C6 38 EE [MC-1000A]
                  NOP                        ; $D2C8 00 [MC-1000A]
                  POP BC                     ; $D2C9 C1
                  RET                        ; $D2CA C9
L_D2CB:           LD A,L                     ; $D2CB 7D <- $D237
                  CP B                       ; $D2CC B8
                  JR NC,L_D2D1               ; $D2CD 30 02
                  LD L,B                     ; $D2CF 68
                  LD B,A                     ; $D2D0 47
L_D2D1:           LD A,H                     ; $D2D1 7C <- $D2CD,$D2D9
                  CALL PLOT_POINT            ; $D2D2 CD DA D3
                  LD A,B                     ; $D2D5 78
                  CP L                       ; $D2D6 BD
                  RET Z                      ; $D2D7 C8
                  INC B                      ; $D2D8 04
                  JR L_D2D1                  ; $D2D9 18 F6
L_D2DB:           LD A,H                     ; $D2DB 7C <- $D241
                  CP C                       ; $D2DC B9
                  JR C,L_D2E1                ; $D2DD 38 02
                  LD H,C                     ; $D2DF 61
                  LD C,A                     ; $D2E0 4F
L_D2E1:           LD A,H                     ; $D2E1 7C <- $D2DD,$D2E9
                  CALL PLOT_POINT            ; $D2E2 CD DA D3
                  LD A,H                     ; $D2E5 7C
                  CP C                       ; $D2E6 B9
                  RET Z                      ; $D2E7 C8
                  INC H                      ; $D2E8 24
                  JR L_D2E1                  ; $D2E9 18 F6
L_D2EB:           LD A,H                     ; $D2EB 7C <- $D253,$D284,$D2B0
                  LD H,C                     ; $D2EC 61
                  LD C,A                     ; $D2ED 4F
                  LD A,L                     ; $D2EE 7D
                  LD L,B                     ; $D2EF 68
                  LD B,A                     ; $D2F0 47
                  RET                        ; $D2F1 C9
L_D2F2:           LD H,L                     ; $D2F2 65 <- $D25C,$D28D
                  LD L,0                     ; $D2F3 2E 00
                  LD A,H                     ; $D2F5 7C
                  CP C                       ; $D2F6 B9
                  RET NC                     ; $D2F7 D0
                  LD B,8                     ; $D2F8 06 08
L_D2FA:           ADD HL,HL                  ; $D2FA 29 <- $D304
                  LD A,H                     ; $D2FB 7C
                  JR C,L_D308                ; $D2FC 38 0A
                  SUB C                      ; $D2FE 91
                  JR C,L_D303                ; $D2FF 38 02
L_D301:           INC HL                     ; $D301 23 <- $D309
                  LD H,A                     ; $D302 67
L_D303:           DEC B                      ; $D303 05 <- $D2FF
                  JR NZ,L_D2FA               ; $D304 20 F4
                  SCF                        ; $D306 37
                  RET                        ; $D307 C9
L_D308:           SUB C                      ; $D308 91 <- $D2FC
                  JR L_D301                  ; $D309 18 F6
CMD_AUTO:         PUSH HL                    ; $D30B E5
                  LD HL,0                    ; $D30C 21 00 00
                  LD ($035B),HL              ; $D30F 22 5B 03
                  POP HL                     ; $D312 E1
                  JR Z,L_D338                ; $D313 28 23
                  CALL GET_LINENO            ; $D315 CD FB DE
                  PUSH HL                    ; $D318 E5
                  LD HL,$FFF6                ; $D319 21 F6 FF
                  ADD HL,DE                  ; $D31C 19
                  LD ($035B),HL              ; $D31D 22 5B 03
                  POP HL                     ; $D320 E1
                  JR Z,L_D338                ; $D321 28 15
                  LD A,(HL)                  ; $D323 7E
                  CP $BF                     ; $D324 FE BF
                  LD E,2                     ; $D326 1E 02
                  JP NZ,ERROR_HANDLER        ; $D328 C2 56 D8
                  INC HL                     ; $D32B 23
                  CALL GET_LINENO            ; $D32C CD FB DE
                  EX DE,HL                   ; $D32F EB
                  LD ($035E),HL              ; $D330 22 5E 03
                  LD E,2                     ; $D333 1E 02
                  JP NZ,ERROR_HANDLER        ; $D335 C2 56 D8
L_D338:           LD A,1                     ; $D338 3E 01 <- $D313,$D321
                  LD ($035D),A               ; $D33A 32 5D 03
                  POP HL                     ; $D33D E1
                  JP LINE_INPUT_LOOP         ; $D33E C3 A4 D8
CMD_TRO:          CP $46                     ; $D341 FE 46
                  JR Z,L_D353                ; $D343 28 0E
                  CP $4E                     ; $D345 FE 4E
                  LD E,2                     ; $D347 1E 02
                  JP NZ,ERROR_HANDLER        ; $D349 C2 56 D8
                  LD A,1                     ; $D34C 3E 01
L_D34E:           LD (TRO_FLAG),A            ; $D34E 32 57 03 <- $D354
                  INC HL                     ; $D351 23
                  RET                        ; $D352 C9
L_D353:           XOR A                      ; $D353 AF <- $D343
                  JR L_D34E                  ; $D354 18 F8
TRACE:            PUSH HL                    ; $D356 E5 <- $DD85
                  PUSH AF                    ; $D357 F5
                  LD A,(TRO_FLAG)            ; $D358 3A 57 03
                  OR A                       ; $D35B B7
                  JR Z,L_D374                ; $D35C 28 16
                  LD HL,(CUR_LINE)           ; $D35E 2A 47 03
                  INC HL                     ; $D361 23
                  LD A,H                     ; $D362 7C
                  OR L                       ; $D363 B5
                  JR Z,L_D374                ; $D364 28 0E
                  DEC HL                     ; $D366 2B
                  LD A,$5B                   ; $D367 3E 5B
                  CALL CHAR_OUT              ; $D369 CD 1C DC
                  CALL PRINT_HL_DEC          ; $D36C CD 8B EE
                  LD A,$5D                   ; $D36F 3E 5D
                  CALL CHAR_OUT              ; $D371 CD 1C DC
L_D374:           POP AF                     ; $D374 F1 <- $D35C,$D364
                  POP HL                     ; $D375 E1
                  RET                        ; $D376 C9
PARSE_COORD:      CALL GET_BYTE              ; $D377 CD 99 E9 <- $D230,$D3CB,$D458
                  PUSH AF                    ; $D37A F5
                  CALL SYNCHK                ; $D37B CD 11 DC
                  defb $2C                    ; $D37E byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $D37F CD 99 E9
                  LD B,A                     ; $D382 47
L_D383:           JP coord_tramp             ; $D383 C3 58 F6 <- $D05B [MC-1000A]
; --- codigo orfao/morto em $D386 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  CP 1                       ; $D386 FE 01
                  LD A,B                     ; $D388 78
                  JP NZ,L_D3A1               ; $D389 C2 A1 D3
                  CP $40                     ; $D38C FE 40
                  JP NC,ERR_FC               ; $D38E D2 F6 DE
                  POP AF                     ; $D391 F1
                  CP $80                     ; $D392 FE 80
                  JP NC,ERR_FC               ; $D394 D2 F6 DE
L_D397:           LD ($035A),A               ; $D397 32 5A 03 <- $D3A7,$F669,$F67F
                  PUSH AF                    ; $D39A F5
                  LD A,B                     ; $D39B 78
                  LD ($0359),A               ; $D39C 32 59 03
                  POP AF                     ; $D39F F1
                  RET                        ; $D3A0 C9
; --- codigo orfao/morto em $D3A1 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
L_D3A1:           CP $C0                     ; $D3A1 FE C0 <- $D389
                  JP NC,ERR_FC               ; $D3A3 D2 F6 DE
                  POP AF                     ; $D3A6 F1
                  JP L_D397                  ; $D3A7 C3 97 D3
L_D3AA:           LD E,$18                   ; $D3AA 1E 18 <- $D01E,$D22D,$D3BA,$D4B1,$D508,$F702
                  JP ERROR_HANDLER           ; $D3AC C3 56 D8
CMD_UNPLOT:       LD A,0                     ; $D3AF 3E 00
                  JR L_D3B5                  ; $D3B1 18 02
CMD_PLOT:         LD A,1                     ; $D3B3 3E 01
L_D3B5:           PUSH AF                    ; $D3B5 F5 <- $D3B1
                  LD A,(GFX_MODE)            ; $D3B6 3A 58 03
                  OR A                       ; $D3B9 B7
                  JP Z,L_D3AA                ; $D3BA CA AA D3
                  POP AF                     ; $D3BD F1
                  LD (GFX_FLAG),A            ; $D3BE 32 54 03
                  RET Z                      ; $D3C1 C8
                  DEC HL                     ; $D3C2 2B
                  CALL CHRGET                ; $D3C3 CD A0 DD
L_D3C6:           CP $B7                     ; $D3C6 FE B7 <- $D3D8
                  JP Z,L_D452                ; $D3C8 CA 52 D4
                  CALL PARSE_COORD           ; $D3CB CD 77 D3
                  PUSH HL                    ; $D3CE E5
                  CALL PLOT_POINT            ; $D3CF CD DA D3
L_D3D2:           POP HL                     ; $D3D2 E1 <- $D45F
                  DEC HL                     ; $D3D3 2B
                  CALL CHRGET                ; $D3D4 CD A0 DD
                  RET Z                      ; $D3D7 C8
                  JR L_D3C6                  ; $D3D8 18 EC
PLOT_POINT:       PUSH BC                    ; $D3DA C5 <- $D275,$D2A4,$D2BA,$D2D2,$D2E2,$D3CF
                  PUSH DE                    ; $D3DB D5
                  PUSH HL                    ; $D3DC E5
                  PUSH AF                    ; $D3DD F5
                  CALL VRAM_SHOW             ; $D3DE CD 86 C8
                  LD HL,$8000                ; $D3E1 21 00 80
                  LD DE,$20                  ; $D3E4 11 20 00
                  INC B                      ; $D3E7 04
L_D3E8:           DEC B                      ; $D3E8 05 <- $D3ED
                  JP Z,L_D3F0                ; $D3E9 CA F0 D3
                  ADD HL,DE                  ; $D3EC 19
                  JP L_D3E8                  ; $D3ED C3 E8 D3
L_D3F0:           LD A,(GFX_MODE)            ; $D3F0 3A 58 03 <- $D3E9
                  CP 2                       ; $D3F3 FE 02 [MC-1000A]
                  JP Z,L_D42B                ; $D3F5 CA 2B D4 [MC-1000A]
                  POP AF                     ; $D3F8 F1
L_D3F9:           SUB 4                      ; $D3F9 D6 04 <- $D3FF
                  JP C,L_D402                ; $D3FB DA 02 D4
                  INC HL                     ; $D3FE 23
                  JP L_D3F9                  ; $D3FF C3 F9 D3
L_D402:           ADD A,4                    ; $D402 C6 04 <- $D3FB
                  LD B,A                     ; $D404 47
                  INC B                      ; $D405 04
                  PUSH BC                    ; $D406 C5
                  LD A,$FC                   ; $D407 3E FC
L_D409:           RRCA                       ; $D409 0F <- $D40C
                  RRCA                       ; $D40A 0F
                  DEC B                      ; $D40B 05
                  JP NZ,L_D409               ; $D40C C2 09 D4
                  AND (HL)                   ; $D40F A6
                  LD (HL),A                  ; $D410 77
                  POP BC                     ; $D411 C1
                  LD A,(GFX_FLAG)            ; $D412 3A 54 03
                  OR A                       ; $D415 B7
                  JP Z,L_D424                ; $D416 CA 24 D4
                  LD A,(COLOR_CUR)           ; $D419 3A F6 00
L_D41C:           RRCA                       ; $D41C 0F <- $D41F
                  RRCA                       ; $D41D 0F
                  DEC B                      ; $D41E 05
                  JP NZ,L_D41C               ; $D41F C2 1C D4
                  OR (HL)                    ; $D422 B6
L_D423:           LD (HL),A                  ; $D423 77 <- $D44B,$D44F
L_D424:           CALL VRAM_HIDE             ; $D424 CD 79 C8 <- $D416
                  POP HL                     ; $D427 E1
                  POP DE                     ; $D428 D1
                  POP BC                     ; $D429 C1
                  RET                        ; $D42A C9
L_D42B:           POP AF                     ; $D42B F1 <- $D3F5
L_D42C:           SUB 8                      ; $D42C D6 08 <- $D432
                  JP C,L_D435                ; $D42E DA 35 D4
                  INC HL                     ; $D431 23
                  JP L_D42C                  ; $D432 C3 2C D4
L_D435:           ADD A,8                    ; $D435 C6 08 <- $D42E
                  LD B,A                     ; $D437 47
                  INC B                      ; $D438 04
                  LD A,1                     ; $D439 3E 01
L_D43B:           RRCA                       ; $D43B 0F <- $D43D
                  DEC B                      ; $D43C 05
                  JP NZ,L_D43B               ; $D43D C2 3B D4
                  LD B,A                     ; $D440 47
                  LD A,(GFX_FLAG)            ; $D441 3A 54 03
                  OR A                       ; $D444 B7
                  LD A,B                     ; $D445 78
                  JP NZ,L_D44E               ; $D446 C2 4E D4
                  CPL                        ; $D449 2F
                  AND (HL)                   ; $D44A A6
                  JP L_D423                  ; $D44B C3 23 D4
L_D44E:           OR (HL)                    ; $D44E B6 <- $D446
                  JP L_D423                  ; $D44F C3 23 D4
L_D452:           PUSH HL                    ; $D452 E5 <- $D3C8
                  LD HL,($0359)              ; $D453 2A 59 03
                  EX (SP),HL                 ; $D456 E3
                  INC HL                     ; $D457 23
                  CALL PARSE_COORD           ; $D458 CD 77 D3
                  EX (SP),HL                 ; $D45B E3
                  CALL LINE_DRAW             ; $D45C CD 33 D2
                  JP L_D3D2                  ; $D45F C3 D2 D3

; =====================================================================
; $D462  COMANDOS: TEXT/HOME/PR#/GR/HGR [GR6/HGR2 via trampolins $F626], COLUMN, TLOAD, COLOR [COLOR2 idem]
; =====================================================================
CMD_TEXT:         RET NZ                     ; $D462 C0
                  XOR A                      ; $D463 AF
                  LD (GFX_MODE),A            ; $D464 32 58 03
                  INC A                      ; $D467 3C
                  OUT ($80),A                ; $D468 D3 80
                  LD (PORT80_SHADOW),A       ; $D46A 32 F5 00
                  PUSH HL                    ; $D46D E5
                  PUSH DE                    ; $D46E D5
                  LD HL,$8000                ; $D46F 21 00 80
                  LD DE,$9800                ; $D472 11 00 98
                  CALL VRAM_SHOW             ; $D475 CD 86 C8
L_D478:           LD (HL),$20                ; $D478 36 20 <- $D47E
                  INC HL                     ; $D47A 23
                  CALL CMP_HL_DE             ; $D47B CD 0B DC
                  JP NZ,L_D478               ; $D47E C2 78 D4
                  CALL VRAM_HIDE             ; $D481 CD 79 C8
                  LD A,$C3                   ; $D484 3E C3
                  LD (JOBM),A                ; $D486 32 30 01
                  POP DE                     ; $D489 D1
                  POP HL                     ; $D48A E1
                  RET                        ; $D48B C9
CMD_HOME:         RET NZ                     ; $D48C C0
                  PUSH HL                    ; $D48D E5
                  CALL HOME_INIT             ; $D48E CD CE C7
                  POP HL                     ; $D491 E1
                  RET                        ; $D492 C9
PR_CHECK:         CP 3                       ; $D493 FE 03 <- $D4A4,$D898
                  JP NC,ERR_FC               ; $D495 D2 F6 DE
                  LD ($0128),A               ; $D498 32 28 01
                  RET                        ; $D49B C9
CMD_PR:           DEC HL                     ; $D49C 2B
                  CALL CHRGET                ; $D49D CD A0 DD
                  CALL GET_BYTE              ; $D4A0 CD 99 E9
                  PUSH HL                    ; $D4A3 E5
                  CALL PR_CHECK              ; $D4A4 CD 93 D4
                  POP HL                     ; $D4A7 E1
                  RET                        ; $D4A8 C9
CMD_GR:           JP gr_tramp                ; $D4A9 C3 26 F6 [MC-1000A]
L_D4AC:           PUSH AF                    ; $D4AC F5 <- $F632,$F63B,$F6CE
                  LD A,($0F)                 ; $D4AD 3A 0F 00
                  OR A                       ; $D4B0 B7
                  JP NZ,L_D3AA               ; $D4B1 C2 AA D3
                  XOR A                      ; $D4B4 AF
                  LD ($0359),A               ; $D4B5 32 59 03
                  LD ($035A),A               ; $D4B8 32 5A 03
                  POP AF                     ; $D4BB F1
                  LD (GFX_MODE),A            ; $D4BC 32 58 03
                  JP gr_port                 ; $D4BF C3 3E F6 [MC-1000A]
; --- codigo orfao/morto em $D4C2 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  ADC A,B                    ; $D4C2 88
                  JP Z,L_D4C8                ; $D4C3 CA C8 D4
                  LD A,$9F                   ; $D4C6 3E 9F
L_D4C8:           OUT ($80),A                ; $D4C8 D3 80 <- $D4C3,$F655
                  LD (PORT80_SHADOW),A       ; $D4CA 32 F5 00
                  CALL GFX_CLEAR             ; $D4CD CD DC D4
                  LD A,$C9                   ; $D4D0 3E C9
                  LD (JOBM),A                ; $D4D2 32 30 01
                  RET                        ; $D4D5 C9
CMD_HGR:          JP hgr_tramp               ; $D4D6 C3 B6 F6 [MC-1000A]
        defb $C3,$AC,$D4                      ; $D4D9 ... (nao alcancado: sobra/codigo morto/dado)
GFX_CLEAR:        PUSH HL                    ; $D4DC E5 <- $D4CD
                  PUSH DE                    ; $D4DD D5
                  CALL VRAM_SHOW             ; $D4DE CD 86 C8
                  LD HL,$8000                ; $D4E1 21 00 80
                  LD DE,$9800                ; $D4E4 11 00 98
L_D4E7:           LD (HL),0                  ; $D4E7 36 00 <- $D4ED
                  INC HL                     ; $D4E9 23
                  CALL CMP_HL_DE             ; $D4EA CD 0B DC
                  JP NZ,L_D4E7               ; $D4ED C2 E7 D4
                  CALL VRAM_HIDE             ; $D4F0 CD 79 C8
                  POP DE                     ; $D4F3 D1
                  POP HL                     ; $D4F4 E1
                  RET                        ; $D4F5 C9
CMD_COLUMN:       DEC HL                     ; $D4F6 2B
                  CALL L_E996                ; $D4F7 CD 96 E9
                  CP $20                     ; $D4FA FE 20
                  JR Z,L_D516                ; $D4FC 28 18
                  CP $50                     ; $D4FE FE 50
                  JP NZ,ERR_FC               ; $D500 C2 F6 DE
                  LD A,(COL80_FLAG)          ; $D503 3A 2D 01
                  BIT 1,A                    ; $D506 CB 4F
                  JP Z,L_D3AA                ; $D508 CA AA D3
                  LD A,1                     ; $D50B 3E 01
L_D50D:           LD ($0F),A                 ; $D50D 32 0F 00 <- $D517
                  PUSH HL                    ; $D510 E5
                  CALL HOME_INIT             ; $D511 CD CE C7
                  POP HL                     ; $D514 E1
                  RET                        ; $D515 C9
L_D516:           XOR A                      ; $D516 AF <- $D4FC
                  JR L_D50D                  ; $D517 18 F4
CMD_TLOAD:        RET NZ                     ; $D519 C0
                  JP TLOAD                   ; $D51A C3 54 C1
PARSE_EQ_EXPR:    DEC HL                     ; $D51D 2B <- $F691
                  CALL CHRGET                ; $D51E CD A0 DD
                  CALL SYNCHK                ; $D521 CD 11 DC
                  defb $C6                    ; $D524 byte inline (consumido pelo CALL anterior)
                  JP GET_BYTE                ; $D525 C3 99 E9
CMD_COLOR:        JP color_tramp             ; $D528 C3 82 F6 [MC-1000A]
; --- codigo orfao/morto em $D52B (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  OR A                       ; $D52B B7
                  JP M,ERR_FC                ; $D52C FA F6 DE
                  CP 4                       ; $D52F FE 04
                  JP NC,ERR_FC               ; $D531 D2 F6 DE
                  LD (COLOR_CUR),A           ; $D534 32 F6 00
                  RET                        ; $D537 C9

; =====================================================================
; $D538  DADOS DO BASIC: strings, funcoes, palavras-chave, comandos, operadores, erros, modelo RAM
; =====================================================================
; --- dados $D538-$D560: strings " BYTES" e banner "MC-1000A CCE COLOR COMPUTER " ---
STR_BYTES:
        defb " BYTES"                  ; $D538
        defb $0D               ; $D53E
        defb $0A               ; $D53F
        defb $0A               ; $D540
        defb $00               ; $D541
        defb "MC-1000A CCE COLOR COMPUTER " ; $D542
        defb $0D               ; $D55E
        defb $0A               ; $D55F
        defb $00               ; $D560
; --- dados $D561-$D590: tabela de despacho de funcoes (tokens $C8-$DF) ---
FUNC_TABLE:
        defw FN_SGN           ; $D561 -> $ECE2
        defw FN_INT           ; $D563 -> $EDA5
        defw FN_ABS           ; $D565 -> $ECF8
        defw $0303            ; $D567 -> $0303
        defw FN_FRE           ; $D569 -> $E605
        defw FN_INP           ; $D56B -> $E959
        defw FN_POS           ; $D56D -> $E63C
        defw FN_SQR           ; $D56F -> $EF81
        defw FN_RND           ; $D571 -> $F05E
        defw FN_LOG           ; $D573 -> $EB8E
        defw FN_EXP           ; $D575 -> $EFCE
        defw FN_COS           ; $D577 -> $F0D2
        defw FN_SIN           ; $D579 -> $F0D8
        defw FN_TAN           ; $D57B -> $F139
        defw FN_ATN           ; $D57D -> $F14E
        defw FN_PEEK          ; $D57F -> $EDD7
        defw FN_LEN           ; $D581 -> $E89D
        defw FN_STR           ; $D583 -> $E6C1
        defw FN_VAL           ; $D585 -> $E934
        defw FN_ASC           ; $D587 -> $E8AC
        defw FN_CHR           ; $D589 -> $E8BD
        defw FN_LEFT          ; $D58B -> $E8CD
        defw FN_RIGHT         ; $D58D -> $E8FC
        defw FN_MID           ; $D58F -> $E905
; --- dados $D591-$D6EA: tabela de palavras-chave (96 tokens $80-$DF; 1a letra com bit 7; $80 final = terminador) ---
KEYWORD_TABLE:
        defb $C5,$4E,$44              ; $D591 token $80 END
        defb $C6,$4F,$52              ; $D594 token $81 FOR
        defb $CE,$45,$58,$54          ; $D597 token $82 NEXT
        defb $C4,$41,$54,$41          ; $D59B token $83 DATA
        defb $C5,$58,$49,$54          ; $D59F token $84 EXIT
        defb $C9,$4E,$50,$55,$54      ; $D5A3 token $85 INPUT
        defb $C4,$49,$4D              ; $D5A8 token $86 DIM
        defb $D2,$45,$41,$44          ; $D5AB token $87 READ
        defb $CC,$45,$54              ; $D5AF token $88 LET
        defb $C7,$4F,$54,$4F          ; $D5B2 token $89 GOTO
        defb $D2,$55,$4E              ; $D5B6 token $8A RUN
        defb $C9,$46                  ; $D5B9 token $8B IF
        defb $D2,$45,$53,$54,$4F,$52,$45 ; $D5BB token $8C RESTORE
        defb $C7,$4F,$53,$55,$42      ; $D5C2 token $8D GOSUB
        defb $D2,$45,$54,$55,$52,$4E  ; $D5C7 token $8E RETURN
        defb $D2,$45,$4D              ; $D5CD token $8F REM
        defb $D3,$54,$4F,$50          ; $D5D0 token $90 STOP
        defb $CF,$55,$54              ; $D5D4 token $91 OUT
        defb $CF,$4E                  ; $D5D7 token $92 ON
        defb $C8,$4F,$4D,$45          ; $D5D9 token $93 HOME
        defb $D7,$41,$49,$54          ; $D5DD token $94 WAIT
        defb $C4,$45,$46              ; $D5E1 token $95 DEF
        defb $D0,$4F,$4B,$45          ; $D5E4 token $96 POKE
        defb $D0,$52,$49,$4E,$54      ; $D5E8 token $97 PRINT
        defb $D0,$52,$23              ; $D5ED token $98 PR#
        defb $D3,$4F,$55,$4E,$44      ; $D5F0 token $99 SOUND
        defb $C7,$52                  ; $D5F5 token $9A GR
        defb $C8,$47,$52              ; $D5F7 token $9B HGR
        defb $C3,$4F,$4C,$4F,$52      ; $D5FA token $9C COLOR
        defb $D4,$45,$58,$54          ; $D5FF token $9D TEXT
        defb $D0,$4C,$4F,$54          ; $D603 token $9E PLOT
        defb $D4,$52,$4F              ; $D607 token $9F TRO
        defb $D5,$4E,$50,$4C,$4F,$54  ; $D60A token $A0 UNPLOT
        defb $D3,$45,$54              ; $D610 token $A1 SET
        defb $C3,$41,$4C,$4C          ; $D613 token $A2 CALL
        defb $C4,$52,$41,$57          ; $D617 token $A3 DRAW
        defb $D5,$4E,$44,$52,$41,$57  ; $D61B token $A4 UNDRAW
        defb $D4,$45,$4D,$50,$4F      ; $D621 token $A5 TEMPO
        defb $D7,$49,$44,$54,$48      ; $D626 token $A6 WIDTH
        defb $C3,$4F,$4E,$54          ; $D62B token $A7 CONT
        defb $CC,$49,$53,$54          ; $D62F token $A8 LIST
        defb $C3,$4C,$45,$41,$52      ; $D633 token $A9 CLEAR
        defb $CC,$4F,$41,$44          ; $D638 token $AA LOAD
        defb $D3,$41,$56,$45          ; $D63C token $AB SAVE
        defb $CE,$45,$57              ; $D640 token $AC NEW
        defb $D4,$4C,$4F,$41,$44      ; $D643 token $AD TLOAD
        defb $C3,$4F,$4C,$55,$4D,$4E  ; $D648 token $AE COLUMN
        defb $C1,$55,$54,$4F          ; $D64E token $AF AUTO
        defb $C6,$41,$53,$54          ; $D652 token $B0 FAST
        defb $D3,$4C,$4F,$57          ; $D656 token $B1 SLOW
        defb $C5,$44,$49,$54          ; $D65A token $B2 EDIT
        defb $C9,$4E,$56,$45,$52,$53,$45 ; $D65E token $B3 INVERSE
        defb $CE,$4F,$52,$4D,$41,$4C  ; $D665 token $B4 NORMAL
        defb $C4,$45,$42,$55,$47      ; $D66B token $B5 DEBUG
        defb $D4,$41,$42,$28          ; $D670 token $B6 TAB(
        defb $D4,$4F                  ; $D674 token $B7 TO
        defb $C6,$4E                  ; $D676 token $B8 FN
        defb $D3,$50,$43,$28          ; $D678 token $B9 SPC(
        defb $D4,$48,$45,$4E          ; $D67C token $BA THEN
        defb $CE,$4F,$54              ; $D680 token $BB NOT
        defb $D3,$54,$45,$50          ; $D683 token $BC STEP
        defb $D6,$54,$41,$42,$28      ; $D687 token $BD VTAB(
        defb $AB                      ; $D68C token $BE +
        defb $AD                      ; $D68D token $BF -
        defb $AA                      ; $D68E token $C0 *
        defb $AF                      ; $D68F token $C1 /
        defb $DE                      ; $D690 token $C2 ^
        defb $C1,$4E,$44              ; $D691 token $C3 AND
        defb $CF,$52                  ; $D694 token $C4 OR
        defb $BE                      ; $D696 token $C5 >
        defb $BD                      ; $D697 token $C6 =
        defb $BC                      ; $D698 token $C7 <
        defb $D3,$47,$4E              ; $D699 token $C8 SGN
        defb $C9,$4E,$54              ; $D69C token $C9 INT
        defb $C1,$42,$53              ; $D69F token $CA ABS
        defb $D5,$53,$52              ; $D6A2 token $CB USR
        defb $C6,$52,$45              ; $D6A5 token $CC FRE
        defb $C9,$4E,$50              ; $D6A8 token $CD INP
        defb $D0,$4F,$53              ; $D6AB token $CE POS
        defb $D3,$51,$52              ; $D6AE token $CF SQR
        defb $D2,$4E,$44              ; $D6B1 token $D0 RND
        defb $CC,$4F,$47              ; $D6B4 token $D1 LOG
        defb $C5,$58,$50              ; $D6B7 token $D2 EXP
        defb $C3,$4F,$53              ; $D6BA token $D3 COS
        defb $D3,$49,$4E              ; $D6BD token $D4 SIN
        defb $D4,$41,$4E              ; $D6C0 token $D5 TAN
        defb $C1,$54,$4E              ; $D6C3 token $D6 ATN
        defb $D0,$45,$45,$4B          ; $D6C6 token $D7 PEEK
        defb $CC,$45,$4E              ; $D6CA token $D8 LEN
        defb $D3,$54,$52,$24          ; $D6CD token $D9 STR$
        defb $D6,$41,$4C              ; $D6D1 token $DA VAL
        defb $C1,$53,$43              ; $D6D4 token $DB ASC
        defb $C3,$48,$52,$24          ; $D6D7 token $DC CHR$
        defb $CC,$45,$46,$54,$24      ; $D6DB token $DD LEFT$
        defb $D2,$49,$47,$48,$54,$24  ; $D6E0 token $DE RIGHT$
        defb $CD,$49,$44,$24          ; $D6E6 token $DF MID$
        defb $80               ; $D6EA terminador da tabela
; --- dados $D6EB-$D756: tabela de despacho de comandos (tokens $80-$B5) ---
STMT_TABLE:
        defw CMD_END_ENTRY    ; $D6EB -> $DE21
        defw CMD_FOR          ; $D6ED -> $DCF5
        defw CMD_NEXT         ; $D6EF -> $E272
        defw CMD_DATA         ; $D6F1 -> $DFC2
        defw API_EXIT         ; $D6F3 -> $C003
        defw CMD_INPUT        ; $D6F5 -> $E18A
        defw CMD_DIM          ; $D6F7 -> $E47F
        defw CMD_READ         ; $D6F9 -> $E1B7
        defw CMD_LET          ; $D6FB -> $DFD7
        defw CMD_GOTO         ; $D6FD -> $DF80
        defw CMD_RUN          ; $D6FF -> $DF64
        defw CMD_IF           ; $D701 -> $E04A
        defw CMD_RESTORE      ; $D703 -> $DDAF
        defw CMD_GOSUB        ; $D705 -> $DF6F
        defw CMD_RETURN       ; $D707 -> $DF9E
        defw CMD_REM          ; $D709 -> $DFC4
        defw CMD_STOP         ; $D70B -> $DE0D
        defw CMD_OUT          ; $D70D -> $E965
        defw CMD_ON           ; $D70F -> $E02E
        defw CMD_HOME         ; $D711 -> $D48C
        defw CMD_WAIT         ; $D713 -> $E96B
        defw CMD_DEF_FN       ; $D715 -> $E643
        defw CMD_POKE         ; $D717 -> $EDDE
        defw CMD_PRINT        ; $D719 -> $E06D
        defw CMD_PR           ; $D71B -> $D49C
        defw CMD_SOUND        ; $D71D -> $CFCE
        defw CMD_GR           ; $D71F -> $D4A9
        defw CMD_HGR          ; $D721 -> $D4D6
        defw CMD_COLOR        ; $D723 -> $D528
        defw CMD_TEXT         ; $D725 -> $D462
        defw CMD_PLOT         ; $D727 -> $D3B3
        defw CMD_TRO          ; $D729 -> $D341
        defw CMD_UNPLOT       ; $D72B -> $D3AF
        defw CMD_SET          ; $D72D -> $D225
        defw CMD_CALL         ; $D72F -> $D079
        defw CMD_DRAW         ; $D731 -> $D015
        defw CMD_UNDRAW       ; $D733 -> $D012
        defw CMD_TEMPO        ; $D735 -> $CF9A
        defw CMD_WIDTH        ; $D737 -> $CF36
        defw CMD_CONT         ; $D739 -> $DE6E
        defw CMD_LIST         ; $D73B -> $DC4F
        defw CMD_CLEAR        ; $D73D -> $DF1F
        defw CMD_LOAD         ; $D73F -> $EA1D
        defw CMD_SAVE         ; $D741 -> $E9AA
        defw CMD_NEW          ; $D743 -> $D9A1
        defw CMD_TLOAD        ; $D745 -> $D519
        defw CMD_COLUMN       ; $D747 -> $D4F6
        defw CMD_AUTO         ; $D749 -> $D30B
        defw CMD_FAST         ; $D74B -> $D21C
        defw CMD_SLOW         ; $D74D -> $D222
        defw CMD_EDIT         ; $D74F -> $D090
        defw CMD_INVERSE      ; $D751 -> $D085
        defw CMD_NORMAL       ; $D753 -> $D08C
        defw CMD_DEBUG        ; $D755 -> $F1F4
; --- dados $D757-$D76B: tabela de operadores: precedencia + endereco (vetores RAM na MC-1000A) ---
OPER_TABLE:
        defb $79               ; $D757 precedencia de +
        defw $0097             ; handler (vetor RAM) [MC-1000A]
        defb $79               ; $D75A precedencia de -
        defw $009A             ; handler (vetor RAM) [MC-1000A]
        defb $7C               ; $D75D precedencia de *
        defw $009D             ; handler (vetor RAM) [MC-1000A]
        defb $7C               ; $D760 precedencia de /
        defw $00A0             ; handler (vetor RAM) [MC-1000A]
        defb $7F               ; $D763 precedencia de ^
        defw $00A3             ; handler (vetor RAM) [MC-1000A]
        defb $50               ; $D766 precedencia de AND
        defw $00A6             ; handler (vetor RAM) [MC-1000A]
        defb $46               ; $D769 precedencia de OR
        defw $00A9             ; handler (vetor RAM) [MC-1000A]
; --- dados $D76C-$D791: codigos de erro de 2 letras (indice x2 = valor em E) ---
ERROR_CODES:
        defb "NF"             ; $D76C E=0 ?NEXT SEM FOR ERRO
        defb "SN"             ; $D76E E=2 ?SINTAXE ERRO
        defb "RG"             ; $D770 E=4 ?RETURN SEM GOSUB ERRO
        defb "FD"             ; $D772 E=6 ?SEM DADOS ERRO
        defb "PI"             ; $D774 E=8 ?PARAMETRO INVALIDO ERRO
        defb "SE"             ; $D776 E=10 ?ESTOURO NUMERICO ERRO
        defb "FM"             ; $D778 E=12 ?SEM MEMORIA ERRO
        defb "LI"             ; $D77A E=14 ?LINHA INEXISTENTE ERRO
        defb "II"             ; $D77C E=16 ?INDICE FORA DA FAIXA ERRO
        defb "MR"             ; $D77E E=18 ?ARRAY REDIMENSIONADO ERRO
        defb "DZ"             ; $D780 E=20 ?DIVISAO POR ZERO ERRO
        defb "DI"             ; $D782 E=22 ?SO EM PROGRAMA ERRO
        defb "TI"             ; $D784 E=24 ?TIPO INCOMPATIVEL ERRO
        defb "FC"             ; $D786 E=26 ?FUNCAO INVALIDA ERRO
        defb "CL"             ; $D788 E=28 ?STRING LONGA ERRO
        defb "CC"             ; $D78A E=30 ?STRING COMPLEXA ERRO
        defb "NC"             ; $D78C E=32 ?NAO PODE CONTINUAR ERRO
        defb "FI"             ; $D78E E=34 ?RECURSO INDISPONIVEL ERRO
        defb "FO"             ; $D790 E=36 ?FALTA OPERANDO ERRO
; --- dados $D792-$D7F4: modelo copiado p/ RAM $0300 (vetores/variaveis BASIC) + constantes float + strings " ERRO"/" EM "/"OK"/"PAUSA" ---
RAM_MODEL:
        defb $C3,$2D,$CF,$C3,$F6,$DE,$D3,$00  ; $D792 .-......
        defb $C9,$D6,$00,$6F,$7C,$DE,$00,$67  ; $D79A ...o|..g
        defb $78,$DE,$00,$47,$3E,$00,$C9,$00  ; $D7A2 x..G>...
        defb $00,$00,$35,$4A,$CA,$99,$39,$1C  ; $D7AA ..5J..9.
        defb $76,$98,$22,$95,$B3,$98,$0A,$DD  ; $D7B2 v.".....
        defb $47,$98,$53,$D1,$99,$99,$0A,$1A  ; $D7BA G.S.....
        defb $9F,$98,$65,$BC,$CD,$98,$D6,$77  ; $D7C2 ..e....w
        defb $3E,$98,$52,$C7,$4F,$80,$DB,$00  ; $D7CA >.R.O...
        defb $C9,$01,$FF,$FF,$00,$38,$04,$FE  ; $D7D2 .....8..
        defb $FF,$D5,$03,$20,$45,$52,$52,$4F  ; $D7DA ... ERRO
        defb $07,$07,$00,$20,$45,$4D,$20,$00  ; $D7E2 ... EM .
        defb $4F,$4B,$0D,$0A,$00,$50,$41,$55  ; $D7EA OK...PAU
        defb $53,$41,$00                      ; $D7F2 SA.

; =====================================================================
; $D7F5  NUCLEO BASIC: quadros FOR/GOSUB, erros, loop principal, linhas, NEW/CLEAR, tokenizador, editor
; =====================================================================
FIND_FRAME:       LD HL,4                    ; $D7F5 21 04 00 <- $DCFE,$DFA1,$E27B
                  ADD HL,SP                  ; $D7F8 39
L_D7F9:           LD A,(HL)                  ; $D7F9 7E <- $D814
                  INC HL                     ; $D7FA 23
                  CP $81                     ; $D7FB FE 81
                  RET NZ                     ; $D7FD C0
                  LD C,(HL)                  ; $D7FE 4E
                  INC HL                     ; $D7FF 23
                  LD B,(HL)                  ; $D800 46
                  INC HL                     ; $D801 23
                  PUSH HL                    ; $D802 E5
                  LD L,C                     ; $D803 69
                  LD H,B                     ; $D804 60
                  LD A,D                     ; $D805 7A
                  OR E                       ; $D806 B3
                  EX DE,HL                   ; $D807 EB
                  JR Z,L_D80E                ; $D808 28 04
                  EX DE,HL                   ; $D80A EB
                  CALL CMP_HL_DE             ; $D80B CD 0B DC
L_D80E:           LD BC,13                   ; $D80E 01 0D 00 <- $D808
                  POP HL                     ; $D811 E1
                  RET Z                      ; $D812 C8
                  ADD HL,BC                  ; $D813 09
                  JR L_D7F9                  ; $D814 18 E3
MOVE_DOWN:        CALL L_D830                ; $D816 CD 30 D8 <- $D94D,$E501
L_D819:           PUSH BC                    ; $D819 C5 <- $E816
                  EX (SP),HL                 ; $D81A E3
                  POP BC                     ; $D81B C1
L_D81C:           CALL CMP_HL_DE             ; $D81C CD 0B DC <- $D824
                  LD A,(HL)                  ; $D81F 7E
                  LD (BC),A                  ; $D820 02
                  RET Z                      ; $D821 C8
                  DEC BC                     ; $D822 0B
                  DEC HL                     ; $D823 2B
                  JP L_D81C                  ; $D824 C3 1C D8
STACK_CHECK:      PUSH HL                    ; $D827 E5 <- $DD09,$DF71,$E2D6,$E590
                  LD HL,(STREND)             ; $D828 2A BB 03
                  LD B,0                     ; $D82B 06 00
                  ADD HL,BC                  ; $D82D 09
                  ADD HL,BC                  ; $D82E 09
                  LD A,$E5                   ; $D82F 3E E5
                  LD A,$D0                   ; $D831 3E D0
                  SUB L                      ; $D833 95
                  LD L,A                     ; $D834 6F
                  LD A,$FF                   ; $D835 3E FF
                  SBC A,H                    ; $D837 9C
                  JR C,ERR_ENTRIES           ; $D838 38 04
                  LD H,A                     ; $D83A 67
                  ADD HL,SP                  ; $D83B 39
                  POP HL                     ; $D83C E1
                  RET C                      ; $D83D D8
ERR_ENTRIES:      LD E,12                    ; $D83E 1E 0C <- $CEFF,$D838,$DF47,$DF55,$FDFC
                  JR ERROR_HANDLER           ; $D840 18 14
L_D842:           LD HL,($03AA)              ; $D842 2A AA 03 <- $E179
                  LD (CUR_LINE),HL           ; $D845 22 47 03
ERR_SN:           LD E,2                     ; $D848 1E 02 <- $DC19,$DD6A,$DD8F,$DF0B,$DF3C,$E2FA +3
                  LD BC,$141E                ; $D84A 01 1E 14
                  LD BC,$1E                  ; $D84D 01 1E 00
                  LD BC,$121E                ; $D850 01 1E 12
                  LD BC,$221E                ; $D853 01 1E 22
ERROR_HANDLER:    CALL VEC_27                ; $D856 CD C1 00 <- $CF5A,$D0BA,$D328,$D335,$D349,$D3AC +17 [MC-1000A]
                  LD ($0344),A               ; $D859 32 44 03
                  CALL PRINT_CRLF_A          ; $D85C CD BB E0
                  LD HL,$D76C                ; $D85F 21 6C D7
                  LD D,A                     ; $D862 57
                  LD A,$3F                   ; $D863 3E 3F
                  CALL CHAR_OUT              ; $D865 CD 1C DC
                  ADD HL,DE                  ; $D868 19
                  LD A,(HL)                  ; $D869 7E
                  CALL CHAR_OUT              ; $D86A CD 1C DC
                  CALL CHRGET                ; $D86D CD A0 DD
                  CALL CHAR_OUT              ; $D870 CD 1C DC
                  LD HL,$D7DD                ; $D873 21 DD D7
L_D876:           CALL PRINT_STR_ROM         ; $D876 CD 34 E7 <- $DE59
                  LD HL,(CUR_LINE)           ; $D879 2A 47 03
                  LD DE,$FFFE                ; $D87C 11 FE FF
                  CALL CMP_HL_DE             ; $D87F CD 0B DC
                  JP Z,BASIC_COLD            ; $D882 CA 95 CE
                  LD A,H                     ; $D885 7C
                  AND L                      ; $D886 A5
                  INC A                      ; $D887 3C
                  CALL NZ,PRINT_INT_B        ; $D888 C4 83 EE
                  LD A,$C1                   ; $D88B 3E C1
MAIN_LOOP:        XOR A                      ; $D88D AF <- $CF33,$D133,$DC84,$DC9C,$DE5C,$F220 +1
                  LD ($0344),A               ; $D88E 32 44 03
                  LD ($035D),A               ; $D891 32 5D 03
                  CALL PRINT_CRLF_A          ; $D894 CD BB E0
                  XOR A                      ; $D897 AF
                  CALL PR_CHECK              ; $D898 CD 93 D4
                  CALL PRINT_CRLF_A          ; $D89B CD BB E0
                  LD HL,$D7EA                ; $D89E 21 EA D7
                  CALL PRINT_STR_ROM         ; $D8A1 CD 34 E7
LINE_INPUT_LOOP:  LD HL,$FFFF                ; $D8A4 21 FF FF <- $D33E,$D8E6,$D8FA,$D8FF,$D906,$D971
                  LD (CUR_LINE),HL           ; $D8A7 22 47 03
                  LD A,($035D)               ; $D8AA 3A 5D 03
                  OR A                       ; $D8AD B7
                  JR NZ,L_D8C4               ; $D8AE 20 14
                  LD ($035E),HL              ; $D8B0 22 5E 03
                  LD A,(AUTO_FLAG)           ; $D8B3 3A 61 03
                  OR A                       ; $D8B6 B7
                  JR Z,L_D8FC                ; $D8B7 28 43
                  LD BC,$DD4E                ; $D8B9 01 4E DD
                  PUSH BC                    ; $D8BC C5
                  XOR A                      ; $D8BD AF
                  LD (AUTO_FLAG),A           ; $D8BE 32 61 03
                  JP CLEAR_VARS              ; $D8C1 C3 AD D9
L_D8C4:           LD DE,10                   ; $D8C4 11 0A 00 <- $D8AE
                  LD HL,($035B)              ; $D8C7 2A 5B 03
                  ADD HL,DE                  ; $D8CA 19
                  LD ($035B),HL              ; $D8CB 22 5B 03
                  LD ($0200),HL              ; $D8CE 22 00 02
                  EX DE,HL                   ; $D8D1 EB
                  LD HL,($035E)              ; $D8D2 2A 5E 03
                  CALL CMP_HL_DE             ; $D8D5 CD 0B DC
                  JR C,L_D8F6                ; $D8D8 38 1C
                  EX DE,HL                   ; $D8DA EB
                  CALL PRINT_HL_DEC          ; $D8DB CD 8B EE
                  LD HL,$0202                ; $D8DE 21 02 02
                  LD B,3                     ; $D8E1 06 03
                  CALL L_DAD2                ; $D8E3 CD D2 DA
                  JR C,LINE_INPUT_LOOP       ; $D8E6 38 BC
                  LD HL,($035B)              ; $D8E8 2A 5B 03
                  EX DE,HL                   ; $D8EB EB
                  LD HL,$0201                ; $D8EC 21 01 02
                  CALL CHRGET                ; $D8EF CD A0 DD
                  SCF                        ; $D8F2 37
                  PUSH AF                    ; $D8F3 F5
                  JR L_D90D                  ; $D8F4 18 17
L_D8F6:           XOR A                      ; $D8F6 AF <- $D8D8
                  LD ($035D),A               ; $D8F7 32 5D 03
                  JR LINE_INPUT_LOOP         ; $D8FA 18 A8
L_D8FC:           CALL LINE_EDITOR           ; $D8FC CD C9 DA <- $D8B7
                  JR C,LINE_INPUT_LOOP       ; $D8FF 38 A3
LINE_INSERT:      CALL CHRGET                ; $D901 CD A0 DD
                  INC A                      ; $D904 3C
                  DEC A                      ; $D905 3D
                  JP Z,LINE_INPUT_LOOP       ; $D906 CA A4 D8
                  PUSH AF                    ; $D909 F5
                  CALL GET_LINENO            ; $D90A CD FB DE
L_D90D:           PUSH DE                    ; $D90D D5 <- $D8F4
                  CALL TOKENIZE              ; $D90E CD EE D9
                  LD B,A                     ; $D911 47
                  POP DE                     ; $D912 D1
                  POP AF                     ; $D913 F1
                  JP NC,STMT_DISPATCH        ; $D914 D2 7D DD
                  PUSH DE                    ; $D917 D5
                  PUSH BC                    ; $D918 C5
                  XOR A                      ; $D919 AF
                  LD ($03AD),A               ; $D91A 32 AD 03
                  CALL CHRGET                ; $D91D CD A0 DD
                  OR A                       ; $D920 B7
                  PUSH AF                    ; $D921 F5
                  CALL FIND_LINE             ; $D922 CD 82 D9
                  JR C,L_D92D                ; $D925 38 06
                  POP AF                     ; $D927 F1
                  PUSH AF                    ; $D928 F5
                  JP Z,L_DF99                ; $D929 CA 99 DF
                  OR A                       ; $D92C B7
L_D92D:           PUSH BC                    ; $D92D C5 <- $D925
                  JR NC,L_D942               ; $D92E 30 12
                  EX DE,HL                   ; $D930 EB
                  LD HL,(VARTAB)             ; $D931 2A B7 03
L_D934:           LD A,(DE)                  ; $D934 1A <- $D93B
                  LD (BC),A                  ; $D935 02
                  INC BC                     ; $D936 03
                  INC DE                     ; $D937 13
                  CALL CMP_HL_DE             ; $D938 CD 0B DC
                  JR NZ,L_D934               ; $D93B 20 F7
                  LD H,B                     ; $D93D 60
                  LD L,C                     ; $D93E 69
                  LD (VARTAB),HL             ; $D93F 22 B7 03
L_D942:           POP DE                     ; $D942 D1 <- $D92E
                  POP AF                     ; $D943 F1
                  JR Z,RENUMBER_LINKS        ; $D944 28 21
                  LD HL,(VARTAB)             ; $D946 2A B7 03
                  EX (SP),HL                 ; $D949 E3
                  POP BC                     ; $D94A C1
                  ADD HL,BC                  ; $D94B 09
                  PUSH HL                    ; $D94C E5
                  CALL MOVE_DOWN             ; $D94D CD 16 D8
                  POP HL                     ; $D950 E1
                  LD (VARTAB),HL             ; $D951 22 B7 03
                  EX DE,HL                   ; $D954 EB
                  LD (HL),H                  ; $D955 74
                  POP DE                     ; $D956 D1
                  INC HL                     ; $D957 23
                  INC HL                     ; $D958 23
                  LD (HL),E                  ; $D959 73
                  INC HL                     ; $D95A 23
                  LD (HL),D                  ; $D95B 72
                  INC HL                     ; $D95C 23
                  LD DE,$0200                ; $D95D 11 00 02
L_D960:           LD A,(DE)                  ; $D960 1A <- $D965
                  LD (HL),A                  ; $D961 77
                  INC HL                     ; $D962 23
                  INC DE                     ; $D963 13
                  OR A                       ; $D964 B7
                  JR NZ,L_D960               ; $D965 20 F9
RENUMBER_LINKS:   CALL CLEAR_VARS            ; $D967 CD AD D9 <- $D944,$EA5F,$EA6A
                  INC HL                     ; $D96A 23
                  EX DE,HL                   ; $D96B EB
L_D96C:           LD H,D                     ; $D96C 62 <- $D980
                  LD L,E                     ; $D96D 6B
                  LD A,(HL)                  ; $D96E 7E
                  INC HL                     ; $D96F 23
                  OR (HL)                    ; $D970 B6
                  JP Z,LINE_INPUT_LOOP       ; $D971 CA A4 D8
                  INC HL                     ; $D974 23
                  INC HL                     ; $D975 23
                  INC HL                     ; $D976 23
                  XOR A                      ; $D977 AF
L_D978:           CP (HL)                    ; $D978 BE <- $D97A
                  INC HL                     ; $D979 23
                  JR NZ,L_D978               ; $D97A 20 FC
                  EX DE,HL                   ; $D97C EB
                  LD (HL),E                  ; $D97D 73
                  INC HL                     ; $D97E 23
                  LD (HL),D                  ; $D97F 72
                  JR L_D96C                  ; $D980 18 EA
FIND_LINE:        LD HL,(TXTTAB)             ; $D982 2A 49 03 <- $D0B5,$D922,$DC79,$DDBA,$DF92
L_D985:           LD B,H                     ; $D985 44 <- $D99F,$DF8F
                  LD C,L                     ; $D986 4D
                  LD A,(HL)                  ; $D987 7E
                  INC HL                     ; $D988 23
                  OR (HL)                    ; $D989 B6
                  DEC HL                     ; $D98A 2B
                  RET Z                      ; $D98B C8
                  INC HL                     ; $D98C 23
                  INC HL                     ; $D98D 23
                  LD A,(HL)                  ; $D98E 7E
                  INC HL                     ; $D98F 23
                  LD H,(HL)                  ; $D990 66
                  LD L,A                     ; $D991 6F
                  CALL CMP_HL_DE             ; $D992 CD 0B DC
                  LD H,B                     ; $D995 60
                  LD L,C                     ; $D996 69
                  LD A,(HL)                  ; $D997 7E
                  INC HL                     ; $D998 23
                  LD H,(HL)                  ; $D999 66
                  LD L,A                     ; $D99A 6F
                  CCF                        ; $D99B 3F
                  RET Z                      ; $D99C C8
                  CCF                        ; $D99D 3F
                  RET NC                     ; $D99E D0
                  JR L_D985                  ; $D99F 18 E4
CMD_NEW:          RET NZ                     ; $D9A1 C0
CLEAR_PROGRAM:    LD HL,(TXTTAB)             ; $D9A2 2A 49 03 <- $CF0C,$EA28
                  XOR A                      ; $D9A5 AF
                  LD (HL),A                  ; $D9A6 77
                  INC HL                     ; $D9A7 23
                  LD (HL),A                  ; $D9A8 77
                  INC HL                     ; $D9A9 23
                  LD (VARTAB),HL             ; $D9AA 22 B7 03
CLEAR_VARS:       LD HL,(TXTTAB)             ; $D9AD 2A 49 03 <- $D8C1,$D967,$DF64
                  DEC HL                     ; $D9B0 2B
CLEAR_NOARGS:     LD (TEXT_PTR),HL           ; $D9B1 22 AF 03 <- $DF61,$DF67,$F8F9
                  LD HL,(MEMSIZ)             ; $D9B4 2A 92 03
                  LD (FRETOP),HL             ; $D9B7 22 A6 03
                  XOR A                      ; $D9BA AF
                  CALL CMD_RESTORE           ; $D9BB CD AF DD
                  LD HL,(VARTAB)             ; $D9BE 2A B7 03
                  LD (ARYTAB),HL             ; $D9C1 22 B9 03
                  LD (STREND),HL             ; $D9C4 22 BB 03
RESET_STACK:      POP BC                     ; $D9C7 C1 <- $CEE3,$CF30,$FEB2
                  LD HL,(STACK_TOP)          ; $D9C8 2A 45 03
                  LD SP,HL                   ; $D9CB F9
                  LD HL,$0396                ; $D9CC 21 96 03
                  LD ($0394),HL              ; $D9CF 22 94 03
                  XOR A                      ; $D9D2 AF
                  LD L,A                     ; $D9D3 6F
                  LD H,A                     ; $D9D4 67
                  LD ($03B5),HL              ; $D9D5 22 B5 03
                  LD ($03AC),A               ; $D9D8 32 AC 03
                  PUSH HL                    ; $D9DB E5
                  PUSH BC                    ; $D9DC C5
L_D9DD:           LD HL,(TEXT_PTR)           ; $D9DD 2A AF 03 <- $E187
                  RET                        ; $D9E0 C9
PROMPT_Q:         LD A,$3F                   ; $D9E1 3E 3F <- $E1A4,$E1DD
                  CALL CHAR_OUT              ; $D9E3 CD 1C DC
                  LD A,$20                   ; $D9E6 3E 20
                  CALL CHAR_OUT              ; $D9E8 CD 1C DC
                  JP LINE_EDITOR             ; $D9EB C3 C9 DA
TOKENIZE:         XOR A                      ; $D9EE AF <- $D90E
                  LD ($0391),A               ; $D9EF 32 91 03
                  LD C,5                     ; $D9F2 0E 05
                  LD DE,$0200                ; $D9F4 11 00 02
L_D9F7:           LD A,(HL)                  ; $D9F7 7E <- $DA80
                  CP $20                     ; $D9F8 FE 20
                  JP Z,L_DA67                ; $D9FA CA 67 DA
                  LD B,A                     ; $D9FD 47
                  CP $22                     ; $D9FE FE 22
                  JP Z,L_DA8C                ; $DA00 CA 8C DA
                  OR A                       ; $DA03 B7
                  JP Z,L_DA92                ; $DA04 CA 92 DA
                  LD A,($0391)               ; $DA07 3A 91 03
                  OR A                       ; $DA0A B7
                  LD A,(HL)                  ; $DA0B 7E
                  JP NZ,L_DA67               ; $DA0C C2 67 DA
                  CP $30                     ; $DA0F FE 30
                  JR C,L_DA18                ; $DA11 38 05
                  CP $3C                     ; $DA13 FE 3C
                  JP C,L_DA67                ; $DA15 DA 67 DA
L_DA18:           PUSH DE                    ; $DA18 D5 <- $DA11
                  LD DE,$D590                ; $DA19 11 90 D5
                  PUSH BC                    ; $DA1C C5
                  LD BC,$DA63                ; $DA1D 01 63 DA
                  PUSH BC                    ; $DA20 C5
                  LD B,$7F                   ; $DA21 06 7F
                  LD A,(HL)                  ; $DA23 7E
                  CP $61                     ; $DA24 FE 61
                  JR C,L_DA2F                ; $DA26 38 07
                  CP $7B                     ; $DA28 FE 7B
                  JR NC,L_DA2F               ; $DA2A 30 03
                  AND $5F                    ; $DA2C E6 5F
                  LD (HL),A                  ; $DA2E 77
L_DA2F:           LD C,(HL)                  ; $DA2F 4E <- $DA26,$DA2A,$DA5C
                  EX DE,HL                   ; $DA30 EB
L_DA31:           INC HL                     ; $DA31 23 <- $DA33,$DA3C
                  OR (HL)                    ; $DA32 B6
                  JP P,L_DA31                ; $DA33 F2 31 DA
                  INC B                      ; $DA36 04
                  LD A,(HL)                  ; $DA37 7E
                  AND $7F                    ; $DA38 E6 7F
                  RET Z                      ; $DA3A C8
                  CP C                       ; $DA3B B9
                  JR NZ,L_DA31               ; $DA3C 20 F3
                  EX DE,HL                   ; $DA3E EB
                  PUSH HL                    ; $DA3F E5
L_DA40:           INC DE                     ; $DA40 13 <- $DA59
                  LD A,(DE)                  ; $DA41 1A
                  OR A                       ; $DA42 B7
                  JP M,L_DA5F                ; $DA43 FA 5F DA
                  LD C,A                     ; $DA46 4F
                  LD A,B                     ; $DA47 78
                  CP $89                     ; $DA48 FE 89
                  JR NZ,L_DA50               ; $DA4A 20 04
                  CALL CHRGET                ; $DA4C CD A0 DD
                  DEC HL                     ; $DA4F 2B
L_DA50:           INC HL                     ; $DA50 23 <- $DA4A
                  LD A,(HL)                  ; $DA51 7E
                  CP $61                     ; $DA52 FE 61
                  JR C,L_DA58                ; $DA54 38 02
                  AND $5F                    ; $DA56 E6 5F
L_DA58:           CP C                       ; $DA58 B9 <- $DA54
                  JR Z,L_DA40                ; $DA59 28 E5
                  POP HL                     ; $DA5B E1
                  JP L_DA2F                  ; $DA5C C3 2F DA
L_DA5F:           LD C,B                     ; $DA5F 48 <- $DA43
                  POP AF                     ; $DA60 F1
                  EX DE,HL                   ; $DA61 EB
                  RET                        ; $DA62 C9
TOKENIZE_RET:     EX DE,HL                   ; $DA63 EB
                  LD A,C                     ; $DA64 79
                  POP BC                     ; $DA65 C1
                  POP DE                     ; $DA66 D1
L_DA67:           INC HL                     ; $DA67 23 <- $D9FA,$DA0C,$DA15,$DA8A
                  LD (DE),A                  ; $DA68 12
                  INC DE                     ; $DA69 13
                  INC C                      ; $DA6A 0C
                  SUB $3A                    ; $DA6B D6 3A
                  JR Z,L_DA73                ; $DA6D 28 04
                  CP $49                     ; $DA6F FE 49
                  JR NZ,L_DA76               ; $DA71 20 03
L_DA73:           LD ($0391),A               ; $DA73 32 91 03 <- $DA6D
L_DA76:           CP $71                     ; $DA76 FE 71 <- $DA71
                  JR Z,L_DA83                ; $DA78 28 09
                  CP $70                     ; $DA7A FE 70
                  JR Z,L_DA83                ; $DA7C 28 05
                  CP $55                     ; $DA7E FE 55
                  JP NZ,L_D9F7               ; $DA80 C2 F7 D9
L_DA83:           LD B,0                     ; $DA83 06 00 <- $DA78,$DA7C
L_DA85:           LD A,(HL)                  ; $DA85 7E <- $DA90
                  OR A                       ; $DA86 B7
                  JR Z,L_DA92                ; $DA87 28 09
                  CP B                       ; $DA89 B8
                  JR Z,L_DA67                ; $DA8A 28 DB
L_DA8C:           INC HL                     ; $DA8C 23 <- $DA00
                  LD (DE),A                  ; $DA8D 12
                  INC C                      ; $DA8E 0C
                  INC DE                     ; $DA8F 13
                  JR L_DA85                  ; $DA90 18 F3
L_DA92:           LD HL,$01FF                ; $DA92 21 FF 01 <- $DA04,$DA87
                  LD (DE),A                  ; $DA95 12
                  INC DE                     ; $DA96 13
                  LD (DE),A                  ; $DA97 12
                  INC DE                     ; $DA98 13
                  LD (DE),A                  ; $DA99 12
                  RET                        ; $DA9A C9
L_DA9B:           CALL PRINT_CRLF            ; $DA9B CD C7 E0 <- $DAE6
                  XOR A                      ; $DA9E AF
                  LD ($035D),A               ; $DA9F 32 5D 03
                  RET                        ; $DAA2 C9
L_DAA3:           LD A,$1A                   ; $DAA3 3E 1A <- $DAE1
                  CALL CHAR_OUT              ; $DAA5 CD 1C DC
                  LD A,$1E                   ; $DAA8 3E 1E
                  CALL CHAR_OUT              ; $DAAA CD 1C DC
                  JP L_DAD2                  ; $DAAD C3 D2 DA
L_DAB0:           LD A,8                     ; $DAB0 3E 08 <- $DAFC,$DB01
                  LD C,A                     ; $DAB2 4F
                  LD A,B                     ; $DAB3 78
                  CP 2                       ; $DAB4 FE 02
                  CALL C,BEEP                ; $DAB6 DC FC C0
                  JR C,L_DAD2                ; $DAB9 38 17
                  LD A,C                     ; $DABB 79
                  DEC B                      ; $DABC 05
                  DEC HL                     ; $DABD 2B
                  CALL CHAR_OUT              ; $DABE CD 1C DC
                  JR NZ,L_DAD2               ; $DAC1 20 0F
L_DAC3:           CALL CHAR_OUT              ; $DAC3 CD 1C DC <- $DAF7
L_DAC6:           CALL PRINT_CRLF            ; $DAC6 CD C7 E0 <- $DAF2
LINE_EDITOR:      LD HL,$0200                ; $DAC9 21 00 02 <- $C01E,$D8FC,$D9EB
                  LD B,1                     ; $DACC 06 01
                  LD A,B                     ; $DACE 78
                  LD ($0351),A               ; $DACF 32 51 03
L_DAD2:           LD A,($0351)               ; $DAD2 3A 51 03 <- $D8E3,$DAAD,$DAB9,$DAC1,$DB18,$DB2D +5
                  CP B                       ; $DAD5 B8
                  JR NC,L_DADC               ; $DAD6 30 04
                  LD A,B                     ; $DAD8 78
                  LD ($0351),A               ; $DAD9 32 51 03
L_DADC:           CALL API_KEY               ; $DADC CD 06 C0 <- $DAD6
                  CP $1E                     ; $DADF FE 1E
                  JP Z,L_DAA3                ; $DAE1 CA A3 DA
                  CP 3                       ; $DAE4 FE 03
                  CALL Z,L_DA9B              ; $DAE6 CC 9B DA
                  SCF                        ; $DAE9 37
                  RET Z                      ; $DAEA C8
                  CP 13                      ; $DAEB FE 0D
                  JP Z,L_E0C2                ; $DAED CA C2 E0
                  CP $15                     ; $DAF0 FE 15
                  JP Z,L_DAC6                ; $DAF2 CA C6 DA
                  CP $40                     ; $DAF5 FE 40
                  JP Z,L_DAC3                ; $DAF7 CA C3 DA
                  CP $7F                     ; $DAFA FE 7F
                  JP Z,L_DAB0                ; $DAFC CA B0 DA
                  CP 8                       ; $DAFF FE 08
                  JP Z,L_DAB0                ; $DB01 CA B0 DA
                  CP 12                      ; $DB04 FE 0C
                  JP Z,L_DB3C                ; $DB06 CA 3C DB
                  CP 10                      ; $DB09 FE 0A
                  JP Z,L_DB4C                ; $DB0B CA 4C DB
                  CP 11                      ; $DB0E FE 0B
                  JP Z,L_DB7A                ; $DB10 CA 7A DB
                  LD C,A                     ; $DB13 4F
                  LD A,B                     ; $DB14 78
                  CP $FF                     ; $DB15 FE FF
                  LD A,C                     ; $DB17 79
                  JP NC,L_DAD2               ; $DB18 D2 D2 DA
                  CALL L_DBC4                ; $DB1B CD C4 DB
                  OR A                       ; $DB1E B7
                  JR NZ,L_DB24               ; $DB1F 20 03
                  LD A,$38                   ; $DB21 3E 38
                  LD C,A                     ; $DB23 4F
L_DB24:           LD (HL),C                  ; $DB24 71 <- $DB1F
                  LD ($03AD),A               ; $DB25 32 AD 03
L_DB28:           INC HL                     ; $DB28 23 <- $DB49
                  INC B                      ; $DB29 04
L_DB2A:           CALL CHAR_OUT              ; $DB2A CD 1C DC <- $DC08
                  JP L_DAD2                  ; $DB2D C3 D2 DA

; =====================================================================
; $DB30  [MC-1000A] RESIDENTE CLEAR2 frag_warm (ex-bloco morto do editor): teto de himem no warm
; =====================================================================
WARM_CAP:         LD A,(INT_FLAG)            ; $DB30 3A CA 00 <- $FE02 [MC-1000A]
                  OR A                       ; $DB33 B7 [MC-1000A]
                  JP Z,WC_STORE              ; $DB34 CA 18 EA [MC-1000A]
                  JP wc_cap                  ; $DB37 C3 76 CC [MC-1000A]
        defb $18,$F6                          ; $DB3A .. (nao alcancado: sobra/codigo morto/dado)
L_DB3C:           LD C,A                     ; $DB3C 4F <- $DB06
                  LD A,($0351)               ; $DB3D 3A 51 03
                  DEC A                      ; $DB40 3D
                  CP B                       ; $DB41 B8
                  LD A,C                     ; $DB42 79
                  CALL C,BEEP                ; $DB43 DC FC C0
                  JP C,L_DAD2                ; $DB46 DA D2 DA
                  JP L_DB28                  ; $DB49 C3 28 DB
L_DB4C:           PUSH AF                    ; $DB4C F5 <- $DB0B
                  LD A,(DLNG)                ; $DB4D 3A 13 01
                  ADD A,B                    ; $DB50 80
                  LD C,A                     ; $DB51 4F
                  LD A,($0351)               ; $DB52 3A 51 03
                  CP C                       ; $DB55 B9
                  CALL C,BEEP                ; $DB56 DC FC C0
                  JR C,L_DB76                ; $DB59 38 1B
                  LD B,C                     ; $DB5B 41
                  POP AF                     ; $DB5C F1
                  LD C,A                     ; $DB5D 4F
                  CALL PUTCHAR               ; $DB5E CD 97 C8
                  LD A,(PRINT_COL)           ; $DB61 3A 8E 03
                  LD C,A                     ; $DB64 4F
                  LD A,(DLNG)                ; $DB65 3A 13 01
                  ADD A,C                    ; $DB68 81
                  LD (PRINT_COL),A           ; $DB69 32 8E 03
                  LD DE,(DLNG)               ; $DB6C ED 5B 13 01
                  LD A,E                     ; $DB70 7B
                  LD E,A                     ; $DB71 5F
                  ADD HL,DE                  ; $DB72 19
                  JP L_DAD2                  ; $DB73 C3 D2 DA
L_DB76:           POP AF                     ; $DB76 F1 <- $DB59,$DB84,$DB8B
                  JP L_DAD2                  ; $DB77 C3 D2 DA
L_DB7A:           PUSH AF                    ; $DB7A F5 <- $DB10
                  LD A,(DLNG)                ; $DB7B 3A 13 01
                  LD C,A                     ; $DB7E 4F
                  LD A,B                     ; $DB7F 78
                  SUB C                      ; $DB80 91
                  CALL C,BEEP                ; $DB81 DC FC C0
                  JR C,L_DB76                ; $DB84 38 F0
                  CP 1                       ; $DB86 FE 01
                  CALL C,BEEP                ; $DB88 DC FC C0
                  JR C,L_DB76                ; $DB8B 38 E9
                  LD B,A                     ; $DB8D 47
                  POP AF                     ; $DB8E F1
                  LD C,A                     ; $DB8F 4F
                  CALL PUTCHAR               ; $DB90 CD 97 C8
                  LD DE,(DLNG)               ; $DB93 ED 5B 13 01
                  LD A,E                     ; $DB97 7B
                  LD E,A                     ; $DB98 5F
                  XOR A                      ; $DB99 AF
                  SBC HL,DE                  ; $DB9A ED 52
                  LD A,(DLNG)                ; $DB9C 3A 13 01
                  LD C,A                     ; $DB9F 4F
                  LD A,(PRINT_COL)           ; $DBA0 3A 8E 03
                  SUB C                      ; $DBA3 91
                  LD (PRINT_COL),A           ; $DBA4 32 8E 03
                  JP L_DAD2                  ; $DBA7 C3 D2 DA

; =====================================================================
; $DBAA  DADOS: expansao de tecla; SYNCHK, saida de caractere, LIST, FOR, execucao, CHRGET, break/pausa
; =====================================================================
; --- dados $DBAA-$DBC3: tabela de expansao tecla -> palavra-chave (SHIFT+letra) ---
KEY_EXPAND_TABLE:
        defb $87,$8D,$A9,$83,$D7,$81,$89,$93  ; $DBAA ........
        defb $85,$BA,$96,$A8,$86,$99,$A7,$97  ; $DBB2 ........
        defb $90,$8A,$BC,$AD,$AB,$8C,$AA,$82  ; $DBBA ........
        defb $9E,$8E                          ; $DBC2 ..
L_DBC4:           CP $61                     ; $DBC4 FE 61 <- $DB1B
                  RET C                      ; $DBC6 D8
                  CP $7B                     ; $DBC7 FE 7B
                  RET NC                     ; $DBC9 D0
                  SUB $61                    ; $DBCA D6 61
                  PUSH DE                    ; $DBCC D5
                  PUSH HL                    ; $DBCD E5
                  LD HL,$DBAA                ; $DBCE 21 AA DB
                  LD E,A                     ; $DBD1 5F
                  LD D,0                     ; $DBD2 16 00
                  ADD HL,DE                  ; $DBD4 19
                  LD A,(HL)                  ; $DBD5 7E
                  POP HL                     ; $DBD6 E1
                  SUB $7F                    ; $DBD7 D6 7F
                  LD C,A                     ; $DBD9 4F
                  LD DE,$D591                ; $DBDA 11 91 D5
L_DBDD:           LD A,(DE)                  ; $DBDD 1A <- $DBE0,$DBE4
                  INC DE                     ; $DBDE 13
                  OR A                       ; $DBDF B7
                  JP P,L_DBDD                ; $DBE0 F2 DD DB
                  DEC C                      ; $DBE3 0D
                  JR NZ,L_DBDD               ; $DBE4 20 F7
L_DBE6:           AND $7F                    ; $DBE6 E6 7F <- $DBFE
                  LD C,A                     ; $DBE8 4F
                  LD A,B                     ; $DBE9 78
                  CP $FF                     ; $DBEA FE FF
                  LD A,C                     ; $DBEC 79
                  JP NC,L_DC06               ; $DBED D2 06 DC
                  JR NC,L_DC06               ; $DBF0 30 14
                  LD (HL),C                  ; $DBF2 71
                  LD ($03AD),A               ; $DBF3 32 AD 03
                  INC HL                     ; $DBF6 23
                  INC B                      ; $DBF7 04
                  CALL CHAR_OUT              ; $DBF8 CD 1C DC
                  LD A,(DE)                  ; $DBFB 1A
                  INC DE                     ; $DBFC 13
                  OR A                       ; $DBFD B7
                  JP P,L_DBE6                ; $DBFE F2 E6 DB
                  POP DE                     ; $DC01 D1
                  POP AF                     ; $DC02 F1
                  JP L_DAD2                  ; $DC03 C3 D2 DA
L_DC06:           POP DE                     ; $DC06 D1 <- $DBED,$DBF0
                  POP AF                     ; $DC07 F1
                  JP L_DB2A                  ; $DC08 C3 2A DB
CMP_HL_DE:        LD A,H                     ; $DC0B 7C <- $C829,$CA46,$CA6A,$CABD,$CEFC,$D198 +35
                  SUB D                      ; $DC0C 92
                  RET NZ                     ; $DC0D C0
                  LD A,L                     ; $DC0E 7D
                  SUB E                      ; $DC0F 93
                  RET                        ; $DC10 C9
SYNCHK:           LD A,(HL)                  ; $DC11 7E <- $CF7B,$CF85,$D03B,$D37B,$D521,$DD19 +26
                  EX (SP),HL                 ; $DC12 E3
                  CP (HL)                    ; $DC13 BE
                  INC HL                     ; $DC14 23
                  EX (SP),HL                 ; $DC15 E3
                  JP Z,CHRGET                ; $DC16 CA A0 DD
                  JP ERR_SN                  ; $DC19 C3 48 D8
CHAR_OUT:         PUSH AF                    ; $DC1C F5 <- $D369,$D371,$D865,$D86A,$D870,$D9E3 +19
                  LD A,($0344)               ; $DC1D 3A 44 03
                  OR A                       ; $DC20 B7
                  JP NZ,L_E767               ; $DC21 C2 67 E7
                  POP AF                     ; $DC24 F1
                  PUSH BC                    ; $DC25 C5
                  PUSH AF                    ; $DC26 F5
                  CP $20                     ; $DC27 FE 20
                  JR C,L_DC45                ; $DC29 38 1A
                  CP $7F                     ; $DC2B FE 7F
                  JR NZ,L_DC34               ; $DC2D 20 05
                  LD A,(PRINT_COL)           ; $DC2F 3A 8E 03
                  JR $+15                    ; $DC32 18 0D -> L_DC41 ($DC41, entrada sobreposta)
L_DC34:           LD A,(WIDTH_CUR)           ; $DC34 3A 42 03 <- $DC2D
                  LD B,A                     ; $DC37 47
                  LD A,(PRINT_COL)           ; $DC38 3A 8E 03
                  CP B                       ; $DC3B B8
                  CALL Z,PRINT_CRLF          ; $DC3C CC C7 E0
                  INC A                      ; $DC3F 3C
                  LD C,$3D                   ; $DC40 0E 3D
                  LD (PRINT_COL),A           ; $DC42 32 8E 03
L_DC45:           POP AF                     ; $DC45 F1 <- $DC29
                  POP BC                     ; $DC46 C1
                  PUSH AF                    ; $DC47 F5
                  PUSH BC                    ; $DC48 C5
                  CALL CHAR_OUT_PR           ; $DC49 CD A6 F1
                  POP BC                     ; $DC4C C1
                  POP AF                     ; $DC4D F1
                  RET                        ; $DC4E C9
CMD_LIST:         CALL GET_LINENO            ; $DC4F CD FB DE
                  JR NZ,L_DC5F               ; $DC52 20 0B
                  LD A,E                     ; $DC54 7B
                  OR D                       ; $DC55 B2
                  JR Z,L_DC78                ; $DC56 28 20
                  EX DE,HL                   ; $DC58 EB
                  LD ($035E),HL              ; $DC59 22 5E 03
                  EX DE,HL                   ; $DC5C EB
                  JR L_DC78                  ; $DC5D 18 19
L_DC5F:           PUSH DE                    ; $DC5F D5 <- $DC52
                  LD A,(HL)                  ; $DC60 7E
                  CP $BF                     ; $DC61 FE BF
                  LD E,2                     ; $DC63 1E 02
                  JP NZ,ERROR_HANDLER        ; $DC65 C2 56 D8
                  INC HL                     ; $DC68 23
                  CALL GET_LINENO            ; $DC69 CD FB DE
                  LD A,E                     ; $DC6C 7B
                  OR D                       ; $DC6D B2
                  JR NZ,L_DC73               ; $DC6E 20 03
                  LD DE,$FFFF                ; $DC70 11 FF FF
L_DC73:           EX DE,HL                   ; $DC73 EB <- $DC6E
                  LD ($035E),HL              ; $DC74 22 5E 03
                  POP DE                     ; $DC77 D1
L_DC78:           POP BC                     ; $DC78 C1 <- $DC56,$DC5D
                  CALL FIND_LINE             ; $DC79 CD 82 D9
                  PUSH BC                    ; $DC7C C5
L_DC7D:           POP HL                     ; $DC7D E1 <- $DCBC,$DCC3
                  LD C,(HL)                  ; $DC7E 4E
                  INC HL                     ; $DC7F 23
                  LD B,(HL)                  ; $DC80 46
                  INC HL                     ; $DC81 23
                  LD A,B                     ; $DC82 78
                  OR C                       ; $DC83 B1
                  JP Z,MAIN_LOOP             ; $DC84 CA 8D D8
                  CALL KEY_CHECK_EXEC        ; $DC87 CD C9 DD
                  PUSH BC                    ; $DC8A C5
                  CALL PRINT_CRLF            ; $DC8B CD C7 E0
                  LD E,(HL)                  ; $DC8E 5E
                  INC HL                     ; $DC8F 23
                  LD D,(HL)                  ; $DC90 56
                  PUSH HL                    ; $DC91 E5
                  LD HL,($035E)              ; $DC92 2A 5E 03
                  CALL CMP_HL_DE             ; $DC95 CD 0B DC
                  POP HL                     ; $DC98 E1
                  JR NC,L_DC9F               ; $DC99 30 04
                  POP BC                     ; $DC9B C1
                  JP MAIN_LOOP               ; $DC9C C3 8D D8
L_DC9F:           INC HL                     ; $DC9F 23 <- $DC99
                  PUSH HL                    ; $DCA0 E5
                  EX DE,HL                   ; $DCA1 EB
                  CALL PRINT_HL_DEC          ; $DCA2 CD 8B EE
                  LD A,$20                   ; $DCA5 3E 20
                  POP HL                     ; $DCA7 E1
L_DCA8:           CALL CHAR_OUT              ; $DCA8 CD 1C DC <- $DCB8,$DCC6
L_DCAB:           LD A,(HL)                  ; $DCAB 7E <- $DCD8
                  CP $22                     ; $DCAC FE 22
                  JR NZ,L_DCC1               ; $DCAE 20 11
L_DCB0:           CALL CHAR_OUT              ; $DCB0 CD 1C DC <- $DCBF
                  INC HL                     ; $DCB3 23
                  LD A,(HL)                  ; $DCB4 7E
                  CP $22                     ; $DCB5 FE 22
                  INC HL                     ; $DCB7 23
                  JR Z,L_DCA8                ; $DCB8 28 EE
                  DEC HL                     ; $DCBA 2B
                  OR A                       ; $DCBB B7
                  JP Z,L_DC7D                ; $DCBC CA 7D DC
                  JR L_DCB0                  ; $DCBF 18 EF
L_DCC1:           OR A                       ; $DCC1 B7 <- $DCAE
                  INC HL                     ; $DCC2 23
                  JP Z,L_DC7D                ; $DCC3 CA 7D DC
                  JP P,L_DCA8                ; $DCC6 F2 A8 DC
                  PUSH AF                    ; $DCC9 F5
                  LD A,$20                   ; $DCCA 3E 20
                  CALL CHAR_OUT              ; $DCCC CD 1C DC
                  POP AF                     ; $DCCF F1
                  CALL LIST_KEYWORD          ; $DCD0 CD DA DC
                  LD A,$20                   ; $DCD3 3E 20
                  CALL CHAR_OUT              ; $DCD5 CD 1C DC
                  JR L_DCAB                  ; $DCD8 18 D1
LIST_KEYWORD:     SUB $7F                    ; $DCDA D6 7F <- $DCD0
                  LD C,A                     ; $DCDC 4F
                  LD DE,$D591                ; $DCDD 11 91 D5
L_DCE0:           LD A,(DE)                  ; $DCE0 1A <- $DCE3,$DCE7
                  INC DE                     ; $DCE1 13
                  OR A                       ; $DCE2 B7
                  JP P,L_DCE0                ; $DCE3 F2 E0 DC
                  DEC C                      ; $DCE6 0D
                  JR NZ,L_DCE0               ; $DCE7 20 F7
L_DCE9:           AND $7F                    ; $DCE9 E6 7F <- $DCF1
                  CALL CHAR_OUT              ; $DCEB CD 1C DC
                  LD A,(DE)                  ; $DCEE 1A
                  INC DE                     ; $DCEF 13
                  OR A                       ; $DCF0 B7
                  JP P,L_DCE9                ; $DCF1 F2 E9 DC
                  RET                        ; $DCF4 C9
CMD_FOR:          LD A,$64                   ; $DCF5 3E 64
                  LD ($03AC),A               ; $DCF7 32 AC 03
                  CALL CMD_LET               ; $DCFA CD D7 DF
                  EX (SP),HL                 ; $DCFD E3
                  CALL FIND_FRAME            ; $DCFE CD F5 D7
                  POP DE                     ; $DD01 D1
                  JR NZ,L_DD06               ; $DD02 20 02
                  ADD HL,BC                  ; $DD04 09
                  LD SP,HL                   ; $DD05 F9
L_DD06:           EX DE,HL                   ; $DD06 EB <- $DD02
                  LD C,8                     ; $DD07 0E 08
                  CALL STACK_CHECK           ; $DD09 CD 27 D8
                  PUSH HL                    ; $DD0C E5
                  CALL CMD_DATA              ; $DD0D CD C2 DF
                  EX (SP),HL                 ; $DD10 E3
                  PUSH HL                    ; $DD11 E5
                  LD HL,(CUR_LINE)           ; $DD12 2A 47 03
                  EX (SP),HL                 ; $DD15 E3
                  CALL CHECK_NUMERIC         ; $DD16 CD BF E2
                  CALL SYNCHK                ; $DD19 CD 11 DC
                  defb $B7                    ; $DD1C byte inline (consumido pelo CALL anterior)
                  CALL EVAL_NUMERIC          ; $DD1D CD BC E2
                  PUSH HL                    ; $DD20 E5
                  CALL FAC_LOAD_HL           ; $DD21 CD 1F ED
                  POP HL                     ; $DD24 E1
                  PUSH BC                    ; $DD25 C5
                  PUSH DE                    ; $DD26 D5
                  LD BC,$8100                ; $DD27 01 00 81
                  LD D,C                     ; $DD2A 51
                  LD E,D                     ; $DD2B 5A
                  LD A,(HL)                  ; $DD2C 7E
                  CP $BC                     ; $DD2D FE BC
                  LD A,1                     ; $DD2F 3E 01
                  JR NZ,L_DD41               ; $DD31 20 0E
                  CALL CHRGET                ; $DD33 CD A0 DD
                  CALL EVAL_NUMERIC          ; $DD36 CD BC E2
                  PUSH HL                    ; $DD39 E5
                  CALL FAC_LOAD_HL           ; $DD3A CD 1F ED
                  CALL FAC_SIGN_TEST         ; $DD3D CD D3 EC
                  POP HL                     ; $DD40 E1
L_DD41:           PUSH BC                    ; $DD41 C5 <- $DD31
                  PUSH DE                    ; $DD42 D5
                  PUSH AF                    ; $DD43 F5
                  INC SP                     ; $DD44 33
                  PUSH HL                    ; $DD45 E5
                  LD HL,(TEXT_PTR)           ; $DD46 2A AF 03
                  EX (SP),HL                 ; $DD49 E3
L_DD4A:           LD B,$81                   ; $DD4A 06 81 <- $E2A9
                  PUSH BC                    ; $DD4C C5
                  INC SP                     ; $DD4D 33
EXEC_LOOP:        LD A,(SLOW_FLAG)           ; $DD4E 3A 60 03 <- $E2B3
                  OR A                       ; $DD51 B7
                  JR Z,L_DD5A                ; $DD52 28 06
                  LD BC,$80                  ; $DD54 01 80 00
                  CALL DELAY                 ; $DD57 CD 0E C3
L_DD5A:           CALL API_KEY_POLL          ; $DD5A CD 09 C0 <- $DD52
                  OR A                       ; $DD5D B7
                  CALL BREAK_CHECK           ; $DD5E CD DC DD [MC-1000A]
                  LD (TEXT_PTR),HL           ; $DD61 22 AF 03
                  LD A,(HL)                  ; $DD64 7E
                  CP $3A                     ; $DD65 FE 3A
                  JR Z,STMT_DISPATCH         ; $DD67 28 14
                  OR A                       ; $DD69 B7
                  JP NZ,ERR_SN               ; $DD6A C2 48 D8
                  INC HL                     ; $DD6D 23
                  LD A,(HL)                  ; $DD6E 7E
                  INC HL                     ; $DD6F 23
                  OR (HL)                    ; $DD70 B6
                  JP Z,END_PAUSE             ; $DD71 CA 29 DE
                  INC HL                     ; $DD74 23
                  LD E,(HL)                  ; $DD75 5E
                  INC HL                     ; $DD76 23
                  LD D,(HL)                  ; $DD77 56
                  EX DE,HL                   ; $DD78 EB
                  LD (CUR_LINE),HL           ; $DD79 22 47 03
                  EX DE,HL                   ; $DD7C EB
STMT_DISPATCH:    CALL CHRGET                ; $DD7D CD A0 DD <- $D914,$DD67
                  LD DE,$DD4E                ; $DD80 11 4E DD
                  PUSH DE                    ; $DD83 D5
L_DD84:           RET Z                      ; $DD84 C8 <- $E066
L_DD85:           CALL TRACE                 ; $DD85 CD 56 D3 <- $E03F
                  SUB $80                    ; $DD88 D6 80
                  JP C,CMD_LET               ; $DD8A DA D7 DF
                  CP $36                     ; $DD8D FE 36
                  JP NC,ERR_SN               ; $DD8F D2 48 D8
                  RLCA                       ; $DD92 07
                  LD C,A                     ; $DD93 4F
                  LD B,0                     ; $DD94 06 00
                  EX DE,HL                   ; $DD96 EB
                  LD HL,$D6EB                ; $DD97 21 EB D6
                  ADD HL,BC                  ; $DD9A 09
                  LD C,(HL)                  ; $DD9B 4E
                  INC HL                     ; $DD9C 23
                  LD B,(HL)                  ; $DD9D 46
                  PUSH BC                    ; $DD9E C5
                  EX DE,HL                   ; $DD9F EB
CHRGET:           INC HL                     ; $DDA0 23 <- $CCB0,$D027,$D226,$D3C3,$D3D4,$D49D +47
                  LD A,(HL)                  ; $DDA1 7E
                  CP $3A                     ; $DDA2 FE 3A
                  RET NC                     ; $DDA4 D0
                  CP $20                     ; $DDA5 FE 20
                  JR Z,CHRGET                ; $DDA7 28 F7
                  CP $30                     ; $DDA9 FE 30
                  CCF                        ; $DDAB 3F
                  INC A                      ; $DDAC 3C
                  DEC A                      ; $DDAD 3D
                  RET                        ; $DDAE C9
CMD_RESTORE:      EX DE,HL                   ; $DDAF EB <- $D9BB
                  LD HL,(TXTTAB)             ; $DDB0 2A 49 03
                  JR Z,L_DDC3                ; $DDB3 28 0E
                  EX DE,HL                   ; $DDB5 EB
                  CALL GET_LINENO            ; $DDB6 CD FB DE
                  PUSH HL                    ; $DDB9 E5
                  CALL FIND_LINE             ; $DDBA CD 82 D9
                  LD H,B                     ; $DDBD 60
                  LD L,C                     ; $DDBE 69
                  POP DE                     ; $DDBF D1
                  JP NC,L_DF99               ; $DDC0 D2 99 DF
L_DDC3:           DEC HL                     ; $DDC3 2B <- $DDB3
L_DDC4:           LD ($03BD),HL              ; $DDC4 22 BD 03 <- $E232
                  EX DE,HL                   ; $DDC7 EB
                  RET                        ; $DDC8 C9
KEY_CHECK_EXEC:   LD A,(SLOW_FLAG)           ; $DDC9 3A 60 03 <- $DC87
                  OR A                       ; $DDCC B7
                  JR Z,L_DDD7                ; $DDCD 28 08
                  PUSH BC                    ; $DDCF C5
                  LD BC,$80                  ; $DDD0 01 80 00
                  CALL DELAY                 ; $DDD3 CD 0E C3
                  POP BC                     ; $DDD6 C1
L_DDD7:           CALL API_KEY_POLL          ; $DDD7 CD 09 C0 <- $DDCD
                  OR A                       ; $DDDA B7
                  NOP                        ; $DDDB 00 [MC-1000A]
BREAK_CHECK:      JP key_check               ; $DDDC C3 63 F5 <- $DD5E [MC-1000A]
L_DDDF:           CP $13                     ; $DDDF FE 13 <- $F5AA
                  JP NZ,L_DE0B               ; $DDE1 C2 0B DE
                  PUSH HL                    ; $DDE4 E5
                  PUSH DE                    ; $DDE5 D5
                  PUSH BC                    ; $DDE6 C5
                  LD HL,$0139                ; $DDE7 21 39 01
                  LD DE,9                    ; $DDEA 11 09 00
                  LD A,$7C                   ; $DDED 3E 7C
                  AND (HL)                   ; $DDEF A6
                  LD (HL),A                  ; $DDF0 77
                  ADD HL,DE                  ; $DDF1 19
                  LD A,$7C                   ; $DDF2 3E 7C
                  AND (HL)                   ; $DDF4 A6
                  LD (HL),A                  ; $DDF5 77
                  ADD HL,DE                  ; $DDF6 19
                  LD A,$7C                   ; $DDF7 3E 7C
                  AND (HL)                   ; $DDF9 A6
                  LD (HL),A                  ; $DDFA 77
                  CALL L_CEC7                ; $DDFB CD C7 CE
                  CALL pause_wait            ; $DDFE CD BC F5 [MC-1000A]
                  CALL VOICE_COUNTERS        ; $DE01 CD 5F DE
                  INC A                      ; $DE04 3C
                  LD ($01),A                 ; $DE05 32 01 00
                  POP BC                     ; $DE08 C1
                  POP DE                     ; $DE09 D1
                  POP HL                     ; $DE0A E1
L_DE0B:           CP 3                       ; $DE0B FE 03 <- $DDE1

; =====================================================================
; $DE0D  COMANDOS: STOP/END/CONT, LOAD*/SAVE*, inteiros, CLEAR [CLEAR2 via $DF1F], RUN/GOSUB/GOTO/RETURN/DATA/REM/LET
; =====================================================================
CMD_STOP:         JR Z,CMD_END               ; $DE0D 28 11
                  CP $20                     ; $DE0F FE 20
                  RET NZ                     ; $DE11 C0
                  LD A,(SLOW_FLAG)           ; $DE12 3A 60 03
                  OR A                       ; $DE15 B7
                  RET NZ                     ; $DE16 C0
                  PUSH BC                    ; $DE17 C5
                  LD BC,$80                  ; $DE18 01 80 00
                  CALL DELAY                 ; $DE1B CD 0E C3
                  POP BC                     ; $DE1E C1
                  RET                        ; $DE1F C9
CMD_END:          OR $C0                     ; $DE20 F6 C0 <- $DE0D
                  LD (TEXT_PTR),HL           ; $DE22 22 AF 03
                  LD HL,$FFF6                ; $DE25 21 F6 FF
                  POP BC                     ; $DE28 C1
END_PAUSE:        LD HL,(CUR_LINE)           ; $DE29 2A 47 03 <- $DD71
                  PUSH AF                    ; $DE2C F5
                  LD A,L                     ; $DE2D 7D
                  AND H                      ; $DE2E A4
                  INC A                      ; $DE2F 3C
                  JR Z,L_DE3B                ; $DE30 28 09
                  LD ($03B3),HL              ; $DE32 22 B3 03
                  LD HL,(TEXT_PTR)           ; $DE35 2A AF 03
                  LD ($03B5),HL              ; $DE38 22 B5 03
L_DE3B:           XOR A                      ; $DE3B AF <- $DE30
                  LD ($0344),A               ; $DE3C 32 44 03
                  DEC A                      ; $DE3F 3D
                  LD ($0171),A               ; $DE40 32 71 01
                  LD ($0177),A               ; $DE43 32 77 01
                  LD ($017D),A               ; $DE46 32 7D 01
                  LD BC,6                    ; $DE49 01 06 00
                  CALL DELAY                 ; $DE4C CD 0E C3
                  CALL L_CEC7                ; $DE4F CD C7 CE
                  CALL PRINT_CRLF_A          ; $DE52 CD BB E0
                  POP AF                     ; $DE55 F1
                  LD HL,$D7EF                ; $DE56 21 EF D7
                  JP NZ,L_D876               ; $DE59 C2 76 D8
                  JP MAIN_LOOP               ; $DE5C C3 8D D8
VOICE_COUNTERS:   LD HL,$0139                ; $DE5F 21 39 01 <- $DE01,$DE6E
                  LD DE,9                    ; $DE62 11 09 00
                  INC (HL)                   ; $DE65 34
                  ADD HL,DE                  ; $DE66 19
                  INC (HL)                   ; $DE67 34
                  ADD HL,DE                  ; $DE68 19
                  INC (HL)                   ; $DE69 34
                  CALL AY_SILENCE            ; $DE6A CD BA CE
                  RET                        ; $DE6D C9
CMD_CONT:         CALL VOICE_COUNTERS        ; $DE6E CD 5F DE
                  INC A                      ; $DE71 3C
                  LD ($01),A                 ; $DE72 32 01 00
                  LD HL,($03B5)              ; $DE75 2A B5 03
                  LD A,H                     ; $DE78 7C
                  OR L                       ; $DE79 B5
                  LD E,$20                   ; $DE7A 1E 20
                  JP Z,ERROR_HANDLER         ; $DE7C CA 56 D8
                  EX DE,HL                   ; $DE7F EB
                  LD HL,($03B3)              ; $DE80 2A B3 03
                  LD (CUR_LINE),HL           ; $DE83 22 47 03
                  EX DE,HL                   ; $DE86 EB
                  RET                        ; $DE87 C9
LOAD_STAR:        LD B,$FF                   ; $DE88 06 FF <- $EA22
SAVE_STAR:        CALL CHRGET                ; $DE8A CD A0 DD <- $E9B1
                  LD A,B                     ; $DE8D 78
                  LD (TEXT_PTR),A            ; $DE8E 32 AF 03
                  LD A,1                     ; $DE91 3E 01
                  LD ($03AC),A               ; $DE93 32 AC 03
                  PUSH HL                    ; $DE96 E5
                  CALL PARSE_FILENAME        ; $DE97 CD E2 E9
                  POP HL                     ; $DE9A E1
                  CALL FIND_VAR              ; $DE9B CD 84 E4
                  PUSH HL                    ; $DE9E E5
                  LD ($03AC),A               ; $DE9F 32 AC 03
                  LD H,B                     ; $DEA2 60
                  LD L,C                     ; $DEA3 69
                  DEC BC                     ; $DEA4 0B
                  DEC BC                     ; $DEA5 0B
                  DEC BC                     ; $DEA6 0B
                  DEC BC                     ; $DEA7 0B
                  LD A,(TEXT_PTR)            ; $DEA8 3A AF 03
                  OR A                       ; $DEAB B7
                  PUSH AF                    ; $DEAC F5
                  EX DE,HL                   ; $DEAD EB
                  ADD HL,DE                  ; $DEAE 19
                  EX DE,HL                   ; $DEAF EB
                  LD C,(HL)                  ; $DEB0 4E
                  LD B,0                     ; $DEB1 06 00
                  ADD HL,BC                  ; $DEB3 09
                  ADD HL,BC                  ; $DEB4 09
                  INC HL                     ; $DEB5 23
                  CALL CHECK_NUMERIC         ; $DEB6 CD BF E2
                  POP AF                     ; $DEB9 F1
                  PUSH AF                    ; $DEBA F5
                  LD (CAS_START),HL          ; $DEBB 22 FB 00
                  EX DE,HL                   ; $DEBE EB
                  LD (CAS_END),HL            ; $DEBF 22 FD 00
                  LD BC,$DED9                ; $DEC2 01 D9 DE
                  PUSH BC                    ; $DEC5 C5
                  LD B,6                     ; $DEC6 06 06
                  JP P,CAS_SAVE              ; $DEC8 F2 B7 C4
L_DECB:           POP BC                     ; $DECB C1 <- $DED2,$DED7
                  CALL CAS_LOAD_NAME         ; $DECC CD 62 C1
                  CALL CMP_FILENAME          ; $DECF CD 6D EA
                  JR NZ,L_DECB               ; $DED2 20 F7
                  CALL CAS_LOAD_DATA         ; $DED4 CD 88 C1
                  JR NZ,L_DECB               ; $DED7 20 F2
                  POP AF                     ; $DED9 F1
                  POP HL                     ; $DEDA E1
                  RET                        ; $DEDB C9
IS_LETTER:        LD A,(HL)                  ; $DEDC 7E <- $E353,$E489,$E499,$E4A4
                  CP $41                     ; $DEDD FE 41
                  RET C                      ; $DEDF D8
                  CP $5B                     ; $DEE0 FE 5B
                  CCF                        ; $DEE2 3F
                  RET                        ; $DEE3 C9
GET_INT:          CALL CHRGET                ; $DEE4 CD A0 DD <- $E530
GET_INT_DE:       CALL EVAL_NUMERIC          ; $DEE7 CD BC E2 <- $DF22,$DF35,$FCB5,$FCC8
L_DEEA:           CALL FAC_SIGN_TEST         ; $DEEA CD D3 EC <- $E99C,$F76C
                  JP M,ERR_FC                ; $DEED FA F6 DE
FAC_TO_INT:       LD A,(FAC_EXP)             ; $DEF0 3A C2 03 <- $E3DF,$E3EB,$E467,$EDD7,$EDE1
                  JP FAC_TO_INT16            ; $DEF3 C3 7A ED
ERR_FC:           LD E,8                     ; $DEF6 1E 08 <- $CF8E,$CF93,$CFA2,$CFA7,$D38E,$D394 +21
                  JP ERROR_HANDLER           ; $DEF8 C3 56 D8
GET_LINENO:       DEC HL                     ; $DEFB 2B <- $D079,$D092,$D315,$D32C,$D90A,$DC4F +3
L_DEFC:           LD DE,0                    ; $DEFC 11 00 00 <- $E042
L_DEFF:           CALL CHRGET                ; $DEFF CD A0 DD <- $DF1D
                  RET NC                     ; $DF02 D0
                  PUSH HL                    ; $DF03 E5
                  PUSH AF                    ; $DF04 F5
                  LD HL,$1999                ; $DF05 21 99 19
                  CALL CMP_HL_DE             ; $DF08 CD 0B DC
                  JP C,ERR_SN                ; $DF0B DA 48 D8
                  LD H,D                     ; $DF0E 62
                  LD L,E                     ; $DF0F 6B
                  ADD HL,DE                  ; $DF10 19
                  ADD HL,HL                  ; $DF11 29
                  ADD HL,DE                  ; $DF12 19
                  ADD HL,HL                  ; $DF13 29
                  POP AF                     ; $DF14 F1
                  SUB $30                    ; $DF15 D6 30
                  LD E,A                     ; $DF17 5F
                  LD D,0                     ; $DF18 16 00
                  ADD HL,DE                  ; $DF1A 19
                  EX DE,HL                   ; $DF1B EB
                  POP HL                     ; $DF1C E1
                  JR L_DEFF                  ; $DF1D 18 E0
CMD_CLEAR:        JP clear2_check            ; $DF1F C3 AF F8 [MC-1000A]
CLEAR_ARGS:       CALL GET_INT_DE            ; $DF22 CD E7 DE <- $F8E6
                  DEC HL                     ; $DF25 2B
                  CALL CHRGET                ; $DF26 CD A0 DD
                  PUSH HL                    ; $DF29 E5
                  LD HL,(MEMSIZ)             ; $DF2A 2A 92 03
                  JR Z,CLEAR_APPLY           ; $DF2D 28 12
                  POP HL                     ; $DF2F E1
                  CALL SYNCHK                ; $DF30 CD 11 DC
                  defb $2C                    ; $DF33 byte inline ',' (consumido pelo CALL anterior)
                  PUSH DE                    ; $DF34 D5
                  CALL GET_INT_DE            ; $DF35 CD E7 DE
                  DEC HL                     ; $DF38 2B
                  CALL CHRGET                ; $DF39 CD A0 DD
                  JP NZ,ERR_SN               ; $DF3C C2 48 D8
                  EX (SP),HL                 ; $DF3F E3
                  EX DE,HL                   ; $DF40 EB
CLEAR_APPLY:      LD A,L                     ; $DF41 7D <- $DF2D,$FCDC
                  SUB E                      ; $DF42 93
                  LD E,A                     ; $DF43 5F
                  LD A,H                     ; $DF44 7C
                  SBC A,D                    ; $DF45 9A
                  LD D,A                     ; $DF46 57
                  JP C,ERR_ENTRIES           ; $DF47 DA 3E D8
                  PUSH HL                    ; $DF4A E5
                  LD HL,(VARTAB)             ; $DF4B 2A B7 03
                  LD BC,$28                  ; $DF4E 01 28 00
                  ADD HL,BC                  ; $DF51 09
                  CALL CMP_HL_DE             ; $DF52 CD 0B DC
                  JP NC,ERR_ENTRIES          ; $DF55 D2 3E D8
                  EX DE,HL                   ; $DF58 EB
                  LD (STACK_TOP),HL          ; $DF59 22 45 03
                  POP HL                     ; $DF5C E1
                  LD (MEMSIZ),HL             ; $DF5D 22 92 03
                  POP HL                     ; $DF60 E1
                  JP CLEAR_NOARGS            ; $DF61 C3 B1 D9
CMD_RUN:          JP Z,CLEAR_VARS            ; $DF64 CA AD D9
                  CALL CLEAR_NOARGS          ; $DF67 CD B1 D9
                  LD BC,$DD4E                ; $DF6A 01 4E DD
                  JR L_DF7F                  ; $DF6D 18 10
CMD_GOSUB:        LD C,3                     ; $DF6F 0E 03
                  CALL STACK_CHECK           ; $DF71 CD 27 D8
                  POP BC                     ; $DF74 C1
                  PUSH HL                    ; $DF75 E5
                  PUSH HL                    ; $DF76 E5
                  LD HL,(CUR_LINE)           ; $DF77 2A 47 03
                  EX (SP),HL                 ; $DF7A E3
                  LD A,$8D                   ; $DF7B 3E 8D
                  PUSH AF                    ; $DF7D F5
                  INC SP                     ; $DF7E 33
L_DF7F:           PUSH BC                    ; $DF7F C5 <- $DF6D
CMD_GOTO:         CALL GET_LINENO            ; $DF80 CD FB DE <- $E063
                  CALL CMD_REM               ; $DF83 CD C4 DF
                  PUSH HL                    ; $DF86 E5
                  LD HL,(CUR_LINE)           ; $DF87 2A 47 03
                  CALL CMP_HL_DE             ; $DF8A CD 0B DC
                  POP HL                     ; $DF8D E1
                  INC HL                     ; $DF8E 23
                  CALL C,L_D985              ; $DF8F DC 85 D9
                  CALL NC,FIND_LINE          ; $DF92 D4 82 D9
                  LD H,B                     ; $DF95 60
                  LD L,C                     ; $DF96 69
                  DEC HL                     ; $DF97 2B
                  RET C                      ; $DF98 D8
L_DF99:           LD E,14                    ; $DF99 1E 0E <- $D929,$DDC0
                  JP ERROR_HANDLER           ; $DF9B C3 56 D8
CMD_RETURN:       RET NZ                     ; $DF9E C0
                  LD D,$FF                   ; $DF9F 16 FF
                  CALL FIND_FRAME            ; $DFA1 CD F5 D7
                  LD SP,HL                   ; $DFA4 F9
                  CP $8D                     ; $DFA5 FE 8D
                  LD E,4                     ; $DFA7 1E 04
                  JP NZ,ERROR_HANDLER        ; $DFA9 C2 56 D8
                  POP HL                     ; $DFAC E1
                  LD (CUR_LINE),HL           ; $DFAD 22 47 03
                  INC HL                     ; $DFB0 23
                  LD A,H                     ; $DFB1 7C
                  OR L                       ; $DFB2 B5
                  JR NZ,L_DFBC               ; $DFB3 20 07
                  LD A,($03AD)               ; $DFB5 3A AD 03
                  OR A                       ; $DFB8 B7
                  JP NZ,L_D88C               ; $DFB9 C2 8C D8
L_DFBC:           LD HL,$DD4E                ; $DFBC 21 4E DD <- $DFB3
                  EX (SP),HL                 ; $DFBF E3
                  LD A,$E1                   ; $DFC0 3E E1
CMD_DATA:         LD BC,$0E3A                ; $DFC2 01 3A 0E <- $DD0D,$E250
                  NOP                        ; $DFC5 00
                  LD B,0                     ; $DFC6 06 00
L_DFC8:           LD A,C                     ; $DFC8 79 <- $DFD3
                  LD C,B                     ; $DFC9 48
                  LD B,A                     ; $DFCA 47
L_DFCB:           LD A,(HL)                  ; $DFCB 7E <- $DFD5
                  OR A                       ; $DFCC B7
                  RET Z                      ; $DFCD C8
                  CP B                       ; $DFCE B8
                  RET Z                      ; $DFCF C8
                  INC HL                     ; $DFD0 23
                  CP $22                     ; $DFD1 FE 22
                  JR Z,L_DFC8                ; $DFD3 28 F3
                  JR L_DFCB                  ; $DFD5 18 F4
CMD_LET:          CALL circle_check          ; $DFD7 CD D1 F6 <- $DCFA,$DD8A [MC-1000A]
                  CALL SYNCHK                ; $DFDA CD 11 DC
                  defb $C6                    ; $DFDD byte inline (consumido pelo CALL anterior)
                  PUSH DE                    ; $DFDE D5
                  LD A,(STRING_FLAG)         ; $DFDF 3A 90 03
                  PUSH AF                    ; $DFE2 F5
                  CALL FRMEVL                ; $DFE3 CD D0 E2
                  POP AF                     ; $DFE6 F1
                  EX (SP),HL                 ; $DFE7 E3
                  LD (TEXT_PTR),HL           ; $DFE8 22 AF 03
                  RRA                        ; $DFEB 1F
                  CALL L_E2C1                ; $DFEC CD C1 E2
                  JP Z,L_E027                ; $DFEF CA 27 E0
L_DFF2:           PUSH HL                    ; $DFF2 E5 <- $E20B
                  LD HL,(FAC)                ; $DFF3 2A BF 03
                  PUSH HL                    ; $DFF6 E5
                  INC HL                     ; $DFF7 23
                  INC HL                     ; $DFF8 23
                  LD E,(HL)                  ; $DFF9 5E
                  INC HL                     ; $DFFA 23
                  LD D,(HL)                  ; $DFFB 56
                  LD HL,(TXTTAB)             ; $DFFC 2A 49 03
                  CALL CMP_HL_DE             ; $DFFF CD 0B DC
                  JR NC,$+20                 ; $E002 30 12 -> L_E016 ($E016, entrada sobreposta)
                  LD HL,(STACK_TOP)          ; $E004 2A 45 03
                  CALL CMP_HL_DE             ; $E007 CD 0B DC
                  POP DE                     ; $E00A D1
                  JR NC,L_E01E               ; $E00B 30 11
                  LD HL,(VARTAB)             ; $E00D 2A B7 03
                  CALL CMP_HL_DE             ; $E010 CD 0B DC
                  JR NC,L_E01E               ; $E013 30 09
                  LD A,$D1                   ; $E015 3E D1
                  CALL L_E88C                ; $E017 CD 8C E8
                  EX DE,HL                   ; $E01A EB
                  CALL STR_DESC_A            ; $E01B CD D1 E6
L_E01E:           CALL L_E88C                ; $E01E CD 8C E8 <- $E00B,$E013
                  POP HL                     ; $E021 E1
                  CALL L_ED2E                ; $E022 CD 2E ED
                  POP HL                     ; $E025 E1
                  RET                        ; $E026 C9
L_E027:           PUSH HL                    ; $E027 E5 <- $DFEF
                  CALL FAC_STORE_VAR         ; $E028 CD 2B ED
                  POP DE                     ; $E02B D1
                  POP HL                     ; $E02C E1
                  RET                        ; $E02D C9

; =====================================================================
; $E02E  COMANDOS: ON/IF/PRINT/TAB/SPC/VTAB, INPUT/READ, NEXT, expressoes, primario, funcoes, AND/OR, relacionais, NOT
; =====================================================================
CMD_ON:           CALL GET_BYTE              ; $E02E CD 99 E9
                  LD A,(HL)                  ; $E031 7E
                  LD B,A                     ; $E032 47
                  CP $8D                     ; $E033 FE 8D
                  JR Z,L_E03C                ; $E035 28 05
                  CALL SYNCHK                ; $E037 CD 11 DC
                  defb $89                    ; $E03A byte inline (consumido pelo CALL anterior)
                  DEC HL                     ; $E03B 2B
L_E03C:           LD C,E                     ; $E03C 4B <- $E035
L_E03D:           DEC C                      ; $E03D 0D <- $E048
                  LD A,B                     ; $E03E 78
                  JP Z,L_DD85                ; $E03F CA 85 DD
                  CALL L_DEFC                ; $E042 CD FC DE
                  CP $2C                     ; $E045 FE 2C
                  RET NZ                     ; $E047 C0
                  JR L_E03D                  ; $E048 18 F3
CMD_IF:           CALL FRMEVL                ; $E04A CD D0 E2
                  LD A,(HL)                  ; $E04D 7E
                  CP $89                     ; $E04E FE 89
                  JR Z,L_E057                ; $E050 28 05
                  CALL SYNCHK                ; $E052 CD 11 DC
                  defb $BA                    ; $E055 byte inline (consumido pelo CALL anterior)
                  DEC HL                     ; $E056 2B
L_E057:           CALL VEC_12                ; $E057 CD 94 00 <- $E050 [MC-1000A]
                  CALL FAC_SIGN_TEST         ; $E05A CD D3 EC
                  JP Z,CMD_REM               ; $E05D CA C4 DF
                  CALL CHRGET                ; $E060 CD A0 DD
                  JP C,CMD_GOTO              ; $E063 DA 80 DF
                  JP L_DD84                  ; $E066 C3 84 DD
L_E069:           DEC HL                     ; $E069 2B <- $E0B8
                  CALL CHRGET                ; $E06A CD A0 DD
CMD_PRINT:        JP Z,PRINT_CRLF            ; $E06D CA C7 E0
L_E070:           RET Z                      ; $E070 C8 <- $E124
                  CP $B6                     ; $E071 FE B6
                  JP Z,L_E0F5                ; $E073 CA F5 E0
                  CP $B9                     ; $E076 FE B9
                  JP Z,L_E0F5                ; $E078 CA F5 E0
                  CP $BD                     ; $E07B FE BD
                  JP Z,L_E0F5                ; $E07D CA F5 E0
                  PUSH HL                    ; $E080 E5
                  CP $2C                     ; $E081 FE 2C
                  JP Z,L_E0E1                ; $E083 CA E1 E0
                  CP $3B                     ; $E086 FE 3B
                  JP Z,L_E120                ; $E088 CA 20 E1
                  CALL FRMEVL                ; $E08B CD D0 E2
                  POP BC                     ; $E08E C1
                  PUSH HL                    ; $E08F E5
                  LD A,(STRING_FLAG)         ; $E090 3A 90 03
                  OR A                       ; $E093 B7
                  JR NZ,L_E0B4               ; $E094 20 1E
                  CALL VEC_22                ; $E096 CD B2 00 [MC-1000A]
                  CALL STR_LITERAL           ; $E099 CD F5 E6
                  LD HL,(FAC)                ; $E09C 2A BF 03
                  LD A,(WIDTH_CUR)           ; $E09F 3A 42 03
                  LD B,A                     ; $E0A2 47
                  LD A,(PRINT_COL)           ; $E0A3 3A 8E 03
                  ADD A,(HL)                 ; $E0A6 86
                  CP B                       ; $E0A7 B8
                  CALL NC,PRINT_CRLF         ; $E0A8 D4 C7 E0
                  CALL PRINT_STR_DESC        ; $E0AB CD 37 E7
                  LD A,$20                   ; $E0AE 3E 20
                  CALL CHAR_OUT              ; $E0B0 CD 1C DC
                  XOR A                      ; $E0B3 AF
L_E0B4:           CALL NZ,PRINT_STR_DESC     ; $E0B4 C4 37 E7 <- $E094
                  POP HL                     ; $E0B7 E1
                  JP L_E069                  ; $E0B8 C3 69 E0
PRINT_CRLF_A:     LD A,(PRINT_COL)           ; $E0BB 3A 8E 03 <- $D85C,$D894,$D89B,$DE52
                  OR A                       ; $E0BE B7
                  RET Z                      ; $E0BF C8
                  JR PRINT_CRLF              ; $E0C0 18 05
L_E0C2:           LD (HL),0                  ; $E0C2 36 00 <- $DAED
L_E0C4:           LD HL,$01FF                ; $E0C4 21 FF 01 <- $D168
PRINT_CRLF:       LD A,13                    ; $E0C7 3E 0D <- $CEE6,$DA9B,$DAC6,$DC3C,$DC8B,$E06D +5
                  CALL CHAR_OUT              ; $E0C9 CD 1C DC
                  LD A,10                    ; $E0CC 3E 0A
                  CALL CHAR_OUT              ; $E0CE CD 1C DC
L_E0D1:           LD A,($0341)               ; $E0D1 3A 41 03 <- $E746
L_E0D4:           DEC A                      ; $E0D4 3D <- $E0DF
                  LD (PRINT_COL),A           ; $E0D5 32 8E 03
                  RET Z                      ; $E0D8 C8
                  PUSH AF                    ; $E0D9 F5
                  XOR A                      ; $E0DA AF
                  CALL CHAR_OUT              ; $E0DB CD 1C DC
                  POP AF                     ; $E0DE F1
                  JR L_E0D4                  ; $E0DF 18 F3
L_E0E1:           LD A,($0343)               ; $E0E1 3A 43 03 <- $E083
                  LD B,A                     ; $E0E4 47
                  LD A,(PRINT_COL)           ; $E0E5 3A 8E 03
                  CP B                       ; $E0E8 B8
                  CALL NC,PRINT_CRLF         ; $E0E9 D4 C7 E0
                  JR NC,L_E120               ; $E0EC 30 32
L_E0EE:           SUB 15                     ; $E0EE D6 0F <- $E0F0
                  JR NC,L_E0EE               ; $E0F0 30 FC
                  CPL                        ; $E0F2 2F
                  JR L_E116                  ; $E0F3 18 21
L_E0F5:           PUSH AF                    ; $E0F5 F5 <- $E073,$E078,$E07D
                  CALL L_E996                ; $E0F6 CD 96 E9
                  CALL SYNCHK                ; $E0F9 CD 11 DC
                  defb $29                    ; $E0FC byte inline ')' (consumido pelo CALL anterior)
                  DEC HL                     ; $E0FD 2B
                  POP AF                     ; $E0FE F1
                  SUB $B9                    ; $E0FF D6 B9
                  PUSH HL                    ; $E101 E5
                  JR Z,L_E112                ; $E102 28 0E
                  CP 4                       ; $E104 FE 04
                  JP Z,FN_VTAB               ; $E106 CA 3A E1
                  LD A,E                     ; $E109 7B
                  CP 1                       ; $E10A FE 01
                  JP C,ERR_FC                ; $E10C DA F6 DE
                  LD A,(PRINT_COL)           ; $E10F 3A 8E 03
L_E112:           CPL                        ; $E112 2F <- $E102
                  ADD A,E                    ; $E113 83
                  JR NC,L_E120               ; $E114 30 0A
L_E116:           INC A                      ; $E116 3C <- $E0F3
                  LD B,A                     ; $E117 47
                  LD A,$20                   ; $E118 3E 20
L_E11A:           CALL CHAR_OUT              ; $E11A CD 1C DC <- $E11E
                  DEC B                      ; $E11D 05
                  JR NZ,L_E11A               ; $E11E 20 FA
L_E120:           POP HL                     ; $E120 E1 <- $E088,$E0EC,$E114,$E15F
                  CALL CHRGET                ; $E121 CD A0 DD
                  JP L_E070                  ; $E124 C3 70 E0
VTAB_CHECK:       LD A,($0F)                 ; $E127 3A 0F 00 <- $E13B
                  OR A                       ; $E12A B7
                  LD A,B                     ; $E12B 78
                  JP NZ,L_E135               ; $E12C C2 35 E1
                  CP $10                     ; $E12F FE 10
L_E131:           JP NC,ERR_FC               ; $E131 D2 F6 DE <- $E137
                  RET                        ; $E134 C9
L_E135:           CP $18                     ; $E135 FE 18 <- $E12C
                  JP L_E131                  ; $E137 C3 31 E1
FN_VTAB:          LD B,E                     ; $E13A 43 <- $E106
                  CALL VTAB_CHECK            ; $E13B CD 27 E1
                  CALL CURSOR_HIDE           ; $E13E CD 5B CB
                  LD HL,(SNAM)               ; $E141 2A 63 01 [MC-1000A]
                  LD DE,(DLNG)               ; $E144 ED 5B 13 01 [MC-1000A]
                  INC B                      ; $E148 04 [MC-1000A]
                  JR L_E14C                  ; $E149 18 01 [MC-1000A]
L_E14B:           ADD HL,DE                  ; $E14B 19 <- $E14C [MC-1000A]
L_E14C:           DJNZ L_E14B                ; $E14C 10 FD <- $E149 [MC-1000A]
                  NOP                        ; $E14E 00 [MC-1000A]
                  LD (LINE_START),HL         ; $E14F 22 59 01
                  LD A,(LCNT)                ; $E152 3A 5D 01
                  LD C,A                     ; $E155 4F
                  LD B,0                     ; $E156 06 00
                  ADD HL,BC                  ; $E158 09
                  LD (CURSOR_POS),HL         ; $E159 22 5B 01
                  CALL CURSOR_SHOW           ; $E15C CD 55 CB
                  JP L_E120                  ; $E15F C3 20 E1
; --- dados $E162-$E174: string "?REENTRE DADOS" ---
STR_REENTER:
        defb "?REENTRE DADOS  "        ; $E162
        defb $0D               ; $E172
        defb $0A               ; $E173
        defb $00               ; $E174
INPUT_ERR:        LD A,($03AE)               ; $E175 3A AE 03 <- $E221
                  OR A                       ; $E178 B7
                  JP NZ,L_D842               ; $E179 C2 42 D8
                  POP BC                     ; $E17C C1
                  LD HL,$E162                ; $E17D 21 62 E1
                  JP L_E184                  ; $E180 C3 84 E1 [MC-1000A]
        defb $2C                              ; $E183 , (nao alcancado: sobra/codigo morto/dado)
L_E184:           CALL PRINT_STR_ROM         ; $E184 CD 34 E7 <- $E180
                  JP L_D9DD                  ; $E187 C3 DD D9
CMD_INPUT:        CALL DIRECT_ONLY           ; $E18A CD A2 E6
                  LD A,(HL)                  ; $E18D 7E
                  CP $22                     ; $E18E FE 22
                  LD A,0                     ; $E190 3E 00
                  LD ($0344),A               ; $E192 32 44 03
                  JR NZ,$+14                 ; $E195 20 0C -> L_E1A3 ($E1A3, entrada sobreposta)
                  CALL L_E6F6                ; $E197 CD F6 E6
                  CALL SYNCHK                ; $E19A CD 11 DC
                  defb $3B                    ; $E19D byte inline ';' (consumido pelo CALL anterior)
                  PUSH HL                    ; $E19E E5
                  CALL PRINT_STR_DESC        ; $E19F CD 37 E7
                  LD A,$E5                   ; $E1A2 3E E5
                  CALL PROMPT_Q              ; $E1A4 CD E1 D9
                  POP BC                     ; $E1A7 C1
                  JP C,L_DE26                ; $E1A8 DA 26 DE
                  INC HL                     ; $E1AB 23
                  LD A,(HL)                  ; $E1AC 7E
                  OR A                       ; $E1AD B7
                  DEC HL                     ; $E1AE 2B
                  PUSH BC                    ; $E1AF C5
                  JP Z,L_DFC1                ; $E1B0 CA C1 DF
                  LD (HL),$2C                ; $E1B3 36 2C
                  JR $+7                     ; $E1B5 18 05 -> L_E1BC ($E1BC, entrada sobreposta)
CMD_READ:         PUSH HL                    ; $E1B7 E5
                  LD HL,($03BD)              ; $E1B8 2A BD 03
                  OR $AF                     ; $E1BB F6 AF
                  LD ($03AE),A               ; $E1BD 32 AE 03
                  EX (SP),HL                 ; $E1C0 E3
L_E1C1:           JR L_E1C7                  ; $E1C1 18 04 <- $EC63
L_E1C3:           CALL SYNCHK                ; $E1C3 CD 11 DC <- $E229
                  defb $2C                    ; $E1C6 byte inline ',' (consumido pelo CALL anterior)
L_E1C7:           CALL FIND_VAR              ; $E1C7 CD 84 E4 <- $E1C1
                  EX (SP),HL                 ; $E1CA E3
                  PUSH DE                    ; $E1CB D5
                  LD A,(HL)                  ; $E1CC 7E
                  CP $2C                     ; $E1CD FE 2C
                  JR Z,L_E1EE                ; $E1CF 28 1D
                  LD A,($03AE)               ; $E1D1 3A AE 03
                  OR A                       ; $E1D4 B7
                  JP NZ,FIND_DATA            ; $E1D5 C2 50 E2
                  LD A,$3F                   ; $E1D8 3E 3F
                  CALL CHAR_OUT              ; $E1DA CD 1C DC
                  CALL PROMPT_Q              ; $E1DD CD E1 D9
                  POP DE                     ; $E1E0 D1
                  POP BC                     ; $E1E1 C1
                  JP C,L_DE26                ; $E1E2 DA 26 DE
                  INC HL                     ; $E1E5 23
                  LD A,(HL)                  ; $E1E6 7E
                  OR A                       ; $E1E7 B7
                  DEC HL                     ; $E1E8 2B
                  PUSH BC                    ; $E1E9 C5
                  JP Z,L_DFC1                ; $E1EA CA C1 DF
                  PUSH DE                    ; $E1ED D5
L_E1EE:           LD A,(STRING_FLAG)         ; $E1EE 3A 90 03 <- $E1CF,$E26F
                  OR A                       ; $E1F1 B7
                  JR Z,L_E20E                ; $E1F2 28 1A
                  CALL CHRGET                ; $E1F4 CD A0 DD
                  LD D,A                     ; $E1F7 57
                  LD B,A                     ; $E1F8 47
                  CP $22                     ; $E1F9 FE 22
                  JR Z,L_E202                ; $E1FB 28 05
                  LD D,$3A                   ; $E1FD 16 3A
                  LD B,$2C                   ; $E1FF 06 2C
                  DEC HL                     ; $E201 2B
L_E202:           CALL L_E6F9                ; $E202 CD F9 E6 <- $E1FB
                  EX DE,HL                   ; $E205 EB
                  LD HL,$E219                ; $E206 21 19 E2
                  EX (SP),HL                 ; $E209 E3
                  PUSH DE                    ; $E20A D5
                  JP L_DFF2                  ; $E20B C3 F2 DF
L_E20E:           CALL CHRGET                ; $E20E CD A0 DD <- $E1F2
                  CALL VEC_23                ; $E211 CD B5 00 [MC-1000A]
                  EX (SP),HL                 ; $E214 E3
                  CALL VEC_3                 ; $E215 CD 79 00 [MC-1000A]
                  POP HL                     ; $E218 E1
                  DEC HL                     ; $E219 2B
                  CALL CHRGET                ; $E21A CD A0 DD
                  JR Z,L_E224                ; $E21D 28 05
                  CP $2C                     ; $E21F FE 2C
                  JP NZ,INPUT_ERR            ; $E221 C2 75 E1
L_E224:           EX (SP),HL                 ; $E224 E3 <- $E21D
                  DEC HL                     ; $E225 2B
                  CALL CHRGET                ; $E226 CD A0 DD
                  JP NZ,L_E1C3               ; $E229 C2 C3 E1
                  POP DE                     ; $E22C D1
                  LD A,($03AE)               ; $E22D 3A AE 03
                  OR A                       ; $E230 B7
                  EX DE,HL                   ; $E231 EB
                  JP NZ,L_DDC4               ; $E232 C2 C4 DD
                  PUSH DE                    ; $E235 D5
                  OR (HL)                    ; $E236 B6
                  LD HL,$E23F                ; $E237 21 3F E2
                  CALL NZ,PRINT_STR_ROM      ; $E23A C4 34 E7
                  POP HL                     ; $E23D E1
                  RET                        ; $E23E C9
; --- dados $E23F-$E24F: string "?IGNOROU EXTRA" ---
STR_IGNORED:
        defb "?IGNOROU EXTRA"          ; $E23F
        defb $0D               ; $E24D
        defb $0A               ; $E24E
        defb $00               ; $E24F
FIND_DATA:        CALL CMD_DATA              ; $E250 CD C2 DF <- $E1D5,$E26D
                  OR A                       ; $E253 B7
                  JR NZ,L_E268               ; $E254 20 12
                  INC HL                     ; $E256 23
                  LD A,(HL)                  ; $E257 7E
                  INC HL                     ; $E258 23
                  OR (HL)                    ; $E259 B6
                  LD E,6                     ; $E25A 1E 06
                  JP Z,ERROR_HANDLER         ; $E25C CA 56 D8
                  INC HL                     ; $E25F 23
                  LD E,(HL)                  ; $E260 5E
                  INC HL                     ; $E261 23
                  LD D,(HL)                  ; $E262 56
                  EX DE,HL                   ; $E263 EB
                  LD ($03AA),HL              ; $E264 22 AA 03
                  EX DE,HL                   ; $E267 EB
L_E268:           CALL CHRGET                ; $E268 CD A0 DD <- $E254
                  CP $83                     ; $E26B FE 83
                  JR NZ,FIND_DATA            ; $E26D 20 E1
                  JP L_E1EE                  ; $E26F C3 EE E1
CMD_NEXT:         LD DE,0                    ; $E272 11 00 00
L_E275:           CALL NZ,FIND_VAR           ; $E275 C4 84 E4 <- $E2B9
                  LD (TEXT_PTR),HL           ; $E278 22 AF 03
                  CALL FIND_FRAME            ; $E27B CD F5 D7
                  JP NZ,L_D84E               ; $E27E C2 4E D8
                  LD SP,HL                   ; $E281 F9
                  PUSH DE                    ; $E282 D5
                  LD A,(HL)                  ; $E283 7E
                  INC HL                     ; $E284 23
                  PUSH AF                    ; $E285 F5
                  PUSH DE                    ; $E286 D5
                  CALL VEC_25                ; $E287 CD BB 00 [MC-1000A]
                  EX (SP),HL                 ; $E28A E3
                  PUSH HL                    ; $E28B E5
                  CALL VEC_26                ; $E28C CD BE 00 [MC-1000A]
                  POP HL                     ; $E28F E1
                  CALL VEC_3                 ; $E290 CD 79 00 [MC-1000A]
                  POP HL                     ; $E293 E1
                  CALL FAC_STORE_HL          ; $E294 CD 22 ED
                  PUSH HL                    ; $E297 E5
                  CALL FAC_CMP               ; $E298 CD 4D ED
                  POP HL                     ; $E29B E1
                  POP BC                     ; $E29C C1
                  SUB B                      ; $E29D 90
                  CALL FAC_STORE_HL          ; $E29E CD 22 ED
                  JR Z,L_E2AC                ; $E2A1 28 09
                  EX DE,HL                   ; $E2A3 EB
                  LD (CUR_LINE),HL           ; $E2A4 22 47 03
                  LD L,C                     ; $E2A7 69
                  LD H,B                     ; $E2A8 60
                  JP L_DD4A                  ; $E2A9 C3 4A DD
L_E2AC:           LD SP,HL                   ; $E2AC F9 <- $E2A1
                  LD HL,(TEXT_PTR)           ; $E2AD 2A AF 03
                  LD A,(HL)                  ; $E2B0 7E
                  CP $2C                     ; $E2B1 FE 2C
                  JP NZ,EXEC_LOOP            ; $E2B3 C2 4E DD
                  CALL CHRGET                ; $E2B6 CD A0 DD
                  CALL L_E275                ; $E2B9 CD 75 E2
EVAL_NUMERIC:     CALL VEC_10                ; $E2BC CD 8E 00 <- $DD1D,$DD36,$DEE7,$E690,$E999,$EDDE +1 [MC-1000A]
CHECK_NUMERIC:    OR $37                     ; $E2BF F6 37 <- $DD16,$DEB6,$E2E6,$E32A,$E38D,$E3DC +4
L_E2C1:           LD A,(STRING_FLAG)         ; $E2C1 3A 90 03 <- $DFEC,$E41A
                  ADC A,A                    ; $E2C4 8F
                  OR A                       ; $E2C5 B7
                  RET PE                     ; $E2C6 E8
                  LD E,$18                   ; $E2C7 1E 18
                  JP ERROR_HANDLER           ; $E2C9 C3 56 D8
SYNCHK_LPAREN:    CALL SYNCHK                ; $E2CC CD 11 DC <- $E379,$E3B0
                  defb $28                    ; $E2CF byte inline '(' (consumido pelo CALL anterior)
FRMEVL:           DEC HL                     ; $E2D0 2B <- $DFE3,$E04A,$E08B
                  LD D,0                     ; $E2D1 16 00
FRMEVL_PREC:      PUSH DE                    ; $E2D3 D5 <- $CF67,$E341,$E461
                  LD C,1                     ; $E2D4 0E 01
                  CALL STACK_CHECK           ; $E2D6 CD 27 D8
                  CALL PRIMARY               ; $E2D9 CD 44 E3
                  LD ($03B1),HL              ; $E2DC 22 B1 03
L_E2DF:           LD HL,($03B1)              ; $E2DF 2A B1 03 <- $E473
                  POP BC                     ; $E2E2 C1
                  LD A,B                     ; $E2E3 78
                  CP $78                     ; $E2E4 FE 78
                  CALL NC,CHECK_NUMERIC      ; $E2E6 D4 BF E2
                  LD A,(HL)                  ; $E2E9 7E
                  LD D,0                     ; $E2EA 16 00
L_E2EC:           SUB $C5                    ; $E2EC D6 C5 <- $E303
                  JR C,L_E305                ; $E2EE 38 15
                  CP 3                       ; $E2F0 FE 03
                  JR NC,L_E305               ; $E2F2 30 11
                  CP 1                       ; $E2F4 FE 01
                  RLA                        ; $E2F6 17
                  XOR D                      ; $E2F7 AA
                  CP D                       ; $E2F8 BA
                  LD D,A                     ; $E2F9 57
                  JP C,ERR_SN                ; $E2FA DA 48 D8
                  LD ($03A8),HL              ; $E2FD 22 A8 03
                  CALL CHRGET                ; $E300 CD A0 DD
                  JR L_E2EC                  ; $E303 18 E7
L_E305:           LD A,D                     ; $E305 7A <- $E2EE,$E2F2
                  OR A                       ; $E306 B7
                  JP NZ,RELATIONAL           ; $E307 C2 00 E4
                  LD A,(HL)                  ; $E30A 7E
                  LD ($03A8),HL              ; $E30B 22 A8 03
                  SUB $BE                    ; $E30E D6 BE
                  RET C                      ; $E310 D8
                  CP 7                       ; $E311 FE 07
                  RET NC                     ; $E313 D0
                  LD E,A                     ; $E314 5F
                  LD A,(STRING_FLAG)         ; $E315 3A 90 03
                  DEC A                      ; $E318 3D
                  OR E                       ; $E319 B3
                  LD A,E                     ; $E31A 7B
                  JP Z,STR_CONCAT            ; $E31B CA 23 E8
                  RLCA                       ; $E31E 07
                  ADD A,E                    ; $E31F 83
                  LD E,A                     ; $E320 5F
                  LD HL,$D757                ; $E321 21 57 D7
                  ADD HL,DE                  ; $E324 19
                  LD A,B                     ; $E325 78
                  LD D,(HL)                  ; $E326 56
                  CP D                       ; $E327 BA
                  RET NC                     ; $E328 D0
                  INC HL                     ; $E329 23
                  CALL CHECK_NUMERIC         ; $E32A CD BF E2
L_E32D:           JP VEC_11                  ; $E32D C3 91 00 <- $E40F [MC-1000A]
        defb $E2,$C5                          ; $E330 .. (nao alcancado: sobra/codigo morto/dado)
L_E332:           LD B,E                     ; $E332 43 <- $CF62
                  LD C,D                     ; $E333 4A
                  CALL PUSH_FAC              ; $E334 CD 04 ED
                  LD E,B                     ; $E337 58
                  LD D,C                     ; $E338 51
                  LD C,(HL)                  ; $E339 4E
                  INC HL                     ; $E33A 23
                  LD B,(HL)                  ; $E33B 46
                  INC HL                     ; $E33C 23
                  PUSH BC                    ; $E33D C5
                  LD HL,($03A8)              ; $E33E 2A A8 03
                  JP FRMEVL_PREC             ; $E341 C3 D3 E2
PRIMARY:          JP VEC_9                   ; $E344 C3 8B 00 <- $E2D9,$E35B,$E829 [MC-1000A]
        defb $03                              ; $E347 . (nao alcancado: sobra/codigo morto/dado)
L_E348:           CALL CHRGET                ; $E348 CD A0 DD <- $CF71
                  LD E,$24                   ; $E34B 1E 24
                  JP Z,ERROR_HANDLER         ; $E34D CA 56 D8
                  JP C,VEC_23                ; $E350 DA B5 00 [MC-1000A]
                  CALL IS_LETTER             ; $E353 CD DC DE
                  JP NC,VAR_PRIMARY          ; $E356 D2 92 E3
                  CP $BE                     ; $E359 FE BE
                  JR Z,PRIMARY               ; $E35B 28 E7
                  CP $2E                     ; $E35D FE 2E
                  JP Z,VEC_23                ; $E35F CA B5 00 [MC-1000A]
                  CP $BF                     ; $E362 FE BF
                  JR Z,UNARY_MINUS           ; $E364 28 1B
                  CP $22                     ; $E366 FE 22
                  JP Z,L_E6F6                ; $E368 CA F6 E6
                  CP $BB                     ; $E36B FE BB
                  JP Z,OP_NOT                ; $E36D CA 5F E4
                  CP $B8                     ; $E370 FE B8
                  JP Z,CALL_FN               ; $E372 CA 65 E6
                  SUB $C8                    ; $E375 D6 C8
                  JR NC,FUNC_DISPATCH        ; $E377 30 2A
L_E379:           CALL SYNCHK_LPAREN         ; $E379 CD CC E2 <- $E3C8,$E669
                  CALL SYNCHK                ; $E37C CD 11 DC
                  defb $29                    ; $E37F byte inline ')' (consumido pelo CALL anterior)
                  RET                        ; $E380 C9
UNARY_MINUS:      JP VEC_21                  ; $E381 C3 AF 00 <- $E364 [MC-1000A]
        defb $D3,$E2                          ; $E384 .. (nao alcancado: sobra/codigo morto/dado)
L_E386:           LD HL,($03B1)              ; $E386 2A B1 03 <- $CF6A
                  PUSH HL                    ; $E389 E5
                  CALL L_ECFC                ; $E38A CD FC EC
                  CALL CHECK_NUMERIC         ; $E38D CD BF E2
                  POP HL                     ; $E390 E1
                  RET                        ; $E391 C9
VAR_PRIMARY:      JP varload_stub            ; $E392 C3 6C CC <- $E356 [MC-1000A]
VAR_VALUE:        PUSH HL                    ; $E395 E5
                  EX DE,HL                   ; $E396 EB
                  LD (FAC),HL                ; $E397 22 BF 03
                  LD A,(STRING_FLAG)         ; $E39A 3A 90 03
                  OR A                       ; $E39D B7
                  CALL Z,FAC_TO_BCDE         ; $E39E CC 11 ED
                  POP HL                     ; $E3A1 E1
                  RET                        ; $E3A2 C9
FUNC_DISPATCH:    LD B,0                     ; $E3A3 06 00 <- $E377
                  RLCA                       ; $E3A5 07
                  LD C,A                     ; $E3A6 4F
                  PUSH BC                    ; $E3A7 C5
                  CALL CHRGET                ; $E3A8 CD A0 DD
                  LD A,C                     ; $E3AB 79
                  CP $29                     ; $E3AC FE 29
                  JR C,L_E3C8                ; $E3AE 38 18
                  CALL SYNCHK_LPAREN         ; $E3B0 CD CC E2
                  CALL SYNCHK                ; $E3B3 CD 11 DC
                  defb $2C                    ; $E3B6 byte inline ',' (consumido pelo CALL anterior)
                  CALL CHECK_STRING          ; $E3B7 CD C0 E2
                  EX DE,HL                   ; $E3BA EB
                  LD HL,(FAC)                ; $E3BB 2A BF 03
                  EX (SP),HL                 ; $E3BE E3
                  PUSH HL                    ; $E3BF E5
                  EX DE,HL                   ; $E3C0 EB
                  CALL GET_BYTE              ; $E3C1 CD 99 E9
                  EX DE,HL                   ; $E3C4 EB
                  EX (SP),HL                 ; $E3C5 E3
                  JR L_E3D0                  ; $E3C6 18 08
L_E3C8:           CALL L_E379                ; $E3C8 CD 79 E3 <- $E3AE
                  EX (SP),HL                 ; $E3CB E3
                  LD DE,$E38D                ; $E3CC 11 8D E3
                  PUSH DE                    ; $E3CF D5
L_E3D0:           CALL VEC_24                ; $E3D0 CD B8 00 <- $E3C6 [MC-1000A]
                  ADD HL,BC                  ; $E3D3 09
                  LD C,(HL)                  ; $E3D4 4E
                  INC HL                     ; $E3D5 23
                  LD H,(HL)                  ; $E3D6 66
                  LD L,C                     ; $E3D7 69
                  JP (HL)                    ; $E3D8 E9
OP_OR:            OR $AF                     ; $E3D9 F6 AF
                  PUSH AF                    ; $E3DB F5
                  CALL CHECK_NUMERIC         ; $E3DC CD BF E2
                  CALL FAC_TO_INT            ; $E3DF CD F0 DE
                  POP AF                     ; $E3E2 F1
                  EX DE,HL                   ; $E3E3 EB
                  POP BC                     ; $E3E4 C1
                  EX (SP),HL                 ; $E3E5 E3
                  EX DE,HL                   ; $E3E6 EB
                  CALL BCDE_TO_FAC           ; $E3E7 CD 14 ED
                  PUSH AF                    ; $E3EA F5
                  CALL FAC_TO_INT            ; $E3EB CD F0 DE
                  POP AF                     ; $E3EE F1
                  POP BC                     ; $E3EF C1
                  LD A,C                     ; $E3F0 79
                  LD HL,$E62F                ; $E3F1 21 2F E6
                  JR NZ,L_E3FB               ; $E3F4 20 05
                  AND E                      ; $E3F6 A3
                  LD C,A                     ; $E3F7 4F
                  LD A,B                     ; $E3F8 78
                  AND D                      ; $E3F9 A2
                  JP (HL)                    ; $E3FA E9
L_E3FB:           OR E                       ; $E3FB B3 <- $E3F4
                  LD C,A                     ; $E3FC 4F
                  LD A,B                     ; $E3FD 78
                  OR D                       ; $E3FE B2
                  JP (HL)                    ; $E3FF E9
RELATIONAL:       LD HL,$E412                ; $E400 21 12 E4 <- $E307
                  LD A,(STRING_FLAG)         ; $E403 3A 90 03
                  RRA                        ; $E406 1F
                  LD A,D                     ; $E407 7A
                  RLA                        ; $E408 17
                  LD E,A                     ; $E409 5F
                  LD D,$64                   ; $E40A 16 64
                  LD A,B                     ; $E40C 78
                  CP D                       ; $E40D BA
                  RET NC                     ; $E40E D0
                  JP L_E32D                  ; $E40F C3 2D E3
; --- dados $E412-$E413: ponteiro do handler relacional (vetor V20 na MC-1000A) ---
REL_PTR:
        defw $00AC            ; $E412 -> $00AC [MC-1000A]
REL_HANDLER:      LD A,C                     ; $E414 79
                  OR A                       ; $E415 B7
                  RRA                        ; $E416 1F
                  POP BC                     ; $E417 C1
                  POP DE                     ; $E418 D1
                  PUSH AF                    ; $E419 F5
                  CALL L_E2C1                ; $E41A CD C1 E2
                  LD HL,$E455                ; $E41D 21 55 E4
                  PUSH HL                    ; $E420 E5
                  JP Z,FAC_CMP               ; $E421 CA 4D ED
                  XOR A                      ; $E424 AF
                  LD (STRING_FLAG),A         ; $E425 32 90 03
                  PUSH DE                    ; $E428 D5
                  CALL L_E86F                ; $E429 CD 6F E8
                  LD A,(HL)                  ; $E42C 7E
                  INC HL                     ; $E42D 23
                  INC HL                     ; $E42E 23
                  LD C,(HL)                  ; $E42F 4E
                  INC HL                     ; $E430 23
                  LD B,(HL)                  ; $E431 46
                  POP DE                     ; $E432 D1
                  PUSH BC                    ; $E433 C5
                  PUSH AF                    ; $E434 F5
                  CALL L_E873                ; $E435 CD 73 E8
                  CALL FAC_STORE_HL          ; $E438 CD 22 ED
                  POP AF                     ; $E43B F1
                  LD D,A                     ; $E43C 57
                  POP HL                     ; $E43D E1
L_E43E:           LD A,E                     ; $E43E 7B <- $E44F
                  OR D                       ; $E43F B2
                  RET Z                      ; $E440 C8
                  LD A,D                     ; $E441 7A
                  SUB 1                      ; $E442 D6 01
                  RET C                      ; $E444 D8
                  XOR A                      ; $E445 AF
                  CP E                       ; $E446 BB
                  INC A                      ; $E447 3C
                  RET NC                     ; $E448 D0
                  DEC D                      ; $E449 15
                  DEC E                      ; $E44A 1D
                  LD A,(BC)                  ; $E44B 0A
                  CP (HL)                    ; $E44C BE
                  INC HL                     ; $E44D 23
                  INC BC                     ; $E44E 03
                  JR Z,L_E43E                ; $E44F 28 ED
                  CCF                        ; $E451 3F
                  JP L_ECDE                  ; $E452 C3 DE EC
NOT_RET:          INC A                      ; $E455 3C
                  ADC A,A                    ; $E456 8F
                  POP BC                     ; $E457 C1
                  AND B                      ; $E458 A0
                  ADD A,$FF                  ; $E459 C6 FF
                  SBC A,A                    ; $E45B 9F
                  JP L_ECE5                  ; $E45C C3 E5 EC
OP_NOT:           LD D,$5A                   ; $E45F 16 5A <- $E36D
                  CALL FRMEVL_PREC           ; $E461 CD D3 E2
NOT_CHECK:        CALL VEC_12                ; $E464 CD 94 00 [MC-1000A]
                  CALL FAC_TO_INT            ; $E467 CD F0 DE
                  LD A,E                     ; $E46A 7B
                  CPL                        ; $E46B 2F
                  LD C,A                     ; $E46C 4F
                  LD A,D                     ; $E46D 7A
                  CPL                        ; $E46E 2F
                  CALL INT_TO_FAC            ; $E46F CD 2F E6
                  POP BC                     ; $E472 C1
                  JP L_E2DF                  ; $E473 C3 DF E2
DIM_RET:          DEC HL                     ; $E476 2B
                  CALL CHRGET                ; $E477 CD A0 DD
                  RET Z                      ; $E47A C8
                  CALL SYNCHK                ; $E47B CD 11 DC
                  defb $2C                    ; $E47E byte inline ',' (consumido pelo CALL anterior)

; =====================================================================
; $E47F  VARIAVEIS: DIM, procura/cria, arrays, FRE/POS, DEF FN, strings (descritor/aloca/GC/concatena/funcoes), VAL, INP/OUT/WAIT, SAVE/LOAD
; =====================================================================
CMD_DIM:          LD BC,$E476                ; $E47F 01 76 E4
                  PUSH BC                    ; $E482 C5
                  OR $AF                     ; $E483 F6 AF
                  LD (ARRAY_FLAG),A          ; $E485 32 8F 03
                  LD B,(HL)                  ; $E488 46
L_E489:           CALL IS_LETTER             ; $E489 CD DC DE <- $E6BB
                  JP C,ERR_SN                ; $E48C DA 48 D8
                  XOR A                      ; $E48F AF
                  LD C,A                     ; $E490 4F
                  LD (STRING_FLAG),A         ; $E491 32 90 03
                  CALL CHRGET                ; $E494 CD A0 DD
                  JR C,L_E49E                ; $E497 38 05
                  CALL IS_LETTER             ; $E499 CD DC DE
                  JR C,L_E4A9                ; $E49C 38 0B
L_E49E:           LD C,A                     ; $E49E 4F <- $E497
L_E49F:           CALL CHRGET                ; $E49F CD A0 DD <- $E4A2,$E4A7
                  JR C,L_E49F                ; $E4A2 38 FB
                  CALL IS_LETTER             ; $E4A4 CD DC DE
                  JR NC,L_E49F               ; $E4A7 30 F6
L_E4A9:           JP VEC_BASE                ; $E4A9 C3 70 00 <- $E49C [MC-1000A]
; --- codigo orfao/morto em $E4AC (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD A,(BC)                  ; $E4AC 0A
                  INC A                      ; $E4AD 3C
                  LD (STRING_FLAG),A         ; $E4AE 32 90 03
                  RRCA                       ; $E4B1 0F
                  ADD A,C                    ; $E4B2 81
                  LD C,A                     ; $E4B3 4F
                  CALL CHRGET                ; $E4B4 CD A0 DD
L_E4B7:           LD A,($03AC)               ; $E4B7 3A AC 03 <- $CCB3
                  DEC A                      ; $E4BA 3D
                  JP Z,L_E54F                ; $E4BB CA 4F E5
                  JP P,L_E4C7                ; $E4BE F2 C7 E4
                  LD A,(HL)                  ; $E4C1 7E
                  SUB $28                    ; $E4C2 D6 28
                  JP Z,ARRAY_SUBSCRIPT       ; $E4C4 CA 28 E5
L_E4C7:           XOR A                      ; $E4C7 AF <- $E4BE
                  LD ($03AC),A               ; $E4C8 32 AC 03
                  PUSH HL                    ; $E4CB E5
                  LD HL,(ARYTAB)             ; $E4CC 2A B9 03
                  EX DE,HL                   ; $E4CF EB
                  LD HL,(VARTAB)             ; $E4D0 2A B7 03
L_E4D3:           CALL CMP_HL_DE             ; $E4D3 CD 0B DC <- $E4E6
                  JR Z,L_E4E8                ; $E4D6 28 10
                  LD A,C                     ; $E4D8 79
                  SUB (HL)                   ; $E4D9 96
                  INC HL                     ; $E4DA 23
                  JR NZ,L_E4DF               ; $E4DB 20 02
                  LD A,B                     ; $E4DD 78
                  SUB (HL)                   ; $E4DE 96
L_E4DF:           INC HL                     ; $E4DF 23 <- $E4DB
                  JR Z,L_E51A                ; $E4E0 28 38
                  INC HL                     ; $E4E2 23
                  INC HL                     ; $E4E3 23
                  INC HL                     ; $E4E4 23
                  INC HL                     ; $E4E5 23
                  JR L_E4D3                  ; $E4E6 18 EB
L_E4E8:           POP HL                     ; $E4E8 E1 <- $E4D6
                  EX (SP),HL                 ; $E4E9 E3
                  PUSH DE                    ; $E4EA D5
                  LD DE,$CC6F                ; $E4EB 11 6F CC [MC-1000A]
                  CALL CMP_HL_DE             ; $E4EE CD 0B DC
                  POP DE                     ; $E4F1 D1
                  JR Z,L_E51D                ; $E4F2 28 29
                  EX (SP),HL                 ; $E4F4 E3
                  PUSH HL                    ; $E4F5 E5
                  PUSH BC                    ; $E4F6 C5
                  LD BC,6                    ; $E4F7 01 06 00
                  LD HL,(STREND)             ; $E4FA 2A BB 03
                  PUSH HL                    ; $E4FD E5
                  ADD HL,BC                  ; $E4FE 09
                  POP BC                     ; $E4FF C1
                  PUSH HL                    ; $E500 E5
                  CALL MOVE_DOWN             ; $E501 CD 16 D8
                  POP HL                     ; $E504 E1
                  LD (STREND),HL             ; $E505 22 BB 03
                  LD H,B                     ; $E508 60
                  LD L,C                     ; $E509 69
                  LD (ARYTAB),HL             ; $E50A 22 B9 03
L_E50D:           DEC HL                     ; $E50D 2B <- $E513
                  LD (HL),0                  ; $E50E 36 00
                  CALL CMP_HL_DE             ; $E510 CD 0B DC
                  JR NZ,L_E50D               ; $E513 20 F8
                  POP DE                     ; $E515 D1
                  LD (HL),E                  ; $E516 73
                  INC HL                     ; $E517 23
                  LD (HL),D                  ; $E518 72
                  INC HL                     ; $E519 23
L_E51A:           EX DE,HL                   ; $E51A EB <- $E4E0
                  POP HL                     ; $E51B E1
                  RET                        ; $E51C C9
L_E51D:           CALL VEC_28                ; $E51D CD C4 00 <- $E4F2 [MC-1000A]
                  LD HL,$D7E9                ; $E520 21 E9 D7
                  LD (FAC),HL                ; $E523 22 BF 03
                  POP HL                     ; $E526 E1
                  RET                        ; $E527 C9
ARRAY_SUBSCRIPT:  PUSH HL                    ; $E528 E5 <- $E4C4
                  LD HL,(ARRAY_FLAG)         ; $E529 2A 8F 03
                  EX (SP),HL                 ; $E52C E3
                  LD D,A                     ; $E52D 57
L_E52E:           PUSH DE                    ; $E52E D5 <- $E53E
                  PUSH BC                    ; $E52F C5
                  CALL GET_INT               ; $E530 CD E4 DE
                  POP BC                     ; $E533 C1
                  POP AF                     ; $E534 F1
                  EX DE,HL                   ; $E535 EB
                  EX (SP),HL                 ; $E536 E3
                  PUSH HL                    ; $E537 E5
                  EX DE,HL                   ; $E538 EB
                  INC A                      ; $E539 3C
                  LD D,A                     ; $E53A 57
                  LD A,(HL)                  ; $E53B 7E
                  CP $2C                     ; $E53C FE 2C
                  JR Z,L_E52E                ; $E53E 28 EE
                  CALL SYNCHK                ; $E540 CD 11 DC
                  defb $29                    ; $E543 byte inline ')' (consumido pelo CALL anterior)
                  LD ($03B1),HL              ; $E544 22 B1 03
                  POP HL                     ; $E547 E1
                  LD (ARRAY_FLAG),HL         ; $E548 22 8F 03
                  LD E,0                     ; $E54B 1E 00
                  PUSH DE                    ; $E54D D5
                  LD DE,$F5E5                ; $E54E 11 E5 F5
                  LD HL,(ARYTAB)             ; $E551 2A B9 03
                  LD A,$19                   ; $E554 3E 19
                  EX DE,HL                   ; $E556 EB
                  LD HL,(STREND)             ; $E557 2A BB 03
                  EX DE,HL                   ; $E55A EB
                  CALL CMP_HL_DE             ; $E55B CD 0B DC
                  JR Z,L_E584                ; $E55E 28 24
                  LD A,(HL)                  ; $E560 7E
                  CP C                       ; $E561 B9
                  INC HL                     ; $E562 23
                  JR NZ,L_E567               ; $E563 20 02
                  LD A,(HL)                  ; $E565 7E
                  CP B                       ; $E566 B8
L_E567:           INC HL                     ; $E567 23 <- $E563
                  LD E,(HL)                  ; $E568 5E
                  INC HL                     ; $E569 23
                  LD D,(HL)                  ; $E56A 56
                  INC HL                     ; $E56B 23
                  JR NZ,$-23                 ; $E56C 20 E7 -> L_E555 ($E555, entrada sobreposta)
                  CALL VEC_5                 ; $E56E CD 7F 00 [MC-1000A]
                  OR A                       ; $E571 B7
                  JP NZ,L_D851               ; $E572 C2 51 D8
                  POP AF                     ; $E575 F1
                  LD B,H                     ; $E576 44
                  LD C,L                     ; $E577 4D
                  JP Z,L_EC18                ; $E578 CA 18 EC
                  SUB (HL)                   ; $E57B 96
                  JP Z,L_E5DE                ; $E57C CA DE E5
L_E57F:           LD E,$10                   ; $E57F 1E 10 <- $E5BA,$E5ED,$EDC7,$EDD0
                  JP ERROR_HANDLER           ; $E581 C3 56 D8
L_E584:           CALL VEC_4                 ; $E584 CD 7C 00 <- $E55E [MC-1000A]
                  POP AF                     ; $E587 F1
                  JP Z,ERR_FC                ; $E588 CA F6 DE
                  LD (HL),C                  ; $E58B 71
                  INC HL                     ; $E58C 23
                  LD (HL),B                  ; $E58D 70
                  INC HL                     ; $E58E 23
                  LD C,A                     ; $E58F 4F
                  CALL STACK_CHECK           ; $E590 CD 27 D8
                  INC HL                     ; $E593 23
                  INC HL                     ; $E594 23
                  LD ($03A8),HL              ; $E595 22 A8 03
                  LD (HL),C                  ; $E598 71
                  INC HL                     ; $E599 23
                  LD A,(ARRAY_FLAG)          ; $E59A 3A 8F 03
                  RLA                        ; $E59D 17
                  LD A,C                     ; $E59E 79
L_E59F:           LD BC,11                   ; $E59F 01 0B 00 <- $E5B3
                  JR NC,L_E5A6               ; $E5A2 30 02
                  POP BC                     ; $E5A4 C1
                  INC BC                     ; $E5A5 03
L_E5A6:           LD (HL),C                  ; $E5A6 71 <- $E5A2
                  INC HL                     ; $E5A7 23
                  LD (HL),B                  ; $E5A8 70
                  INC HL                     ; $E5A9 23
                  PUSH AF                    ; $E5AA F5
                  PUSH HL                    ; $E5AB E5
                  CALL FAC_MUL10             ; $E5AC CD BE ED
                  EX DE,HL                   ; $E5AF EB
                  POP HL                     ; $E5B0 E1
                  POP AF                     ; $E5B1 F1
                  DEC A                      ; $E5B2 3D
                  JR NZ,L_E59F               ; $E5B3 20 EA
                  PUSH AF                    ; $E5B5 F5
                  LD B,D                     ; $E5B6 42
                  LD C,E                     ; $E5B7 4B
                  EX DE,HL                   ; $E5B8 EB
                  ADD HL,DE                  ; $E5B9 19
                  JP C,L_E57F                ; $E5BA DA 7F E5
                  CALL L_D830                ; $E5BD CD 30 D8
                  LD (STREND),HL             ; $E5C0 22 BB 03
L_E5C3:           DEC HL                     ; $E5C3 2B <- $E5C9
                  LD (HL),0                  ; $E5C4 36 00
                  CALL CMP_HL_DE             ; $E5C6 CD 0B DC
                  JR NZ,L_E5C3               ; $E5C9 20 F8
                  INC BC                     ; $E5CB 03
                  LD D,A                     ; $E5CC 57
                  LD HL,($03A8)              ; $E5CD 2A A8 03
                  LD E,(HL)                  ; $E5D0 5E
                  EX DE,HL                   ; $E5D1 EB
                  ADD HL,HL                  ; $E5D2 29
                  ADD HL,BC                  ; $E5D3 09
                  EX DE,HL                   ; $E5D4 EB
                  DEC HL                     ; $E5D5 2B
                  DEC HL                     ; $E5D6 2B
                  LD (HL),E                  ; $E5D7 73
                  INC HL                     ; $E5D8 23
                  LD (HL),D                  ; $E5D9 72
                  INC HL                     ; $E5DA 23
                  POP AF                     ; $E5DB F1
                  JR C,L_E601                ; $E5DC 38 23
L_E5DE:           LD B,A                     ; $E5DE 47 <- $E57C
                  LD C,A                     ; $E5DF 4F
                  LD A,(HL)                  ; $E5E0 7E
                  INC HL                     ; $E5E1 23
                  LD D,$E1                   ; $E5E2 16 E1
                  LD E,(HL)                  ; $E5E4 5E
                  INC HL                     ; $E5E5 23
                  LD D,(HL)                  ; $E5E6 56
                  INC HL                     ; $E5E7 23
                  EX (SP),HL                 ; $E5E8 E3
                  PUSH AF                    ; $E5E9 F5
                  CALL CMP_HL_DE             ; $E5EA CD 0B DC
                  JP NC,L_E57F               ; $E5ED D2 7F E5
                  PUSH HL                    ; $E5F0 E5
                  CALL FAC_MUL10             ; $E5F1 CD BE ED
                  POP DE                     ; $E5F4 D1
                  ADD HL,DE                  ; $E5F5 19
                  POP AF                     ; $E5F6 F1
                  DEC A                      ; $E5F7 3D
                  LD B,H                     ; $E5F8 44
                  LD C,L                     ; $E5F9 4D
                  JR NZ,$-23                 ; $E5FA 20 E7 -> L_E5E3 ($E5E3, entrada sobreposta)
                  JP VEC_6                   ; $E5FC C3 82 00 [MC-1000A]
        defb $09                              ; $E5FF . (nao alcancado: sobra/codigo morto/dado)
L_E600:           EX DE,HL                   ; $E600 EB <- $FCFA
L_E601:           LD HL,($03B1)              ; $E601 2A B1 03 <- $E5DC
                  RET                        ; $E604 C9
FN_FRE:           LD HL,(STREND)             ; $E605 2A BB 03
                  EX DE,HL                   ; $E608 EB
                  LD HL,0                    ; $E609 21 00 00
                  ADD HL,SP                  ; $E60C 39
                  LD A,(STRING_FLAG)         ; $E60D 3A 90 03
                  OR A                       ; $E610 B7
                  JR Z,L_E620                ; $E611 28 0D
                  CALL L_E86F                ; $E613 CD 6F E8
                  CALL STR_GC                ; $E616 CD 75 E7
                  LD HL,(STACK_TOP)          ; $E619 2A 45 03
                  EX DE,HL                   ; $E61C EB
                  LD HL,(FRETOP)             ; $E61D 2A A6 03
L_E620:           LD A,L                     ; $E620 7D <- $E611
                  SUB E                      ; $E621 93
                  LD E,A                     ; $E622 5F
                  LD A,H                     ; $E623 7C
                  SBC A,D                    ; $E624 9A
                  LD D,A                     ; $E625 57
                  XOR A                      ; $E626 AF
                  LD (STRING_FLAG),A         ; $E627 32 90 03
                  LD B,$98                   ; $E62A 06 98
                  JP INT16_TO_FAC            ; $E62C C3 EA EC
INT_TO_FAC:       LD B,C                     ; $E62F 41 <- $E46F
L_E630:           LD D,B                     ; $E630 50 <- $E641
                  LD E,0                     ; $E631 1E 00
                  LD HL,$0390                ; $E633 21 90 03
                  LD (HL),E                  ; $E636 73
                  LD B,$90                   ; $E637 06 90
                  JP INT16_TO_FAC            ; $E639 C3 EA EC
FN_POS:           LD A,(PRINT_COL)           ; $E63C 3A 8E 03
L_E63F:           LD B,A                     ; $E63F 47 <- $E962,$EDDB
                  XOR A                      ; $E640 AF
                  JR L_E630                  ; $E641 18 ED
CMD_DEF_FN:       CALL L_E6B0                ; $E643 CD B0 E6
                  CALL DIRECT_ONLY           ; $E646 CD A2 E6
                  LD BC,$DFC2                ; $E649 01 C2 DF
                  PUSH BC                    ; $E64C C5
                  PUSH DE                    ; $E64D D5
                  CALL SYNCHK                ; $E64E CD 11 DC
                  defb $28                    ; $E651 byte inline '(' (consumido pelo CALL anterior)
DEF_FN_PARAM:     CALL VEC_2                 ; $E652 CD 76 00 [MC-1000A]
                  CALL CHECK_NUMERIC         ; $E655 CD BF E2
                  CALL SYNCHK                ; $E658 CD 11 DC
                  defb $29                    ; $E65B byte inline ')' (consumido pelo CALL anterior)
                  CALL SYNCHK                ; $E65C CD 11 DC
                  defb $C6                    ; $E65F byte inline (consumido pelo CALL anterior)
                  LD B,H                     ; $E660 44
                  LD C,L                     ; $E661 4D
                  EX (SP),HL                 ; $E662 E3
                  JR L_E69D                  ; $E663 18 38
CALL_FN:          CALL L_E6B0                ; $E665 CD B0 E6 <- $E372
                  PUSH DE                    ; $E668 D5
                  CALL L_E379                ; $E669 CD 79 E3
                  CALL CHECK_NUMERIC         ; $E66C CD BF E2
                  EX (SP),HL                 ; $E66F E3
                  LD E,(HL)                  ; $E670 5E
                  INC HL                     ; $E671 23
                  LD D,(HL)                  ; $E672 56
                  INC HL                     ; $E673 23
                  LD A,(HL)                  ; $E674 7E
                  INC HL                     ; $E675 23
                  LD H,(HL)                  ; $E676 66
                  LD L,A                     ; $E677 6F
                  CALL CMP_HL_DE             ; $E678 CD 0B DC
                  JP Z,L_D854                ; $E67B CA 54 D8
                  LD C,(HL)                  ; $E67E 4E
                  INC HL                     ; $E67F 23
                  LD B,(HL)                  ; $E680 46
                  INC HL                     ; $E681 23
                  PUSH BC                    ; $E682 C5
                  LD C,(HL)                  ; $E683 4E
                  INC HL                     ; $E684 23
                  LD B,(HL)                  ; $E685 46
                  PUSH BC                    ; $E686 C5
                  DEC HL                     ; $E687 2B
                  DEC HL                     ; $E688 2B
                  DEC HL                     ; $E689 2B
                  PUSH HL                    ; $E68A E5
                  PUSH DE                    ; $E68B D5
FN_ARG_STORE:     CALL VEC_3                 ; $E68C CD 79 00 [MC-1000A]
                  POP HL                     ; $E68F E1
                  CALL EVAL_NUMERIC          ; $E690 CD BC E2
                  DEC HL                     ; $E693 2B
                  CALL CHRGET                ; $E694 CD A0 DD
                  JP NZ,ERR_SN               ; $E697 C2 48 D8
                  POP HL                     ; $E69A E1
                  POP DE                     ; $E69B D1
                  POP BC                     ; $E69C C1
L_E69D:           LD (HL),C                  ; $E69D 71 <- $E663
                  INC HL                     ; $E69E 23
                  LD (HL),B                  ; $E69F 70
                  JR L_E6EF                  ; $E6A0 18 4D
DIRECT_ONLY:      PUSH HL                    ; $E6A2 E5 <- $E18A,$E646
                  LD HL,(CUR_LINE)           ; $E6A3 2A 47 03
                  INC HL                     ; $E6A6 23
                  LD A,H                     ; $E6A7 7C
                  OR L                       ; $E6A8 B5
                  POP HL                     ; $E6A9 E1
                  RET NZ                     ; $E6AA C0
                  LD E,$16                   ; $E6AB 1E 16
                  JP ERROR_HANDLER           ; $E6AD C3 56 D8
L_E6B0:           CALL SYNCHK                ; $E6B0 CD 11 DC <- $E643,$E665
                  defb $B8                    ; $E6B3 byte inline (consumido pelo CALL anterior)
                  LD A,$80                   ; $E6B4 3E 80
                  LD ($03AC),A               ; $E6B6 32 AC 03
                  OR (HL)                    ; $E6B9 B6
                  LD B,A                     ; $E6BA 47
                  CALL L_E489                ; $E6BB CD 89 E4
                  JP CHECK_NUMERIC           ; $E6BE C3 BF E2
FN_STR:           CALL CHECK_NUMERIC         ; $E6C1 CD BF E2
                  CALL VEC_22                ; $E6C4 CD B2 00 [MC-1000A]
                  CALL STR_LITERAL           ; $E6C7 CD F5 E6
                  CALL L_E86F                ; $E6CA CD 6F E8
                  LD BC,$E8C9                ; $E6CD 01 C9 E8
                  PUSH BC                    ; $E6D0 C5
STR_DESC_A:       LD A,(HL)                  ; $E6D1 7E <- $E01B
                  INC HL                     ; $E6D2 23
                  INC HL                     ; $E6D3 23
                  PUSH HL                    ; $E6D4 E5
                  CALL STR_ALLOC             ; $E6D5 CD 4C E7
                  POP HL                     ; $E6D8 E1
                  LD C,(HL)                  ; $E6D9 4E
                  INC HL                     ; $E6DA 23
                  LD B,(HL)                  ; $E6DB 46
                  CALL STR_DESC_B            ; $E6DC CD E9 E6
                  PUSH HL                    ; $E6DF E5
                  LD L,A                     ; $E6E0 6F
                  CALL STR_COPY_B            ; $E6E1 CD 63 E8
                  POP DE                     ; $E6E4 D1
                  RET                        ; $E6E5 C9
L_E6E6:           CALL STR_ALLOC             ; $E6E6 CD 4C E7 <- $E83C,$E8BF
STR_DESC_B:       LD HL,$03A2                ; $E6E9 21 A2 03 <- $E6DC,$E711,$E8EE
                  PUSH HL                    ; $E6EC E5
                  LD (HL),A                  ; $E6ED 77
                  INC HL                     ; $E6EE 23
L_E6EF:           INC HL                     ; $E6EF 23 <- $E6A0
                  LD (HL),E                  ; $E6F0 73
                  INC HL                     ; $E6F1 23
                  LD (HL),D                  ; $E6F2 72
                  POP HL                     ; $E6F3 E1
                  RET                        ; $E6F4 C9
STR_LITERAL:      DEC HL                     ; $E6F5 2B <- $E099,$E6C7,$E734
L_E6F6:           LD B,$22                   ; $E6F6 06 22 <- $E197,$E368
                  LD D,B                     ; $E6F8 50
L_E6F9:           PUSH HL                    ; $E6F9 E5 <- $E202
                  LD C,$FF                   ; $E6FA 0E FF
L_E6FC:           INC HL                     ; $E6FC 23 <- $E706,$FF83
                  LD A,(HL)                  ; $E6FD 7E
                  JP str_len                 ; $E6FE C3 53 FF [MC-1000A]
; --- codigo orfao/morto em $E701 (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  LD B,$BA                   ; $E701 06 BA
                  JR Z,L_E708                ; $E703 28 03
                  CP B                       ; $E705 B8
                  JR NZ,L_E6FC               ; $E706 20 F4
L_E708:           CP $22                     ; $E708 FE 22 <- $E703,$FF7B,$FF7F,$FF86
                  CALL Z,CHRGET              ; $E70A CC A0 DD
                  EX (SP),HL                 ; $E70D E3
                  INC HL                     ; $E70E 23
                  EX DE,HL                   ; $E70F EB
                  LD A,C                     ; $E710 79
                  CALL STR_DESC_B            ; $E711 CD E9 E6
L_E714:           LD DE,$03A2                ; $E714 11 A2 03 <- $E857,$E8CA,$E8F9
                  LD HL,($0394)              ; $E717 2A 94 03
                  LD (FAC),HL                ; $E71A 22 BF 03
                  LD A,1                     ; $E71D 3E 01
                  LD (STRING_FLAG),A         ; $E71F 32 90 03
                  CALL L_ED2E                ; $E722 CD 2E ED
                  CALL CMP_HL_DE             ; $E725 CD 0B DC
                  LD ($0394),HL              ; $E728 22 94 03
                  POP HL                     ; $E72B E1
                  LD A,(HL)                  ; $E72C 7E
                  RET NZ                     ; $E72D C0
                  LD E,$1E                   ; $E72E 1E 1E
                  JP ERROR_HANDLER           ; $E730 C3 56 D8
        defb $23                              ; $E733 # (nao alcancado: sobra/codigo morto/dado)
PRINT_STR_ROM:    CALL STR_LITERAL           ; $E734 CD F5 E6 <- $CF20,$CF2A,$D876,$D8A1,$E184,$E23A +4
PRINT_STR_DESC:   CALL L_E86F                ; $E737 CD 6F E8 <- $E0AB,$E0B4,$E19F
                  CALL FAC_STORE_HL          ; $E73A CD 22 ED
                  INC E                      ; $E73D 1C
L_E73E:           DEC E                      ; $E73E 1D <- $E74A
                  RET Z                      ; $E73F C8
                  LD A,(BC)                  ; $E740 0A
                  CALL CHAR_OUT              ; $E741 CD 1C DC
                  CP 13                      ; $E744 FE 0D
                  CALL Z,L_E0D1              ; $E746 CC D1 E0
                  INC BC                     ; $E749 03
                  JR L_E73E                  ; $E74A 18 F2
STR_ALLOC:        OR A                       ; $E74C B7 <- $E6D5,$E6E6,$E8DD
                  LD C,$F1                   ; $E74D 0E F1
                  PUSH AF                    ; $E74F F5
                  LD HL,(STACK_TOP)          ; $E750 2A 45 03
                  EX DE,HL                   ; $E753 EB
                  LD HL,(FRETOP)             ; $E754 2A A6 03
                  CPL                        ; $E757 2F
                  LD C,A                     ; $E758 4F
                  LD B,$FF                   ; $E759 06 FF
                  ADD HL,BC                  ; $E75B 09
                  INC HL                     ; $E75C 23
                  CALL CMP_HL_DE             ; $E75D CD 0B DC
                  JR C,L_E769                ; $E760 38 07
                  LD (FRETOP),HL             ; $E762 22 A6 03
                  INC HL                     ; $E765 23
                  EX DE,HL                   ; $E766 EB
L_E767:           POP AF                     ; $E767 F1 <- $DC21
                  RET                        ; $E768 C9
L_E769:           POP AF                     ; $E769 F1 <- $E760
                  LD E,$1A                   ; $E76A 1E 1A
                  JP Z,ERROR_HANDLER         ; $E76C CA 56 D8
                  CP A                       ; $E76F BF
                  PUSH AF                    ; $E770 F5
                  LD BC,$E74E                ; $E771 01 4E E7
                  PUSH BC                    ; $E774 C5
STR_GC:           LD HL,(MEMSIZ)             ; $E775 2A 92 03 <- $E616
L_E778:           LD (FRETOP),HL             ; $E778 22 A6 03 <- $E820
                  LD HL,0                    ; $E77B 21 00 00
                  PUSH HL                    ; $E77E E5
                  LD HL,(STACK_TOP)          ; $E77F 2A 45 03
                  PUSH HL                    ; $E782 E5
                  LD HL,$0396                ; $E783 21 96 03
                  EX DE,HL                   ; $E786 EB
                  LD HL,($0394)              ; $E787 2A 94 03
                  EX DE,HL                   ; $E78A EB
                  CALL CMP_HL_DE             ; $E78B CD 0B DC
                  LD BC,$E786                ; $E78E 01 86 E7
                  JR NZ,L_E7D5               ; $E791 20 42
                  LD HL,(VARTAB)             ; $E793 2A B7 03
L_E796:           EX DE,HL                   ; $E796 EB <- $E7A7
                  LD HL,(ARYTAB)             ; $E797 2A B9 03
                  EX DE,HL                   ; $E79A EB
                  CALL CMP_HL_DE             ; $E79B CD 0B DC
                  JR Z,L_E7AA                ; $E79E 28 0A
                  LD A,(HL)                  ; $E7A0 7E
                  INC HL                     ; $E7A1 23
                  INC HL                     ; $E7A2 23
                  OR A                       ; $E7A3 B7
                  CALL VEC_7                 ; $E7A4 CD 85 00 [MC-1000A]
                  JR L_E796                  ; $E7A7 18 ED
L_E7A9:           POP BC                     ; $E7A9 C1 <- $E7BB
L_E7AA:           EX DE,HL                   ; $E7AA EB <- $E79E,$E7D0
                  LD HL,(STREND)             ; $E7AB 2A BB 03
                  EX DE,HL                   ; $E7AE EB
                  CALL CMP_HL_DE             ; $E7AF CD 0B DC
                  JR Z,L_E7FE                ; $E7B2 28 4A
                  CALL VEC_8                 ; $E7B4 CD 88 00 [MC-1000A]
                  LD A,E                     ; $E7B7 7B
                  PUSH HL                    ; $E7B8 E5
                  ADD HL,BC                  ; $E7B9 09
                  OR A                       ; $E7BA B7
                  JP P,L_E7A9                ; $E7BB F2 A9 E7
                  LD ($03A8),HL              ; $E7BE 22 A8 03
                  POP HL                     ; $E7C1 E1
                  LD C,(HL)                  ; $E7C2 4E
                  LD B,0                     ; $E7C3 06 00
                  ADD HL,BC                  ; $E7C5 09
                  ADD HL,BC                  ; $E7C6 09
                  INC HL                     ; $E7C7 23
                  EX DE,HL                   ; $E7C8 EB
                  LD HL,($03A8)              ; $E7C9 2A A8 03
                  EX DE,HL                   ; $E7CC EB
                  CALL CMP_HL_DE             ; $E7CD CD 0B DC
                  JR Z,L_E7AA                ; $E7D0 28 D8
                  LD BC,$E7C8                ; $E7D2 01 C8 E7
L_E7D5:           PUSH BC                    ; $E7D5 C5 <- $E791
                  OR $80                     ; $E7D6 F6 80
                  LD A,(HL)                  ; $E7D8 7E
                  INC HL                     ; $E7D9 23
                  INC HL                     ; $E7DA 23
                  LD E,(HL)                  ; $E7DB 5E
                  INC HL                     ; $E7DC 23
                  LD D,(HL)                  ; $E7DD 56
                  INC HL                     ; $E7DE 23
                  RET P                      ; $E7DF F0
                  OR A                       ; $E7E0 B7
                  RET Z                      ; $E7E1 C8
                  LD B,H                     ; $E7E2 44
                  LD C,L                     ; $E7E3 4D
                  LD HL,(FRETOP)             ; $E7E4 2A A6 03
                  CALL CMP_HL_DE             ; $E7E7 CD 0B DC
                  LD H,B                     ; $E7EA 60
                  LD L,C                     ; $E7EB 69
                  RET C                      ; $E7EC D8
                  POP HL                     ; $E7ED E1
                  EX (SP),HL                 ; $E7EE E3
                  CALL CMP_HL_DE             ; $E7EF CD 0B DC
                  EX (SP),HL                 ; $E7F2 E3
                  PUSH HL                    ; $E7F3 E5
                  LD H,B                     ; $E7F4 60
                  LD L,C                     ; $E7F5 69
                  RET NC                     ; $E7F6 D0
                  POP BC                     ; $E7F7 C1
                  POP AF                     ; $E7F8 F1
                  POP AF                     ; $E7F9 F1
                  PUSH HL                    ; $E7FA E5
                  PUSH DE                    ; $E7FB D5
                  PUSH BC                    ; $E7FC C5
                  RET                        ; $E7FD C9
L_E7FE:           POP DE                     ; $E7FE D1 <- $E7B2
                  POP HL                     ; $E7FF E1
                  LD A,L                     ; $E800 7D
                  OR H                       ; $E801 B4
                  RET Z                      ; $E802 C8
                  DEC HL                     ; $E803 2B
                  LD B,(HL)                  ; $E804 46
                  DEC HL                     ; $E805 2B
                  LD C,(HL)                  ; $E806 4E
                  PUSH HL                    ; $E807 E5
                  DEC HL                     ; $E808 2B
                  DEC HL                     ; $E809 2B
                  LD L,(HL)                  ; $E80A 6E
                  LD H,0                     ; $E80B 26 00
                  ADD HL,BC                  ; $E80D 09
                  LD D,B                     ; $E80E 50
                  LD E,C                     ; $E80F 59
                  DEC HL                     ; $E810 2B
                  LD B,H                     ; $E811 44
                  LD C,L                     ; $E812 4D
                  LD HL,(FRETOP)             ; $E813 2A A6 03
                  CALL L_D819                ; $E816 CD 19 D8
                  POP HL                     ; $E819 E1
                  LD (HL),C                  ; $E81A 71
                  INC HL                     ; $E81B 23
                  LD (HL),B                  ; $E81C 70
                  LD L,C                     ; $E81D 69
                  LD H,B                     ; $E81E 60
                  DEC HL                     ; $E81F 2B
                  JP L_E778                  ; $E820 C3 78 E7
STR_CONCAT:       PUSH BC                    ; $E823 C5 <- $E31B
                  PUSH HL                    ; $E824 E5
                  LD HL,(FAC)                ; $E825 2A BF 03
                  EX (SP),HL                 ; $E828 E3
                  CALL PRIMARY               ; $E829 CD 44 E3
                  EX (SP),HL                 ; $E82C E3
                  CALL VEC_29                ; $E82D CD C7 00 [MC-1000A]
                  LD A,(HL)                  ; $E830 7E
                  PUSH HL                    ; $E831 E5
                  LD HL,(FAC)                ; $E832 2A BF 03
                  PUSH HL                    ; $E835 E5
                  ADD A,(HL)                 ; $E836 86
                  LD E,$1C                   ; $E837 1E 1C
                  JP C,ERROR_HANDLER         ; $E839 DA 56 D8
                  CALL L_E6E6                ; $E83C CD E6 E6
                  POP DE                     ; $E83F D1
                  CALL L_E873                ; $E840 CD 73 E8
                  EX (SP),HL                 ; $E843 E3
                  CALL L_E872                ; $E844 CD 72 E8
                  PUSH HL                    ; $E847 E5
                  LD HL,($03A4)              ; $E848 2A A4 03
                  EX DE,HL                   ; $E84B EB
                  CALL STR_COPY_A            ; $E84C CD 5A E8
                  CALL STR_COPY_A            ; $E84F CD 5A E8
                  LD HL,$E2E2                ; $E852 21 E2 E2
                  EX (SP),HL                 ; $E855 E3
                  PUSH HL                    ; $E856 E5
                  JP L_E714                  ; $E857 C3 14 E7
STR_COPY_A:       POP HL                     ; $E85A E1 <- $E84C,$E84F
                  EX (SP),HL                 ; $E85B E3
                  LD A,(HL)                  ; $E85C 7E
                  INC HL                     ; $E85D 23
                  INC HL                     ; $E85E 23
                  LD C,(HL)                  ; $E85F 4E
                  INC HL                     ; $E860 23
                  LD B,(HL)                  ; $E861 46
                  LD L,A                     ; $E862 6F
STR_COPY_B:       INC L                      ; $E863 2C <- $E6E1,$E8F2
L_E864:           DEC L                      ; $E864 2D <- $E86A
                  RET Z                      ; $E865 C8
                  LD A,(BC)                  ; $E866 0A
                  LD (DE),A                  ; $E867 12
                  INC BC                     ; $E868 03
                  INC DE                     ; $E869 13
                  JR L_E864                  ; $E86A 18 F8
L_E86C:           CALL CHECK_STRING          ; $E86C CD C0 E2 <- $E8A1
L_E86F:           LD HL,(FAC)                ; $E86F 2A BF 03 <- $E429,$E613,$E6CA,$E737
L_E872:           EX DE,HL                   ; $E872 EB <- $E844
L_E873:           CALL L_E88C                ; $E873 CD 8C E8 <- $E435,$E840,$E8F6
                  EX DE,HL                   ; $E876 EB
                  RET NZ                     ; $E877 C0
                  PUSH DE                    ; $E878 D5
                  LD D,B                     ; $E879 50
                  LD E,C                     ; $E87A 59
                  DEC DE                     ; $E87B 1B
                  LD C,(HL)                  ; $E87C 4E
                  LD HL,(FRETOP)             ; $E87D 2A A6 03
                  CALL CMP_HL_DE             ; $E880 CD 0B DC
                  JR NZ,L_E88A               ; $E883 20 05
                  LD B,A                     ; $E885 47
                  ADD HL,BC                  ; $E886 09
                  LD (FRETOP),HL             ; $E887 22 A6 03
L_E88A:           POP HL                     ; $E88A E1 <- $E883
                  RET                        ; $E88B C9
L_E88C:           LD HL,($0394)              ; $E88C 2A 94 03 <- $E017,$E01E,$E873
                  DEC HL                     ; $E88F 2B
                  LD B,(HL)                  ; $E890 46
                  DEC HL                     ; $E891 2B
                  LD C,(HL)                  ; $E892 4E
                  DEC HL                     ; $E893 2B
                  DEC HL                     ; $E894 2B
                  CALL CMP_HL_DE             ; $E895 CD 0B DC
                  RET NZ                     ; $E898 C0
                  LD ($0394),HL              ; $E899 22 94 03
                  RET                        ; $E89C C9
FN_LEN:           LD BC,$E63F                ; $E89D 01 3F E6
                  PUSH BC                    ; $E8A0 C5
L_E8A1:           CALL L_E86C                ; $E8A1 CD 6C E8 <- $E8B0,$E934
                  XOR A                      ; $E8A4 AF
                  LD D,A                     ; $E8A5 57
                  LD (STRING_FLAG),A         ; $E8A6 32 90 03
                  LD A,(HL)                  ; $E8A9 7E
                  OR A                       ; $E8AA B7
                  RET                        ; $E8AB C9
FN_ASC:           LD BC,$E63F                ; $E8AC 01 3F E6
                  PUSH BC                    ; $E8AF C5
                  CALL L_E8A1                ; $E8B0 CD A1 E8
                  JP Z,ERR_FC                ; $E8B3 CA F6 DE
                  INC HL                     ; $E8B6 23
                  INC HL                     ; $E8B7 23
                  LD E,(HL)                  ; $E8B8 5E
                  INC HL                     ; $E8B9 23
                  LD D,(HL)                  ; $E8BA 56
                  LD A,(DE)                  ; $E8BB 1A
                  RET                        ; $E8BC C9
FN_CHR:           LD A,1                     ; $E8BD 3E 01
                  CALL L_E6E6                ; $E8BF CD E6 E6
                  CALL L_E99C                ; $E8C2 CD 9C E9
                  LD HL,($03A4)              ; $E8C5 2A A4 03
                  LD (HL),E                  ; $E8C8 73
                  POP BC                     ; $E8C9 C1
                  JP L_E714                  ; $E8CA C3 14 E7
FN_LEFT:          CALL STR_ARG               ; $E8CD CD 4F E9
                  XOR A                      ; $E8D0 AF
L_E8D1:           EX (SP),HL                 ; $E8D1 E3 <- $E903
                  LD C,A                     ; $E8D2 4F
                  PUSH HL                    ; $E8D3 E5
                  LD A,(HL)                  ; $E8D4 7E
                  CP B                       ; $E8D5 B8
                  JR C,$+4                   ; $E8D6 38 02 -> L_E8DA ($E8DA, entrada sobreposta)
                  LD A,B                     ; $E8D8 78
                  LD DE,14                   ; $E8D9 11 0E 00
                  PUSH BC                    ; $E8DC C5
                  CALL STR_ALLOC             ; $E8DD CD 4C E7
                  POP BC                     ; $E8E0 C1
                  POP HL                     ; $E8E1 E1
                  PUSH HL                    ; $E8E2 E5
                  INC HL                     ; $E8E3 23
                  INC HL                     ; $E8E4 23
                  LD B,(HL)                  ; $E8E5 46
                  INC HL                     ; $E8E6 23
                  LD H,(HL)                  ; $E8E7 66
                  LD L,B                     ; $E8E8 68
                  LD B,0                     ; $E8E9 06 00
                  ADD HL,BC                  ; $E8EB 09
                  LD B,H                     ; $E8EC 44
                  LD C,L                     ; $E8ED 4D
                  CALL STR_DESC_B            ; $E8EE CD E9 E6
                  LD L,A                     ; $E8F1 6F
                  CALL STR_COPY_B            ; $E8F2 CD 63 E8
                  POP DE                     ; $E8F5 D1
                  CALL L_E873                ; $E8F6 CD 73 E8
                  JP L_E714                  ; $E8F9 C3 14 E7
FN_RIGHT:         CALL STR_ARG               ; $E8FC CD 4F E9
                  POP DE                     ; $E8FF D1
                  PUSH DE                    ; $E900 D5
                  LD A,(DE)                  ; $E901 1A
                  SUB B                      ; $E902 90
                  JR L_E8D1                  ; $E903 18 CC
FN_MID:           EX DE,HL                   ; $E905 EB
                  LD A,(HL)                  ; $E906 7E
                  CALL L_E954                ; $E907 CD 54 E9
                  INC B                      ; $E90A 04
                  DEC B                      ; $E90B 05
                  JP Z,ERR_FC                ; $E90C CA F6 DE
                  PUSH BC                    ; $E90F C5
                  LD E,$FF                   ; $E910 1E FF
                  CP $29                     ; $E912 FE 29
                  JR Z,L_E91D                ; $E914 28 07
                  CALL SYNCHK                ; $E916 CD 11 DC
                  defb $2C                    ; $E919 byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $E91A CD 99 E9
L_E91D:           CALL SYNCHK                ; $E91D CD 11 DC <- $E914
                  defb $29                    ; $E920 byte inline ')' (consumido pelo CALL anterior)
                  POP AF                     ; $E921 F1
                  EX (SP),HL                 ; $E922 E3
                  LD BC,$E8D3                ; $E923 01 D3 E8
                  PUSH BC                    ; $E926 C5
                  DEC A                      ; $E927 3D
                  CP (HL)                    ; $E928 BE
                  LD B,0                     ; $E929 06 00
                  RET NC                     ; $E92B D0
                  LD C,A                     ; $E92C 4F
                  LD A,(HL)                  ; $E92D 7E
                  SUB C                      ; $E92E 91
                  CP E                       ; $E92F BB
                  LD B,A                     ; $E930 47
                  RET C                      ; $E931 D8
                  LD B,E                     ; $E932 43
                  RET                        ; $E933 C9
FN_VAL:           CALL L_E8A1                ; $E934 CD A1 E8
                  JP Z,FAC_ZERO              ; $E937 CA FD EA
                  LD E,A                     ; $E93A 5F
                  INC HL                     ; $E93B 23
                  INC HL                     ; $E93C 23
                  LD A,(HL)                  ; $E93D 7E
                  INC HL                     ; $E93E 23
                  LD H,(HL)                  ; $E93F 66
                  LD L,A                     ; $E940 6F
                  PUSH HL                    ; $E941 E5
                  ADD HL,DE                  ; $E942 19
                  LD B,(HL)                  ; $E943 46
                  LD (HL),D                  ; $E944 72
                  EX (SP),HL                 ; $E945 E3
                  PUSH BC                    ; $E946 C5
                  LD A,(HL)                  ; $E947 7E
                  CALL VEC_23                ; $E948 CD B5 00 [MC-1000A]
                  POP BC                     ; $E94B C1
                  POP HL                     ; $E94C E1
                  LD (HL),B                  ; $E94D 70
                  RET                        ; $E94E C9
STR_ARG:          EX DE,HL                   ; $E94F EB <- $E8CD,$E8FC
                  CALL SYNCHK                ; $E950 CD 11 DC
                  defb $29                    ; $E953 byte inline ')' (consumido pelo CALL anterior)
L_E954:           POP BC                     ; $E954 C1 <- $E907
                  POP DE                     ; $E955 D1
                  PUSH BC                    ; $E956 C5
                  LD B,E                     ; $E957 43
                  RET                        ; $E958 C9
FN_INP:           CALL L_E99C                ; $E959 CD 9C E9
                  LD ($033F),A               ; $E95C 32 3F 03
                  CALL $033E                 ; $E95F CD 3E 03
                  JP L_E63F                  ; $E962 C3 3F E6
CMD_OUT:          CALL GET_BYTE_A            ; $E965 CD 87 E9
                  JP $0306                   ; $E968 C3 06 03
CMD_WAIT:         CALL GET_BYTE_A            ; $E96B CD 87 E9
                  PUSH AF                    ; $E96E F5
                  LD E,0                     ; $E96F 1E 00
                  DEC HL                     ; $E971 2B
                  CALL CHRGET                ; $E972 CD A0 DD
                  JR Z,L_E97E                ; $E975 28 07
                  CALL SYNCHK                ; $E977 CD 11 DC
                  defb $2C                    ; $E97A byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $E97B CD 99 E9
L_E97E:           POP BC                     ; $E97E C1 <- $E975
L_E97F:           CALL $033E                 ; $E97F CD 3E 03 <- $E984
                  XOR E                      ; $E982 AB
                  AND B                      ; $E983 A0
                  JR Z,L_E97F                ; $E984 28 F9
                  RET                        ; $E986 C9
GET_BYTE_A:       CALL GET_BYTE              ; $E987 CD 99 E9 <- $E965,$E96B
                  LD ($033F),A               ; $E98A 32 3F 03
                  LD ($0307),A               ; $E98D 32 07 03
                  CALL SYNCHK                ; $E990 CD 11 DC
                  defb $2C                    ; $E993 byte inline ',' (consumido pelo CALL anterior)
                  JR GET_BYTE                ; $E994 18 03
L_E996:           CALL CHRGET                ; $E996 CD A0 DD <- $CF37,$D4F7,$E0F6
GET_BYTE:         CALL EVAL_NUMERIC          ; $E999 CD BC E2 <- $CF76,$CF7F,$CF89,$D034,$D049,$D066 +14
L_E99C:           CALL L_DEEA                ; $E99C CD EA DE <- $E8C2,$E959
                  LD A,D                     ; $E99F 7A
                  OR A                       ; $E9A0 B7
                  JP NZ,ERR_FC               ; $E9A1 C2 F6 DE
                  DEC HL                     ; $E9A4 2B
                  CALL CHRGET                ; $E9A5 CD A0 DD
                  LD A,E                     ; $E9A8 7B
                  RET                        ; $E9A9 C9
CMD_SAVE:         CP $2A                     ; $E9AA FE 2A
                  JR NZ,L_E9B4               ; $E9AC 20 06
                  LD B,1                     ; $E9AE 06 01
                  INC HL                     ; $E9B0 23
                  JP SAVE_STAR               ; $E9B1 C3 8A DE
L_E9B4:           CALL PARSE_FILENAME        ; $E9B4 CD E2 E9 <- $E9AC
                  PUSH HL                    ; $E9B7 E5
                  EX DE,HL                   ; $E9B8 EB
                  LD HL,(TXTTAB)             ; $E9B9 2A 49 03
                  LD (CAS_START),HL          ; $E9BC 22 FB 00
                  LD BC,$E9D7                ; $E9BF 01 D7 E9
                  PUSH BC                    ; $E9C2 C5
                  LD HL,(VARTAB)             ; $E9C3 2A B7 03
                  LD (CAS_END),HL            ; $E9C6 22 FD 00
                  EX DE,HL                   ; $E9C9 EB
                  DEC HL                     ; $E9CA 2B
L_E9CB:           INC HL                     ; $E9CB 23 <- $E9CE
                  LD A,(HL)                  ; $E9CC 7E
                  OR A                       ; $E9CD B7
                  JR NZ,L_E9CB               ; $E9CE 20 FB
                  LD (HL),13                 ; $E9D0 36 0D
                  LD B,6                     ; $E9D2 06 06
                  JP CAS_SAVE                ; $E9D4 C3 B7 C4
SAVE_RET:         POP HL                     ; $E9D7 E1
                  DEC HL                     ; $E9D8 2B
L_E9D9:           INC HL                     ; $E9D9 23 <- $E9DD
                  LD A,(HL)                  ; $E9DA 7E
                  CP 13                      ; $E9DB FE 0D
                  JR NZ,L_E9D9               ; $E9DD 20 FA
                  LD (HL),0                  ; $E9DF 36 00
                  RET                        ; $E9E1 C9
PARSE_FILENAME:   PUSH BC                    ; $E9E2 C5 <- $DE97,$E9B4,$EA2F
                  PUSH DE                    ; $E9E3 D5
                  LD B,5                     ; $E9E4 06 05
                  LD DE,$018D                ; $E9E6 11 8D 01
                  DEC HL                     ; $E9E9 2B
L_E9EA:           INC HL                     ; $E9EA 23 <- $E9EE
L_E9EB:           LD A,(HL)                  ; $E9EB 7E <- $EA04
                  CP $20                     ; $E9EC FE 20
                  JR Z,L_E9EA                ; $E9EE 28 FA
                  CP $5B                     ; $E9F0 FE 5B
                  JR NC,L_EA0C               ; $E9F2 30 18
                  CP $30                     ; $E9F4 FE 30
                  JR C,L_EA0C                ; $E9F6 38 14
                  CP $3A                     ; $E9F8 FE 3A
                  JR C,L_EA00                ; $E9FA 38 04
                  CP $41                     ; $E9FC FE 41
                  JR C,L_EA0C                ; $E9FE 38 0C
L_EA00:           LD (DE),A                  ; $EA00 12 <- $E9FA
                  INC HL                     ; $EA01 23
                  INC DE                     ; $EA02 13
                  DEC B                      ; $EA03 05
                  JR NZ,L_E9EB               ; $EA04 20 E5
L_EA06:           LD A,13                    ; $EA06 3E 0D <- $EA0D,$EA16
                  LD (DE),A                  ; $EA08 12
                  POP DE                     ; $EA09 D1
                  POP BC                     ; $EA0A C1
                  RET                        ; $EA0B C9
L_EA0C:           OR A                       ; $EA0C B7 <- $E9F2,$E9F6,$E9FE
                  JR NZ,L_EA06               ; $EA0D 20 F7
                  LD A,$20                   ; $EA0F 3E 20
L_EA11:           LD (DE),A                  ; $EA11 12 <- $EA14
                  INC DE                     ; $EA12 13
                  DEC B                      ; $EA13 05
                  JR NZ,L_EA11               ; $EA14 20 FB
                  JR L_EA06                  ; $EA16 18 EE

; =====================================================================
; $EA18  [MC-1000A] RESIDENTE CLEAR2 frag_wcstore (ex-entrada de erro morta): cauda do warm_cap
; =====================================================================
WC_STORE:         LD (MEMSIZ),HL             ; $EA18 22 92 03 <- $CC79,$DB34 [MC-1000A]
                  RET                        ; $EA1B C9 [MC-1000A]
        defb $D8                              ; $EA1C . (nao alcancado: sobra/codigo morto/dado)

; =====================================================================
; $EA1D  LOAD de programa e comparacao de nome; MATEMATICA FLOAT MBF32 (soma/sub/mul/div, LOG, SGN/ABS, conversoes, INT, PEEK/POKE, parser, impressao)
; =====================================================================
CMD_LOAD:         CP $2A                     ; $EA1D FE 2A
                  JR NZ,L_EA25               ; $EA1F 20 04
                  INC HL                     ; $EA21 23
                  JP LOAD_STAR               ; $EA22 C3 88 DE
L_EA25:           LD (FAC),HL                ; $EA25 22 BF 03 <- $EA1F
                  CALL CLEAR_PROGRAM         ; $EA28 CD A2 D9
                  LD HL,(FAC)                ; $EA2B 2A BF 03
                  LD A,(HL)                  ; $EA2E 7E
                  CALL PARSE_FILENAME        ; $EA2F CD E2 E9
L_EA32:           LD A,(HL)                  ; $EA32 7E <- $EA35
                  INC HL                     ; $EA33 23
                  OR A                       ; $EA34 B7
                  JR NZ,L_EA32               ; $EA35 20 FB
                  LD (HL),13                 ; $EA37 36 0D
                  LD B,6                     ; $EA39 06 06
                  LD HL,(TXTTAB)             ; $EA3B 2A 49 03
                  LD (CAS_START),HL          ; $EA3E 22 FB 00
LOAD_PROGRAM:     CALL CAS_LOAD_NAME         ; $EA41 CD 62 C1 <- $EA47,$EA4C
                  CALL CMP_FILENAME          ; $EA44 CD 6D EA
                  JR NZ,LOAD_PROGRAM         ; $EA47 20 F8
                  CALL CAS_LOAD_DATA         ; $EA49 CD 88 C1
                  JR NZ,LOAD_PROGRAM         ; $EA4C 20 F3
                  LD (VARTAB),HL             ; $EA4E 22 B7 03
                  CALL PRINT_CRLF            ; $EA51 CD C7 E0
                  LD HL,$D7EA                ; $EA54 21 EA D7
                  CALL PRINT_STR_ROM         ; $EA57 CD 34 E7
                  LD A,(FILNAM)              ; $EA5A 3A 8D 01
                  CP $20                     ; $EA5D FE 20
                  JP NZ,RENUMBER_LINKS       ; $EA5F C2 67 D9
                  LD A,1                     ; $EA62 3E 01
                  LD (AUTO_FLAG),A           ; $EA64 32 61 03
                  LD ($0344),A               ; $EA67 32 44 03
                  JP RENUMBER_LINKS          ; $EA6A C3 67 D9
CMP_FILENAME:     PUSH HL                    ; $EA6D E5 <- $CC4D,$DECF,$EA44
                  PUSH DE                    ; $EA6E D5
                  PUSH BC                    ; $EA6F C5
                  LD HL,$018D                ; $EA70 21 8D 01
                  LD DE,$017F                ; $EA73 11 7F 01
                  LD B,5                     ; $EA76 06 05
L_EA78:           LD A,(DE)                  ; $EA78 1A <- $EA83
                  CP (HL)                    ; $EA79 BE
                  JP NZ,L_EA85               ; $EA7A C2 85 EA
                  DEC B                      ; $EA7D 05
                  JP Z,L_EA85                ; $EA7E CA 85 EA
                  INC DE                     ; $EA81 13
                  INC HL                     ; $EA82 23
                  JR L_EA78                  ; $EA83 18 F3
L_EA85:           POP BC                     ; $EA85 C1 <- $EA7A,$EA7E
                  POP DE                     ; $EA86 D1
                  POP HL                     ; $EA87 E1
                  RET                        ; $EA88 C9
FAC_LOAD_CONST_A: LD HL,$EF66                ; $EA89 21 66 EF <- $EED0,$F101
FAC_SUB_CONST:    CALL FAC_STORE_HL          ; $EA8C CD 22 ED <- $EFF0,$F097,$F0D5,$F10F
                  JR FAC_ADD                 ; $EA8F 18 09
FAC_SUB:          CALL FAC_STORE_HL          ; $EA91 CD 22 ED <- $EBB0,$F0F7
                  LD HL,$D1C1                ; $EA94 21 C1 D1
SUB_CDE:          CALL L_ECFC                ; $EA97 CD FC EC <- $EFFA,$F0F1
FAC_ADD:          LD A,B                     ; $EA9A 78 <- $EA8F,$EBA4,$EBBF,$ECC8,$EE74,$F058
                  OR A                       ; $EA9B B7
                  RET Z                      ; $EA9C C8
                  LD A,(FAC_EXP)             ; $EA9D 3A C2 03
                  OR A                       ; $EAA0 B7
                  JP Z,BCDE_TO_FAC           ; $EAA1 CA 14 ED
                  SUB B                      ; $EAA4 90
                  JR NC,L_EAB3               ; $EAA5 30 0C
                  CPL                        ; $EAA7 2F
                  INC A                      ; $EAA8 3C
                  EX DE,HL                   ; $EAA9 EB
                  CALL PUSH_FAC              ; $EAAA CD 04 ED
                  EX DE,HL                   ; $EAAD EB
                  CALL BCDE_TO_FAC           ; $EAAE CD 14 ED
                  POP BC                     ; $EAB1 C1
                  POP DE                     ; $EAB2 D1
L_EAB3:           CP $19                     ; $EAB3 FE 19 <- $EAA5
                  RET NC                     ; $EAB5 D0
                  PUSH AF                    ; $EAB6 F5
                  CALL L_ED38                ; $EAB7 CD 38 ED
                  LD H,A                     ; $EABA 67
                  POP AF                     ; $EABB F1
                  CALL MANT_SHIFT            ; $EABC CD 5C EB
                  OR H                       ; $EABF B4
                  LD HL,$03BF                ; $EAC0 21 BF 03
                  JP P,L_EAD9                ; $EAC3 F2 D9 EA
                  CALL MANT_ADD              ; $EAC6 CD 3C EB
                  JP NC,L_EB1B               ; $EAC9 D2 1B EB
                  INC HL                     ; $EACC 23
                  INC (HL)                   ; $EACD 34
                  JP Z,ERR_OV_SE             ; $EACE CA 37 EB
                  LD L,1                     ; $EAD1 2E 01
                  CALL L_EB70                ; $EAD3 CD 70 EB
                  JP L_EB1B                  ; $EAD6 C3 1B EB
L_EAD9:           XOR A                      ; $EAD9 AF <- $EAC3
                  SUB B                      ; $EADA 90
                  LD B,A                     ; $EADB 47
                  LD A,(HL)                  ; $EADC 7E
                  SBC A,E                    ; $EADD 9B
                  LD E,A                     ; $EADE 5F
                  INC HL                     ; $EADF 23
                  LD A,(HL)                  ; $EAE0 7E
                  SBC A,D                    ; $EAE1 9A
                  LD D,A                     ; $EAE2 57
                  INC HL                     ; $EAE3 23
                  LD A,(HL)                  ; $EAE4 7E
                  SBC A,C                    ; $EAE5 99
                  LD C,A                     ; $EAE6 4F
FAC_NORM:         CALL C,MANT_NEG            ; $EAE7 DC 48 EB <- $ECF5,$EDB9
L_EAEA:           LD L,B                     ; $EAEA 68 <- $F0B5
                  LD H,E                     ; $EAEB 63
                  XOR A                      ; $EAEC AF
L_EAED:           LD B,A                     ; $EAED 47 <- $EAFB
                  LD A,C                     ; $EAEE 79
                  OR A                       ; $EAEF B7
                  JR NZ,L_EB0A               ; $EAF0 20 18
                  LD C,D                     ; $EAF2 4A
                  LD D,H                     ; $EAF3 54
                  LD H,L                     ; $EAF4 65
                  LD L,A                     ; $EAF5 6F
                  LD A,B                     ; $EAF6 78
                  SUB 8                      ; $EAF7 D6 08
                  CP $E0                     ; $EAF9 FE E0
                  JR NZ,L_EAED               ; $EAFB 20 F0
FAC_ZERO:         XOR A                      ; $EAFD AF <- $E937,$EB18,$ECB6,$EDF9
L_EAFE:           LD (FAC_EXP),A             ; $EAFE 32 C2 03 <- $EF9A
                  RET                        ; $EB01 C9
L_EB02:           DEC B                      ; $EB02 05 <- $EB0A
                  ADD HL,HL                  ; $EB03 29
                  LD A,D                     ; $EB04 7A
                  RLA                        ; $EB05 17
                  LD D,A                     ; $EB06 57
                  LD A,C                     ; $EB07 79
                  ADC A,A                    ; $EB08 8F
                  LD C,A                     ; $EB09 4F
L_EB0A:           JP P,L_EB02                ; $EB0A F2 02 EB <- $EAF0
                  LD A,B                     ; $EB0D 78
                  LD E,H                     ; $EB0E 5C
                  LD B,L                     ; $EB0F 45
                  OR A                       ; $EB10 B7
                  JR Z,L_EB1B                ; $EB11 28 08
                  LD HL,$03C2                ; $EB13 21 C2 03
                  ADD A,(HL)                 ; $EB16 86
                  LD (HL),A                  ; $EB17 77
                  JR NC,FAC_ZERO             ; $EB18 30 E3
                  RET Z                      ; $EB1A C8
L_EB1B:           LD A,B                     ; $EB1B 78 <- $EAC9,$EAD6,$EB11
L_EB1C:           LD HL,$03C2                ; $EB1C 21 C2 03 <- $EC6A
                  OR A                       ; $EB1F B7
                  CALL M,L_EB2D              ; $EB20 FC 2D EB
                  LD B,(HL)                  ; $EB23 46
                  INC HL                     ; $EB24 23
                  LD A,(HL)                  ; $EB25 7E
                  AND $80                    ; $EB26 E6 80
                  XOR C                      ; $EB28 A9
                  LD C,A                     ; $EB29 4F
                  JP BCDE_TO_FAC             ; $EB2A C3 14 ED
L_EB2D:           INC E                      ; $EB2D 1C <- $EB20,$ED94
                  RET NZ                     ; $EB2E C0
                  INC D                      ; $EB2F 14
                  RET NZ                     ; $EB30 C0
                  INC C                      ; $EB31 0C
                  RET NZ                     ; $EB32 C0
                  LD C,$80                   ; $EB33 0E 80
                  INC (HL)                   ; $EB35 34
                  RET NZ                     ; $EB36 C0
ERR_OV_SE:        LD E,10                    ; $EB37 1E 0A <- $EACE,$EC8F,$ECB9,$ECC4,$ECD0
                  JP ERROR_HANDLER           ; $EB39 C3 56 D8
MANT_ADD:         LD A,(HL)                  ; $EB3C 7E <- $EAC6,$EF1A
                  ADD A,E                    ; $EB3D 83
                  LD E,A                     ; $EB3E 5F
                  INC HL                     ; $EB3F 23
                  LD A,(HL)                  ; $EB40 7E
                  ADC A,D                    ; $EB41 8A
                  LD D,A                     ; $EB42 57
                  INC HL                     ; $EB43 23
                  LD A,(HL)                  ; $EB44 7E
                  ADC A,C                    ; $EB45 89
                  LD C,A                     ; $EB46 4F
                  RET                        ; $EB47 C9
MANT_NEG:         LD HL,$03C3                ; $EB48 21 C3 03 <- $EAE7,$ED99
                  LD A,(HL)                  ; $EB4B 7E
                  CPL                        ; $EB4C 2F
                  LD (HL),A                  ; $EB4D 77
                  XOR A                      ; $EB4E AF
                  LD L,A                     ; $EB4F 6F
                  SUB B                      ; $EB50 90
                  LD B,A                     ; $EB51 47
                  LD A,L                     ; $EB52 7D
                  SBC A,E                    ; $EB53 9B
                  LD E,A                     ; $EB54 5F
                  LD A,L                     ; $EB55 7D
                  SBC A,D                    ; $EB56 9A
                  LD D,A                     ; $EB57 57
                  LD A,L                     ; $EB58 7D
                  SBC A,C                    ; $EB59 99
                  LD C,A                     ; $EB5A 4F
                  RET                        ; $EB5B C9
MANT_SHIFT:       LD B,0                     ; $EB5C 06 00 <- $EABC,$ED8F
L_EB5E:           SUB 8                      ; $EB5E D6 08 <- $EB67
                  JR C,L_EB69                ; $EB60 38 07
                  LD B,E                     ; $EB62 43
                  LD E,D                     ; $EB63 5A
                  LD D,C                     ; $EB64 51
                  LD C,0                     ; $EB65 0E 00
                  JR L_EB5E                  ; $EB67 18 F5
L_EB69:           ADD A,9                    ; $EB69 C6 09 <- $EB60
                  LD L,A                     ; $EB6B 6F
L_EB6C:           XOR A                      ; $EB6C AF <- $EB7B
                  DEC L                      ; $EB6D 2D
                  RET Z                      ; $EB6E C8
                  LD A,C                     ; $EB6F 79
L_EB70:           RRA                        ; $EB70 1F <- $EAD3
                  LD C,A                     ; $EB71 4F
                  LD A,D                     ; $EB72 7A
                  RRA                        ; $EB73 1F
                  LD D,A                     ; $EB74 57
                  LD A,E                     ; $EB75 7B
                  RRA                        ; $EB76 1F
                  LD E,A                     ; $EB77 5F
                  LD A,B                     ; $EB78 78
                  RRA                        ; $EB79 1F
                  LD B,A                     ; $EB7A 47
                  JR L_EB6C                  ; $EB7B 18 EF
; --- dados $EB7D-$EB8D: constantes float MBF32 (LOG) ---
        defb $00,$00,$00,$81,$03,$AA,$56,$19  ; $EB7D ......V.
        defb $80,$F1,$22,$76,$80,$45,$AA,$38  ; $EB85 .."v.E.8
        defb $82                              ; $EB8D .
FN_LOG:           CALL FAC_SIGN_TEST         ; $EB8E CD D3 EC <- $EFC6
                  OR A                       ; $EB91 B7
                  JP PE,ERR_FC               ; $EB92 EA F6 DE
                  LD HL,$03C2                ; $EB95 21 C2 03
                  LD A,(HL)                  ; $EB98 7E
                  LD BC,$8035                ; $EB99 01 35 80
                  LD DE,$04F3                ; $EB9C 11 F3 04
                  SUB B                      ; $EB9F 90
                  PUSH AF                    ; $EBA0 F5
                  LD (HL),B                  ; $EBA1 70
                  PUSH DE                    ; $EBA2 D5
                  PUSH BC                    ; $EBA3 C5
                  CALL FAC_ADD               ; $EBA4 CD 9A EA
                  POP BC                     ; $EBA7 C1
                  POP DE                     ; $EBA8 D1
                  INC B                      ; $EBA9 04
                  CALL FAC_DIV               ; $EBAA CD 2D EC
                  LD HL,$EB7D                ; $EBAD 21 7D EB
                  CALL FAC_SUB               ; $EBB0 CD 91 EA
                  LD HL,$EB81                ; $EBB3 21 81 EB
                  CALL EXP_SERIES            ; $EBB6 CD 2F F0
                  LD BC,$8080                ; $EBB9 01 80 80
                  LD DE,0                    ; $EBBC 11 00 00
                  CALL FAC_ADD               ; $EBBF CD 9A EA
                  POP AF                     ; $EBC2 F1
                  CALL L_EE6C                ; $EBC3 CD 6C EE
L_EBC6:           LD BC,$8031                ; $EBC6 01 31 80 <- $EFF3
                  LD DE,$7218                ; $EBC9 11 18 72
                  LD HL,$D1C1                ; $EBCC 21 C1 D1
FAC_MUL:          CALL FAC_SIGN_TEST         ; $EBCF CD D3 EC <- $EFCB,$EFD7,$F00B,$F03A,$F050,$F07F
                  RET Z                      ; $EBD2 C8
                  LD L,0                     ; $EBD3 2E 00
                  CALL L_EC92                ; $EBD5 CD 92 EC
                  LD A,C                     ; $EBD8 79
                  LD ($03D1),A               ; $EBD9 32 D1 03
                  EX DE,HL                   ; $EBDC EB
                  LD ($03D2),HL              ; $EBDD 22 D2 03
                  LD BC,0                    ; $EBE0 01 00 00
                  LD D,B                     ; $EBE3 50
                  LD E,B                     ; $EBE4 58
                  LD HL,$EAEA                ; $EBE5 21 EA EA
                  PUSH HL                    ; $EBE8 E5
                  LD HL,$EBF1                ; $EBE9 21 F1 EB
                  PUSH HL                    ; $EBEC E5
                  PUSH HL                    ; $EBED E5
                  LD HL,$03BF                ; $EBEE 21 BF 03
                  LD A,(HL)                  ; $EBF1 7E
                  INC HL                     ; $EBF2 23
                  OR A                       ; $EBF3 B7
                  JR Z,L_EC1A                ; $EBF4 28 24
                  PUSH HL                    ; $EBF6 E5
                  LD L,8                     ; $EBF7 2E 08
L_EBF9:           RRA                        ; $EBF9 1F <- $EC16
                  LD H,A                     ; $EBFA 67
                  LD A,C                     ; $EBFB 79
                  JR NC,L_EC09               ; $EBFC 30 0B
                  PUSH HL                    ; $EBFE E5
                  LD HL,($03D2)              ; $EBFF 2A D2 03
                  ADD HL,DE                  ; $EC02 19
                  EX DE,HL                   ; $EC03 EB
                  POP HL                     ; $EC04 E1
                  LD A,($03D1)               ; $EC05 3A D1 03
                  ADC A,C                    ; $EC08 89
L_EC09:           RRA                        ; $EC09 1F <- $EBFC
                  LD C,A                     ; $EC0A 4F
                  LD A,D                     ; $EC0B 7A
                  RRA                        ; $EC0C 1F
                  LD D,A                     ; $EC0D 57
                  LD A,E                     ; $EC0E 7B
                  RRA                        ; $EC0F 1F
                  LD E,A                     ; $EC10 5F
                  LD A,B                     ; $EC11 78
                  RRA                        ; $EC12 1F
                  LD B,A                     ; $EC13 47
                  DEC L                      ; $EC14 2D
                  LD A,H                     ; $EC15 7C
                  JR NZ,L_EBF9               ; $EC16 20 E1
L_EC18:           POP HL                     ; $EC18 E1 <- $E578,$ECA6
                  RET                        ; $EC19 C9
L_EC1A:           LD B,E                     ; $EC1A 43 <- $EBF4
                  LD E,D                     ; $EC1B 5A
                  LD D,C                     ; $EC1C 51
                  LD C,A                     ; $EC1D 4F
                  RET                        ; $EC1E C9
L_EC1F:           CALL PUSH_FAC              ; $EC1F CD 04 ED <- $EE3F,$EEC7
                  LD BC,$8420                ; $EC22 01 20 84
                  LD DE,0                    ; $EC25 11 00 00
                  CALL BCDE_TO_FAC           ; $EC28 CD 14 ED
OP_DIV_F:         POP BC                     ; $EC2B C1 <- $F14B
                  POP DE                     ; $EC2C D1
FAC_DIV:          CALL FAC_SIGN_TEST         ; $EC2D CD D3 EC <- $EBAA,$F0E6,$F163
                  JP Z,L_D84B                ; $EC30 CA 4B D8
                  LD L,$FF                   ; $EC33 2E FF
                  CALL L_EC92                ; $EC35 CD 92 EC
                  INC (HL)                   ; $EC38 34
                  INC (HL)                   ; $EC39 34
                  DEC HL                     ; $EC3A 2B
                  LD A,(HL)                  ; $EC3B 7E
                  LD ($0312),A               ; $EC3C 32 12 03
                  DEC HL                     ; $EC3F 2B
                  LD A,(HL)                  ; $EC40 7E
                  LD ($030E),A               ; $EC41 32 0E 03
                  DEC HL                     ; $EC44 2B
                  LD A,(HL)                  ; $EC45 7E
                  LD ($030A),A               ; $EC46 32 0A 03
                  LD B,C                     ; $EC49 41
                  EX DE,HL                   ; $EC4A EB
                  XOR A                      ; $EC4B AF
                  LD C,A                     ; $EC4C 4F
                  LD D,A                     ; $EC4D 57
                  LD E,A                     ; $EC4E 5F
                  LD ($0315),A               ; $EC4F 32 15 03
L_EC52:           PUSH HL                    ; $EC52 E5 <- $EC85,$EC8D
                  PUSH BC                    ; $EC53 C5
                  LD A,L                     ; $EC54 7D
                  CALL $0309                 ; $EC55 CD 09 03
                  SBC A,0                    ; $EC58 DE 00
                  CCF                        ; $EC5A 3F
                  JR NC,$+9                  ; $EC5B 30 07 -> L_EC64 ($EC64, entrada sobreposta)
                  LD ($0315),A               ; $EC5D 32 15 03
                  POP AF                     ; $EC60 F1
                  POP AF                     ; $EC61 F1
                  SCF                        ; $EC62 37
                  JP NC,L_E1C1               ; $EC63 D2 C1 E1
                  LD A,C                     ; $EC66 79
                  INC A                      ; $EC67 3C
                  DEC A                      ; $EC68 3D
                  RRA                        ; $EC69 1F
                  JP M,L_EB1C                ; $EC6A FA 1C EB
                  RLA                        ; $EC6D 17
                  LD A,E                     ; $EC6E 7B
                  RLA                        ; $EC6F 17
                  LD E,A                     ; $EC70 5F
                  LD A,D                     ; $EC71 7A
                  RLA                        ; $EC72 17
                  LD D,A                     ; $EC73 57
                  LD A,C                     ; $EC74 79
                  RLA                        ; $EC75 17
                  LD C,A                     ; $EC76 4F
                  ADD HL,HL                  ; $EC77 29
                  LD A,B                     ; $EC78 78
                  RLA                        ; $EC79 17
                  LD B,A                     ; $EC7A 47
                  LD A,($0315)               ; $EC7B 3A 15 03
                  RLA                        ; $EC7E 17
                  LD ($0315),A               ; $EC7F 32 15 03
                  LD A,C                     ; $EC82 79
                  OR D                       ; $EC83 B2
                  OR E                       ; $EC84 B3
                  JR NZ,L_EC52               ; $EC85 20 CB
                  PUSH HL                    ; $EC87 E5
                  LD HL,$03C2                ; $EC88 21 C2 03
                  DEC (HL)                   ; $EC8B 35
                  POP HL                     ; $EC8C E1
                  JR NZ,L_EC52               ; $EC8D 20 C3
                  JP ERR_OV_SE               ; $EC8F C3 37 EB
L_EC92:           LD A,B                     ; $EC92 78 <- $EBD5,$EC35
                  OR A                       ; $EC93 B7
                  JR Z,L_ECB5                ; $EC94 28 1F
                  LD A,L                     ; $EC96 7D
                  LD HL,$03C2                ; $EC97 21 C2 03
                  XOR (HL)                   ; $EC9A AE
                  ADD A,B                    ; $EC9B 80
                  LD B,A                     ; $EC9C 47
                  RRA                        ; $EC9D 1F
                  XOR B                      ; $EC9E A8
                  LD A,B                     ; $EC9F 78
                  JP P,L_ECB4                ; $ECA0 F2 B4 EC
                  ADD A,$80                  ; $ECA3 C6 80
                  LD (HL),A                  ; $ECA5 77
                  JP Z,L_EC18                ; $ECA6 CA 18 EC
                  CALL L_ED38                ; $ECA9 CD 38 ED
                  LD (HL),A                  ; $ECAC 77
                  DEC HL                     ; $ECAD 2B
                  RET                        ; $ECAE C9
L_ECAF:           CALL FAC_SIGN_TEST         ; $ECAF CD D3 EC <- $EFDF,$EFE9
                  CPL                        ; $ECB2 2F
                  POP HL                     ; $ECB3 E1
L_ECB4:           OR A                       ; $ECB4 B7 <- $ECA0
L_ECB5:           POP HL                     ; $ECB5 E1 <- $EC94
                  JP P,FAC_ZERO              ; $ECB6 F2 FD EA
                  JP ERR_OV_SE               ; $ECB9 C3 37 EB
L_ECBC:           CALL FAC_LOAD_HL           ; $ECBC CD 1F ED <- $EE4F,$EE5D
                  LD A,B                     ; $ECBF 78
                  OR A                       ; $ECC0 B7
                  RET Z                      ; $ECC1 C8
                  ADD A,2                    ; $ECC2 C6 02
                  JP C,ERR_OV_SE             ; $ECC4 DA 37 EB
                  LD B,A                     ; $ECC7 47
                  CALL FAC_ADD               ; $ECC8 CD 9A EA
                  LD HL,$03C2                ; $ECCB 21 C2 03
                  INC (HL)                   ; $ECCE 34
                  RET NZ                     ; $ECCF C0
                  JP ERR_OV_SE               ; $ECD0 C3 37 EB
FAC_SIGN_TEST:    LD A,(FAC_EXP)             ; $ECD3 3A C2 03 <- $DD3D,$DEEA,$E05A,$EB8E,$EBCF,$EC2D +11
                  OR A                       ; $ECD6 B7
                  RET Z                      ; $ECD7 C8
                  LD A,($03C1)               ; $ECD8 3A C1 03
                  CP $2F                     ; $ECDB FE 2F
                  RLA                        ; $ECDD 17
L_ECDE:           SBC A,A                    ; $ECDE 9F <- $E452
                  RET NZ                     ; $ECDF C0
                  INC A                      ; $ECE0 3C
                  RET                        ; $ECE1 C9
FN_SGN:           CALL FAC_SIGN_TEST         ; $ECE2 CD D3 EC
L_ECE5:           LD B,$88                   ; $ECE5 06 88 <- $E45C,$EE6F
                  LD DE,0                    ; $ECE7 11 00 00
INT16_TO_FAC:     LD HL,$03C2                ; $ECEA 21 C2 03 <- $E62C,$E639,$EE8F
                  LD C,A                     ; $ECED 4F
                  LD (HL),B                  ; $ECEE 70
                  LD B,0                     ; $ECEF 06 00
                  INC HL                     ; $ECF1 23
                  LD (HL),$80                ; $ECF2 36 80
                  RLA                        ; $ECF4 17
                  JP FAC_NORM                ; $ECF5 C3 E7 EA
FN_ABS:           CALL FAC_SIGN_TEST         ; $ECF8 CD D3 EC
                  RET P                      ; $ECFB F0
L_ECFC:           LD HL,$03C1                ; $ECFC 21 C1 03 <- $E38A,$EA97,$EE48,$EEAB,$EFC1,$EFFD +3
                  LD A,(HL)                  ; $ECFF 7E
                  XOR $80                    ; $ED00 EE 80
                  LD (HL),A                  ; $ED02 77
                  RET                        ; $ED03 C9
PUSH_FAC:         EX DE,HL                   ; $ED04 EB <- $E334,$EAAA,$EC1F,$EE6C,$EF81,$EFCE +6
                  LD HL,(FAC)                ; $ED05 2A BF 03
                  EX (SP),HL                 ; $ED08 E3
                  PUSH HL                    ; $ED09 E5
                  LD HL,($03C1)              ; $ED0A 2A C1 03
                  EX (SP),HL                 ; $ED0D E3
                  PUSH HL                    ; $ED0E E5
                  EX DE,HL                   ; $ED0F EB
                  RET                        ; $ED10 C9
FAC_TO_BCDE:      CALL FAC_STORE_HL          ; $ED11 CD 22 ED <- $E39E,$EF87,$F043,$F06A
BCDE_TO_FAC:      EX DE,HL                   ; $ED14 EB <- $E3E7,$EAA1,$EAAE,$EB2A,$EC28,$EED7 +3
                  LD (FAC),HL                ; $ED15 22 BF 03
                  LD H,B                     ; $ED18 60
                  LD L,C                     ; $ED19 69
                  LD ($03C1),HL              ; $ED1A 22 C1 03
                  EX DE,HL                   ; $ED1D EB
                  RET                        ; $ED1E C9
FAC_LOAD_HL:      LD HL,$03BF                ; $ED1F 21 BF 03 <- $DD21,$DD3A,$ECBC,$ED81,$EF04,$EFA2 +2
FAC_STORE_HL:     LD E,(HL)                  ; $ED22 5E <- $E294,$E29E,$E438,$E73A,$EA8C,$EA91 +3
                  INC HL                     ; $ED23 23
                  LD D,(HL)                  ; $ED24 56
                  INC HL                     ; $ED25 23
                  LD C,(HL)                  ; $ED26 4E
                  INC HL                     ; $ED27 23
                  LD B,(HL)                  ; $ED28 46
L_ED29:           INC HL                     ; $ED29 23 <- $EEFE,$EF34
                  RET                        ; $ED2A C9
FAC_STORE_VAR:    LD DE,$03BF                ; $ED2B 11 BF 03 <- $E028,$F0BB
L_ED2E:           LD B,4                     ; $ED2E 06 04 <- $E022,$E722
L_ED30:           LD A,(DE)                  ; $ED30 1A <- $ED35
                  LD (HL),A                  ; $ED31 77
                  INC DE                     ; $ED32 13
                  INC HL                     ; $ED33 23
                  DEC B                      ; $ED34 05
                  JR NZ,L_ED30               ; $ED35 20 F9
                  RET                        ; $ED37 C9
L_ED38:           LD HL,$03C1                ; $ED38 21 C1 03 <- $EAB7,$ECA9,$ED84
                  LD A,(HL)                  ; $ED3B 7E
                  RLCA                       ; $ED3C 07
                  SCF                        ; $ED3D 37
                  RRA                        ; $ED3E 1F
                  LD (HL),A                  ; $ED3F 77
                  CCF                        ; $ED40 3F
                  RRA                        ; $ED41 1F
                  INC HL                     ; $ED42 23
                  INC HL                     ; $ED43 23
                  LD (HL),A                  ; $ED44 77
                  LD A,C                     ; $ED45 79
                  RLCA                       ; $ED46 07
                  SCF                        ; $ED47 37
                  RRA                        ; $ED48 1F
                  LD C,A                     ; $ED49 4F
                  RRA                        ; $ED4A 1F
                  XOR (HL)                   ; $ED4B AE
                  RET                        ; $ED4C C9
FAC_CMP:          LD A,B                     ; $ED4D 78 <- $E298,$E421,$EEB9,$EF5D,$EFB0
                  OR A                       ; $ED4E B7
                  JP Z,FAC_SIGN_TEST         ; $ED4F CA D3 EC
                  LD HL,$ECDC                ; $ED52 21 DC EC
                  PUSH HL                    ; $ED55 E5
                  CALL FAC_SIGN_TEST         ; $ED56 CD D3 EC
                  LD A,C                     ; $ED59 79
                  RET Z                      ; $ED5A C8
                  LD HL,$03C1                ; $ED5B 21 C1 03
                  XOR (HL)                   ; $ED5E AE
                  LD A,C                     ; $ED5F 79
                  RET M                      ; $ED60 F8
                  CALL L_ED67                ; $ED61 CD 67 ED
                  RRA                        ; $ED64 1F
                  XOR C                      ; $ED65 A9
                  RET                        ; $ED66 C9
L_ED67:           INC HL                     ; $ED67 23 <- $ED61
                  LD A,B                     ; $ED68 78
                  CP (HL)                    ; $ED69 BE
                  RET NZ                     ; $ED6A C0
                  DEC HL                     ; $ED6B 2B
                  LD A,C                     ; $ED6C 79
                  CP (HL)                    ; $ED6D BE
                  RET NZ                     ; $ED6E C0
                  DEC HL                     ; $ED6F 2B
                  LD A,D                     ; $ED70 7A
                  CP (HL)                    ; $ED71 BE
                  RET NZ                     ; $ED72 C0
                  DEC HL                     ; $ED73 2B
                  LD A,E                     ; $ED74 7B
                  SUB (HL)                   ; $ED75 96
                  RET NZ                     ; $ED76 C0
                  POP HL                     ; $ED77 E1
                  POP HL                     ; $ED78 E1
                  RET                        ; $ED79 C9
FAC_TO_INT16:     LD B,A                     ; $ED7A 47 <- $DEF3,$EDB0,$EED4
                  LD C,A                     ; $ED7B 4F
                  LD D,A                     ; $ED7C 57
                  LD E,A                     ; $ED7D 5F
                  OR A                       ; $ED7E B7
                  RET Z                      ; $ED7F C8
                  PUSH HL                    ; $ED80 E5
                  CALL FAC_LOAD_HL           ; $ED81 CD 1F ED
                  CALL L_ED38                ; $ED84 CD 38 ED
                  XOR (HL)                   ; $ED87 AE
                  LD H,A                     ; $ED88 67
                  CALL M,L_ED9E              ; $ED89 FC 9E ED
                  LD A,$98                   ; $ED8C 3E 98
                  SUB B                      ; $ED8E 90
                  CALL MANT_SHIFT            ; $ED8F CD 5C EB
                  LD A,H                     ; $ED92 7C
                  RLA                        ; $ED93 17
                  CALL C,L_EB2D              ; $ED94 DC 2D EB
                  LD B,0                     ; $ED97 06 00
                  CALL C,MANT_NEG            ; $ED99 DC 48 EB
                  POP HL                     ; $ED9C E1
                  RET                        ; $ED9D C9
L_ED9E:           DEC DE                     ; $ED9E 1B <- $ED89
                  LD A,D                     ; $ED9F 7A
                  AND E                      ; $EDA0 A3
                  INC A                      ; $EDA1 3C
                  RET NZ                     ; $EDA2 C0
                  DEC BC                     ; $EDA3 0B
                  RET                        ; $EDA4 C9
FN_INT:           LD HL,$03C2                ; $EDA5 21 C2 03 <- $EFAA,$EFE2,$F0EC
                  LD A,(HL)                  ; $EDA8 7E
                  CP $98                     ; $EDA9 FE 98
                  LD A,(FAC)                 ; $EDAB 3A BF 03
                  RET NC                     ; $EDAE D0
                  LD A,(HL)                  ; $EDAF 7E
                  CALL FAC_TO_INT16          ; $EDB0 CD 7A ED
                  LD (HL),$98                ; $EDB3 36 98
                  LD A,E                     ; $EDB5 7B
                  PUSH AF                    ; $EDB6 F5
                  LD A,C                     ; $EDB7 79
                  RLA                        ; $EDB8 17
                  CALL FAC_NORM              ; $EDB9 CD E7 EA
                  POP AF                     ; $EDBC F1
                  RET                        ; $EDBD C9
FAC_MUL10:        LD HL,0                    ; $EDBE 21 00 00 <- $E5AC,$E5F1
                  LD A,B                     ; $EDC1 78
                  OR C                       ; $EDC2 B1
                  RET Z                      ; $EDC3 C8
                  LD A,$10                   ; $EDC4 3E 10
L_EDC6:           ADD HL,HL                  ; $EDC6 29 <- $EDD4
                  JP C,L_E57F                ; $EDC7 DA 7F E5
                  EX DE,HL                   ; $EDCA EB
                  ADD HL,HL                  ; $EDCB 29
                  EX DE,HL                   ; $EDCC EB
                  JR NC,L_EDD3               ; $EDCD 30 04
                  ADD HL,BC                  ; $EDCF 09
                  JP C,L_E57F                ; $EDD0 DA 7F E5
L_EDD3:           DEC A                      ; $EDD3 3D <- $EDCD
                  JR NZ,L_EDC6               ; $EDD4 20 F0
                  RET                        ; $EDD6 C9
FN_PEEK:          CALL FAC_TO_INT            ; $EDD7 CD F0 DE
                  LD A,(DE)                  ; $EDDA 1A
                  JP L_E63F                  ; $EDDB C3 3F E6
CMD_POKE:         CALL EVAL_NUMERIC          ; $EDDE CD BC E2
                  CALL FAC_TO_INT            ; $EDE1 CD F0 DE
                  PUSH DE                    ; $EDE4 D5
                  CALL SYNCHK                ; $EDE5 CD 11 DC
                  defb $2C                    ; $EDE8 byte inline ',' (consumido pelo CALL anterior)
                  CALL GET_BYTE              ; $EDE9 CD 99 E9
                  POP DE                     ; $EDEC D1
                  LD (DE),A                  ; $EDED 12
                  RET                        ; $EDEE C9
PARSE_NUMBER:     CP $2D                     ; $EDEF FE 2D
                  PUSH AF                    ; $EDF1 F5
                  JR Z,L_EDF9                ; $EDF2 28 05
                  CP $2B                     ; $EDF4 FE 2B
                  JR Z,L_EDF9                ; $EDF6 28 01
                  DEC HL                     ; $EDF8 2B
L_EDF9:           CALL FAC_ZERO              ; $EDF9 CD FD EA <- $EDF2,$EDF6
                  LD B,A                     ; $EDFC 47
                  LD D,A                     ; $EDFD 57
                  LD E,A                     ; $EDFE 5F
                  CPL                        ; $EDFF 2F
                  LD C,A                     ; $EE00 4F
L_EE01:           CALL CHRGET                ; $EE01 CD A0 DD <- $EE33,$EE69
                  JR C,L_EE55                ; $EE04 38 4F
                  CP $2E                     ; $EE06 FE 2E
                  JR Z,L_EE32                ; $EE08 28 28
                  CP $45                     ; $EE0A FE 45
                  JR NZ,L_EE35               ; $EE0C 20 27
                  CALL CHRGET                ; $EE0E CD A0 DD
                  PUSH HL                    ; $EE11 E5
                  LD HL,$EE26                ; $EE12 21 26 EE
                  EX (SP),HL                 ; $EE15 E3
                  DEC D                      ; $EE16 15
                  CP $BF                     ; $EE17 FE BF
                  RET Z                      ; $EE19 C8
                  CP $2D                     ; $EE1A FE 2D
                  RET Z                      ; $EE1C C8
                  INC D                      ; $EE1D 14
                  CP $2B                     ; $EE1E FE 2B
                  RET Z                      ; $EE20 C8
                  CP $BE                     ; $EE21 FE BE
                  RET Z                      ; $EE23 C8
                  POP AF                     ; $EE24 F1
                  DEC HL                     ; $EE25 2B
L_EE26:           CALL CHRGET                ; $EE26 CD A0 DD <- $EE80,$FED4,$FEFE
                  JR C,L_EE77                ; $EE29 38 4C
                  JP fin_exp_end             ; $EE2B C3 01 FF [MC-1000A]
; --- codigo orfao/morto em $EE2E (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  XOR A                      ; $EE2E AF
                  SUB E                      ; $EE2F 93
                  LD E,A                     ; $EE30 5F
                  INC C                      ; $EE31 0C
L_EE32:           INC C                      ; $EE32 0C <- $EE08
                  JR Z,L_EE01                ; $EE33 28 CC
L_EE35:           JP fin_net                 ; $EE35 C3 21 FF <- $EE0C,$FF06 [MC-1000A]
L_EE38:           CALL P,PRINT_INT_A         ; $EE38 F4 4D EE <- $EE44,$FF18,$FF1E,$FF2F,$FF3B
                  JP P,L_EE44                ; $EE3B F2 44 EE
                  PUSH AF                    ; $EE3E F5
                  CALL L_EC1F                ; $EE3F CD 1F EC
                  POP AF                     ; $EE42 F1
                  INC A                      ; $EE43 3C
L_EE44:           JR NZ,L_EE38               ; $EE44 20 F2 <- $EE3B
                  POP DE                     ; $EE46 D1
                  POP AF                     ; $EE47 F1
                  CALL Z,L_ECFC              ; $EE48 CC FC EC
                  EX DE,HL                   ; $EE4B EB
                  RET                        ; $EE4C C9
PRINT_INT_A:      RET Z                      ; $EE4D C8 <- $EE38
L_EE4E:           PUSH AF                    ; $EE4E F5 <- $EEC1
                  CALL L_ECBC                ; $EE4F CD BC EC
                  POP AF                     ; $EE52 F1
                  DEC A                      ; $EE53 3D
                  RET                        ; $EE54 C9
L_EE55:           PUSH DE                    ; $EE55 D5 <- $EE04
                  LD D,A                     ; $EE56 57
                  JP fin_frac_sat            ; $EE57 C3 3E FF [MC-1000A]
L_EE5A:           PUSH BC                    ; $EE5A C5 <- $FF49,$FF50
                  PUSH HL                    ; $EE5B E5
                  PUSH DE                    ; $EE5C D5
                  CALL L_ECBC                ; $EE5D CD BC EC
                  POP AF                     ; $EE60 F1
                  SUB $30                    ; $EE61 D6 30
                  CALL L_EE6C                ; $EE63 CD 6C EE
                  POP HL                     ; $EE66 E1
                  POP BC                     ; $EE67 C1
                  POP DE                     ; $EE68 D1
                  JP L_EE01                  ; $EE69 C3 01 EE
L_EE6C:           CALL PUSH_FAC              ; $EE6C CD 04 ED <- $EBC3,$EE63
                  CALL L_ECE5                ; $EE6F CD E5 EC
OP_ADD_F:         POP BC                     ; $EE72 C1
                  POP DE                     ; $EE73 D1
                  JP FAC_ADD                 ; $EE74 C3 9A EA
L_EE77:           JP fin_exp_sat             ; $EE77 C3 B8 FE <- $EE29 [MC-1000A]
; --- codigo orfao/morto em $EE7A (sem chamadores na ROM final: corpo original substituido por trampolim ou sobra) ---
                  ADD A,E                    ; $EE7A 83
                  RLCA                       ; $EE7B 07
                  ADD A,(HL)                 ; $EE7C 86
                  SUB $30                    ; $EE7D D6 30
                  LD E,A                     ; $EE7F 5F
                  JP L_EE26                  ; $EE80 C3 26 EE
PRINT_INT_B:      PUSH HL                    ; $EE83 E5 <- $D888
                  LD HL,$D7E5                ; $EE84 21 E5 D7
                  CALL PRINT_STR_ROM         ; $EE87 CD 34 E7
                  POP HL                     ; $EE8A E1
PRINT_HL_DEC:     EX DE,HL                   ; $EE8B EB <- $CF24,$D0F3,$D36C,$D8DB,$DCA2,$FEA5
                  XOR A                      ; $EE8C AF
                  LD B,$98                   ; $EE8D 06 98
                  CALL INT16_TO_FAC          ; $EE8F CD EA EC
                  LD HL,$E733                ; $EE92 21 33 E7
                  PUSH HL                    ; $EE95 E5
FAC_TO_STR:       LD HL,$03C4                ; $EE96 21 C4 03
                  PUSH HL                    ; $EE99 E5
                  CALL FAC_SIGN_TEST         ; $EE9A CD D3 EC
                  LD (HL),$20                ; $EE9D 36 20
                  JP P,L_EEA4                ; $EE9F F2 A4 EE
                  LD (HL),$2D                ; $EEA2 36 2D
L_EEA4:           INC HL                     ; $EEA4 23 <- $EE9F
                  LD (HL),$30                ; $EEA5 36 30
                  JP Z,L_EF51                ; $EEA7 CA 51 EF
                  PUSH HL                    ; $EEAA E5
                  CALL M,L_ECFC              ; $EEAB FC FC EC
                  XOR A                      ; $EEAE AF
                  PUSH AF                    ; $EEAF F5
                  CALL CMP_CONST             ; $EEB0 CD 57 EF
L_EEB3:           LD BC,$9143                ; $EEB3 01 43 91 <- $EEC5
                  LD DE,$4FF8                ; $EEB6 11 F8 4F
                  CALL FAC_CMP               ; $EEB9 CD 4D ED
                  OR A                       ; $EEBC B7
                  JP PO,L_EED0               ; $EEBD E2 D0 EE
                  POP AF                     ; $EEC0 F1
                  CALL L_EE4E                ; $EEC1 CD 4E EE
                  PUSH AF                    ; $EEC4 F5
                  JR L_EEB3                  ; $EEC5 18 EC
L_EEC7:           CALL L_EC1F                ; $EEC7 CD 1F EC <- $EF62
                  POP AF                     ; $EECA F1
                  INC A                      ; $EECB 3C
                  PUSH AF                    ; $EECC F5
                  CALL CMP_CONST             ; $EECD CD 57 EF
L_EED0:           CALL FAC_LOAD_CONST_A      ; $EED0 CD 89 EA <- $EEBD
                  INC A                      ; $EED3 3C
                  CALL FAC_TO_INT16          ; $EED4 CD 7A ED
                  CALL BCDE_TO_FAC           ; $EED7 CD 14 ED
                  LD BC,$0306                ; $EEDA 01 06 03
                  POP AF                     ; $EEDD F1
                  ADD A,C                    ; $EEDE 81
                  INC A                      ; $EEDF 3C
                  JP M,L_EEEB                ; $EEE0 FA EB EE
                  CP 8                       ; $EEE3 FE 08
                  JR NC,L_EEEB               ; $EEE5 30 04
                  INC A                      ; $EEE7 3C
                  LD B,A                     ; $EEE8 47
                  LD A,2                     ; $EEE9 3E 02
L_EEEB:           DEC A                      ; $EEEB 3D <- $EEE0,$EEE5
                  DEC A                      ; $EEEC 3D
                  POP HL                     ; $EEED E1
                  PUSH AF                    ; $EEEE F5
                  LD DE,$EF6A                ; $EEEF 11 6A EF
                  DEC B                      ; $EEF2 05
                  JR NZ,L_EEFB               ; $EEF3 20 06
                  LD (HL),$2E                ; $EEF5 36 2E
                  INC HL                     ; $EEF7 23
                  LD (HL),$30                ; $EEF8 36 30
                  INC HL                     ; $EEFA 23
L_EEFB:           DEC B                      ; $EEFB 05 <- $EEF3,$EF27
                  LD (HL),$2E                ; $EEFC 36 2E
                  CALL Z,L_ED29              ; $EEFE CC 29 ED
                  PUSH BC                    ; $EF01 C5
                  PUSH HL                    ; $EF02 E5
                  PUSH DE                    ; $EF03 D5
                  CALL FAC_LOAD_HL           ; $EF04 CD 1F ED
                  POP HL                     ; $EF07 E1
                  LD B,$2F                   ; $EF08 06 2F
L_EF0A:           INC B                      ; $EF0A 04 <- $EF18
                  LD A,E                     ; $EF0B 7B
                  SUB (HL)                   ; $EF0C 96
                  LD E,A                     ; $EF0D 5F
                  INC HL                     ; $EF0E 23
                  LD A,D                     ; $EF0F 7A
                  SBC A,(HL)                 ; $EF10 9E
                  LD D,A                     ; $EF11 57
                  INC HL                     ; $EF12 23
                  LD A,C                     ; $EF13 79
                  SBC A,(HL)                 ; $EF14 9E
                  LD C,A                     ; $EF15 4F
                  DEC HL                     ; $EF16 2B
                  DEC HL                     ; $EF17 2B
                  JR NC,L_EF0A               ; $EF18 30 F0
                  CALL MANT_ADD              ; $EF1A CD 3C EB
                  INC HL                     ; $EF1D 23
                  CALL BCDE_TO_FAC           ; $EF1E CD 14 ED
                  EX DE,HL                   ; $EF21 EB
                  POP HL                     ; $EF22 E1
                  LD (HL),B                  ; $EF23 70
                  INC HL                     ; $EF24 23
                  POP BC                     ; $EF25 C1
                  DEC C                      ; $EF26 0D
                  JR NZ,L_EEFB               ; $EF27 20 D2
                  DEC B                      ; $EF29 05
                  JR Z,L_EF37                ; $EF2A 28 0B
L_EF2C:           DEC HL                     ; $EF2C 2B <- $EF30
                  LD A,(HL)                  ; $EF2D 7E
                  CP $30                     ; $EF2E FE 30
                  JR Z,L_EF2C                ; $EF30 28 FA
                  CP $2E                     ; $EF32 FE 2E
                  CALL NZ,L_ED29             ; $EF34 C4 29 ED
L_EF37:           POP AF                     ; $EF37 F1 <- $EF2A
                  JR Z,L_EF54                ; $EF38 28 1A
                  LD (HL),$45                ; $EF3A 36 45
                  INC HL                     ; $EF3C 23
                  LD (HL),$2B                ; $EF3D 36 2B
                  JP P,L_EF46                ; $EF3F F2 46 EF
                  LD (HL),$2D                ; $EF42 36 2D
                  CPL                        ; $EF44 2F
                  INC A                      ; $EF45 3C
L_EF46:           LD B,$2F                   ; $EF46 06 2F <- $EF3F
L_EF48:           INC B                      ; $EF48 04 <- $EF4B
                  SUB 10                     ; $EF49 D6 0A
                  JR NC,L_EF48               ; $EF4B 30 FB
                  ADD A,$3A                  ; $EF4D C6 3A
                  INC HL                     ; $EF4F 23
                  LD (HL),B                  ; $EF50 70
L_EF51:           INC HL                     ; $EF51 23 <- $EEA7
                  LD (HL),A                  ; $EF52 77
                  INC HL                     ; $EF53 23
L_EF54:           LD (HL),C                  ; $EF54 71 <- $EF38
                  POP HL                     ; $EF55 E1
                  RET                        ; $EF56 C9

; =====================================================================
; $EF57  FUNCOES MATEMATICAS: polinomios, SQR, ^, EXP, RND, COS/SIN/TAN/ATN, inverso; saida PR#/tela
; =====================================================================
CMP_CONST:        LD BC,$9474                ; $EF57 01 74 94 <- $EEB0,$EECD
                  LD DE,$23F7                ; $EF5A 11 F7 23
                  CALL FAC_CMP               ; $EF5D CD 4D ED
                  OR A                       ; $EF60 B7
                  POP HL                     ; $EF61 E1
                  JP PO,L_EEC7               ; $EF62 E2 C7 EE
                  JP (HL)                    ; $EF65 E9
; --- dados $EF66-$EF7B: constantes float MBF32 (polinomio SQR/^) ---
        defb $00,$00,$00,$80,$A0,$86,$01,$10  ; $EF66 ........
        defb $27,$00,$E8,$03,$00,$64,$00,$00  ; $EF6E '....d..
        defb $0A,$00,$00,$01,$00,$00          ; $EF76 ......
POLY_A:           LD HL,$ECFC                ; $EF7C 21 FC EC <- $EFBE,$F151
                  EX (SP),HL                 ; $EF7F E3
POLY_B:           JP (HL)                    ; $EF80 E9
FN_SQR:           CALL PUSH_FAC              ; $EF81 CD 04 ED
                  LD HL,$EF66                ; $EF84 21 66 EF
                  CALL FAC_TO_BCDE           ; $EF87 CD 11 ED
OP_POW_F:         POP BC                     ; $EF8A C1
                  POP DE                     ; $EF8B D1
FAC_POW:          CALL FAC_SIGN_TEST         ; $EF8C CD D3 EC
                  LD A,B                     ; $EF8F 78
                  JR Z,FN_EXP                ; $EF90 28 3C
                  JP P,L_EF99                ; $EF92 F2 99 EF
                  OR A                       ; $EF95 B7
                  JP Z,L_D84B                ; $EF96 CA 4B D8
L_EF99:           OR A                       ; $EF99 B7 <- $EF92
                  JP Z,L_EAFE                ; $EF9A CA FE EA
                  PUSH DE                    ; $EF9D D5
                  PUSH BC                    ; $EF9E C5
                  LD A,C                     ; $EF9F 79
                  OR $7F                     ; $EFA0 F6 7F
                  CALL FAC_LOAD_HL           ; $EFA2 CD 1F ED
                  JP P,L_EFB6                ; $EFA5 F2 B6 EF
                  PUSH DE                    ; $EFA8 D5
                  PUSH BC                    ; $EFA9 C5
                  CALL FN_INT                ; $EFAA CD A5 ED
                  POP BC                     ; $EFAD C1
                  POP DE                     ; $EFAE D1
                  PUSH AF                    ; $EFAF F5
                  CALL FAC_CMP               ; $EFB0 CD 4D ED
                  POP HL                     ; $EFB3 E1
                  LD A,H                     ; $EFB4 7C
                  RRA                        ; $EFB5 1F
L_EFB6:           POP HL                     ; $EFB6 E1 <- $EFA5
                  LD ($03C1),HL              ; $EFB7 22 C1 03
                  POP HL                     ; $EFBA E1
                  LD (FAC),HL                ; $EFBB 22 BF 03
                  CALL C,POLY_A              ; $EFBE DC 7C EF
                  CALL Z,L_ECFC              ; $EFC1 CC FC EC
                  PUSH DE                    ; $EFC4 D5
                  PUSH BC                    ; $EFC5 C5
                  CALL FN_LOG                ; $EFC6 CD 8E EB
                  POP BC                     ; $EFC9 C1
                  POP DE                     ; $EFCA D1
                  CALL FAC_MUL               ; $EFCB CD CF EB
FN_EXP:           CALL PUSH_FAC              ; $EFCE CD 04 ED <- $EF90
                  LD BC,$8138                ; $EFD1 01 38 81
                  LD DE,$AA3B                ; $EFD4 11 3B AA
                  CALL FAC_MUL               ; $EFD7 CD CF EB
                  LD A,(FAC_EXP)             ; $EFDA 3A C2 03
                  CP $88                     ; $EFDD FE 88
                  JP NC,L_ECAF               ; $EFDF D2 AF EC
                  CALL FN_INT                ; $EFE2 CD A5 ED
                  ADD A,$80                  ; $EFE5 C6 80
                  ADD A,2                    ; $EFE7 C6 02
                  JP C,L_ECAF                ; $EFE9 DA AF EC
                  PUSH AF                    ; $EFEC F5
                  LD HL,$EB7D                ; $EFED 21 7D EB
                  CALL FAC_SUB_CONST         ; $EFF0 CD 8C EA
                  CALL L_EBC6                ; $EFF3 CD C6 EB
                  POP AF                     ; $EFF6 F1
                  POP BC                     ; $EFF7 C1
                  POP DE                     ; $EFF8 D1
                  PUSH AF                    ; $EFF9 F5
                  CALL SUB_CDE               ; $EFFA CD 97 EA
                  CALL L_ECFC                ; $EFFD CD FC EC
                  LD HL,$F00E                ; $F000 21 0E F0
                  CALL L_F03E                ; $F003 CD 3E F0
                  LD DE,0                    ; $F006 11 00 00
                  POP BC                     ; $F009 C1
                  LD C,D                     ; $F00A 4A
                  JP FAC_MUL                 ; $F00B C3 CF EB
; --- dados $F00E-$F02E: constantes float MBF32 (EXP) ---
        defb $08,$40,$2E,$94,$74,$70,$4F,$2E  ; $F00E .@..tpO.
        defb $77,$6E,$02,$88,$7A,$E6,$A0,$2A  ; $F016 wn..z..*
        defb $7C,$50,$AA,$AA,$7E,$FF,$FF,$7F  ; $F01E |P..~...
        defb $7F,$00,$00,$80,$81,$00,$00,$00  ; $F026 ........
        defb $81                              ; $F02E .
EXP_SERIES:       CALL PUSH_FAC              ; $F02F CD 04 ED <- $EBB6,$F119,$F16D
                  LD DE,$EBCD                ; $F032 11 CD EB
                  PUSH DE                    ; $F035 D5
                  PUSH HL                    ; $F036 E5
                  CALL FAC_LOAD_HL           ; $F037 CD 1F ED
                  CALL FAC_MUL               ; $F03A CD CF EB
                  POP HL                     ; $F03D E1
L_F03E:           CALL PUSH_FAC              ; $F03E CD 04 ED <- $F003
                  LD A,(HL)                  ; $F041 7E
                  INC HL                     ; $F042 23
                  CALL FAC_TO_BCDE           ; $F043 CD 11 ED
                  LD B,$F1                   ; $F046 06 F1
                  POP BC                     ; $F048 C1
                  POP DE                     ; $F049 D1
                  DEC A                      ; $F04A 3D
                  RET Z                      ; $F04B C8
                  PUSH DE                    ; $F04C D5
                  PUSH BC                    ; $F04D C5
                  PUSH AF                    ; $F04E F5
                  PUSH HL                    ; $F04F E5
                  CALL FAC_MUL               ; $F050 CD CF EB
                  POP HL                     ; $F053 E1
                  CALL FAC_STORE_HL          ; $F054 CD 22 ED
                  PUSH HL                    ; $F057 E5
                  CALL FAC_ADD               ; $F058 CD 9A EA
                  POP HL                     ; $F05B E1
                  JR $-21                    ; $F05C 18 E9 -> L_F047 ($F047, entrada sobreposta)
FN_RND:           CALL FAC_SIGN_TEST         ; $F05E CD D3 EC
                  LD HL,$0319                ; $F061 21 19 03
                  JP M,L_F0BE                ; $F064 FA BE F0
                  LD HL,$033A                ; $F067 21 3A 03
                  CALL FAC_TO_BCDE           ; $F06A CD 11 ED
                  LD HL,$0319                ; $F06D 21 19 03
                  RET Z                      ; $F070 C8
                  ADD A,(HL)                 ; $F071 86
                  AND 7                      ; $F072 E6 07
                  LD B,0                     ; $F074 06 00
                  LD (HL),A                  ; $F076 77
                  INC HL                     ; $F077 23
                  ADD A,A                    ; $F078 87
                  ADD A,A                    ; $F079 87
                  LD C,A                     ; $F07A 4F
                  ADD HL,BC                  ; $F07B 09
                  CALL FAC_STORE_HL          ; $F07C CD 22 ED
                  CALL FAC_MUL               ; $F07F CD CF EB
                  LD A,($0318)               ; $F082 3A 18 03
                  INC A                      ; $F085 3C
                  AND 3                      ; $F086 E6 03
                  LD B,0                     ; $F088 06 00
                  CP 1                       ; $F08A FE 01
                  ADC A,B                    ; $F08C 88
                  LD ($0318),A               ; $F08D 32 18 03
                  LD HL,$F0C2                ; $F090 21 C2 F0
                  ADD A,A                    ; $F093 87
                  ADD A,A                    ; $F094 87
                  LD C,A                     ; $F095 4F
                  ADD HL,BC                  ; $F096 09
                  CALL FAC_SUB_CONST         ; $F097 CD 8C EA
L_F09A:           CALL FAC_LOAD_HL           ; $F09A CD 1F ED <- $F0C3
                  LD A,E                     ; $F09D 7B
                  LD E,C                     ; $F09E 59
                  XOR $4F                    ; $F09F EE 4F
                  LD C,A                     ; $F0A1 4F
                  LD (HL),$80                ; $F0A2 36 80
                  DEC HL                     ; $F0A4 2B
                  LD B,(HL)                  ; $F0A5 46
                  LD (HL),$80                ; $F0A6 36 80
                  LD HL,$0317                ; $F0A8 21 17 03
                  INC (HL)                   ; $F0AB 34
                  LD A,(HL)                  ; $F0AC 7E
                  SUB $AB                    ; $F0AD D6 AB
                  JR NZ,L_F0B5               ; $F0AF 20 04
                  LD (HL),A                  ; $F0B1 77
                  INC C                      ; $F0B2 0C
                  DEC D                      ; $F0B3 15
                  INC E                      ; $F0B4 1C
L_F0B5:           CALL L_EAEA                ; $F0B5 CD EA EA <- $F0AF
                  LD HL,$033A                ; $F0B8 21 3A 03
                  JP FAC_STORE_VAR           ; $F0BB C3 2B ED
L_F0BE:           LD (HL),A                  ; $F0BE 77 <- $F064
                  DEC HL                     ; $F0BF 2B
                  LD (HL),A                  ; $F0C0 77
                  DEC HL                     ; $F0C1 2B
                  LD (HL),A                  ; $F0C2 77
                  JP L_F09A                  ; $F0C3 C3 9A F0
; --- dados $F0C6-$F0D1: constantes float MBF32 (SIN/COS) ---
        defb $68,$B1,$46,$68,$99,$E9,$92,$69  ; $F0C6 h.Fh...i
        defb $10,$D1,$75,$68                  ; $F0CE ..uh
FN_COS:           LD HL,$F11C                ; $F0D2 21 1C F1 <- $F148
                  CALL FAC_SUB_CONST         ; $F0D5 CD 8C EA
FN_SIN:           CALL PUSH_FAC              ; $F0D8 CD 04 ED <- $F13C
                  LD BC,$8349                ; $F0DB 01 49 83
                  LD DE,$0FDB                ; $F0DE 11 DB 0F
                  CALL BCDE_TO_FAC           ; $F0E1 CD 14 ED
                  POP BC                     ; $F0E4 C1
                  POP DE                     ; $F0E5 D1
                  CALL FAC_DIV               ; $F0E6 CD 2D EC
                  CALL PUSH_FAC              ; $F0E9 CD 04 ED
                  CALL FN_INT                ; $F0EC CD A5 ED
                  POP BC                     ; $F0EF C1
                  POP DE                     ; $F0F0 D1
                  CALL SUB_CDE               ; $F0F1 CD 97 EA
                  LD HL,$F120                ; $F0F4 21 20 F1
                  CALL FAC_SUB               ; $F0F7 CD 91 EA
                  CALL FAC_SIGN_TEST         ; $F0FA CD D3 EC
                  SCF                        ; $F0FD 37
                  JP P,L_F108                ; $F0FE F2 08 F1
                  CALL FAC_LOAD_CONST_A      ; $F101 CD 89 EA
                  CALL FAC_SIGN_TEST         ; $F104 CD D3 EC
                  OR A                       ; $F107 B7
L_F108:           PUSH AF                    ; $F108 F5 <- $F0FE
                  CALL P,L_ECFC              ; $F109 F4 FC EC
                  LD HL,$F120                ; $F10C 21 20 F1
                  CALL FAC_SUB_CONST         ; $F10F CD 8C EA
                  POP AF                     ; $F112 F1
                  CALL NC,L_ECFC             ; $F113 D4 FC EC
                  LD HL,$F124                ; $F116 21 24 F1
                  JP EXP_SERIES              ; $F119 C3 2F F0
; --- dados $F11C-$F138: constantes float MBF32 (TAN) ---
        defb $DB,$0F,$49,$81,$00,$00,$00,$7F  ; $F11C ..I.....
        defb $05,$BA,$D7,$1E,$86,$64,$26,$99  ; $F124 .....d&.
        defb $87,$58,$34,$23,$87,$E0,$5D,$A5  ; $F12C .X4#..].
        defb $86,$DA,$0F,$49,$83              ; $F134 ...I.
FN_TAN:           CALL PUSH_FAC              ; $F139 CD 04 ED
                  CALL FN_SIN                ; $F13C CD D8 F0
                  POP BC                     ; $F13F C1
                  POP HL                     ; $F140 E1
                  CALL PUSH_FAC              ; $F141 CD 04 ED
                  EX DE,HL                   ; $F144 EB
                  CALL BCDE_TO_FAC           ; $F145 CD 14 ED
                  CALL FN_COS                ; $F148 CD D2 F0
                  JP OP_DIV_F                ; $F14B C3 2B EC
FN_ATN:           CALL FAC_SIGN_TEST         ; $F14E CD D3 EC
                  CALL M,POLY_A              ; $F151 FC 7C EF
                  CALL M,L_ECFC              ; $F154 FC FC EC
                  LD A,(FAC_EXP)             ; $F157 3A C2 03
                  CP $81                     ; $F15A FE 81
                  JR C,L_F16A                ; $F15C 38 0C
                  LD BC,$8100                ; $F15E 01 00 81
                  LD D,C                     ; $F161 51
                  LD E,C                     ; $F162 59
                  CALL FAC_DIV               ; $F163 CD 2D EC
                  LD HL,$EA91                ; $F166 21 91 EA
                  PUSH HL                    ; $F169 E5
L_F16A:           LD HL,$F174                ; $F16A 21 74 F1 <- $F15C
                  CALL EXP_SERIES            ; $F16D CD 2F F0
                  LD HL,$F11C                ; $F170 21 1C F1
                  RET                        ; $F173 C9
; --- dados $F174-$F198: constantes float MBF32 (ATN) ---
        defb $09,$4A,$D7,$3B,$78,$02,$6E,$84  ; $F174 .J.;x.n.
        defb $7B,$FE,$C1,$2F,$7C,$74,$31,$9A  ; $F17C {../|t1.
        defb $7D,$84,$3D,$5A,$7D,$C8,$7F,$91  ; $F184 }.=Z}...
        defb $7E,$E4,$BB,$4C,$7E,$6C,$AA,$AA  ; $F18C ~..L~l..
        defb $7F,$00,$00,$00,$81              ; $F194 .....
FAC_INV:          LD A,(INVERSE_FLAG)        ; $F199 3A 52 03 <- $F1B5
                  OR A                       ; $F19C B7
                  RET Z                      ; $F19D C8
                  LD A,C                     ; $F19E 79
                  CP $20                     ; $F19F FE 20
                  RET C                      ; $F1A1 D8
                  XOR $80                    ; $F1A2 EE 80
                  LD C,A                     ; $F1A4 4F
                  RET                        ; $F1A5 C9
CHAR_OUT_PR:      LD C,A                     ; $F1A6 4F <- $D0F8,$D145,$D157,$D179,$D1BE,$D1D5 +8
L_F1A7:           PUSH AF                    ; $F1A7 F5 <- $F40C
                  LD A,($0128)               ; $F1A8 3A 28 01
                  OR A                       ; $F1AB B7
                  JR Z,L_F1B5                ; $F1AC 28 07
                  CALL PRN_SEND              ; $F1AE CD CB C0
                  CP 2                       ; $F1B1 FE 02
                  JR NZ,L_F1BB               ; $F1B3 20 06
L_F1B5:           CALL FAC_INV               ; $F1B5 CD 99 F1 <- $F1AC
                  CALL PUTCHAR               ; $F1B8 CD 97 C8
L_F1BB:           POP AF                     ; $F1BB F1 <- $F1B3
                  RET                        ; $F1BC C9

; =====================================================================
; $F1BD  MONITOR DEBUG (modelo RAM, entrada, prompt, comandos A-Z, helpers, breakpoint RST30)
; =====================================================================
; --- dados $F1BD-$F1F3: modelo do monitor DEBUG copiado p/ RAM (zeros no fim) ---
MONITOR_MODEL:
        defb $EE,$DD,$CC,$BB,$00,$FB,$FF,$AA  ; $F1BD ........
        defb $FF,$FF,$FF,$FF,$53,$06,$EE,$DD  ; $F1C5 ....S...
        defb $CC,$BB,$00,$FB,$FF,$AA,$00,$02  ; $F1CD ........
        defb $D1,$C1,$F1,$F1,$DD,$E1,$FD,$E1  ; $F1D5 ........
        defb $08,$D9,$E1,$D1,$C1,$F1,$F1,$08  ; $F1DD ........
        defb $D9,$E1,$F9,$21,$29,$00,$C3,$53  ; $F1E5 ...!)..S
        defb $06,$00,$00,$00,$00,$00,$00      ; $F1ED .......
CMD_DEBUG:        POP HL                     ; $F1F4 E1
                  LD HL,0                    ; $F1F5 21 00 00
                  ADD HL,SP                  ; $F1F8 39
                  LD ($0355),HL              ; $F1F9 22 55 03
                  LD A,$41                   ; $F1FC 3E 41
                  LD ($03),A                 ; $F1FE 32 03 00
                  LD SP,$C0                  ; $F201 31 C0 00
                  LD A,$C3                   ; $F204 3E C3
                  LD (RST30_VEC),A           ; $F206 32 30 00
                  LD HL,$F4F2                ; $F209 21 F2 F4
                  LD ($31),HL                ; $F20C 22 31 00
                  LD BC,$37                  ; $F20F 01 37 00
                  LD DE,$C0                  ; $F212 11 C0 00
                  LD HL,$F1BD                ; $F215 21 BD F1
                  LDIR                       ; $F218 ED B0
                  JR L_F22A                  ; $F21A 18 0E
MONITOR_EXIT:     LD HL,($0355)              ; $F21C 2A 55 03 <- $F31D
                  LD SP,HL                   ; $F21F F9
                  JP MAIN_LOOP               ; $F220 C3 8D D8
MONITOR_PROMPT:   LD SP,$C0                  ; $F223 31 C0 00 <- $F23A,$F248,$F2E8,$F314,$F35E,$F3FF +5
                  CALL MON_PRINT_INLINE      ; $F226 CD 0F F4
                  defb $23                    ; $F229 byte inline '#' (consumido pelo CALL anterior)
L_F22A:           CALL MON_CRLF              ; $F22A CD 22 F4 <- $F21A,$F236,$F560
                  CALL MON_PRINT_INLINE      ; $F22D CD 0F F4
                  defb $3E                    ; $F230 byte inline '>' (consumido pelo CALL anterior)
                  CALL MON_KEY_UPPER         ; $F231 CD D8 F4
                  CP 13                      ; $F234 FE 0D
                  JR Z,L_F22A                ; $F236 28 F2
                  SUB $41                    ; $F238 D6 41
                  JP M,MONITOR_PROMPT        ; $F23A FA 23 F2
                  LD C,2                     ; $F23D 0E 02
                  LD DE,$F22A                ; $F23F 11 2A F2
                  PUSH DE                    ; $F242 D5
                  LD HL,$F255                ; $F243 21 55 F2
                  CP $1A                     ; $F246 FE 1A
                  JP P,MONITOR_PROMPT        ; $F248 F2 23 F2
                  LD E,A                     ; $F24B 5F
                  LD D,0                     ; $F24C 16 00
                  ADD HL,DE                  ; $F24E 19
                  ADD HL,DE                  ; $F24F 19
                  LD A,(HL)                  ; $F250 7E
                  INC HL                     ; $F251 23
                  LD H,(HL)                  ; $F252 66
                  LD L,A                     ; $F253 6F
MONITOR_DISPATCH: JP (HL)                    ; $F254 E9
; --- dados $F255-$F288: tabela de comandos do monitor A-Z ---
MONITOR_TABLE:
        defw MONITOR_PROMPT   ; $F255 -> $F223
        defw MONITOR_PROMPT   ; $F257 -> $F223
        defw MONITOR_PROMPT   ; $F259 -> $F223
        defw MON_DUMP         ; $F25B -> $F289
        defw MONITOR_PROMPT   ; $F25D -> $F223
        defw MON_FILL         ; $F25F -> $F2B4
        defw MON_GO           ; $F261 -> $F2C2
        defw MONITOR_PROMPT   ; $F263 -> $F223
        defw MONITOR_PROMPT   ; $F265 -> $F223
        defw MONITOR_PROMPT   ; $F267 -> $F223
        defw MONITOR_PROMPT   ; $F269 -> $F223
        defw MONITOR_PROMPT   ; $F26B -> $F223
        defw MON_MOVE         ; $F26D -> $F2FF
        defw MONITOR_PROMPT   ; $F26F -> $F223
        defw MONITOR_PROMPT   ; $F271 -> $F223
        defw MONITOR_PROMPT   ; $F273 -> $F223
        defw MON_QUIT         ; $F275 -> $F30F
        defw MON_REGS         ; $F277 -> $F346
        defw MON_SUBST        ; $F279 -> $F320
        defw MONITOR_PROMPT   ; $F27B -> $F223
        defw MONITOR_PROMPT   ; $F27D -> $F223
        defw MONITOR_PROMPT   ; $F27F -> $F223
        defw MONITOR_PROMPT   ; $F281 -> $F223
        defw MON_EXAMINE      ; $F283 -> $F34B
        defw MONITOR_PROMPT   ; $F285 -> $F223
        defw MONITOR_PROMPT   ; $F287 -> $F223
MON_DUMP:         CALL MON_PARSE_RANGE       ; $F289 CD 5C F4
                  POP DE                     ; $F28C D1
                  POP HL                     ; $F28D E1
L_F28E:           CALL MON_CRLF_B            ; $F28E CD 8B F4 <- $F2B2
                  CALL MON_PRINT_HL          ; $F291 CD 2B F4
L_F294:           LD C,$20                   ; $F294 0E 20 <- $F2B0
                  CALL MON_PRINT_B           ; $F296 CD 15 F4
                  LD A,(HL)                  ; $F299 7E
                  CALL MON_PRINT_BYTE        ; $F29A CD 30 F4
                  CALL MON_ADVANCE           ; $F29D CD 6D F4
                  JP C,MON_CRLF_B            ; $F2A0 DA 8B F4
                  LD A,($0F)                 ; $F2A3 3A 0F 00
                  OR A                       ; $F2A6 B7
                  LD A,L                     ; $F2A7 7D
                  JR Z,L_F2AE                ; $F2A8 28 04
                  AND 15                     ; $F2AA E6 0F
                  JR L_F2B0                  ; $F2AC 18 02
L_F2AE:           AND 7                      ; $F2AE E6 07 <- $F2A8
L_F2B0:           JR NZ,L_F294               ; $F2B0 20 E2 <- $F2AC
                  JR L_F28E                  ; $F2B2 18 DA
MON_FILL:         INC C                      ; $F2B4 0C
                  CALL MON_PARSE_RANGE       ; $F2B5 CD 5C F4
                  POP BC                     ; $F2B8 C1
                  POP DE                     ; $F2B9 D1
                  POP HL                     ; $F2BA E1
L_F2BB:           LD (HL),C                  ; $F2BB 71 <- $F2BF
                  CALL MON_ADVANCE           ; $F2BC CD 6D F4
                  JR NC,L_F2BB               ; $F2BF 30 FA
                  RET                        ; $F2C1 C9
MON_GO:           LD HL,$D8                  ; $F2C2 21 D8 00
                  EX (SP),HL                 ; $F2C5 E3
                  CALL MON_DELIM_A           ; $F2C6 CD C9 F4
                  JR Z,L_F2D5                ; $F2C9 28 0A
                  CALL MON_PARSE_HEX_B       ; $F2CB CD 9B F4
                  EX DE,HL                   ; $F2CE EB
                  LD HL,$F0                  ; $F2CF 21 F0 00
                  LD (HL),D                  ; $F2D2 72
                  DEC HL                     ; $F2D3 2B
                  LD (HL),E                  ; $F2D4 73
L_F2D5:           JR C,L_F2FC                ; $F2D5 38 25 <- $F2C9
                  LD DE,2                    ; $F2D7 11 02 00
L_F2DA:           CALL MON_PRINT_INLINE      ; $F2DA CD 0F F4 <- $F2E6
                  defb $2D                    ; $F2DD byte inline '-' (consumido pelo CALL anterior)
                  CALL MON_PARSE_HEX         ; $F2DE CD 95 F4
                  PUSH HL                    ; $F2E1 E5
                  INC D                      ; $F2E2 14
                  JR C,L_F2E8                ; $F2E3 38 03
                  DEC E                      ; $F2E5 1D
                  JR NZ,L_F2DA               ; $F2E6 20 F2
L_F2E8:           JP NC,MONITOR_PROMPT       ; $F2E8 D2 23 F2 <- $F2E3
                  LD HL,$F1                  ; $F2EB 21 F1 00
L_F2EE:           POP BC                     ; $F2EE C1 <- $F2FA
                  LD (HL),C                  ; $F2EF 71
                  INC HL                     ; $F2F0 23
                  LD (HL),B                  ; $F2F1 70
                  INC HL                     ; $F2F2 23
                  LD A,(BC)                  ; $F2F3 0A
                  LD (HL),A                  ; $F2F4 77
                  INC HL                     ; $F2F5 23
                  LD A,$F7                   ; $F2F6 3E F7
                  LD (BC),A                  ; $F2F8 02
                  DEC D                      ; $F2F9 15
                  JR NZ,L_F2EE               ; $F2FA 20 F2
L_F2FC:           JP MON_CRLF                ; $F2FC C3 22 F4 <- $F2D5
MON_MOVE:         INC C                      ; $F2FF 0C
                  CALL MON_PARSE_RANGE       ; $F300 CD 5C F4
                  POP BC                     ; $F303 C1
                  POP DE                     ; $F304 D1
                  POP HL                     ; $F305 E1
L_F306:           LD A,(HL)                  ; $F306 7E <- $F30C
                  LD (BC),A                  ; $F307 02
                  INC BC                     ; $F308 03
                  CALL MON_ADVANCE           ; $F309 CD 6D F4
                  JR NC,L_F306               ; $F30C 30 F8
                  RET                        ; $F30E C9
MON_QUIT:         CALL MON_KEY_UPPER         ; $F30F CD D8 F4
                  CP 13                      ; $F312 FE 0D
                  JP NZ,MONITOR_PROMPT       ; $F314 C2 23 F2
                  CALL MON_CRLF              ; $F317 CD 22 F4
                  CALL MON_CRLF              ; $F31A CD 22 F4
                  JP MONITOR_EXIT            ; $F31D C3 1C F2
MON_SUBST:        CALL MON_PARSE_HEX         ; $F320 CD 95 F4
                  RET NC                     ; $F323 D0
L_F324:           CALL MON_CRLF              ; $F324 CD 22 F4 <- $F344
                  CALL MON_HEX_A             ; $F327 CD 77 F4
                  CALL MON_PRINT_INLINE      ; $F32A CD 0F F4
                  defb $20                    ; $F32D byte inline ' ' (consumido pelo CALL anterior)
                  LD A,(HL)                  ; $F32E 7E
                  CALL MON_HEX_B             ; $F32F CD 7C F4
                  CALL MON_PRINT_INLINE      ; $F332 CD 0F F4
                  defb $20                    ; $F335 byte inline ' ' (consumido pelo CALL anterior)
                  CALL MON_DELIM_A           ; $F336 CD C9 F4
                  JR C,L_F343                ; $F339 38 08
                  RET Z                      ; $F33B C8
                  EX DE,HL                   ; $F33C EB
                  CALL MON_PARSE_HEX_B       ; $F33D CD 9B F4
                  EX DE,HL                   ; $F340 EB
                  LD (HL),E                  ; $F341 73
                  RET NC                     ; $F342 D0
L_F343:           INC HL                     ; $F343 23 <- $F339
                  JR L_F324                  ; $F344 18 DE
MON_REGS:         LD HL,$F3CB                ; $F346 21 CB F3
                  JR L_F34E                  ; $F349 18 03
MON_EXAMINE:      LD HL,$F3A0                ; $F34B 21 A0 F3
L_F34E:           CALL MON_DELIM_A           ; $F34E CD C9 F4 <- $F349
                  JR C,L_F38A                ; $F351 38 37
                  LD C,14                    ; $F353 0E 0E
L_F355:           CP (HL)                    ; $F355 BE <- $F35C
                  JR Z,L_F361                ; $F356 28 09
                  INC HL                     ; $F358 23
                  INC HL                     ; $F359 23
                  INC HL                     ; $F35A 23
                  DEC C                      ; $F35B 0D
                  JR NZ,L_F355               ; $F35C 20 F7
                  JP MONITOR_PROMPT          ; $F35E C3 23 F2
L_F361:           CALL MON_SPACE             ; $F361 CD 07 F4 <- $F356
L_F364:           CALL MON_REG_ADDR          ; $F364 CD 4B F4 <- $F388
                  CALL MON_PRINT_INLINE      ; $F367 CD 0F F4
                  defb $2D                    ; $F36A byte inline '-' (consumido pelo CALL anterior)
                  CALL MON_DELIM_A           ; $F36B CD C9 F4
                  RET C                      ; $F36E D8
                  JR Z,L_F381                ; $F36F 28 10
                  PUSH HL                    ; $F371 E5
                  PUSH BC                    ; $F372 C5
                  CALL MON_PARSE_HEX_B       ; $F373 CD 9B F4
                  LD A,L                     ; $F376 7D
                  LD (DE),A                  ; $F377 12
                  POP AF                     ; $F378 F1
                  OR A                       ; $F379 B7
                  JP M,L_F380                ; $F37A FA 80 F3
                  INC DE                     ; $F37D 13
                  LD A,H                     ; $F37E 7C
                  LD (DE),A                  ; $F37F 12
L_F380:           POP HL                     ; $F380 E1 <- $F37A
L_F381:           XOR A                      ; $F381 AF <- $F36F
                  OR (HL)                    ; $F382 B6
                  RET M                      ; $F383 F8
                  LD A,B                     ; $F384 78
                  CP 13                      ; $F385 FE 0D
                  RET Z                      ; $F387 C8
                  JR L_F364                  ; $F388 18 DA
L_F38A:           CALL MON_CRLF              ; $F38A CD 22 F4 <- $F351
L_F38D:           CALL MON_SPACE             ; $F38D CD 07 F4 <- $F39E
                  XOR A                      ; $F390 AF
                  OR (HL)                    ; $F391 B6
                  RET M                      ; $F392 F8
                  LD C,(HL)                  ; $F393 4E
                  CALL MON_PRINT_A           ; $F394 CD 09 F4
                  CALL MON_PRINT_INLINE      ; $F397 CD 0F F4
                  defb $3D                    ; $F39A byte inline '=' (consumido pelo CALL anterior)
                  CALL MON_REG_ADDR          ; $F39B CD 4B F4
                  JR L_F38D                  ; $F39E 18 ED
; --- dados $F3A0-$F3F5: tabelas de registradores do monitor (letra + endereco RAM) ---
MON_REG_TABLE:
        defb $41,$C7,$00,$42,$C3,$00,$43,$C2  ; $F3A0 A..B..C.
        defb $00,$44,$C1,$00,$45,$C0,$00,$46  ; $F3A8 .D..E..F
        defb $C6,$00,$48,$ED,$00,$49,$C5,$00  ; $F3B0 ..H..I..
        defb $4C,$EC,$00,$4D,$ED,$01,$58,$C9  ; $F3B8 L..M..X.
        defb $01,$59,$CB,$01,$50,$F0,$01,$53  ; $F3C0 .Y..P..S
        defb $D7,$01,$FF,$41,$D5,$00,$42,$D1  ; $F3C8 ...A..B.
        defb $00,$43,$D0,$00,$44,$CF,$00,$45  ; $F3D0 .C..D..E
        defb $CE,$00,$46,$D4,$00,$48,$CD,$00  ; $F3D8 ..F..H..
        defb $49,$D3,$00,$4C,$CC,$00,$4D,$CD  ; $F3E0 I..L..M.
        defb $01,$58,$C9,$01,$59,$CB,$01,$50  ; $F3E8 .X..Y..P
        defb $F0,$01,$53,$D7,$01,$FF          ; $F3F0 ..S...
MON_KEY:          CALL API_KEY_POLL          ; $F3F6 CD 09 C0 <- $F409,$F41C
                  RET Z                      ; $F3F9 C8
L_F3FA:           CALL API_KEY               ; $F3FA CD 06 C0 <- $F404
                  CP 3                       ; $F3FD FE 03
                  JP Z,MONITOR_PROMPT        ; $F3FF CA 23 F2
                  CP $13                     ; $F402 FE 13
                  JR Z,L_F3FA                ; $F404 28 F4
                  RET                        ; $F406 C9
MON_SPACE:        LD C,$20                   ; $F407 0E 20 <- $F361,$F38D
MON_PRINT_A:      CALL MON_KEY               ; $F409 CD F6 F3 <- $F394,$F413,$F41A,$F488
                  JP L_F1A7                  ; $F40C C3 A7 F1
MON_PRINT_INLINE: EX (SP),HL                 ; $F40F E3 <- $F226,$F22D,$F2DA,$F32A,$F332,$F367 +4
                  LD C,(HL)                  ; $F410 4E
                  INC HL                     ; $F411 23
                  EX (SP),HL                 ; $F412 E3
                  JR MON_PRINT_A             ; $F413 18 F4
MON_PRINT_B:      LD A,($03)                 ; $F415 3A 03 00 <- $F296,$F438,$F43F,$F48D,$F492
                  CP $81                     ; $F418 FE 81
                  JR NZ,MON_PRINT_A          ; $F41A 20 ED
                  CALL MON_KEY               ; $F41C CD F6 F3
                  JP PRN_SEND                ; $F41F C3 CB C0
MON_CRLF:         CALL MON_PRINT_INLINE      ; $F422 CD 0F F4 <- $F22A,$F2FC,$F317,$F31A,$F324,$F38A
                  defb $0D                    ; $F425 byte inline (consumido pelo CALL anterior)
                  CALL MON_PRINT_INLINE      ; $F426 CD 0F F4
                  defb $0A                    ; $F429 byte inline (consumido pelo CALL anterior)
                  RET                        ; $F42A C9
MON_PRINT_HL:     LD A,H                     ; $F42B 7C <- $F291
                  CALL MON_PRINT_BYTE        ; $F42C CD 30 F4
                  LD A,L                     ; $F42F 7D
MON_PRINT_BYTE:   PUSH AF                    ; $F430 F5 <- $F29A,$F42C
                  RRCA                       ; $F431 0F
                  RRCA                       ; $F432 0F
                  RRCA                       ; $F433 0F
                  RRCA                       ; $F434 0F
                  CALL MON_HEX_DIGIT         ; $F435 CD 41 F4
                  CALL MON_PRINT_B           ; $F438 CD 15 F4
                  POP AF                     ; $F43B F1
                  CALL MON_HEX_DIGIT         ; $F43C CD 41 F4
                  JR MON_PRINT_B             ; $F43F 18 D4
MON_HEX_DIGIT:    AND 15                     ; $F441 E6 0F <- $F435,$F43C,$F485
                  ADD A,$90                  ; $F443 C6 90
                  DAA                        ; $F445 27
                  ADC A,$40                  ; $F446 CE 40
                  DAA                        ; $F448 27
                  LD C,A                     ; $F449 4F
                  RET                        ; $F44A C9
MON_REG_ADDR:     INC HL                     ; $F44B 23 <- $F364,$F39B
                  LD E,(HL)                  ; $F44C 5E
                  LD D,0                     ; $F44D 16 00
                  INC HL                     ; $F44F 23
                  LD B,(HL)                  ; $F450 46
                  INC HL                     ; $F451 23
                  LD A,(DE)                  ; $F452 1A
                  CALL MON_HEX_B             ; $F453 CD 7C F4
                  DEC B                      ; $F456 05
                  RET M                      ; $F457 F8
                  DEC DE                     ; $F458 1B
                  LD A,(DE)                  ; $F459 1A
                  JR MON_HEX_B               ; $F45A 18 20
MON_PARSE_RANGE:  CALL MON_PARSE_HEX         ; $F45C CD 95 F4 <- $F289,$F2B5,$F300,$F468
                  EX (SP),HL                 ; $F45F E3
                  PUSH HL                    ; $F460 E5
                  DEC C                      ; $F461 0D
                  JR NC,L_F468               ; $F462 30 04
                  JP NZ,MONITOR_PROMPT       ; $F464 C2 23 F2
                  RET                        ; $F467 C9
L_F468:           JR NZ,MON_PARSE_RANGE      ; $F468 20 F2 <- $F462
                  JP MONITOR_PROMPT          ; $F46A C3 23 F2
MON_ADVANCE:      INC HL                     ; $F46D 23 <- $F29D,$F2BC,$F309
                  LD A,H                     ; $F46E 7C
                  OR L                       ; $F46F B5
                  SCF                        ; $F470 37
                  RET Z                      ; $F471 C8
                  LD A,E                     ; $F472 7B
                  SUB L                      ; $F473 95
                  LD A,D                     ; $F474 7A
                  SBC A,H                    ; $F475 9C
                  RET                        ; $F476 C9
MON_HEX_A:        LD A,H                     ; $F477 7C <- $F327,$F547
                  CALL MON_HEX_B             ; $F478 CD 7C F4
                  LD A,L                     ; $F47B 7D
MON_HEX_B:        PUSH AF                    ; $F47C F5 <- $F32F,$F453,$F45A,$F478
                  RRCA                       ; $F47D 0F
                  RRCA                       ; $F47E 0F
                  RRCA                       ; $F47F 0F
                  RRCA                       ; $F480 0F
                  CALL L_F485                ; $F481 CD 85 F4
                  POP AF                     ; $F484 F1
L_F485:           CALL MON_HEX_DIGIT         ; $F485 CD 41 F4 <- $F481
                  JP MON_PRINT_A             ; $F488 C3 09 F4
MON_CRLF_B:       LD C,13                    ; $F48B 0E 0D <- $F28E,$F2A0
                  CALL MON_PRINT_B           ; $F48D CD 15 F4
                  LD C,10                    ; $F490 0E 0A
                  JP MON_PRINT_B             ; $F492 C3 15 F4
MON_PARSE_HEX:    CALL MON_DELIM_A           ; $F495 CD C9 F4 <- $F2DE,$F320,$F45C
                  JP Z,MONITOR_PROMPT        ; $F498 CA 23 F2
MON_PARSE_HEX_B:  LD HL,0                    ; $F49B 21 00 00 <- $F2CB,$F33D,$F373
L_F49E:           LD B,A                     ; $F49E 47 <- $F4AD
                  CALL HEX_VALUE             ; $F49F CD B7 F4
                  JR C,L_F4AF                ; $F4A2 38 0B
                  ADD HL,HL                  ; $F4A4 29
                  ADD HL,HL                  ; $F4A5 29
                  ADD HL,HL                  ; $F4A6 29
                  ADD HL,HL                  ; $F4A7 29
                  OR L                       ; $F4A8 B5
                  LD L,A                     ; $F4A9 6F
                  CALL MON_KEY_UPPER         ; $F4AA CD D8 F4
                  JR L_F49E                  ; $F4AD 18 EF
L_F4AF:           LD A,B                     ; $F4AF 78 <- $F4A2
                  CALL MON_DELIM_B           ; $F4B0 CD CC F4
                  JP NZ,MONITOR_PROMPT       ; $F4B3 C2 23 F2
                  RET                        ; $F4B6 C9
HEX_VALUE:        SUB $30                    ; $F4B7 D6 30 <- $F49F
                  RET C                      ; $F4B9 D8
                  ADD A,$E9                  ; $F4BA C6 E9
                  RET C                      ; $F4BC D8
                  ADD A,6                    ; $F4BD C6 06
                  JP P,L_F4C5                ; $F4BF F2 C5 F4
                  ADD A,7                    ; $F4C2 C6 07
                  RET C                      ; $F4C4 D8
L_F4C5:           ADD A,10                   ; $F4C5 C6 0A <- $F4BF
                  OR A                       ; $F4C7 B7
                  RET                        ; $F4C8 C9
MON_DELIM_A:      CALL MON_KEY_UPPER         ; $F4C9 CD D8 F4 <- $F2C6,$F336,$F34E,$F36B,$F495
MON_DELIM_B:      CP $20                     ; $F4CC FE 20 <- $F4B0
                  RET Z                      ; $F4CE C8
                  CP $2C                     ; $F4CF FE 2C
                  RET Z                      ; $F4D1 C8
                  CP 13                      ; $F4D2 FE 0D
                  SCF                        ; $F4D4 37
                  RET Z                      ; $F4D5 C8
                  CCF                        ; $F4D6 3F
                  RET                        ; $F4D7 C9
MON_KEY_UPPER:    CALL API_KEY               ; $F4D8 CD 06 C0 <- $F231,$F30F,$F4AA,$F4C9
                  PUSH BC                    ; $F4DB C5
                  CALL TOUPPER               ; $F4DC CD E9 F4
                  CP 3                       ; $F4DF FE 03
                  JP Z,MONITOR_PROMPT        ; $F4E1 CA 23 F2
                  CALL CHAR_OUT_PR           ; $F4E4 CD A6 F1
                  POP BC                     ; $F4E7 C1
                  RET                        ; $F4E8 C9
TOUPPER:          CP $61                     ; $F4E9 FE 61 <- $F4DC
                  RET M                      ; $F4EB F8
                  CP $7B                     ; $F4EC FE 7B
                  RET P                      ; $F4EE F0
                  AND $DF                    ; $F4EF E6 DF
                  RET                        ; $F4F1 C9
MON_BREAKPOINT:   PUSH HL                    ; $F4F2 E5
                  PUSH DE                    ; $F4F3 D5
                  PUSH BC                    ; $F4F4 C5
                  PUSH AF                    ; $F4F5 F5
                  POP DE                     ; $F4F6 D1
                  PUSH HL                    ; $F4F7 E5
                  PUSH DE                    ; $F4F8 D5
                  PUSH IX                    ; $F4F9 DD E5
                  PUSH IY                    ; $F4FB FD E5
                  EX AF,AF'                  ; $F4FD 08
                  EXX                        ; $F4FE D9
                  PUSH HL                    ; $F4FF E5
                  PUSH DE                    ; $F500 D5
                  PUSH BC                    ; $F501 C5
                  PUSH AF                    ; $F502 F5
                  POP DE                     ; $F503 D1
                  PUSH HL                    ; $F504 E5
                  PUSH DE                    ; $F505 D5
                  EX AF,AF'                  ; $F506 08
                  EXX                        ; $F507 D9
                  LD HL,$D8                  ; $F508 21 D8 00
                  EX DE,HL                   ; $F50B EB
                  LD HL,$1A                  ; $F50C 21 1A 00
                  ADD HL,SP                  ; $F50F 39
                  LD B,12                    ; $F510 06 0C
                  EX DE,HL                   ; $F512 EB
L_F513:           DEC HL                     ; $F513 2B <- $F519
                  LD (HL),D                  ; $F514 72
                  DEC HL                     ; $F515 2B
                  LD (HL),E                  ; $F516 73
                  POP DE                     ; $F517 D1
                  DEC B                      ; $F518 05
                  JR NZ,L_F513               ; $F519 20 F8
                  POP BC                     ; $F51B C1
                  DEC BC                     ; $F51C 0B
                  LD SP,HL                   ; $F51D F9
                  LD HL,$F1                  ; $F51E 21 F1 00
                  LD A,(HL)                  ; $F521 7E
                  SUB C                      ; $F522 91
                  INC HL                     ; $F523 23
                  JR NZ,L_F52A               ; $F524 20 04
                  LD A,(HL)                  ; $F526 7E
                  SBC A,B                    ; $F527 98
                  JR Z,L_F536                ; $F528 28 0C
L_F52A:           INC HL                     ; $F52A 23 <- $F524
                  INC HL                     ; $F52B 23
                  LD A,(HL)                  ; $F52C 7E
                  SUB C                      ; $F52D 91
                  INC HL                     ; $F52E 23
                  JR NZ,L_F535               ; $F52F 20 04
                  LD A,(HL)                  ; $F531 7E
                  SBC A,B                    ; $F532 98
                  JR Z,L_F536                ; $F533 28 01
L_F535:           INC BC                     ; $F535 03 <- $F52F
L_F536:           LD HL,$EC                  ; $F536 21 EC 00 <- $F528,$F533
                  LD (HL),E                  ; $F539 73
                  INC HL                     ; $F53A 23
                  LD (HL),D                  ; $F53B 72
                  LD L,$EF                   ; $F53C 2E EF
                  LD (HL),C                  ; $F53E 71
                  INC HL                     ; $F53F 23
                  LD (HL),B                  ; $F540 70
                  PUSH BC                    ; $F541 C5
                  CALL MON_PRINT_INLINE      ; $F542 CD 0F F4
                  defb $23                    ; $F545 byte inline '#' (consumido pelo CALL anterior)
                  POP HL                     ; $F546 E1
                  CALL MON_HEX_A             ; $F547 CD 77 F4
                  LD HL,$F1                  ; $F54A 21 F1 00
                  LD D,2                     ; $F54D 16 02
L_F54F:           LD C,(HL)                  ; $F54F 4E <- $F55E
                  XOR A                      ; $F550 AF
                  LD (HL),A                  ; $F551 77
                  INC HL                     ; $F552 23
                  LD B,(HL)                  ; $F553 46
                  LD (HL),A                  ; $F554 77
                  INC HL                     ; $F555 23
                  LD A,C                     ; $F556 79
                  OR B                       ; $F557 B0
                  JR Z,L_F55C                ; $F558 28 02
                  LD A,(HL)                  ; $F55A 7E
                  LD (BC),A                  ; $F55B 02
L_F55C:           INC HL                     ; $F55C 23 <- $F558
                  DEC D                      ; $F55D 15
                  JR NZ,L_F54F               ; $F55E 20 EF
                  JP L_F22A                  ; $F560 C3 2A F2

; =====================================================================
; $F563  [MC-1000A] CORRECOES frente A (teclado/video, #1/#3/#6/#11): trampolins no padding
; =====================================================================
key_check:        PUSH HL                    ; $F563 E5 <- $DDDC [MC-1000A]
                  PUSH DE                    ; $F564 D5 [MC-1000A]
                  PUSH BC                    ; $F565 C5 [MC-1000A]
                  OR A                       ; $F566 B7 [MC-1000A]
                  JR Z,kc_no_key             ; $F567 28 44 [MC-1000A]
                  XOR A                      ; $F569 AF [MC-1000A]
                  LD (KEYSW),A               ; $F56A 32 2E 01 [MC-1000A]
                  LD A,(KEY0_COPY)           ; $F56D 3A 1C 01 [MC-1000A]
                  LD C,A                     ; $F570 4F [MC-1000A]
                  LD A,(MODE_FLAG)           ; $F571 3A 06 01 [MC-1000A]
                  INC A                      ; $F574 3C [MC-1000A]
                  JR NZ,kc_action            ; $F575 20 1F [MC-1000A]
                  LD A,(KEY_PRESSED)         ; $F577 3A 1D 01 [MC-1000A]
                  OR A                       ; $F57A B7 [MC-1000A]
                  JR Z,kc_new                ; $F57B 28 0D [MC-1000A]
                  LD A,(KEY_HANDLED)         ; $F57D 3A 1E 01 [MC-1000A]
                  CP C                       ; $F580 B9 [MC-1000A]
                  JR NZ,kc_new               ; $F581 20 07 [MC-1000A]
                  LD A,C                     ; $F583 79 [MC-1000A]
                  CP $20                     ; $F584 FE 20 [MC-1000A]
                  JR Z,kc_action             ; $F586 28 0E [MC-1000A]
                  JR kc_ret                  ; $F588 18 19 [MC-1000A]
kc_new:           LD A,$FF                   ; $F58A 3E FF <- $F57B,$F581 [MC-1000A]
                  LD (KEY_PRESSED),A         ; $F58C 32 1D 01 [MC-1000A]
                  LD A,C                     ; $F58F 79 [MC-1000A]
                  LD (KEY_HANDLED),A         ; $F590 32 1E 01 [MC-1000A]
                  CALL KEY_BEEP              ; $F593 CD 1E C3 [MC-1000B: bip de tecla salvo BEEP OFF]
kc_action:        LD A,C                     ; $F596 79 <- $F575,$F586 [MC-1000A]
                  CP $13                     ; $F597 FE 13 [MC-1000A]
                  JR Z,kc_tail               ; $F599 28 0C [MC-1000A]
                  CP 3                       ; $F59B FE 03 [MC-1000A]
                  JR Z,kc_tail               ; $F59D 28 08 [MC-1000A]
                  CP $20                     ; $F59F FE 20 [MC-1000A]
                  JR Z,kc_tail               ; $F5A1 28 04 [MC-1000A]
kc_ret:           POP BC                     ; $F5A3 C1 <- $F588,$F5B1,$F5BA [MC-1000A]
                  POP DE                     ; $F5A4 D1 [MC-1000A]
                  POP HL                     ; $F5A5 E1 [MC-1000A]
                  RET                        ; $F5A6 C9 [MC-1000A]
kc_tail:          POP BC                     ; $F5A7 C1 <- $F599,$F59D,$F5A1 [MC-1000A]
                  POP DE                     ; $F5A8 D1 [MC-1000A]
                  POP HL                     ; $F5A9 E1 [MC-1000A]
                  JP L_DDDF                  ; $F5AA C3 DF DD [MC-1000A]
kc_no_key:        LD A,(MODE_FLAG)           ; $F5AD 3A 06 01 <- $F567 [MC-1000A]
                  INC A                      ; $F5B0 3C [MC-1000A]
                  JR NZ,kc_ret               ; $F5B1 20 F0 [MC-1000A]
                  XOR A                      ; $F5B3 AF [MC-1000A]
                  LD (KEY_PRESSED),A         ; $F5B4 32 1D 01 [MC-1000A]
                  LD (KEY_HANDLED),A         ; $F5B7 32 1E 01 [MC-1000A]
                  JR kc_ret                  ; $F5BA 18 E7 [MC-1000A]
pause_wait:       PUSH HL                    ; $F5BC E5 <- $DDFE [MC-1000A]
                  PUSH DE                    ; $F5BD D5 [MC-1000A]
                  PUSH BC                    ; $F5BE C5 [MC-1000A]
pw_release:       XOR A                      ; $F5BF AF <- $F5C7 [MC-1000A]
                  LD (KEYSW),A               ; $F5C0 32 2E 01 [MC-1000A]
                  CALL API_KEY_POLL          ; $F5C3 CD 09 C0 [MC-1000A]
                  OR A                       ; $F5C6 B7 [MC-1000A]
                  JR NZ,pw_release           ; $F5C7 20 F6 [MC-1000A]
                  LD A,(MODE_FLAG)           ; $F5C9 3A 06 01 [MC-1000A]
                  INC A                      ; $F5CC 3C [MC-1000A]
                  JR NZ,pw_key               ; $F5CD 20 07 [MC-1000A]
                  XOR A                      ; $F5CF AF [MC-1000A]
                  LD (KEY_PRESSED),A         ; $F5D0 32 1D 01 [MC-1000A]
                  LD (KEY_HANDLED),A         ; $F5D3 32 1E 01 [MC-1000A]
pw_key:           CALL API_KEY               ; $F5D6 CD 06 C0 <- $F5CD [MC-1000A]
                  PUSH AF                    ; $F5D9 F5 [MC-1000A]
                  LD A,(MODE_FLAG)           ; $F5DA 3A 06 01 [MC-1000A]
                  INC A                      ; $F5DD 3C [MC-1000A]
                  JR NZ,pw_done              ; $F5DE 20 07 [MC-1000A]
                  XOR A                      ; $F5E0 AF [MC-1000A]
                  LD (KEY_PRESSED),A         ; $F5E1 32 1D 01 [MC-1000A]
                  LD (KEY_HANDLED),A         ; $F5E4 32 1E 01 [MC-1000A]
pw_done:          POP AF                     ; $F5E7 F1 <- $F5DE [MC-1000A]
                  POP BC                     ; $F5E8 C1 [MC-1000A]
                  POP DE                     ; $F5E9 D1 [MC-1000A]
                  POP HL                     ; $F5EA E1 [MC-1000A]
                  RET                        ; $F5EB C9 [MC-1000A]
slow_tramp:       RET NZ                     ; $F5EC C0 [MC-1000A]
                  LD A,1                     ; $F5ED 3E 01 [MC-1000A]
                  JP L_D21E                  ; $F5EF C3 1E D2 [MC-1000A]
del_tramp:        LD DE,(SNAM)               ; $F5F2 ED 5B 63 01 <- $CADF [MC-1000A]
                  LD HL,(CURSOR_POS)         ; $F5F6 2A 5B 01 [MC-1000A]
                  CALL CMP_HL_DE             ; $F5F9 CD 0B DC [MC-1000A]
                  JP Z,L_C92F                ; $F5FC CA 2F C9 [MC-1000A]
                  CALL CURSOR_HIDE           ; $F5FF CD 5B CB [MC-1000A]
                  CALL L_CB11                ; $F602 CD 11 CB [MC-1000A]
                  LD HL,(CURSOR_POS)         ; $F605 2A 5B 01 [MC-1000A]
                  DEC HL                     ; $F608 2B [MC-1000A]
                  LD (HL),$20                ; $F609 36 20 [MC-1000A]
                  LD (CURSOR_POS),HL         ; $F60B 22 5B 01 [MC-1000A]
                  CALL CURSOR_SHOW           ; $F60E CD 55 CB [MC-1000A]
                  JP L_C92F                  ; $F611 C3 2F C9 [MC-1000A]
scroll_tramp:     LDIR                       ; $F614 ED B0 <- $CA2F [MC-1000A]
                  LD A,(DLNG)                ; $F616 3A 13 01 [MC-1000A]
                  LD B,A                     ; $F619 47 [MC-1000A]
                  LD A,$20                   ; $F61A 3E 20 [MC-1000A]
sc_clear:         LD (DE),A                  ; $F61C 12 <- $F61E [MC-1000A]
                  INC DE                     ; $F61D 13 [MC-1000A]
                  DJNZ sc_clear              ; $F61E 10 FC [MC-1000A]
                  LD HL,(LINE_START)         ; $F620 2A 59 01 [MC-1000A]
                  JP L_CA34                  ; $F623 C3 34 CA [MC-1000A]

; =====================================================================
; $F626  [MC-1000A] GRAFICOS: GR6/COLOR2/HGR2/CIRCLE (ponto medio, PLOTCG/PLOTRG), 649 bytes
; =====================================================================
gr_tramp:         CP $36                     ; $F626 FE 36 <- $D4A9 [MC-1000A]
                  JR Z,gr6                   ; $F628 28 0B [MC-1000A]
                  CP $3A                     ; $F62A FE 3A [MC-1000A]
                  JR Z,gr1                   ; $F62C 28 02 [MC-1000A]
                  OR A                       ; $F62E B7 [MC-1000A]
                  RET NZ                     ; $F62F C0 [MC-1000A]
gr1:              LD A,1                     ; $F630 3E 01 <- $F62C [MC-1000A]
                  JP L_D4AC                  ; $F632 C3 AC D4 [MC-1000A]
gr6:              CALL CHRGET                ; $F635 CD A0 DD <- $F628 [MC-1000A]
                  RET NZ                     ; $F638 C0 [MC-1000A]
                  LD A,3                     ; $F639 3E 03 [MC-1000A]
                  JP L_D4AC                  ; $F63B C3 AC D4 [MC-1000A]
gr_port:          CP 1                       ; $F63E FE 01 <- $D4BF [MC-1000A]
                  LD A,$88                   ; $F640 3E 88 [MC-1000A]
                  JR Z,gr_css                ; $F642 28 0B [MC-1000A]
                  LD A,(GFX_MODE)            ; $F644 3A 58 03 [MC-1000A]
                  CP 3                       ; $F647 FE 03 [MC-1000A]
                  LD A,$98                   ; $F649 3E 98 [MC-1000A]
                  JR Z,gr_css                ; $F64B 28 02 [MC-1000A]
                  LD A,$9D                   ; $F64D 3E 9D [MC-1000A]
gr_css:           LD B,A                     ; $F64F 47 <- $F642,$F64B [MC-1000A]
                  LD A,(PALETTE)             ; $F650 3A 53 03 [MC-1000A]
                  ADD A,A                    ; $F653 87 [MC-1000A]
                  OR B                       ; $F654 B0 [MC-1000A]
                  JP L_D4C8                  ; $F655 C3 C8 D4 [MC-1000A]
coord_tramp:      LD A,(GFX_MODE)            ; $F658 3A 58 03 <- $D383 [MC-1000A]
                  DEC A                      ; $F65B 3D [MC-1000A]
                  JR Z,ct_gr                 ; $F65C 28 0E [MC-1000A]
                  DEC A                      ; $F65E 3D [MC-1000A]
                  DEC A                      ; $F65F 3D [MC-1000A]
                  LD A,B                     ; $F660 78 [MC-1000A]
                  JR Z,ct_gr6                ; $F661 28 11 [MC-1000A]
                  CP $C0                     ; $F663 FE C0 [MC-1000A]
                  JP NC,ERR_FC               ; $F665 D2 F6 DE [MC-1000A]
                  POP AF                     ; $F668 F1 [MC-1000A]
                  JP L_D397                  ; $F669 C3 97 D3 [MC-1000A]
ct_gr:            LD A,B                     ; $F66C 78 <- $F65C [MC-1000A]
                  CP $40                     ; $F66D FE 40 [MC-1000A]
                  JP NC,ERR_FC               ; $F66F D2 F6 DE [MC-1000A]
                  JR ct_x128                 ; $F672 18 05 [MC-1000A]
ct_gr6:           CP $C0                     ; $F674 FE C0 <- $F661 [MC-1000A]
                  JP NC,ERR_FC               ; $F676 D2 F6 DE [MC-1000A]
ct_x128:          POP AF                     ; $F679 F1 <- $F672 [MC-1000A]
                  CP $80                     ; $F67A FE 80 [MC-1000A]
                  JP NC,ERR_FC               ; $F67C D2 F6 DE [MC-1000A]
                  JP L_D397                  ; $F67F C3 97 D3 [MC-1000A]
color_tramp:      CP $32                     ; $F682 FE 32 <- $D528 [MC-1000A]
                  JR NZ,ct_pal0              ; $F684 20 07 [MC-1000A]
                  CALL CHRGET                ; $F686 CD A0 DD [MC-1000A]
                  LD A,1                     ; $F689 3E 01 [MC-1000A]
                  JR ct_pal                  ; $F68B 18 01 [MC-1000A]
ct_pal0:          XOR A                      ; $F68D AF <- $F684 [MC-1000A]
ct_pal:           LD (PALETTE),A             ; $F68E 32 53 03 <- $F68B [MC-1000A]
                  CALL PARSE_EQ_EXPR         ; $F691 CD 1D D5 [MC-1000A]
                  OR A                       ; $F694 B7 [MC-1000A]
                  JP M,ERR_FC                ; $F695 FA F6 DE [MC-1000A]
                  CP 4                       ; $F698 FE 04 [MC-1000A]
                  JP NC,ERR_FC               ; $F69A D2 F6 DE [MC-1000A]
                  LD (COLOR_CUR),A           ; $F69D 32 F6 00 [MC-1000A]
                  LD A,(GFX_MODE)            ; $F6A0 3A 58 03 [MC-1000A]
                  OR A                       ; $F6A3 B7 [MC-1000A]
                  RET Z                      ; $F6A4 C8 [MC-1000A]
                  LD A,(PORT80_SHADOW)       ; $F6A5 3A F5 00 [MC-1000A]
                  AND $FD                    ; $F6A8 E6 FD [MC-1000A]
                  LD B,A                     ; $F6AA 47 [MC-1000A]
                  LD A,(PALETTE)             ; $F6AB 3A 53 03 [MC-1000A]
                  ADD A,A                    ; $F6AE 87 [MC-1000A]
                  OR B                       ; $F6AF B0 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $F6B0 32 F5 00 [MC-1000A]
                  OUT ($80),A                ; $F6B3 D3 80 [MC-1000A]
                  RET                        ; $F6B5 C9 [MC-1000A]
hgr_tramp:        CP $32                     ; $F6B6 FE 32 <- $D4D6 [MC-1000A]
                  JR Z,hg2                   ; $F6B8 28 0A [MC-1000A]
                  CP $3A                     ; $F6BA FE 3A [MC-1000A]
                  JR Z,hg1                   ; $F6BC 28 02 [MC-1000A]
                  OR A                       ; $F6BE B7 [MC-1000A]
                  RET NZ                     ; $F6BF C0 [MC-1000A]
hg1:              LD A,1                     ; $F6C0 3E 01 <- $F6BC [MC-1000A]
                  JR hg_pal                  ; $F6C2 18 05 [MC-1000A]
hg2:              CALL CHRGET                ; $F6C4 CD A0 DD <- $F6B8 [MC-1000A]
                  RET NZ                     ; $F6C7 C0 [MC-1000A]
                  XOR A                      ; $F6C8 AF [MC-1000A]
hg_pal:           LD (PALETTE),A             ; $F6C9 32 53 03 <- $F6C2 [MC-1000A]
                  LD A,2                     ; $F6CC 3E 02 [MC-1000A]
                  JP L_D4AC                  ; $F6CE C3 AC D4 [MC-1000A]
circle_check:     PUSH HL                    ; $F6D1 E5 <- $DFD7 [MC-1000A]
                  LD DE,$F6F8                ; $F6D2 11 F8 F6 [MC-1000A]
                  LD B,6                     ; $F6D5 06 06 [MC-1000A]
cc_cmp:           LD A,(DE)                  ; $F6D7 1A <- $F6DE [MC-1000A]
                  CP (HL)                    ; $F6D8 BE [MC-1000A]
                  JP NZ,cc_let               ; $F6D9 C2 F4 F6 [MC-1000A]
                  INC DE                     ; $F6DC 13 [MC-1000A]
                  INC HL                     ; $F6DD 23 [MC-1000A]
                  DJNZ cc_cmp                ; $F6DE 10 F7 [MC-1000A]
cc_sp:            LD A,(HL)                  ; $F6E0 7E <- $F6E7 [MC-1000A]
                  CP $20                     ; $F6E1 FE 20 [MC-1000A]
                  JP NZ,cc_par               ; $F6E3 C2 EA F6 [MC-1000A]
                  INC HL                     ; $F6E6 23 [MC-1000A]
                  JP cc_sp                   ; $F6E7 C3 E0 F6 [MC-1000A]
cc_par:           CP $28                     ; $F6EA FE 28 <- $F6E3 [MC-1000A]
                  JP NZ,cc_let               ; $F6EC C2 F4 F6 [MC-1000A]
                  POP DE                     ; $F6EF D1 [MC-1000A]
                  POP DE                     ; $F6F0 D1 [MC-1000A]
                  JP circle_do               ; $F6F1 C3 FE F6 [MC-1000A]
cc_let:           POP HL                     ; $F6F4 E1 <- $F6D9,$F6EC [MC-1000A]
                  JP VEC_2                   ; $F6F5 C3 76 00 [MC-1000A]
; --- dados $F6F8-$F6FD: nome "CIRCLE" comparado pelo reconhecimento do comando ---
circle_name:
        defb "CIRCLE"                  ; $F6F8
circle_do:        LD A,(GFX_MODE)            ; $F6FE 3A 58 03 <- $F6F1 [MC-1000A]
                  OR A                       ; $F701 B7 [MC-1000A]
                  JP Z,L_D3AA                ; $F702 CA AA D3 [MC-1000A]
                  LD A,1                     ; $F705 3E 01 [MC-1000A]
                  LD (GFX_FLAG),A            ; $F707 32 54 03 [MC-1000A]
chunk18:          LD A,$80                   ; $F70A 3E 80 [MC-1000A]
                  LD (CIRCLE_CXLIM),A        ; $F70C 32 7E 03 [MC-1000A]
                  LD A,$C0                   ; $F70F 3E C0 [MC-1000A]
                  LD (CIRCLE_CYLIM),A        ; $F711 32 7F 03 [MC-1000A]
                  LD A,(GFX_MODE)            ; $F714 3A 58 03 [MC-1000A]
                  DEC A                      ; $F717 3D [MC-1000A]
                  JP Z,cd_m1                 ; $F718 CA 26 F7 [MC-1000A]
                  DEC A                      ; $F71B 3D [MC-1000A]
                  JP NZ,cd_parse             ; $F71C C2 2B F7 [MC-1000A]
chunk10:          XOR A                      ; $F71F AF [MC-1000A]
                  LD (CIRCLE_CXLIM),A        ; $F720 32 7E 03 [MC-1000A]
                  JP cd_parse                ; $F723 C3 2B F7 [MC-1000A]
cd_m1:            LD A,$40                   ; $F726 3E 40 <- $F718 [MC-1000A]
                  LD (CIRCLE_CYLIM),A        ; $F728 32 7F 03 [MC-1000A]
cd_parse:         PUSH HL                    ; $F72B E5 <- $F71C,$F723 [MC-1000A]
                  LD HL,$F834                ; $F72C 21 34 F8 [MC-1000A]
                  LD A,(GFX_MODE)            ; $F72F 3A 58 03 [MC-1000A]
                  CP 2                       ; $F732 FE 02 [MC-1000A]
                  JP NZ,cd_ptr               ; $F734 C2 3A F7 [MC-1000A]
                  LD HL,$F841                ; $F737 21 41 F8 [MC-1000A]
cd_ptr:           LD (CIRCLE_PLOT_PTR),HL    ; $F73A 22 80 03 <- $F734 [MC-1000A]
                  POP HL                     ; $F73D E1 [MC-1000A]
                  CALL CHRGET                ; $F73E CD A0 DD [MC-1000A]
                  CALL GET_BYTE              ; $F741 CD 99 E9 [MC-1000A]
                  LD (CIRCLE_CX),A           ; $F744 32 7A 03 [MC-1000A]
                  CALL SYNCHK                ; $F747 CD 11 DC [MC-1000A]
                  defb $2C                    ; $F74A byte inline ',' (consumido pelo CALL anterior) [MC-1000A]
                  CALL GET_BYTE              ; $F74B CD 99 E9 [MC-1000A]
                  LD (CIRCLE_CY),A           ; $F74E 32 7B 03 [MC-1000A]
                  CALL SYNCHK                ; $F751 CD 11 DC [MC-1000A]
                  defb $2C                    ; $F754 byte inline ',' (consumido pelo CALL anterior) [MC-1000A]
                  CALL EVAL_NUMERIC          ; $F755 CD BC E2 [MC-1000A]
                  LD A,(FAC_EXP)             ; $F758 3A C2 03 [MC-1000A]
                  CP $88                     ; $F75B FE 88 [MC-1000A]
                  JP NC,cd_fc                ; $F75D D2 BD F7 [MC-1000A]
                  CP $81                     ; $F760 FE 81 [MC-1000A]
                  JR C,cd_r0                 ; $F762 38 0F [MC-1000A]
                  LD A,($03C1)               ; $F764 3A C1 03 [MC-1000A]
                  OR A                       ; $F767 B7 [MC-1000A]
                  JP M,cd_fc                 ; $F768 FA BD F7 [MC-1000A]
                  PUSH HL                    ; $F76B E5 [MC-1000A]
                  CALL L_DEEA                ; $F76C CD EA DE [MC-1000A]
                  POP HL                     ; $F76F E1 [MC-1000A]
                  LD C,E                     ; $F770 4B [MC-1000A]
                  JR cd_rdone                ; $F771 18 02 [MC-1000A]
cd_r0:            LD C,0                     ; $F773 0E 00 <- $F762 [MC-1000A]
cd_rdone:         CALL SYNCHK                ; $F775 CD 11 DC <- $F771 [MC-1000A]
                  defb $29                    ; $F778 byte inline ')' (consumido pelo CALL anterior) [MC-1000A]
                  PUSH HL                    ; $F779 E5 [MC-1000A]
                  CALL gen_tables            ; $F77A CD 89 F8 [MC-1000A]
                  LD B,0                     ; $F77D 06 00 [MC-1000A]
                  LD A,C                     ; $F77F 79 [MC-1000A]
                  ADD A,A                    ; $F780 87 [MC-1000A]
                  LD E,A                     ; $F781 5F [MC-1000A]
                  LD A,3                     ; $F782 3E 03 [MC-1000A]
                  SUB E                      ; $F784 93 [MC-1000A]
                  LD L,A                     ; $F785 6F [MC-1000A]
                  LD A,0                     ; $F786 3E 00 [MC-1000A]
                  SBC A,0                    ; $F788 DE 00 [MC-1000A]
                  LD H,A                     ; $F78A 67 [MC-1000A]
cd_loop:          LD A,C                     ; $F78B 79 <- $F7B5 [MC-1000A]
                  CP B                       ; $F78C B8 [MC-1000A]
                  JP C,cd_done               ; $F78D DA B8 F7 [MC-1000A]
                  PUSH BC                    ; $F790 C5 [MC-1000A]
chunk11:          PUSH HL                    ; $F791 E5 [MC-1000A]
                  CALL plot8                 ; $F792 CD C2 F7 [MC-1000A]
                  POP HL                     ; $F795 E1 [MC-1000A]
                  POP BC                     ; $F796 C1 [MC-1000A]
                  BIT 7,H                    ; $F797 CB 7C [MC-1000A]
                  JR NZ,cd_neg               ; $F799 20 0A [MC-1000A]
                  LD A,B                     ; $F79B 78 [MC-1000A]
                  SUB C                      ; $F79C 91 [MC-1000A]
                  ADD A,A                    ; $F79D 87 [MC-1000A]
                  ADD A,A                    ; $F79E 87 [MC-1000A]
                  ADD A,10                   ; $F79F C6 0A [MC-1000A]
                  DEC C                      ; $F7A1 0D [MC-1000A]
                  JP cd_add                  ; $F7A2 C3 AA F7 [MC-1000A]
cd_neg:           LD A,B                     ; $F7A5 78 <- $F799 [MC-1000A]
                  ADD A,A                    ; $F7A6 87 [MC-1000A]
                  ADD A,A                    ; $F7A7 87 [MC-1000A]
                  ADD A,6                    ; $F7A8 C6 06 [MC-1000A]
cd_add:           LD E,A                     ; $F7AA 5F <- $F7A2 [MC-1000A]
                  LD D,0                     ; $F7AB 16 00 [MC-1000A]
                  BIT 7,E                    ; $F7AD CB 7B [MC-1000A]
                  JP Z,chunk12               ; $F7AF CA B3 F7 [MC-1000A]
                  DEC D                      ; $F7B2 15 [MC-1000A]
chunk12:          ADD HL,DE                  ; $F7B3 19 <- $F7AF [MC-1000A]
                  INC B                      ; $F7B4 04 [MC-1000A]
                  JP cd_loop                 ; $F7B5 C3 8B F7 [MC-1000A]
cd_done:          POP HL                     ; $F7B8 E1 <- $F78D [MC-1000A]
                  DEC HL                     ; $F7B9 2B [MC-1000A]
                  JP CHRGET                  ; $F7BA C3 A0 DD [MC-1000A]
cd_fc:            LD E,$1A                   ; $F7BD 1E 1A <- $F75D,$F768 [MC-1000A]
                  JP ERROR_HANDLER           ; $F7BF C3 56 D8 [MC-1000A]
plot8:            PUSH BC                    ; $F7C2 C5 <- $F792 [MC-1000A]
                  LD A,C                     ; $F7C3 79 [MC-1000A]
                  CALL plot4                 ; $F7C4 CD CD F7 [MC-1000A]
                  POP BC                     ; $F7C7 C1 [MC-1000A]
chunk13:          LD A,B                     ; $F7C8 78 [MC-1000A]
                  LD B,C                     ; $F7C9 41 [MC-1000A]
                  JP plot4                   ; $F7CA C3 CD F7 [MC-1000A]
plot4:            LD (CIRCLE_COY2),A         ; $F7CD 32 7D 03 <- $F7C4,$F7CA [MC-1000A]
                  LD A,B                     ; $F7D0 78 [MC-1000A]
                  LD (CIRCLE_COX2),A         ; $F7D1 32 7C 03 [MC-1000A]
                  LD C,0                     ; $F7D4 0E 00 [MC-1000A]
p4_loop:          PUSH BC                    ; $F7D6 C5 <- $F7DF [MC-1000A]
                  CALL plot1                 ; $F7D7 CD E3 F7 [MC-1000A]
                  POP BC                     ; $F7DA C1 [MC-1000A]
chunk14:          INC C                      ; $F7DB 0C [MC-1000A]
                  LD A,C                     ; $F7DC 79 [MC-1000A]
                  CP 4                       ; $F7DD FE 04 [MC-1000A]
                  JP NZ,p4_loop              ; $F7DF C2 D6 F7 [MC-1000A]
                  RET                        ; $F7E2 C9 [MC-1000A]
plot1:            LD A,(CIRCLE_COX2)         ; $F7E3 3A 7C 03 <- $F7D7 [MC-1000A]
chunk15:          LD E,A                     ; $F7E6 5F [MC-1000A]
                  LD A,(CIRCLE_CXLIM)        ; $F7E7 3A 7E 03 [MC-1000A]
                  LD D,A                     ; $F7EA 57 [MC-1000A]
                  LD A,(CIRCLE_CX)           ; $F7EB 3A 7A 03 [MC-1000A]
                  CALL p1_calc               ; $F7EE CD 16 F8 [MC-1000A]
                  RET C                      ; $F7F1 D8 [MC-1000A]
                  LD L,A                     ; $F7F2 6F [MC-1000A]
chunk16:          PUSH HL                    ; $F7F3 E5 [MC-1000A]
                  RR C                       ; $F7F4 CB 19 [MC-1000A]
                  LD A,(CIRCLE_COY2)         ; $F7F6 3A 7D 03 [MC-1000A]
                  LD E,A                     ; $F7F9 5F [MC-1000A]
                  LD A,(CIRCLE_CYLIM)        ; $F7FA 3A 7F 03 [MC-1000A]
                  LD D,A                     ; $F7FD 57 [MC-1000A]
                  LD A,(CIRCLE_CY)           ; $F7FE 3A 7B 03 [MC-1000A]
                  CALL p1_calc               ; $F801 CD 16 F8 [MC-1000A]
                  JP C,p1_ret                ; $F804 DA 14 F8 [MC-1000A]
                  LD B,A                     ; $F807 47 [MC-1000A]
                  LD ($0359),A               ; $F808 32 59 03 [MC-1000A]
                  POP HL                     ; $F80B E1 [MC-1000A]
                  LD A,L                     ; $F80C 7D [MC-1000A]
                  LD ($035A),A               ; $F80D 32 5A 03 [MC-1000A]
                  LD HL,(CIRCLE_PLOT_PTR)    ; $F810 2A 80 03 [MC-1000A]
                  JP (HL)                    ; $F813 E9 [MC-1000A]
p1_ret:           POP HL                     ; $F814 E1 <- $F804 [MC-1000A]
                  RET                        ; $F815 C9 [MC-1000A]
p1_calc:          BIT 0,C                    ; $F816 CB 41 <- $F7EE,$F801 [MC-1000A]
                  JP NZ,p1_sub               ; $F818 C2 20 F8 [MC-1000A]
                  ADD A,E                    ; $F81B 83 [MC-1000A]
                  RET C                      ; $F81C D8 [MC-1000A]
                  JP p1_lim                  ; $F81D C3 22 F8 [MC-1000A]
p1_sub:           SUB E                      ; $F820 93 <- $F818 [MC-1000A]
                  RET C                      ; $F821 D8 [MC-1000A]
p1_lim:           LD B,A                     ; $F822 47 <- $F81D [MC-1000A]
                  LD A,D                     ; $F823 7A [MC-1000A]
                  OR A                       ; $F824 B7 [MC-1000A]
                  JP Z,p1_ok                 ; $F825 CA 2F F8 [MC-1000A]
                  CP B                       ; $F828 B8 [MC-1000A]
                  JP Z,p1_clip               ; $F829 CA 32 F8 [MC-1000A]
                  JP C,p1_clip               ; $F82C DA 32 F8 [MC-1000A]
p1_ok:            LD A,B                     ; $F82F 78 <- $F825 [MC-1000A]
                  OR A                       ; $F830 B7 [MC-1000A]
                  RET                        ; $F831 C9 [MC-1000A]
p1_clip:          SCF                        ; $F832 37 <- $F829,$F82C [MC-1000A]
                  RET                        ; $F833 C9 [MC-1000A]
plotcg:           LD E,A                     ; $F834 5F [MC-1000A]
                  AND 3                      ; $F835 E6 03 [MC-1000A]
                  LD C,A                     ; $F837 4F [MC-1000A]
                  LD A,E                     ; $F838 7B [MC-1000A]
                  RRCA                       ; $F839 0F [MC-1000A]
                  RRCA                       ; $F83A 0F [MC-1000A]
                  AND $3F                    ; $F83B E6 3F [MC-1000A]
                  SCF                        ; $F83D 37 [MC-1000A]
                  JP plot_addr               ; $F83E C3 4F F8 [MC-1000A]
plotrg:           LD E,A                     ; $F841 5F [MC-1000A]
                  AND 7                      ; $F842 E6 07 [MC-1000A]
                  LD C,A                     ; $F844 4F [MC-1000A]
                  LD A,E                     ; $F845 7B [MC-1000A]
                  RRCA                       ; $F846 0F [MC-1000A]
                  RRCA                       ; $F847 0F [MC-1000A]
                  RRCA                       ; $F848 0F [MC-1000A]
                  AND $1F                    ; $F849 E6 1F [MC-1000A]
                  OR A                       ; $F84B B7 [MC-1000A]
                  JP plot_addr               ; $F84C C3 4F F8 [MC-1000A]
plot_addr:        PUSH AF                    ; $F84F F5 <- $F83E,$F84C [MC-1000A]
                  LD E,A                     ; $F850 5F [MC-1000A]
                  LD L,B                     ; $F851 68 [MC-1000A]
                  LD H,0                     ; $F852 26 00 [MC-1000A]
                  ADD HL,HL                  ; $F854 29 [MC-1000A]
                  ADD HL,HL                  ; $F855 29 [MC-1000A]
                  ADD HL,HL                  ; $F856 29 [MC-1000A]
                  ADD HL,HL                  ; $F857 29 [MC-1000A]
                  ADD HL,HL                  ; $F858 29 [MC-1000A]
                  SET 7,H                    ; $F859 CB FC [MC-1000A]
                  LD B,0                     ; $F85B 06 00 [MC-1000A]
                  LD A,C                     ; $F85D 79 [MC-1000A]
                  LD C,E                     ; $F85E 4B [MC-1000A]
                  ADD HL,BC                  ; $F85F 09 [MC-1000A]
                  LD C,A                     ; $F860 4F [MC-1000A]
                  POP AF                     ; $F861 F1 [MC-1000A]
                  JP C,cg_write              ; $F862 DA 68 F8 [MC-1000A]
                  JP rg_write                ; $F865 C3 7D F8 [MC-1000A]
cg_write:         LD DE,$F89F                ; $F868 11 9F F8 <- $F862 [MC-1000A]
                  LD B,0                     ; $F86B 06 00 [MC-1000A]
                  EX DE,HL                   ; $F86D EB [MC-1000A]
                  ADD HL,BC                  ; $F86E 09 [MC-1000A]
                  LD A,(HL)                  ; $F86F 7E [MC-1000A]
                  EX DE,HL                   ; $F870 EB [MC-1000A]
                  AND (HL)                   ; $F871 A6 [MC-1000A]
                  LD (HL),A                  ; $F872 77 [MC-1000A]
cg_write2:        LD DE,$0382                ; $F873 11 82 03 [MC-1000A]
                  EX DE,HL                   ; $F876 EB [MC-1000A]
cg_write3:        ADD HL,BC                  ; $F877 09 [MC-1000A]
                  LD A,(HL)                  ; $F878 7E [MC-1000A]
                  EX DE,HL                   ; $F879 EB [MC-1000A]
                  OR (HL)                    ; $F87A B6 [MC-1000A]
                  LD (HL),A                  ; $F87B 77 [MC-1000A]
                  RET                        ; $F87C C9 [MC-1000A]
rg_write:         LD DE,$F8A7                ; $F87D 11 A7 F8 <- $F865 [MC-1000A]
rg_write2:        LD B,0                     ; $F880 06 00 [MC-1000A]
rg_write3:        EX DE,HL                   ; $F882 EB [MC-1000A]
rg_write4:        ADD HL,BC                  ; $F883 09 [MC-1000A]
rg_write5:        LD A,(HL)                  ; $F884 7E [MC-1000A]
                  EX DE,HL                   ; $F885 EB [MC-1000A]
                  OR (HL)                    ; $F886 B6 [MC-1000A]
                  LD (HL),A                  ; $F887 77 [MC-1000A]
                  RET                        ; $F888 C9 [MC-1000A]
gen_tables:       LD HL,$0382                ; $F889 21 82 03 <- $F77A [MC-1000A]
                  LD A,(COLOR_CUR)           ; $F88C 3A F6 00 [MC-1000A]
                  RRCA                       ; $F88F 0F [MC-1000A]
                  RRCA                       ; $F890 0F [MC-1000A]
                  LD (HL),A                  ; $F891 77 [MC-1000A]
                  INC HL                     ; $F892 23 [MC-1000A]
                  RRCA                       ; $F893 0F [MC-1000A]
                  RRCA                       ; $F894 0F [MC-1000A]
                  LD (HL),A                  ; $F895 77 [MC-1000A]
                  INC HL                     ; $F896 23 [MC-1000A]
                  RRCA                       ; $F897 0F [MC-1000A]
                  RRCA                       ; $F898 0F [MC-1000A]
                  LD (HL),A                  ; $F899 77 [MC-1000A]
                  INC HL                     ; $F89A 23 [MC-1000A]
                  RRCA                       ; $F89B 0F [MC-1000A]
                  RRCA                       ; $F89C 0F [MC-1000A]
                  LD (HL),A                  ; $F89D 77 [MC-1000A]
                  RET                        ; $F89E C9 [MC-1000A]
; --- dados $F89F-$F8A6: mascaras CG (2bpp) do PLOTCG/CIRCLE [MC-1000A] ---
mask_table:
        defb $3F,$CF,$F3,$FC,$00,$00,$00,$00  ; $F89F ?....... [MC-1000A]
; --- dados $F8A7-$F8AE: mascaras RG (1bpp) do PLOTRG/CIRCLE [MC-1000A] ---
rg_mask_table:
        defb $80,$40,$20,$10,$08,$04,$02,$01  ; $F8A7 .@ ..... [MC-1000A]

; =====================================================================
; $F8AF  [MC-1000A] RESIDENTE CLEAR2 frag_check: reconhecimento CLEAR2/CLEAR + stub de array
; =====================================================================
clear2_check:     CP $32                     ; $F8AF FE 32 <- $DF1F [MC-1000A]
                  JR NZ,plain_clear          ; $F8B1 20 22 [MC-1000A]
                  DEC HL                     ; $F8B3 2B [MC-1000A]
                  LD A,(HL)                  ; $F8B4 7E [MC-1000A]
                  INC HL                     ; $F8B5 23 [MC-1000A]
                  CP $20                     ; $F8B6 FE 20 [MC-1000A]
                  JR Z,plain_clear           ; $F8B8 28 1B [MC-1000A]
                  INC HL                     ; $F8BA 23 [MC-1000A]
                  LD A,(HL)                  ; $F8BB 7E [MC-1000A]
                  DEC HL                     ; $F8BC 2B [MC-1000A]
                  SUB $30                    ; $F8BD D6 30 [MC-1000A]
                  CP 10                      ; $F8BF FE 0A [MC-1000A]
                  JR C,plain_clear           ; $F8C1 38 12 [MC-1000A]
do_clear2:        POP BC                     ; $F8C3 C1 [MC-1000A]
                  LD (CLEAR2_RET),BC         ; $F8C4 ED 43 CB 00 [MC-1000A]
                  LD BC,$CC2C                ; $F8C8 01 2C CC [MC-1000A]
                  PUSH BC                    ; $F8CB C5 [MC-1000A]
                  CALL CHRGET                ; $F8CC CD A0 DD [MC-1000A]
                  JP Z,c2_noargs             ; $F8CF CA DF FC [MC-1000A]
                  JP parse_args              ; $F8D2 C3 B5 FC [MC-1000A]
plain_clear:      LD A,(HL)                  ; $F8D5 7E <- $F8B1,$F8B8,$F8C1 [MC-1000A]
                  OR A                       ; $F8D6 B7 [MC-1000A]
                  JR Z,plain_noargs          ; $F8D7 28 10 [MC-1000A]
                  CP $3A                     ; $F8D9 FE 3A [MC-1000A]
                  JR Z,plain_noargs          ; $F8DB 28 0C [MC-1000A]
                  LD A,(INT_FLAG)            ; $F8DD 3A CA 00 [MC-1000A]
                  OR A                       ; $F8E0 B7 [MC-1000A]
                  JR Z,plain_orig            ; $F8E1 28 03 [MC-1000A]
                  JP parse_args              ; $F8E3 C3 B5 FC [MC-1000A]
plain_orig:       JP CLEAR_ARGS              ; $F8E6 C3 22 DF <- $F8E1 [MC-1000A]
plain_noargs:     LD A,(INT_FLAG)            ; $F8E9 3A CA 00 <- $F8D7,$F8DB [MC-1000A]
                  OR A                       ; $F8EC B7 [MC-1000A]
                  JR Z,to_d9b1               ; $F8ED 28 0A [MC-1000A]
                  LD A,($0393)               ; $F8EF 3A 93 03 [MC-1000A]
                  CP $38                     ; $F8F2 FE 38 [MC-1000A]
                  JR C,to_d9b1               ; $F8F4 38 03 [MC-1000A]
                  JP c2_noargs               ; $F8F6 C3 DF FC [MC-1000A]
to_d9b1:          JP CLEAR_NOARGS            ; $F8F9 C3 B1 D9 <- $F8ED,$F8F4 [MC-1000A]
array_stub:       LD A,(ARRAY_FLAG)          ; $F8FC 3A 8F 03 [MC-1000A]
                  RET                        ; $F8FF C9 [MC-1000A]

; =====================================================================
; $F900  [MC-1000A] CORRECOES frente B (E/S, cassete, IRQ/AY, shape, SOUND, impressora): trampolins no padding
; =====================================================================
reg7_cfg:         LD A,(AY_REG7_SHADOW)      ; $F900 3A 50 01 <- $F9B8,$FAA0,$FAA9,$FB14 [MC-1000A]
                  OR $40                     ; $F903 F6 40 [MC-1000A]
                  AND $7F                    ; $F905 E6 7F [MC-1000A]
                  LD (AY_REG7_SHADOW),A      ; $F907 32 50 01 [MC-1000A]
                  PUSH AF                    ; $F90A F5 [MC-1000A]
                  LD A,7                     ; $F90B 3E 07 [MC-1000A]
                  OUT ($20),A                ; $F90D D3 20 [MC-1000A]
                  POP AF                     ; $F90F F1 [MC-1000A]
                  OUT ($60),A                ; $F910 D3 60 [MC-1000A]
                  RET                        ; $F912 C9 [MC-1000A]
prn_timeout:      PUSH AF                    ; $F913 F5 <- $C0CB [MC-1000A]
                  PUSH BC                    ; $F914 C5 [MC-1000A]
                  LD BC,0                    ; $F915 01 00 00 [MC-1000A]
prn_loop:         CALL PRN_STATUS            ; $F918 CD DA C0 <- $F920 [MC-1000A]
                  JR NC,prn_ready            ; $F91B 30 09 [MC-1000A]
                  DEC BC                     ; $F91D 0B [MC-1000A]
                  LD A,B                     ; $F91E 78 [MC-1000A]
                  OR C                       ; $F91F B1 [MC-1000A]
                  JR NZ,prn_loop             ; $F920 20 F6 [MC-1000A]
                  POP BC                     ; $F922 C1 [MC-1000A]
                  POP AF                     ; $F923 F1 [MC-1000A]
                  SCF                        ; $F924 37 [MC-1000A]
                  RET                        ; $F925 C9 [MC-1000A]
prn_ready:        POP BC                     ; $F926 C1 <- $F91B [MC-1000A]
                  LD A,C                     ; $F927 79 [MC-1000A]
                  OUT ($05),A                ; $F928 D3 05 [MC-1000A]
                  XOR A                      ; $F92A AF [MC-1000A]
                  OUT ($04),A                ; $F92B D3 04 [MC-1000A]
                  POP AF                     ; $F92D F1 [MC-1000A]
                  OR A                       ; $F92E B7 [MC-1000A]
                  RET                        ; $F92F C9 [MC-1000A]
beep_new:         PUSH HL                    ; $F930 E5 <- $C0FC [MC-1000A]
                  PUSH BC                    ; $F931 C5 [MC-1000A]
                  PUSH AF                    ; $F932 F5 [MC-1000A]
                  LD A,I                     ; $F933 ED 57 [MC-1000A]
                  JP PO,beep_was_di          ; $F935 E2 3C F9 [MC-1000A]
                  LD A,1                     ; $F938 3E 01 [MC-1000A]
                  JR beep_mark               ; $F93A 18 01 [MC-1000A]
beep_was_di:      XOR A                      ; $F93C AF <- $F935 [MC-1000A]
beep_mark:        PUSH AF                    ; $F93D F5 <- $F93A [MC-1000A]
                  DI                         ; $F93E F3 [MC-1000A]
                  LD HL,$C11F                ; $F93F 21 1F C1 [MC-1000A]
                  LD C,4                     ; $F942 0E 04 [MC-1000A]
beep_save:        LD A,(HL)                  ; $F944 7E <- $F94D [MC-1000A]
                  OUT ($20),A                ; $F945 D3 20 [MC-1000A]
                  IN A,($40)                 ; $F947 DB 40 [MC-1000A]
                  PUSH AF                    ; $F949 F5 [MC-1000A]
                  INC HL                     ; $F94A 23 [MC-1000A]
                  INC HL                     ; $F94B 23 [MC-1000A]
                  DEC C                      ; $F94C 0D [MC-1000A]
                  JR NZ,beep_save            ; $F94D 20 F5 [MC-1000A]
                  LD HL,$C11F                ; $F94F 21 1F C1 [MC-1000A]
                  LD C,4                     ; $F952 0E 04 [MC-1000A]
beep_write:       LD A,(HL)                  ; $F954 7E <- $F95D [MC-1000A]
                  OUT ($20),A                ; $F955 D3 20 [MC-1000A]
                  INC HL                     ; $F957 23 [MC-1000A]
                  LD A,(HL)                  ; $F958 7E [MC-1000A]
                  OUT ($60),A                ; $F959 D3 60 [MC-1000A]
                  INC HL                     ; $F95B 23 [MC-1000A]
                  DEC C                      ; $F95C 0D [MC-1000A]
                  JR NZ,beep_write           ; $F95D 20 F5 [MC-1000A]
                  LD BC,$30                  ; $F95F 01 30 00 [MC-1000A]
                  CALL DELAY                 ; $F962 CD 0E C3 [MC-1000A]
                  POP AF                     ; $F965 F1 [MC-1000A]
                  LD C,A                     ; $F966 4F [MC-1000A]
                  LD A,13                    ; $F967 3E 0D [MC-1000A]
                  OUT ($20),A                ; $F969 D3 20 [MC-1000A]
                  LD A,C                     ; $F96B 79 [MC-1000A]
                  OUT ($60),A                ; $F96C D3 60 [MC-1000A]
                  POP AF                     ; $F96E F1 [MC-1000A]
                  LD C,A                     ; $F96F 4F [MC-1000A]
                  LD A,10                    ; $F970 3E 0A [MC-1000A]
                  OUT ($20),A                ; $F972 D3 20 [MC-1000A]
                  LD A,C                     ; $F974 79 [MC-1000A]
                  OUT ($60),A                ; $F975 D3 60 [MC-1000A]
                  POP AF                     ; $F977 F1 [MC-1000A]
                  LD B,A                     ; $F978 47 [MC-1000A]
                  POP AF                     ; $F979 F1 [MC-1000A]
                  LD C,A                     ; $F97A 4F [MC-1000A]
                  LD A,4                     ; $F97B 3E 04 [MC-1000A]
                  OUT ($20),A                ; $F97D D3 20 [MC-1000A]
                  LD A,C                     ; $F97F 79 [MC-1000A]
                  OUT ($60),A                ; $F980 D3 60 [MC-1000A]
                  LD A,B                     ; $F982 78 [MC-1000A]
                  LD (AY_REG7_SHADOW),A      ; $F983 32 50 01 [MC-1000A]
                  LD C,A                     ; $F986 4F [MC-1000A]
                  LD A,7                     ; $F987 3E 07 [MC-1000A]
                  OUT ($20),A                ; $F989 D3 20 [MC-1000A]
                  LD A,C                     ; $F98B 79 [MC-1000A]
                  OUT ($60),A                ; $F98C D3 60 [MC-1000A]
                  POP AF                     ; $F98E F1 [MC-1000A]
                  OR A                       ; $F98F B7 [MC-1000A]
                  JR Z,beep_no_ei            ; $F990 28 01 [MC-1000A]
                  EI                         ; $F992 FB [MC-1000A]
beep_no_ei:       POP AF                     ; $F993 F1 <- $F990 [MC-1000A]
                  POP BC                     ; $F994 C1 [MC-1000A]
                  POP HL                     ; $F995 E1 [MC-1000A]
                  RET                        ; $F996 C9 [MC-1000A]
ay15_read:        PUSH BC                    ; $F997 C5 <- $C465 [MC-1000A]
                  PUSH AF                    ; $F998 F5 [MC-1000A]
                  LD A,I                     ; $F999 ED 57 [MC-1000A]
                  JP PO,ay15_was_di          ; $F99B E2 A8 F9 [MC-1000A]
                  DI                         ; $F99E F3 [MC-1000A]
                  LD A,15                    ; $F99F 3E 0F [MC-1000A]
                  OUT ($20),A                ; $F9A1 D3 20 [MC-1000A]
                  IN A,($40)                 ; $F9A3 DB 40 [MC-1000A]
                  EI                         ; $F9A5 FB [MC-1000A]
                  JR ay15_merge              ; $F9A6 18 07 [MC-1000A]
ay15_was_di:      DI                         ; $F9A8 F3 <- $F99B [MC-1000A]
                  LD A,15                    ; $F9A9 3E 0F [MC-1000A]
                  OUT ($20),A                ; $F9AB D3 20 [MC-1000A]
                  IN A,($40)                 ; $F9AD DB 40 [MC-1000A]
ay15_merge:       PUSH AF                    ; $F9AF F5 <- $F9A6 [MC-1000A]
                  POP BC                     ; $F9B0 C1 [MC-1000A]
                  POP AF                     ; $F9B1 F1 [MC-1000A]
                  LD A,B                     ; $F9B2 78 [MC-1000A]
                  POP BC                     ; $F9B3 C1 [MC-1000A]
                  RET                        ; $F9B4 C9 [MC-1000A]
scan_cfg:         LD BC,$FE00                ; $F9B5 01 00 FE <- $C392 [MC-1000A]
                  CALL reg7_cfg              ; $F9B8 CD 00 F9 [MC-1000A]
                  JP L_C395                  ; $F9BB C3 95 C3 [MC-1000A]
irq_entry:        DI                         ; $F9BE F3 <- $C55F [MC-1000A]
                  PUSH AF                    ; $F9BF F5 [MC-1000A]
                  PUSH HL                    ; $F9C0 E5 [MC-1000A]
                  PUSH DE                    ; $F9C1 D5 [MC-1000A]
                  PUSH BC                    ; $F9C2 C5 [MC-1000A]
                  LD A,7                     ; $F9C3 3E 07 [MC-1000A]
                  OUT ($20),A                ; $F9C5 D3 20 [MC-1000A]
                  IN A,($40)                 ; $F9C7 DB 40 [MC-1000A]
                  PUSH AF                    ; $F9C9 F5 [MC-1000A]
                  JP L_C564                  ; $F9CA C3 64 C5 [MC-1000A]
irq_exit:         POP AF                     ; $F9CD F1 <- $C59A [MC-1000A]
                  AND $C0                    ; $F9CE E6 C0 [MC-1000A]
                  LD B,A                     ; $F9D0 47 [MC-1000A]
                  LD A,(AY_REG7_SHADOW)      ; $F9D1 3A 50 01 [MC-1000A]
                  AND $3F                    ; $F9D4 E6 3F [MC-1000A]
                  OR B                       ; $F9D6 B0 [MC-1000A]
                  LD (AY_REG7_SHADOW),A      ; $F9D7 32 50 01 [MC-1000A]
                  PUSH AF                    ; $F9DA F5 [MC-1000A]
                  LD A,7                     ; $F9DB 3E 07 [MC-1000A]
                  OUT ($20),A                ; $F9DD D3 20 [MC-1000A]
                  POP AF                     ; $F9DF F1 [MC-1000A]
                  OUT ($60),A                ; $F9E0 D3 60 [MC-1000A]
                  JP L_C5AA                  ; $F9E2 C3 AA C5 [MC-1000A]
cas_error_msg:    LD A,(MODE_FLAG)           ; $F9E5 3A 06 01 <- $FA1B,$FA27,$FA9C,$FC6A,$FCB2 [MC-1000A]
                  INC A                      ; $F9E8 3C [MC-1000A]
                  CALL NZ,HOME_INIT          ; $F9E9 C4 CE C7 [MC-1000A]
                  LD HL,$C2B5                ; $F9EC 21 B5 C2 [MC-1000A]
                  CALL PRINT_STR             ; $F9EF CD DE C0 [MC-1000A]
cas_error_nomsg:  LD A,1                     ; $F9F2 3E 01 <- $FA0A [MC-1000A]
                  OUT ($80),A                ; $F9F4 D3 80 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $F9F6 32 F5 00 [MC-1000A]
                  LD A,(MODE_FLAG)           ; $F9F9 3A 06 01 [MC-1000A]
                  INC A                      ; $F9FC 3C [MC-1000A]
                  JR Z,cas_err_basic         ; $F9FD 28 06 [MC-1000A]
                  LD SP,$0200                ; $F9FF 31 00 02 [MC-1000A]
                  JP CAS_LOAD_NAME           ; $FA02 C3 62 C1 [MC-1000A]
cas_err_basic:    EI                         ; $FA05 FB <- $F9FD [MC-1000A]
                  LD A,1                     ; $FA06 3E 01 [MC-1000A]
                  OR A                       ; $FA08 B7 [MC-1000A]
                  RET                        ; $FA09 C9 [MC-1000A]
cas_parity_exit:  JP Z,cas_error_nomsg       ; $FA0A CA F2 F9 <- $C2B1 [MC-1000A]
                  LD SP,$0200                ; $FA0D 31 00 02 [MC-1000A]
                  JP CAS_LOAD_NAME           ; $FA10 C3 62 C1 [MC-1000A]
cas_pulse_cal:    CALL cas_pulse             ; $FA13 CD 2A FA <- $C23F,$FC3F [MC-1000A]
                  RET NC                     ; $FA16 D0 [MC-1000A]
                  POP AF                     ; $FA17 F1 [MC-1000A]
                  POP AF                     ; $FA18 F1 [MC-1000A]
                  POP AF                     ; $FA19 F1 [MC-1000A]
                  POP AF                     ; $FA1A F1 [MC-1000A]
                  JP cas_error_msg           ; $FA1B C3 E5 F9 [MC-1000A]
cas_pulse_byte:   CALL cas_pulse             ; $FA1E CD 2A FA <- $C274,$C283,$C28E,$FC79,$FC92,$FC9C [MC-1000A]
                  RET NC                     ; $FA21 D0 [MC-1000A]
                  POP AF                     ; $FA22 F1 [MC-1000A]
                  POP AF                     ; $FA23 F1 [MC-1000A]
                  POP AF                     ; $FA24 F1 [MC-1000A]
                  POP AF                     ; $FA25 F1 [MC-1000A]
                  POP AF                     ; $FA26 F1 [MC-1000A]
                  JP cas_error_msg           ; $FA27 C3 E5 F9 [MC-1000A]
cas_pulse:        PUSH DE                    ; $FA2A D5 <- $C137,$FA13,$FA1E [MC-1000A]
                  PUSH BC                    ; $FA2B C5 [MC-1000A]
                  LD D,0                     ; $FA2C 16 00 [MC-1000A]
                  LD A,15                    ; $FA2E 3E 0F [MC-1000A]
                  OUT ($20),A                ; $FA30 D3 20 [MC-1000A]
                  LD E,6                     ; $FA32 1E 06 [MC-1000A]
                  LD BC,0                    ; $FA34 01 00 00 [MC-1000A]
cas_wait_high:    IN A,($40)                 ; $FA37 DB 40 <- $FA3C,$FA3F,$FA42 [MC-1000A]
                  RLCA                       ; $FA39 07 [MC-1000A]
                  JR NC,cas_wait_low_init    ; $FA3A 30 0A [MC-1000A]
                  DJNZ cas_wait_high         ; $FA3C 10 F9 [MC-1000A]
                  DEC C                      ; $FA3E 0D [MC-1000A]
                  JR NZ,cas_wait_high        ; $FA3F 20 F6 [MC-1000A]
                  DEC E                      ; $FA41 1D [MC-1000A]
                  JR NZ,cas_wait_high        ; $FA42 20 F3 [MC-1000A]
                  JR cas_timeout             ; $FA44 18 1E [MC-1000A]
cas_wait_low_init:LD E,6                     ; $FA46 1E 06 <- $FA3A [MC-1000A]
                  LD BC,0                    ; $FA48 01 00 00 [MC-1000A]
cas_wait_low:     IN A,($40)                 ; $FA4B DB 40 <- $FA50,$FA53,$FA56 [MC-1000A]
                  RLCA                       ; $FA4D 07 [MC-1000A]
                  JR C,cas_count_init        ; $FA4E 38 0A [MC-1000A]
                  DJNZ cas_wait_low          ; $FA50 10 F9 [MC-1000A]
                  DEC C                      ; $FA52 0D [MC-1000A]
                  JR NZ,cas_wait_low         ; $FA53 20 F6 [MC-1000A]
                  DEC E                      ; $FA55 1D [MC-1000A]
                  JR NZ,cas_wait_low         ; $FA56 20 F3 [MC-1000A]
                  JR cas_timeout             ; $FA58 18 0A [MC-1000A]
cas_count_init:   LD B,0                     ; $FA5A 06 00 <- $FA4E [MC-1000A]
cas_count:        IN A,($40)                 ; $FA5C DB 40 <- $FA62 [MC-1000A]
                  RLCA                       ; $FA5E 07 [MC-1000A]
                  JR NC,cas_done             ; $FA5F 30 07 [MC-1000A]
                  INC D                      ; $FA61 14 [MC-1000A]
                  DJNZ cas_count             ; $FA62 10 F8 [MC-1000A]
cas_timeout:      POP BC                     ; $FA64 C1 <- $FA44,$FA58 [MC-1000A]
                  POP DE                     ; $FA65 D1 [MC-1000A]
                  SCF                        ; $FA66 37 [MC-1000A]
                  RET                        ; $FA67 C9 [MC-1000A]
cas_done:         LD A,D                     ; $FA68 7A <- $FA5F [MC-1000A]
                  POP BC                     ; $FA69 C1 [MC-1000A]
                  POP DE                     ; $FA6A D1 [MC-1000A]
                  OR A                       ; $FA6B B7 [MC-1000A]
                  RET                        ; $FA6C C9 [MC-1000A]
cas_load_validate:PUSH BC                    ; $FA6D C5 <- $C198 [MC-1000A]
                  LD A,E                     ; $FA6E 7B [MC-1000A]
                  SUB L                      ; $FA6F 95 [MC-1000A]
                  LD C,A                     ; $FA70 4F [MC-1000A]
                  LD A,D                     ; $FA71 7A [MC-1000A]
                  SBC A,H                    ; $FA72 9C [MC-1000A]
                  LD B,A                     ; $FA73 47 [MC-1000A]
                  JR C,cas_load_reject       ; $FA74 38 25 [MC-1000A]
                  OR C                       ; $FA76 B1 [MC-1000A]
                  JR Z,cas_load_reject       ; $FA77 28 22 [MC-1000A]
                  LD HL,(CAS_START)          ; $FA79 2A FB 00 [MC-1000A]
                  LD A,H                     ; $FA7C 7C [MC-1000A]
                  OR A                       ; $FA7D B7 [MC-1000A]
                  JR Z,cas_load_reject       ; $FA7E 28 1B [MC-1000A]
                  ADD HL,BC                  ; $FA80 09 [MC-1000A]
                  JR C,cas_load_reject       ; $FA81 38 18 [MC-1000A]
                  LD A,H                     ; $FA83 7C [MC-1000A]
                  CP $C1                     ; $FA84 FE C1 [MC-1000A]
                  JR NC,cas_load_reject      ; $FA86 30 13 [MC-1000A]
                  CP $C0                     ; $FA88 FE C0 [MC-1000A]
                  JR NZ,cas_load_ok          ; $FA8A 20 04 [MC-1000A]
                  LD A,L                     ; $FA8C 7D [MC-1000A]
                  OR A                       ; $FA8D B7 [MC-1000A]
                  JR NZ,cas_load_reject      ; $FA8E 20 0B [MC-1000A]
cas_load_ok:      LD (CAS_END),HL            ; $FA90 22 FD 00 <- $FA8A [MC-1000A]
                  EX DE,HL                   ; $FA93 EB [MC-1000A]
                  LD HL,(CAS_START)          ; $FA94 2A FB 00 [MC-1000A]
                  POP BC                     ; $FA97 C1 [MC-1000A]
                  JP L_C1AA                  ; $FA98 C3 AA C1 [MC-1000A]
cas_load_reject:  POP BC                     ; $FA9B C1 <- $FA74,$FA77,$FA7E,$FA81,$FA86,$FA8E [MC-1000A]
                  JP cas_error_msg           ; $FA9C C3 E5 F9 [MC-1000A]
cas_load_entry:   DI                         ; $FA9F F3 <- $C162 [MC-1000A]
                  CALL reg7_cfg              ; $FAA0 CD 00 F9 [MC-1000A]
                  LD A,1                     ; $FAA3 3E 01 [MC-1000A]
                  JP L_C165                  ; $FAA5 C3 65 C1 [MC-1000A]
cas_data_entry:   DI                         ; $FAA8 F3 <- $C188 [MC-1000A]
                  CALL reg7_cfg              ; $FAA9 CD 00 F9 [MC-1000A]
                  CALL CAS_READ_BYTE         ; $FAAC CD 6E C2 [MC-1000A]
                  JP L_C18B                  ; $FAAF C3 8B C1 [MC-1000A]
cas_name_ret:     LD A,(MODE_FLAG)           ; $FAB2 3A 06 01 <- $C183 [MC-1000A]
                  INC A                      ; $FAB5 3C [MC-1000A]
                  JP NZ,CAS_LOAD_DATA        ; $FAB6 C2 88 C1 [MC-1000A]
                  EI                         ; $FAB9 FB [MC-1000A]
                  RET                        ; $FABA C9 [MC-1000A]
cas_data_ret:     LD A,(MODE_FLAG)           ; $FABB 3A 06 01 <- $C1B5 [MC-1000A]
                  INC A                      ; $FABE 3C [MC-1000A]
                  JR NZ,cas_tload_go         ; $FABF 20 0C [MC-1000A]
                  LD A,1                     ; $FAC1 3E 01 [MC-1000A]
                  OUT ($80),A                ; $FAC3 D3 80 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $FAC5 32 F5 00 [MC-1000A]
                  EI                         ; $FAC8 FB [MC-1000A]
                  XOR A                      ; $FAC9 AF [MC-1000A]
                  LD A,1                     ; $FACA 3E 01 [MC-1000A]
                  RET                        ; $FACC C9 [MC-1000A]
cas_tload_go:     LD A,1                     ; $FACD 3E 01 <- $FABF [MC-1000A]
                  OUT ($80),A                ; $FACF D3 80 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $FAD1 32 F5 00 [MC-1000A]
                  LD HL,$0200                ; $FAD4 21 00 02 [MC-1000A]
                  LD SP,$0200                ; $FAD7 31 00 02 [MC-1000A]
                  LD A,$C9                   ; $FADA 3E C9 [MC-1000A]
                  LD (JOBM),A                ; $FADC 32 30 01 [MC-1000A]
                  XOR A                      ; $FADF AF [MC-1000A]
                  LD (SCREEN_END_LO),A       ; $FAE0 32 5E 01 [MC-1000A]
                  LD (MODE_FLAG),A           ; $FAE3 32 06 01 [MC-1000A]
                  LD (KEY0),A                ; $FAE6 32 1B 01 [MC-1000A]
                  EI                         ; $FAE9 FB [MC-1000A]
                  JP (HL)                    ; $FAEA E9 [MC-1000A]
cas_save_entry:   DI                         ; $FAEB F3 <- $C4B7 [MC-1000A]
                  PUSH HL                    ; $FAEC E5 [MC-1000A]
                  PUSH DE                    ; $FAED D5 [MC-1000A]
                  PUSH BC                    ; $FAEE C5 [MC-1000A]
                  LD HL,(CAS_START)          ; $FAEF 2A FB 00 [MC-1000A]
                  LD DE,(CAS_END)            ; $FAF2 ED 5B FD 00 [MC-1000A]
                  LD A,H                     ; $FAF6 7C [MC-1000A]
                  OR A                       ; $FAF7 B7 [MC-1000A]
                  JR Z,cas_save_reject       ; $FAF8 28 22 [MC-1000A]
                  LD A,E                     ; $FAFA 7B [MC-1000A]
                  SUB L                      ; $FAFB 95 [MC-1000A]
                  LD C,A                     ; $FAFC 4F [MC-1000A]
                  LD A,D                     ; $FAFD 7A [MC-1000A]
                  SBC A,H                    ; $FAFE 9C [MC-1000A]
                  JR C,cas_save_reject       ; $FAFF 38 1B [MC-1000A]
                  OR C                       ; $FB01 B1 [MC-1000A]
                  JR Z,cas_save_reject       ; $FB02 28 18 [MC-1000A]
                  LD A,D                     ; $FB04 7A [MC-1000A]
                  CP $C1                     ; $FB05 FE C1 [MC-1000A]
                  JR NC,cas_save_reject      ; $FB07 30 13 [MC-1000A]
                  CP $C0                     ; $FB09 FE C0 [MC-1000A]
                  JR NZ,cas_save_ok          ; $FB0B 20 04 [MC-1000A]
                  LD A,E                     ; $FB0D 7B [MC-1000A]
                  OR A                       ; $FB0E B7 [MC-1000A]
                  JR NZ,cas_save_reject      ; $FB0F 20 0B [MC-1000A]
cas_save_ok:      POP BC                     ; $FB11 C1 <- $FB0B [MC-1000A]
                  POP DE                     ; $FB12 D1 [MC-1000A]
                  POP HL                     ; $FB13 E1 [MC-1000A]
                  CALL reg7_cfg              ; $FB14 CD 00 F9 [MC-1000A]
                  LD A,1                     ; $FB17 3E 01 [MC-1000A]
                  JP L_C4BA                  ; $FB19 C3 BA C4 [MC-1000A]
cas_save_reject:  POP BC                     ; $FB1C C1 <- $FAF8,$FAFF,$FB02,$FB07,$FB0F [MC-1000A]
                  POP DE                     ; $FB1D D1 [MC-1000A]
                  POP HL                     ; $FB1E E1 [MC-1000A]
                  EI                         ; $FB1F FB [MC-1000A]
                  XOR A                      ; $FB20 AF [MC-1000A]
                  SCF                        ; $FB21 37 [MC-1000A]
                  RET                        ; $FB22 C9 [MC-1000A]
cas_save_exit:    LD A,1                     ; $FB23 3E 01 <- $C4F6 [MC-1000A]
                  OUT ($80),A                ; $FB25 D3 80 [MC-1000A]
                  LD (PORT80_SHADOW),A       ; $FB27 32 F5 00 [MC-1000A]
                  EI                         ; $FB2A FB [MC-1000A]
                  OR A                       ; $FB2B B7 [MC-1000A]
                  RET                        ; $FB2C C9 [MC-1000A]
shape_draw:       PUSH HL                    ; $FB2D E5 <- $CCBA [MC-1000A]
                  PUSH DE                    ; $FB2E D5 [MC-1000A]
                  PUSH BC                    ; $FB2F C5 [MC-1000A]
                  PUSH IX                    ; $FB30 DD E5 [MC-1000A]
                  LD IX,$2000                ; $FB32 DD 21 00 20 [MC-1000A]
shape_draw_loop:  LD A,(DE)                  ; $FB36 1A <- $FB59 [MC-1000A]
                  CP $FF                     ; $FB37 FE FF [MC-1000A]
                  JR Z,shape_draw_exit       ; $FB39 28 20 [MC-1000A]
                  LD C,A                     ; $FB3B 4F [MC-1000A]
                  RLCA                       ; $FB3C 07 [MC-1000A]
                  LD B,$FF                   ; $FB3D 06 FF [MC-1000A]
                  JR C,shape_draw_delta      ; $FB3F 38 01 [MC-1000A]
                  INC B                      ; $FB41 04 [MC-1000A]
shape_draw_delta: ADD HL,BC                  ; $FB42 09 <- $FB3F [MC-1000A]
                  INC DE                     ; $FB43 13 [MC-1000A]
                  LD A,(DE)                  ; $FB44 1A [MC-1000A]
                  INC DE                     ; $FB45 13 [MC-1000A]
                  LD C,A                     ; $FB46 4F [MC-1000A]
                  LD A,H                     ; $FB47 7C [MC-1000A]
                  CP $80                     ; $FB48 FE 80 [MC-1000A]
                  JR C,shape_draw_skip       ; $FB4A 38 06 [MC-1000A]
                  CP $98                     ; $FB4C FE 98 [MC-1000A]
                  JR NC,shape_draw_skip      ; $FB4E 30 02 [MC-1000A]
                  LD A,C                     ; $FB50 79 [MC-1000A]
                  LD (HL),A                  ; $FB51 77 [MC-1000A]
shape_draw_skip:  DEC IX                     ; $FB52 DD 2B <- $FB4A,$FB4E [MC-1000A]
                  PUSH IX                    ; $FB54 DD E5 [MC-1000A]
                  POP BC                     ; $FB56 C1 [MC-1000A]
                  LD A,B                     ; $FB57 78 [MC-1000A]
                  OR C                       ; $FB58 B1 [MC-1000A]
                  JR NZ,shape_draw_loop      ; $FB59 20 DB [MC-1000A]
shape_draw_exit:  POP IX                     ; $FB5B DD E1 <- $FB39 [MC-1000A]
                  POP BC                     ; $FB5D C1 [MC-1000A]
                  POP DE                     ; $FB5E D1 [MC-1000A]
                  POP HL                     ; $FB5F E1 [MC-1000A]
                  LD A,$FF                   ; $FB60 3E FF [MC-1000A]
                  CP $FF                     ; $FB62 FE FF [MC-1000A]
                  RET                        ; $FB64 C9 [MC-1000A]
shape_coll:       PUSH HL                    ; $FB65 E5 <- $CCD7 [MC-1000A]
                  PUSH DE                    ; $FB66 D5 [MC-1000A]
                  PUSH BC                    ; $FB67 C5 [MC-1000A]
                  PUSH IX                    ; $FB68 DD E5 [MC-1000A]
                  LD IX,$2000                ; $FB6A DD 21 00 20 [MC-1000A]
                  XOR A                      ; $FB6E AF [MC-1000A]
                  LD (COLLISION),A           ; $FB6F 32 25 01 [MC-1000A]
shape_coll_loop:  LD A,(DE)                  ; $FB72 1A <- $FBA4 [MC-1000A]
                  CP $FF                     ; $FB73 FE FF [MC-1000A]
                  JR Z,shape_coll_exit       ; $FB75 28 2F [MC-1000A]
                  LD C,A                     ; $FB77 4F [MC-1000A]
                  RLCA                       ; $FB78 07 [MC-1000A]
                  LD B,$FF                   ; $FB79 06 FF [MC-1000A]
                  JR C,shape_coll_delta      ; $FB7B 38 01 [MC-1000A]
                  INC B                      ; $FB7D 04 [MC-1000A]
shape_coll_delta: ADD HL,BC                  ; $FB7E 09 <- $FB7B [MC-1000A]
                  INC DE                     ; $FB7F 13 [MC-1000A]
                  LD A,(DE)                  ; $FB80 1A [MC-1000A]
                  INC DE                     ; $FB81 13 [MC-1000A]
                  LD B,A                     ; $FB82 47 [MC-1000A]
                  LD A,H                     ; $FB83 7C [MC-1000A]
                  CP $80                     ; $FB84 FE 80 [MC-1000A]
                  JR C,shape_coll_out        ; $FB86 38 10 [MC-1000A]
                  CP $98                     ; $FB88 FE 98 [MC-1000A]
                  JR NC,shape_coll_out       ; $FB8A 30 0C [MC-1000A]
                  LD A,B                     ; $FB8C 78 [MC-1000A]
                  CP (HL)                    ; $FB8D BE [MC-1000A]
                  JR Z,shape_coll_write      ; $FB8E 28 05 [MC-1000A]
                  LD A,1                     ; $FB90 3E 01 [MC-1000A]
                  LD (COLLISION),A           ; $FB92 32 25 01 [MC-1000A]
shape_coll_write: LD (HL),C                  ; $FB95 71 <- $FB8E [MC-1000A]
                  JR shape_coll_skip         ; $FB96 18 05 [MC-1000A]
shape_coll_out:   LD A,1                     ; $FB98 3E 01 <- $FB86,$FB8A [MC-1000A]
                  LD (COLLISION),A           ; $FB9A 32 25 01 [MC-1000A]
shape_coll_skip:  DEC IX                     ; $FB9D DD 2B <- $FB96 [MC-1000A]
                  PUSH IX                    ; $FB9F DD E5 [MC-1000A]
                  POP BC                     ; $FBA1 C1 [MC-1000A]
                  LD A,B                     ; $FBA2 78 [MC-1000A]
                  OR C                       ; $FBA3 B1 [MC-1000A]
                  JR NZ,shape_coll_loop      ; $FBA4 20 CC [MC-1000A]
shape_coll_exit:  POP IX                     ; $FBA6 DD E1 <- $FB75 [MC-1000A]
                  POP BC                     ; $FBA8 C1 [MC-1000A]
                  POP DE                     ; $FBA9 D1 [MC-1000A]
                  POP HL                     ; $FBAA E1 [MC-1000A]
                  LD A,$FF                   ; $FBAB 3E FF [MC-1000A]
                  CP $FF                     ; $FBAD FE FF [MC-1000A]
                  RET                        ; $FBAF C9 [MC-1000A]
digit_clamp:      LD B,0                     ; $FBB0 06 00 <- $CB8F [MC-1000A]
                  CP $64                     ; $FBB2 FE 64 [MC-1000A]
                  JR C,digit_clamp_ok        ; $FBB4 38 02 [MC-1000A]
                  LD A,$63                   ; $FBB6 3E 63 [MC-1000A]
digit_clamp_ok:   JP L_CB91                  ; $FBB8 C3 91 CB <- $FBB4 [MC-1000A]
digit_draw:       LD A,D                     ; $FBBB 7A <- $CBAD [MC-1000A]
                  CP $80                     ; $FBBC FE 80 [MC-1000A]
                  RET C                      ; $FBBE D8 [MC-1000A]
                  CP $98                     ; $FBBF FE 98 [MC-1000A]
                  RET NC                     ; $FBC1 D0 [MC-1000A]
                  CP $97                     ; $FBC2 FE 97 [MC-1000A]
                  JR NZ,digit_draw_ok        ; $FBC4 20 04 [MC-1000A]
                  LD A,E                     ; $FBC6 7B [MC-1000A]
                  CP $7F                     ; $FBC7 FE 7F [MC-1000A]
                  RET NC                     ; $FBC9 D0 [MC-1000A]
digit_draw_ok:    LD A,$F6                   ; $FBCA 3E F6 <- $FBC4 [MC-1000A]
                  INC B                      ; $FBCC 04 [MC-1000A]
                  JP L_CBB0                  ; $FBCD C3 B0 CB [MC-1000A]
record_guard:     LD HL,(RECORD_PTR)         ; $FBD0 2A 09 01 <- $CE6E [MC-1000A]
                  LD A,H                     ; $FBD3 7C [MC-1000A]
                  CP 1                       ; $FBD4 FE 01 [MC-1000A]
                  RET NZ                     ; $FBD6 C0 [MC-1000A]
                  LD A,L                     ; $FBD7 7D [MC-1000A]
                  CP 11                      ; $FBD8 FE 0B [MC-1000A]
                  RET C                      ; $FBDA D8 [MC-1000A]
                  CP $1C                     ; $FBDB FE 1C [MC-1000A]
                  RET NC                     ; $FBDD D0 [MC-1000A]
                  AND 1                      ; $FBDE E6 01 [MC-1000A]
                  RET Z                      ; $FBE0 C8 [MC-1000A]
                  JP L_CE71                  ; $FBE1 C3 71 CE [MC-1000A]
sound_new:        RET Z                      ; $FBE4 C8 [MC-1000A]
                  PUSH HL                    ; $FBE5 E5 [MC-1000A]
                  LD A,($01)                 ; $FBE6 3A 01 00 [MC-1000A]
                  OR A                       ; $FBE9 B7 [MC-1000A]
                  JR NZ,sound_init_done      ; $FBEA 20 07 [MC-1000A]
                  INC A                      ; $FBEC 3C [MC-1000A]
                  LD ($01),A                 ; $FBED 32 01 00 [MC-1000A]
                  CALL MUSIC_INIT            ; $FBF0 CD E1 C1 [MC-1000A]
sound_init_done:  POP HL                     ; $FBF3 E1 <- $FBEA [MC-1000A]
                  CALL PARSE_2ARGS           ; $FBF4 CD 76 CF [MC-1000A]
                  PUSH HL                    ; $FBF7 E5 [MC-1000A]
                  JR C,sound_ch1             ; $FBF8 38 0C [MC-1000A]
                  JR Z,sound_ch2             ; $FBFA 28 05 [MC-1000A]
                  LD HL,$017E                ; $FBFC 21 7E 01 [MC-1000A]
                  JR sound_common            ; $FBFF 18 08 [MC-1000A]
sound_ch2:        LD HL,$0178                ; $FC01 21 78 01 <- $FBFA [MC-1000A]
                  JR sound_common            ; $FC04 18 03 [MC-1000A]
sound_ch1:        LD HL,$0172                ; $FC06 21 72 01 <- $FBF8 [MC-1000A]
sound_common:     CALL sound_wait            ; $FC09 CD 13 FC <- $FBFF,$FC04 [MC-1000A]
                  JR NZ,sound_drop           ; $FC0C 20 03 [MC-1000A]
                  LD (HL),C                  ; $FC0E 71 [MC-1000A]
                  DEC HL                     ; $FC0F 2B [MC-1000A]
                  LD (HL),B                  ; $FC10 70 [MC-1000A]
sound_drop:       POP HL                     ; $FC11 E1 <- $FC0C [MC-1000A]
                  RET                        ; $FC12 C9 [MC-1000A]
sound_wait:       LD A,(HL)                  ; $FC13 7E <- $FC09 [MC-1000A]
                  OR A                       ; $FC14 B7 [MC-1000A]
                  RET Z                      ; $FC15 C8 [MC-1000A]
                  LD A,I                     ; $FC16 ED 57 [MC-1000A]
                  JP PO,sound_busy           ; $FC18 E2 2D FC [MC-1000A]
                  PUSH BC                    ; $FC1B C5 [MC-1000A]
                  LD B,8                     ; $FC1C 06 08 [MC-1000A]
sound_outer:      LD DE,0                    ; $FC1E 11 00 00 <- $FC2A [MC-1000A]
sound_inner:      LD A,(HL)                  ; $FC21 7E <- $FC28 [MC-1000A]
                  OR A                       ; $FC22 B7 [MC-1000A]
                  JR Z,sound_free            ; $FC23 28 0C [MC-1000A]
                  DEC DE                     ; $FC25 1B [MC-1000A]
                  LD A,D                     ; $FC26 7A [MC-1000A]
                  OR E                       ; $FC27 B3 [MC-1000A]
                  JR NZ,sound_inner          ; $FC28 20 F7 [MC-1000A]
                  DJNZ sound_outer           ; $FC2A 10 F2 [MC-1000A]
                  POP BC                     ; $FC2C C1 [MC-1000A]
sound_busy:       LD A,1                     ; $FC2D 3E 01 <- $FC18 [MC-1000A]
                  OR A                       ; $FC2F B7 [MC-1000A]
                  RET                        ; $FC30 C9 [MC-1000A]
sound_free:       POP BC                     ; $FC31 C1 <- $FC23 [MC-1000A]
                  XOR A                      ; $FC32 AF [MC-1000A]
                  RET                        ; $FC33 C9 [MC-1000A]
cas_cal_new:      PUSH IX                    ; $FC34 DD E5 <- $C23A [MC-1000A]
                  LD IX,$4000                ; $FC36 DD 21 00 40 [MC-1000A]
                  LD HL,0                    ; $FC3A 21 00 00 [MC-1000A]
                  LD B,$40                   ; $FC3D 06 40 [MC-1000A]
cas_cal_loop:     CALL cas_pulse_cal         ; $FC3F CD 13 FA <- $FC4F,$FC64 [MC-1000A]
                  CP D                       ; $FC42 BA [MC-1000A]
                  JR C,cas_cal_reject        ; $FC43 38 12 [MC-1000A]
                  CP E                       ; $FC45 BB [MC-1000A]
                  JR NC,cas_cal_reject       ; $FC46 30 0F [MC-1000A]
                  PUSH DE                    ; $FC48 D5 [MC-1000A]
                  LD D,0                     ; $FC49 16 00 [MC-1000A]
                  LD E,A                     ; $FC4B 5F [MC-1000A]
                  ADD HL,DE                  ; $FC4C 19 [MC-1000A]
                  POP DE                     ; $FC4D D1 [MC-1000A]
                  DEC B                      ; $FC4E 05 [MC-1000A]
                  JR NZ,cas_cal_loop         ; $FC4F 20 EE [MC-1000A]
                  ADD HL,HL                  ; $FC51 29 [MC-1000A]
                  ADD HL,HL                  ; $FC52 29 [MC-1000A]
                  LD C,H                     ; $FC53 4C [MC-1000A]
                  POP IX                     ; $FC54 DD E1 [MC-1000A]
                  RET                        ; $FC56 C9 [MC-1000A]
cas_cal_reject:   DEC IX                     ; $FC57 DD 2B <- $FC43,$FC46 [MC-1000A]
                  LD A,IXH                   ; $FC59 DD 7C [MC-1000A]
                  OR IXL                     ; $FC5B DD B5 [MC-1000A]
                  JR Z,cas_cal_timeout       ; $FC5D 28 07 [MC-1000A]
                  LD HL,0                    ; $FC5F 21 00 00 [MC-1000A]
                  LD B,$40                   ; $FC62 06 40 [MC-1000A]
                  JR cas_cal_loop            ; $FC64 18 D9 [MC-1000A]
cas_cal_timeout:  POP IX                     ; $FC66 DD E1 <- $FC5D [MC-1000A]
                  POP AF                     ; $FC68 F1 [MC-1000A]
                  POP AF                     ; $FC69 F1 [MC-1000A]
                  JP cas_error_msg           ; $FC6A C3 E5 F9 [MC-1000A]
cas_byte_new:     PUSH BC                    ; $FC6D C5 <- $C26E [MC-1000A]
                  PUSH DE                    ; $FC6E D5 [MC-1000A]
                  PUSH IX                    ; $FC6F DD E5 [MC-1000A]
                  LD A,(CAS_THRESHOLD)       ; $FC71 3A FF 00 [MC-1000A]
                  LD D,A                     ; $FC74 57 [MC-1000A]
                  LD IX,$1000                ; $FC75 DD 21 00 10 [MC-1000A]
cas_byte_sync:    CALL cas_pulse_byte        ; $FC79 CD 1E FA <- $FC8C [MC-1000A]
                  CP $10                     ; $FC7C FE 10 [MC-1000A]
                  JR C,cas_byte_reject       ; $FC7E 38 06 [MC-1000A]
                  CP $22                     ; $FC80 FE 22 [MC-1000A]
                  JR NC,cas_byte_reject      ; $FC82 30 02 [MC-1000A]
                  JR cas_byte_bits_init      ; $FC84 18 0A [MC-1000A]
cas_byte_reject:  DEC IX                     ; $FC86 DD 2B <- $FC7E,$FC82 [MC-1000A]
                  LD A,IXH                   ; $FC88 DD 7C [MC-1000A]
                  OR IXL                     ; $FC8A DD B5 [MC-1000A]
                  JR NZ,cas_byte_sync        ; $FC8C 20 EB [MC-1000A]
                  JR cas_byte_error          ; $FC8E 18 1D [MC-1000A]
cas_byte_bits_init:LD B,8                     ; $FC90 06 08 <- $FC84 [MC-1000A]
cas_byte_bits:    CALL cas_pulse_byte        ; $FC92 CD 1E FA <- $FC9A [MC-1000A]
                  CP D                       ; $FC95 BA [MC-1000A]
                  LD A,C                     ; $FC96 79 [MC-1000A]
                  RRA                        ; $FC97 1F [MC-1000A]
                  LD C,A                     ; $FC98 4F [MC-1000A]
                  DEC B                      ; $FC99 05 [MC-1000A]
                  JR NZ,cas_byte_bits        ; $FC9A 20 F6 [MC-1000A]
                  CALL cas_pulse_byte        ; $FC9C CD 1E FA [MC-1000A]
                  CP D                       ; $FC9F BA [MC-1000A]
                  LD A,B                     ; $FCA0 78 [MC-1000A]
                  RRA                        ; $FCA1 1F [MC-1000A]
                  ADD A,C                    ; $FCA2 81 [MC-1000A]
                  OR A                       ; $FCA3 B7 [MC-1000A]
                  JP PE,cas_byte_error       ; $FCA4 EA AD FC [MC-1000A]
                  LD A,C                     ; $FCA7 79 [MC-1000A]
                  POP IX                     ; $FCA8 DD E1 [MC-1000A]
                  POP DE                     ; $FCAA D1 [MC-1000A]
                  POP BC                     ; $FCAB C1 [MC-1000A]
                  RET                        ; $FCAC C9 [MC-1000A]
cas_byte_error:   POP IX                     ; $FCAD DD E1 <- $FC8E,$FCA4 [MC-1000A]
                  POP DE                     ; $FCAF D1 [MC-1000A]
                  POP BC                     ; $FCB0 C1 [MC-1000A]
                  POP AF                     ; $FCB1 F1 [MC-1000A]
                  JP cas_error_msg           ; $FCB2 C3 E5 F9 [MC-1000A]

; =====================================================================
; $FCB5  [MC-1000A] RESIDENTE CLEAR2 frag_parse: parse/teto do CLEAR2 + nome INT32 + stub de offset
; =====================================================================
parse_args:       CALL GET_INT_DE            ; $FCB5 CD E7 DE <- $F8D2,$F8E3 [MC-1000A]
                  DEC HL                     ; $FCB8 2B [MC-1000A]
                  CALL CHRGET                ; $FCB9 CD A0 DD [MC-1000A]
                  PUSH HL                    ; $FCBC E5 [MC-1000A]
                  LD HL,(MEMSIZ)             ; $FCBD 2A 92 03 [MC-1000A]
                  JR Z,cap_himem             ; $FCC0 28 12 [MC-1000A]
                  POP HL                     ; $FCC2 E1 [MC-1000A]
                  CALL SYNCHK                ; $FCC3 CD 11 DC [MC-1000A]
                  defb $2C                    ; $FCC6 byte inline ',' (consumido pelo CALL anterior) [MC-1000A]
                  PUSH DE                    ; $FCC7 D5 [MC-1000A]
                  CALL GET_INT_DE            ; $FCC8 CD E7 DE [MC-1000A]
                  DEC HL                     ; $FCCB 2B [MC-1000A]
                  CALL CHRGET                ; $FCCC CD A0 DD [MC-1000A]
                  JP NZ,ERR_SN               ; $FCCF C2 48 D8 [MC-1000A]
                  EX (SP),HL                 ; $FCD2 E3 [MC-1000A]
                  EX DE,HL                   ; $FCD3 EB [MC-1000A]
cap_himem:        LD A,H                     ; $FCD4 7C <- $FCC0 [MC-1000A]
                  CP $38                     ; $FCD5 FE 38 [MC-1000A]
                  JR C,apply_clear           ; $FCD7 38 03 [MC-1000A]
                  LD HL,$3800                ; $FCD9 21 00 38 [MC-1000A]
apply_clear:      JP CLEAR_APPLY             ; $FCDC C3 41 DF <- $FCD7,$FCEE [MC-1000A]
c2_noargs:        PUSH HL                    ; $FCDF E5 <- $F8CF,$F8F6 [MC-1000A]
                  LD HL,(MEMSIZ)             ; $FCE0 2A 92 03 [MC-1000A]
                  LD DE,(STACK_TOP)          ; $FCE3 ED 5B 45 03 [MC-1000A]
                  OR A                       ; $FCE7 B7 [MC-1000A]
                  SBC HL,DE                  ; $FCE8 ED 52 [MC-1000A]
                  EX DE,HL                   ; $FCEA EB [MC-1000A]
                  LD HL,$3800                ; $FCEB 21 00 38 [MC-1000A]
                  JR apply_clear             ; $FCEE 18 EC [MC-1000A]
; --- dados $FCF0-$FCF5: nome esperado da fita "INT32"+CR [MC-1000A] ---
tape_name:
        defb "INT32"                   ; $FCF0
        defb $0D               ; $FCF5
offset_stub:      ADD HL,HL                  ; $FCF6 29 [MC-1000A]
                  ADD HL,HL                  ; $FCF7 29 [MC-1000A]
                  POP BC                     ; $FCF8 C1 [MC-1000A]
                  ADD HL,BC                  ; $FCF9 09 [MC-1000A]
                  JP L_E600                  ; $FCFA C3 00 E6 [MC-1000A]
        defs 3               ; $FCFD-$FCFF padding de zeros (3 bytes livres)

; =====================================================================
; $FD00  [MC-1000A] CORRECOES frente C (init fria #23, warm/EXIT #24, expoente #12, string #13, WIDTH #22): trampolins no padding
; =====================================================================
cold_init:        DI                         ; $FD00 F3 <- $C063 [MC-1000A]
                  XOR A                      ; $FD01 AF [MC-1000A]
                  LD HL,$0100                ; $FD02 21 00 01 [MC-1000A]
                  LD (HL),A                  ; $FD05 77 [MC-1000A]
                  LD DE,$0101                ; $FD06 11 01 01 [MC-1000A]
                  LD BC,$FF                  ; $FD09 01 FF 00 [MC-1000A]
                  LDIR                       ; $FD0C ED B0 [MC-1000A]
                  LD ($01),A                 ; $FD0E 32 01 00 [MC-1000A]
                  LD ($02),A                 ; $FD11 32 02 00 [MC-1000A]
                  LD (COLOR_CUR),A           ; $FD14 32 F6 00 [MC-1000A]
                  LD HL,$010B                ; $FD17 21 0B 01 [MC-1000A]
                  LD (RECORD_PTR),HL         ; $FD1A 22 09 01 [MC-1000A]
                  DEC A                      ; $FD1D 3D [MC-1000A]
                  LD (MODE_FLAG),A           ; $FD1E 32 06 01 [MC-1000A]
                  LD A,$C3                   ; $FD21 3E C3 [MC-1000A]
                  LD (IRQ_VEC),A             ; $FD23 32 38 00 [MC-1000A]
                  JP L_C068                  ; $FD26 C3 68 C0 [MC-1000A]
warm_exit:        DI                         ; $FD29 F3 <- $C003 [MC-1000A]
                  LD SP,$0200                ; $FD2A 31 00 02 [MC-1000A]
                  LD A,$C3                   ; $FD2D 3E C3 [MC-1000A]
                  LD (IRQ_VEC),A             ; $FD2F 32 38 00 [MC-1000A]
                  LD HL,$C55F                ; $FD32 21 5F C5 [MC-1000A]
                  LD ($39),HL                ; $FD35 22 39 00 [MC-1000A]
                  IM 1                       ; $FD38 ED 56 [MC-1000A]
                  LD A,$C9                   ; $FD3A 3E C9 [MC-1000A]
                  LD (JOB),A                 ; $FD3C 32 20 01 [MC-1000A]
                  LD A,$C3                   ; $FD3F 3E C3 [MC-1000A]
                  LD (JOBM),A                ; $FD41 32 30 01 [MC-1000A]
                  LD HL,$C0E9                ; $FD44 21 E9 C0 [MC-1000A]
                  LD ($0131),HL              ; $FD47 22 31 01 [MC-1000A]
                  LD A,$FF                   ; $FD4A 3E FF [MC-1000A]
                  LD (MODE_FLAG),A           ; $FD4C 32 06 01 [MC-1000A]
                  LD (PALETTE),A             ; $FD4F 32 53 03 [MC-1000A]
                  XOR A                      ; $FD52 AF [MC-1000A]
                  LD (KEYSW),A               ; $FD53 32 2E 01 [MC-1000A]
                  LD (KEY0),A                ; $FD56 32 1B 01 [MC-1000A]
                  LD (KEY0_COPY),A           ; $FD59 32 1C 01 [MC-1000A]
                  LD (KEY_PRESSED),A         ; $FD5C 32 1D 01 [MC-1000A]
                  LD (KEY_HANDLED),A         ; $FD5F 32 1E 01 [MC-1000A]
                  LD (MUSIC_FLAG),A          ; $FD62 32 03 01 [MC-1000A]
                  LD (PLAY_FLAG),A           ; $FD65 32 04 01 [MC-1000A]
                  LD (COLLISION),A           ; $FD68 32 25 01 [MC-1000A]
                  LD ($0128),A               ; $FD6B 32 28 01 [MC-1000A]
                  LD (INVERSE_FLAG),A        ; $FD6E 32 52 03 [MC-1000A]
                  LD (TRO_FLAG),A            ; $FD71 32 57 03 [MC-1000A]
                  LD (GFX_MODE),A            ; $FD74 32 58 03 [MC-1000A]
                  LD (SLOW_FLAG),A           ; $FD77 32 60 03 [MC-1000A]
                  LD (AUTO_FLAG),A           ; $FD7A 32 61 03 [MC-1000A]
                  LD ($012F),A               ; $FD7D 32 2F 01 [MC-1000A]
                  LD ($0133),A               ; $FD80 32 33 01 [MC-1000A]
                  LD ($0F),A                 ; $FD83 32 0F 00 [MC-1000A]
                  LD ($01),A                 ; $FD86 32 01 00 [MC-1000A]
                  LD (COLOR_CUR),A           ; $FD89 32 F6 00 [MC-1000A]
                  INC A                      ; $FD8C 3C [MC-1000A]
                  LD (CAS_PAGE),A            ; $FD8D 32 58 01 [MC-1000A]
                  LD A,$5A                   ; $FD90 3E 5A [MC-1000A]
                  LD (SCREEN_END_LO),A       ; $FD92 32 5E 01 [MC-1000A]
                  LD A,(COL80_FLAG)          ; $FD95 3A 2D 01 [MC-1000A]
                  AND 2                      ; $FD98 E6 02 [MC-1000A]
                  LD (COL80_FLAG),A          ; $FD9A 32 2D 01 [MC-1000A]
                  LD A,($010A)               ; $FD9D 3A 0A 01 [MC-1000A]
                  CP 1                       ; $FDA0 FE 01 [MC-1000A]
                  JR NZ,warm_rec             ; $FDA2 20 0B [MC-1000A]
                  LD A,(RECORD_PTR)          ; $FDA4 3A 09 01 [MC-1000A]
                  CP 11                      ; $FDA7 FE 0B [MC-1000A]
                  JR C,warm_rec              ; $FDA9 38 04 [MC-1000A]
                  CP $1C                     ; $FDAB FE 1C [MC-1000A]
                  JR C,warm_rec_ok           ; $FDAD 38 06 [MC-1000A]
warm_rec:         LD HL,$010B                ; $FDAF 21 0B 01 <- $FDA2,$FDA9 [MC-1000A]
                  LD (RECORD_PTR),HL         ; $FDB2 22 09 01 [MC-1000A]
warm_rec_ok:      XOR A                      ; $FDB5 AF <- $FDAD [MC-1000A]
                  LD HL,$0137                ; $FDB6 21 37 01 [MC-1000A]
                  LD (HL),A                  ; $FDB9 77 [MC-1000A]
                  LD DE,$0138                ; $FDBA 11 38 01 [MC-1000A]
                  LD BC,$18                  ; $FDBD 01 18 00 [MC-1000A]
                  LDIR                       ; $FDC0 ED B0 [MC-1000A]
                  LD HL,$0167                ; $FDC2 21 67 01 [MC-1000A]
                  LD (HL),A                  ; $FDC5 77 [MC-1000A]
                  LD DE,$0168                ; $FDC6 11 68 01 [MC-1000A]
                  LD BC,$17                  ; $FDC9 01 17 00 [MC-1000A]
                  LDIR                       ; $FDCC ED B0 [MC-1000A]
                  CALL AY_SILENCE            ; $FDCE CD BA CE [MC-1000A]
                  CALL AY_CFG_KBD2           ; $FDD1 CD 30 C1 [MC-1000A]
                  CALL HOME_INIT             ; $FDD4 CD CE C7 [MC-1000A]
                  LD BC,$4E                  ; $FDD7 01 4E 00 [MC-1000A]
                  LD DE,$0300                ; $FDDA 11 00 03 [MC-1000A]
                  LD HL,$D792                ; $FDDD 21 92 D7 [MC-1000A]
                  LDIR                       ; $FDE0 ED B0 [MC-1000A]
                  XOR A                      ; $FDE2 AF [MC-1000A]
                  LD ($038D),A               ; $FDE3 32 8D 03 [MC-1000A]
                  LD ($03D4),A               ; $FDE6 32 D4 03 [MC-1000A]
                  CALL PRINT_CRLF            ; $FDE9 CD C7 E0 [MC-1000A]
                  LD HL,$0438                ; $FDEC 21 38 04 [MC-1000A]
                  CALL RAM_SIZE              ; $FDEF CD FD C2 [MC-1000A]
                  LD DE,$FF00                ; $FDF2 11 00 FF [MC-1000A]
                  ADD HL,DE                  ; $FDF5 19 [MC-1000A]
                  LD DE,$032C                ; $FDF6 11 2C 03 [MC-1000A]
                  CALL CMP_HL_DE             ; $FDF9 CD 0B DC [MC-1000A]
                  JP C,ERR_ENTRIES           ; $FDFC DA 3E D8 [MC-1000A]
                  LD DE,$FE00                ; $FDFF 11 00 FE [MC-1000A]
                  CALL WARM_CAP              ; $FE02 CD 30 DB [MC-1000A]
                  ADD HL,DE                  ; $FE05 19 [MC-1000A]
                  LD (STACK_TOP),HL          ; $FE06 22 45 03 [MC-1000A]
                  LD HL,$03D5                ; $FE09 21 D5 03 [MC-1000A]
warm_scan:        LD E,(HL)                  ; $FE0C 5E <- $FE5F [MC-1000A]
                  INC HL                     ; $FE0D 23 [MC-1000A]
                  LD D,(HL)                  ; $FE0E 56 [MC-1000A]
                  DEC HL                     ; $FE0F 2B [MC-1000A]
                  LD A,D                     ; $FE10 7A [MC-1000A]
                  OR E                       ; $FE11 B3 [MC-1000A]
                  JR Z,warm_end              ; $FE12 28 57 [MC-1000A]
                  LD A,D                     ; $FE14 7A [MC-1000A]
                  CP H                       ; $FE15 BC [MC-1000A]
                  JR C,warm_bad              ; $FE16 38 49 [MC-1000A]
                  JR NZ,warm_gt              ; $FE18 20 06 [MC-1000A]
                  LD A,E                     ; $FE1A 7B [MC-1000A]
                  CP L                       ; $FE1B BD [MC-1000A]
                  JR C,warm_bad              ; $FE1C 38 43 [MC-1000A]
                  JR Z,warm_bad              ; $FE1E 28 41 [MC-1000A]
warm_gt:          LD A,($0393)               ; $FE20 3A 93 03 <- $FE18 [MC-1000A]
                  CP D                       ; $FE23 BA [MC-1000A]
                  JR C,warm_bad              ; $FE24 38 3B [MC-1000A]
                  JR NZ,warm_lt              ; $FE26 20 08 [MC-1000A]
                  LD A,(MEMSIZ)              ; $FE28 3A 92 03 [MC-1000A]
                  CP E                       ; $FE2B BB [MC-1000A]
                  JR C,warm_bad              ; $FE2C 38 33 [MC-1000A]
                  JR Z,warm_bad              ; $FE2E 28 31 [MC-1000A]
warm_lt:          LD A,E                     ; $FE30 7B <- $FE26 [MC-1000A]
                  SUB L                      ; $FE31 95 [MC-1000A]
                  LD A,D                     ; $FE32 7A [MC-1000A]
                  SBC A,H                    ; $FE33 9C [MC-1000A]
                  JR NZ,warm_term            ; $FE34 20 06 [MC-1000A]
                  LD A,E                     ; $FE36 7B [MC-1000A]
                  SUB L                      ; $FE37 95 [MC-1000A]
                  CP 5                       ; $FE38 FE 05 [MC-1000A]
                  JR C,warm_bad              ; $FE3A 38 25 [MC-1000A]
warm_term:        DEC DE                     ; $FE3C 1B <- $FE34 [MC-1000A]
                  LD A,(DE)                  ; $FE3D 1A [MC-1000A]
                  INC DE                     ; $FE3E 13 [MC-1000A]
                  OR A                       ; $FE3F B7 [MC-1000A]
                  JR NZ,warm_bad             ; $FE40 20 1F [MC-1000A]
                  PUSH HL                    ; $FE42 E5 [MC-1000A]
                  PUSH DE                    ; $FE43 D5 [MC-1000A]
                  INC HL                     ; $FE44 23 [MC-1000A]
                  INC HL                     ; $FE45 23 [MC-1000A]
                  INC HL                     ; $FE46 23 [MC-1000A]
                  INC HL                     ; $FE47 23 [MC-1000A]
                  DEC DE                     ; $FE48 1B [MC-1000A]
warm_tok:         LD A,H                     ; $FE49 7C <- $FE56 [MC-1000A]
                  CP D                       ; $FE4A BA [MC-1000A]
                  JR NZ,warm_tok_cmp         ; $FE4B 20 04 [MC-1000A]
                  LD A,L                     ; $FE4D 7D [MC-1000A]
                  CP E                       ; $FE4E BB [MC-1000A]
                  JR Z,warm_tok_ok           ; $FE4F 28 0B [MC-1000A]
warm_tok_cmp:     LD A,(HL)                  ; $FE51 7E <- $FE4B [MC-1000A]
                  OR A                       ; $FE52 B7 [MC-1000A]
                  JR Z,warm_tok_bad          ; $FE53 28 03 [MC-1000A]
                  INC HL                     ; $FE55 23 [MC-1000A]
                  JR warm_tok                ; $FE56 18 F1 [MC-1000A]
warm_tok_bad:     POP DE                     ; $FE58 D1 <- $FE53 [MC-1000A]
                  POP HL                     ; $FE59 E1 [MC-1000A]
                  JR warm_bad                ; $FE5A 18 05 [MC-1000A]
warm_tok_ok:      POP DE                     ; $FE5C D1 <- $FE4F [MC-1000A]
                  POP HL                     ; $FE5D E1 [MC-1000A]
                  EX DE,HL                   ; $FE5E EB [MC-1000A]
                  JR warm_scan               ; $FE5F 18 AB [MC-1000A]
warm_bad:         XOR A                      ; $FE61 AF <- $FE16,$FE1C,$FE1E,$FE24,$FE2C,$FE2E +3 [MC-1000A]
                  LD (PROGRAM_START),A       ; $FE62 32 D5 03 [MC-1000A]
                  LD ($03D6),A               ; $FE65 32 D6 03 [MC-1000A]
                  LD HL,$03D5                ; $FE68 21 D5 03 [MC-1000A]
warm_end:         INC HL                     ; $FE6B 23 <- $FE12 [MC-1000A]
                  INC HL                     ; $FE6C 23 [MC-1000A]
                  LD (VARTAB),HL             ; $FE6D 22 B7 03 [MC-1000A]
                  LD (ARYTAB),HL             ; $FE70 22 B9 03 [MC-1000A]
                  LD (STREND),HL             ; $FE73 22 BB 03 [MC-1000A]
                  LD DE,(MEMSIZ)             ; $FE76 ED 5B 92 03 [MC-1000A]
                  LD (FRETOP),DE             ; $FE7A ED 53 A6 03 [MC-1000A]
                  LD HL,$0396                ; $FE7E 21 96 03 [MC-1000A]
                  LD ($0394),HL              ; $FE81 22 94 03 [MC-1000A]
                  LD HL,$03D4                ; $FE84 21 D4 03 [MC-1000A]
                  LD ($03BD),HL              ; $FE87 22 BD 03 [MC-1000A]
                  LD HL,(STACK_TOP)          ; $FE8A 2A 45 03 [MC-1000A]
                  LD DE,$FFEF                ; $FE8D 11 EF FF [MC-1000A]
                  ADD HL,DE                  ; $FE90 19 [MC-1000A]
                  LD DE,(VARTAB)             ; $FE91 ED 5B B7 03 [MC-1000A]
                  OR A                       ; $FE95 B7 [MC-1000A]
                  SBC HL,DE                  ; $FE96 ED 52 [MC-1000A]
                  JR NC,warm_banner          ; $FE98 30 03 [MC-1000A]
                  LD HL,0                    ; $FE9A 21 00 00 [MC-1000A]
warm_banner:      PUSH HL                    ; $FE9D E5 <- $FE98 [MC-1000A]
                  LD HL,$D542                ; $FE9E 21 42 D5 [MC-1000A]
                  CALL PRINT_STR_ROM         ; $FEA1 CD 34 E7 [MC-1000A]
                  POP HL                     ; $FEA4 E1 [MC-1000A]
                  CALL PRINT_HL_DEC          ; $FEA5 CD 8B EE [MC-1000A]
                  LD HL,$D538                ; $FEA8 21 38 D5 [MC-1000A]
                  CALL PRINT_STR_ROM         ; $FEAB CD 34 E7 [MC-1000A]
                  EI                         ; $FEAE FB [MC-1000A]
                  LD SP,$0351                ; $FEAF 31 51 03 [MC-1000A]
                  CALL RESET_STACK           ; $FEB2 CD C7 D9 [MC-1000A]
                  JP MAIN_LOOP               ; $FEB5 C3 8D D8 [MC-1000A]
fin_exp_sat:      LD A,(HL)                  ; $FEB8 7E <- $EE77 [MC-1000A]
                  SUB $30                    ; $FEB9 D6 30 [MC-1000A]
                  PUSH HL                    ; $FEBB E5 [MC-1000A]
                  PUSH BC                    ; $FEBC C5 [MC-1000A]
                  PUSH DE                    ; $FEBD D5 [MC-1000A]
                  LD C,E                     ; $FEBE 4B [MC-1000A]
                  LD B,0                     ; $FEBF 06 00 [MC-1000A]
                  LD H,B                     ; $FEC1 60 [MC-1000A]
                  LD L,E                     ; $FEC2 6B [MC-1000A]
                  ADD HL,HL                  ; $FEC3 29 [MC-1000A]
                  ADD HL,HL                  ; $FEC4 29 [MC-1000A]
                  ADD HL,BC                  ; $FEC5 09 [MC-1000A]
                  ADD HL,HL                  ; $FEC6 29 [MC-1000A]
                  LD C,A                     ; $FEC7 4F [MC-1000A]
                  LD B,0                     ; $FEC8 06 00 [MC-1000A]
                  ADD HL,BC                  ; $FECA 09 [MC-1000A]
                  LD A,H                     ; $FECB 7C [MC-1000A]
                  OR A                       ; $FECC B7 [MC-1000A]
                  JR NZ,fin_exp_over         ; $FECD 20 08 [MC-1000A]
                  LD A,L                     ; $FECF 7D [MC-1000A]
                  POP DE                     ; $FED0 D1 [MC-1000A]
                  LD E,A                     ; $FED1 5F [MC-1000A]
                  POP BC                     ; $FED2 C1 [MC-1000A]
                  POP HL                     ; $FED3 E1 [MC-1000A]
                  JP L_EE26                  ; $FED4 C3 26 EE [MC-1000A]
fin_exp_over:     LD BC,$FF                  ; $FED7 01 FF 00 <- $FECD [MC-1000A]
                  OR A                       ; $FEDA B7 [MC-1000A]
                  SBC HL,BC                  ; $FEDB ED 42 [MC-1000A]
                  POP DE                     ; $FEDD D1 [MC-1000A]
                  POP BC                     ; $FEDE C1 [MC-1000A]
                  LD A,D                     ; $FEDF 7A [MC-1000A]
                  OR A                       ; $FEE0 B7 [MC-1000A]
                  JR NZ,fin_exp_neg          ; $FEE1 20 0C [MC-1000A]
                  LD A,H                     ; $FEE3 7C [MC-1000A]
                  OR A                       ; $FEE4 B7 [MC-1000A]
                  JR NZ,fin_exp_b0           ; $FEE5 20 04 [MC-1000A]
                  LD A,B                     ; $FEE7 78 [MC-1000A]
                  SUB L                      ; $FEE8 95 [MC-1000A]
                  JR NC,fin_exp_bset         ; $FEE9 30 01 [MC-1000A]
fin_exp_b0:       XOR A                      ; $FEEB AF <- $FEE5 [MC-1000A]
fin_exp_bset:     LD B,A                     ; $FEEC 47 <- $FEE9,$FEF5,$FEF9 [MC-1000A]
                  JR fin_exp_done            ; $FEED 18 0C [MC-1000A]
fin_exp_neg:      LD A,H                     ; $FEEF 7C <- $FEE1 [MC-1000A]
                  OR A                       ; $FEF0 B7 [MC-1000A]
                  JR NZ,fin_exp_b255         ; $FEF1 20 04 [MC-1000A]
                  LD A,B                     ; $FEF3 78 [MC-1000A]
                  ADD A,L                    ; $FEF4 85 [MC-1000A]
                  JR NC,fin_exp_bset         ; $FEF5 30 F5 [MC-1000A]
fin_exp_b255:     LD A,$FF                   ; $FEF7 3E FF <- $FEF1 [MC-1000A]
                  JR fin_exp_bset            ; $FEF9 18 F1 [MC-1000A]
fin_exp_done:     LD E,$FF                   ; $FEFB 1E FF <- $FEED [MC-1000A]
                  POP HL                     ; $FEFD E1 [MC-1000A]
                  JP L_EE26                  ; $FEFE C3 26 EE [MC-1000A]
fin_exp_end:      LD A,D                     ; $FF01 7A <- $EE2B [MC-1000A]
                  OR A                       ; $FF02 B7 [MC-1000A]
                  JR NZ,fin_end_neg          ; $FF03 20 04 [MC-1000A]
                  INC D                      ; $FF05 14 [MC-1000A]
                  JP L_EE35                  ; $FF06 C3 35 EE [MC-1000A]
fin_end_neg:      INC D                      ; $FF09 14 <- $FF03 [MC-1000A]
                  INC C                      ; $FF0A 0C [MC-1000A]
                  INC C                      ; $FF0B 0C [MC-1000A]
                  PUSH HL                    ; $FF0C E5 [MC-1000A]
                  LD A,E                     ; $FF0D 7B [MC-1000A]
                  ADD A,B                    ; $FF0E 80 [MC-1000A]
                  JR C,fin_end_clamp         ; $FF0F 38 0A [MC-1000A]
                  CP $65                     ; $FF11 FE 65 [MC-1000A]
                  JR NC,fin_end_clamp        ; $FF13 30 06 [MC-1000A]
                  NEG                        ; $FF15 ED 44 [MC-1000A]
                  OR A                       ; $FF17 B7 [MC-1000A]
                  JP L_EE38                  ; $FF18 C3 38 EE [MC-1000A]
fin_end_clamp:    LD A,$9C                   ; $FF1B 3E 9C <- $FF0F,$FF13 [MC-1000A]
                  OR A                       ; $FF1D B7 [MC-1000A]
                  JP L_EE38                  ; $FF1E C3 38 EE [MC-1000A]
fin_net:          PUSH HL                    ; $FF21 E5 <- $EE35 [MC-1000A]
                  LD A,B                     ; $FF22 78 [MC-1000A]
                  SUB E                      ; $FF23 93 [MC-1000A]
                  JR C,fin_net_pos           ; $FF24 38 0C [MC-1000A]
                  CP $65                     ; $FF26 FE 65 [MC-1000A]
                  JR C,fin_net_neg           ; $FF28 38 02 [MC-1000A]
                  LD A,$64                   ; $FF2A 3E 64 [MC-1000A]
fin_net_neg:      NEG                        ; $FF2C ED 44 <- $FF28 [MC-1000A]
                  OR A                       ; $FF2E B7 [MC-1000A]
                  JP L_EE38                  ; $FF2F C3 38 EE [MC-1000A]
fin_net_pos:      NEG                        ; $FF32 ED 44 <- $FF24 [MC-1000A]
                  CP $65                     ; $FF34 FE 65 [MC-1000A]
                  JR C,fin_net_done          ; $FF36 38 02 [MC-1000A]
                  LD A,$64                   ; $FF38 3E 64 [MC-1000A]
fin_net_done:     OR A                       ; $FF3A B7 <- $FF36 [MC-1000A]
                  JP L_EE38                  ; $FF3B C3 38 EE [MC-1000A]
fin_frac_sat:     PUSH AF                    ; $FF3E F5 <- $EE57 [MC-1000A]
                  LD A,C                     ; $FF3F 79 [MC-1000A]
                  OR A                       ; $FF40 B7 [MC-1000A]
                  JR NZ,fin_frac_norm        ; $FF41 20 09 [MC-1000A]
                  LD A,B                     ; $FF43 78 [MC-1000A]
                  CP $FF                     ; $FF44 FE FF [MC-1000A]
                  JR NZ,fin_frac_norm        ; $FF46 20 04 [MC-1000A]
                  POP AF                     ; $FF48 F1 [MC-1000A]
                  JP L_EE5A                  ; $FF49 C3 5A EE [MC-1000A]
fin_frac_norm:    POP AF                     ; $FF4C F1 <- $FF41,$FF46 [MC-1000A]
                  LD A,B                     ; $FF4D 78 [MC-1000A]
                  ADC A,C                    ; $FF4E 89 [MC-1000A]
                  LD B,A                     ; $FF4F 47 [MC-1000A]
                  JP L_EE5A                  ; $FF50 C3 5A EE [MC-1000A]
str_len:          INC C                      ; $FF53 0C <- $E6FE [MC-1000A]
                  JR NZ,str_term             ; $FF54 20 24 [MC-1000A]
                  PUSH AF                    ; $FF56 F5 [MC-1000A]
                  PUSH BC                    ; $FF57 C5 [MC-1000A]
                  PUSH DE                    ; $FF58 D5 [MC-1000A]
                  PUSH HL                    ; $FF59 E5 [MC-1000A]
                  LD HL,8                    ; $FF5A 21 08 00 [MC-1000A]
                  ADD HL,SP                  ; $FF5D 39 [MC-1000A]
                  LD E,(HL)                  ; $FF5E 5E [MC-1000A]
                  INC HL                     ; $FF5F 23 [MC-1000A]
                  LD D,(HL)                  ; $FF60 56 [MC-1000A]
                  INC DE                     ; $FF61 13 [MC-1000A]
                  POP HL                     ; $FF62 E1 [MC-1000A]
                  PUSH HL                    ; $FF63 E5 [MC-1000A]
                  OR A                       ; $FF64 B7 [MC-1000A]
                  SBC HL,DE                  ; $FF65 ED 52 [MC-1000A]
                  POP HL                     ; $FF67 E1 [MC-1000A]
                  JR Z,str_first             ; $FF68 28 05 [MC-1000A]
                  POP DE                     ; $FF6A D1 [MC-1000A]
                  POP BC                     ; $FF6B C1 [MC-1000A]
                  POP AF                     ; $FF6C F1 [MC-1000A]
                  JR str_fc                  ; $FF6D 18 06 [MC-1000A]
str_first:        POP DE                     ; $FF6F D1 <- $FF68 [MC-1000A]
                  POP BC                     ; $FF70 C1 [MC-1000A]
                  POP AF                     ; $FF71 F1 [MC-1000A]
                  JP str_term                ; $FF72 C3 7A FF [MC-1000A]
str_fc:           LD E,$1A                   ; $FF75 1E 1A <- $FF6D [MC-1000A]
                  JP ERROR_HANDLER           ; $FF77 C3 56 D8 [MC-1000A]
str_term:         OR A                       ; $FF7A B7 <- $FF54,$FF72 [MC-1000A]
                  JP Z,L_E708                ; $FF7B CA 08 E7 [MC-1000A]
                  CP D                       ; $FF7E BA [MC-1000A]
                  JP Z,L_E708                ; $FF7F CA 08 E7 [MC-1000A]
                  CP B                       ; $FF82 B8 [MC-1000A]
                  JP NZ,L_E6FC               ; $FF83 C2 FC E6 [MC-1000A]
                  JP L_E708                  ; $FF86 C3 08 E7 [MC-1000A]
width_chk:        OR A                       ; $FF89 B7 [MC-1000A]
                  JP Z,ERR_FC                ; $FF8A CA F6 DE [MC-1000A]
                  PUSH BC                    ; $FF8D C5 [MC-1000A]
                  LD B,A                     ; $FF8E 47 [MC-1000A]
                  LD A,(DLNG)                ; $FF8F 3A 13 01 [MC-1000A]
                  CP B                       ; $FF92 B8 [MC-1000A]
                  LD A,B                     ; $FF93 78 [MC-1000A]
                  POP BC                     ; $FF94 C1 [MC-1000A]
                  JP C,ERR_FC                ; $FF95 DA F6 DE [MC-1000A]
                  LD (WIDTH_CUR),A           ; $FF98 32 42 03 [MC-1000A]
                  LD ($0343),A               ; $FF9B 32 43 03 [MC-1000A]
                  RET                        ; $FF9E C9 [MC-1000A]

; =====================================================================
; $FF9F  [MC-1000A] RESIDENTE CLEAR2 frag_init: init dos vetores V0..V29 + tabela de destinos
; =====================================================================
resident_init:    CALL AY_SILENCE            ; $FF9F CD BA CE <- $CE95 [MC-1000A]
                  LD HL,$FFC3                ; $FFA2 21 C3 FF [MC-1000A]
                  LD DE,$70                  ; $FFA5 11 70 00 [MC-1000A]
                  LD B,$1E                   ; $FFA8 06 1E [MC-1000A]
init_lp:          LD A,$C3                   ; $FFAA 3E C3 <- $FFB6 [MC-1000A]
                  LD (DE),A                  ; $FFAC 12 [MC-1000A]
                  INC DE                     ; $FFAD 13 [MC-1000A]
                  LD A,(HL)                  ; $FFAE 7E [MC-1000A]
                  INC HL                     ; $FFAF 23 [MC-1000A]
                  LD (DE),A                  ; $FFB0 12 [MC-1000A]
                  INC DE                     ; $FFB1 13 [MC-1000A]
                  LD A,(HL)                  ; $FFB2 7E [MC-1000A]
                  INC HL                     ; $FFB3 23 [MC-1000A]
                  LD (DE),A                  ; $FFB4 12 [MC-1000A]
                  INC DE                     ; $FFB5 13 [MC-1000A]
                  DJNZ init_lp               ; $FFB6 10 F2 [MC-1000A]
                  XOR A                      ; $FFB8 AF [MC-1000A]
                  LD (INT_FLAG),A            ; $FFB9 32 CA 00 [MC-1000A]
                  LD HL,$038B                ; $FFBC 21 8B 03 [MC-1000A]
                  LD (HL),A                  ; $FFBF 77 [MC-1000A]
                  INC HL                     ; $FFC0 23 [MC-1000A]
                  LD (HL),A                  ; $FFC1 77 [MC-1000A]
                  RET                        ; $FFC2 C9 [MC-1000A]
; --- dados $FFC3-$FFFE: tabela dos 30 destinos originais dos vetores V0..V29 [MC-1000A] ---
vec_table:
        defw suffix_stub      ; $FFC3 -> $CCA5 [MC-1000A]
        defw VAR_VALUE        ; $FFC5 -> $E395 [MC-1000A]
        defw FIND_VAR         ; $FFC7 -> $E484 [MC-1000A]
        defw FAC_STORE_VAR    ; $FFC9 -> $ED2B [MC-1000A]
        defw alloc_stub       ; $FFCB -> $CC72 [MC-1000A]
        defw array_stub       ; $FFCD -> $F8FC [MC-1000A]
        defw offset_stub      ; $FFCF -> $FCF6 [MC-1000A]
        defw L_E7D8           ; $FFD1 -> $E7D8 [MC-1000A]
        defw FAC_STORE_HL     ; $FFD3 -> $ED22 [MC-1000A]
        defw primary_stub     ; $FFD5 -> $CF6D [MC-1000A]
        defw FRMEVL           ; $FFD7 -> $E2D0 [MC-1000A]
        defw oppush_stub      ; $FFD9 -> $CF5D [MC-1000A]
        defw CHECK_NUMERIC    ; $FFDB -> $E2BF [MC-1000A]
        defw OP_ADD_F         ; $FFDD -> $EE72 [MC-1000A]
        defw OP_SUB_F         ; $FFDF -> $EA95 [MC-1000A]
        defw OP_MUL_F         ; $FFE1 -> $EBCD [MC-1000A]
        defw OP_DIV_F         ; $FFE3 -> $EC2B [MC-1000A]
        defw OP_POW_F         ; $FFE5 -> $EF8A [MC-1000A]
        defw OP_AND           ; $FFE7 -> $E3DA [MC-1000A]
        defw OP_OR            ; $FFE9 -> $E3D9 [MC-1000A]
        defw REL_HANDLER      ; $FFEB -> $E414 [MC-1000A]
        defw neg_stub         ; $FFED -> $CF65 [MC-1000A]
        defw FAC_TO_STR       ; $FFEF -> $EE96 [MC-1000A]
        defw PARSE_NUMBER     ; $FFF1 -> $EDEF [MC-1000A]
        defw func_stub        ; $FFF3 -> $CCB6 [MC-1000A]
        defw FAC_TO_BCDE      ; $FFF5 -> $ED11 [MC-1000A]
        defw FAC_SUB_CONST    ; $FFF7 -> $EA8C [MC-1000A]
        defw RESET_STACK      ; $FFF9 -> $D9C7 [MC-1000A]
        defw L_EAFE           ; $FFFB -> $EAFE [MC-1000A]
        defw CHECK_STRING     ; $FFFD -> $E2C0 [MC-1000A]
        defb $00                              ; $FFFF . (nao alcancado: sobra/codigo morto/dado)

; fim da ROM ($FFFF)
```

## 10C. E/S da PL48: Centronics, RS-232 e PS/2 (banco 1)

Rotinas de E/S em `$C000` do banco 1 (cristal UART de
11,0592 MHz), entrada `io_entry` pelo gate a partir do stub
residente `stub_io` em `$CF6F`; GETKEY (`$C31B`) redirecionado ao
mesmo stub (função `$FF`). Portas: `$0B` PS/2 (leitura
D0=DATA/D1=CLK; escrita bit=1 puxa a linha para baixo, coletor
aberto), `$0C` Centronics (escrita latch de dados; leitura status
sem inversão: D7 BUSY, D6 /ACK, D5 PE, D4 SELECT, D3 /ERROR;
pronta = `$58`), `$0D` controle (bit=1 afirma o pino: D0 /STROBE,
D1 /AUTOFD, D2 /INIT, D3 /SELECTIN; repouso `$08`), `$0E` índice
UART, `$0F` registrador 16C550 selecionado. `PR#1`/`PR#2` imprimem
na Centronics (timeout ~1,4 s, strobe ~3 µs, /INIT ~116 µs no
primeiro caractere). UART 8N1 com FIFO, polling, baud 300–115200.
PS/2 por polling de CLK, frame de 11 bits com paridade validada,
scan codes set 2 decodificados para ASCII (ABNT2 padrão, US
selecionável), fila circular de 31 caracteres em RAM. **PS/2 em
dois modos**: teclado detectado ao ligar/reset funciona como o
teclado do MC-1000 e o seletor `PR#6` responde
`?RECURSO INDISPONIVEL ERRO`; sem teclado, a porta é só comunicação,
igual à RS-232, com `INP`/`OUT`/`WAIT -2` e o seletor `PR#6` como
dispositivo de `PRINT`/`LIST`/`INPUT`. Interface BASIC por mailbox
`$02D0–$02FF` (funções 0–21) via vetor USR → `stub_io`, ou por
registradores pela função `$28` do `B_EXT` (capítulo 10B.9);
detalhe no Apêndice F do Manual do BASIC. Livres: 9.326 B no banco
1, 1.640 B no banco 2, 12.770 B no banco 3.
