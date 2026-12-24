# Manual do BASIC MC-1000B

## Para a ROM MC-1000B paginada (expansão PL48 com pendrive via CH376S)

Preparado por Marcelo Coelho Silva.

> **MC-1000B CCE COLOR COMPUTER** · **47386 BYTES** (48 KiB com a PL48)
>
> Manual em português brasileiro para programador BASIC. Ele descreve a
> ROM **MC-1000B paginada**: as 25 correções de lógica, os modos
> `GR6`/`HGR2`, as paletas `COLOR=n`/`COLOR2=n`, o comando
> `CIRCLE X,Y,R` (sem parênteses), os comandos `BEEP`/`NOBEEP`
> (bip de tecla), a função `INKEY$` de leitura de tecla sem
> bloquear,
> os inteiros exatos `AB%`/`AB!` ativados pelo
> `CLEAR2`, os modos de texto **mono 64×32** (`COLUMN 80`) e
> **colorido 32 colunas** (`GR`/`GR6` + `COLUMN 32`) e o
> **armazenamento em pendrive** pelo controlador CH376S da placa PL48:
> `SAVE`/`LOAD` com nome entre aspas **ou expressão string**
> (`SAVE A$`, `SAVE "PROG"+".BAS"`), `TLOAD` com nome entre aspas,
> diretório por
> `LIST ""`, **dois arquivos sequenciais simultâneos** por `PR#3` e
> `PR#4` (com `SAVE`/`LOAD` do nome, `PRINT`/`LIST` gravando, `INPUT`
> lendo campos e `INPUT A$,n` lendo `n` bytes crus), a **serial
> RS-232 como dispositivo** por `PR#5` (`PRINT`/`LIST` enviando,
> `INPUT` lendo campos e `INPUT A$,n` lendo `n` bytes crus) e
> `TSAVE` para
> bloco binário, os comandos de arquivo `KILL`/`RENAME`/`COPY`/`MOVE`,
> o `LIST` com filtro `*`/`?` e consulta silenciosa de nome exato, o
> `FRE(1)`–`FRE(5)` de contagem do pendrive e o `EXIT [N]` de fechamento
> seletivo dos arquivos. Para linguagem de máquina há ainda os 6
> vetores avulsos de salto (extensão A/B) e o despachante único
> `B_EXT` em `$C14E`, só desta ROM (Capítulo 18), o `FORMAT` real do
> pendrive, as funções de tela `INPUT$`/`PUT$` e o teclado PS/2 em
> dois modos com o seletor `PR#6`. A flash SST39SF040 da placa tem
> 512 KiB paginados em 32 bancos de 16 KiB (latch de 5 bits na porta
> `$0A`): banco 0 principal com o monitor `DEBUG` integral, banco 1
> E/S (Centronics/RS-232/PS/2), tokens novos e bootstrap do
> armazenamento, banco 2 driver de pendrive + texto `COLUMN` e
> banco 3 inteiros `CLEAR2`; os bancos 4–31 são reserva segura, sem
> conteúdo executável vigente — a troca é automática, o programador
> não vê banco nenhum. As ROMs A, B e C têm as mesmas instruções
> BASIC (mesmos tokens, sintaxe e semântica), com limitações só em
> função do hardware de cada uma; nesta ROM, com a PL48, todas as
> instruções já estão disponíveis nas páginas da flash. A fita
> cassete funciona como no BASIC original — **nome entre
> aspas ou expressão string é pendrive; nome nu sem aspas é fita**. Driver de pendrive, texto e
> inteiros executam direto da ROM: `CLEAR2`/`COLUMN` são
> instantâneos e o pendrive guarda só arquivos do usuário. Erro de
> pendrive não para o BASIC: o resultado fica em `PEEK(240)`, o código em
> `PEEK(241)` e o contador de bytes de 32 bits em
> `PEEK(242)`/`PEEK(243)` (bits baixos) e `PEEK(469)`/`PEEK(470)`
> (bits altos) (Capítulo 14). A RS-232 e o teclado
> PS/2 da placa são acessados direto do BASIC, sem mailbox:
> `INP(-1)`/`OUT -1,valor` (serial) e `INP(-2)`/`OUT -2,valor`
> (PS/2) — e a serial também é o dispositivo `PR#5` —, e o `WAIT`
> ganhou timeout opcional em segundos, com o
> resultado em `PEEK(62)` (Capítulo 16).

### Origem e método

Este manual segue a estrutura pedagógica do *Manual de Instruções e
BASIC* da CCE (1ª edição, 1985), na transcrição com correções marcadas
publicada em <https://sites.google.com/site/ccemc1000/manual-do-basic>
(original em PDF indicado naquela página). O texto foi **reescrito**,
não copiado: capítulos, ordem de ensino e cobertura de comandos vêm do
manual da CCE; sintaxes, faixas, erros e exemplos foram conferidos no
comportamento real da ROM (análise da ROM original, registro das 25
correções e documentos dos recursos novos). Onde o manual de 1985 diverge da ROM real, a divergência é
sinalizada no texto com **Divergência do manual original**.

Na transcrição consultada, alguns trechos só existem como imagem e não
puderam ser lidos: a tabela de teclas SHIFT+letra, a tabela de códigos
de notas do capítulo de som, o mapa de memória detalhado, a lista de
códigos de erro do Apêndice A e a lista de palavras reservadas do
Apêndice B. Esses pontos foram complementados a partir da ROM real
(tabela de palavras-chave, tabela de códigos de erro e rotinas
medidas) e estão sinalizados quando a informação é parcial.

### Como ler as marcas

- **NOVO** — recurso que não existia na ROM original.
- **CORRIGIDO** — comportamento que era defeituoso na ROM original e foi
  consertado; o texto diz como era e como ficou.
- **Atenção** — armadilha de sintaxe ou de uso que pega programador
  experiente de outros BASICs.
- Exemplos em blocos `basic` podem ser digitados como estão. Saída
  esperada, quando importa, vem logo depois do bloco. Lembre que número
  impresso ganha um espaço antes (se era positivo) e um depois.

### Notas desta edição

Os exemplos e comportamentos descritos seguem a ROM MC-1000B paginada
na flash SST39SF040 de 512 KiB da PL48 (32 bancos de 16 KiB, latch de
5 bits na porta `$0A`, cristal UART de 11,0592 MHz), imagem única
`pl48-rom-b-512k.bin`, CRC32 `81496283`: banco 0 principal com
`DEBUG` e os 6 vetores avulsos (CRC32 `149438af`), banco 1 com E/S
Centronics/RS-232/PS/2, os tokens novos `$E0`–`$EF`, o despachante
`B_EXT` e o bootstrap do armazenamento (`99fbf192`), banco 2 driver
de pendrive + texto `COLUMN`/`INPUT$`/`PUT$` (`304fe815`) e banco 3
inteiros `CLEAR2` e inteiros de 32 bits do `B_EXT` (`1a076367`),
com o bloco comum `$FF9F–$FFFF` idêntico nos bancos e livres de
9.326 bytes no banco 1, 1.640 no banco 2 e 12.770 no banco 3; os
bancos 4–31 são reserva segura. A expansão PL48 tem 48 KiB de RAM e
o controlador CH376S em modo host USB; o pendrive guarda só arquivos
do usuário. As mensagens de erro desta ROM imprimem o nome por
extenso em português (`?NOME ERRO` / `?NOME ERRO EM n`, Apêndice A).
Se algo aqui divergir do que a máquina mostrar, a máquina vence — e
vale anotar a divergência.

## Sumário

- Capítulo 1 — Introdução: o que é o MC-1000B
- Capítulo 2 — Instalando e ligando: MAME4droid, hardware, teclado
- Capítulo 3 — Experimentando: som, cor, círculo e inteiro exato
- Capítulo 4 — Informações úteis: modos, operadores, números
- Capítulo 5 — Variáveis e tipos: float, string, `AB%` e `AB!`
- Capítulo 6 — Pronto para programar
- Capítulo 7 — Editando seu programa
- Capítulo 8 — Loops, desvios e decisões (e a tecla sem congelar)
- Capítulo 9 — Sub-rotinas e funções definidas
- Capítulo 10 — Funções numéricas
- Capítulo 11 — Som e música
- Capítulo 12 — Gráficos e cores: TEXT, GR, GR6, HGR, HGR2, CIRCLE X,Y,R
- Capítulo 13 — Strings e matrizes
- Capítulo 14 — Fita e pendrive: SAVE, LOAD, TLOAD, diretório e LIST com filtro, KILL/RENAME/COPY/MOVE, PR# em arquivo e CLEAR2
- Capítulo 15 — Sistema: memória, PEEK/POKE, portas, modo de jogo
- Capítulo 16 — RS-232 e teclado PS/2: PR#5, INP/OUT -1/-2 e WAIT com timeout
- Capítulo 17 — Outros comandos: PR#, TRON/TROF, TAB/SPC/VTAB, WIDTH
- Capítulo 18 — Linguagem de máquina: CALL, USR, vetores avulsos, B_EXT e o monitor DEBUG
- Capítulo 19 — Precisão numérica na prática
- Capítulo 20 — Referência alfabética de comandos e funções
- Apêndice A — Mensagens de erro
- Apêndice B — Palavras reservadas
- Apêndice C — Compatibilidade
- Apêndice D — As 25 correções, uma a uma
- Apêndice E — Variáveis de sistema úteis
- Apêndice F — Mailbox da PL48 (acesso avançado): baud, status e funções

## Capítulo 1 — Introdução: o que é o MC-1000B

O MC-1000 é o microcomputador colorido da CCE, com BASIC residente em
ROM de 16 KiB (`$C000`–`$FFFF`), vídeo do tipo MC6847, som de três
canais (AY-3-8910) e armazenamento em fita cassete. Um programa é uma
sequência de instruções numeradas que o interpretador executa linha a
linha; BASIC (*Beginner's All-purpose Symbolic Instruction Code*) é a
linguagem dessas instruções.

O **MC-1000B** é a edição corrigida e ampliada dessa ROM para a placa
de expansão **PL48**, que acrescenta 32 KiB de RAM (48 KiB no total),
a própria ROM paginada da placa na flash SST39SF040 de 512 KiB
(32 bancos de 16 KiB, latch de 5 bits na porta `$0A`: banco 0
principal com `DEBUG`, banco 1 E/S Centronics/RS-232/PS/2 + tokens
novos + bootstrap do armazenamento, banco 2 driver de pendrive +
texto `COLUMN`, banco 3 inteiros `CLEAR2`, bancos 4–31 de reserva
segura, troca automática por software) e um controlador **CH376S**
com conector USB-A para pendrive. Ela mantém as correções, a tabela original de 96 palavras (mais as
16 novas, Apêndice B), o formato de programa e o formato de fita, e
soma inteiros, texto e driver de pendrive executando direto da ROM, os 16
tokens novos `$E0`–`$EF` e o suporte a pendrive. Ao ligar com a PL48, o banner
diz `MC-1000B CCE COLOR COMPUTER` e `47386 BYTES`. Em resumo, o que
muda para quem programa:

| Recurso | Estado |
|---|---|
| 25 erros de lógica da ROM original | **CORRIGIDO** (Apêndice D) |
| Tecla segurada durante o programa | **CORRIGIDO**: não congela mais; ^C quebra, ^S pausa; em `FAST` o teclado é lido 1 vez a cada 8 comandos e o espaço não tem efeito, em `SLOW` a leitura é a cada comando e o espaço provoca a pausa breve (Capítulo 8) |
| `INKEY$` | **NOVO**: função de string sem parênteses; `""` sem tecla, 1 caractere com tecla, sem bloquear (Capítulo 8) |
| `GR6` 128×192 em 4 cores | **NOVO** |
| `COLOR2=n` (segunda paleta) | **NOVO** |
| `HGR2` preto/verde | **NOVO** (o `HGR` sempre foi preto/branco) |
| `CIRCLE X,Y,R`, R até 127 | **NOVO** (token `$E0`; sem parênteses) |
| `BEEP` / `NOBEEP` | **NOVO** (tokens `$E1`/`$E2`): liga/desliga só o bip de tecla; estado em `PEEK(244)` |
| `AB%` inteiro de 16 bits, `AB!` de 32 bits exatos | **NOVO**, via `CLEAR2` na ROM |
| `CLEAR2` | **NOVO**: ativa de imediato, direto da ROM, os inteiros exatos |
| Pendrive (CH376S) | **NOVO**: `PR#3`/`PR#4` dois arquivos sequenciais (`SAVE`/`LOAD` do nome, `PRINT`/`LIST` gravam, `INPUT` lê campos, `INPUT A$,n` lê bytes), sem `PR#3`/`PR#4` `SAVE "NOME.BAS"`/`LOAD "NOME.BAS"` programa e diretórios, nome também por expressão string (`SAVE A$`, `LOAD N$`, `SAVE* AB,M$`), `SAVE*`/`LOAD*` com aspas, `TLOAD "JOGO.BIN"`, `TSAVE "NOME",endereço,tamanho`, `LIST ""` diretório, resultado em `PEEK(240)`/`PEEK(241)` e contador de bytes em `PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)` |
| Arquivos do pendrive | **NOVO**: `KILL`/`RENAME`/`COPY`/`MOVE` (tokens `$E9`–`$EC`), `FORMAT` real (token `$EF`, FAT12/16/32 até 32 GiB), `LIST` com filtro `*`/`?` e nome exato silencioso, `FRE(1)`–`FRE(5)` (arquivos no diretório, abertos, bytes livres, total recursivo, última consulta) e `EXIT [N]` fechando os dois arquivos ou só um slot (Capítulos 14 e 15). São instruções das ROMs A, B e C; sem o hardware de armazenamento, são reconhecidas e falham pela limitação de hardware |
| Linguagem de máquina | **NOVO**: 6 vetores avulsos de salto nos mesmos endereços da ROM A (`PLOT_POINT`, `LINE_DRAW`, `GFX_CLEAR`, `VRAM_SHOW`, `VRAM_HIDE`, `PRINT_INT` sem sinal) e o despachante único `B_EXT` em `$C14E`, só na B — pendrive, E/S, texto `COLUMN` e inteiros de 32 bits por registradores (Capítulo 18) |
| RS-232 e teclado PS/2 (PL48) | **NOVO**: `PR#5` serial como dispositivo (`PRINT`/`LIST` enviam, `INPUT` lê campos/`INPUT A$,n` bytes), `INP(-1)`/`OUT -1,valor` serial sem bloquear, `INP(-2)`/`OUT -2,valor` PS/2; PS/2 em dois modos — teclado detectado ao ligar/reset funciona como o teclado do MC-1000, sem teclado a porta é só comunicação, com o seletor `PR#6`; mailbox só como acesso avançado (Capítulo 16, Apêndice F) |
| `WAIT` com timeout | **NOVO**: `WAIT porta,mascara,xor,tempo` em segundos; resultado em `PEEK(62)` (0 condição, 1 timeout); sem tempo, idêntico ao original |
| Fita cassete | inalterada: nome sem aspas continua sendo fita |
| Monitor `DEBUG` | integral, no banco 0 da flash paginada; entrar nele fecha os dois arquivos do pendrive antes |

Programas antigos rodam iguais, com as exceções de comportamento
corrigido listadas no Apêndice C — a principal é remover o hook `JOB`
do Ensjo, que ficou desnecessário e é incompatível com esta ROM.
Esta ROM só existe na PL48: conectada a placa, a RAM é sempre de
48 KiB e a ROM em uso é a B paginada. Para a máquina sem expansão
vale a MC-1000A, imagem separada. As ROMs A, B e C têm as mesmas
instruções BASIC — mesmos tokens, sintaxe e semântica —, com
limitações só em função do hardware que acompanha cada uma (a B com
a PL48, a C com a PEN1000): instrução sem o hardware é reconhecida
e falha pela limitação de hardware, não como erro de sintaxe. Na B,
todas as instruções já estão disponíveis nas páginas da flash.

## Capítulo 2 — Instalando e ligando

### Com a placa PL48 (caminho usual desta ROM)

1. Encaixe a PL48 no conector de expansão com o micro **desligado**.
   Conectada, ela é sempre 48 KiB de RAM com a ROM B paginada. Nunca
   encaixe ou retire a placa com o micro ligado.
2. Prepare um pendrive USB em formato **FAT** (FAT12/16/32; o
   usual é FAT32) — ou formate o próprio pendrive na máquina, com o
   comando `FORMAT` do BASIC (Capítulo 14). O pendrive guarda só
   arquivos do usuário, na raiz ou em subdiretórios (Capítulo 14);
   nomes são 8.3 em maiúsculas.
3. Insira o pendrive no conector USB-A da placa, de preferência com
   o micro desligado, e ligue. Confira o banner
   `MC-1000B CCE COLOR COMPUTER`, `47386 BYTES` e o prompt `OK` com o
   cursor piscante. `LIST ""` mostra o diretório do pendrive.
4. Para ativar os inteiros, digite `CLEAR2`: a ativação é imediata,
   direto da ROM (Capítulo 14).

Retire o pendrive só com os dois arquivos fechados (`EXIT 0` fecha os
dois de uma vez; confira com `IF FRE(2)=0`) e, de preferência, com o micro desligado: trocar com
arquivo aberto corrompe o sistema de arquivos do pendrive.

Exemplo, já com a placa e o pendrive no lugar:

```basic
LIST ""
CLEAR2
AB!=2000000000:PRINT AB!+1
```

### No hardware original, sem a PL48

O procedimento de 1985 continua válido: TV PAL-M no canal 13 pelo cabo
RF (balun), fonte de 9 V DC conferindo a voltagem da rede (110/220 V),
gravador cassete ligado pelos cabos EAR/MIC com volume em torno de 3/4
do máximo e controles de tom no meio. Nunca conecte ou desconecte
periférico com o micro ligado. Sem a expansão, use a MC-1000A (imagem
separada), com os 16 KiB originais: a B paginada só existe na PL48,
com os 48 KiB e o CH376S para o pendrive. Para voltar aos 16 KiB, retire
a expansão com o micro desligado.

### O teclado

Só há letras maiúsculas: o SHIFT combinado a uma letra produz um dos
26 comandos mais usados com uma tecla só (a lista impressa no teclado;
na transcrição do manual essa tabela é imagem e não foi recuperada —
os comandos em si estão todos no Capítulo 20). Ao apertar uma tecla
ouve-se um bip, exceto em programas que o suprimem (jogos) — e
**NOVO**: `NOBEEP` desliga esse bip de tecla (no editor, no
`INPUT`, durante a execução e no `DEBUG`) e `BEEP` religa; ele
nasce ligado no boot frio e o reset quente preserva a escolha. Só o
bip de tecla muda: `CHR$(7)`, os bips de fim de linha do editor e
`SOUND`/`TEMPO` continuam tocando.

Exemplo:

```basic
NOBEEP:PRINT PEEK(244)
PRINT CHR$(7);"BIPOU MESMO ASSIM"
BEEP:PRINT PEEK(244)
```

Teclas especiais:

- **RETURN** encerra cada entrada: linha de comando, linha de programa
  ou resposta a `INPUT`.
- **RUBOUT** apaga o caractere à esquerda do cursor ao digitar.
- **CTRL** combina com outra tecla: neste manual, `^C` significa CTRL+C.
  Os controles que importam estão no Capítulo 7 e na referência.
- **SHIFT+RESET** é o reset quente (*warm reset*): **CORRIGIDO** — ele
  restaura vetor de interrupção, hooks, modo BASIC, vídeo texto de 32
  colunas, `PR#0`, `FAST` e silencia o som, **preservando o programa**
  (variáveis são limpas). Na ROM original ele não restaurava estado
  nenhum e apagava o programa. Desligar e religar é o reset frio:
  programa e inteiros do `CLEAR2` se perdem, como no boot normal.
- **@** apaga a linha corrente inteira durante a digitação (ela continua
  na tela, mas sai do buffer).

Durante a execução: **^C** interrompe (`PAUSA EM n`, retomável com
`CONT`) e **^S** pausa até outra tecla ser apertada e solta. Em
`FAST` (o modo ao ligar) o teclado é lido 1 vez a cada 8 comandos e
a barra de espaço não tem efeito nenhum; em `SLOW` a leitura é a
cada comando e o espaço apertado provoca a pausa breve clássica
(Capítulo 8). **CORRIGIDO:** na ROM original, segurar *qualquer*
tecla congelava o programa até soltar; agora o programa continua
rodando com a tecla segurada.

## Capítulo 3 — Experimentando

Três programas curtos para ver a máquina antes de estudar. Digite cada
linha, confira e tecle RETURN; `RUN` executa, ^C para.

Som — uma sirene de dois tons:

```basic
10 TEMPO 150,2,1
20 SOUND 87,15,1
30 SOUND 96,15,1
40 GOTO 20
RUN
```

Gráfico de alta resolução — triângulos deslocando:

```basic
NEW
10 HGR
20 FOR A=1 TO 10
30 B=B+10
40 PLOT 30+B,60 TO 30+B,180 TO 90+B,120 TO 30+B,60
50 NEXT
60 FOR I=1 TO 500:NEXT
RUN
```

Volte ao texto com `TEXT`. O `HGR` é preto/branco; para cor, use `GR`
ou o novo `GR6`, com `COLOR=n` — repare no sinal de igual:

```basic
NEW
10 GR6
20 COLOR=3:CIRCLE 64,96,60
30 COLOR=1:CIRCLE 64,96,40
40 COLOR2=2:CIRCLE 64,96,20
50 GOTO 50
RUN
```

E o inteiro exato de 32 bits (exige o `CLEAR2` já feito, Capítulo 14):

```basic
AB!=2000000000:PRINT AB!+1
```

Saída: ` 2000000001` — sem perder o 1, o que o float comum não faz.

## Capítulo 4 — Informações úteis

### Execução direta e programada

Sem número de linha, a instrução executa na hora e é esquecida (os
valores das variáveis ficam):

```basic
X=6+2+7:PRINT X
```

Com número de linha (0 a 65535), ela é guardada e executada com `RUN`,
quantas vezes quiser. Linhas podem ser digitadas fora de ordem; o
computador ordena. Use passos de 10 para poder inserir linhas depois.
Várias instruções cabem numa linha, separadas por `:`. O editor aceita
até **254 caracteres** por linha.

> **Divergência do manual original:** ele fala em 255 caracteres por
> linha; o limite real do editor é 254. Literal de string com mais de
> 255 caracteres (só alcançável via programa carregado) agora dá
> `?FUNCAO INVALIDA ERRO` — **CORRIGIDO**: antes o comprimento dava a volta em 8
> bits (`LEN` de 256 caracteres valia 0).

Algumas instruções só fazem sentido num dos modos: `INPUT` e `DEF FN`
em modo direto dão `?SO EM PROGRAMA ERRO`; `CONT` sem pausa dá `?NAO PODE CONTINUAR ERRO`.

### Operadores e precedência

Aritméticos: `+` `-` `*` `/` `^` (potência; no teclado original, ↑) e
`-` unário. Relacionais: `=` `<>` (ou `><`) `<` `>` `<=` (ou `=<`)
`>=` (ou `=>`). Lógicos: `NOT`, `AND`, `OR` — operam bit a bit sobre
inteiros de 16 bits convertidos do float; comparação verdadeira vale
**-1** e falsa **0**.

Ordem de avaliação (da maior para a menor prioridade):

| Prioridade | Operação |
|---|---|
| 1 | parênteses `( )` |
| 2 | `^` potência (associativa à esquerda: `2^3^2` = 64) |
| 3 | `-` negação (`-2^2` = -4) |
| 4 | `*` `/` |
| 5 | `+` `-` (e concatenação de strings com `+`) |
| 6 | relações `= <> < > <= >=` |
| 7 | `NOT` |
| 8 | `AND` |
| 9 | `OR` |

Empate de prioridade resolve da esquerda para a direita.

Exemplo: `PRINT 2+3*4;(2+3)*4;2^3;1<2;3 AND 1;NOT 0` imprime
` 14  20  8 -1  1 -1`. Não há
`ELSE`: `IF 1 THEN PRINT "A" ELSE PRINT "B"` imprime `A 0` e dá
`?SINTAXE ERRO` (o `ELSE` é lido como variável). Também não há `?` como
abreviatura de `PRINT`.

### Números

O número comum é float MBF de 32 bits: faixa aproximada de
±2,9×10⁻³⁹ a ±1,7×10³⁸, com **6 dígitos significativos impressos** e
precisão real de ~6–7 dígitos. Inteiros só são exatos até 16.777.216:
`16777216+1` imprime `16777218`. Fora da faixa de impressão
[0,01 … 999999], usa notação científica: `1234567` vira `1.23457E+06`,
`0.00001` vira `1E-05`, `1/3` imprime `.333333`. Estouro dá
`?ESTOURO NUMERICO ERRO` (não há código OV nesta ROM); número pequeno demais vira 0
em silêncio (`1E-39` = 0); divisão por zero, inclusive `0/0`, dá
`?DIVISAO POR ZERO ERRO`.

**CORRIGIDO:** o expoente do parser dava a volta em 8 bits — `1E256`
valia 1, `1E255` valia 0,1. Agora `1E256` e `1E999` dão `?ESTOURO NUMERICO ERRO`,
`1E-999` dá 0, e cancelamentos legítimos continuam exatos. Vale também
para `VAL`.

Exemplo: `PRINT 1/3;1234567` imprime ` .333333 1.23457E+06`.

> **Divergência do manual original:** ele descreve os reais como “seis
> dígitos após a vírgula” e faixa de 1E±38; o real é 6 dígitos
> significativos impressos sobre mantissa de ~7 dígitos, faixa
> ±1,7×10³⁸. O Capítulo 19 mostra como tirar precisão prática disso —
> e dos inteiros novos.

### Palavras reservadas

São 112 palavras-chave tokenizadas (Apêndice B): as 96 originais,
sem alteração, mais 16 novas — `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`,
`COLOR2`, `HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`, `KILL`, `RENAME`,
`COPY`, `MOVE`, `INPUT$`, `PUT$` e `FORMAT` (tokens `$E0`–`$EF`),
as mesmas nas ROMs A, B e C, com limitações só de hardware. Nome de variável não pode começar com palavra
reservada: `TOTAL=5` dá `?SINTAXE ERRO`, porque tokeniza `TO`+`TAL`;
`PRINTX=5` idem — e as 16 novas também não servem como variável
(`BEEP=5`, `CIRCLE=5`, `KILL=5` dão `?SINTAXE ERRO`, e `INKEY$` é função
reservada). Programas antigos tokenizam idênticos: os 96 tokens
originais não mudaram. Espaços são em geral ignorados: `GO TO` e
`FORI=1TO3` funcionam — mas a palavra nova é uma só: `GR 6` e
`CLEAR 2` (com espaço) são os comandos originais `GR`/`CLEAR` com
argumento, não `GR6`/`CLEAR2`.

Exemplo: `10 FORI=1TO3:PRINT I;:NEXT` roda; já `10 BEEP=5` dá
`?SINTAXE ERRO`, porque `BEEP` é reservada.


## Capítulo 5 — Variáveis e tipos

### Os quatro tipos

| Sintaxe | Tipo | Faixa | Bytes do valor | Precisão |
|---|---|---|---:|---|
| `AB` | float (MBF) | ±2,9×10⁻³⁹ a ±1,7×10³⁸ | 4 | ~6–7 dígitos |
| `AB$` | string | até 255 caracteres | descritor + caracteres | exata |
| `AB%` | inteiro curto, 16 bits | -32768 a 32767 | 2 | exata |
| `AB!` | inteiro longo, 32 bits | -2147483648 a 2147483647 | 4 | exata |

`AB`, `AB$`, `AB%` e `AB!` são **quatro variáveis distintas**.

Exemplo (após um `CLEAR2` direto): `AB=1.5:AB$="OI":AB%=42:PRINT
AB;AB$;AB%` imprime ` 1.5 OI 42`. Os tipos
`%` e `!` são **NOVOS** e só existem depois do `CLEAR2` (Capítulo 14);
antes de ativar, `AB%`/`AB!` dão `?SINTAXE ERRO`, como na ROM original —
inclusive em programa carregado de fita, que lista mas não executa
essas linhas na ROM sem inteiros.

Regras de nome, para todos os tipos:

- começa com letra, segue com letras/dígitos, sem palavra reservada no
  início;
- **só os dois primeiros caracteres são significativos**: `AB%`,
  `ABC%` e `ABACAXI%` são a mesma variável; `ETA` e `ET` também;
- variável não atribuída vale 0 (ou string vazia `""`);
  `%`/`!`/`$` só são sufixo logo após o nome; em outro contexto, erro
  de sintaxe. Não há tipo `#`. As 16 palavras novas (`CIRCLE`, `BEEP`,
  `NOBEEP`, `GR6`, `COLOR2`, `HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`,
  `KILL`, `RENAME`, `COPY`, `MOVE`)
  são reservadas e não servem como nome de variável, em nenhum
  tipo.

### Atribuição e conversão dos inteiros

Atribuir trunca a fração **em direção a zero**; fora da faixa, `?ESTOURO NUMERICO ERRO
ERRO` e nada é gravado; tipo errado (string em número ou vice-versa),
`?TIPO INCOMPATIVEL ERRO`:

```basic
10 AB%=3.9:AB!=-3.9
20 PRINT AB%;AB!
```

Saída: ` 3 -3 `. E:

```basic
10 AB%=32767:PRINT AB%
20 AB%=32768
```

imprime ` 32767 ` e depois `?ESTOURO NUMERICO ERRO EM 20`.

Literal inteiro grande é exato, sem passar pelo float, e o mesmo vale
para `INPUT`, `READ`/`DATA`, `VAL`, `PRINT` e `STR$`:

```basic
10 AB!=2000000000
20 PRINT AB!;AB!+1;STR$(AB!)
```

Saída: ` 2000000000 2000000001 2000000000`, todos os dígitos, sem ponto
decimal — inclusive `-2147483648`.

### Matriz completa: destino × origem

Atribuir entre tipos diferentes segue sempre a mesma matriz. A linha
é o **destino** (lado esquerdo do `=`), a coluna é a **origem**
(lado direito):

| Destino \ Origem | `AB` (float) | `AB$` (string) | `AB%` (curto) | `AB!` (longo) |
|---|---|---|---|---|
| `AB` (float) | cópia | `?TIPO INCOMPATIVEL ERRO` | exato | converte para float |
| `AB$` (string) | `?TIPO INCOMPATIVEL ERRO` | cópia | `?TIPO INCOMPATIVEL ERRO` | `?TIPO INCOMPATIVEL ERRO` |
| `AB%` (curto) | trunca; `?ESTOURO NUMERICO ERRO` fora da faixa | `?TIPO INCOMPATIVEL ERRO` | cópia | exato se couber; `?ESTOURO NUMERICO ERRO` fora |
| `AB!` (longo) | trunca; `?ESTOURO NUMERICO ERRO` fora da faixa | `?TIPO INCOMPATIVEL ERRO` | exato, sempre | cópia |

Em resumo: número com número converte; string com número, em
qualquer direção, é `?TIPO INCOMPATIVEL ERRO` — mesmo quando a string contém só
dígitos, como `AB$="42":AB=AB$`. Nas conversões numéricas:

- float para inteiro **trunca em direção a zero** antes de validar a
  faixa: `-3.9` vira `-3`, `32767.9` cabe em `AB%` como `32767` e
  `-32768.9` como `-32768`;
- fora da faixa do destino, `?ESTOURO NUMERICO ERRO` e **o valor antigo do destino
  fica intacto**: com `CD%=7` e `AB!=32768`, `CD%=AB!` dá `?ESTOURO NUMERICO ERRO`
  e `PRINT CD%` continua mostrando ` 7 `;
- `AB%` para `AB!` é sempre exato (`-32768` e `32767` incluídos), e
  `AB%` para float também;
- `AB!` para float passa pela precisão do float (~6–7 dígitos):
  valores grandes perdem os últimos dígitos.

```basic
10 AB=-3.9:AB%=-32768
20 CD%=AB:CD!=AB%:CD=AB%
30 PRINT CD%;CD!;CD
40 AB!=2000000001:CD=AB!:PRINT CD
```

Saída: `-3 -32768 -32768` e, na linha seguinte, ` 2E+09 ` — o
`2000000001` exato de `AB!` vira o float que imprime `2E+09`. Já
`AB!=123456:CD=AB!:PRINT CD` imprime ` 123456 `, sem perda visível.

A passagem explícita de string para número é por `VAL`:

```basic
10 AB$="42.9":CD%=VAL(AB$):PRINT CD%
```

Saída: ` 42 `. `VAL` lê o número do texto, e a atribuição ao destino
trunca e valida como acima: `AB$="-3.9":CD!=VAL(AB$)` grava `-3`;
`VAL("2000000000")` em `AB!` é exato.

A passagem explícita de número para string é por `STR$`, exata
também para inteiro longo: `AB!=2000000000:CD$=STR$(AB!)` grava
`" 2000000000"`, com todos os dígitos, antes ou depois do
`CLEAR2` — como as demais funções de string (`CHR$`, `LEFT$`,
`MID$`, `RIGHT$`), que se comportam igual com os inteiros ativos
ou não.

### Operações com inteiros: o que é exato e o que promove

- `+`, `-` e comparações entre inteiros (misturando `AB%`, `AB!` e
  constantes inteiras) são **exatos em 32 bits**. Estouro dá `?ESTOURO NUMERICO ERRO
  ERRO`: com `AB!=2000000000`, `AB!=AB!+AB!` erra; negar
  `-2147483648` também.
- `*`, `/`, `^`, `AND`/`OR`/`NOT` e as funções matemáticas **promovem
  para float**, como no BASIC clássico: acima de ~16 milhões pode
  haver perda nesse caminho, e a atribuição de volta a `AB%`/`AB!`
  valida a faixa. Ou seja: `AB!*2` pode aproximar; `AB!+AB!` nunca.
- Comparação verdadeira vale -1, falsa 0, também com inteiros.
- Inteiro serve como argumento de comando (`PLOT`, `CIRCLE` etc.);
  raio gigante em `CIRCLE` dá `?FUNCAO INVALIDA ERRO`.

Exemplo (após um `CLEAR2` direto): `AB!=2000000000:PRINT
AB!+AB!` dá `?ESTOURO NUMERICO ERRO` (estouro exato), enquanto `PRINT AB!*2`
promove para float e imprime em notação científica.

### FOR, DIM e arrays com inteiros

```basic
10 FOR I%=1 TO 3:PRINT I%;:NEXT
20 FOR I!=10 TO 0 STEP -5:PRINT I!;:NEXT
```

Saída: ` 1  2  3  10  5  0 `. Use `STEP` inteiro: o passo é somado em
float e truncado ao gravar na variável inteira.

```basic
10 DIM A%(100),B!(10)
20 A%(100)=-32768:B!(10)=2000000000
30 PRINT A%(100);B!(10);A%(0)
```

Saída: ` -32768 2000000000 0 `. Elemento de array ocupa 2 bytes
(`%`) ou 4 bytes (`!`); a entrada de variável simples na tabela
continua com 6 bytes. Índice fora da faixa dá `?INDICE FORA DA FAIXA ERRO`, redimensionar
dá `?ARRAY REDIMENSIONADO ERRO`, índice negativo `?PARAMETRO INVALIDO ERRO`, índice fracionário trunca —
os mesmos erros dos outros arrays.

`CLEAR`/`NEW`/`RUN` zeram os inteiros como os demais tipos. Parâmetro
de `DEF FN` não pode ter sufixo inteiro (erro de sintaxe); dentro da
função, o parâmetro continua float, mas o corpo pode usar `AB%`/`AB!`
globais.

### Strings (resumo; detalhes no Capítulo 13)

String é texto entre aspas, até 255 caracteres, espaços incluídos;
`""` é a string vazia. Concatenação é com `+`; resultado acima de 255
caracteres dá `?STRING LONGA ERRO`. Comparação de strings funciona inclusive com
`CHR$(0)` embutido.

Exemplo: `A$="MC"+"-1000":PRINT A$;LEN(A$)` imprime `MC-1000 7`.

## Capítulo 6 — Pronto para programar

### LET e atribuição

`LET A=4+3+84` atribui; a palavra `LET` é opcional (`A=4+3+84`). Vale
para os quatro tipos, com as conversões do Capítulo 5.

Exemplo:

```basic
10 LET A=40+2
20 B$="RESPOSTA"
30 PRINT B$;A
```

### PRINT

`PRINT` exibe expressões, strings e resultados. Separadores: `;` cola
o próximo item logo após o anterior; `,` avança para o próximo campo
de 14 caracteres; terminar a lista com `;` ou `,` suprime a quebra de
linha. `PRINT` sozinho imprime uma linha em branco. Número positivo
ganha espaço antes e depois; string não ganha espaço nenhum.

```basic
10 AREA=3*3
20 PRINT "A AREA E ";AREA;" METROS QUADRADOS"
```

Cláusulas dentro do `PRINT`: `TAB(n)` (coluna, 1-based; `TAB(0)` dá
`?PARAMETRO INVALIDO ERRO`), `SPC(n)` (n espaços, n ≥ 0) e `VTAB(n)` (linha 0–15 em
32 colunas). Elas vêm depois de um item da lista, separadas por
`;`: `PRINT "";TAB(5);"X"`, `PRINT "A";SPC(3);"B"`,
`PRINT "";VTAB(12);"X"`. **CORRIGIDO:** `VTAB` jogava o cursor para
fora da VRAM; agora põe o X na linha 12, preservando a coluna.
Detalhes no Capítulo 17.

**Texto em modo gráfico:** depois de ativar o texto incorporado com
`COLUMN` ou `GR6` (o payload gráfico/texto, tipo 2 — Capítulo 15),
o `PRINT` escreve texto legível na grade de texto sobre o modo
gráfico, sem precisar voltar com `TEXT`; a grade nasce na linha 0
na entrada em modo gráfico. `PRINT` sozinho, sem lista, imprime a
linha em branco também na grade. Sem a ativação por `COLUMN`/`GR6`,
em modo gráfico o `PRINT` escreve códigos de texto na VRAM gráfica,
como no original.

### HOME, RUN, NEW

- `HOME` limpa a tela de texto e põe o cursor no canto superior
  esquerdo. Funciona direto e em programa. Em modo gráfico, com o
  texto ativado por `COLUMN`/`GR6`, o `HOME` limpa a grade e
  **permanece em modo gráfico**.
- `RUN` executa do início; `RUN 30` executa a partir da linha 30.
  `RUN` limpa variáveis antes.
- `NEW` apaga programa, variáveis, arrays e `DEF FN` e reinicia a
  execução — é o mesmo `NEW` nas três ROMs (token `$AC`, rotina
  `$D9A1`). Não limpa a tela nem o modo de vídeo, não desativa
  `CLEAR2`/`COLUMN`/inteiros nem o armazenamento, e preserva o teto de
  memória vigente. Antes de digitar programa novo, dê `NEW` — senão
  as linhas velhas se misturam com as novas. Contraste: `CLEAR`
  limpa só variáveis/strings/`DATA`/`CONT`, preservando o programa;
  `EXIT` sem parâmetro, sob `PR#0`/`PR#1`/`PR#2`, é warm reset —
  restaura o estado e limpa variáveis, preservando o programa
  (Capítulo 15); `NEW` é o único que apaga o programa.

Exemplo (modo direto):

```basic
NEW
10 HOME:PRINT "OLA"
RUN
RUN 10
```

### INPUT

`INPUT` para o programa, mostra `?` (ou o prompt dado) e espera a
resposta com RETURN:

```basic
10 INPUT "QUAL A SUA IDADE?";A
20 INPUT "NOME ";N$
30 INPUT A,B,C
40 PRINT N$;A+B+C
```

Várias variáveis separadas por vírgula pedem dados separados por
vírgula; se faltar dado, aparece novo `?` de continuação; se sobrar,
`?IGNOROU EXTRA`. **CORRIGIDO:** dado inválido (texto onde se espera
número) agora mostra **`?REENTRE DADOS`** e pede de novo — na ROM
original essa mensagem era inalcançável e o usuário recebia
`?SINTAXE ERRO`. ^C aborta o `INPUT`. `INPUT AB!` lê inteiro exato de
32 bits. **NOVO:** com `PR#3` ou `PR#4` e um arquivo de leitura aberto
por `LOAD "NOME"`, o `INPUT` lê os campos do pendrive em vez do
teclado — inclusive em modo direto; e `INPUT A$,n` lê `n` bytes crus
do arquivo para a string `A$` (Capítulo 14). Com `PR#5`, o `INPUT`
lê os mesmos campos da serial RS-232, e `INPUT A$,n` lê `n` bytes
crus dela (Capítulo 16).

### DATA, READ, RESTORE

`DATA` guarda constantes no programa; `READ` as distribui às variáveis
na ordem; `RESTORE` volta ao primeiro `DATA`, `RESTORE 80` ao `DATA`
da linha 80 em diante:

```basic
10 READ A,B,C$:PRINT A;B;C$
20 RESTORE:READ D:PRINT D
30 DATA 1,2,"TRES"
```

`DATA` pode ficar em qualquer lugar e ser dividido em várias linhas;
executado como comando, é pulado. String em `DATA` pode ir sem aspas,
e palavra-chave dentro de `DATA` vira texto (`DATA PRINT,FOR` lê
`"PRINT"`/`"FOR"`). Ler além do fim dá `?SEM DADOS ERRO`. `READ AB!` com
`DATA 2000000000` é exato.

### LIST e AUTO (resumo)

`LIST` lista o programa; formas com faixa e o editor estão no
Capítulo 7. **NOVO:** com string, `LIST` lista o diretório atual do
pendrive em vez do programa: `LIST ""`/`LIST "*"` tudo,
`LIST "*.BAS"` com filtro `*`/`?`, e nome exato sem curinga
(`LIST "ARQ.TXT"`) é consulta silenciosa, sem imprimir nada
(Capítulo 14). Com `PR#3`/`PR#4` e arquivo de
saída aberto naquele `PR#`, o `LIST` numérico grava a listagem no
arquivo; com `PR#5`, envia a listagem pela serial (Capítulo 16). `AUTO` numera as linhas sozinho a partir de 10
(`AUTO 100` a partir de 100; `AUTO 100-200` com teto); saia com ^C.

Exemplo (modo direto):

```basic
LIST 10-30
LIST ""
AUTO 100
```

### REM, END, STOP, CONT

- `REM` comenta: tudo até o fim da linha é ignorado na execução e
  aparece no `LIST`.
- `END` encerra o programa (útil para separar o principal das
  sub-rotinas). Sem `END`, o programa acaba na última linha.
- `STOP` pausa com `PAUSA EM n`; `CONT` retoma de onde parou. ^C
  durante a execução pausa do mesmo jeito e também aceita `CONT`.
  Editar o programa invalida o `CONT` (`?NAO PODE CONTINUAR ERRO`).

Exemplo (no `PAUSA EM 30`, digite `CONT`):

```basic
10 REM COMENTARIO
20 PRINT "ANTES"
30 STOP
40 PRINT "DEPOIS":END
50 PRINT "NAO EXECUTA"
```

### CLEAR e CLEAR2 (resumo)

`CLEAR` zera variáveis, strings, `DATA` e `CONT`, sem apagar o
programa: `CLEAR 1000` (1000 bytes de espaço de strings; padrão de
boot: 512) e `CLEAR 1000,12288` (com himem). O argumento é
obrigatório: `CLEAR` sozinho dá `?FALTA OPERANDO ERRO`, como sempre foi.
**NOVO:** `CLEAR2` ativa de imediato os inteiros da ROM, com os
mesmos argumentos opcionais — Capítulo 14.
Repare: `CLEAR 2` (com espaço) é o `CLEAR` comum com espaço de
strings de 2 bytes; `CLEAR25`, colado, tokeniza `CLEAR2` + `5`, ou
seja, é o `CLEAR2` com argumento 5 (espaço de strings de 5 bytes)
— e ativa os inteiros. Para espaço de 25 sem ativar inteiros,
escreva `CLEAR 25`.

Exemplo:

```basic
10 A=5
20 CLEAR 512
30 PRINT A
CLEAR2
AB!=2000000000:PRINT AB!+1
```

## Capítulo 7 — Editando seu programa

### LIST com faixa

| Forma | Mostra |
|---|---|
| `LIST` | programa inteiro |
| `LIST 50` | só a linha 50 |
| `LIST 50-90` | da linha 50 à 90 |
| `LIST 50-` | da 50 ao fim |
| `LIST -90` | do começo à 90 |
| `LIST ""` / `LIST "*"` / `LIST "*.*"` | diretório atual do pendrive inteiro, subdiretórios marcados `<DIR>` — **NOVO** |
| `LIST "*.BAS"`, `LIST "PROG?.TXT"`, `LIST "JOGO*"` | só as entradas que casam com o filtro `*`/`?` — **NOVO** |
| `LIST "ARQ.TXT"` | nome exato sem curinga: consulta silenciosa, não imprime nada — **NOVO** |

A regra é a mesma do Capítulo 14: **aspas = pendrive**; sem aspas,
`LIST` é o de sempre, numérico, e vai para o `PR#` ativo. O `LIST`
de diretório com filtro aparece na tela (com `PR#1`, só na
impressora; com `PR#2`, nos dois; com `PR#3`/`PR#4`/`PR#5`, na
tela) e **preserva os arquivos abertos, o diretório corrente e o
`PR#` ativo**; o nome exato não imprime em saída nenhuma, sob
qualquer `PR#`. Ao fim, os contadores compartilhados guardam
quantas entradas casaram e a soma dos tamanhos (Capítulo 14), e
`PRINT FRE(5)` lê a quantidade. O `LIST` numérico, com
`PR#3`/`PR#4` e arquivo de saída aberto naquele `PR#`, grava a
listagem no arquivo, como iria para a impressora; com `PR#5`, envia
a listagem pela serial.

Durante a listagem, ^S pausa (outra tecla continua) e ^C interrompe.

Exemplo (modo direto): `LIST 50-90` lista só esse trecho;
`LIST ""` lista o diretório do pendrive.
**CORRIGIDO:** tecla comum segurada não congela mais a listagem, e o
scroll copia a tela corretamente — na ROM original a última linha
recebia lixo de além da VRAM em vez de ser limpa.

### Corrigir digitando

- Antes do RETURN: **RUBOUT** apaga à esquerda; **@** apaga a linha
  corrente inteira do buffer.
- Depois do RETURN: redigite o número da linha com o conteúdo certo,
  ou só o número + RETURN para apagar a linha.
- Inserir linha entre duas existentes: use um número intermediário.

Exemplo: para corrigir a linha 20 e inserir uma entre a 20 e a 30,
redigite `20 PRINT "CERTO"` e depois `25 PRINT "NO MEIO"`; para
apagar a 25, digite só `25` e RETURN.

### EDIT

`EDIT 50` entra no editor da linha 50 (só modo direto).

Exemplo (modo direto, com a linha já digitada):

```basic
50 PRINT "OLA"
EDIT 50
``` As teclas de
comando SHIFT+letra não valem dentro dele. Subcomandos, sem RETURN:

| Tecla | Efeito |
|---|---|
| espaço | mostra o próximo caractere da linha, avançando |
| `L` | mostra a linha inteira e volta ao início dela |
| `I` | entra em inserção: o que digitar entra antes do cursor |
| `D` | apaga o caractere sob o cursor (mostrado entre barras) |
| `S` | substitui: digite o caractere novo antes do `S` |
| `H` | apaga do cursor ao fim e insere texto novo |
| `X` | mostra do cursor ao fim e entra em inserção |
| `Q` | sai sem alterar a linha |
| RETURN | grava a linha editada e sai |

### Caracteres de controle na tela

Estes códigos, impressos com `PRINT CHR$(n);` ou digitados com CTRL,
movem o cursor. **CORRIGIDO** em bloco: na ROM original `CHR$(12)` não
avançava o cursor (e ^H/^J/^K/^L não moviam o cursor na tela durante a
edição), `CHR$(127)` era impresso como caractere comum e o
posicionamento `ESC =` caía uma linha abaixo em 32 colunas.

| Código | Tecla | Efeito |
|---:|---|---|
| 7 | ^G | bip |
| 8 | ^H | cursor uma coluna à esquerda |
| 10 | ^J | cursor uma linha abaixo |
| 11 | ^K | cursor uma linha acima |
| 12 | ^L | cursor uma coluna à direita (na última célula, bipa e fica) |
| 13 | RETURN | início da próxima linha |
| 26 | ^Z | limpa a tela |
| 30 | ^^ | cursor para o canto superior esquerdo (home) |
| 127 | DEL | apaga uma célula à esquerda e recua uma |
| 27 `=` linha coluna | ESC | posiciona o cursor na linha/coluna dadas (códigos crus ou +32) |

Exemplo: `PRINT CHR$(27);"=";CHR$(5);CHR$(10);"X";` escreve X na
linha 5, coluna 10.

> Resíduo conhecido, não corrigido para não arriscar o `PRINT`: após
> `CHR$(12)`/DEL/`ESC`/`VTAB`, a coluna interna do `PRINT` pode ficar
> uma posição adiantada, e `TAB`/quebra de linha podem sair uma coluna
> deslocados depois de um DEL.

## Capítulo 8 — Loops, desvios e decisões

### FOR … TO … STEP … NEXT

```basic
10 FOR A=1 TO 100 STEP 2
20 PRINT A;
30 NEXT A
```

`STEP` omitido vale +1; passo pode ser negativo ou fracionário, e o
limite é avaliado uma vez. O nome após `NEXT` pode ser omitido, mas em
loops aninhados ele é o que garante o fechamento certo — loops não
podem se cruzar. Comportamentos herdados, que surpreendem mas são o
desenho: o teste é só no `NEXT`, então `FOR I=3 TO 1` executa o corpo
**uma vez**; `STEP 0` nunca termina; reusar a mesma variável num `FOR`
interno destrói o frame externo e o `NEXT` de fora dá `?NEXT SEM FOR ERRO`.
Variável de controle pode ser `I%`/`I!` (Capítulo 5).

### GOTO, IF, ON

```basic
10 INPUT "DOIS NUMEROS";A,B
20 IF A=B GOTO 50
30 PRINT "DIFERENTES":END
50 PRINT "IGUAIS"
```

`IF cond THEN linha` e `IF cond THEN comando` são as formas com
`THEN`; sem `ELSE`. `ON X GOTO 40,50,60` desvia para a X-ésima linha
da lista; `ON X GOSUB ...` idem para sub-rotinas. `X` trunca
(`ON 1.9` = 1); `X=0` ou maior que a lista simplesmente continua no
comando seguinte; `X` negativo ou acima de 255 dá `?PARAMETRO INVALIDO ERRO`. GOTO
para linha inexistente dá `?LINHA INEXISTENTE ERRO`.

Relações e lógicos combinam como no Capítulo 4:

Exemplo de `ON`:

```basic
10 A=2
20 ON A GOTO 100,200
30 END
100 PRINT "UM":END
200 PRINT "DOIS"
```

Relações e lógicos combinam como no Capítulo 4:
`IF A>B AND B>C THEN ...`, `IF NOT A=1 THEN ...`. Lembre que `AND`/`OR`
são bit a bit: `(3 AND 1)` vale 1, e comparação vale -1/0, então
`1<2<3` vale -1 e `3>2>1` vale 0 (encadeamento aritmético).

### A tecla durante o programa — INKEY$ — NOVO

**CORRIGIDO (o conserto que mais muda jogo em BASIC):** na ROM
original, a checagem de ^C/^S entre comandos reusava a rotina
bloqueante “espera apertar e soltar”, e segurar qualquer tecla
congelava o programa inteiro. Agora a checagem usa só a varredura sem
espera: tecla comum não congela, ^C quebra sem esperar soltar, ^S
pausa até outra tecla apertada+solta, e o bip toca uma vez por
tecla nova, só em modo BASIC. Em `FAST` a checagem entre comandos é
rareada (1 vez a cada 8 comandos) e o espaço não tem efeito; em
`SLOW` a checagem é a cada comando e o espaço apertado provoca a
pausa breve (seção `FAST` e `SLOW`, abaixo).

**NOVO:** sobre essa checagem, a ROM tem a função `INKEY$` (token
`$E8`, palavra reservada), que lê a tecla **sem bloquear**. A sintaxe
é sem parênteses e sem argumento, como função de string dentro de
uma expressão: `A$=INKEY$`, `IF INKEY$="Q" THEN END`,
`PRINT INKEY$`. `INKEY$()` dá `?SINTAXE ERRO`, e `INKEY$` como comando
solto também: ela só existe dentro de expressão.

O retorno é `""` (string vazia) se nenhuma tecla estava pressionada,
ou uma string de 1 caractere com a tecla. Não há fila nem consumo:
tecla segurada repete a cada comando. A leitura do `INKEY$` é
**fresca** nos dois modos — inclusive em `FAST`, sem esperar a
cadência de 8 comandos (no máximo uma leitura por comando, mesmo
com vários `INKEY$` no mesmo comando, que veem o mesmo estado). Em
modo direto vale a leitura na hora. O joystick entra como tecla
pelo mesmo caminho, sem código especial. Esperar uma tecla, e sair
com Q:

```basic
10 A$=INKEY$:IF A$="" THEN 10
20 PRINT "TECLA: ";A$
30 IF A$<>"Q" THEN 10
```

Num laço de jogo, o padrão é ler uma vez por volta e testar:

```basic
10 I$=INKEY$
20 IF I$="Q" THEN END
30 PRINT I$;:GOTO 10
```

Segure Q: o programa percebe sem travar e encerra. Laço de comandos
curtos percebe a tecla quase na hora; um comando longo (um `PRINT`
com muitas contas) só percebe ao terminar. O `INKEY$` funciona antes
e depois do `CLEAR2` e do `COLUMN`, nos modos de texto inclusive, e
também com arquivos do pendrive abertos (`PR#3`/`PR#4`).

Os endereços de base da função seguem existindo, em modo BASIC
(em `FAST`/`RUN` refletem a última leitura, que pode estar até 7
comandos atrás; o `INKEY$` os atualiza ao ler fresco):

- `PEEK(285)` ≠ 0 se há tecla pressionada na última checagem;
- `PEEK(283)` (`KEY0`) é o código da última tecla detectada — é por
  ele que o joystick também entra.

Use os `PEEK` quando quiser o código numérico da tecla; para
comparar com letra, o `INKEY$` dispensa o `CHR$`.

^C e ^S continuam sendo do laço de comandos, não do programa: em
programa rodando, ^C quebra e ^S pausa na leitura entre comandos
(em `FAST`, com latência máxima de 8 comandos), e o `INKEY$` não
devolve `CHR$(3)` nem `CHR$(19)`; a tecla que retoma da pausa
também não é entregue ao programa. O espaço é devolvido normalmente
pelo `INKEY$` (`" "`) e não freia no ato de ser lido: em `FAST` não
tem efeito nenhum sobre a execução; em `SLOW`, a pausa breve do
espaço acontece na leitura entre comandos.

> **Atenção — hook JOB:** a solução antiga da comunidade (rotina do
> Ensjo instalada no hook `JOB` em `$0120`) é **incompatível** com esta
> ROM, porque ela espera o padrão antigo de chamada. Programa que a
> instala deve removê-la; o `INKEY$` da ROM (e `PEEK(285)`/`PEEK(283)`,
> sua base) faz o mesmo papel, sem ocupar hook nenhum.

### FAST e SLOW

`FAST` e `SLOW` escolhem o ritmo da leitura de teclado entre os
comandos de um programa em execução (`RUN`). O modo vale também no
meio do programa e pode ser trocado a qualquer momento. A flag do
modo é a de sempre: `PEEK(864)` devolve **0 em FAST** e **1 em
SLOW**; `POKE 864,1` entra em SLOW e `POKE 864,0` volta a FAST.
**CORRIGIDO:** na ROM original `SLOW` caía dentro do `SET` e dava
erro sem ligar nada; só `POKE 864,1` contornava.

**FAST (o modo ao ligar):**

- O teclado é lido **1 vez a cada 8 comandos** executados. É esse
  rareamento que deixa o programa rodar mais rápido: a varredura do
  teclado, com a espera de estabilização da tecla, só acontece
  nessa cadência.
- A **barra de espaço não tem efeito nenhum** sobre a execução,
  apertada ou segurada.
- `^C` (quebra) e `^S` (pausa) continuam valendo, com latência
  máxima de 8 comandos: a tecla é percebida na próxima leitura.
- `INKEY$` lê o teclado **na hora**, sem esperar a cadência dos 8
  comandos.

**SLOW:**

- O teclado é lido **a cada comando**, sem rareamento. É essa
  leitura contínua que constitui a pausa breve inerente do modo
  SLOW; **não há pausa automática adicional** entre comandos.
- Com a **barra de espaço apertada ou segurada**, cada leitura
  provoca a **pausa breve** clássica e a execução segue; soltando o
  espaço, o programa volta ao ritmo normal do SLOW.
- `^C` quebra e `^S` pausa na leitura seguinte, sem a latência do
  FAST.

Quem coloca a execução **em pausa é o `^S`**, em FAST e em SLOW: o
programa para até outra tecla ser apertada **e solta**, e então
continua de onde parou. Retomar com o espaço ou com o próprio `^S`
apenas retoma, sem pausa adicional; retomar com `^C` quebra o
programa.

O rareamento de 1 em 8 vale **só na checagem entre comandos do
interpretador BASIC em `RUN`**. Leem o teclado diretamente, sem
rareamento e nos dois modos: o modo direto, o editor, o `INPUT`, o
`LIST` (leitura a cada linha; em SLOW, espaço segurado provoca a
pausa breve a cada linha e em FAST não tem efeito), o `DEBUG`, as
rotinas em linguagem de máquina chamadas por `USR`/`CALL` e os
vetores de teclado. Em linguagem de máquina não há perda de
compatibilidade: cada chamada ao vetor lê o teclado na hora.

Efeitos visíveis da cadência em FAST: as rotinas ligadas à varredura
do teclado — `JOB`/`JOBM`, o cursor e o sorteio do `RANDOM` sem
argumento — acompanham a cadência da leitura (1 em 8 comandos em
FAST/`RUN`, contínua em SLOW e nas leituras sem rareamento). Em
FAST/`RUN`, `PEEK(283)` (código da tecla), `PEEK(285)` (tecla
apertada) e `PEEK(286)` (tecla já tratada) refletem a última
leitura, que pode estar até 7 comandos atrás; `PEEK` não força
leitura nova, e o `INKEY$` atualiza os três ao ler fresco. O bip de
tecla continua 1 vez por tecla nova, respeitando `BEEP`/`NOBEEP` e
`PEEK(244)`, inclusive quando a tecla é percebida pelo `INKEY$`.

Exemplo: `SLOW:PRINT PEEK(864):FAST:PRINT PEEK(864)` imprime
` 1` e depois ` 0`.

## Capítulo 9 — Sub-rotinas e funções definidas

### GOSUB e RETURN

```basic
10 FOR I=1 TO 3
20 INPUT "NUMERO";X
30 GOSUB 90
40 PRINT "Y=";Y
50 NEXT:END
90 Y=X^3+2*X^2-30*X+1
100 RETURN
```

`RETURN` sem `GOSUB` dá `?RETURN SEM GOSUB ERRO`; recursão profunda estoura com
`?SEM MEMORIA ERRO`, sem corromper. O `END` antes das sub-rotinas evita cair
nelas ao terminar o principal. `ON X GOSUB 70,80,90` escolhe a
sub-rotina pelo valor de `X`, com as mesmas regras do `ON GOTO`.

### DEF FN

`DEF FN` define função de um parâmetro float:

```basic
10 DEF FN Y(X)=X^2+3*X-7
20 PRINT FN Y(2)
```

Saída: ` 3 `. Outro clássico: arco-seno via
`DEF FN Y(X)=ATN(X/SQR(-X*X+1))`. `DEF FN` em modo direto dá
`?SO EM PROGRAMA ERRO`; parâmetro com sufixo inteiro não é aceito.

## Capítulo 10 — Funções numéricas

Ângulos em radianos. Precisão típica ~1e-6; para |x| grande,
`SIN`/`COS` perdem a fração na redução de faixa (`SIN(1E30)` = 0).

| Função | Resultado | Domínio / erro |
|---|---|---|
| `SIN(x)` `COS(x)` `TAN(x)` | seno, cosseno, tangente | `TAN` perto de π/2 pode dar `?DIVISAO POR ZERO ERRO` |
| `ATN(x)` | arco-tangente, em radianos | — |
| `ABS(x)` | valor absoluto | — |
| `INT(x)` | maior inteiro ≤ x (`INT(-2.5)` = -3) | — |
| `SGN(x)` | -1, 0 ou 1 conforme o sinal | — |
| `SQR(x)` | raiz quadrada (**não** é `SQRT`) | x < 0: `?PARAMETRO INVALIDO ERRO` |
| `LOG(x)` | logaritmo natural (base e) | x ≤ 0: `?PARAMETRO INVALIDO ERRO` |
| `EXP(x)` | e elevado a x | estouro: `?ESTOURO NUMERICO ERRO`; x muito negativo: 0 |
| `RND(x)` | aleatório em [0,1) | ver abaixo |

`LOG(10)` imprime ` 2.30259` — é logaritmo natural, apesar de o manual
original escrever “base 10 e”. **Divergência do manual original**
registrada: vale o comportamento da ROM.

`RND`: argumento positivo gera o próximo aleatório; negativo
ressemeia e repete sempre o mesmo valor para a mesma semente; `RND(0)`
repete o último gerado (ou `.811635` se nenhum foi gerado). Para dado
de 1 a 6: `INT(RND(1)*6)+1`.

Potência com base negativa só aceita expoente inteiro:
`(-2)^3` = -8, mas `(-2)^0.5` e `(-8)^(1/3)` dão `?PARAMETRO INVALIDO ERRO`;
`0^0` = 1 e `0^-1` dá `?DIVISAO POR ZERO ERRO`.

Funções aceitam argumento inteiro (`SIN(AB!)` promove para float) e o
resultado é sempre float — atribuir de volta a `AB%`/`AB!` trunca e
valida a faixa.

Exemplo, com todas elas:

```basic
10 PRINT SIN(0);COS(0);TAN(0);ATN(1)
20 PRINT ABS(-3);INT(-2.5);SGN(-9);SQR(9)
30 PRINT LOG(10);EXP(0);INT(RND(1)*6)+1
```


## Capítulo 11 — Som e música

Três canais independentes, 8 oitavas. Dois comandos:

```basic
TEMPO envelope,compasso,canal
SOUND nota,duracao,canal
```

- `TEMPO A,B,C`: `A` é a frequência do envelope, 0–255 (menor = ciclo
  mais curto); `B` é o compasso, 0–3 (0 rápido, 3 lento); `C` é o
  canal, 1–3. Use uma vez por canal, salvo para redefinir o compasso.
  `B` ou `C` fora da faixa dá `?PARAMETRO INVALIDO ERRO`.
- `SOUND X,Y,Z`: `X` é o código da nota (96 notas em 8 oitavas; nos
  exemplos do manual original, 80–91 sobem a escala e 87/96 fazem a
  sirene do Capítulo 3); `Y` é a duração, 0–255 (0 curta, 255 longa);
  `Z` é o canal, 1–3. Argumentos são bytes: fora de 0–255 ou canal
  fora de 1–3 dá `?PARAMETRO INVALIDO ERRO`.

> A tabela completa de códigos de nota do manual de 1985 é imagem na
> transcrição e não foi recuperada; os códigos acima são os dos
> exemplos conferidos. Experimente a escala com o programa abaixo e
> anote os códigos que usar.

```basic
10 TEMPO 100,2,1
20 FOR X=1 TO 7
30 READ A,B,C
40 SOUND A,B,C
50 FOR I=1 TO 250:NEXT
60 NEXT
70 RESTORE:GOTO 20
80 DATA 80,5,1,82,5,1,84,5,1,85,5,1
90 DATA 87,5,1,89,5,1,91,5,1
```

### BEEP / NOBEEP — NOVO

`NOBEEP` desliga o bip ao apertar tecla — no editor, no
`INPUT`, durante a execução do programa e no monitor `DEBUG` — e
`BEEP` religa. São comandos de uma palavra só, sem argumento
(tokens `$E1`/`$E2`). É só o bip de tecla: `PRINT CHR$(7)`, os bips
de fim de linha do editor e `SOUND`/`TEMPO` continuam como
sempre, a leitura do teclado não muda e o teclado PS/2 da PL48
continua sem bipar. Ao ligar o micro o bip nasce ligado, como no
original; reset quente, `CLEAR`/`NEW` e entrar e sair do `DEBUG`
preservam o estado escolhido. `BEEP` e `NOBEEP` são palavras
reservadas: não servem como nome de variável (`BEEP=5` e
`PRINT BEEP` dão `?SINTAXE ERRO`); para uma variável parecida, use
outro nome, como `BE`.

O estado pode ser consultado com `PEEK(244)`: **1 = ligado,
0 = desligado**. `POKE 244,0` e `POKE 244,1` equivalem a
`NOBEEP` e `BEEP`.

O `CHR$(7)` é independente do comando nos dois sentidos:
`NOBEEP` não o impede de bipar — `PRINT CHR$(7)` toca mesmo com
o bip de tecla desligado — e bipar pelo `CHR$(7)` não altera o
estado: depois dele, `PEEK(244)` continua valendo o que valia
antes, e o bip de tecla segue ligado ou desligado como estava.

```basic
10 NOBEEP
20 PRINT "BIP DE TECLA: ";PEEK(244)
30 PRINT CHR$(7);"CHR$(7) BIPOU; ESTADO: ";PEEK(244)
40 INPUT "SEU NOME";A$
50 BEEP
60 PRINT "OLA, ";A$;" - BIP DE TECLA: ";PEEK(244)
```

A linha 20 imprime `0` (desligado), a 30 bipa pelo `CHR$(7)` e
imprime `0` de novo — o estado não mudou — e a 60 imprime `1`
(ligado).

**CORRIGIDO:** `SOUND` esperava o canal liberar em laço sem saída; com
interrupções desligadas (depois de um `SAVE`/`LOAD` na ROM original, ou
`DI` de código de máquina) o canal nunca liberava e o BASIC congelava.
Agora, com interrupções desligadas e canal ocupado, a nota é
descartada; com interrupções ligadas, a espera tem teto de ~7,3 s.
Também foram corrigidos os efeitos colaterais sobre o chip de som:
bip, varredura de teclado e IRQ de música preservam registradores,
direção das portas e estado de interrupção do chamador — código de
máquina que usa o AY direto não é mais desfeito a cada tick (ressalva:
o registrador selecionado do AY continua sendo o 7 ao sair da IRQ,
porque o latch de seleção não pode ser lido no hardware; sequência AY
própria ainda pede `DI` para ser atômica).

## Capítulo 12 — Gráficos e cores

### Os cinco modos

| Comando | Modo do MC6847 | Resolução | Cores | Coordenadas |
|---|---|---|---|---|
| `TEXT` | texto | 32×16 caracteres | — | — |
| `GR` | CG3 | 128×64 | 4 | x 0–127, y 0–63 |
| `GR6` | CG6 | 128×192 | 4 | x 0–127, y 0–191 |
| `HGR` | RG6, CSS=1 | 256×192 | preto/branco | x 0–255, y 0–191 |
| `HGR2` | RG6, CSS=0 | 256×192 | preto/verde | x 0–255, y 0–191 |

`GR6` e `HGR2` são **NOVOS**. Entrar em modo gráfico limpa a tela (com
a cor 0, nos coloridos); `TEXT` volta ao texto. Origem (0,0) no canto
superior esquerdo, x para a direita, y para baixo. Não há janela de
texto reservada: `PRINT` em modo gráfico escreve códigos de texto na
VRAM gráfica. Não existe `SCRN` nesta ROM.

> **Divergência do manual original:** um trecho dele fala em tela de

Exemplo, passando pelos cinco modos:

```basic
10 GR:COLOR=3:PLOT 0,0 TO 127,63
20 FOR I=1 TO 300:NEXT
30 GR6:COLOR2=2:CIRCLE 64,96,40
40 FOR I=1 TO 300:NEXT
50 HGR:PLOT 0,0 TO 255,191
60 FOR I=1 TO 300:NEXT
70 HGR2:CIRCLE 128,96,40
80 FOR I=1 TO 300:NEXT
90 TEXT:PRINT "FIM"
```

> **Divergência do manual original:** um trecho dele fala em tela de
> texto de 32×24; o modo texto é 32×16 (24 linhas é a geometria do
> cartão de 80 colunas). O manual também dizia que o `GR` mostrava
> “oito quatro cores” — são 4, incluindo o fundo.

### COLOR=n e COLOR2=n: as duas paletas

A sintaxe é com sinal de igual — `COLOR 2` sem `=` é erro de sintaxe,
como sempre foi. `n` vai de 0 a 3; fora disso, `?PARAMETRO INVALIDO ERRO`. O bit CSS
da porta de vídeo escolhe a paleta da tela inteira:

| Índice | `COLOR=n` — paleta 1 (CSS=0) | `COLOR2=n` — paleta 2 (CSS=1) |
|---:|---|---|
| 0 | verde | buff (bege) |
| 1 | amarelo | ciano |
| 2 | azul | magenta |
| 3 | vermelho | laranja |

`COLOR=n` seleciona a cor de desenho `n` **e** força a paleta 1;
`COLOR2=n` (**NOVO**) seleciona a cor `n` **e** força a paleta 2. Vale
em `GR` e `GR6`. O que está guardado na VRAM é só o índice 0–3, então
trocar de paleta **não apaga nem redesenha nada**: todos os pixels
mudam de cor na hora. É animação/piscada de graça:

```basic
10 GR6
20 COLOR=3:PLOT 10,10 TO 117,10 TO 117,181 TO 10,181 TO 10,10
30 COLOR2=3
40 FOR I=1 TO 500:NEXT
50 COLOR=3
60 FOR I=1 TO 500:NEXT
70 GOTO 30
```

O retângulo pisca entre vermelho e laranja, e o fundo entre verde e
buff, sem redesenhar um pixel.

Em `HGR`/`HGR2`, `COLOR=n`/`COLOR2=n` guardam a cor e trocam só o bit
CSS, sem apagar a imagem: é o caminho para alternar
preto/branco ↔ preto/verde sem redesenhar. (Na ROM original, `COLOR=n`
em `HGR` era aceito e guardado, mas sem efeito visível.) Em `TEXT`,
guardam cor e paleta para o próximo modo gráfico, sem tocar na porta.

> **Atenção ao nome:** o `HGR` original já entrava com CSS=1
> (preto/branco, como o manual de 1985 descreve). Por isso o espelho
> novo é o contrário do que o nome sugere: **`HGR` = preto/branco**,
> **`HGR2` = preto/verde**.

### PLOT, UNPLOT, DRAW, UNDRAW, SET

```basic
PLOT x,y
PLOT x1,y1 TO x2,y2 TO x3,y3
PLOT TO x2,y2
```

- `PLOT x,y` acende um ponto com a cor atual; a forma com `TO` traça
  polilinha ligando os pontos; `PLOT TO x,y` continua do último ponto
  traçado (ou de (0,0), se nenhum).
- `UNPLOT` tem as mesmas formas e apaga (volta ao fundo).
- `DRAW dx,dy` traça linha **relativa** ao último ponto — `dx`/`dy`
  podem ser negativos; `UNDRAW` apaga do mesmo jeito.
- `SET x,y` redefine a origem gráfica para o ponto dado.
- Fora da faixa do modo, erro `?PARAMETRO INVALIDO ERRO`; em `TEXT`, `?TIPO INCOMPATIVEL ERRO`.
  Coordenada fracionária trunca.

**CORRIGIDO:** diagonal exata de 45° terminando em x=255 no `HGR`
travava a máquina em laço infinito (`PLOT 248,0 TO 255,7` só saía com
reset). Agora termina, nos dois sentidos.

```basic
10 GR6
20 COLOR=3:PLOT 0,0 TO 127,191
30 COLOR=1:PLOT 127,0 TO 0,191
40 COLOR=2:PLOT 0,96 TO 127,96
50 GOTO 50
```

### CIRCLE X,Y,R — NOVO

**NOVO.** Desenha círculo de centro (X,Y) e raio R, com a cor/paleta
atuais, em `GR`, `GR6`, `HGR` e `HGR2`:

```basic
10 GR6
20 COLOR=3:CIRCLE 64,96,60
30 COLOR=1:CIRCLE 64,96,40
40 COLOR2=2:CIRCLE 64,96,20
50 GOTO 50
```

- Sintaxe sem parênteses, com vírgulas: `CIRCLE 64,96,60` (centro e
  raio são expressões: `CIRCLE X,Y,R`). `CIRCLE` é palavra reservada
  (token `$E0`): não serve como nome de variável.
- `R` de 0 a 127; `R>127` ou `R<0` dá `?FUNCAO INVALIDA ERRO`. `R=0` plota só o
  centro.
- Ponto fora da tela é recortado, sem erro e sem corromper a VRAM:
  círculo maior que a tela ou centro perto da borda funciona.
- Em `TEXT`, dá `?TIPO INCOMPATIVEL ERRO`, igual ao `PLOT`.
- Argumentos podem ser `AB%`/`AB!`; raio gigante dá `?FUNCAO INVALIDA ERRO`.

O traço usa o algoritmo do ponto médio (Bresenham) por octante, com
plot interno direto na VRAM — simétrico, sem buracos e rápido
(cerca de 2,7× o plot genérico em R=10 e 3,8× em R=50).

### INVERSE, NORMAL, COLUMN

- `INVERSE` inverte o vídeo de texto (escuro sobre claro); `NORMAL`
  volta ao normal. Nos modos de texto (abaixo), o `INVERSE`
  do sistema é respeitado por `PRINT` e `INPUT` (e `CHR$(14)`/
  `CHR$(15)` dentro do `PRINT` ligam/desligam o mesmo `INVERSE`).
- `COLUMN 80` ativa o **texto mono 64×32**; `GR` ou `GR6` seguido de
  `COLUMN 32` ativa o **texto colorido de 32 colunas**. Parâmetro
  diferente de 32/80 dá `?PARAMETRO INVALIDO ERRO`. Com o cartão de 80 colunas
  presente, o modo 80 original mantém prioridade.

Exemplo:

```basic
10 INVERSE:PRINT "INVERTIDO"
20 NORMAL:PRINT "NORMAL"
30 COLUMN 80:PRINT "MONO 64x32"
40 COLUMN 32:PRINT "COLORIDO 32"
50 TEXT:PRINT "TEXTO NORMAL"
```

### Modos de texto: mono 64×32 e colorido 32 colunas — NOVO

Os dois modos moram na ROM (banco 2) e executam no lugar. A
ativação — por `COLUMN 80` ou por `GR`/`GR6` + `COLUMN 32` — é
imediata, retornando ao BASIC ou ao programa. Alternar entre os
modos não limpa variáveis.

- **`COLUMN 80`** — texto mono **64 colunas × 32 linhas** sobre o
  `HGR`, caracteres 4×6 com maiúsculas e minúsculas. `PRINT`,
  `INPUT`, `LIST` e a edição da linha de comando funcionam na grade,
  com cursor piscante, quebra automática e rolagem.
- **`GR`/`GR6` + `COLUMN 32`** — texto **colorido de 32 colunas**
  (32×10 em `GR`, 32×32 em `GR6`), cada bit do glifo com 2 bits:
  frente no índice `COLOR` corrente, fundo no índice 0; `INVERSE`
  troca frente e fundo. `COLOR=n`/`COLOR2=n` mudam a cor dos próximos
  caracteres e a paleta dos já desenhados.
- **`COLUMN 32` dentro do mono 64×32** — transição direta para o
  colorido em `GR6`, num comando só. Do colorido para o mono,
  `COLUMN 80` direto. Para sair de qualquer modo para o texto normal,
  `TEXT`.
- **`WIDTH n`** continua sendo só a largura da linha de saída, em
  qualquer modo: só define a largura da linha de saída.
- Controles no `PRINT` agem como terminal, sem imprimir glifo, e a
  sequência **`ESC = linha coluna`** posiciona o cursor, igual ao
  `PRINT` original, adaptada à grade. Escrever sobre uma célula apaga
  o desenho anterior sem tocar nos vizinhos.
- Escreve-se nos modos de texto com `PRINT`. O `USR` fica
  livre para a rotina do usuário (vetor `$0303`), antes, durante e
  depois dos modos de texto; sem rotina instalada, `USR("texto")`
  dá `?PARAMETRO INVALIDO ERRO`, como no original.
- RAM livre sem programa (`FRE(0)`), na PL48: 47.382 ao iniciar;
  47.370 após o `CLEAR2`, 47.382 após o `COLUMN 80` (ou o colorido),
  47.370 com os dois e 47.382 depois de operações de pendrive — o himem não
  cai, porque as rotinas moram na ROM (Capítulo 14).

```basic
10 COLUMN 80
20 PRINT "MONO 64x32"
30 COLUMN 32
40 COLOR=3:PRINT "COLORIDO 32x32"
50 COLUMN 80
60 PRINT "MONO DE NOVO"
70 TEXT
```

Nos modos gráficos (`GR`/`GR6`/`HGR`/`HGR2`), depois de ativar o
texto incorporado com `COLUMN` ou `GR6`, o `PRINT` escreve na grade
de texto legível sobre o desenho e o `HOME` limpa a grade
permanecendo em modo gráfico (Capítulo 6); a grade nasce na linha 0
na entrada em modo gráfico, e o `PRINT` vazio imprime a linha em
branco também na grade.

### INPUT$ e PUT$: ler e escrever a tela por bytes — NOVO

`INPUT$(X,Y,M,N)` (token `$ED`) lê uma área retangular da tela para
uma string e `PUT$(W$,X,Y,M,N)` (token `$EE`) escreve a string de
volta na tela. As coordenadas são **de byte**: coluna `X` de 0 a 31
e linha `Y` de 0 a 191, com largura `M` e altura `N` em bytes; a
área total tem teto de **255 bytes** — área maior dá
`?FUNCAO INVALIDA ERRO`, também no `PUT$`. O `PUT$` aceita expressão
string completa como primeiro argumento.

As duas funções só valem **depois de ativar o payload gráfico/texto
(tipo 2) pelo `COLUMN` ou pelo `GR6`**; antes da ativação dão
`?FUNCAO INVALIDA ERRO` (`GR`/`HGR`/`HGR2` não ativam). Nesta ROM o
texto é residente na flash: a ativação é só o `COLUMN` ou o `GR6`,
sem carga nenhuma. São instruções das ROMs A, B e C, com a mesma
sintaxe e semântica.

Exemplo — guardar um pedaço da tela e restaurá-lo:

```basic
10 GR6
20 PRINT "TEXTO NA GRADE"
30 A$=INPUT$(0,0,16,8)
40 HOME
50 PUT$(A$,0,0,16,8)
```

## Capítulo 13 — Strings e matrizes

### Funções de string

| Função | Resultado | Observações |
|---|---|---|
| `LEN(a$)` | comprimento | espaços contam |
| `ASC(a$)` | código do 1º caractere | `ASC("")` dá `?PARAMETRO INVALIDO ERRO` |
| `CHR$(n)` | caractere de código n | n fora de 0–255: `?PARAMETRO INVALIDO ERRO`; controles no Capítulo 7 |
| `LEFT$(a$,n)` | n primeiros caracteres | n ≥ `LEN` devolve tudo; n=0 devolve `""` |
| `RIGHT$(a$,n)` | n últimos caracteres | idem |
| `MID$(a$,i,n)` | n caracteres a partir da posição i (1-based) | passar do fim devolve o resto; i ≤ 0: `?PARAMETRO INVALIDO ERRO` |
| `STR$(x)` | número como string | exato para `AB!` |
| `VAL(a$)` | número lido do início da string | para no 1º caractere inválido; `VAL("")`=0, `VAL("12A")`=12, `VAL("ABC")`=0; exato para inteiro de 32 bits |
| `INKEY$` — **NOVO** | `""` sem tecla, ou a tecla em 1 caractere | sem parênteses e sem argumento; não bloqueia (Capítulo 8) |

Concatenação com `+`, até 255 caracteres; acima disso, `?STRING LONGA ERRO`.
Espaço de strings padrão: 512 bytes; programa que monta string longa
em laço pode precisar de `CLEAR 1000` (durante o `+`, a string velha e
a nova coexistem). A coleta de lixo é automática e não vaza em laço.

```basic
10 A$="BERNARDO"
20 PRINT MID$(A$,2,3);MID$(A$,4,5);LEN(A$)
30 PRINT VAL("23B7");VAL("-56ABC");VAL("ABC")
```

Saída: `ERNARDO 8` na primeira linha (sem espaços entre strings) e
` 23 -56 0` na segunda.

Exemplo com as demais:
`PRINT LEFT$("ABCDE",2);RIGHT$("ABCDE",2);ASC("A");CHR$(66);STR$(42)`
imprime `ABDE 65 B 42`.

### Matrizes (arrays)

`DIM` dimensiona; índice começa em 0; sem `DIM`, o uso cria array de
0 a 10 automaticamente. Multidimensional: `DIM A(2,2,3)` cria índices
0–2, 0–2 e 0–3. Elemento é `A(x,y)`, `A$(x)`, `A%(x)`, `B!(x)` conforme
o tipo. Erros: índice negativo `?PARAMETRO INVALIDO ERRO`, fora da faixa `?INDICE FORA DA FAIXA ERRO`,
redimensionar `?ARRAY REDIMENSIONADO ERRO`, memória esgotada `?SEM MEMORIA ERRO`.

```basic
10 DIM A(6)
20 FOR X=0 TO 6:READ A(X):PRINT A(X);:NEXT
30 DATA 1.5,3.7,8.9,0.4,7.6,2.8,9
```

## Capítulo 14 — Fita e pendrive: SAVE, LOAD, TLOAD, TSAVE, PR#, LIST com filtro, KILL/RENAME/COPY/MOVE e CLEAR2

Duas mídias convivem nesta ROM. A regra que separa as duas:

- **Nome entre aspas = pendrive** (nomes 8.3, por exemplo
  `"MEUPROG.BAS"`; minúsculas são normalizadas para maiúsculas, nome
  literal inválido dá `?SINTAXE ERRO`).
- **Expressão string = pendrive** também: `SAVE A$`,
  `SAVE "PROG"+".BAS"`, `LOAD N$`, `SAVE* AB,M$` — o nome é o
  valor da expressão (variável, concatenação, função string),
  em todos os contextos: programa, arquivo `PR#3`/`PR#4`,
  diretório (`SAVE D$` com `D$="/PASTA"`, `LOAD N$` com
  `N$=".."`) e matriz. Nome avaliado inválido, vazio ou longo
  demais **não para o BASIC**: `PEEK(240)` = 0 e código em
  `PEEK(241)` (6 arquivo, 8 diretório/caminho). Expressão que
  não é string (`SAVE 123`, `SAVE AB%`) dá `?TIPO INCOMPATIVEL ERRO`, sem
  operar. Detalhe na seção "Nome por expressão string".
- **Nome nu sem aspas = fita cassete**, exatamente como sempre
  foi (nome de até 5 caracteres): `SAVE AB` é fita, `SAVE A$`
  é pendrive.
- **`PR#3` e `PR#4` selecionam dois arquivos sequenciais do pendrive**,
  independentes: com um deles ativo, `SAVE "NOME"` abre o arquivo
  daquele `PR#` para saída e `PRINT`/`LIST` numérico gravam nele;
  `LOAD "NOME"` abre para leitura e `INPUT` lê dele. `EXIT` fecha
  **os dois** arquivos (qualquer que seja o canal ativo) e
  `EXIT 3`/`EXIT 4` fecha só o do slot indicado; `EXIT 0` fecha os
  dois e continua sem warm reset (Capítulo 15). Um arquivo pode
  estar lendo enquanto o outro grava — é o caminho da cópia.
- **Sem `PR#3`/`PR#4`/`PR#5`**, `SAVE "NOME.BAS"`/`LOAD "NOME.BAS"`
  gravam e leem o **programa BASIC** no pendrive, e `SAVE "/PASTA"`,
  `LOAD "/PASTA"` e `LOAD ".."` criam e selecionam subdiretórios.
- **`PR#5` seleciona a serial RS-232** como dispositivo de
  `PRINT`/`LIST` numérico (enviam) e de `INPUT` (lê campos, e
  `INPUT A$,n` lê bytes crus), com a mesma formatação e o mesmo
  parser dos arquivos — Capítulo 16. Com `PR#5` ativo,
  `SAVE`/`LOAD` de nome (programa, arquivo ou diretório, literal ou
  expressão) **não operam**: código 3 em `PEEK(241)`, sem parar o
  BASIC e sem tocar pendrive, arquivos abertos ou programa.

### Arquivos do pendrive e o driver

O driver de pendrive mora na ROM (banco 2) e está sempre disponível.

Exemplo: `LIST "":PRINT FRE(5);PEEK(241)` lista o diretório
atual e mostra a quantidade de entradas e o código (0 = sem erro). A raiz
e os subdiretórios do pendrive guardam só arquivos do usuário. Nenhuma operação de pendrive faz `CLEAR` de
variáveis nem baixa o himem: o estado do driver fica em área de
sistema, fora do espaço do programa.

### PR#: tela, impressora, os dois arquivos do pendrive, a serial e a comunicação PS/2

| Comando | Destino |
|---|---|
| `PR#0` | tela |
| `PR#1` | impressora |
| `PR#2` | tela + impressora |
| `PR#3` | arquivo do pendrive 1 |
| `PR#4` | arquivo do pendrive 2 |
| `PR#5` | serial RS-232 (Capítulo 16) |
| `PR#6` | comunicação PS/2, sem teclado detectado (Capítulo 16) |
| acima de 6 | `?PARAMETRO INVALIDO ERRO` |

Exemplo: `PR#2:PRINT "TELA E IMPRESSORA":PR#0` imprime nos dois
destinos e volta só para a tela; os arquivos do `PR#3`/`PR#4`, se
abertos, continuam abertos (detalhes e exemplo de arquivo logo
abaixo).

- `PR#3`, `PR#4` e `PR#5` **persistem entre comandos diretos e
  depois do prompt**, para o fluxo `PR#3` / `SAVE "NOME"` /
  `PRINT ...` / `EXIT` em comandos separados funcionar — e o mesmo
  vale para `PR#5` / `PRINT ...` / `INPUT ...` / `EXIT`.
  `PR#1`/`PR#2` voltam para a tela no prompt, como antes. Reset
  quente (warm) volta ao `PR#0` e fecha os dois arquivos.
- **`PR#0`/`PR#1`/`PR#2`/`PR#5` não fecham arquivo nenhum.** Trocar
  de dispositivo só muda para onde `PRINT`/`LIST` vão e de onde
  `INPUT` lê; os dois arquivos continuam abertos, cada um na sua
  posição. Voltar ao `PR#3` ou ao `PR#4` continua no arquivo dele;
  voltar ao `PR#5` continua na serial.
- `PR#3`/`PR#4` sozinho não abre arquivo: o nome vai no `SAVE`/`LOAD`.
  Abrir um arquivo novo num `PR#` fecha antes o que estava aberto
  **naquele** `PR#` (o outro não é tocado); se o novo falhar, aquele
  `PR#` fica sem arquivo.
- `EXIT` **fecha os dois arquivos**, `PR#3` e `PR#4`, qualquer que
  seja o canal ativo. Sob `PR#3`/`PR#4`/`PR#5`, volta ao `PR#0` e a
  execução continua na instrução seguinte, com programa e variáveis
  preservados (não é warm reset); sob `PR#0`/`PR#1`/`PR#2`, é o warm
  reset de sempre, preservando o programa. Para fechar sem sair do
  canal nem resetar, `EXIT 0` fecha os dois e continua em qualquer
  `PR#` (sob `PR#5` a serial continua ativa; sob `PR#3`/`PR#4` volta
  ao `PR#0`), e `EXIT 3`/`EXIT 4` fecha só o arquivo daquele slot,
  preservando o outro e o canal ativo se não era o fechado. A
  sintaxe completa, os erros e os exemplos estão no Capítulo 15.
- **Operação de pendrive não sequencial fecha os dois arquivos antes de
  executar**: programa (`SAVE`/`LOAD "NOME.BAS"` sem
  `PR#3`/`PR#4`/`PR#5`), matriz (`SAVE*`/`LOAD*` com aspas),
  `TSAVE`, `TLOAD` com aspas e criar/entrar em diretório — inclusive
  com `PR#5` ativo, que continua ativo depois delas. Não há
  suspensão/retomada: feche e reabra se precisar continuar. Se a
  operação seguinte falhar, os arquivos já ficaram fechados. O
  `DEBUG` também fecha os dois antes de entrar no monitor
  (Capítulo 18). **Exceções que preservam os abertos:** o `LIST`
  string (filtro ou nome exato), `FRE(1)`/`FRE(3)`/`FRE(4)`,
  `KILL`/`RENAME` e o `CLEAR2`/`COLUMN` não fecham arquivo nenhum —
  o driver fecha e reabre com seek por dentro, sem perturbar
  posição, diretório corrente nem `PR#` ativo.
- Retire o pendrive só com os dois arquivos fechados (`EXIT 0` e
  `IF FRE(2)=0 THEN PRINT "PODE RETIRAR O PENDRIVE"`) e, de
  preferência, com o micro desligado.

### Arquivo sequencial: escrita com PRINT e LIST

Com `PR#3` ou `PR#4`, `SAVE "NOME"` **cria/trunca** o arquivo daquele
`PR#` (um arquivo existente com esse nome é apagado) e o deixa aberto
para saída. `PRINT` grava com a formatação normal de tela (`;`, `,`,
`TAB`/`SPC`, números, quebra de linha e largura), byte a byte como
iria para a tela, e o `LIST` numérico também vai para o arquivo, como
iria para a impressora. Só a saída de `PRINT` e `LIST` numérico vai
ao arquivo: `OK`, erros, prompt e eco do editor continuam na tela.

```basic
10 PR#3
20 SAVE "DADOS.TXT"
30 R=PEEK(240):E=PEEK(241)
40 IF R=0 THEN PR#0:PRINT "ERRO pendrive";E:END
50 PRINT "MARIA";42,3.5
60 PRINT "JOSE";7,2.25
70 R=PEEK(240):E=PEEK(241)
80 EXIT
90 PR#0
100 IF R=0 THEN PRINT "ERRO pendrive";E
```

O resultado de cada operação fica em `PEEK(240)` (1 = sucesso,
0 = falha) e o código do erro em `PEEK(241)` — capture os dois
**antes** de fechar, porque o `EXIT` também atualiza esses endereços
ao fechar. Gravar a listagem do programa é o mesmo fluxo, em comandos
diretos:

```basic
PR#4
SAVE "LISTA.TXT"
LIST
EXIT
PR#0
```

`PRINT`/`LIST` numérico com `PR#3`/`PR#4` sem arquivo de saída aberto
naquele `PR#` (ou com arquivo de leitura aberto) **não para o
BASIC**: nada é gravado, `PEEK(240)` fica 0 e `PEEK(241)` fica 3.
`SAVE`/`LOAD` consomem o resto da linha: em programa, use linhas
separadas, não `SAVE "X":PRINT ...` na mesma linha.

### Arquivo sequencial: leitura com INPUT (campos)

Com `PR#3` ou `PR#4`, `LOAD "NOME"` abre um arquivo existente para
leitura naquele `PR#` e o deixa aberto; `INPUT` passa a ler campos do
arquivo, numéricos e string, inclusive `AB%`/`AB!` após o `CLEAR2`.
Funciona também em modo direto (o `INPUT` de teclado continua
restrito a programa, `?SO EM PROGRAMA ERRO` direto). Sem `PR#3`/`PR#4`/`PR#5`,
`INPUT` é o de teclado, original. Com `PR#5`, os mesmos campos são
lidos da serial (Capítulo 16).

```basic
10 PR#3
20 LOAD "DADOS.TXT"
30 R=PEEK(240):E=PEEK(241)
40 IF R=0 THEN PR#0:PRINT "ERRO pendrive";E:END
50 FOR I=1 TO 2
60 INPUT N$,A,B
70 R=PEEK(240):E=PEEK(241)
80 IF R=0 THEN EXIT:PR#0:PRINT "FIM OU ERRO";E:END
90 PR#0:PRINT N$;A;B:PR#3
100 NEXT
110 EXIT
120 PR#0
```

Separadores de campo: vírgula, CR e LF; linhas vazias são ignoradas.
Campo vazio entre vírgulas vale `0` (numérico) ou `""` (string).
String entre aspas pode conter vírgula; espaços iniciais do campo são
ignorados e espaços finais de string sem aspas são preservados. O
prompt de `INPUT "texto";A` vai para a tela, sem acrescentar `?`.

Leitura que falha **não para o BASIC**: sem arquivo de leitura naquele
`PR#`, cada variável recebe `0`/`""` com código 3; fim de arquivo
antes de um campo, campo numérico inválido, string sem fechar aspas,
lixo após a aspa de fechamento ou campo maior que **79 caracteres**
dão `0`/`""` na variável e código 4. Teste `PEEK(240)`/`PEEK(241)`
depois de cada `INPUT`, como no exemplo.

### INPUT A$,n: leitura com quantidade (bytes crus)

**NOVO.** Com `PR#3`/`PR#4` e arquivo de leitura aberto — ou com
`PR#5`, da serial —, a forma com quantidade lê bytes crus, sem
interpretar campo nenhum:

```basic
INPUT A$,10
INPUT A$,(N*2)
```

- `INPUT A$,n`: `n` é um número ou expressão após a vírgula e lê `n`
  bytes da fonte do `PR#` ativo (arquivo ou serial) para `A$` — binário
  inclusive, com byte zero dentro (`LEN(A$)` conta todos). Para
  expressão com variável, use parênteses: `INPUT A$,(N*2)`. Sem
  parênteses, `INPUT A$,B` continua sendo **duas variáveis** (campo
  string e campo numérico), como sempre.
- Fim de arquivo (ou timeout de 10 s por byte na serial) antes de
  completar `n`: a string fica com o que veio,
  `PEEK(240)`/`PEEK(242)` dizem quantos bytes foram lidos e
  `PEEK(241)` fica 4. A execução não para.
- `n=0`: string vazia, sucesso (código 0 — é o código que separa
  "leu zero porque pediu zero" de "leu zero porque acabou").
- `n>255`: lê 255 bytes (o máximo de uma string) e o resto fica no
  arquivo, para o próximo `INPUT`.
- `n<0`: código 6 em `PEEK(241)`, string vazia, sem parar e sem
  consumir byte nenhum.
- Sem arquivo de leitura no `PR#3`/`PR#4` ativo (ou com arquivo de
  saída aberto): string vazia e código 3, sem parar. No `PR#5` não
  há abertura: lê da serial direto.

Exemplo — ler um cabeçalho de 4 bytes e conferir a quantidade:

```basic
10 PR#3
20 LOAD "BLOCO.BIN"
30 IF PEEK(240)=0 THEN PR#0:PRINT "ERRO";PEEK(241):END
40 INPUT A$,4
50 Q=PEEK(242):E=PEEK(241)
60 PR#0:PRINT "LERAM";Q;"BYTES, CODIGO";E
70 PR#3:EXIT
80 PR#0
```

E a cópia entre os dois arquivos, um lendo e outro gravando ao mesmo
tempo — o controlador mantém um arquivo aberto por vez, mas o driver
reabre e faz seek a cada troca de `PR#`, transparente para o
programa:

```basic
10 PR#3
20 LOAD "ORIGEM.TXT"
30 IF PEEK(240)=0 THEN PR#0:PRINT "ERRO";PEEK(241):END
40 PR#4
50 SAVE "COPIA.TXT"
60 IF PEEK(240)=0 THEN PR#0:PRINT "ERRO";PEEK(241):END
70 PR#3
80 INPUT N$,A,B
90 IF PEEK(240)=0 THEN 130
100 PR#4:PRINT N$;A;B
110 GOTO 70
120 REM fim: EXIT 0 fecha os dois de uma vez
130 EXIT 0
140 PRINT FRE(2)
150 PR#0:PRINT "COPIA PRONTA"
```

Não abra o mesmo nome para leitura num `PR#` e para escrita no outro
ao mesmo tempo: o `SAVE` trunca o arquivo e a leitura perde o chão.

### Programa BASIC no pendrive (sem PR#3/PR#4/PR#5)

```basic
PR#0
SAVE "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
LOAD "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
```

Sem `PR#3`/`PR#4`/`PR#5`, as aspas mandam o programa para o pendrive,
no diretório atual, fechando antes os dois arquivos sequenciais.
Com `PR#5` ativo, `SAVE`/`LOAD` de nome não operam (código 3,
Capítulo 16). O
`LOAD` abre e valida o arquivo **antes** de apagar o programa atual:
se falhar (por exemplo, arquivo inexistente, `PEEK(240)` = 0 e
`PEEK(241)` = 2), programa e variáveis são preservados e a execução
continua. Sem aspas, `SAVE nome`/`LOAD nome` continuam sendo fita
(abaixo).

### Nome por expressão string

Em vez do nome entre aspas, `SAVE`/`LOAD` (e `SAVE*`/`LOAD*`
depois da vírgula) aceitam qualquer **expressão string**:

```basic
10 A$="MEUPROG.BAS"
20 SAVE A$
30 LOAD "MEU"+"PROG.BAS"
40 SAVE CHR$(80)+"2.BAS"
50 SAVE LEFT$(A$,4)+".BAS"
```

Vale em todos os contextos do nome entre aspas: programa sem
`PR#3`/`PR#4`, abertura de arquivo com `PR#3`/`PR#4`
(`PR#3` + `SAVE F$` abre para `PRINT`, `LOAD F$` abre para
`INPUT`), diretório (`D$="/PASTA"`: `SAVE D$` cria, `LOAD D$`
entra; `N$=".."`: `LOAD N$` sobe ao pai) e matriz
(`SAVE* AB,M$`, `LOAD* AB,"MAT"+".BIN"`). O nome avaliado
segue as mesmas regras 8.3 do literal (minúsculas sobem;
`_`, `-` e `$` valem no nome).

Diferenças para o literal:

- Nome avaliado **inválido, vazio ou longo demais não para o
  BASIC**: `PEEK(240)` = 0, `PEEK(241)` = 6 (arquivo) ou 8
  (diretório/caminho, inclusive `SAVE` de `".."` por
  expressão e caminho com mais de um nível), e a execução
  continua na linha seguinte. É o mesmo tratamento dos demais
  erros de pendrive. (O nome literal inválido continua `?SINTAXE ERRO
  ERRO`, porque é sintaxe.)
- Expressão que **não é string** dá `?TIPO INCOMPATIVEL ERRO` e nada é
  operado: `SAVE 123`, `SAVE AB%`, `SAVE LEN(A$)`,
  `SAVE A$+1`. Nome nu continua fita: `SAVE AB` grava na
  fita, `SAVE A$` grava no pendrive.
- `SAVE`/`LOAD` **encerram a linha**, como sempre: lixo ou
  `:` depois da expressão dá `?SINTAXE ERRO` sem operar — em
  programa, ponha o comando em linha própria e o resto na
  linha seguinte.

### Matrizes: SAVE* e LOAD* com aspas ou expressão

```basic
LIST ""
10 DIM AB(30)
20 FOR I=0 TO 30:AB(I)=I*I:NEXT
RUN
SAVE* AB,"MATRIZ.BIN"
LOAD* AB,"MATRIZ.BIN"
```

`SAVE* AB,"ARQ.BIN"` grava os dados da matriz `AB` no pendrive e
`LOAD* AB,"ARQ.BIN"` carrega numa matriz já dimensionada; o nome
também pode ser expressão string (`SAVE* AB,M$`). Com aspas ou expressão,
são operações de pendrive não sequenciais: fecham os dois arquivos abertos
antes, qualquer que seja o `PR#`. Sem aspas, `SAVE* AB`/`LOAD* AB`
são fita, como no BASIC original.

### Binário: TLOAD e TSAVE

```basic
TLOAD "JOGO.BIN"
TSAVE "BLOCO.BIN",8192,256
TSAVE "BLOCO.BIN",A+16,N*16
```

- `TLOAD "NOME"` carrega um bloco binário do pendrive: exige cabeçalho
  de bloco com início `$0100`, valida o tamanho, não sobrescreve o
  driver e executa em `$0200`, no modo de jogo — o jogo assume a
  máquina e não retorna ao BASIC. Fecha os dois arquivos sequenciais
  antes. Arquivo inexistente não para o BASIC: `PEEK(240)` = 0,
  `PEEK(241)` = 2. Sem aspas, `TLOAD` é fita.
- `TSAVE "NOME",endereço,tamanho` é **novo** (token `$E7`): grava um
  bloco binário no pendrive, fechando os dois arquivos sequenciais
  antes. O nome é **literal 8.3 entre aspas** — não aceita expressão
  string (`TSAVE A$,8192,16` dá `?SINTAXE ERRO`); endereço e tamanho são
  **expressões numéricas**. Grava cabeçalho início/fim + dados,
  compatível com o `TLOAD` se o endereço for `$0100`. Tamanho zero,
  ou bloco terminando acima de `$BFFF`, dá `?PARAMETRO INVALIDO ERRO`. `TSAVE`
  encerra a linha: deve ser o último comando dela, e `:` após os
  argumentos dá `?SINTAXE ERRO`. Resultado em
  `PEEK(240)`/`PEEK(241)`.

Exemplo completo, gravando 256 bytes gerados em memória:

```basic
10 A=8192:N=256
20 FOR I=0 TO N-1:POKE A+I,I:NEXT
30 TSAVE "BLOCO.BIN",A,N
40 PRINT PEEK(240);PEEK(241)
```

### Diretório, LIST com filtro e consulta de nome exato

```basic
LIST ""
LIST "*"
LIST "*.BAS"
LIST "PROG?.TXT"
LIST "ARQ.TXT"
```

`LIST ""`, `LIST "*"` e `LIST "*.*"` listam **tudo** do diretório
corrente, distinguindo subdiretórios com `<DIR>` e sem listar
`.`/`..`. Com filtro, `*` casa qualquer sequência (inclusive vazia)
e `?` exatamente um caractere, por componente 8.3 e sem distinção
de caixa: `LIST "*.BAS"` lista só os `.BAS`, `LIST "PROG?.TXT"`
casa `PROG1.TXT` e `PROGA.TXT`, `LIST "JOGO*"` casa o nome que
começa com `JOGO` com qualquer extensão. Padrão sem ponto casa nome
com qualquer extensão; `"PROG."` casa só o arquivo sem extensão;
`".BAS"` é inválido. O argumento pode ser literal ou expressão
string (`LIST A$`). A listagem com filtro vai para a tela — com
`PR#1`, só para a impressora; com `PR#2`, para os dois; com
`PR#3`/`PR#4`/`PR#5`, para a tela — e a execução **continua** após
`:` (`LIST "*.BAS":PRINT FRE(5)` funciona). Tamanho de arquivo
acima de 64 KiB imprime em decimal exato de 32 bits.

Nome exato sem curinga é **consulta silenciosa**: `LIST "ARQ.TXT"`
não imprime nada em tela, impressora, arquivo ou serial, sob
qualquer `PR#` ativo — serve para saber se o arquivo existe e o
tamanho dele, pelos contadores abaixo. Sem extensão é o arquivo
sem extensão: `LIST "PROG"` não casa `PROG.BAS`, e `LIST "PROG."`
idem. Não há função `EXISTS` separada: a consulta é o próprio
`LIST` de nome exato.

Arquivos abertos, diretório corrente e `PR#` ativo são
**preservados** em qualquer `LIST` string. Padrão inválido como
literal dá `?SINTAXE ERRO`; como expressão, registra o código em
`PEEK(241)` sem parar o BASIC.

**Contadores compartilhados.** Ao fim de qualquer `LIST` string:

| Endereço | Conteúdo |
|---|---|
| `PEEK(240)` | entradas que casaram, saturando em 255 (diretório conta na quantidade e soma 0 no tamanho); nome exato: 1 se existe, 0 se não. É o contador único de arquivos: o `LIST` grava, `FRE(1)` reconta e regrava, `FRE(5)` só lê |
| `PEEK(241)` | código: 0 ok (mesmo sem nenhum casamento no filtro), 2 nome exato não encontrado, 1 sem pendrive |
| `PEEK(242)`/`PEEK(243)` | contador de bytes de 32 bits, 16 bits baixos |
| `PEEK(469)`/`PEEK(470)` | contador de bytes, 16 bits altos |

O contador de bytes é um só, compartilhado entre `LIST` e
`FRE(3)`: o `LIST` com filtro grava a soma dos tamanhos que
casaram, o nome exato grava o tamanho do arquivo (0 se não existe
ou é diretório), `FRE(3)` grava os bytes livres do pendrive e
`COPY`/`MOVE` gravam o tamanho copiado/movido — ler os `PEEK`s
mostra o último valor gravado. A leitura completa é
`PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))`.

Exemplo executado, na sequência — exibir e contar, consultar em
silêncio, recontar o diretório:

```basic
LIST "*.BAS" : REM exibe e conta
PRINT FRE(5)
LIST "ARQ.TXT" : REM silencio: so os contadores
PRINT FRE(5)
PRINT FRE(1)
PRINT FRE(5)
```

O primeiro `FRE(5)` é quantos `.BAS` casaram; depois da consulta
silenciosa, é 1 ou 0 conforme `ARQ.TXT` exista; `FRE(1)` reconta
os arquivos do diretório corrente e o último `FRE(5)` repete esse
total (saturado em 255, como o contador).

Sem `PR#3`/`PR#4`/`PR#5`, `SAVE`/`LOAD` com barra criam e
selecionam subdiretórios, um nível por vez (com `PR#5`, não operam:
código 3):

```basic
PR#0
SAVE "/JOGOS"
LOAD "/JOGOS"
LIST ""
SAVE "MEUPROG.BAS"
LOAD ".."
LIST ""
```

- `SAVE "/NOME"` **cria** o subdiretório `NOME` no diretório atual,
  sem entrar nele. Se já existir arquivo ou diretório com o nome:
  código 5, sem parar. `SAVE ".."` dá `?SINTAXE ERRO`.
- `LOAD "/NOME"` **entra** no subdiretório `NOME` do atual (não abre
  arquivo). Inexistente: código 2 e o atual não muda. Se `NOME` é
  arquivo: código 8 e o atual não muda.
- `LOAD ".."` **sobe** ao diretório pai. Na raiz: código 8, sem
  parar, atual inalterado.
- Um nível por vez: caminho com mais de um nível, como
  `LOAD "/JOGOS/ARQ.TXT"`, dá `?SINTAXE ERRO`. Nome de diretório é 8.3 e o
  caminho atual tem no máximo 34 caracteres; entrar além disso dá
  código 8.
- No exemplo, o `SAVE "MEUPROG.BAS"` grava **dentro de JOGOS**, porque
  as operações comuns (programa, sequencial, matriz, `TSAVE`/`TLOAD`,
  `LIST`) usam o diretório atual. Criar/entrar em diretório fecha os
  dois arquivos sequenciais antes.

### KILL, RENAME, COPY e MOVE — NOVO

Quatro comandos de arquivo com token próprio (`$E9` `KILL`, `$EA`
`RENAME`, `$EB` `COPY`, `$EC` `MOVE`), palavras reservadas. São
instruções das ROMs A, B e C: sem o hardware de armazenamento, são
reconhecidas e falham pela limitação de hardware. Para formatar o
pendrive há o comando `FORMAT` (seção seguinte).

```basic
KILL "ARQ.TXT"
KILL "/JOGOS"
RENAME "VELHO.TXT","NOVO.TXT"
COPY "ORIGEM.TXT","COPIA.TXT"
COPY "ARQ.TXT","/JOGOS/ARQ.TXT"
MOVE "ARQ.TXT","/JOGOS/ARQ.TXT"
MOVE "/JOGOS/ARQ.TXT","ARQ.TXT"
```

- Nome literal entre aspas ou expressão string, como em
  `SAVE`/`LOAD`, e `:` encadeia. Nome sem barra é do diretório
  corrente; `/NOME` é entrada na raiz; `/DIR/NOME` é do
  subdiretório `DIR` da raiz — um nível, sem multinível. Nome 8.3
  (1–8 caracteres, ponto opcional, extensão 1–3; letras, dígitos,
  `_`, `-`, `$`; minúsculas sobem), **sem curinga**.
- `KILL "ARQ.TXT"` apaga arquivo do diretório corrente;
  `KILL "/JOGOS"` apaga o diretório vazio `JOGOS` da raiz e
  `KILL "SUB"` o subdiretório vazio do corrente. Diretório não
  vazio é recusado (código 8).
- `RENAME "VELHO.TXT","NOVO.TXT"` renomeia no mesmo diretório
  (`RENAME "/DIR/A.TXT","/DIR/B.TXT"` com o mesmo `/DIR/` nos dois
  lados); entre diretórios diferentes dá código 8 — use `MOVE`.
- `COPY` copia e `MOVE` move, inclusive entre o diretório corrente
  e um subdiretório, nos dois sentidos. `MOVE` no mesmo diretório é
  renomear (arquivo ou diretório); entre diretórios é copiar e
  apagar a origem.
- **Destino existente nunca é sobrescrito** em
  `COPY`/`MOVE`/`RENAME`: código 5 e nada é feito (origem igual ao
  destino também é 5). Para substituir, apague antes com `KILL`.
- `KILL`/`RENAME` recusam arquivo aberto num slot e o próprio
  diretório corrente (código 6). `COPY`/`MOVE` exigem os dois slots
  fechados (`FRE(2)=0`); com slot aberto, código 6 sem tocar em
  nada — eles usam os dois slots por dentro e os devolvem fechados.
- Diretório corrente, `PR#` ativo e arquivos abertos são
  preservados ao fim, inclusive em erro. Falha no meio de
  `COPY`/`MOVE` apaga o destino parcial quando possível (código 7)
  e a origem do `MOVE` só é apagada após a cópia completa.
- Erro **não para o BASIC**: `PEEK(240)` = 1 sucesso / 0 erro e o
  código em `PEEK(241)` — 0 ok, 1 sem pendrive, 2 não encontrado,
  5 destino já existe, 6 inválido/em uso, 7 genérico, 8
  diretório/caminho. Literal inválido dá `?SINTAXE ERRO`; expressão
  inválida registra o código sem parar; tipo errado dá `?TIPO INCOMPATIVEL ERRO`.
  `COPY`/`MOVE` gravam o tamanho copiado/movido no contador de
  bytes compartilhado; `KILL`/`RENAME` não mexem nele.

Exemplo — copiar para o subdiretório conferindo o resultado, sem
sobrescrever o que já estiver lá:

```basic
10 EXIT 0
20 COPY "ARQ.TXT","/JOGOS/ARQ.TXT"
30 IF PEEK(241)=5 THEN PRINT "JA EXISTE NO DESTINO":END
40 IF PEEK(240)=0 THEN PRINT "ERRO ";PEEK(241):END
50 PRINT "COPIADO"
```

### FORMAT: formatar o pendrive — NOVO

`FORMAT` (token `$EF`) formata o pendrive de verdade, por setor
bruto, em FAT12/16/32 conforme o tamanho do meio, até 32 GiB:

```basic
FORMAT
FORMAT "ROTULO"
FORMAT A$
```

- O rótulo é opcional, de até 11 caracteres; sem rótulo (ou `""`),
  o volume se chama `MC1000`. Rótulo literal inválido ou longo dá
  `?SINTAXE ERRO`; em expressão, registra o código 6 sem parar;
  argumento numérico dá `?TIPO INCOMPATIVEL ERRO`.
- Antes de apagar, o comando pede confirmação `S/N`: cancelar não
  apaga nada e registra o código 6 em `PEEK(241)`. Sem pendrive,
  código 1, sem pedir confirmação. Com arquivo aberto
  (`PR#3`/`PR#4`), código 6, também sem prompt — feche antes com
  `EXIT 0`.
- O tipo de FAT sai do tamanho: de 8 MiB a cerca de 16 MiB, FAT12;
  acima disso até 2 GiB, FAT16; acima de 2 GiB até 32 GiB, FAT32
  com a capacidade inteira; acima de 32 GiB, partição FAT32
  limitada a 32 GiB menos 1 MiB, e o resto fica sem uso.
- Formatar apaga **todos** os arquivos do pendrive. O resultado
  segue o padrão dos comandos de arquivo: `PEEK(240)` = 1 sucesso /
  0 erro e o código em `PEEK(241)`, sem parar o BASIC.

É instrução das ROMs A, B e C; sem o hardware de armazenamento, é
reconhecida e falha pela limitação de hardware. O programa Format
Pendrive também prepara o meio, fora do BASIC.

### Resultado, erro e quantidade: PEEK(240) a PEEK(243) e PEEK(469)/PEEK(470)

**Erro de pendrive — e erro/timeout da serial no `PR#5` — não para o
BASIC.** Sem pendrive, arquivo não encontrado, disco cheio, timeout
de envio ou de leitura serial etc. apenas atualizam os endereços
abaixo e a execução continua na instrução seguinte (o resto da
linha após o comando que falhou é pulado até `:` ou fim, ciente de
aspas):

| Endereço | Uso |
|---|---|
| `PEEK(240)` (`$00F0`) | resultado/quantidade e **contador único de arquivos**: `1` em sucesso de operação de arquivo, `0` em falha/não encontrado; no `LIST` string, as entradas que casaram (saturando em 255) e, no nome exato, 1/0 de existência; `FRE(1)` grava a contagem do diretório corrente e `FRE(5)` lê este contador; no `INPUT A$,n`, a quantidade de bytes lida; no `INPUT` de campos, `1` em sucesso e `0` em fim de arquivo/erro/sem arquivo |
| `PEEK(241)` (`$00F1`) | código do erro (tabela abaixo), que resolve a ambiguidade do zero em `PEEK(240)` |
| `PEEK(242)` (`$00F2`) / `PEEK(243)` (`$00F3`) | **contador de bytes de 32 bits compartilhado**, 16 bits baixos: bytes lidos na última leitura; no `LIST` string, soma dos tamanhos que casaram ou tamanho do nome exato; em `FRE(3)`, bytes livres do pendrive; em `COPY`/`MOVE`, tamanho copiado/movido |
| `PEEK(469)` (`$01D5`) / `PEEK(470)` (`$01D6`) | contador de bytes, 16 bits altos — total = `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))` |

| Código | Significado |
|---|---|
| 0 | sem erro |
| 1 | sem pendrive/chip/driver |
| 2 | não encontrado |
| 3 | sem arquivo aberto ou modo errado (inclusive `EXIT 3`/`EXIT 4` em slot vazio); `SAVE`/`LOAD` de nome com `PR#5` ativo, que não operam |
| 4 | fim de arquivo, timeout de leitura serial no `INPUT` do `PR#5` (10 s por byte) ou campo de `INPUT` inválido/longo |
| 5 | já existe (inclusive destino de `COPY`/`MOVE`/`RENAME`, que nunca é sobrescrito) |
| 6 | arquivo inválido/tamanho/cabeçalho; nome avaliado por expressão inválido/vazio/longo; quantidade negativa no `INPUT A$,n`; arquivo aberto/em uso em `KILL`/`RENAME`, slot aberto em `COPY`/`MOVE`, padrão inválido em expressão no `LIST` string |
| 7 | erro genérico de leitura/escrita/timeout/fechamento; timeout de envio serial no `PRINT`/`LIST` do `PR#5` (~1 s por byte, byte descartado) |
| 8 | diretório inválido, sem pai, não é diretório, caminho longo demais, nome de diretório/caminho avaliado por expressão inválido, diretório não vazio no `KILL`, `RENAME` entre diretórios, limites do `FRE(4)` |

Cada operação de pendrive atualiza os endereços, inclusive o `EXIT` ao fechar
(erro ao fechar: `PEEK(240)` = 0, `PEEK(241)` = 7, sem parar, e o
segundo arquivo ainda é tentado quando os dois fecham) — capture o
resultado antes de fechar se ele importar, como nos exemplos
acima. Outras operações de pendrive sobrescrevem `PEEK(240)` com 1/0, por
isso o `FRE(5)` só é significativo logo após um `LIST` string ou
um `FRE(1)`. Erros de sintaxe (`?SINTAXE ERRO`) e de
parâmetro (`?PARAMETRO INVALIDO ERRO`) continuam parando, como no
BASIC original — nesta ROM, com o nome por extenso (Apêndice A).

Exemplo, capturando o resultado de uma vez depois de uma leitura:

```basic
10 PR#3
20 LOAD "BLOCO.BIN"
30 INPUT A$,4
40 R=PEEK(240):E=PEEK(241):Q=PEEK(242)+256*PEEK(243)
50 EXIT
60 PR#0:PRINT "RESULTADO";R;"CODIGO";E;"BYTES";Q
```

E a flag do bip, vizinha deles: `NOBEEP:PRINT PEEK(244)` imprime
` 0`; `BEEP:PRINT PEEK(244)` imprime ` 1`.

### CLEAR2 e COLUMN: direto da ROM

**NOVO.** O código dos inteiros exatos e o dos modos de texto moram
na ROM (bancos 3 e 2) e executam no lugar: `CLEAR2` e `COLUMN`
ativam de imediato. Não são operações de pendrive e **não fecham**
os arquivos sequenciais: dá para gravar em arquivo dentro do modo
de texto, por exemplo.

Sintaxe do `CLEAR2` — os argumentos são os do `CLEAR`:

```basic
CLEAR2
CLEAR2 100
CLEAR2 100,12288
```

- Sem argumentos, o espaço de strings atual é preservado (padrão de
  boot: 512). O himem fica no topo da RAM; himem menor definido pelo
  usuário é respeitado.
- Como o `CLEAR`, o `CLEAR2` **limpa variáveis, strings, `DATA` e
  `CONT`** e descarta quadros de `FOR`/`GOSUB` abertos; o programa
  é preservado. Vale direto ou dentro de programa: ativa os
  inteiros e continua na instrução seguinte, inclusive após `:`:

```basic
CLEAR2
10 FOR I%=1 TO 3:PRINT I%;:NEXT
20 AB!=2000000000:PRINT AB!+1
RUN
```

Saída: ` 1  2  3  2000000001`. Antes de ativar, `AB%`/`AB!` dão
`?SINTAXE ERRO`. Segunda chamada só faz a limpeza normal do `CLEAR`.
Memória sem programa (`FRE(0)`): 47.382 no boot; 47.370 após o
`CLEAR2`; 47.382 após o `COLUMN 80`; 47.370 com os dois; 47.382
depois de operações de pendrive.

### Fita cassete (sem aspas), como sempre

```basic
SAVE nome
LOAD nome
SAVE* AB
LOAD* AB
TLOAD
```

O nome de fita é alfanumérico de até 5 caracteres e é a chave de
busca: o `LOAD` pula blocos com nome diferente e carrega o que casa
(nome truncado/comparado em 5 caracteres dos dois lados). No `SAVE`,
aperte RECORD+PLAY antes do RETURN e espere o `OK`; no `LOAD`,
rebobine, aperte PLAY e dê o comando. Durante a carga as listras de
modo de vídeo são intencionais. `SAVE* AB` grava só os dados da
matriz dimensionada `AB` (repare no espaço depois do `*`); `LOAD* AB`
carrega de volta numa matriz já dimensionada com as mesmas dimensões;
matriz de strings é rejeitada. `TLOAD` sem aspas carrega código de
máquina da fita e o executa a partir de `$0200`, no modo de jogo
(flag de modo 262 = 0; Capítulo 15) — é o caminho dos jogos em
assembly. Para sair de um jogo, SHIFT+RESET (warm) volta ao BASIC
preservando o programa que estava na memória.

O que foi corrigido no cassete:

- **Validação:** cabeçalho com fim ≤ início, destino abaixo de
  `$0100` ou fim acima de `$C000` (com volta de 16 bits) é rejeitado
  sem escrever nada. Expansão até `$BFFF` continua liberada.
- **Timeout:** sem fita, fita parada ou pulso fora de faixa, a
  leitura desiste em ~3,9 s por fase e volta com mensagem.
- **Paridade:** erro de paridade mostra a mensagem de rebobinar e
  tenta de novo, também no BASIC.
- **Interrupções:** `SAVE`/`LOAD` retornam com interrupções
  restauradas; o jogo do `TLOAD` entra com interrupções ligadas.

Continua valendo o desenho original: só paridade por byte.

## Capítulo 15 — Sistema: memória, PEEK/POKE, portas, modo de jogo

### Mapa de memória (resumo)

| Faixa | Uso |
|---|---|
| `$0000`–`$00FF` | vetores e área de trabalho (com inteiros ativos, vetores em `$0070`–`$00CB`; resultado do armazenamento em `$00F0`–`$00F3`, ou seja, `PEEK(240)` a `PEEK(243)`) |
| `$0100`–`$01FF` | variáveis de sistema (Apêndice E); pilha cresce sobre a área livre |
| `$0200` em diante | buffer de linha, programa BASIC, variáveis, arrays, strings |
| `$0280`–`$02FF` | buffers de trabalho do driver de pendrive (nome, caminho atual, campo de `INPUT`) |
| `$8000`–`$97FF` | VRAM (6 KiB), quando a porta de vídeo seleciona vídeo |
| `$A000`–`$BFFF` | RAM de expansão livre para programa/variáveis (himem no topo) |
| `$C000`–`$FFFF` | Janela da ROM paginada da flash SST39SF040 de 512 KiB (32 bancos de 16 KiB, latch de 5 bits na porta `$0A`, reset no banco 0): banco 0 principal com `DEBUG`, banco 1 E/S Centronics/RS-232/PS/2 + tokens novos + bootstrap do armazenamento, banco 2 driver de pendrive + texto `COLUMN`/`INPUT$`/`PUT$`, banco 3 inteiros `CLEAR2`, bancos 4–31 reserva segura; bloco comum `$FF9F`–`$FFFF` idêntico nos bancos |

Com a PL48 são 48 KiB de RAM e o banner mostra `47386 BYTES`. O mapa
detalhado do manual original é imagem na transcrição; o resumo acima
é o que o programador BASIC precisa, e os endereços úteis estão no
Apêndice E. Um jogo carregado por `TLOAD` assume a máquina e pode
sobrescrever os buffers do driver e as variáveis de sistema; retorno
ao BASIC após jogo não é garantido.

Exemplo: `PRINT FRE(0)` mostra a memória livre (47.382 sem
programa, no boot).

### Payloads numerados e a flag PEEK(256)

Os recursos incorporados se organizam em três tipos de payload
numerados, iguais nas ROMs A, B e C: **tipo 1** = inteiros
(ativador `CLEAR2`), **tipo 2** = gráficos/texto (ativadores
`COLUMN` e `GR6`) e **tipo 3** = extensão de arquivos/pendrive. O
byte de flag em `PEEK(256)` guarda 2 bits por tipo, indicando o que
está alocado/ativo; instrução dependente sem ativar o seu tipo
retorna erro (por exemplo, `INPUT$`/`PUT$` antes de `COLUMN`/`GR6`
dão `?FUNCAO INVALIDA ERRO`). Nesta ROM tudo já está nas páginas da
flash: `PEEK(256)` vale **57** e nenhum comando pede carga de
payload — `CLEAR2` e `COLUMN` ativam de imediato, e o tipo 3 está
sempre disponível, sem ativação nem verificação nos comandos de
arquivo. O flag interno do tipo 2 ativado por `COLUMN`/`GR6` também
se lê em `PEEK(257)` (0/1).

### FRE, PEEK, POKE

O `FRE` é função sempre com parênteses e argumento — `FRE 0` e
`FRE()` dão `?SINTAXE ERRO` — e o argumento pode ser expressão
(`FRE(N)`, `FRE(2+3)`; com `CLEAR2`, também `FRE(AB%)`/`FRE(AB!)`).
Só os valores numéricos exatos 1 a 5 são especiais (grupo de
armazenamento das ROMs A, B e C; sem o hardware, falham pela
limitação de hardware);
qualquer outro número (`FRE(0)`, `FRE(6)`, `FRE(-1)`, `FRE(1.5)`)
devolve a memória livre, como sempre:

| Chamada | Devolve |
|---|---|
| `PRINT FRE(0)` | memória livre para programa e variáveis (sem programa: 47.382 no boot; 47.370 com `CLEAR2` ativo; 47.382 com `COLUMN`/pendrive) |
| `FRE("")` | espaço de strings livre |
| `FRE(1)` | arquivos no diretório corrente do pendrive, sem recursão; grava a contagem no contador `PEEK(240)`, saturando em 255 (o valor devolvido é exato mesmo acima de 255) |
| `FRE(2)` | arquivos abertos nos slots `PR#3`/`PR#4`: 0, 1 ou 2. Não acessa o pendrive |
| `FRE(3)` | bytes livres no pendrive; grava o valor exato no contador de bytes de 32 bits compartilhado (Capítulo 14) |
| `FRE(4)` | arquivos em todo o pendrive, recursivo, incluindo subdiretórios |
| `FRE(5)` | arquivos encontrados pela última consulta do `LIST` string; só lê o contador `PEEK(240)`, sem acessar o pendrive. Depois de um `FRE(1)`, é o total do diretório corrente (saturado em 255) |

```basic
IF FRE(2)=0 THEN PRINT "PODE RETIRAR O PENDRIVE"
PRINT "LIVRE NO PENDRIVE: ";FRE(3);" BYTES"
PRINT "ARQUIVOS AQUI: ";FRE(1);" NO PENDRIVE TODO: ";FRE(4)
```

Sem pendrive, `FRE(1)`/`FRE(3)`/`FRE(4)` devolvem **-1**, com o
código em `PEEK(241)`, sem parar o BASIC; `FRE(2)` e `FRE(5)` não
acessam o pendrive e funcionam sem ele. `FRE(1)`/`FRE(3)`/`FRE(4)`
preservam arquivos abertos (conteúdo e posição), diretório
corrente, `PR#` ativo e variáveis. O `FRE(3)` é float: acima de
16.777.216 bytes livres ele arredonda — o valor exato fica no
contador de bytes de 32 bits. Limites do `FRE(4)`: caminho de até
255 caracteres e até 255 subdiretórios por diretório; acima disso,
-1 com código 8. Na ROM original só valem `FRE(0)` e `FRE("")` como formas
especiais; nas ROMs A e C as instruções são as mesmas desta ROM,
com a limitação do hardware de cada uma.

- `PEEK(endereco)` lê um byte (endereço trunca em 16 bits:
  `PEEK(65536)` lê o endereço 0). `PEEK(240)`/`PEEK(241)` são o
  resultado/contador de arquivos e o código de erro da última
  operação de pendrive, e `PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)` o
  contador de bytes de 32 bits (Capítulo 14).
- `POKE endereco,valor` escreve um byte (`POKE -1,65` escreve em
  `$FFFF`, sem erro). `POKE` em ROM não faz nada; `POKE` em variável
  de sistema faz o que a variável manda — com o risco
  correspondente. `POKE` nos endereços 240–243, nos buffers
  `$0280`–`$02FF` ou no estado do driver pode corromper a operação de pendrive
  em andamento.

Exemplos clássicos: `POKE 304,201` deixa o cursor estável,

Exemplo:

```basic
10 POKE 8192,65
20 PRINT PEEK(8192);CHR$(PEEK(8192));FRE(0);FRE("")
```

Exemplos clássicos: `POKE 304,201` deixa o cursor estável,
`POKE 304,195` volta o cursor piscante. `PRINT PEEK(864)` mostra a
flag `FAST`/`SLOW`; `PEEK(283)`/`PEEK(285)` são a tecla (Capítulo 8).


### Portas: OUT, INP, WAIT

- `OUT porta,valor` escreve na porta de E/S; `INP(porta)` lê a porta;
  `WAIT porta,mascara[,xor[,tempo]]` espera a condição
  `((byte XOR xor) AND mascara) <> 0` — sem `tempo`, espera para
  sempre, como no original; com `tempo` (segundos), desiste no
  timeout e o resultado fica em `PEEK(62)`: 0 = condição atendida,
  1 = timeout.
- A porta é uma expressão, **truncada para zero**: `INP(12.9)` lê a
  porta 12, `INP(-1.9)` é a serial e `INP(-0.9)` é a porta 0.
  Portas 0–255 são idênticas às do original e da ROM A. **NOVO, só
  na B/PL48:** a porta **-1** é a RS-232 da placa e a **-2** é o
  teclado PS/2, nos três comandos: `INP(-1)` lê a serial,
  `OUT -1,valor` envia e `WAIT -1,1,0,2` espera haver byte sem
  consumir — e o mesmo vale para `-2` com o PS/2. Qualquer outra porta negativa dá
  `?PARAMETRO INVALIDO ERRO`. Na ROM A e na original, porta negativa dá `?PARAMETRO INVALIDO ERRO` e
  o `WAIT` não tem timeout. O Capítulo 16 é o guia completo, com
  exemplos de serial, terminal, PS/2, LEDs, leitor de código de
  barras e `WAIT` na Centronics.

Portas que importam: vídeo `$80` (128) — é ela que
`GR`/`GR6`/`HGR`/`HGR2`/`COLOR` programam, incluindo o bit CSS das
paletas; som AY nas portas `$20`/`$40`/`$60`; impressora `$04`/`$05`;
cartão de 80 colunas `$10`–`$12`; o controlador do pendrive CH376S nas portas
**`$08` (dados) / `$09` (comando/status)**; a PL48 nas portas
`$0B` (PS/2), `$0C`/`$0D` (Centronics) e `$0E`/`$0F` (UART); e o
**banco da flash na porta `$0A` (10)** — latch de 5 bits: `OUT 10,n`,
com `n` de 0 a 31, seleciona o banco `n` na janela `$C000`–`$FFFF`
(bits D7–D5 ignorados; `OUT 10,0` é o banco principal; o reset
seleciona o banco 0; a porta não se lê). Quem fala com `$08`/`$09`/`$0A` é o driver/gate da
ROM; `OUT`/`INP` direto nessas portas no meio de uma operação
dessincroniza o pendrive, e escrever em `$0A` fora do gate troca a ROM
debaixo do programa — prefira os comandos do Capítulo 14. Para a
serial e o PS/2, prefira as portas -1/-2 às portas cruas
`$0B`/`$0E`/`$0F`. Mexer direto na porta de vídeo sem atualizar a
sombra que o BASIC mantém dessincroniza os comandos gráficos —
prefira os comandos.

Exemplo: `OUT 9,6:OUT 8,87:PRINT INP(8)` imprime ` 168` (teste de
presença do CH376S); `PRINT INP(12)` lê o status da Centronics
(88 = pronta) e `WAIT 12,64,0,2:PRINT PEEK(62)` espera esse bit por
no máximo 2 segundos (0 = pronta, 1 = timeout).

### Modo de jogo e a flag 262

O byte em 262 (`$0106`) é a flag de modo: **255 = modo BASIC**,
**0 = modo de jogo** (gravado pelo `TLOAD` antes de saltar para o
jogo em `$0200`), 1 = transitório de carregamento. No modo de jogo a
varredura guarda até 4 teclas simultâneas em `KEY0`–`KEY3` (283–286)
sem a tradução de ENTER/espaço/DEL do BASIC, e a tecla não bipa.

**Atenção:** `POKE 262,0` no BASIC **não** resolve tecla segurada
(isso já foi corrigido de verdade, Capítulo 8) — só desliga o bip e
quebra editor/`INPUT`, porque muda a decodificação do teclado. Não
use como atalho. E note o conflito de endereços: em modo BASIC,
285/286 são a flag de tecla pressionada e o código tratado do
conserto; em modo de jogo, são `KEY2`/`KEY3`. Cada modo usa os seus.

Joystick é tecla: o joystick 1 equivale às teclas I/Q/Y/1/9

Exemplo em BASIC, lendo a tecla sem travar (Capítulo 8):

```basic
10 IF PEEK(285) THEN PRINT CHR$(PEEK(283));
20 GOTO 10
```

Joystick é tecla: o joystick 1 equivale às teclas I/Q/Y/1/9
(cima/baixo/esquerda/direita/botão) e o 2, a H/P/X/0/@. Em BASIC, ler
joystick é ler tecla com `PEEK(283)`/`PEEK(285)`; em código de
máquina, a rotina `JSTICK` da ROM foi corrigida (**CORRIGIDO**: um
rótulo trocado desviava para o meio da varredura de teclado).
Residente, gate de troca e bootstrap reutilizam áreas mortas
comprovadas da ROM: programa em linguagem de máquina deve chamar
pelos pontos documentados (tabela de saltos `$C000`), não por
endereços internos de código morto. As colisões de bit S/C e L/;/M do mapa de dois
jogadores são sinônimos intencionais e foram mantidas.

### EXIT [N] — NOVO (parâmetro)

O `EXIT` fecha arquivo do pendrive e, conforme a forma e o canal,
continua ou faz warm reset. O parâmetro opcional `N` é expressão
numérica **sem parênteses**, com truncamento como nos demais
parâmetros inteiros (`EXIT 3.9` fecha o do `PR#3`; `C=3:EXIT C`
também serve; com `CLEAR2`, `EXIT AB%`/`AB!` idem), e `:` encadeia
(`EXIT 3:PRINT ...`). É instrução das ROMs A, B e C; na ROM
original, `EXIT N` dá erro de sintaxe.

| Forma | Fecha | Canal ativo resultante | Fluxo |
|---|---|---|---|
| `EXIT` sob `PR#3`/`PR#4`/`PR#5` | os dois (`PR#3` e `PR#4`) | volta ao `PR#0` (inclusive sob `PR#5`: a serial desliga) | continua na instrução seguinte, programa e variáveis preservados |
| `EXIT` sob `PR#0`/`PR#1`/`PR#2` | os dois | `PR#0` | warm reset completo: restaura IRQ/hooks/modo BASIC/vídeo texto 32 colunas/`PR#0`/`FAST`, silencia o som, limpa variáveis, **preserva o programa** e os inteiros do `CLEAR2` |
| `EXIT 0` (qualquer `PR#`) | os dois | sob `PR#3`/`PR#4` volta ao `PR#0`; sob `PR#0`/`PR#1`/`PR#2`/`PR#5` preserva (sob `PR#5` a serial continua ativa) | continua, sem warm reset |
| `EXIT 3` | só o do `PR#3` | volta ao `PR#0` só se o ativo era o `PR#3`; nos demais preserva | continua, sem warm reset |
| `EXIT 4` | só o do `PR#4` | volta ao `PR#0` só se o ativo era o `PR#4`; nos demais preserva | continua, sem warm reset |

A diferença entre `EXIT` e `EXIT 0` sob `PR#5` é deliberada: sem
parâmetro, volta ao `PR#0`; com `0` explícito, o canal é
preservado. **CORRIGIDO:** na ROM original, `EXIT`/warm não
restaurava estado (IRQ de jogo continuava viva dentro do BASIC) e
apagava o programa. Contraste: `CLEAR` limpa variáveis preservando
o programa sem tocar em arquivo nem canal; `NEW` apaga programa e
variáveis sem fechar arquivo nem desativar `CLEAR2`/`COLUMN`/pendrive;
`EXIT` é quem fecha arquivo e, na forma sem parâmetro sob
`PR#0`/`PR#1`/`PR#2`, restaura o estado preservando o programa.

Erros: valor fora de 0/3/4 (`EXIT 1`, `EXIT 5`, negativo) dá
`?PARAMETRO INVALIDO ERRO`; argumento string dá `?TIPO INCOMPATIVEL ERRO`; `EXIT(N)` com
parênteses e lixo após o parâmetro dão `?SINTAXE ERRO` — nos três casos
nada fecha e o canal não muda. Fechar slot vazio com
`EXIT 3`/`EXIT 4` não para: `PEEK(240)` = 0 e código 3 em
`PEEK(241)`. `EXIT`/`EXIT 0` sem nenhum arquivo aberto é sucesso
(`PEEK(240)` = 1, `PEEK(241)` = 0). Erro de fechamento registra
código 7 sem parar, tentando o segundo arquivo quando os dois
fecham.

Exemplos validados — fechar só a saída, mantendo o resto:

```basic
10 PR#3
20 SAVE "RELAT.TXT"
30 PRINT "RELATORIO"
40 EXIT 3
50 PRINT "FECHOU SO O RELAT.TXT, CODIGO ";PEEK(241)
```

Cópia com os dois slots e `EXIT 0` ao fim, conferindo o `FRE(2)`:

```basic
10 PR#3
20 LOAD "ORIGEM.TXT"
30 PR#4
40 SAVE "COPIA.TXT"
50 PR#3
60 INPUT A$,80
70 IF PEEK(240)=0 THEN 100
80 PR#4:PRINT A$;
90 GOTO 50
100 EXIT 0
110 PRINT "ABERTOS AGORA: ";FRE(2)
```

Retirada do pendrive e canal em variável:

```basic
EXIT 0
IF FRE(2)=0 THEN PRINT "PODE RETIRAR O PENDRIVE"
C=3:EXIT C
```

Fechar um sem interromper o outro — sob `PR#4` lendo, `EXIT 3`
fecha só a saída e a leitura continua no `PR#4`. E os erros:
`EXIT 1` e `EXIT 5` dão `?PARAMETRO INVALIDO ERRO`, `EXIT(3)` dá `?SINTAXE ERRO`, e
`EXIT 3` com o slot vazio deixa código 3 em `PEEK(241)` sem parar.


## Capítulo 16 — RS-232 e teclado PS/2: PR#5, INP/OUT -1/-2 e WAIT com timeout

A placa PL48 tem uma porta serial RS-232 (UART 16C550, conector DB9)
e uma entrada de teclado PS/2. **NOVO nesta ROM:** as duas são
acessadas direto do BASIC, sem mailbox, reusando os comandos de
porta de sempre com duas portas negativas:

| Porta | `INP` | `OUT` | `WAIT` |
|---|---|---|---|
| 0–255 | porta de E/S, como no original | idem | idem |
| **-1** | byte da RS-232, sem bloquear | envia byte pela RS-232 | espera haver byte, sem consumir |
| **-2** | tecla da fila PS/2, sem bloquear | comando ao teclado PS/2 | espera haver tecla, sem consumir |

A porta é uma **expressão truncada para zero**, nos três comandos:
`INP(12.9)` lê a porta 12, `INP(-1.9)` é a serial, `INP(-0.9)` é a
porta 0 (não é serial!) e `P=-2:PRINT INP(P)` lê o PS/2. Porta
0–255 se comporta de forma idêntica à ROM original e à ROM A.
Qualquer outra porta negativa (`INP(-3)`, `OUT -3,65`,
`WAIT -3,1`) dá `?PARAMETRO INVALIDO ERRO`. **As portas -1/-2 são o grupo de E/S da PL48**: nas ROMs A e C as
instruções são reconhecidas e falham pela limitação de hardware
(na C, o grupo PL48 responde `?RECURSO INDISPONIVEL ERRO`); na ROM
original, porta negativa dá erro de parâmetro e o `WAIT` só tem as
formas sem tempo.
A mailbox da placa (Apêndice F) continua existindo como **acesso
avançado** — baud, status, layout, editor PS/2 e demais funções —,
mas enviar e receber, no dia a dia, é por `INP`/`OUT` -1/-2.

### RS-232: enviar com OUT -1,valor

`OUT -1,valor` envia um byte: o valor é truncado para zero e vale
`valor AND 255` — `OUT -1,65` envia `A`, `OUT -1,300` envia 44,
`OUT -1,-1` envia 255 e `OUT -1,65.9` envia 65. Se a serial nunca
foi inicializada, o primeiro `OUT -1`/`INP(-1)` a inicializa em
**9600 8N1**;
se o baud já foi configurado pela mailbox, ele é preservado (o
acesso não volta para 9600). Timeout de envio **não para o BASIC**:
o comando retorna e `PEEK(724)` vale **1** (0 quando o byte saiu).

```basic
10 A$="OLA"+CHR$(13)+CHR$(10)
20 FOR I=1 TO LEN(A$)
30 OUT -1,ASC(MID$(A$,I,1))
40 IF PEEK(724)<>0 THEN PRINT "TIMEOUT NO ENVIO":END
50 NEXT
60 PRINT "ENVIADO"
```

Para outro baud (300 a 115200, ou divisor arbitrário), configure
antes pela mailbox (funções 4 e 20, Apêndice F); depois disso,
`OUT -1`/`INP(-1)` usam o baud configurado.

### RS-232: receber com INP(-1), sem bloquear

`INP(-1)` devolve o próximo byte recebido (0–255), **consumindo-o**,
ou **-1 se não há dado** — nunca espera. Como byte válido vai de 0
a 255, o -1 distingue "nada chegou" de qualquer dado, inclusive do
byte 255. Erro de linha (paridade, framing, overrun) devolve o byte
mesmo assim, com `PEEK(724)` valendo **2**: confira logo depois da
leitura se quiser sinalizar o erro, sem perder o byte.

Polling, fazendo outra coisa enquanto espera (aqui, contando
voltas):

```basic
10 FOR I=1 TO 1000
20 B=INP(-1)
30 IF B>=0 THEN 60
40 NEXT
50 PRINT "NADA CHEGOU":END
60 PRINT "BYTE: ";B;" ";CHR$(B)
70 IF PEEK(724)=2 THEN PRINT "COM ERRO DE LINHA"
```

### WAIT com timeout — e esperar a serial sem consumir

O `WAIT` ganhou um quarto argumento opcional, o **tempo** em
segundos:

```basic
WAIT porta,mascara
WAIT porta,mascara,xor
WAIT porta,mascara,xor,tempo
```

Sem tempo, é idêntico ao original: espera até
`((byte XOR xor) AND mascara) <> 0`, para sempre se a condição
nunca vier (`xor` omitido vale 0). Com tempo, espera no máximo
aquele tanto e **sempre retorna**: o resultado fica em `PEEK(62)`,
gravado em toda saída do `WAIT` — **0 = a condição foi atendida,
1 = saiu por timeout**. Leia `PEEK(62)` logo depois do `WAIT`; o
boot frio o zera, mas reset quente e `DEBUG` preservam o valor
anterior. (`PEEK(63)` é área de trabalho do `WAIT`: não use.)

Regras do tempo:

- é uma expressão float em **segundos**, com resolução de **0,01 s
  truncada**: `0.5` é meio segundo, `1.239` espera 1,23 s;
- máximo **655,35 s**; tempo negativo ou maior que o máximo dá
  `?PARAMETRO INVALIDO ERRO`; tempo em string dá `?TIPO INCOMPATIVEL ERRO`;
- **tempo zero testa a condição uma única vez**, sem esperar:
  `PEEK(62)` diz se ela já valia;
- o tempo exige o `xor` explícito: para esperar presença, escreva
  `WAIT -1,1,0,2` (xor 0), não `WAIT -1,1,2` — esta última forma é
  o `WAIT` antigo com xor 2, sem timeout nenhum;
- lixo depois do tempo (`WAIT 12,64,0,1,2`) dá `?SINTAXE ERRO`.

No `WAIT`, as portas -1/-2 seguem a mesma regra do `INP`/`OUT`,
mas **sem consumir**: o byte testado é um pseudo-byte de
disponibilidade — **`$FF` se há dado/tecla esperando, `$00` se não
há** — e máscara e xor se aplicam a ele como sempre. Como todos os
bits do pseudo-byte são iguais, qualquer máscara diferente de zero
serve para testar presença; a forma canônica é máscara 1, xor 0.
Esperar um byte serial por até 2 segundos e lê-lo:

```basic
10 WAIT -1,1,0,2
20 IF PEEK(62)=1 THEN PRINT "SEM RESPOSTA":END
30 B=INP(-1)
40 PRINT "RECEBIDO: ";B;" ";CHR$(B)
50 IF PEEK(724)=2 THEN PRINT "COM ERRO DE LINHA"
```

O `WAIT` não consumiu nada: o byte que ele viu é o que o
`INP(-1)` lê na linha 30. A forma invertida, xor 1, espera a
**ausência** — retorna na hora se não há dado, e só sai por timeout
se o dado continuar lá (o `WAIT` não drena a fila):

```basic
WAIT -1,1,1,0.1:PRINT PEEK(62)
WAIT -2,1,1,0.1:PRINT PEEK(62)
```

`0` = ausência confirmada; `1` = havia byte/tecla durante todo o
tempo. Máscara 0 nunca atende à condição (`(byte XOR xor) AND 0`
é sempre 0): com tempo, vira uma pausa cronometrada —
`WAIT -1,0,0,0.5` pausa meio segundo e sai com `PEEK(62)` = 1;
sem tempo, `WAIT porta,0` trava para sempre, como sempre travou.

Ler uma linha da serial até o RETURN, com timeout por caractere:

```basic
10 A$=""
20 WAIT -1,1,0,5
30 IF PEEK(62)=1 THEN PRINT "TIMEOUT":END
40 B=INP(-1)
50 IF B=13 THEN PRINT "LINHA: ";A$:END
60 IF B>=32 THEN A$=A$+CHR$(B)
70 GOTO 20
```

### Terminal simples

Juntando os dois sentidos: o que chega pela serial vai para a tela,
a tecla do micro vai para a serial, e `Q` encerra. A leitura local
usa o `INKEY$` (Capítulo 8):

```basic
10 B=INP(-1)
20 IF B>=0 THEN PRINT CHR$(B);
30 A$=INKEY$:IF A$="" THEN 10
40 IF A$="Q" THEN END
50 OUT -1,ASC(A$)
60 IF PEEK(724)<>0 THEN PRINT "[TIMEOUT TX]"
70 IF INKEY$<>"" THEN 70
80 GOTO 10
```

A linha 70 espera soltar a tecla para não repetir o envio. Se o
outro lado não devolve eco, acrescente `PRINT CHR$(K);` antes do
`OUT -1,K` para ver o que digitou. RETURN envia o código 13; se o
equipamento remoto espera CR+LF, envie também o 10 em seguida.

### PR#5: PRINT, INPUT e LIST pela serial

**NOVO.** Além de `INP(-1)`/`OUT -1,valor` byte a byte, a serial é
um dispositivo `PR#`, como a tela (`PR#0`), a impressora
(`PR#1`/`PR#2`) e os arquivos do pendrive (`PR#3`/`PR#4`): com
`PR#5` ativo, `PRINT` e `LIST` numérico **enviam** pela RS-232 e
`INPUT` **lê** dela, com a mesma formatação e o mesmo parser de
campos dos arquivos sequenciais (Capítulo 14). Não há abertura nem
fechamento de arquivo: ativar o `PR#5` já deixa a serial pronta —
na primeira ativação ela é inicializada em **9600 8N1**; se o baud
já foi configurado pela mailbox (Apêndice F), ele é **preservado**,
na ativação e no uso. Valor acima de 6 dá `?PARAMETRO INVALIDO ERRO`; o `PR#6` é a
comunicação PS/2 sem teclado detectado (seção PS/2 em dois modos,
adiante) e `PR#0` a `PR#4` funcionam como sempre.

`PR#5` **persiste entre comandos diretos e depois do prompt**, como
`PR#3`/`PR#4`; `PR#1`/`PR#2` voltam à tela no prompt. Reset quente
(warm) volta ao `PR#0` (e fecha os dois arquivos do pendrive, como
sempre). Trocar de `PR#` **não fecha arquivo nenhum**: dá para
alternar `PR#3` (arquivo), `PR#5` (serial) e `PR#0` (tela) no meio
do fluxo, e cada destino continua de onde estava. Só a saída de
`PRINT` e `LIST` numérico vai para a serial: `OK`, erros, prompt e
eco do editor continuam na tela.

Enviar texto e a listagem do programa (o outro lado recebe os
mesmos bytes que iriam para a tela/arquivo, inclusive zonas de
vírgula, `TAB`/`SPC` e o CRLF de fim de linha):

```basic
10 PR#5
20 PRINT "OLA ";6*7
30 PRINT 1,2;TAB(10);"B";SPC(3);"C"
40 EXIT
50 PR#0:PRINT "ENVIADO"
```

```basic
PR#5
LIST
EXIT
PR#0
```

Ler campos da serial é o `INPUT` dos arquivos: separadores vírgula,
CR e LF, linhas vazias ignoradas, campo vazio entre vírgulas vale
`0`/`""`, string entre aspas pode conter vírgula, e funciona também
em modo direto. O prompt de `INPUT "texto";A` vai para a **tela**,
sem acrescentar `?` — nada é enviado de volta pela serial e **não
há eco** do que chega (se o terminal remoto precisa de eco, ligue o
eco local dele). Cada byte espera **até 10 segundos**: se nada
chegar nesse tempo, vale como fim de arquivo — a variável recebe
`0`/`""`, `PEEK(240)` fica 0 e `PEEK(241)` fica **4**, e o BASIC
continua (o mesmo código de campo inválido ou maior que 79
caracteres). Erro de linha (paridade, framing, overrun) entrega o
byte mesmo assim, com `PEEK(724)` valendo 2 logo depois da leitura.

```basic
10 PR#5
20 INPUT "NOME E IDADE:";N$,A
30 R=PEEK(240):E=PEEK(241)
40 EXIT
50 PR#0
60 IF R=0 THEN PRINT "SEM RESPOSTA OU ERRO";E:END
70 PRINT N$;A
```

`INPUT A$,n` lê `n` bytes crus da serial para `A$`, binário
inclusive, como no arquivo: `n` é número ou expressão (com
variável, use parênteses: `INPUT A$,(N*2)`; sem parênteses,
`INPUT A$,B` continua sendo duas variáveis). Se o timeout de 10 s
por byte vencer antes de completar `n`, a string fica com o que
veio, `PEEK(242)` diz quantos bytes foram lidos e `PEEK(241)` fica
4; `n=0` é string vazia com sucesso, `n>255` lê 255 e o resto fica
para o próximo `INPUT`, `n<0` é código 6 sem consumir byte.

```basic
10 PR#5
20 INPUT A$,4
30 Q=PEEK(242):E=PEEK(241)
40 EXIT
50 PR#0:PRINT "LERAM";Q;"BYTES, CODIGO";E
```

Regras do `PR#5` com os demais comandos:

- **`EXIT` com `PR#5`** fecha **os dois arquivos** do pendrive, volta
  ao `PR#0` e a execução continua na instrução seguinte, sem warm
  reset. Para fechar os dois mantendo a serial ativa, use
  `EXIT 0`; para sair da serial sem fechar arquivo nenhum, troque
  de canal com `PR#0` (Capítulo 15).
- **`SAVE`/`LOAD` de nome com `PR#5` não operam** — programa,
  arquivo ou diretório, nome literal ou expressão string
  (`SAVE "X.BAS"`, `LOAD ".."`, `SAVE A$`): `PEEK(240)` = 0,
  `PEEK(241)` = **3**, o BASIC continua e nada é tocado (pendrive,
  arquivos abertos e programa ficam como estão; a sintaxe continua
  validada, nome literal inválido dá `?SINTAXE ERRO`). Para gravar ou
  carregar, volte ao `PR#0` (programa/diretório) ou ao
  `PR#3`/`PR#4` (arquivo). Nome nu sem aspas continua sendo fita,
  como sempre.
- **As demais operações de pendrive não mudam** com `PR#5` ativo, que
  continua ativo depois delas: o `LIST` string com filtro lista o
  diretório na tela preservando os abertos (o nome exato é
  silencioso também na serial), `FRE(1)`/`FRE(3)`/`FRE(4)` e
  `KILL`/`RENAME` preservam os abertos, e `SAVE*`/`LOAD*` com
  aspas, `TSAVE` e `TLOAD` com aspas operam no pendrive — fechando
  antes os dois arquivos sequenciais, como sempre (Capítulo 14).
- **Timeout de envio não trava**: cada byte do `PRINT`/`LIST`
  espera até ~1 s pelo transmissor; se vencer, o byte é
  **descartado**, `PEEK(240)` fica 0 e `PEEK(241)` fica **7**, o
  BASIC continua e os bytes seguintes ainda são tentados. Sucesso
  do `PRINT`/`LIST` deixa `PEEK(240)` = 1 e `PEEK(241)` = 0.
- Reativar o `PR#5` (comando `PR#5` de novo, mesmo já estando nele)
  descarta um separador CR/LF que tenha ficado pendente do `INPUT`
  anterior; dentro da mesma ativação, o separador é pulado pelo
  próximo campo, como no arquivo.

Alternando arquivo, serial e tela no mesmo programa — o arquivo do
`PR#3` fica aberto enquanto a serial é usada, desde que a saída da
serial seja por troca de canal (`PR#0`), não por `EXIT` (que
fecharia os dois arquivos):

```basic
10 PR#3
20 SAVE "LOG.TXT"
30 PRINT "INICIO"
40 PR#5
50 PRINT "AVISO PELA SERIAL"
60 PR#0
70 PR#3
80 PRINT "FIM"
90 EXIT 3
100 PR#0:PRINT "PRONTO"
```

### Teclado PS/2: ler com INP(-2), sem bloquear

`INP(-2)` devolve a próxima tecla da fila do teclado PS/2,
**consumindo-a**, ou **-1 se não há tecla** — nunca espera. Tecla
de caractere devolve o código ASCII (com maiúsculas e minúsculas,
conforme o layout ABNT2 ou US configurado); teclas especiais
devolvem códigos próprios. Cada chamada faz **uma tentativa**:
modificador sozinho (Shift, Ctrl), frame ainda em trânsito ou
resposta do teclado devolvem -1 naquela chamada — repita em laço
que a tecla aparece. O `INP(-2)` **não inicializa** o teclado:
ele precisa estar habilitado, pela detecção abaixo, pelo editor
PS/2 ou pela inicialização da mailbox (Apêndice F).

Esperar uma tecla por até 5 segundos e lê-la:

```basic
10 WAIT -2,1,0,5
20 IF PEEK(62)=1 THEN PRINT "SEM TECLA":END
30 K=INP(-2)
40 IF K=-1 THEN 10
50 PRINT "CODIGO: ";K
60 IF K>=32 AND K<127 THEN PRINT "TECLA: ";CHR$(K)
```

A linha 40 cobre a tentativa que caiu num modificador ou frame:
volta a esperar (o timeout recomeça a cada volta). Sem o `WAIT`,
o polling é o mesmo laço do `INP(-1)`: `K=INP(-2)` até vir
diferente de -1.

### PS/2 em dois modos e o seletor PR#6

A porta PS/2 trabalha em dois modos, decididos pela detecção ao
ligar/reset:

- **Teclado PS/2 detectado**: ele funciona como o teclado do
  MC-1000 (digita no editor, no `INPUT` e nos programas, junto com
  o teclado do micro). Nesse modo o seletor `PR#6` está ocupado
  pelo teclado e responde `?RECURSO INDISPONIVEL ERRO`.
- **Sem teclado detectado**: a porta PS/2 funciona apenas como
  porta de comunicação, igual à RS-232 — `INP(-2)`/`OUT -2,valor`/
  `WAIT -2` leem e enviam bytes, e o `PR#6` seleciona essa
  comunicação como dispositivo de `PRINT`/`LIST`/`INPUT`, no mesmo
  padrão do `PR#5` serial.

### Detectar o teclado PS/2

O comando `$F4` (244) habilita a varredura do teclado e pede
resposta: `OUT -2,244` com `PEEK(724)` = 0 indica teclado presente
e respondendo (ACK); 1 é timeout (sem teclado); 2 é resposta que
não é ACK — por exemplo o `$AA` do autoteste logo após conectar —
e vale repetir algumas vezes. A resposta fica no fluxo cru: a
chamada seguinte de `INP(-2)` a descarta (devolve -1), então
consuma-a antes de ler teclas de verdade. Faça a detecção antes de
começar a ler, e aguarde o autoteste terminar ao conectar o
teclado:

```basic
10 FOR A=1 TO 3
20 OUT -2,244:R=PEEK(724)
30 IF R<>1 THEN B=INP(-2)
40 IF R=0 THEN PRINT "PS/2 CONECTADO":END
50 IF R=1 THEN PRINT "PS/2 AUSENTE":END
60 NEXT
70 PRINT "PS/2 SEM ACK"
```

Depois do `PS/2 CONECTADO`, o teclado está habilitado e o
`INP(-2)` lê as teclas. (`INP(11)` cru não distingue presença:
vale 3 em repouso com ou sem teclado.)

### LEDs do teclado: OUT -2,237 e o valor

`OUT -2,valor` envia um comando ao teclado. O resultado fica em
`PEEK(724)`: **0 = ok (ACK), 1 = timeout, 2 = sem ACK** (respondeu
outra coisa). Como na detecção, a resposta fica no fluxo cru e o
próximo `INP(-2)` a descarta — consuma cada resposta para ela não
aparecer no meio da leitura de teclas. (Para ler a resposta em vez
de descartá-la, a função 17 da mailbox a devolve; Apêndice F.)

Os LEDs são o comando 237 (`$ED`) seguido do valor: bit 0 = Scroll
Lock, bit 1 = Num Lock, bit 2 = Caps Lock. Ligar os três:

```basic
10 OUT -2,237:R=PEEK(724)
20 IF R<>1 THEN B=INP(-2)
30 IF R<>0 THEN PRINT "SEM ACK (LED)":END
40 OUT -2,7:R=PEEK(724)
50 IF R<>1 THEN B=INP(-2)
60 IF R<>0 THEN PRINT "SEM ACK (LED)":END
70 PRINT "LEDS LIGADOS"
```

Troque o 7 por 2 para só o Num Lock, 4 para só o Caps Lock ou 0
para apagar todos.

### Leitor de código de barras PS/2

Um leitor PS/2 se comporta como teclado: "digita" o código e, na
configuração usual, termina com Enter. Há dois caminhos.

**Pelo `INPUT`/editor** — o caminho curto. Ligue o editor PS/2 uma
vez pela mailbox (função 19; o teclado do micro continua valendo
junto) e leia com `INPUT` comum; o Enter do leitor encerra a
leitura:

```basic
10 POKE 771,195:POKE 772,111:POKE 773,207
20 POKE 721,19:POKE 722,1:X=USR(0)
30 IF PEEK(724)<>0 THEN PRINT "EDITOR PS/2 NAO LIGOU":END
40 INPUT "CODIGO";A$
50 PRINT "LIDO: ";A$
60 GOTO 40
```

Se o leitor estiver configurado sem terminador, o `INPUT` fica
esperando o RETURN — configure o sufixo Enter no leitor. O layout
(ABNT2/US, função 18 da mailbox) deve casar com o do leitor para
não trocar caracteres.

**Pelo `INP(-2)`** — controle total, com timeout e sem depender do
editor. Monte o código caractere a caractere até o 13 (Enter), com
o teclado já habilitado (detecção acima):

```basic
10 A$=""
20 WAIT -2,1,0,10
30 IF PEEK(62)=1 THEN PRINT "SEM LEITURA":END
40 K=INP(-2)
50 IF K=-1 THEN 20
60 IF K=13 THEN PRINT "CODIGO: ";A$:END
70 IF K>=32 AND K<127 THEN A$=A$+CHR$(K)
80 GOTO 20
```

O timeout de 10 s vale por caractere e recomeça a cada volta,
inclusive nas tentativas que devolvem -1.

### WAIT na Centronics, com timeout

O timeout vale para qualquer porta, não só -1/-2. O status da
Centronics da placa é a porta 12, com o bit 64 indicando pronta
(88 = pronta). Sem tempo, `WAIT 12,64` espera para sempre se a
impressora estiver desligada; com tempo, o programa decide:

```basic
10 WAIT 12,64,0,2
20 IF PEEK(62)=1 THEN PRINT "IMPRESSORA NAO PRONTA":END
30 PRINT "PRONTA: ";INP(12)
```

E a forma invertida espera o bit apagar: `WAIT 12,64,64,2` retorna
com `PEEK(62)` = 0 quando o bit 64 estiver em 0, ou 1 se ele
continuar ligado por 2 segundos. Para imprimir texto, continue
usando `PR#1`/`PR#2` com `PRINT` (Capítulo 17), que já têm timeout
próprio por caractere; o `WAIT` com tempo é a conferência prévia,
sem travar o programa.

## Capítulo 17 — Outros comandos

### PR#: tela, impressora, os dois arquivos do pendrive, a serial e a comunicação PS/2

`PR#0` saída na tela; `PR#1` na impressora; `PR#2` em tela +
impressora; **`PR#3` no arquivo do pendrive 1 e `PR#4` no arquivo do pendrive 2** —
com um deles ativo, `SAVE "NOME"` abre o arquivo daquele `PR#` para
saída (`PRINT`/`LIST` numérico gravam) e `LOAD "NOME"` abre para
leitura (`INPUT` lê campos, `INPUT A$,n` lê bytes); **`PR#5` na
serial RS-232** — `PRINT`/`LIST` numérico enviam e `INPUT` lê
campos/`INPUT A$,n` lê bytes (Capítulo 16); sem
`PR#3`/`PR#4`/`PR#5`, `SAVE "/NOME"`/`LOAD "/NOME"`/`LOAD ".."`
criam e selecionam subdiretórios (Capítulo 14); **`PR#6` é a
comunicação pela porta PS/2** quando nenhum teclado PS/2 foi
detectado ao ligar/reset — com teclado detectado, ele funciona
como o teclado do MC-1000 e o `PR#6` responde
`?RECURSO INDISPONIVEL ERRO` (Capítulo 16). Valor acima de 6 dá
`?PARAMETRO INVALIDO ERRO`. `PR#3`/`PR#4`/`PR#5` persistem entre comandos diretos e
depois do prompt; `PR#1`/`PR#2` voltam para a tela no prompt.
Nenhum `PR#0`/`PR#1`/`PR#2`/`PR#5` fecha arquivo: os dois continuam
abertos, cada um na sua posição. Quem fecha é o `EXIT`: sem
parâmetro fecha os dois (sob `PR#3`/`PR#4`/`PR#5` volta ao `PR#0`
e continua; sob `PR#0`/`PR#1`/`PR#2` é warm reset), `EXIT 0`
fecha os dois e continua sem warm, `EXIT 3`/`EXIT 4` fecha só o
slot indicado (Capítulo 15).
**CORRIGIDO:** a espera pela impressora tem timeout de ~1,4 s — sem
impressora, o `PRINT` com `PR#1` não trava mais para sempre.

Exemplo:

```basic
10 PR#1:PRINT "SO IMPRESSORA"
20 PR#2:PRINT "TELA E IMPRESSORA"
30 PR#0:PRINT "SO TELA"
40 PR#3
50 SAVE "LOG.TXT"
60 PRINT "SO ARQUIVO"
70 EXIT
80 PR#5:PRINT "SO SERIAL"
90 EXIT
100 PR#0:PRINT "PRONTO"
```


### TRON e TROF

`TRON` liga o rastreio: cada linha executada é mostrada entre
colchetes, `[linha]`. `TROF` desliga. (O token é `TRO` seguido de `N`
ou `F`; digite `TRON`/`TROF` por extenso.)

Exemplo (modo direto, com programa já digitado):

```basic
10 PRINT "A"
20 PRINT "B"
TRON
RUN
TROF
```

A saída mostra `[10]A` e `[20]B`.

### TAB, SPC, VTAB

Dentro do `PRINT`: `TAB(n)` avança até a coluna n (1-based; `TAB(0)`
dá `?PARAMETRO INVALIDO ERRO` — **divergência do manual original**, que dizia 0–31);
`SPC(n)` imprime n espaços (n ≥ 0; `SPC(-1)` dá `?PARAMETRO INVALIDO ERRO`);
`VTAB(n)` posiciona na linha n (0–15 em 32 colunas, 0–23 em 80),
preservando a coluna — **CORRIGIDO**, ver Capítulo 6.

Exemplo:

```basic
10 PRINT "A";SPC(3);"B"
20 PRINT "";TAB(10);"COLUNA 10"
30 PRINT "";VTAB(2);"LINHA 2"
```

### WIDTH

`WIDTH n` define a largura da linha de saída (quebra automática do
`PRINT`). **CORRIGIDO:** agora valida 1 até a largura da tela; fora
disso, `?PARAMETRO INVALIDO ERRO` (`WIDTH 0` e `WIDTH 200` são rejeitados em tela de
32; no mono 64×32 o limite é 64). `WIDTH` só define a largura da
linha de saída; quem ativa modo de texto é o `COLUMN`. Na ROM
original qualquer valor era
aceito e quebrava a tabulação. Mudança de semântica assumida: largura
maior que a tela (por exemplo, largura de impressora) não é mais
aceita. Se a TV corta a direita, `WIDTH 29` ajuda.

Exemplo: `WIDTH 20:PRINT "LINHA CURTA":WIDTH 32` quebra a saída
em 20 colunas e depois volta ao normal.

## Capítulo 18 — Linguagem de máquina: CALL, USR, vetores avulsos, B_EXT e DEBUG

### CALL e USR

`CALL endereco` chama sub-rotina em código de máquina no endereço
decimal dado; a rotina deve terminar com `RET` (`$C9`). `USR(x)` chama
a rotina apontada pelo vetor em RAM (`$0303`); sem vetor instalado, dá
`?PARAMETRO INVALIDO ERRO`. O argumento e o resultado passam pelo acumulador float da
ROM — interface para quem já conhece os endereços internos. Os modos
de texto `COLUMN` (Capítulo 12) não instalam gancho de impressão
nem tocam nesse vetor: `USR(x)` continua sendo só da rotina do
usuário, dentro e fora das grades mono/colorida.

Pontos de chamada preservados nesta ROM: a tabela de 33 saltos em
`$C000` (`$C000`–`$C060`, agrupados por sistema, teclado/texto,
fita, matemática/tempo, vídeo/modo de jogo e impressora/som; mesmos
endereços nas três ROMs, com a única diferença de destino no
`$C003`, o EXIT/warm), as variáveis de sistema `$0100`–`$01FF`, a
tabela original de 96 palavras (mais os 16 tokens novos
`$E0`–`$EF`) e os formatos. Somam-se os 6 vetores avulsos e o
`B_EXT`, abaixo — extensão A/B e só da B, respectivamente: programa
que os usa não roda na ROM original.
Residente, gate de troca de banco e bootstrap do armazenamento reutilizam código
morto comprovado (sem chamadores na ROM): programa em linguagem de
máquina que chame diretamente endereços internos de código morto pode
quebrar; chame pelos pontos documentados. Todos os comandos BASIC
estão presentes, e o `DEBUG` é integral no banco 0.

Exemplo (`RET` em 8192, chamado dos dois jeitos):

```basic
10 POKE 8192,201
20 CALL 8192:PRINT "CALL VOLTOU"
30 POKE 771,0:POKE 772,32
40 PRINT USR(0)
```


### Os 6 vetores avulsos de salto — NOVO (extensão A/B)

Seis vetores de 3 bytes (`JP` para rotina interna existente, sem
código novo), nos **mesmos endereços da ROM A**, para chamar direto
de linguagem de máquina com o banco 0 paginado. Programa que usa
qualquer um deles não roda na ROM original.

| Vetor | Endereço | Destino | Convenção |
|---|---|---|---|
| `PLOT_POINT` | `$CCB7` | `JP $D3DA` | A = x, B = y; modo em `$0358`, cor em `$00F6`, desenha/apaga em `$0354`, sem checagem de limites; preserva BC/DE/HL |
| `LINE_DRAW` | `$D48F` | `JP $D233` | H = x1, L = y1, A = x2, B = y2 (modo/cor/`$0354` como no `PLOT_POINT`) |
| `GFX_CLEAR` | `$D4D9` | `JP $D4DC` | limpa os 6 KiB da VRAM; preserva HL/DE |
| `VRAM_SHOW` | `$DB39` | `JP $C886` | mostra a VRAM à CPU (porta `$80`, sombra `$00F5`); preserva AF e os demais |
| `VRAM_HIDE` | `$F8A4` | `JP $C879` | esconde a VRAM (portas `$12`/`$80`, sombra `$00F5`); preserva AF e os demais |
| `PRINT_INT` | `$FCFD` | `JP $EE8B` | imprime HL decimal **sem sinal**, 0–65535, sem CRLF; destrói o FAC. HL = `$FFD6` imprime `65494`, não `-42` |

### B_EXT: despachante único — NOVO, só na B

Um único stub de gate de 6 bytes em **`$C14E`**, no banco 0:
`CALL $C14E` com **A = número da função**, só com o banco 0
paginado (como os vetores avulsos). A assinatura do stub é
`CD A5 FF ED D1 C9` (`CALL` ao gate, endereço do despachante,
`RET`). **Detecção segura** — não chame às cegas, porque na ROM A e
na original `$C14E` é código comum: antes do primeiro uso, com o
banco 0 paginado, confira os 6 bytes — `CD A5 FF` nos três
primeiros, `C9` no último e o endereço do meio apontando para
`$D000`–`$F1BC`; só então chame. É assim que um programa distingue
a B da A/original.

Convenções únicas: retorno **A = status**, 0 = ok, no padrão de
códigos de arquivo (1 sem pendrive/chip, 2 não encontrado/fim de enumeração,
3 sem arquivo/modo errado/sem enumeração/sem `COLUMN`, 5 já
existe, 6 argumento inválido/em uso/função desconhecida, 7
genérico/timeout, 8 diretório/caminho); nunca para o BASIC. Slot
pendrive **1/2 = `PR#3`/`PR#4`**, com o mesmo estado do BASIC: arquivo
aberto via `B_EXT` conta no `FRE(2)`, fecha com `EXIT`/`EXIT N` e
vice-versa, e `PRINT`/`INPUT` e ler/gravar bloco veem o mesmo
offset/buffer/pushback; o diretório corrente é compartilhado.
Funções de arquivo atualizam `PEEK(240)`/`PEEK(241)` e, ao transferir, o
contador de bytes. Nomes são ASCIIZ 8.3 em RAM, validados (nome
1–8, ponto opcional, extensão 1–3, letras/dígitos/`_`/`-`/`$`,
minúsculas normalizam; sem barra, exceto `$21`–`$25`, que aceitam
caminho `"NOME"`/`"/NOME"`/`"/DIR/NOME"` e padrão com `*`/`?`);
buffers são validados para não escrever em ROM. Destruídos, salvo
as saídas da tabela: faixa de arquivos `AF/BC/DE/HL/IX`, texto
`AF/BC/DE/HL`, inteiros `AF/AF'/BC/DE/HL/IX`, E/S `A/C/D/F`; `IY`
sempre preservado. `$26`/`$27` são reservados e retornam 6.

| Nº | Função | Entrada | Saída (além de A = status) |
|---|---|---|---|
| `$00` | info/versão/capacidades | — | versão 1.1, D = capacidades `$1F` (bit0 pendrive, 1 E/S, 2 texto, 3 inteiros, 4 `FORMAT` real), HL = `$C14E` |
| `$10` | Arquivo abrir leitura | B = slot, HL = nome | fecha o anterior do slot; em falha, slot fechado |
| `$11` | Arquivo abrir escrita (cria/trunca) | B = slot, HL = nome | idem `$10` |
| `$12` | Arquivo ler bloco | B = slot, HL = buffer, DE = bytes | BC = lidos (menor = EOF, 0 = EOF) |
| `$13` | Arquivo gravar bloco | B = slot, HL = buffer, DE = bytes | BC = gravados |
| `$14` | Arquivo fechar slot | B = slot | vazio: 3 |
| `$15` | Arquivo fechar os dois | — | sem nenhum: sucesso; `PR#5` preservado |
| `$16` | Arquivo seek | B = slot, HL = offset baixo, DE = offset alto | HL/DE = posição efetiva (limitada ao tamanho; `$FFFFFFFF` = fim) |
| `$17` | Arquivo posição/tamanho | B = slot, HL = buffer 8 B | `[posição32][tamanho32]` little-endian |
| `$18` | Arquivo enumerar primeiro | HL = buffer 32 B | registro FAT cru de 32 B (0–7 nome, 8–10 ext, 11 atributo, 28–31 tamanho); fim: 2 |
| `$19` | Arquivo enumerar próximo | HL = buffer 32 B | idem; sem enumeração ativa: 3 |
| `$1A` | Arquivo apagar arquivo | HL = nome | aberto num slot: 6; diretório: 8; inexistente: 2 |
| `$1B` | Arquivo criar diretório | HL = nome | sem entrar; já existe: 5 |
| `$1C` | Arquivo entrar em diretório | HL = nome, `".."` ou `"/"` | trocar fecha os dois, como `LOAD "/NOME"` |
| `$1D` | Arquivo bytes livres | — | HL = baixo, DE = alto (u32 exato); grava o contador de bytes |
| `$1E` | Arquivo contagem no diretório corrente | — | HL/DE = u32; grava `PEEK(240)` saturado, como `FRE(1)` |
| `$1F` | Arquivo contagem recursiva | — | HL/DE = u32 (todo o pendrive) |
| `$20` | Arquivo slots abertos | — | C = 0–2, D = modos (bits0–1 slot1, bits2–3 slot2; 1 escrita, 2 leitura); não acessa o pendrive |
| `$21` | Arquivo `KILL` | HL = caminho ASCIIZ | arquivo ou diretório vazio, como o comando |
| `$22` | Arquivo `RENAME` | HL = origem, DE = destino | mesmo diretório, como o comando |
| `$23` | Arquivo `COPY` | HL = origem, DE = destino | exige slots fechados, como o comando; grava o contador de bytes |
| `$24` | Arquivo `MOVE` | HL = origem, DE = destino | como o comando |
| `$25` | Arquivo consulta `LIST` | HL = padrão ASCIIZ com `*`/`?` ou nome exato | sem imprimir; C = quantidade saturada, contadores como no `LIST` string (exato não encontrado: A = 2) |
| `$28` | E/S por registradores | B = função mailbox 0–21 ou `$FF` GETKEY, C = arg, D = arg2 | A = resultado da mailbox (0 ok, 1 timeout/sem dado, 2 erro, 3 argumento inválido, 4 fila cheia), C = valor, D = valor2; é a mailbox do Apêndice F sem passar por memória |
| `$30`–`$32` | texto `COLUMN` 80 / 32 / desligar | — | mono 64×32, colorido 32 colunas, volta ao `TEXT` sem limpar a VRAM |
| `$33` | texto cursor ler | — | B = linha, C = coluna, D = linhas, E = colunas; sem `COLUMN`: 3 |
| `$34` | texto cursor posicionar | B = linha, C = coluna | fora da grade: 6 sem mover; sem `COLUMN`: 3 |
| `$40`–`$44` | inteiros 32 bits somar/subtrair/multiplicar/dividir/resto | HL = destino, DE = operando A, BC = operando B (4 B little-endian em RAM, destino pode sobrepor) | resultado gravado e em DE = baixo/BC = alto, HL = destino; carry = overflow com sinal (resultado módulo 2³²); divisão trunca para zero, resto com sinal do dividendo; por zero: status 6, destino inalterado |
| `$45` | inteiros comparar | DE = A, BC = B | B = -1/0/1 conforme A <, = ou > B; nada gravado |
| `$46` | inteiros negar | HL = destino, DE = A | como `$40` (overflow só em `INT_MIN`) |

Os inteiros de 32 bits são independentes do `CLEAR2`/FAC: nada do
BASIC é tocado. Exemplo em linguagem de máquina — abrir
`DADOS.BIN` para leitura no slot 1, carregar um bloco de 256 bytes
para `$6000` e fechar (pressupõe a detecção da assinatura já
feita e o banco 0 paginado):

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

### O monitor DEBUG

O comando `DEBUG` entra no monitor de linguagem de máquina integral,
que mora no banco 0 da flash paginada (o bootstrap do armazenamento
ocupa o mesmo endereço no banco 1, e a troca de banco é automática). Antes de
entrar, os **dois arquivos sequenciais do pendrive são fechados** — o
monitor não convive com arquivo aberto. Dentro dele valem os comandos
de uma letra do monitor original (examinar/alterar memória e
registradores, dump, fill, move, executar e voltar ao BASIC), com
breakpoint por `RST $30`. Código de máquina que use os registradores
alternativos (`EXX`/`EX AF`) deve lembrar que o gate de troca de
banco também os usa como área de trabalho durante as operações de pendrive; o
próprio `DEBUG` os usa em banco 0, sem gate, sem colisão.

Exemplo (modo direto; dentro do monitor, `Q` volta ao BASIC):

```basic
DEBUG
```

## Capítulo 19 — Precisão numérica na prática

O float MBF tem teto físico: mantissa de 24 bits, ~6–7 dígitos
decimais, inteiros exatos só até 16.777.216. Nenhum truque cria um 8º
dígito real. Mas há quatro caminhos práticos, do mais barato ao mais
forte — o primeiro deles é tipo da linguagem.

### 1. Inteiro exato: AB% e AB!

Para contador, placar, posição, mapa, dinheiro em centavos e qualquer
valor que precise ser exato: `AB%` até ±32 mil, `AB!` até ±2,1
bilhões, com `+`/`-`/comparação exatos (Capítulo 5). Lembre da
promoção: `*`/`/`/`^`/funções passam pelo float.

Exemplo (após um `CLEAR2` direto):
`AB!=2000000000:PRINT AB!+1` imprime ` 2000000001`, dígito a
dígito.

### 2. Ponto fixo escalado sobre o float

Guardar o valor multiplicado por uma escala fixa dá decimal exato sem
tipo novo, porque inteiro até 16.777.216 é exato no float:

- escala 100 (centavos): exato até 167.772,16, passo 0,01;
- escala 1000 (milésimos): exato até 16.777,216, passo 0,001.

Exemplo: `C=12345:PRINT C/100` guarda R$ 123,45 como 12345
centavos inteiros e imprime ` 123.45`.

Soma, subtração e comparação são exatas; multiplicação e divisão
precisam reescalar e podem sair da faixa exata — é onde a convenção
exige cuidado. Com `AB!` a mesma convenção ganha faixa muito maior:
centavos exatos até 21.474.836,47, desde que a conta fique em
`+`/`-`/comparação.

### 3. Soma compensada (Kahan)

Somar muitas parcelas pequenas a um total grande perde as parcelas no
arredondamento. A soma de Kahan guarda o erro de cada adição numa
variável extra:

```basic
10 S=0:C=0
20 REM para cada valor X a somar:
30 Y=X-C:T=S+Y:C=(T-S)-Y:S=T
```

Custo: duas variáveis e ~4 operações por soma; o total fica correto
até o último dígito do formato mesmo com milhares de parcelas. Serve
para estatística, integração numérica e acumulador fracionário.

### 4. Double-single como biblioteca

Quando a conta pede 12–13 dígitos de verdade, a saída é biblioteca
BASIC de precisão dupla simulada: cada número vira um par `AH+AL`,
onde `AL` guarda o erro de arredondamento de `AH` (soma e produto
exatos de dois floats, técnica de Dekker). Custo zero de ROM, ~1–2 KB
de programa, cada operação um `GOSUB`, 10–30× mais lento que o float —
para conta científica ocasional, resolve. Não há tipo double
integrado à linguagem nesta ROM; para exatidão inteira, o caminho é
o `AB%`/`AB!` do item 1.

Exemplo da ideia, somando o erro de volta:
`A=16777216:B=A+1:PRINT B-A` imprime ` 2` no float comum — é esse
erro que o par `AH+AL` guarda em vez de perder.

### Hábitos que valem precisão de graça

- Expressão longa numa linha só é mais precisa que a mesma conta
  quebrada em atribuições intermediárias: dentro da expressão o
  acumulador carrega a precisão cheia do formato; cada atribuição
  arredonda de novo.
- Some do menor para o maior; evite subtrair números quase iguais.
- A impressão mostra 6 dígitos significativos; o 7º existe na mantissa
  mas é em parte ruído de arredondamento. Dois números que diferem só
  no 7º dígito podem ser o mesmo float — não compare `STR$` esperando
  distinguir o que o formato não distingue.

## Capítulo 20 — Referência alfabética de comandos e funções

Sintaxe exata desta ROM. Convenções: `expr` é expressão numérica,
`a$` é expressão de string, colchetes indicam opcional. Erros citados
são os mais comuns de cada item; a tabela completa está no Apêndice A.
Itens **NOVO**/**CORRIGIDO** trazem a marca; o restante se comporta
como no BASIC original, salvo onde o texto diz o contrário.

### ABS(x)

Valor absoluto. `PRINT ABS(-3)` → ` 3 `. Argumento inteiro promove
para float.

Exemplo:

```basic
PRINT ABS(-3)
```

### ASC(a$)

Código do primeiro caractere. `PRINT ASC("A")` → ` 65 `. `ASC("")` dá
`?PARAMETRO INVALIDO ERRO`.

Exemplo:

```basic
PRINT ASC("A")
```

### ATN(x)

Arco-tangente em radianos. `PRINT ATN(1)` → ` .785398 `.

Exemplo:

```basic
PRINT ATN(1)
```

### AUTO [inicio[-fim]]

Numeração automática de linhas a partir de 10 (ou de `inicio`, até
`fim`). Saia com ^C. Só modo direto.

Exemplo (modo direto; digite as linhas e saia com ^C):

```basic
AUTO 100
PRINT "PRIMEIRA"
PRINT "SEGUNDA"
```

### BEEP / NOBEEP — NOVO

Liga/desliga o bip de tecla: `NOBEEP` silencia o bip ao apertar
tecla no editor, no `INPUT`, durante a execução do programa
(inclusive o bip da tecla que quebra com ^C ou pausa com ^S) e no
monitor `DEBUG`; `BEEP` religa. Comandos de uma palavra, sem
argumento (tokens `$E1`/`$E2`); vale em programa e após
`:`/`THEN`. O estado nasce ligado no boot frio e é preservado
pelo reset quente, por `CLEAR`/`NEW` e ao entrar e sair do
`DEBUG`. Para saber o estado: `PRINT PEEK(244)` imprime `1` se
ligado e `0` se desligado (`POKE 244,0`/`POKE 244,1` equivalem a
`NOBEEP`/`BEEP`). Só o bip de tecla é afetado: `PRINT CHR$(7)`
bipa mesmo após `NOBEEP` e não altera o estado — depois dele,
`PEEK(244)` vale o mesmo de antes. Os bips de fim de linha do
editor, `SOUND` e `TEMPO` tocam como sempre, e o teclado PS/2 da
PL48 continua sem bipar. `BEEP`/`NOBEEP` são palavras reservadas:
`BEEP=5` dá `?SINTAXE ERRO`. Capítulo 11.

Exemplo:

```basic
10 NOBEEP:PRINT "BIP: ";PEEK(244)
20 PRINT CHR$(7);"CHR$(7) BIPOU"
30 BEEP:PRINT "BIP: ";PEEK(244)
```

### CALL endereco

Chama rotina em linguagem de máquina no endereço decimal; ela deve
terminar com `RET`. `CALL 49169` chama `$C001`. Chame pelos pontos
documentados, não por endereços internos: ver Capítulo 18.

Exemplo (rotina de um `RET` em 8192):

```basic
10 POKE 8192,201
20 CALL 8192
30 PRINT "VOLTOU"
```

### CHR$(n)

String de um caractere, código n de 0 a 255; fora disso, `?PARAMETRO INVALIDO ERRO`.
Códigos de controle movem o cursor (Capítulo 7) — **CORRIGIDO**:
`CHR$(12)` avança, `CHR$(127)` apaga à esquerda, `ESC =` posiciona na
linha/coluna certas.

Exemplo:

```basic
PRINT CHR$(66);CHR$(7);"BIPOU"
```

### CIRCLE x,y,r — NOVO

Círculo de centro (x,y), raio r de 0 a 127, em `GR`/`GR6`/`HGR`/
`HGR2`, cor/paleta atuais, recorte nas bordas. `R` fora de 0–127:
`?FUNCAO INVALIDA ERRO`; em `TEXT`: `?TIPO INCOMPATIVEL ERRO`. `GR6:COLOR=3:CIRCLE 64,96,60`.

Exemplo:

```basic
10 GR6:COLOR=3
20 CIRCLE 64,96,60
30 COLOR2=2:CIRCLE 64,96,20
40 GOTO 40
```

### CLEAR strings[,himem]

Zera variáveis/strings/`DATA`/`CONT` e redefine espaço de strings
(e himem, se dado), sem apagar o programa. O argumento é
obrigatório: `CLEAR` sozinho dá `?FALTA OPERANDO ERRO`. `CLEAR 1000` é o
remédio para string longa em laço.

Exemplo:

```basic
10 A=5:A$="OLA"
20 CLEAR 512
30 PRINT A;"[";A$;"]"
```

### CLEAR2 [strings[,himem]] — NOVO

Ativa de imediato os inteiros da ROM (`AB%`/`AB!`), com a limpeza
e os argumentos do `CLEAR` (aqui opcionais). Não fecha os arquivos
sequenciais. Vale direto ou dentro de programa, continuando na
instrução seguinte. `CLEAR25` é `CLEAR2` com argumento 5.
Capítulo 14.

Exemplo:

```basic
CLEAR2
10 AB!=2000000000
20 PRINT AB!+1
RUN
```

### COLOR=n

Seleciona cor de desenho n (0–3) e força a paleta 1
(verde/amarelo/azul/vermelho) em `GR`/`GR6`; em `HGR`/`HGR2` troca o
CSS sem apagar; em `TEXT` guarda para depois. Sem o `=`, erro de
sintaxe. Fora de 0–3: `?PARAMETRO INVALIDO ERRO`. `COLOR=3:PLOT 0,0`.

Exemplo:

```basic
10 GR:COLOR=3
20 PLOT 10,10 TO 117,53
30 GOTO 30
```

### COLOR2=n — NOVO

Como `COLOR=n`, forçando a paleta 2 (buff/ciano/magenta/laranja).
Trocar de paleta recolore a tela inteira sem redesenhar. Tabela no
Capítulo 12.

Exemplo:

```basic
10 GR6:COLOR2=2
20 CIRCLE 64,96,40
30 GOTO 30
```

### COLUMN 32 | COLUMN 80 — NOVO

`COLUMN 80` ativa o texto mono 64×32; `GR`/`GR6` + `COLUMN 32` ativa
o texto colorido de 32 colunas; `COLUMN 32` dentro do mono vai direto
ao colorido em `GR6`; `TEXT` sai para o texto normal. A ativação é
imediata, direto da ROM; alternar entre os modos não limpa
variáveis nem fecha os arquivos sequenciais. Outro parâmetro,
`?PARAMETRO INVALIDO ERRO`. Capítulos 12 e 14.

Exemplo:

```basic
10 COLUMN 80:PRINT "MONO 64x32"
20 COLUMN 32:PRINT "COLORIDO 32"
30 TEXT:PRINT "NORMAL"
```

### CONT

Retoma programa pausado por `STOP` ou ^C. Sem pausa válida (ou após
editar): `?NAO PODE CONTINUAR ERRO`.

Exemplo (rode, e no `PAUSA EM 20` digite `CONT`):

```basic
10 PRINT "ANTES"
20 STOP
30 PRINT "DEPOIS"
```

### COPY origem,destino — NOVO

Copia arquivo no pendrive (token `$EB`): `COPY "ARQ.TXT","COPIA.TXT"`,
`COPY "ARQ.TXT","/JOGOS/ARQ.TXT"`. Literal ou expressão string,
caminho `/DIR/` de um nível, sem curinga. Destino existente nunca
é sobrescrito (código 5); exige `FRE(2)=0` (slot aberto: código
6); erro não para, código em `PEEK(241)`; grava o tamanho no
contador de bytes. Capítulo 14.

Exemplo:

```basic
10 EXIT 0
20 COPY "ARQ.TXT","/JOGOS/ARQ.TXT"
30 PRINT PEEK(240);PEEK(241)
```

### COS(x)

Cosseno, x em radianos.

Exemplo:

```basic
PRINT COS(0);SIN(0);TAN(0)
```

### DATA constantes

Lista de constantes numéricas/strings para `READ`. Executado, é
pulado. String pode ir sem aspas; palavra-chave vira texto.

Exemplo:

```basic
10 READ A,B$
20 PRINT A;B$
30 DATA 42,"RESPOSTA"
```

### DEBUG

Entra no monitor de linguagem de máquina integral (banco 0 da flash
paginada), fechando antes os dois arquivos sequenciais do pendrive.
Capítulo 18.

Exemplo (modo direto; dentro do monitor, `Q` volta ao BASIC):

```basic
DEBUG
```

### DEF FN nome(parametro)=expr

Define função de um parâmetro float; chama-se com `FN nome(expr)`. Em
modo direto: `?SO EM PROGRAMA ERRO`. Parâmetro com sufixo inteiro: erro de
sintaxe.

Exemplo:

```basic
10 DEF FN Y(X)=X*X+1
20 PRINT FN Y(3)
```

### DIM nome(dimensoes)[,...]

Dimensiona array (índices de 0 ao limite dado), de qualquer tipo,
inclusive `DIM A%(100),B!(10)`. Sem `DIM`, primeiro uso cria 0–10.
Redimensionar: `?ARRAY REDIMENSIONADO ERRO`.

Exemplo:

```basic
10 DIM A(3),B$(2)
20 A(3)=42:B$(2)="FIM"
30 PRINT A(3);B$(2)
```

### DRAW dx,dy / UNDRAW dx,dy

Linha relativa ao último ponto (deslocamentos podem ser negativos);
`UNDRAW` apaga. Em `TEXT`: `?TIPO INCOMPATIVEL ERRO`; resultado fora da tela:
`?PARAMETRO INVALIDO ERRO`. **CORRIGIDO:** diagonal de 45° até x=255 não trava mais.

Exemplo:

```basic
10 GR6:COLOR=3:SET 10,10
20 DRAW 50,30
30 UNDRAW 50,30
40 TEXT:PRINT "APAGOU"
```

### EDIT linha

Editor da linha dada (subcomandos `L I D S H X Q`, espaço, RETURN).
Capítulo 7. Só modo direto.

Exemplo (modo direto, com a linha 10 já digitada):

```basic
10 PRINT "OLA"
EDIT 10
```

### END

Encerra o programa. Separa o principal das sub-rotinas.

Exemplo:

```basic
10 PRINT "FIM DO PRINCIPAL"
20 END
30 PRINT "NAO EXECUTA"
```

### EXIT [N] — CORRIGIDO/NOVO (parâmetro)

Fecha arquivo do pendrive. Sem parâmetro: fecha **os dois**
(`PR#3` e `PR#4`) qualquer que seja o canal — sob
`PR#3`/`PR#4`/`PR#5` volta ao `PR#0` e continua preservando
programa e variáveis; sob `PR#0`/`PR#1`/`PR#2` é warm reset
completo, preservando o programa e limpando variáveis. `EXIT 0`
fecha os dois e continua sem warm em qualquer canal (sob `PR#5` a
serial continua; sob `PR#3`/`PR#4` volta ao `PR#0`). `EXIT 3`/
`EXIT 4` fecha só o slot indicado e continua, preservando o outro
e o canal se não era o fechado. `N` é expressão numérica sem
parênteses, com truncamento (`C=3:EXIT C`); fora de 0/3/4 dá
`?PARAMETRO INVALIDO ERRO`, string `?TIPO INCOMPATIVEL ERRO`, `EXIT(N)`/lixo `?SINTAXE ERRO`, `:` encadeia.
Slot vazio em `EXIT 3`/`EXIT 4`: código 3 em `PEEK(241)` sem
parar; erro de fechamento: código 7 sem parar, tentando o segundo.
Na A/original, `EXIT N` dá `?SINTAXE ERRO`. Capítulos 14 e 15.

Exemplo (fecha só a saída e continua):

```basic
10 PR#3
20 SAVE "RELAT.TXT"
30 PRINT "RELATORIO"
40 EXIT 3
50 PRINT "CODIGO: ";PEEK(241)
```

### EXP(x)

e elevado a x. Estouro: `?ESTOURO NUMERICO ERRO`; x muito negativo: 0.

Exemplo:

```basic
PRINT EXP(0);EXP(1)
```

### FAST / SLOW — CORRIGIDO (SLOW)

`FAST` (ao ligar): teclado lido 1 vez a cada 8 comandos em `RUN`,
espaço sem efeito, `^C`/`^S` com latência máxima de 8 comandos,
`INKEY$` fresco. `SLOW`: leitura a cada comando, sem pausa
automática adicional; espaço apertado provoca a pausa breve.
Flag 864: 0 = FAST, 1 = SLOW. Na ROM original `SLOW` caía no `SET`
e dava erro. Capítulo 8.

Exemplo:

```basic
10 SLOW:PRINT PEEK(864)
20 FAST:PRINT PEEK(864)
```

### FOR var=inicio TO fim [STEP passo] … NEXT [var]

Laço contado; teste só no `NEXT` (corpo executa ao menos uma vez);
`STEP 0` não termina. Variável pode ser `I%`/`I!` com `STEP` inteiro.
`NEXT` sem `FOR`: `?NEXT SEM FOR ERRO`.

Exemplo:

```basic
10 FOR I=1 TO 3 STEP 1
20 PRINT I;
30 NEXT I
```

### FORMAT ["rotulo"] / FORMAT expr$ — NOVO

Formata o pendrive de verdade (token `$EF`), FAT12/16/32 conforme o
tamanho, até 32 GiB (acima disso, partição FAT32 de 32 GiB menos
1 MiB). Rótulo opcional de até 11 caracteres; sem rótulo, `MC1000`.
Pede confirmação `S/N` antes de apagar; cancelar ou arquivo aberto
registra código 6, sem pendrive código 1, sem parar o BASIC
(`PEEK(240)`/`PEEK(241)`). Capítulo 14.

Exemplo:

```basic
FORMAT "JOGOS"
```

### FRE(expr) / FRE(a$) — NOVO (1–5)

Função sempre com parênteses e argumento (`FRE 0`/`FRE()` dão
`?SINTAXE ERRO`); o argumento pode ser expressão. `FRE(0)`: memória
livre para programa e variáveis — sem programa, 47.382 no boot e
com `COLUMN`/pendrive, 47.370 com `CLEAR2`. `FRE("")`: espaço de strings
livre. Só na B: `FRE(1)` arquivos no diretório corrente (grava a
contagem saturada em `PEEK(240)`, devolve a exata); `FRE(2)`
arquivos abertos `PR#3`/`PR#4` (0–2, sem acessar o pendrive);
`FRE(3)` bytes livres no pendrive (exato no contador de bytes de
32 bits; float arredonda acima de 16.777.216); `FRE(4)` arquivos
em todo o pendrive, recursivo; `FRE(5)` arquivos da última consulta
do `LIST` string (só lê `PEEK(240)`). Qualquer outro número
devolve memória livre, como `FRE(0)`. Sem pendrive,
`FRE(1)`/`FRE(3)`/`FRE(4)` devolvem -1 com código em `PEEK(241)`,
sem parar. Capítulo 15.

Exemplo:

```basic
PRINT FRE(0);FRE("")
IF FRE(2)=0 THEN PRINT "PODE RETIRAR O PENDRIVE"
PRINT "LIVRE NO PENDRIVE: ";FRE(3);" BYTES"
```

### FN nome(expr)

Chama função definida com `DEF FN`.

Exemplo:

```basic
10 DEF FN D(X)=2*X
20 PRINT FN D(21)
```

### GOSUB linha / RETURN

Sub-rotina e retorno. `RETURN` sem `GOSUB`: `?RETURN SEM GOSUB ERRO`.

Exemplo:

```basic
10 GOSUB 100
20 PRINT "VOLTOU":END
100 PRINT "SUB-ROTINA"
110 RETURN
```

### GOTO linha

Desvio incondicional. Linha inexistente: `?LINHA INEXISTENTE ERRO`.

Exemplo:

```basic
10 GOTO 30
20 PRINT "PULOU"
30 PRINT "CHEGOU"
```

### GR

Modo gráfico colorido 128×64, 4 cores, limpa a tela. x 0–127,
y 0–63.

Exemplo:

```basic
10 GR:COLOR=1
20 PLOT 0,0 TO 127,63
30 GOTO 30
```

### GR6 — NOVO

Modo gráfico colorido 128×192, 4 cores, limpa a tela com a cor 0.
x 0–127, y 0–191. Ativa também o texto incorporado (payload tipo 2): `PRINT` escreve
na grade legível sobre o gráfico e `HOME` limpa permanecendo em
gráfico; `TEXT` volta ao texto normal.

Exemplo:

```basic
10 GR6:COLOR=3
20 PLOT 0,0 TO 127,191
30 GOTO 30
```

### HGR

Alta resolução 256×192 **preto/branco** (CSS=1), limpa a tela.
x 0–255, y 0–191.

Exemplo:

```basic
10 HGR
20 PLOT 0,0 TO 255,191
30 GOTO 30
```

### HGR2 — NOVO

Alta resolução 256×192 **preto/verde** (CSS=0), limpa a tela. Mesmas
coordenadas do `HGR`. `COLOR=n`/`COLOR2=n` alternam branco/verde sem
apagar a imagem.

Exemplo:

```basic
10 HGR2
20 CIRCLE 128,96,40
30 GOTO 30
```

### HOME

Limpa a tela de texto, cursor no canto superior esquerdo. Em modo
gráfico com o texto ativado por `COLUMN`/`GR6`, limpa a grade e
permanece em modo gráfico.

Exemplo:

```basic
10 PRINT "SUJEIRA"
20 HOME:PRINT "LIMPO"
```

### IF cond THEN linha|comando / IF cond GOTO linha

Desvio condicional; sem `ELSE`. Condição é expressão: diferente de 0
é verdadeiro.

Exemplo:

```basic
10 A=7
20 IF A>5 THEN PRINT "MAIOR"
30 IF A=7 GOTO 50
40 PRINT "NAO":END
50 PRINT "SETE"
```


### INP(porta) — NOVO (portas -1/-2)

Lê a porta de E/S. A porta é expressão truncada para zero
(`INP(12.9)` = porta 12, `INP(-0.9)` = porta 0). Porta 0–255:
byte da porta, como no original. **NOVO (grupo PL48):**
`INP(-1)` devolve o byte da RS-232 sem bloquear (-1 sem dado,
0–255 consumindo; auto-init 9600 8N1 se nunca inicializada,
preservando baud da mailbox; erro de linha devolve o byte com
`PEEK(724)` = 2) e `INP(-2)` devolve a tecla da fila PS/2 sem
bloquear (-1 sem tecla; código ASCII/especial ABNT2/US
consumindo; uma tentativa por chamada — modificador/frame/
resposta dão -1, repita em laço; não inicializa o teclado).
Outra porta negativa: `?PARAMETRO INVALIDO ERRO` (na A/original, qualquer porta
negativa dá `?PARAMETRO INVALIDO ERRO`). Capítulo 16.

Exemplo (espera byte serial por até 2 s e lê; status da Centronics
é `INP(12)`, 88 = pronta):

```basic
10 WAIT -1,1,0,2
20 IF PEEK(62)=1 THEN PRINT "SEM DADO":END
30 PRINT INP(-1)
```

### INPUT ["prompt";] var[,var...] | INPUT A$,n — NOVO (quantidade)

Lê dados do teclado. Dado inválido: `?REENTRE DADOS` e pede de novo —
**CORRIGIDO** (antes: `?SINTAXE ERRO`). Sobrando dado: `?IGNOROU EXTRA`.
Em modo direto: `?SO EM PROGRAMA ERRO`. `INPUT AB!` é exato. **NOVO:** com
`PR#3`/`PR#4` e arquivo de leitura aberto por `LOAD "NOME"`, lê
campos do pendrive (também em modo direto); sem arquivo, fim de
arquivo ou campo inválido/longo não param o BASIC — variável recebe
`0`/`""` e o erro fica em `PEEK(240)`/`PEEK(241)` (códigos 3/4).
**NOVO:** com `PR#5`, lê os mesmos campos da serial RS-232 (prompt
na tela, sem eco; timeout de 10 s por byte vale como fim de
arquivo, código 4). **NOVO:** `INPUT A$,n` lê `n` bytes crus da
fonte do `PR#` ativo (arquivo ou serial) para `A$` (binário,
inclusive zero; expressão com variável entre parênteses,
`INPUT A$,(N*2)`; `INPUT A$,B` continua duas variáveis). EOF/timeout
curto: string com o que veio, quantidade em
`PEEK(240)`/`PEEK(242)`, código 4. `n=0`: vazia, código 0. `n>255`:
lê 255 e o resto fica para o próximo `INPUT`. `n<0`: código 6, sem
parar. Capítulos 14 e 16.

Exemplo (teclado; com arquivo aberto no `PR#3`/`PR#4`, lê do pendrive — Capítulo 14; com `PR#5`, lê da serial — Capítulo 16):

```basic
10 INPUT "SEU NOME ";N$
20 INPUT "IDADE";A
30 PRINT "OLA ";N$;A
```

### INPUT$(x,y,m,n) — NOVO

Lê área retangular da tela para string (token `$ED`), coordenadas
de byte: coluna 0–31, linha 0–191, largura `m` e altura `n` em
bytes, teto de 255 bytes (acima, `?FUNCAO INVALIDA ERRO`). Só após
ativar o payload gráfico/texto pelo `COLUMN` ou pelo `GR6`; antes,
`?FUNCAO INVALIDA ERRO`. Capítulo 12.

Exemplo:

```basic
10 GR6:A$=INPUT$(0,0,16,8)
```

### INKEY$ — NOVO

Função de string sem parênteses e sem argumento (token `$E8`,
palavra reservada): devolve `""` se nenhuma tecla estava
pressionada, ou uma string de 1 caractere com a tecla. Não
bloqueia, não consome e não tem fila: tecla segurada repete a cada
comando; a leitura é fresca nos dois modos, inclusive em `FAST`
(no máximo uma por comando). `INKEY$()` e `INKEY$` como comando
solto dão `?SINTAXE ERRO` (Capítulo 8). ^C quebra e ^S pausa na
leitura entre comandos, sem entregar `CHR$(3)`/`CHR$(19)` ao
programa; o espaço é devolvido como `" "` (em `FAST` sem efeito na
execução; em `SLOW`, a pausa breve é da leitura entre comandos). O
joystick entra como tecla pelo mesmo caminho, e a função vale
também com arquivos do pendrive abertos.

Exemplo (espera uma tecla; Q sai):

```basic
10 A$=INKEY$:IF A$="" THEN 10
20 IF A$="Q" THEN END
30 PRINT A$;:GOTO 10
```

### INT(x)

Maior inteiro menor ou igual a x. `INT(-2.5)` = -3. Não é truncamento
para negativos — para truncar em direção a zero, atribua a `AB%`/`AB!`
ou use `SGN(x)*INT(ABS(x))`.

Exemplo:

```basic
PRINT INT(2.9);INT(-2.5)
```

### INVERSE / NORMAL

Vídeo de texto invertido / normal.

Exemplo:

```basic
10 INVERSE:PRINT "INVERTIDO"
20 NORMAL:PRINT "NORMAL"
```

### KILL nome — NOVO

Apaga arquivo ou diretório vazio do pendrive (token `$E9`):
`KILL "ARQ.TXT"`, `KILL "/JOGOS"`. Literal ou expressão string,
sem curinga. Recusa arquivo aberto e o diretório corrente (código
6); diretório não vazio, código 8; erro não para, código em
`PEEK(241)`. Capítulo 14.

Exemplo: `KILL "VELHO.TXT":PRINT PEEK(240);PEEK(241)`.

### LEFT$(a$,n) / RIGHT$(a$,n) / MID$(a$,i[,n])

Pedaços de string, com clamp nas bordas; `MID$` é 1-based e `i ≤ 0`
dá `?PARAMETRO INVALIDO ERRO`. Capítulo 13.

Exemplo:

```basic
10 A$="ABCDE"
20 PRINT LEFT$(A$,2);RIGHT$(A$,2);MID$(A$,2,3)
```

### LEN(a$)

Comprimento da string. Literal acima de 255 caracteres dá `?FUNCAO INVALIDA ERRO`
— **CORRIGIDO** (antes o comprimento dava a volta).

Exemplo:

```basic
PRINT LEN("MC-1000")
```

### LET var=expr

Atribuição; `LET` é opcional. Conversões e erros no Capítulo 5
(`?ESTOURO NUMERICO ERRO` fora da faixa do inteiro, `?TIPO INCOMPATIVEL ERRO` tipo errado).

Exemplo:

```basic
10 LET A=40+2
20 PRINT A
```

### LIST [faixa] / LIST string — NOVO (filtro)

Numérico: lista o programa ou faixa (`LIST`, `LIST 50`,
`LIST 50-90`, `LIST 50-`, `LIST -90`) no `PR#` ativo; ^S pausa,
^C interrompe, tecla segurada não congela — **CORRIGIDO**. String
lista o diretório corrente do pendrive — `LIST ""`/
`LIST "*"`/`LIST "*.*"` tudo; filtro `*`/`?` por componente 8.3
sem caixa (`LIST "*.BAS"`, `LIST "PROG?.TXT"`, `LIST "JOGO*"`;
sem ponto, qualquer extensão; `"PROG."` só sem extensão); nome
exato sem curinga (`LIST "ARQ.TXT"`) é consulta silenciosa, sem
imprimir em nenhuma saída sob qualquer `PR#`. Literal ou
expressão. Contadores compartilhados: `PEEK(240)` entradas que
casaram (saturando em 255; `FRE(1)` reconta e grava, `FRE(5)`
lê), `PEEK(241)` código (0 ok, 2 nome exato não encontrado, 1 sem
pendrive) e o contador de bytes de 32 bits
(`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)`) com a soma dos
tamanhos. Preserva arquivos abertos, diretório corrente e `PR#`.
Padrão inválido literal dá `?SINTAXE ERRO`; em expressão, registra o
código. Capítulos 7 e 14.

Exemplo:

```basic
LIST 10-30
LIST "*.BAS" : REM exibe e conta
PRINT FRE(5)
LIST "ARQ.TXT" : REM silencio
PRINT FRE(5)
```

### LOAD "nome" | LOAD expr$ | LOAD nome / LOAD* matriz[,"nome"|,expr$] — NOVO (pendrive)

Com aspas e **`PR#5` ativo**: não opera — código 3 em `PEEK(241)`,
sem parar e sem tocar pendrive, arquivos ou programa (Capítulo 16).
Com aspas e **sem `PR#3`/`PR#4`/`PR#5`**: carrega o programa do pendrive
(diretório atual, fechando os dois arquivos sequenciais antes),
validando antes de apagar o atual; erro não para o BASIC e fica em
`PEEK(240)`/`PEEK(241)` (inexistente: 0/2); `LOAD "/NOME"` entra no
subdiretório `NOME` e `LOAD ".."` sobe ao pai. Com aspas e
**`PR#3`/`PR#4` ativo**: `LOAD "NOME"` abre o arquivo daquele `PR#`
para leitura (`INPUT` lê campos, `INPUT A$,n` lê bytes; `EXIT 3`/`EXIT 4`
fecha só o slot, `EXIT`/`EXIT 0` fecham os dois). `LOAD* AB,"ARQ.BIN"` carrega dados de matriz do pendrive,
fechando os dois arquivos antes. Sem
aspas: fita, pelo nome de até 5 caracteres — **CORRIGIDO:**
cabeçalho inválido rejeitado sem escrever memória, leitura com
timeout, paridade com retry, retorno com interrupções restauradas.
Capítulo 14.

Exemplo (programa do pendrive; nome por expressão também vale):

```basic
LOAD "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
```

### LOG(x)

Logaritmo natural. x ≤ 0: `?PARAMETRO INVALIDO ERRO`.

Exemplo:

```basic
PRINT LOG(10)
```

### MOVE origem,destino — NOVO

Move/renomeia arquivo no pendrive (token `$EC`):
`MOVE "ARQ.TXT","/JOGOS/ARQ.TXT"` e de volta
`MOVE "/JOGOS/ARQ.TXT","ARQ.TXT"`. Literal ou expressão string,
sem curinga. Destino existente nunca é sobrescrito (código 5);
exige `FRE(2)=0`; falha no meio apaga o destino parcial e preserva
a origem; erro não para, código em `PEEK(241)`. Capítulo 14.

Exemplo: `MOVE "ARQ.TXT","/JOGOS/ARQ.TXT":PRINT PEEK(240);PEEK(241)`.

### NEW

Apaga programa, variáveis, arrays e `DEF FN` e reinicia a
execução — idêntico nas três ROMs (token `$AC`, rotina `$D9A1`).
Não limpa tela/modo, não desativa `CLEAR2`/`COLUMN`/inteiros/pendrive e
preserva o teto de memória. Contraste: `CLEAR` preserva o
programa; `EXIT` fecha arquivo e, sem parâmetro sob
`PR#0`/`PR#1`/`PR#2`, faz warm reset preservando o programa.

Exemplo (modo direto; apaga programa e variáveis):

```basic
NEW
PRINT FRE(0)
```

### NEXT [var]

Fecha o `FOR`. Sem `FOR` correspondente: `?NEXT SEM FOR ERRO`.

Exemplo:

```basic
10 FOR I=1 TO 3:PRINT I;:NEXT I
```

### NORMAL

Ver `INVERSE`.

Exemplo:

```basic
10 INVERSE:PRINT "INV"
20 NORMAL:PRINT "NORMAL"
```

### NOT expr

Negação bit a bit (sobre inteiro de 16 bits convertido). `NOT 0` = -1,
`NOT -1` = 0. Com inteiro `AB%`/`AB!`, promove para float.

Exemplo:

```basic
PRINT NOT 0;NOT -1;1<2 AND 2<3
```

### ON expr GOTO linhas / ON expr GOSUB linhas

Desvio múltiplo: valor trunca; 0 ou acima da lista continua no comando
seguinte; negativo ou acima de 255: `?PARAMETRO INVALIDO ERRO`.

Exemplo:

```basic
10 A=2
20 ON A GOTO 100,200
30 END
100 PRINT "UM":END
200 PRINT "DOIS"
```


### OUT porta,valor — NOVO (portas -1/-2)

Escreve na porta de E/S. A porta é expressão truncada para zero.
Porta 0–255: como no original. **NOVO (grupo PL48):**
`OUT -1,valor` envia `trunc(valor) AND 255` pela RS-232 (timeout
não para o BASIC: `PEEK(724)` = 1; 0 quando envia) e
`OUT -2,valor` envia comando ao teclado PS/2 (`PEEK(724)`: 0 ok,
1 timeout, 2 sem ACK; a resposta fica no fluxo cru e o próximo
`INP(-2)` a descarta — a função 17 da mailbox a lê). Outra porta
negativa: `?PARAMETRO INVALIDO ERRO` (na A/original, qualquer porta negativa dá
`?PARAMETRO INVALIDO ERRO`). Capítulo 16; baud e funções avançadas no Apêndice F.

Exemplo (envia `A` pela serial e confere; teste de presença do
CH376S continua `OUT 9,6:OUT 8,87:PRINT INP(8)`, imprime 168):

```basic
10 OUT -1,65
20 PRINT "ENVIO: ";PEEK(724)
```

### PEEK(endereco)

Lê byte da memória. Endereço trunca em 16 bits. Úteis: **62
resultado do último `WAIT`** (0 condição, 1 timeout; Capítulo 16),
**240 resultado da última operação de pendrive e 241 código de erro de pendrive**
(0–8; Capítulo 14), 262 modo, 283 tecla, 285 tecla pressionada,
724 resultado da última operação serial/PS/2 ou da mailbox,
864 `FAST`/`SLOW` (Apêndice E).

Exemplo (resultado/código da última operação de pendrive e flag do bip):

```basic
10 LIST ""
20 PRINT PEEK(240);PEEK(241);PEEK(242);PEEK(243);PEEK(244)
```

### PLOT x,y [TO x,y ...] / PLOT TO x,y

Ponto e polilinha com a cor atual, coordenadas absolutas do modo.
Em `TEXT`: `?TIPO INCOMPATIVEL ERRO`; fora da faixa: `?PARAMETRO INVALIDO ERRO`. **CORRIGIDO:**
diagonal de 45° até x=255 termina.

Exemplo:

```basic
10 GR6:COLOR=3
20 PLOT 10,10 TO 117,10 TO 117,181
30 PLOT TO 10,181
40 GOTO 40
```

### POKE endereco,valor

Escreve byte na memória. Sem validação de faixa além do truncamento
de 16 bits — responsabilidade do programador.

Exemplo:

```basic
10 POKE 8192,65
20 PRINT PEEK(8192);CHR$(PEEK(8192))
```

### POS(expr)

Coluna atual de saída. O argumento é pseudo-parâmetro.

Exemplo:

```basic
PRINT "ABC";POS(0)
```

### PR#0 | PR#1 | PR#2 | PR#3 | PR#4 | PR#5 | PR#6 — NOVO (PR#3/PR#4/PR#5/PR#6)

Destino de `PRINT`/`LIST` numérico e fonte de `INPUT`: `PR#0` tela;
`PR#1` impressora; `PR#2` tela + impressora; `PR#3` arquivo do pendrive 1 e
`PR#4` arquivo do pendrive 2 (`SAVE "NOME"` abre o arquivo daquele `PR#` para
saída, `PRINT`/`LIST` numérico gravam, `LOAD "NOME"` abre para
leitura, `INPUT` lê; `EXIT 3`/`EXIT 4` fecha só o slot, `EXIT`/`EXIT 0`
os dois); `PR#5` serial
RS-232 (`PRINT`/`LIST` numérico enviam, `INPUT` lê campos e
`INPUT A$,n` lê bytes; init 9600 8N1 na primeira ativação,
preservando baud configurado; `EXIT` fecha os dois arquivos e volta
ao `PR#0`, `EXIT 0` fecha os dois mantendo a serial;
`SAVE`/`LOAD` de nome não operam, código 3); `PR#6` comunicação
pela porta PS/2 sem teclado detectado (com teclado, funciona como
o teclado do MC-1000 e o `PR#6` responde
`?RECURSO INDISPONIVEL ERRO`).
`PR#0`/`PR#1`/`PR#2`/`PR#5` não fecham arquivo nenhum. Acima de 6:
`?PARAMETRO INVALIDO ERRO`. `PR#3`/`PR#4`/`PR#5` persistem após o prompt;
`PR#1`/`PR#2` voltam à tela no prompt; warm volta ao `PR#0`.
**CORRIGIDO:** impressora ausente não trava mais (timeout ~1,4 s).

Capítulos 14 e 16.

Exemplo (arquivo sequencial no pendrive e serial; `PR#1`/`PR#2` são a impressora):

```basic
10 PR#3
20 SAVE "LOG.TXT"
30 PRINT "LINHA NO ARQUIVO"
40 EXIT
50 PR#5:PRINT "LINHA NA SERIAL"
60 EXIT
70 PR#0:PRINT "PRONTO"
```

### PRINT [lista]

Imprime expressões/strings com separadores `;` e `,` (campo de 14),
cláusulas `TAB(n)`/`SPC(n)`/`VTAB(n)`; `PRINT` vazio imprime linha
em branco. Em modo gráfico, com o texto ativado por `COLUMN`/`GR6`,
escreve na grade legível sobre o desenho. `VTAB` **CORRIGIDO**; `TAB(0)` dá `?PARAMETRO INVALIDO ERRO`. Destino pelo
`PR#`: tela, impressora, ambos, — **NOVO** — o arquivo sequencial
do `PR#3`/`PR#4` ativo com `SAVE "NOME"` aberto, ou a serial do
`PR#5`, com a mesma formatação, byte a byte como iria para a tela;
sem arquivo de saída aberto no `PR#3`/`PR#4`, não para o BASIC
(código 3 em `PEEK(241)`); timeout de envio na serial também não
para (byte descartado, código 7). Capítulos 14 e 16.

Exemplo:

```basic
10 PRINT "OLA";42,3.5
20 PRINT "";TAB(5);"COLUNA 5"
```

### PUT$(w$,x,y,m,n) — NOVO

Escreve a string `w$` (expressão string completa) na tela (token
`$EE`), coordenadas de byte como no `INPUT$`: coluna 0–31, linha
0–191, teto de 255 bytes (acima, `?FUNCAO INVALIDA ERRO`). Só após
`COLUMN`/`GR6`. Capítulo 12.

Exemplo:

```basic
10 GR6:PUT$("OLA",0,0,3,1)
```

### READ var[,var...]

Lê constantes dos `DATA` na ordem. Fim dos dados: `?SEM DADOS ERRO`.
`READ AB!` é exato.

Exemplo:

```basic
10 READ A,B:PRINT A+B
20 DATA 40,2
```

### REM comentario

Comentário até o fim da linha; aparece no `LIST`, não executa.

Exemplo:

```basic
10 REM ESTA LINHA E COMENTARIO
20 PRINT "EXECUTA"
```

### RENAME velho,novo — NOVO

Renomeia no mesmo diretório do pendrive (token `$EA`):
`RENAME "VELHO.TXT","NOVO.TXT"`, `RENAME "/DIR/A.TXT","/DIR/B.TXT"`.
Literal ou expressão string, sem curinga. Destino existente nunca
é sobrescrito (código 5); recusa arquivo aberto (código 6); entre
diretórios diferentes, código 8 (use `MOVE`); erro não para,
código em `PEEK(241)`. Capítulo 14.

Exemplo: `RENAME "VELHO.TXT","NOVO.TXT":PRINT PEEK(240);PEEK(241)`.

### RESTORE [linha]

Reposiciona a leitura de `DATA` no início (ou na linha dada).

Exemplo:

```basic
10 READ A:PRINT A
20 RESTORE:READ B:PRINT B
30 DATA 42
```

### RETURN

Retorno de `GOSUB`. Sem `GOSUB`: `?RETURN SEM GOSUB ERRO`.

Exemplo:

```basic
10 GOSUB 100:PRINT "VOLTOU":END
100 PRINT "SUB":RETURN
```

### RND(x)

Aleatório em [0,1): x > 0 próximo, x < 0 ressemeia/repete, `RND(0)`
repete o último (`.811635` se nenhum).

Exemplo:

```basic
10 FOR I=1 TO 3:PRINT INT(RND(1)*6)+1;:NEXT
```

### RUN [linha]

Executa o programa (do início ou da linha dada), limpando variáveis.

Exemplo (modo direto):

```basic
10 PRINT "OLA"
RUN
RUN 10
```

### SAVE "nome" | SAVE expr$ | SAVE nome / SAVE* matriz[,"nome"|,expr$] — NOVO (pendrive)

Com aspas e **`PR#5` ativo**: não opera — código 3 em `PEEK(241)`,
sem parar e sem tocar pendrive, arquivos ou programa (Capítulo 16).
Com aspas e **sem `PR#3`/`PR#4`/`PR#5`**: grava o programa no pendrive
(diretório atual, fechando os dois arquivos sequenciais antes); erro
não para o BASIC e fica em `PEEK(240)`/`PEEK(241)`;
`SAVE "/NOME"` cria subdiretório no atual, sem entrar. Com aspas e
**`PR#3`/`PR#4` ativo**: `SAVE "NOME"` cria/trunca o arquivo daquele
`PR#` e o deixa aberto para saída (`PRINT`/`LIST` numérico gravam;
`EXIT 3`/`EXIT 4` fecha só o slot). `SAVE* AB,"ARQ.BIN"` grava dados de matriz no
pendrive, fechando os dois arquivos antes. Sem aspas: fita, nome de até
5 caracteres — **CORRIGIDO:** faixa inválida rejeitada, retorno com
interrupções restauradas. `SAVE`/`LOAD` consomem o resto da linha.
Capítulo 14.

Exemplo (programa no pendrive; nome por expressão também vale):

```basic
10 A$="MEUPROG.BAS"
20 SAVE A$
30 PRINT PEEK(240);PEEK(241)
```

### SET x,y

Redefine a origem gráfica para (x,y).

Exemplo:

```basic
10 GR6:COLOR=3:SET 64,96
20 DRAW 30,0
30 GOTO 30
```

### SGN(x)

Sinal de x: -1, 0 ou 1.

Exemplo:

```basic
PRINT SGN(-9);SGN(0);SGN(9)
```

### SIN(x) / COS(x) / TAN(x)

Trigonométricas em radianos, precisão ~1e-6. `TAN` perto de π/2 pode
dar `?DIVISAO POR ZERO ERRO`.

Exemplo:

```basic
PRINT SIN(0);COS(0);TAN(0)
```

### SOUND nota,duracao,canal

Toca nota (código da tabela de 96 notas), duração 0–255, canal 1–3.
Fora da faixa: `?PARAMETRO INVALIDO ERRO`. **CORRIGIDO:** não trava mais sem
interrupções (nota descartada) e a espera tem teto.

Exemplo:

```basic
10 TEMPO 150,2,1
20 SOUND 87,15,1
```

### SPC(n) / TAB(n) / VTAB(n)

Cláusulas do `PRINT`: espaços, coluna (1-based), linha. `VTAB`
**CORRIGIDO**. Capítulo 17.

Exemplo:

```basic
10 PRINT "A";SPC(3);"B"
20 PRINT "";TAB(10);"COLUNA 10"
30 PRINT "";VTAB(2);"LINHA 2"
```

### SQR(x)

Raiz quadrada — é `SQR`, não `SQRT`. x < 0: `?PARAMETRO INVALIDO ERRO`.

Exemplo:

```basic
PRINT SQR(144)
```

### STEP

Cláusula do `FOR`: passo do laço. Com variável inteira, use passo
inteiro.

Exemplo:

```basic
10 FOR I=10 TO 0 STEP -5:PRINT I;:NEXT
```

### STOP

Pausa com `PAUSA EM n`; retoma com `CONT`.

Exemplo (retome com `CONT`):

```basic
10 PRINT "ANTES"
20 STOP
30 PRINT "DEPOIS"
```

### STR$(x)

Número como string, no formato do `PRINT`. Exato para `AB!`:
`STR$(AB!)` com `AB!=2000000000` devolve `"2000000000"`.

Exemplo:

```basic
10 A$=STR$(42)
20 PRINT A$;LEN(A$)
```

### TEMPO envelope,compasso,canal

Envelope 0–255, compasso 0–3, canal 1–3. Fora da faixa: `?PARAMETRO INVALIDO ERRO`.
Uma vez por canal, salvo redefinir compasso.

Exemplo:

```basic
10 TEMPO 100,2,1
20 SOUND 80,5,1
```

### TEXT

Volta ao modo texto 32×16.

Exemplo:

```basic
10 GR6:COLOR=3:CIRCLE 64,96,40
20 FOR I=1 TO 500:NEXT
30 TEXT:PRINT "VOLTEI"
```

### THEN

Cláusula do `IF`: `IF cond THEN linha|comando`.

Exemplo:

```basic
10 A=1
20 IF A=1 THEN PRINT "UM"
```

### TLOAD ["nome"] — NOVO (pendrive)

Com aspas: carrega bloco binário do pendrive, fechando os dois
arquivos sequenciais antes, exige cabeçalho com início `$0100`,
valida tamanho, não sobrescreve o driver e executa em `$0200`, modo
de jogo (262 = 0); inexistente não para o BASIC (código 2 em
`PEEK(241)`). Sem aspas: fita, como sempre — **CORRIGIDO:**
validação/timeout de cassete e entrada com interrupções ligadas.
Capítulo 14.

Exemplo (carrega e executa o bloco; não volta ao BASIC):

```basic
TLOAD "JOGO.BIN"
```

### TO

Cláusula do `FOR` e do `PLOT` (polilinha).

Exemplo:

```basic
10 FOR I=1 TO 3:PRINT I;:NEXT
20 GR:COLOR=3:PLOT 0,0 TO 127,63
30 GOTO 30
```

### TRON / TROF

Rastreio de linhas `[n]` ligado/desligado.

Exemplo (modo direto, com programa já digitado):

```basic
10 PRINT "A"
20 PRINT "B"
TRON
RUN
TROF
```

### TSAVE "nome",endereco,tamanho — NOVO

Grava bloco binário no pendrive (token `$E7`; fecha os dois
arquivos sequenciais antes). O nome é literal 8.3 entre aspas, sem
expressão string; endereço e tamanho são expressões numéricas:
`TSAVE "BLOCO.BIN",A+16,N*16`. Grava cabeçalho início/fim + dados,
compatível com `TLOAD "nome"` se o endereço for `$0100`. Tamanho
zero ou fim acima de `$BFFF`: `?PARAMETRO INVALIDO ERRO`. Encerra a linha: `:` após
os argumentos dá `?SINTAXE ERRO`. Resultado em
`PEEK(240)`/`PEEK(241)`. Capítulo 14.

Exemplo (nome literal entre aspas; endereço e tamanho são expressões):

```basic
10 A=8192:N=16
20 FOR I=0 TO N-1:POKE A+I,I:NEXT
30 TSAVE "BLOCO.BIN",A,N
40 PRINT PEEK(240);PEEK(241)
```

### UNDRAW dx,dy / UNPLOT ...

Apagam linha relativa / ponto e polilinha. Mesmas regras de
`DRAW`/`PLOT`, inclusive a diagonal corrigida.

Exemplo:

```basic
10 GR6:COLOR=3
20 PLOT 10,10 TO 100,100
30 UNPLOT 10,10 TO 100,100
40 SET 10,10:DRAW 50,0:UNDRAW 50,0
50 TEXT:PRINT "APAGOU"
```

### USR(x)

Chama rotina de máquina pelo vetor em RAM (`$0303`); sem vetor,
`?PARAMETRO INVALIDO ERRO`. Livre para o usuário também nos modos de texto
`COLUMN`: escreve-se com `PRINT`.

Exemplo (vetor em 771 apontando para um `RET` em 8192; mailbox da PL48 no Apêndice F):

```basic
10 POKE 8192,201
20 POKE 771,0:POKE 772,32
30 PRINT USR(0)
```

### VAL(a$)

Número lido do início da string; para no primeiro caractere inválido.
Exato para inteiro de 32 bits: `VAL("2000000000")` não perde dígito.
Expoente absurdo: `?ESTOURO NUMERICO ERRO` — **CORRIGIDO** (antes dava a volta).

Exemplo:

```basic
PRINT VAL("12A");VAL("ABC")
```

### VTAB(n)

Cláusula do `PRINT`: linha 0–15 (32 colunas) ou 0–23 (80), coluna
preservada. **CORRIGIDO**: antes jogava o cursor para fora da VRAM.

Exemplo:

```basic
PRINT "";VTAB(2);"LINHA 2"
```


### WAIT porta,mascara[,xor[,tempo]] — NOVO (timeout e portas -1/-2)

Espera `((byte XOR xor) AND mascara) <> 0` na porta (expressão
truncada para zero; `xor` omitido vale 0). Sem tempo, idêntico ao
original: espera para sempre. **NOVO (grupo PL48):** `tempo` é
float em segundos, resolução de 0,01 s truncada, máximo 655,35;
negativo ou maior dá `?PARAMETRO INVALIDO ERRO`, string dá `?TIPO INCOMPATIVEL ERRO`, lixo após o
tempo dá `?SINTAXE ERRO`, e o tempo exige o `xor` explícito
(`WAIT p,m,0,tempo`). Tempo zero testa uma vez, sem esperar. O
resultado fica em `PEEK(62)` em toda saída: 0 = condição,
1 = timeout (boot frio zera; reset quente/`DEBUG` preservam;
`PEEK(63)` é scratch, não use). Nas portas -1 (RS-232) e -2 (PS/2)
o `WAIT` espera disponibilidade **sem consumir**: pseudo-byte
`$FF` se há dado/tecla, `$00` se não há, com máscara/xor aplicados
como sempre — `WAIT -1,1,0,2` espera byte serial,
`WAIT -2,1,0,5` espera tecla, `WAIT -1,1,1,0.1` espera ausência e
máscara 0 só sai por timeout. Outra porta negativa: `?PARAMETRO INVALIDO ERRO`.
Na A/original não há timeout nem portas negativas. Capítulo 16.

Exemplo (espera tecla PS/2 por até 5 s e lê; pronta da Centronics
com timeout é `WAIT 12,64,0,2`):

```basic
10 WAIT -2,1,0,5
20 IF PEEK(62)=1 THEN PRINT "SEM TECLA":END
30 K=INP(-2):IF K=-1 THEN 10
40 PRINT "TECLA: ";K
```

### WIDTH n — CORRIGIDO

Largura da linha de saída, validada de 1 até a largura da tela; fora
disso, `?PARAMETRO INVALIDO ERRO`. Antes qualquer valor era aceito e quebrava a
tabulação.

Exemplo:

```basic
10 WIDTH 20:PRINT "LINHA CURTA"
20 WIDTH 32:PRINT "NORMAL"
```

## Apêndice A — Mensagens de erro

Formato: `?NOME ERRO` em modo direto, `?NOME ERRO EM n` em programa,
onde `NOME` é o nome do erro por extenso em português e `n` a linha.
Os códigos internos de erro não mudam: só o texto impresso é o nome,
no lugar do código de duas letras das ROMs A e T. A tabela abaixo é
a tabela real da ROM (19 erros), com o código interno, o nome
impresso e as causas típicas.

| Código | Nome impresso | Causas típicas |
|---|---|---|
| NF | NEXT SEM FOR | `NEXT` solto; variável de `FOR` reusada em laço interno |
| SN | SINTAXE | comando malformado; lixo após o tempo do `WAIT`; `AB%` antes do `CLEAR2`; nome começando com palavra reservada |
| RG | RETURN SEM GOSUB | `RETURN` solto ou caindo em sub-rotina |
| FD | SEM DADOS | `READ` além do último `DATA` |
| PI | PARAMETRO INVALIDO | coordenada/cor/canal fora da faixa; `SQR`/`LOG` fora do domínio; `WIDTH` fora da tela; `TAB(0)`; `USR` sem vetor; `PR#` acima de 6; `TSAVE` com tamanho/endereço fora da faixa; porta negativa outra que -1/-2; tempo do `WAIT` negativo ou acima de 655,35 |
| SE | ESTOURO NUMERICO | float acima de ~1,7×10³⁸; `1E256`; inteiro fora da faixa ou `+`/`-` estourando |
| FM | SEM MEMORIA | programa/array/recursão grandes demais |
| LI | LINHA INEXISTENTE | `GOTO`/`GOSUB`/`RUN`/`RESTORE` para linha que não existe |
| II | INDICE FORA DA FAIXA | acesso além do `DIM` |
| MR | ARRAY REDIMENSIONADO | `DIM` repetido no mesmo array |
| DZ | DIVISAO POR ZERO | inclusive `0/0` e `0^-1` |
| DI | SO EM PROGRAMA | `INPUT` de teclado/`DEF FN` em modo direto (o `INPUT` de arquivo com `PR#3`/`PR#4` e o da serial com `PR#5` funcionam direto) |
| TI | TIPO INCOMPATIVEL | string em variável numérica e vice-versa; tempo do `WAIT` em string; `PLOT`/`CIRCLE` em `TEXT`; comandos gráficos dentro dos modos de texto `COLUMN` |
| FC | FUNCAO INVALIDA | literal de string acima de 255; raio de `CIRCLE` fora de 0–127; `INPUT$`/`PUT$` antes de `COLUMN`/`GR6` ou com área acima de 255 bytes |
| CL | STRING LONGA | concatenação acima de 255 caracteres |
| CC | STRING COMPLEXA | temporários de string esgotados numa expressão só |
| NC | NAO PODE CONTINUAR | `CONT` sem pausa válida |
| FI | RECURSO INDISPONIVEL | recurso ocupado ou indisponível (ex.: `PR#6` com teclado PS/2 detectado; grupo PL48 sem a placa) |
| FO | FALTA OPERANDO | expressão ou comando incompleto |

Exemplos:

```
PRINT 1/0
?DIVISAO POR ZERO ERRO

10 PRINT 1/0
RUN
?DIVISAO POR ZERO ERRO EM 10
```

Mensagens que não são erro: `OK` (prompt), `PAUSA EM n` (`STOP`/^C),
`?REENTRE DADOS` (dado inválido no `INPUT`, pede de novo),
`?IGNOROU EXTRA` (dado sobrando no `INPUT`) e
`REBOBINE A FITA E / REAPERTE O BOTAO PLAY` (cassete pedindo a fita).

## Apêndice B — Palavras reservadas

São 112 palavras-chave tokenizadas: as 96 originais, na mesma
tabela e com os mesmos tokens (`$80`–`$DF`), mais 16 novas
(`$E0`–`$EF`), as mesmas nas ROMs A, B e C. Nome de variável não pode começar com nenhuma
delas — inclusive as novas, em nenhum tipo (`BEEP=5`, `CIRCLE=5`,
`TSAVE=5`, `KILL=5` dão `?SINTAXE ERRO`, e `INKEY$` é função reservada).
Programas antigos tokenizam idênticos.

Comandos originais (54): `END FOR NEXT DATA EXIT INPUT DIM READ LET
GOTO RUN IF RESTORE GOSUB RETURN REM STOP OUT ON HOME WAIT DEF POKE
PRINT PR# SOUND GR HGR COLOR TEXT PLOT TRO UNPLOT SET CALL DRAW
UNDRAW TEMPO WIDTH CONT LIST CLEAR LOAD SAVE NEW TLOAD COLUMN AUTO
FAST SLOW EDIT INVERSE NORMAL DEBUG`.

Cláusulas e operadores originais (18): `TAB( TO FN SPC( THEN NOT STEP
VTAB( + - * / ^ AND OR > = <`.

Funções originais (24): `SGN INT ABS USR FRE INP POS SQR RND LOG EXP
COS SIN TAN ATN PEEK LEN STR$ VAL ASC CHR$ LEFT$ RIGHT$ MID$`.

**NOVO — 16 palavras com token próprio:**

| Token | Palavra | Uso |
|---|---|---|
| `$E0` | `CIRCLE` | `CIRCLE X,Y,R`, sem parênteses |
| `$E1` | `BEEP` | liga o bip de tecla |
| `$E2` | `NOBEEP` | desliga o bip de tecla |
| `$E3` | `GR6` | modo gráfico 128×192 em 4 cores |
| `$E4` | `COLOR2` | `COLOR2=n`, segunda paleta |
| `$E5` | `HGR2` | alta resolução preto/verde |
| `$E6` | `CLEAR2` | ativa os inteiros exatos |
| `$E7` | `TSAVE` | `TSAVE "NOME",endereço,tamanho` no pendrive |
| `$E8` | `INKEY$` | função de string sem parênteses: tecla sem bloquear (Capítulo 8) |
| `$E9` | `KILL` | apaga arquivo/diretório vazio do pendrive (Capítulo 14) |
| `$EA` | `RENAME` | renomeia no mesmo diretório do pendrive |
| `$EB` | `COPY` | copia arquivo no pendrive |
| `$EC` | `MOVE` | move/renomeia arquivo no pendrive |
| `$ED` | `INPUT$` | `INPUT$(X,Y,M,N)` lê área da tela (bytes, teto 255; após `COLUMN`/`GR6`) |
| `$EE` | `PUT$` | `PUT$(W$,X,Y,M,N)` escreve string na tela (idem) |
| `$EF` | `FORMAT` | formata o pendrive, FAT12/16/32 até 32 GiB (Capítulo 14) |

A palavra nova é uma só, colada: `GR 6`, `HGR 2`, `COLOR 2=1` e
`CLEAR 2` (com espaço) são os comandos originais com argumento.
Colado a dígito, o dígito é argumento do comando novo:
`CLEAR25` é `CLEAR2` com argumento 5. `TRON`/`TROF` são o token
`TRO` seguido de `N`/`F`. Sem token próprio, mas parte da sintaxe:
`PR#3`/`PR#4` como dispositivos de arquivo, `PR#5` como
dispositivo serial, `PR#6` como comunicação PS/2 sem teclado, `INPUT A$,n` com
quantidade, nome por expressão string em `SAVE`/`LOAD`, os
sufixos de tipo `%` e `!`, as portas -1/-2 de `INP`/`OUT`/`WAIT`,
o tempo do `WAIT` (Capítulo 16), o parâmetro do `EXIT [N]`, os
valores 1–5 do `FRE` e o filtro do `LIST` string (Capítulos 14 e
15). Não existem nesta ROM: `ELSE`, `SCRN`, `SQRT` (é `SQR`), `?`
para `PRINT` e `EXISTS` (a consulta de nome exato do `LIST` faz
esse papel).

## Apêndice C — Compatibilidade

### Programas antigos nesta ROM

- Programa BASIC sem recursos novos: saída idêntica à ROM original nos
  casos conferidos, exceto onde o comportamento antigo era defeito —
  tecla segurada não congela, diagonal até x=255 termina, `SLOW`/
  `VTAB`/controles funcionam, `1E256` erra, `INPUT` pede o dado de
  novo, scroll limpa a última linha, cassete valida e tem timeout,
  `SOUND` não trava, `WIDTH` valida, impressora tem timeout.
- Mudanças de semântica assumidas: `EXIT`/warm preserva o programa e
  volta a 32 colunas/`PR#0`/`FAST` limpando variáveis; `WIDTH` maior
  que a tela não é mais aceito; fita inválida gira no retry com
  mensagem em vez de corromper memória; jogo via `TLOAD` entra com
  interrupções ligadas.
- **Hook JOB do Ensjo: remover.** Ele espera o padrão antigo de
  chamada (`CALL` bloqueante) e é incompatível com o conserto nativo;
  o `INKEY$` da ROM (e `PEEK(285)`/`PEEK(283)`, sua base) faz o
  mesmo papel sem hook.
- Programa com recursos novos (`GR6`, `CIRCLE X,Y,R`, `BEEP`/
  `NOBEEP`, `INKEY$`, `INPUT$`/`PUT$`, `AB%`/`AB!`, arquivos do
  pendrive, `FORMAT`, `PR#5`/`PR#6`, portas -1/-2 de
  `INP`/`OUT`/`WAIT` e timeout do `WAIT` etc.) usa as mesmas
  instruções nas ROMs A, B e C — mesmos tokens `$E0`–`$EF`, sintaxe e
  semântica —, com limitações só de hardware: sem o hardware de
  armazenamento ou de E/S da PL48, a instrução é reconhecida e falha
  pela limitação (na C, o grupo PL48 responde
  `?RECURSO INDISPONIVEL ERRO`), não como erro de sintaxe. Na ROM
  original os tokens novos não existem e as linhas que os usam não
  rodam. As mensagens de erro desta ROM imprimem o nome por extenso
  em português; nas ROMs A e T, o código de duas letras — os códigos
  internos são os mesmos. Fitas antigas, `LOAD`/`SAVE`/`TLOAD`,
  Freeway e H.E.R.O. continuam compatíveis.
- Código de máquina: tabela de saltos `$C000` (33 vetores, mesmos
  endereços nas ROMs; só o destino do `$C003` difere), variáveis de
  sistema, tabela original de 96 palavras e formatos preservados;
  os 16 tokens novos ocupam `$E0`–`$EF`. Os 6 vetores avulsos
  (`$CCB7`, `$D48F`, `$D4D9`, `$DB39`, `$F8A4`, `$FCFD`) são
  extensão nos mesmos endereços — programa que os usa não roda na
  original — e o `B_EXT` em `$C14E` é só da B, com detecção pela
  assinatura `CD A5 FF … C9` (Capítulo 18). Residente, gate de troca
  de banco e bootstrap do armazenamento reutilizam código morto
  comprovado: chamar diretamente endereços internos de código morto
  pode quebrar. Todos os comandos BASIC estão presentes; o `DEBUG`
  é integral no banco 0, E/S, tokens novos, despachante `B_EXT` e
  bootstrap do armazenamento moram no banco 1, driver de pendrive +
  texto `COLUMN`/`INPUT$`/`PUT$` no banco 2 e inteiros
  `CLEAR2`/32 bits no banco 3, com o bloco comum `$FF9F`–`$FFFF`
  idêntico nos bancos e os bancos 4–31 de reserva segura. Escrever
  direto na porta `$0A` fora do gate troca a ROM debaixo do código
  em execução; quem trocar de banco por `OUT $0A` direto tem de
  voltar ao banco 0 antes de chamar qualquer rotina da ROM.
- Com inteiros ativos, `POKE` nos vetores `$0070`–`$00CB` ou no
  estado de sistema `$006B`–`$006F`/`$019B`–`$01FA` pode quebrar
  inteiros, texto ou pendrive.
- Pendrive: erro de operação não para o BASIC (resultado em
  `PEEK(240)`/`PEEK(241)`, contador de bytes de 32 bits em
  `PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)`); operação de pendrive
  não sequencial fecha os dois arquivos sequenciais antes, exceto
  `LIST` string, `FRE(1)`/`FRE(3)`/`FRE(4)`, `KILL`/`RENAME` e
  `CLEAR2`/`COLUMN`, que preservam os abertos.

### Esta ROM, em resumo

Imagem única `pl48-rom-b-512k.bin` (512 KiB, 32 bancos de 16 KiB na
flash SST39SF040, CRC32 `81496283`, cristal UART de 11,0592 MHz; por
banco: 0 `149438af`, 1 `99fbf192`, 2 `304fe815`, 3 `1a076367`,
4–31 reserva segura): banco 0 principal com `DEBUG` integral e os 6
vetores avulsos, banco 1 E/S Centronics/RS-232/PS/2 + tokens novos
`$E0`–`$EF` + despachante `B_EXT` + bootstrap do armazenamento,
banco 2 driver de pendrive + texto `COLUMN`/`INPUT$`/`PUT$` e banco
3 inteiros `CLEAR2`/32 bits, com o bloco comum `$FF9F`–`$FFFF`
idêntico nos bancos e livres de 9.326/1.640/12.770 bytes nos bancos
1/2/3. Latch de banco de 5 bits na porta `$0A` (0–31, reset no
banco 0).
Com a PL48 conectada são sempre 48 KiB de RAM, banner
`MC-1000B CCE COLOR COMPUTER` e `47386 BYTES`; `FRE(0)` sem programa
vale 47.382 no boot/`COLUMN`/pendrive e 47.370 com `CLEAR2`;
`PEEK(256)` = 57 (payloads tipos 1/2/3 residentes). Pendrive por
`PR#3`/`PR#4` (dois arquivos sequenciais, `INPUT A$,n`), programa,
matriz e binário com aspas, `TSAVE`, subdiretórios,
`KILL`/`RENAME`/`COPY`/`MOVE`, `FORMAT` real FAT12/16/32 até
32 GiB, `LIST` com filtro e nome exato silencioso,
`FRE(1)`–`FRE(5)`, `EXIT [N]` e resultado/contadores em
`PEEK(240)`/`PEEK(241)` e no contador de bytes de 32 bits
`PEEK(242)`/`PEEK(243)`/`PEEK(469)`/`PEEK(470)`; o pendrive guarda
só arquivos do usuário, e `CLEAR2`/`COLUMN` ativam de imediato,
direto da ROM. RS-232 como dispositivo `PR#5`
(`PRINT`/`LIST`/`INPUT`), PS/2 em dois modos com `PR#6`, RS-232 e
PS/2 por `INP`/`OUT` -1/-2 e `WAIT` com timeout em segundos
(resultado em `PEEK(62)`), Capítulo 16; mailbox como acesso
avançado, Apêndice F. Erros por extenso em português
(`?NOME ERRO EM n`, Apêndice A); `FAST` com teclado rareado 1 em 8
e espaço sem efeito, `SLOW` com leitura a cada comando e pausa
breve do espaço, `PEEK(864)` (Capítulo 8).

## Apêndice D — As 25 correções, uma a uma

Resumo para o programador; o registro técnico completo (endereços
e patches) está nos documentos da ROM. “Antes” é a ROM original.

| # | Correção | Antes → agora |
|---:|---|---|
| 1 | Tecla segurada | congelava o BASIC/LIST → não congela; `INKEY$` novo lê a tecla sem bloquear e fresco; ^C quebra, ^S pausa; em `FAST` leitura rareada 1 em 8 e espaço sem efeito, em `SLOW` leitura a cada comando e pausa breve do espaço |
| 2 | Diagonal `PLOT` 45° até x=255 | laço infinito → termina, nos dois sentidos |
| 3 | `SLOW` | caía no `SET` e dava erro → leitura a cada comando e pausa breve do espaço (flag 864 = 1); `FAST` rareia 1 em 8, espaço sem efeito (flag 0) |
| 4 | `VTAB(n)` | cursor fora da VRAM → linha certa, coluna preservada, 32/80 colunas |
| 5 | `CHR$(12)` e ^H/^J/^K/^L | cursor não avançava na tela → avança; última célula bipa e fica |
| 6 | `CHR$(127)` DEL | impresso como caractere → apaga uma célula à esquerda e recua uma |
| 7 | `ESC =` posicionar | uma linha abaixo em 32 colunas → linha/coluna certas, codificação crua e +32 |
| 8 | `JSTICK` (código de máquina) | desvio para o meio da varredura → todas as teclas retornam; colisões S/C e L/;/M mantidas como sinônimos |
| 9 | Cassete sem validação | cabeçalho inválido carregava ~64 KiB sobre tudo → rejeitado sem escrever; paridade com retry |
| 10 | Leitura de fita sem timeout | esperava para sempre → timeout ~3,9 s/fase, limites de pulso, mensagem e retry |
| 11 | Scroll | última linha recebia lixo de além da VRAM → copia certo e limpa a última linha |
| 12 | Expoente de número | `1E256` = 1 → `?ESTOURO NUMERICO ERRO`; `1E-999` = 0; cancelamento legítimo exato |
| 13 | Literal de string > 255 | comprimento dava a volta (`LEN` 256 = 0) → `?FUNCAO INVALIDA ERRO` |
| 14 | `INPUT` dado inválido | `?SINTAXE ERRO` → `?REENTRE DADOS` e pede de novo |
| 15 | `SAVE`/`LOAD`/`TLOAD` | retornavam com interrupções desligadas → restauram; jogo entra com `EI` |
| 16 | Bip/leitura do AY | religavam interrupções sem avisar → preservam o estado do chamador |
| 17 | IRQ de música × AY | monopolizava o chip → restaura direção das portas combinada aos tons |
| 18 | Varredura de teclado × AY | assumia direção deixada por outro → configura a própria direção |
| 19 | Bip × AY | destruía registradores/sombra → salva e restaura |
| 20 | Shape/placar/record (código de máquina) | sem limite de VRAM/valor/ponteiro → limites conferidos, fora não escreve |
| 21 | `SOUND` sem IRQ | travava esperando o canal → descarta a nota; com IRQ, espera com teto ~7,3 s |
| 22 | `WIDTH` | qualquer valor aceito, quebrava tabulação → valida 1..largura da tela, fora `?PARAMETRO INVALIDO ERRO` |
| 23 | Inicialização fria | estado parcial (placar/record/tecla aleatórios com RAM suja) → página de sistema zerada, boot limpo |
| 24 | Warm reset/`EXIT` | não restaurava estado e apagava o programa → restaura tudo e preserva o programa |
| 25 | Impressora | espera infinita sem impressora → timeout ~1,4 s |

Não corrigido, de propósito: colisões de bit do `JSTICK` (sinônimos
intencionais); registrador selecionado do AY ao sair da IRQ (latch não
legível no hardware); fase do envelope após o bip (reescrever redispara
o envelope); resíduo de coluna do `PRINT` após `CHR$(12)`/DEL/`ESC`/
`VTAB` (Capítulo 7).

## Apêndice E — Variáveis de sistema úteis

Endereços decimais para `PEEK`/`POKE` (hexadecimal entre parênteses).
Só os que o programador BASIC tem motivo para tocar; o restante da
página `$0100`–`$01FF` é estado interno.

| Endereço | Uso |
|---:|---|
| 62 (`$003E`) | resultado do último `WAIT`: 0 = condição atendida, 1 = timeout; gravado em toda saída do `WAIT`, zerado no boot frio, preservado em reset quente/`DEBUG` (Capítulo 16) |
| 63 (`$003F`) | área de trabalho (scratch) do `WAIT` com tempo. Não use |
| 240 (`$00F0`) | resultado/contador único de arquivos: 1 sucesso, 0 falha/não encontrado/timeout; no `LIST` string, entradas que casaram (saturando em 255) ou 1/0 do nome exato; `FRE(1)` grava e `FRE(5)` lê; no `INPUT A$,n`, bytes lidos (Capítulos 14 e 16) |
| 241 (`$00F1`) | código de erro de pendrive/serial `PR#5` 0–8 (Capítulos 14 e 16) |
| 256 (`$0100`) | flag dos payloads numerados, 2 bits por tipo (1 inteiros, 2 gráficos/texto, 3 arquivos/pendrive); nesta ROM vale 57, tudo residente (Capítulo 15) |
| 257 (`$0101`) | flag interno do tipo 2 ativado por `COLUMN`/`GR6`: 0/1 |
| 242 (`$00F2`) / 243 (`$00F3`) | contador de bytes de 32 bits compartilhado, 16 bits baixos (leitura, soma/tamanho do `LIST`, bytes livres do `FRE(3)`, tamanho de `COPY`/`MOVE`) |
| 469 (`$01D5`) / 470 (`$01D6`) | contador de bytes, 16 bits altos — total = `PEEK(242)+256*PEEK(243)+65536*(PEEK(469)+256*PEEK(470))` |
| 244 (`$00F4`) | flag do bip de tecla: 1 = ligado (`BEEP`), 0 = desligado (`NOBEEP`) |
| 262 (`$0106`) | flag de modo: 255 = BASIC, 0 = jogo, 1 = carregando. Não use `POKE` como atalho (Capítulo 15) |
| 283 (`$011B`) | `KEY0`: código da última tecla detectada (base do `INKEY$`, Capítulo 8) |
| 284 (`$011C`) | cópia de `KEY0` consumida pela varredura |
| 285 (`$011D`) | em BASIC: ≠ 0 se há tecla pressionada na última checagem (base do `INKEY$`); em jogo: `KEY2` |
| 286 (`$011E`) | em BASIC: código da tecla já tratado; em jogo: `KEY3` |
| 288 (`$0120`) | hook `JOB` (chamado na varredura). Não instale a rotina antiga do Ensjo nesta ROM |
| 304 (`$0130`) | hook do cursor: `POKE 304,201` cursor estável, `POKE 304,195` piscante |
| 349 (`$015D`) | coluna atual do cursor |
| 724 (`$02D4`) | resultado da última operação serial/PS/2 (`INP`/`OUT` -1/-2) ou da mailbox: 0 ok, 1 timeout/sem dado, 2 erro/sem ACK (Capítulo 16, Apêndice F) |
| 725 (`$02D5`) | valor devolvido pela última chamada da mailbox (Apêndice F) |
| 864 (`$0360`) | flag `FAST` (0, teclado rareado 1 em 8, espaço sem efeito) / `SLOW` (1, leitura a cada comando, pausa breve do espaço) |
| 910 (`$038E`) | coluna interna do `PRINT` (ver resíduo no Capítulo 7) |

Driver de pendrive, texto e inteiros moram na ROM paginada; em RAM ficam só
estado e buffers de sistema (`$006B`–`$006F`, `$019B`–`$01FA`,
`$0280`–`$02FF`). Com inteiros ativos, vetores em `$0070`–`$00CB`.
`FRE(0)` sem programa: 47.382 no boot/`COLUMN`/pendrive, 47.370 com
`CLEAR2`.


## Apêndice F — Mailbox da PL48 (acesso avançado): baud, status e funções

Enviar e receber pela RS-232 e pelo PS/2 é pelo Capítulo 16
(`PR#5`, `INP`/`OUT` -1/-2, `WAIT` com timeout) — este apêndice é o
**acesso avançado** à placa: configurar baud, consultar status,
layout e editor PS/2, ler a resposta crua do teclado e falar com
a Centronics por função. As interfaces ficam nas portas
`$0B`–`$0F`: teclado PS/2 (`$0B`), impressora Centronics (`$0C`
dados/status, `$0D` controle), UART 16C550 RS-232 (`$0E` índice,
`$0F` registrador). `PR#1`/`PR#2` imprimem na Centronics da placa
(DB25 fêmea; cabo padrão DB25→Centronics 36 da impressora). Sem
impressora, cada caractere espera ~1,4 s e o BASIC continua; a
conferência prévia sem travar é `WAIT 12,64,0,2` (Capítulo 16).

A mailbox ocupa 720–767: escreva a função em 721 e o argumento em
722, aponte o vetor USR para o stub da ROM e chame `USR(0)`;
resultado em 724 (0 ok, 1 timeout/sem dado, 2 erro) e valor em
725. É o mesmo 724 que `INP`/`OUT` -1/-2 atualizam.

Configurar o baud antes de usar a serial (função 4; aqui 5 =
9600), consultar o status (função 8) e fixar o layout ABNT2
(função 18) — depois disso, enviar/receber continua sendo
`PR#5` ou `OUT -1,valor`/`INP(-1)`, com o baud configurado
preservado:

```basic
10 POKE 771,195:POKE 772,111:POKE 773,207  : REM vetor USR -> stub
20 POKE 721,4:POKE 722,5:X=USR(0):PRINT "BAUD: ";PEEK(724)
30 POKE 721,8:X=USR(0):PRINT "STATUS: ";PEEK(724);PEEK(725)
40 POKE 721,18:POKE 722,1:X=USR(0):PRINT "ABNT2: ";PEEK(724)
```

Em linguagem de máquina, a mesma mailbox é acessível por
registradores pela função `$28` do `B_EXT` (Capítulo 18), sem
passar pelas células 720–767. Funções: 1 init Centronics, 2
status, 3 envia byte; 4 baud serial
(0=300 … 5=9600 … 9=115200), 5 envia, 6 recebe (poll), 7 recebe
com espera em décimos, 8 status; 9–12 PS/2 poll/pega/espera/flush,
15 envia byte ao teclado, 16 init PS/2, 17 lê a resposta crua do
teclado, 18 layout (0 US, 1 ABNT2, padrão), 19 editor PS/2 (1
liga: `INPUT`/edição pelo teclado PS/2 e pelo teclado do micro
juntos), 20 divisor serial arbitrário, 21 inicializa a serial em
9600 8N1 só se ainda não inicializada (preserva baud configurado;
é o que a ativação do `PR#5` faz). As funções 5–7 e 9–12/15
são o caminho avançado equivalente ao `INP`/`OUT` -1/-2; a 17 lê
a resposta que um `OUT -2,valor` deixou no fluxo cru (por exemplo
250, o `$FA` de ACK), em vez de descartá-la com `INP(-2)`.

Exemplo Centronics por função (init, status e envio de um byte;
resultado em 724, valor em 725). Para imprimir texto, `PR#1`/
`PR#2` com `PRINT` bastam (Capítulo 17):

```basic
10 POKE 771,195:POKE 772,111:POKE 773,207
20 POKE 721,1:X=USR(0):PRINT "INIT: ";PEEK(724)
30 POKE 721,2:X=USR(0):PRINT "STATUS: ";PEEK(724);PEEK(725)
40 POKE 721,3:POKE 722,65:X=USR(0):PRINT "ENVIO: ";PEEK(724)
```

A função 16 inicializa o PS/2 (limpa a fila, envia `$F4` e espera
o `$FA`): resultado 0 e valor 250 com teclado, 1 (timeout) sem
teclado. É a alternativa avançada à detecção por `OUT -2,244` do
Capítulo 16, que é o caminho usual. Acesso cru: `PRINT INP(12)`
lê o status Centronics (88 = pronta), `INP(11)` lê DATA/CLK do
PS/2 (3 em repouso, com ou sem teclado — não distingue presença),
`OUT 14,5:PRINT INP(15)` lê o LSR da UART. Linha de editor/INPUT
com mais de ~208 caracteres apaga o estado da mailbox, que
reinicializa na próxima chamada.

---

*Fim do Manual do BASIC MC-1000B (ROM MC-1000B paginada de 512 KiB/32 bancos na flash SST39SF040, expansão PL48 com pendrive).
Estrutura e cobertura a partir do Manual de Instruções e BASIC da CCE
(1985), transcrição em
<https://sites.google.com/site/ccemc1000/manual-do-basic>;
comportamento, correções e recursos novos conferidos na ROM e nos
documentos da ROM MC-1000B.*
