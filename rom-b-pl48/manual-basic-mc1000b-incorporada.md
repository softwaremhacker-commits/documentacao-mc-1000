# Manual do BASIC MC-1000B

## Para a ROM MC-1000B paginada (expansão PL48 com cartão SD via CH376)

> **MC-1000B CCE COLOR COMPUTER** · **47386 BYTES** (48 KiB com a PL48)
>
> Manual em português brasileiro para programador BASIC. Ele descreve a
> ROM **MC-1000B paginada**: as 25 correções de lógica, os modos
> `GR6`/`HGR2`, as paletas `COLOR=n`/`COLOR2=n`, o comando
> `CIRCLE X,Y,R` (sem parênteses), os comandos `BEEP`/`NOBEEP`
> (bip de tecla),
> os inteiros exatos `AB%`/`AB!` ativados pelo
> `CLEAR2`, os modos de texto **mono 64×32** (`COLUMN 80`) e
> **colorido 32 colunas** (`GR`/`GR6` + `COLUMN 32`) e o
> **armazenamento em cartão SD** pelo controlador CH376 da placa PL48:
> `SAVE`/`LOAD` com nome entre aspas **ou expressão string**
> (`SAVE A$`, `SAVE "PROG"+".BAS"`), `TLOAD` com nome entre aspas,
> diretório por
> `LIST ""`, **dois arquivos sequenciais simultâneos** por `PR#3` e
> `PR#4` (com `SAVE`/`LOAD` do nome, `PRINT`/`LIST` gravando, `INPUT`
> lendo campos e `INPUT A$,n` lendo `n` bytes crus), a **serial
> RS-232 como dispositivo** por `PR#5` (`PRINT`/`LIST` enviando,
> `INPUT` lendo campos e `INPUT A$,n` lendo `n` bytes crus) e
> `TSAVE` para
> bloco binário. A EEPROM da placa é paginada em 4 bancos de 16 KiB:
> banco 0 principal com o monitor `DEBUG` integral, banco 1 E/S
> (Centronics/RS-232/PS/2), tokens novos e bootstrap SD, banco 2 driver SD + texto `COLUMN` e banco 3 inteiros `CLEAR2`
> — a troca é automática, o programador não vê banco nenhum. A fita
> cassete funciona como no BASIC original — **nome entre
> aspas ou expressão string é cartão SD; nome nu sem aspas é fita**. Driver SD, texto e
> inteiros executam direto da ROM: `CLEAR2`/`COLUMN` são
> instantâneos e o cartão guarda só arquivos do usuário. Erro de
> cartão não para o BASIC: o resultado fica em `PEEK(240)`, o código em
> `PEEK(241)` e a quantidade de bytes lida em
> `PEEK(242)`/`PEEK(243)` (Capítulo 14). A RS-232 e o teclado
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
na EEPROM de 64 KiB da PL48 (27C512/W27C512/SST27SF512, imagem
`pl48-27c512.bin`, CRC32 `c29d2f5c`): banco 0 principal com
`DEBUG` (CRC32 `9a283fc4`), banco 1 com E/S Centronics/RS-232/PS/2,
os tokens novos `$E0`–`$E7` e o bootstrap SD (`c883bdfb`), banco 2
driver SD + texto `COLUMN` (`0035d7bb`) e banco 3 inteiros
`CLEAR2` (`a5324db2`), com o bloco comum `$FF9F–$FFFF` idêntico
nos quatro e 36.476 bytes livres na EEPROM. A expansão PL48 tem 48 KiB de RAM e o controlador
CH376; o cartão guarda só arquivos do usuário. Se algo aqui
divergir do que a máquina mostrar, a máquina vence — e vale anotar a
divergência.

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
- Capítulo 14 — Fita e cartão SD: SAVE, LOAD, TLOAD, diretório, PR# em arquivo e CLEAR2
- Capítulo 15 — Sistema: memória, PEEK/POKE, portas, modo de jogo
- Capítulo 16 — RS-232 e teclado PS/2: PR#5, INP/OUT -1/-2 e WAIT com timeout
- Capítulo 17 — Outros comandos: PR#, TRON/TROF, TAB/SPC/VTAB, WIDTH
- Capítulo 18 — Linguagem de máquina: CALL, USR e o monitor DEBUG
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
a própria ROM de 64 KiB paginada da placa (banco 0 principal com
`DEBUG`, banco 1 E/S Centronics/RS-232/PS/2 + tokens novos +
bootstrap SD, banco 2 driver SD + texto `COLUMN`,
banco 3 inteiros `CLEAR2`, troca automática por software) e um
controlador **CH376** com soquete microSD. Ela mantém as correções, a tabela original de 96 palavras (mais as
8 novas, Apêndice B), o formato de programa e o formato de fita, e
soma inteiros, texto e driver SD executando direto da ROM, os 8
tokens novos `$E0`–`$E7` e o suporte a cartão SD. Ao ligar com a PL48, o banner
diz `MC-1000B CCE COLOR COMPUTER` e `47386 BYTES`. Em resumo, o que
muda para quem programa:

| Recurso | Estado |
|---|---|
| 25 erros de lógica da ROM original | **CORRIGIDO** (Apêndice D) |
| Tecla segurada durante o programa | **CORRIGIDO**: não congela mais; `PEEK(285)`/`PEEK(283)` fazem o papel de `INKEY$` |
| `GR6` 128×192 em 4 cores | **NOVO** |
| `COLOR2=n` (segunda paleta) | **NOVO** |
| `HGR2` preto/verde | **NOVO** (o `HGR` sempre foi preto/branco) |
| `CIRCLE X,Y,R`, R até 127 | **NOVO** (token `$E0`; sem parênteses) |
| `BEEP` / `NOBEEP` | **NOVO** (tokens `$E1`/`$E2`): liga/desliga só o bip de tecla; estado em `PEEK(244)` |
| `AB%` inteiro de 16 bits, `AB!` de 32 bits exatos | **NOVO**, via `CLEAR2` na ROM |
| `CLEAR2` | **NOVO**: ativa de imediato, direto da ROM, os inteiros exatos |
| Cartão SD (CH376) | **NOVO**: `PR#3`/`PR#4` dois arquivos sequenciais (`SAVE`/`LOAD` do nome, `PRINT`/`LIST` gravam, `INPUT` lê campos, `INPUT A$,n` lê bytes), sem `PR#3`/`PR#4` `SAVE "NOME.BAS"`/`LOAD "NOME.BAS"` programa e diretórios, nome também por expressão string (`SAVE A$`, `LOAD N$`, `SAVE* AB,M$`), `SAVE*`/`LOAD*` com aspas, `TLOAD "JOGO.BIN"`, `TSAVE "NOME",endereço,tamanho`, `LIST ""` diretório, resultado em `PEEK(240)`/`PEEK(241)`/`PEEK(242)`/`PEEK(243)` |
| RS-232 e teclado PS/2 (PL48) | **NOVO**: `PR#5` serial como dispositivo (`PRINT`/`LIST` enviam, `INPUT` lê campos/`INPUT A$,n` bytes), `INP(-1)`/`OUT -1,valor` serial sem bloquear, `INP(-2)`/`OUT -2,valor` PS/2; mailbox só como acesso avançado (Capítulo 16, Apêndice F) |
| `WAIT` com timeout | **NOVO**: `WAIT porta,mascara,xor,tempo` em segundos; resultado em `PEEK(62)` (0 condição, 1 timeout); sem tempo, idêntico ao original |
| Fita cassete | inalterada: nome sem aspas continua sendo fita |
| Monitor `DEBUG` | integral, no banco 0 da EEPROM paginada; entrar nele fecha os dois arquivos SD antes |

Programas antigos rodam iguais, com as exceções de comportamento
corrigido listadas no Apêndice C — a principal é remover o hook `JOB`
do Ensjo, que ficou desnecessário e é incompatível com esta ROM.
Esta ROM só existe na PL48: conectada a placa, a RAM é sempre de
48 KiB e a ROM em uso é a B paginada. Para a máquina sem expansão
vale a MC-1000A, imagem separada.

## Capítulo 2 — Instalando e ligando

### Com a placa PL48 (caminho usual desta ROM)

1. Encaixe a PL48 no conector de expansão com o micro **desligado**.
   Conectada, ela é sempre 48 KiB de RAM com a ROM B paginada. Nunca
   encaixe ou retire a placa com o micro ligado.
2. Prepare o cartão microSD num PC: formato **FAT** (FAT12/16/32; o
   usual é FAT32). O cartão guarda só arquivos do usuário, na raiz
   ou em subdiretórios (Capítulo 14); nomes são 8.3 em maiúsculas.
3. Insira o cartão com o micro desligado e ligue. Confira o banner
   `MC-1000B CCE COLOR COMPUTER`, `47386 BYTES` e o prompt `OK` com o
   cursor piscante. `LIST ""` mostra o diretório do cartão.
4. Para ativar os inteiros, digite `CLEAR2`: a ativação é imediata,
   direto da ROM (Capítulo 14).

Troque o cartão só com os dois arquivos fechados (`EXIT` no `PR#3` e
no `PR#4`) e, de preferência, com o micro desligado: trocar com
arquivo aberto corrompe o sistema de arquivos do cartão.

Exemplo, já com a placa e o cartão no lugar:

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
com os 48 KiB e o CH376 para o cartão. Para voltar aos 16 KiB, retire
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
`CONT`), **^S** pausa até outra tecla ser apertada e solta, e
**espaço** freia a execução comando a comando (se não estiver em
`SLOW`). **CORRIGIDO:** na ROM original, segurar *qualquer* tecla
congelava o programa até soltar; agora só ^C/^S/espaço têm efeito e o
programa continua rodando com a tecla segurada (Capítulo 8).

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
> `?FC ERRO` — **CORRIGIDO**: antes o comprimento dava a volta em 8
> bits (`LEN` de 256 caracteres valia 0).

Algumas instruções só fazem sentido num dos modos: `INPUT` e `DEF FN`
em modo direto dão `?DI ERRO`; `CONT` sem pausa dá `?NC ERRO`.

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
`?SN ERRO` (o `ELSE` é lido como variável). Também não há `?` como
abreviatura de `PRINT`.

### Números

O número comum é float MBF de 32 bits: faixa aproximada de
±2,9×10⁻³⁹ a ±1,7×10³⁸, com **6 dígitos significativos impressos** e
precisão real de ~6–7 dígitos. Inteiros só são exatos até 16.777.216:
`16777216+1` imprime `16777218`. Fora da faixa de impressão
[0,01 … 999999], usa notação científica: `1234567` vira `1.23457E+06`,
`0.00001` vira `1E-05`, `1/3` imprime `.333333`. Estouro dá
`?SE ERRO` (não existe `?OV` nesta ROM); número pequeno demais vira 0
em silêncio (`1E-39` = 0); divisão por zero, inclusive `0/0`, dá
`?DZ ERRO`.

**CORRIGIDO:** o expoente do parser dava a volta em 8 bits — `1E256`
valia 1, `1E255` valia 0,1. Agora `1E256` e `1E999` dão `?SE ERRO`,
`1E-999` dá 0, e cancelamentos legítimos continuam exatos. Vale também
para `VAL`.

Exemplo: `PRINT 1/3;1234567` imprime ` .333333 1.23457E+06`.

> **Divergência do manual original:** ele descreve os reais como “seis
> dígitos após a vírgula” e faixa de 1E±38; o real é 6 dígitos
> significativos impressos sobre mantissa de ~7 dígitos, faixa
> ±1,7×10³⁸. O Capítulo 19 mostra como tirar precisão prática disso —
> e dos inteiros novos.

### Palavras reservadas

São 104 palavras-chave tokenizadas (Apêndice B): as 96 originais,
sem alteração, mais 8 novas — `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`,
`COLOR2`, `HGR2`, `CLEAR2` e `TSAVE` (tokens `$E0`–`$E7`). Nome de
variável não pode começar com palavra reservada: `TOTAL=5` dá
`?SN ERRO`, porque tokeniza `TO`+`TAL`; `PRINTX=5` idem; e as 8
novas também não servem como variável (`BEEP=5`, `CIRCLE=5` dão
`?SN ERRO`). Espaços são em geral ignorados: `GO TO` e
`FORI=1TO3` funcionam — mas a palavra nova é uma só: `GR 6` e
`CLEAR 2` (com espaço) são os comandos originais `GR`/`CLEAR` com
argumento, não `GR6`/`CLEAR2`.

Exemplo: `10 FORI=1TO3:PRINT I;:NEXT` roda; já `10 BEEP=5` dá
`?SN ERRO`, porque `BEEP` é reservada.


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
antes de ativar, `AB%`/`AB!` dão `?SN ERRO`, como na ROM original —
inclusive em programa carregado de fita, que lista mas não executa
essas linhas na ROM sem inteiros.

Regras de nome, para todos os tipos:

- começa com letra, segue com letras/dígitos, sem palavra reservada no
  início;
- **só os dois primeiros caracteres são significativos**: `AB%`,
  `ABC%` e `ABACAXI%` são a mesma variável; `ETA` e `ET` também;
- variável não atribuída vale 0 (ou string vazia `""`);
- `%`/`!`/`$` só são sufixo logo após o nome; em outro contexto, erro
  de sintaxe. Não há tipo `#`. As 8 palavras novas (`CIRCLE`, `BEEP`,
  `NOBEEP`, `GR6`, `COLOR2`, `HGR2`, `CLEAR2`, `TSAVE`) são
  reservadas e não servem como nome de variável, em nenhum tipo.

### Atribuição e conversão dos inteiros

Atribuir trunca a fração **em direção a zero**; fora da faixa, `?SE
ERRO` e nada é gravado; tipo errado (string em número ou vice-versa),
`?TI ERRO`:

```basic
10 AB%=3.9:AB!=-3.9
20 PRINT AB%;AB!
```

Saída: ` 3 -3 `. E:

```basic
10 AB%=32767:PRINT AB%
20 AB%=32768
```

imprime ` 32767 ` e depois `?SE ERRO EM 20`.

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
| `AB` (float) | cópia | `?TI ERRO` | exato | converte para float |
| `AB$` (string) | `?TI ERRO` | cópia | `?TI ERRO` | `?TI ERRO` |
| `AB%` (curto) | trunca; `?SE` fora da faixa | `?TI ERRO` | cópia | exato se couber; `?SE` fora |
| `AB!` (longo) | trunca; `?SE` fora da faixa | `?TI ERRO` | exato, sempre | cópia |

Em resumo: número com número converte; string com número, em
qualquer direção, é `?TI ERRO` — mesmo quando a string contém só
dígitos, como `AB$="42":AB=AB$`. Nas conversões numéricas:

- float para inteiro **trunca em direção a zero** antes de validar a
  faixa: `-3.9` vira `-3`, `32767.9` cabe em `AB%` como `32767` e
  `-32768.9` como `-32768`;
- fora da faixa do destino, `?SE ERRO` e **o valor antigo do destino
  fica intacto**: com `CD%=7` e `AB!=32768`, `CD%=AB!` dá `?SE ERRO`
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
  constantes inteiras) são **exatos em 32 bits**. Estouro dá `?SE
  ERRO`: com `AB!=2000000000`, `AB!=AB!+AB!` erra; negar
  `-2147483648` também.
- `*`, `/`, `^`, `AND`/`OR`/`NOT` e as funções matemáticas **promovem
  para float**, como no BASIC clássico: acima de ~16 milhões pode
  haver perda nesse caminho, e a atribuição de volta a `AB%`/`AB!`
  valida a faixa. Ou seja: `AB!*2` pode aproximar; `AB!+AB!` nunca.
- Comparação verdadeira vale -1, falsa 0, também com inteiros.
- Inteiro serve como argumento de comando (`PLOT`, `CIRCLE` etc.);
  raio gigante em `CIRCLE` dá `?FC ERRO`.

Exemplo (após um `CLEAR2` direto): `AB!=2000000000:PRINT
AB!+AB!` dá `?SE ERRO` (estouro exato), enquanto `PRINT AB!*2`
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
continua com 6 bytes. Índice fora da faixa dá `?II ERRO`, redimensionar
dá `?MR ERRO`, índice negativo `?PI ERRO`, índice fracionário trunca —
os mesmos erros dos outros arrays.

`CLEAR`/`NEW`/`RUN` zeram os inteiros como os demais tipos. Parâmetro
de `DEF FN` não pode ter sufixo inteiro (erro de sintaxe); dentro da
função, o parâmetro continua float, mas o corpo pode usar `AB%`/`AB!`
globais.

### Strings (resumo; detalhes no Capítulo 13)

String é texto entre aspas, até 255 caracteres, espaços incluídos;
`""` é a string vazia. Concatenação é com `+`; resultado acima de 255
caracteres dá `?CL ERRO`. Comparação de strings funciona inclusive com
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
`?PI ERRO`), `SPC(n)` (n espaços, n ≥ 0) e `VTAB(n)` (linha 0–15 em
32 colunas). Elas vêm depois de um item da lista, separadas por
`;`: `PRINT "";TAB(5);"X"`, `PRINT "A";SPC(3);"B"`,
`PRINT "";VTAB(12);"X"`. **CORRIGIDO:** `VTAB` jogava o cursor para
fora da VRAM; agora põe o X na linha 12, preservando a coluna.
Detalhes no Capítulo 17.

**Atenção:** em modo gráfico, `PRINT` escreve códigos de texto na VRAM
gráfica (não há janela de texto reservada, nem no `GR6`). Para
imprimir texto legível, volte com `TEXT`.

### HOME, RUN, NEW

- `HOME` limpa a tela de texto e põe o cursor no canto superior
  esquerdo. Funciona direto e em programa.
- `RUN` executa do início; `RUN 30` executa a partir da linha 30.
  `RUN` limpa variáveis antes.
- `NEW` apaga programa e variáveis. Antes de digitar programa novo,
  dê `NEW` — senão as linhas velhas se misturam com as novas.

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
`?SN ERRO`. ^C aborta o `INPUT`. `INPUT AB!` lê inteiro exato de
32 bits. **NOVO:** com `PR#3` ou `PR#4` e um arquivo de leitura aberto
por `LOAD "NOME"`, o `INPUT` lê os campos do cartão SD em vez do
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
`"PRINT"`/`"FOR"`). Ler além do fim dá `?FD ERRO`. `READ AB!` com
`DATA 2000000000` é exato.

### LIST e AUTO (resumo)

`LIST` lista o programa; formas com faixa e o editor estão no
Capítulo 7. **NOVO:** `LIST ""` ou `LIST "*"` lista o diretório atual
do cartão SD em vez do programa; padrões como `LIST "*.BAS"` não
existem e dão `?SN ERRO` (Capítulo 14). Com `PR#3`/`PR#4` e arquivo de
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
  Editar o programa invalida o `CONT` (`?NC ERRO`).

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
obrigatório: `CLEAR` sozinho dá `?FO ERRO`, como sempre foi.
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
| `LIST ""` / `LIST "*"` | diretório atual do cartão SD, subdiretórios marcados `<DIR>` — **NOVO** |

A regra é a mesma do Capítulo 14: **aspas = cartão SD**; sem aspas,
`LIST` é o de sempre, numérico. Só `""` e `"*"` listam diretório:
padrões como `LIST "*.BAS"` ou `LIST "PROG*"` dão `?SN ERRO`. O `LIST`
de diretório aparece na tela mesmo com `PR#3`/`PR#4`/`PR#5` ativo e
**fecha antes os dois arquivos sequenciais** (não há
suspensão/retomada); ao fim, `PEEK(240)` guarda a quantidade de
entradas listadas. O `LIST` numérico, com `PR#3`/`PR#4` e arquivo de
saída aberto naquele `PR#`, grava a listagem no arquivo, como iria
para a impressora; com `PR#5`, envia a listagem pela serial.

Durante a listagem, ^S pausa (outra tecla continua) e ^C interrompe.

Exemplo (modo direto): `LIST 50-90` lista só esse trecho;
`LIST ""` lista o diretório do cartão SD.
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
interno destrói o frame externo e o `NEXT` de fora dá `?NF ERRO`.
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
comando seguinte; `X` negativo ou acima de 255 dá `?PI ERRO`. GOTO
para linha inexistente dá `?LI ERRO`.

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

### A tecla durante o programa — INKEY$ nativo

**CORRIGIDO (o conserto que mais muda jogo em BASIC):** na ROM
original, a checagem de ^C/^S entre comandos reusava a rotina
bloqueante “espera apertar e soltar”, e segurar qualquer tecla
congelava o programa inteiro. Agora a checagem usa só a varredura sem
espera: tecla comum não congela, ^C quebra sem esperar soltar, ^S
pausa até outra tecla apertada+solta, espaço freia por nível se não
estiver em `SLOW`, e o bip toca uma vez por tecla nova, só em modo
BASIC.

De quebra, dois endereços fazem o papel do `INKEY$` que a ROM nunca
teve, em modo BASIC:

- `PEEK(285)` ≠ 0 se há tecla pressionada agora;
- `PEEK(283)` (`KEY0`) é o código da última tecla detectada.

```basic
10 I$="":IF PEEK(285) THEN I$=CHR$(PEEK(283))
20 IF I$="Q" THEN END
30 PRINT I$;:GOTO 10
```

Segure Q: o programa percebe sem travar e encerra. A checagem roda uma
vez por comando executado: laço de comandos curtos percebe a tecla
quase na hora; um comando longo (um `PRINT` com muitas contas) só
percebe ao terminar.

> **Atenção — hook JOB:** a solução antiga da comunidade (rotina do
> Ensjo instalada no hook `JOB` em `$0120`) é **incompatível** com esta
> ROM, porque ela espera o padrão antigo de chamada. Programa que a
> instala deve removê-la; `PEEK(285)`/`PEEK(283)` nativos fazem o mesmo
> papel, sem ocupar hook nenhum.

### FAST e SLOW

`SLOW` insere uma pausa breve entre comandos (útil para acompanhar
listagem e depurar); `FAST` volta ao normal. A flag é o endereço 864:
`SLOW:PRINT PEEK(864)` imprime 1, `FAST` imprime 0. **CORRIGIDO:** na
ROM original `SLOW` caía dentro do `SET` e dava erro (`?TI` em texto,
`?FO` em gráfico) sem ligar nada; só `POKE 864,1` contornava. Em
`SLOW`, segurar espaço não freia mais (já está lento).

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

`RETURN` sem `GOSUB` dá `?RG ERRO`; recursão profunda estoura com
`?FM ERRO`, sem corromper. O `END` antes das sub-rotinas evita cair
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
`?DI ERRO`; parâmetro com sufixo inteiro não é aceito.

## Capítulo 10 — Funções numéricas

Ângulos em radianos. Precisão típica ~1e-6; para |x| grande,
`SIN`/`COS` perdem a fração na redução de faixa (`SIN(1E30)` = 0).

| Função | Resultado | Domínio / erro |
|---|---|---|
| `SIN(x)` `COS(x)` `TAN(x)` | seno, cosseno, tangente | `TAN` perto de π/2 pode dar `?DZ` |
| `ATN(x)` | arco-tangente, em radianos | — |
| `ABS(x)` | valor absoluto | — |
| `INT(x)` | maior inteiro ≤ x (`INT(-2.5)` = -3) | — |
| `SGN(x)` | -1, 0 ou 1 conforme o sinal | — |
| `SQR(x)` | raiz quadrada (**não** é `SQRT`) | x < 0: `?PI ERRO` |
| `LOG(x)` | logaritmo natural (base e) | x ≤ 0: `?PI ERRO` |
| `EXP(x)` | e elevado a x | estouro: `?SE ERRO`; x muito negativo: 0 |
| `RND(x)` | aleatório em [0,1) | ver abaixo |

`LOG(10)` imprime ` 2.30259` — é logaritmo natural, apesar de o manual
original escrever “base 10 e”. **Divergência do manual original**
registrada: vale o comportamento da ROM.

`RND`: argumento positivo gera o próximo aleatório; negativo
ressemeia e repete sempre o mesmo valor para a mesma semente; `RND(0)`
repete o último gerado (ou `.811635` se nenhum foi gerado). Para dado
de 1 a 6: `INT(RND(1)*6)+1`.

Potência com base negativa só aceita expoente inteiro:
`(-2)^3` = -8, mas `(-2)^0.5` e `(-8)^(1/3)` dão `?PI ERRO`;
`0^0` = 1 e `0^-1` dá `?DZ ERRO`.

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
  `B` ou `C` fora da faixa dá `?PI ERRO`.
- `SOUND X,Y,Z`: `X` é o código da nota (96 notas em 8 oitavas; nos
  exemplos do manual original, 80–91 sobem a escala e 87/96 fazem a
  sirene do Capítulo 3); `Y` é a duração, 0–255 (0 curta, 255 longa);
  `Z` é o canal, 1–3. Argumentos são bytes: fora de 0–255 ou canal
  fora de 1–3 dá `?PI ERRO`.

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
`PRINT BEEP` dão `?SN ERRO`); para uma variável parecida, use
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
como sempre foi. `n` vai de 0 a 3; fora disso, `?PI ERRO`. O bit CSS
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
- Fora da faixa do modo, erro `?PI ERRO`; em `TEXT`, `?TI ERRO`.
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
- `R` de 0 a 127; `R>127` ou `R<0` dá `?FC ERRO`. `R=0` plota só o
  centro.
- Ponto fora da tela é recortado, sem erro e sem corromper a VRAM:
  círculo maior que a tela ou centro perto da borda funciona.
- Em `TEXT`, dá `?TI ERRO`, igual ao `PLOT`.
- Argumentos podem ser `AB%`/`AB!`; raio gigante dá `?FC ERRO`.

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
  diferente de 32/80 dá `?PI ERRO`. Com o cartão de 80 colunas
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
  dá `?PI ERRO`, como no original.
- RAM livre sem programa (`FRE(0)`), na PL48: 47.382 ao iniciar;
  47.370 após o `CLEAR2`, 47.382 após o `COLUMN 80` (ou o colorido),
  47.370 com os dois e 47.382 depois de operações SD — o himem não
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

## Capítulo 13 — Strings e matrizes

### Funções de string

| Função | Resultado | Observações |
|---|---|---|
| `LEN(a$)` | comprimento | espaços contam |
| `ASC(a$)` | código do 1º caractere | `ASC("")` dá `?PI ERRO` |
| `CHR$(n)` | caractere de código n | n fora de 0–255: `?PI ERRO`; controles no Capítulo 7 |
| `LEFT$(a$,n)` | n primeiros caracteres | n ≥ `LEN` devolve tudo; n=0 devolve `""` |
| `RIGHT$(a$,n)` | n últimos caracteres | idem |
| `MID$(a$,i,n)` | n caracteres a partir da posição i (1-based) | passar do fim devolve o resto; i ≤ 0: `?PI ERRO` |
| `STR$(x)` | número como string | exato para `AB!` |
| `VAL(a$)` | número lido do início da string | para no 1º caractere inválido; `VAL("")`=0, `VAL("12A")`=12, `VAL("ABC")`=0; exato para inteiro de 32 bits |

Concatenação com `+`, até 255 caracteres; acima disso, `?CL ERRO`.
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
o tipo. Erros: índice negativo `?PI ERRO`, fora da faixa `?II ERRO`,
redimensionar `?MR ERRO`, memória esgotada `?FM ERRO`.

```basic
10 DIM A(6)
20 FOR X=0 TO 6:READ A(X):PRINT A(X);:NEXT
30 DATA 1.5,3.7,8.9,0.4,7.6,2.8,9
```

## Capítulo 14 — Fita e cartão SD: SAVE, LOAD, TLOAD, TSAVE, PR# e CLEAR2

Duas mídias convivem nesta ROM. A regra que separa as duas:

- **Nome entre aspas = cartão SD** (nomes 8.3, por exemplo
  `"MEUPROG.BAS"`; minúsculas são normalizadas para maiúsculas, nome
  literal inválido dá `?SN ERRO`).
- **Expressão string = cartão SD** também: `SAVE A$`,
  `SAVE "PROG"+".BAS"`, `LOAD N$`, `SAVE* AB,M$` — o nome é o
  valor da expressão (variável, concatenação, função string),
  em todos os contextos: programa, arquivo `PR#3`/`PR#4`,
  diretório (`SAVE D$` com `D$="/PASTA"`, `LOAD N$` com
  `N$=".."`) e matriz. Nome avaliado inválido, vazio ou longo
  demais **não para o BASIC**: `PEEK(240)` = 0 e código em
  `PEEK(241)` (6 arquivo, 8 diretório/caminho). Expressão que
  não é string (`SAVE 123`, `SAVE AB%`) dá `?TI ERRO`, sem
  operar. Detalhe na seção "Nome por expressão string".
- **Nome nu sem aspas = fita cassete**, exatamente como sempre
  foi (nome de até 5 caracteres): `SAVE AB` é fita, `SAVE A$`
  é cartão.
- **`PR#3` e `PR#4` selecionam dois arquivos sequenciais do cartão**,
  independentes: com um deles ativo, `SAVE "NOME"` abre o arquivo
  daquele `PR#` para saída e `PRINT`/`LIST` numérico gravam nele;
  `LOAD "NOME"` abre para leitura e `INPUT` lê dele. `EXIT` fecha só
  o arquivo do `PR#` ativo. Um arquivo pode estar lendo enquanto o
  outro grava — é o caminho da cópia.
- **Sem `PR#3`/`PR#4`/`PR#5`**, `SAVE "NOME.BAS"`/`LOAD "NOME.BAS"`
  gravam e leem o **programa BASIC** no cartão, e `SAVE "/PASTA"`,
  `LOAD "/PASTA"` e `LOAD ".."` criam e selecionam subdiretórios.
- **`PR#5` seleciona a serial RS-232** como dispositivo de
  `PRINT`/`LIST` numérico (enviam) e de `INPUT` (lê campos, e
  `INPUT A$,n` lê bytes crus), com a mesma formatação e o mesmo
  parser dos arquivos — Capítulo 16. Com `PR#5` ativo,
  `SAVE`/`LOAD` de nome (programa, arquivo ou diretório, literal ou
  expressão) **não operam**: código 3 em `PEEK(241)`, sem parar o
  BASIC e sem tocar cartão, arquivos abertos ou programa.

### Arquivos do cartão e o driver

O driver SD mora na ROM (banco 2) e está sempre disponível.

Exemplo: `LIST "":PRINT PEEK(240);PEEK(241)` lista o diretório
atual e mostra a quantidade de entradas e o código (0 = sem erro). A raiz
e os subdiretórios do cartão guardam só arquivos do usuário. Nenhuma operação SD faz `CLEAR` de
variáveis nem baixa o himem: o estado do driver fica em área de
sistema, fora do espaço do programa.

### PR#: tela, impressora, os dois arquivos do cartão e a serial

| Comando | Destino |
|---|---|
| `PR#0` | tela |
| `PR#1` | impressora |
| `PR#2` | tela + impressora |
| `PR#3` | arquivo SD 1 |
| `PR#4` | arquivo SD 2 |
| `PR#5` | serial RS-232 (Capítulo 16) |
| acima de 5 | `?PI ERRO` |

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
- `EXIT` com `PR#3`/`PR#4` ativo **fecha só o arquivo daquele `PR#` e
  a execução continua** na instrução seguinte, voltando ao `PR#0` (tela)
  (não sai do BASIC, não é warm reset). Sem arquivo aberto naquele
  `PR#`, `EXIT` também não para nem reseta: registra código 3 em
  `PEEK(241)`. `EXIT` com `PR#5` ativo só volta ao `PR#0` e continua,
  **sem fechar arquivo nenhum** (`PEEK(240)` = 1, `PEEK(241)` = 0).
  `EXIT` **sem** `PR#3`/`PR#4`/`PR#5` (`PR#0`/`PR#1`/`PR#2`) é o
  warm reset de sempre (Capítulo 15).
- **Operação SD não sequencial fecha os dois arquivos antes de
  executar**: programa (`SAVE`/`LOAD "NOME.BAS"` sem
  `PR#3`/`PR#4`/`PR#5`), matriz (`SAVE*`/`LOAD*` com aspas),
  `TSAVE`, `TLOAD` com aspas, `LIST ""` de diretório e criar/entrar
  em diretório — inclusive com `PR#5` ativo, que continua ativo
  depois delas. Não há
  suspensão/retomada: feche e reabra se
  precisar continuar. Se a operação seguinte falhar, os arquivos já
  ficaram fechados. O `DEBUG` também fecha os dois antes de entrar no
  monitor (Capítulo 18).
- Troque o cartão só com os dois arquivos fechados (`EXIT` em cada
  `PR#`) e, de preferência, com o micro desligado.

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
40 IF R=0 THEN PR#0:PRINT "ERRO SD";E:END
50 PRINT "MARIA";42,3.5
60 PRINT "JOSE";7,2.25
70 R=PEEK(240):E=PEEK(241)
80 EXIT
90 PR#0
100 IF R=0 THEN PRINT "ERRO SD";E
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
restrito a programa, `?DI ERRO` direto). Sem `PR#3`/`PR#4`/`PR#5`,
`INPUT` é o de teclado, original. Com `PR#5`, os mesmos campos são
lidos da serial (Capítulo 16).

```basic
10 PR#3
20 LOAD "DADOS.TXT"
30 R=PEEK(240):E=PEEK(241)
40 IF R=0 THEN PR#0:PRINT "ERRO SD";E:END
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
120 REM fim: fecha os dois, um EXIT em cada PR#
130 PR#3:EXIT
140 PR#4:EXIT
150 PR#0:PRINT "COPIA PRONTA"
```

Não abra o mesmo nome para leitura num `PR#` e para escrita no outro
ao mesmo tempo: o `SAVE` trunca o arquivo e a leitura perde o chão.

### Programa BASIC no cartão (sem PR#3/PR#4/PR#5)

```basic
PR#0
SAVE "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
LOAD "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
```

Sem `PR#3`/`PR#4`/`PR#5`, as aspas mandam o programa para o cartão,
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
  erros de cartão. (O nome literal inválido continua `?SN
  ERRO`, porque é sintaxe.)
- Expressão que **não é string** dá `?TI ERRO` e nada é
  operado: `SAVE 123`, `SAVE AB%`, `SAVE LEN(A$)`,
  `SAVE A$+1`. Nome nu continua fita: `SAVE AB` grava na
  fita, `SAVE A$` grava no cartão.
- `SAVE`/`LOAD` **encerram a linha**, como sempre: lixo ou
  `:` depois da expressão dá `?SN ERRO` sem operar — em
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

`SAVE* AB,"ARQ.BIN"` grava os dados da matriz `AB` no cartão e
`LOAD* AB,"ARQ.BIN"` carrega numa matriz já dimensionada; o nome
também pode ser expressão string (`SAVE* AB,M$`). Com aspas ou expressão,
são operações SD não sequenciais: fecham os dois arquivos abertos
antes, qualquer que seja o `PR#`. Sem aspas, `SAVE* AB`/`LOAD* AB`
são fita, como no BASIC original.

### Binário: TLOAD e TSAVE

```basic
TLOAD "JOGO.BIN"
TSAVE "BLOCO.BIN",8192,256
TSAVE "BLOCO.BIN",A+16,N*16
```

- `TLOAD "NOME"` carrega um bloco binário do cartão: exige cabeçalho
  de bloco com início `$0100`, valida o tamanho, não sobrescreve o
  driver e executa em `$0200`, no modo de jogo — o jogo assume a
  máquina e não retorna ao BASIC. Fecha os dois arquivos sequenciais
  antes. Arquivo inexistente não para o BASIC: `PEEK(240)` = 0,
  `PEEK(241)` = 2. Sem aspas, `TLOAD` é fita.
- `TSAVE "NOME",endereço,tamanho` é **novo** (token `$E7`): grava um
  bloco binário no cartão, fechando os dois arquivos sequenciais
  antes. O nome é **literal 8.3 entre aspas** — não aceita expressão
  string (`TSAVE A$,8192,16` dá `?SN ERRO`); endereço e tamanho são
  **expressões numéricas**. Grava cabeçalho início/fim + dados,
  compatível com o `TLOAD` se o endereço for `$0100`. Tamanho zero,
  ou bloco terminando acima de `$BFFF`, dá `?PI ERRO`. `TSAVE`
  encerra a linha: deve ser o último comando dela, e `:` após os
  argumentos dá `?SN ERRO`. Resultado em
  `PEEK(240)`/`PEEK(241)`.

Exemplo completo, gravando 256 bytes gerados em memória:

```basic
10 A=8192:N=256
20 FOR I=0 TO N-1:POKE A+I,I:NEXT
30 TSAVE "BLOCO.BIN",A,N
40 PRINT PEEK(240);PEEK(241)
```

### Diretório e subdiretórios

```basic
LIST ""
LIST "*"
```

`LIST ""` e `LIST "*"` listam o **diretório atual** na tela,
distinguindo subdiretórios com `<DIR>` e sem listar `.`/`..`; fecham
os dois arquivos sequenciais antes. Ao fim, `PEEK(240)` é a
**quantidade de entradas listadas** (0 = nenhuma, sem erro se a
listagem funcionou). Padrões como `LIST "*.BAS"`/`LIST "PROG*"` não
são aceitos: outro padrão dá `?SN ERRO`.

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
  código 5, sem parar. `SAVE ".."` dá `?SN ERRO`.
- `LOAD "/NOME"` **entra** no subdiretório `NOME` do atual (não abre
  arquivo). Inexistente: código 2 e o atual não muda. Se `NOME` é
  arquivo: código 8 e o atual não muda.
- `LOAD ".."` **sobe** ao diretório pai. Na raiz: código 8, sem
  parar, atual inalterado.
- Um nível por vez: caminho com mais de um nível, como
  `LOAD "/JOGOS/ARQ.TXT"`, dá `?SN ERRO`. Nome de diretório é 8.3 e o
  caminho atual tem no máximo 34 caracteres; entrar além disso dá
  código 8.
- No exemplo, o `SAVE "MEUPROG.BAS"` grava **dentro de JOGOS**, porque
  as operações comuns (programa, sequencial, matriz, `TSAVE`/`TLOAD`,
  `LIST`) usam o diretório atual. Criar/entrar em diretório fecha os
  dois arquivos sequenciais antes.

### Resultado, erro e quantidade: PEEK(240) a PEEK(243)

**Erro de SD — e erro/timeout da serial no `PR#5` — não para o
BASIC.** Sem cartão, arquivo não encontrado, disco cheio, timeout
de envio ou de leitura serial etc. apenas atualizam quatro
endereços e a execução
continua na instrução seguinte (o resto da linha após o comando que
falhou é pulado até `:` ou fim, ciente de aspas):

| Endereço | Uso |
|---|---|
| `PEEK(240)` (`$00F0`) | resultado/quantidade: `1` em sucesso de operação de arquivo, `0` em falha/não encontrado; no `LIST ""`/`LIST "*"`, a quantidade de entradas; no `INPUT A$,n`, a quantidade de bytes lida; no `INPUT` de campos, `1` em sucesso e `0` em fim de arquivo/erro/sem arquivo |
| `PEEK(241)` (`$00F1`) | código do erro (tabela abaixo), que resolve a ambiguidade do zero em `PEEK(240)` |
| `PEEK(242)` (`$00F2`) | quantidade de bytes lida na última operação de leitura, byte baixo |
| `PEEK(243)` (`$00F3`) | quantidade de bytes lida na última operação de leitura, byte alto — total = `PEEK(242)+256*PEEK(243)` |

| Código | Significado |
|---|---|
| 0 | sem erro |
| 1 | sem cartão/chip/driver |
| 2 | não encontrado |
| 3 | sem arquivo aberto ou modo errado (inclusive `EXIT` sem arquivo no `PR#` ativo); `SAVE`/`LOAD` de nome com `PR#5` ativo, que não operam |
| 4 | fim de arquivo, timeout de leitura serial no `INPUT` do `PR#5` (10 s por byte) ou campo de `INPUT` inválido/longo |
| 5 | já existe |
| 6 | arquivo inválido/tamanho/cabeçalho; nome avaliado por expressão inválido/vazio/longo; quantidade negativa no `INPUT A$,n` |
| 7 | erro genérico de leitura/escrita/timeout/fechamento; timeout de envio serial no `PRINT`/`LIST` do `PR#5` (~1 s por byte, byte descartado) |
| 8 | diretório inválido, sem pai, não é diretório, caminho longo demais ou nome de diretório/caminho avaliado por expressão inválido |

Cada operação SD atualiza os endereços, inclusive o `EXIT` ao fechar
(erro ao fechar: `PEEK(240)` = 0, `PEEK(241)` = 7, e a execução
continua no mesmo `PR#`) — capture o resultado antes de fechar se ele
importar, como nos exemplos acima. Erros de sintaxe `?SN` e de
parâmetro `?PI` continuam parando, como no BASIC original.

Exemplo, capturando os quatro de uma vez depois de uma leitura:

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
ativam de imediato. Não são operações de cartão e **não fecham**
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
`?SN ERRO`. Segunda chamada só faz a limpeza normal do `CLEAR`.
Memória sem programa (`FRE(0)`): 47.382 no boot; 47.370 após o
`CLEAR2`; 47.382 após o `COLUMN 80`; 47.370 com os dois; 47.382
depois de operações SD.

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
| `$0000`–`$00FF` | vetores e área de trabalho (com inteiros ativos, vetores em `$0070`–`$00CB`; resultado SD em `$00F0`–`$00F3`, ou seja, `PEEK(240)` a `PEEK(243)`) |
| `$0100`–`$01FF` | variáveis de sistema (Apêndice E); pilha cresce sobre a área livre |
| `$0200` em diante | buffer de linha, programa BASIC, variáveis, arrays, strings |
| `$0280`–`$02FF` | buffers de trabalho do driver SD (nome, caminho atual, campo de `INPUT`) |
| `$8000`–`$97FF` | VRAM (6 KiB), quando a porta de vídeo seleciona vídeo |
| `$A000`–`$BFFF` | RAM de expansão livre para programa/variáveis (himem no topo) |
| `$C000`–`$FFFF` | ROM paginada de 64 KiB: banco 0 principal com `DEBUG`, banco 1 E/S Centronics/RS-232/PS/2 + tokens novos +
bootstrap SD, banco 2 driver SD + texto `COLUMN`, banco 3 inteiros `CLEAR2`, bloco comum `$FF9F`–`$FFFF` idêntico nos quatro; 36.476 bytes livres na EEPROM |

Com a PL48 são 48 KiB de RAM e o banner mostra `47386 BYTES`. O mapa
detalhado do manual original é imagem na transcrição; o resumo acima
é o que o programador BASIC precisa, e os endereços úteis estão no
Apêndice E. Um jogo carregado por `TLOAD` assume a máquina e pode
sobrescrever os buffers do driver e as variáveis de sistema; retorno
ao BASIC após jogo não é garantido.

Exemplo: `PRINT FRE(0)` mostra a memória livre (47.382 sem
programa, no boot).

### FRE, PEEK, POKE

- `FRE(0)` devolve a memória livre numérica; `FRE("")` devolve o
  espaço de strings livre. O argumento é pseudo-parâmetro. Sem
  programa: 47.382 no boot; 47.370 com `CLEAR2` ativo; 47.382 com
  `COLUMN`/SD (Capítulo 14).
- `PEEK(endereco)` lê um byte (endereço trunca em 16 bits:
  `PEEK(65536)` lê o endereço 0). `PEEK(240)`/`PEEK(241)` são o
  resultado/quantidade e o código de erro da última operação SD, e
  `PEEK(242)`/`PEEK(243)` a quantidade de bytes lida (Capítulo 14).
- `POKE endereco,valor` escreve um byte (`POKE -1,65` escreve em
  `$FFFF`, sem erro). `POKE` em ROM não faz nada; `POKE` em variável
  de sistema faz o que a variável manda — com o risco
  correspondente. `POKE` nos endereços 240–243, nos buffers
  `$0280`–`$02FF` ou no estado do driver pode corromper a operação SD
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
  `?PI ERRO`. Na ROM A e na original, porta negativa dá `?PI ERRO` e
  o `WAIT` não tem timeout. O Capítulo 16 é o guia completo, com
  exemplos de serial, terminal, PS/2, LEDs, leitor de código de
  barras e `WAIT` na Centronics.

Portas que importam: vídeo `$80` (128) — é ela que
`GR`/`GR6`/`HGR`/`HGR2`/`COLOR` programam, incluindo o bit CSS das
paletas; som AY nas portas `$20`/`$40`/`$60`; impressora `$04`/`$05`;
cartão de 80 colunas `$10`–`$12`; o controlador SD CH376 nas portas
**`$08` (dados) / `$09` (comando/status)**; a PL48 nas portas
`$0B` (PS/2), `$0C`/`$0D` (Centronics) e `$0E`/`$0F` (UART); e o
**banco da EEPROM na porta `$0A` (10)** — `OUT 10,0` seleciona o
banco 0 (principal) e `OUT 10,1` o banco 1 (E/S, tokens novos e
bootstrap SD). Quem fala com `$08`/`$09`/`$0A` é o driver/gate da
ROM; `OUT`/`INP` direto nessas portas no meio de uma operação
dessincroniza o cartão, e escrever em `$0A` fora do gate troca a ROM
debaixo do programa — prefira os comandos do Capítulo 14. Para a
serial e o PS/2, prefira as portas -1/-2 às portas cruas
`$0B`/`$0E`/`$0F`. Mexer direto na porta de vídeo sem atualizar a
sombra que o BASIC mantém dessincroniza os comandos gráficos —
prefira os comandos.

Exemplo: `OUT 9,6:OUT 8,87:PRINT INP(8)` imprime ` 168` (teste de
presença do CH376); `PRINT INP(12)` lê o status da Centronics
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

### EXIT

Com `PR#3` ou `PR#4` ativo, `EXIT` **fecha só o arquivo daquele
`PR#`, volta ao `PR#0` e a execução continua** na instrução
seguinte — não é warm reset nesse caso; sem arquivo aberto naquele
`PR#`, registra código 3 em `PEEK(241)` e também não para nem reseta
(Capítulo 14). Com `PR#5` ativo, `EXIT` só volta ao `PR#0` e
continua, sem fechar arquivo nenhum (Capítulo 16). Sem
`PR#3`/`PR#4`/`PR#5`, `EXIT` é o warm reset por comando:
volta ao BASIC restaurando vetor de interrupção, hooks, modo BASIC,
vídeo texto 32 colunas, `PR#0`, `FAST`, silenciando o som, fechando
os dois arquivos sequenciais e limpando variáveis, **preservando o
programa** — e preservando os inteiros ativados pelo `CLEAR2`.
**CORRIGIDO:** na ROM original, `EXIT`/warm não
restaurava estado (IRQ de jogo continuava viva dentro do BASIC) e
apagava o programa. Mudança de semântica assumida: quem usava `EXIT`
para apagar programa deve usar `NEW`.

Exemplo (fecha só o arquivo do `PR#3`, se houver, e continua):

```basic
10 PR#3
20 EXIT
30 PRINT "CODIGO: ";PEEK(241)
```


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
`WAIT -3,1`) dá `?PI ERRO`. **As portas -1/-2 e o timeout do
`WAIT` são recursos da ROM B com a PL48**: na ROM A e na original,
porta negativa dá `?PI ERRO` e o `WAIT` só tem as formas sem tempo.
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
  `?PI ERRO`; tempo em string dá `?TI ERRO`;
- **tempo zero testa a condição uma única vez**, sem esperar:
  `PEEK(62)` diz se ela já valia;
- o tempo exige o `xor` explícito: para esperar presença, escreva
  `WAIT -1,1,0,2` (xor 0), não `WAIT -1,1,2` — esta última forma é
  o `WAIT` antigo com xor 2, sem timeout nenhum;
- lixo depois do tempo (`WAIT 12,64,0,1,2`) dá `?SN ERRO`.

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
usa o `INKEY$` nativo (`PEEK(285)`/`PEEK(283)`, Capítulo 8):

```basic
10 B=INP(-1)
20 IF B>=0 THEN PRINT CHR$(B);
30 IF PEEK(285)=0 THEN 10
40 K=PEEK(283)
50 IF K=81 THEN END
60 OUT -1,K
70 IF PEEK(724)<>0 THEN PRINT "[TIMEOUT TX]"
80 IF PEEK(285) THEN 80
90 GOTO 10
```

A linha 80 espera soltar a tecla para não repetir o envio. Se o
outro lado não devolve eco, acrescente `PRINT CHR$(K);` antes do
`OUT -1,K` para ver o que digitou. RETURN envia o código 13; se o
equipamento remoto espera CR+LF, envie também o 10 em seguida.

### PR#5: PRINT, INPUT e LIST pela serial

**NOVO.** Além de `INP(-1)`/`OUT -1,valor` byte a byte, a serial é
um dispositivo `PR#`, como a tela (`PR#0`), a impressora
(`PR#1`/`PR#2`) e os arquivos do cartão (`PR#3`/`PR#4`): com
`PR#5` ativo, `PRINT` e `LIST` numérico **enviam** pela RS-232 e
`INPUT` **lê** dela, com a mesma formatação e o mesmo parser de
campos dos arquivos sequenciais (Capítulo 14). Não há abertura nem
fechamento de arquivo: ativar o `PR#5` já deixa a serial pronta —
na primeira ativação ela é inicializada em **9600 8N1**; se o baud
já foi configurado pela mailbox (Apêndice F), ele é **preservado**,
na ativação e no uso. Valor acima de 5 dá `?PI ERRO` (`PR#6` em
diante); `PR#0` a `PR#4` funcionam como sempre.

`PR#5` **persiste entre comandos diretos e depois do prompt**, como
`PR#3`/`PR#4`; `PR#1`/`PR#2` voltam à tela no prompt. Reset quente
(warm) volta ao `PR#0` (e fecha os dois arquivos do cartão, como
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

- **`EXIT` com `PR#5`** só volta ao `PR#0` e a execução continua na
  instrução seguinte, **sem fechar arquivo nenhum**
  (`PEEK(240)` = 1, `PEEK(241)` = 0). Não é warm reset.
- **`SAVE`/`LOAD` de nome com `PR#5` não operam** — programa,
  arquivo ou diretório, nome literal ou expressão string
  (`SAVE "X.BAS"`, `LOAD ".."`, `SAVE A$`): `PEEK(240)` = 0,
  `PEEK(241)` = **3**, o BASIC continua e nada é tocado (cartão,
  arquivos abertos e programa ficam como estão; a sintaxe continua
  validada, nome literal inválido dá `?SN ERRO`). Para gravar ou
  carregar, volte ao `PR#0` (programa/diretório) ou ao
  `PR#3`/`PR#4` (arquivo). Nome nu sem aspas continua sendo fita,
  como sempre.
- **As demais operações de cartão não mudam** com `PR#5` ativo, que
  continua ativo depois delas: `LIST ""` lista o diretório na tela,
  e `SAVE*`/`LOAD*` com aspas, `TSAVE` e `TLOAD` com aspas operam no
  cartão — fechando antes os dois arquivos sequenciais, como sempre
  (Capítulo 14).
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
`PR#3` fica aberto enquanto a serial é usada, e o `EXIT` do `PR#5`
não o fecha:

```basic
10 PR#3
20 SAVE "LOG.TXT"
30 PRINT "INICIO"
40 PR#5
50 PRINT "AVISO PELA SERIAL"
60 EXIT
70 PR#3
80 PRINT "FIM"
90 EXIT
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

### PR#: tela, impressora, os dois arquivos do cartão SD e a serial

`PR#0` saída na tela; `PR#1` na impressora; `PR#2` em tela +
impressora; **`PR#3` no arquivo SD 1 e `PR#4` no arquivo SD 2** —
com um deles ativo, `SAVE "NOME"` abre o arquivo daquele `PR#` para
saída (`PRINT`/`LIST` numérico gravam) e `LOAD "NOME"` abre para
leitura (`INPUT` lê campos, `INPUT A$,n` lê bytes); **`PR#5` na
serial RS-232** — `PRINT`/`LIST` numérico enviam e `INPUT` lê
campos/`INPUT A$,n` lê bytes (Capítulo 16); sem
`PR#3`/`PR#4`/`PR#5`, `SAVE "/NOME"`/`LOAD "/NOME"`/`LOAD ".."`
criam e selecionam subdiretórios (Capítulo 14). Valor acima de 5 dá
`?PI ERRO`. `PR#3`/`PR#4`/`PR#5` persistem entre comandos diretos e
depois do prompt; `PR#1`/`PR#2` voltam para a tela no prompt.
Nenhum `PR#0`/`PR#1`/`PR#2`/`PR#5` fecha arquivo: os dois continuam
abertos, cada um na sua posição, e `EXIT` fecha só o do
`PR#3`/`PR#4` ativo (no `PR#5`, `EXIT` só volta ao `PR#0`).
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
dá `?PI ERRO` — **divergência do manual original**, que dizia 0–31);
`SPC(n)` imprime n espaços (n ≥ 0; `SPC(-1)` dá `?PI ERRO`);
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
disso, `?PI ERRO` (`WIDTH 0` e `WIDTH 200` são rejeitados em tela de
32; no mono 64×32 o limite é 64). `WIDTH` só define a largura da
linha de saída; quem ativa modo de texto é o `COLUMN`. Na ROM
original qualquer valor era
aceito e quebrava a tabulação. Mudança de semântica assumida: largura
maior que a tela (por exemplo, largura de impressora) não é mais
aceita. Se a TV corta a direita, `WIDTH 29` ajuda.

Exemplo: `WIDTH 20:PRINT "LINHA CURTA":WIDTH 32` quebra a saída
em 20 colunas e depois volta ao normal.

## Capítulo 18 — Linguagem de máquina: CALL, USR e DEBUG

### CALL e USR

`CALL endereco` chama sub-rotina em código de máquina no endereço
decimal dado; a rotina deve terminar com `RET` (`$C9`). `USR(x)` chama
a rotina apontada pelo vetor em RAM (`$0303`); sem vetor instalado, dá
`?PI ERRO`. O argumento e o resultado passam pelo acumulador float da
ROM — interface para quem já conhece os endereços internos. Os modos
de texto `COLUMN` (Capítulo 12) não instalam gancho de impressão
nem tocam nesse vetor: `USR(x)` continua sendo só da rotina do
usuário, dentro e fora das grades mono/colorida.

Pontos de chamada preservados nesta ROM: a tabela de 33 saltos em
`$C000`, as variáveis de sistema `$0100`–`$01FF`, a tabela original
de 96 palavras (mais os 8 tokens novos `$E0`–`$E7`) e os formatos.
Residente, gate de troca de banco e bootstrap do SD reutilizam código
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

### O monitor DEBUG

O comando `DEBUG` entra no monitor de linguagem de máquina integral,
que mora no banco 0 da EEPROM paginada (o bootstrap do SD ocupa o
mesmo endereço no banco 1, e a troca de banco é automática). Antes de
entrar, os **dois arquivos sequenciais do cartão são fechados** — o
monitor não convive com arquivo aberto. Dentro dele valem os comandos
de uma letra do monitor original (examinar/alterar memória e
registradores, dump, fill, move, executar e voltar ao BASIC), com
breakpoint por `RST $30`. Código de máquina que use os registradores
alternativos (`EXX`/`EX AF`) deve lembrar que o gate de troca de
banco também os usa como área de trabalho durante as operações SD; o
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
`?PI ERRO`.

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
`BEEP=5` dá `?SN ERRO`. Capítulo 11.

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

String de um caractere, código n de 0 a 255; fora disso, `?PI ERRO`.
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
`?FC ERRO`; em `TEXT`: `?TI ERRO`. `GR6:COLOR=3:CIRCLE 64,96,60`.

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
obrigatório: `CLEAR` sozinho dá `?FO ERRO`. `CLEAR 1000` é o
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
sintaxe. Fora de 0–3: `?PI ERRO`. `COLOR=3:PLOT 0,0`.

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
`?PI ERRO`. Capítulos 12 e 14.

Exemplo:

```basic
10 COLUMN 80:PRINT "MONO 64x32"
20 COLUMN 32:PRINT "COLORIDO 32"
30 TEXT:PRINT "NORMAL"
```

### CONT

Retoma programa pausado por `STOP` ou ^C. Sem pausa válida (ou após
editar): `?NC ERRO`.

Exemplo (rode, e no `PAUSA EM 20` digite `CONT`):

```basic
10 PRINT "ANTES"
20 STOP
30 PRINT "DEPOIS"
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

Entra no monitor de linguagem de máquina integral (banco 0 da EEPROM
paginada), fechando antes os dois arquivos sequenciais do cartão.
Capítulo 18.

Exemplo (modo direto; dentro do monitor, `Q` volta ao BASIC):

```basic
DEBUG
```

### DEF FN nome(parametro)=expr

Define função de um parâmetro float; chama-se com `FN nome(expr)`. Em
modo direto: `?DI ERRO`. Parâmetro com sufixo inteiro: erro de
sintaxe.

Exemplo:

```basic
10 DEF FN Y(X)=X*X+1
20 PRINT FN Y(3)
```

### DIM nome(dimensoes)[,...]

Dimensiona array (índices de 0 ao limite dado), de qualquer tipo,
inclusive `DIM A%(100),B!(10)`. Sem `DIM`, primeiro uso cria 0–10.
Redimensionar: `?MR ERRO`.

Exemplo:

```basic
10 DIM A(3),B$(2)
20 A(3)=42:B$(2)="FIM"
30 PRINT A(3);B$(2)
```

### DRAW dx,dy / UNDRAW dx,dy

Linha relativa ao último ponto (deslocamentos podem ser negativos);
`UNDRAW` apaga. Em `TEXT`: `?TI ERRO`; resultado fora da tela:
`?PI ERRO`. **CORRIGIDO:** diagonal de 45° até x=255 não trava mais.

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

### EXIT — CORRIGIDO

Com `PR#3`/`PR#4` ativo: fecha só o arquivo daquele `PR#`, volta ao
`PR#0` e a execução continua; sem arquivo naquele `PR#`, código 3
em `PEEK(241)`, sem parar. Com `PR#5` ativo: só volta ao `PR#0` e
continua, sem fechar arquivo nenhum. Sem `PR#3`/`PR#4`/`PR#5`: warm
reset por comando,
restaurando o estado do sistema, fechando os dois arquivos e voltando
ao BASIC **preservando programa e inteiros ativados**, limpando
variáveis. Antes: apagava o programa e não restaurava nada. Para
apagar, use `NEW`. Capítulos 14 e 15.

Exemplo (com `PR#3` e arquivo aberto, fecha só ele; sem arquivo, código 3 e continua):

```basic
10 PR#3
20 EXIT
30 PRINT "CODIGO: ";PEEK(241)
```

### EXP(x)

e elevado a x. Estouro: `?SE ERRO`; x muito negativo: 0.

Exemplo:

```basic
PRINT EXP(0);EXP(1)
```

### FAST / SLOW — CORRIGIDO (SLOW)

`SLOW` liga a pausa breve entre comandos (flag 864 = 1); `FAST`
desliga. Na ROM original `SLOW` caía no `SET` e dava erro.

Exemplo:

```basic
10 SLOW:PRINT PEEK(864)
20 FAST:PRINT PEEK(864)
```

### FOR var=inicio TO fim [STEP passo] … NEXT [var]

Laço contado; teste só no `NEXT` (corpo executa ao menos uma vez);
`STEP 0` não termina. Variável pode ser `I%`/`I!` com `STEP` inteiro.
`NEXT` sem `FOR`: `?NF ERRO`.

Exemplo:

```basic
10 FOR I=1 TO 3 STEP 1
20 PRINT I;
30 NEXT I
```

### FRE(expr) / FRE(a$)

`FRE(0)`: memória livre numérica — sem programa, 47.382 no boot,
após `COLUMN`/operações SD, e 47.370 com `CLEAR2` ativo.
`FRE("")`: espaço de strings livre.

Exemplo:

```basic
PRINT FRE(0);FRE("")
```

### FN nome(expr)

Chama função definida com `DEF FN`.

Exemplo:

```basic
10 DEF FN D(X)=2*X
20 PRINT FN D(21)
```

### GOSUB linha / RETURN

Sub-rotina e retorno. `RETURN` sem `GOSUB`: `?RG ERRO`.

Exemplo:

```basic
10 GOSUB 100
20 PRINT "VOLTOU":END
100 PRINT "SUB-ROTINA"
110 RETURN
```

### GOTO linha

Desvio incondicional. Linha inexistente: `?LI ERRO`.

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
x 0–127, y 0–191. `PRINT` escreve na VRAM gráfica; volte com `TEXT`
para texto.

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

Limpa a tela de texto, cursor no canto superior esquerdo.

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
byte da porta, como no original. **NOVO, só na B/PL48:**
`INP(-1)` devolve o byte da RS-232 sem bloquear (-1 sem dado,
0–255 consumindo; auto-init 9600 8N1 se nunca inicializada,
preservando baud da mailbox; erro de linha devolve o byte com
`PEEK(724)` = 2) e `INP(-2)` devolve a tecla da fila PS/2 sem
bloquear (-1 sem tecla; código ASCII/especial ABNT2/US
consumindo; uma tentativa por chamada — modificador/frame/
resposta dão -1, repita em laço; não inicializa o teclado).
Outra porta negativa: `?PI ERRO` (na A/original, qualquer porta
negativa dá `?PI ERRO`). Capítulo 16.

Exemplo (espera byte serial por até 2 s e lê; status da Centronics
é `INP(12)`, 88 = pronta):

```basic
10 WAIT -1,1,0,2
20 IF PEEK(62)=1 THEN PRINT "SEM DADO":END
30 PRINT INP(-1)
```

### INPUT ["prompt";] var[,var...] | INPUT A$,n — NOVO (quantidade)

Lê dados do teclado. Dado inválido: `?REENTRE DADOS` e pede de novo —
**CORRIGIDO** (antes: `?SN ERRO`). Sobrando dado: `?IGNOROU EXTRA`.
Em modo direto: `?DI ERRO`. `INPUT AB!` é exato. **NOVO:** com
`PR#3`/`PR#4` e arquivo de leitura aberto por `LOAD "NOME"`, lê
campos do cartão SD (também em modo direto); sem arquivo, fim de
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

Exemplo (teclado; com arquivo aberto no `PR#3`/`PR#4`, lê do cartão — Capítulo 14; com `PR#5`, lê da serial — Capítulo 16):

```basic
10 INPUT "SEU NOME ";N$
20 INPUT "IDADE";A
30 PRINT "OLA ";N$;A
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

### LEFT$(a$,n) / RIGHT$(a$,n) / MID$(a$,i[,n])

Pedaços de string, com clamp nas bordas; `MID$` é 1-based e `i ≤ 0`
dá `?PI ERRO`. Capítulo 13.

Exemplo:

```basic
10 A$="ABCDE"
20 PRINT LEFT$(A$,2);RIGHT$(A$,2);MID$(A$,2,3)
```

### LEN(a$)

Comprimento da string. Literal acima de 255 caracteres dá `?FC ERRO`
— **CORRIGIDO** (antes o comprimento dava a volta).

Exemplo:

```basic
PRINT LEN("MC-1000")
```

### LET var=expr

Atribuição; `LET` é opcional. Conversões e erros no Capítulo 5
(`?SE` fora da faixa do inteiro, `?TI` tipo errado).

Exemplo:

```basic
10 LET A=40+2
20 PRINT A
```

### LIST [faixa]

Lista o programa ou faixa de linhas (`LIST 50-90`, `LIST 50-`,
`LIST -90`). ^S pausa, ^C interrompe; tecla segurada não congela —
**CORRIGIDO**. **NOVO:** `LIST ""`/`LIST "*"` lista o diretório atual
do cartão SD na tela, subdiretórios com `<DIR>`, fechando os dois
arquivos sequenciais antes; `PEEK(240)` guarda a quantidade de
entradas. Outro padrão (`"*.BAS"`) dá `?SN ERRO`. Com `PR#3`/`PR#4` e
arquivo de saída aberto naquele `PR#`, o `LIST` numérico grava no
arquivo; com `PR#5`, envia a listagem pela serial. Capítulos 14 e 16.

Exemplo (a segunda forma lista o diretório do cartão SD):

```basic
LIST 10-30
LIST ""
```

### LOAD "nome" | LOAD expr$ | LOAD nome / LOAD* matriz[,"nome"|,expr$] — NOVO (cartão)

Com aspas e **`PR#5` ativo**: não opera — código 3 em `PEEK(241)`,
sem parar e sem tocar cartão, arquivos ou programa (Capítulo 16).
Com aspas e **sem `PR#3`/`PR#4`/`PR#5`**: carrega o programa do cartão SD
(diretório atual, fechando os dois arquivos sequenciais antes),
validando antes de apagar o atual; erro não para o BASIC e fica em
`PEEK(240)`/`PEEK(241)` (inexistente: 0/2); `LOAD "/NOME"` entra no
subdiretório `NOME` e `LOAD ".."` sobe ao pai. Com aspas e
**`PR#3`/`PR#4` ativo**: `LOAD "NOME"` abre o arquivo daquele `PR#`
para leitura (`INPUT` lê campos, `INPUT A$,n` lê bytes; `EXIT` fecha
só ele). `LOAD* AB,"ARQ.BIN"` carrega dados de matriz do cartão,
fechando os dois arquivos antes. Sem
aspas: fita, pelo nome de até 5 caracteres — **CORRIGIDO:**
cabeçalho inválido rejeitado sem escrever memória, leitura com
timeout, paridade com retry, retorno com interrupções restauradas.
Capítulo 14.

Exemplo (programa do cartão; nome por expressão também vale):

```basic
LOAD "MEUPROG.BAS"
PRINT PEEK(240);PEEK(241)
```

### LOG(x)

Logaritmo natural. x ≤ 0: `?PI ERRO`.

Exemplo:

```basic
PRINT LOG(10)
```

### NEW

Apaga programa e variáveis.

Exemplo (modo direto; apaga programa e variáveis):

```basic
NEW
PRINT FRE(0)
```

### NEXT [var]

Fecha o `FOR`. Sem `FOR` correspondente: `?NF ERRO`.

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
seguinte; negativo ou acima de 255: `?PI ERRO`.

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
Porta 0–255: como no original. **NOVO, só na B/PL48:**
`OUT -1,valor` envia `trunc(valor) AND 255` pela RS-232 (timeout
não para o BASIC: `PEEK(724)` = 1; 0 quando envia) e
`OUT -2,valor` envia comando ao teclado PS/2 (`PEEK(724)`: 0 ok,
1 timeout, 2 sem ACK; a resposta fica no fluxo cru e o próximo
`INP(-2)` a descarta — a função 17 da mailbox a lê). Outra porta
negativa: `?PI ERRO` (na A/original, qualquer porta negativa dá
`?PI ERRO`). Capítulo 16; baud e funções avançadas no Apêndice F.

Exemplo (envia `A` pela serial e confere; teste de presença do
CH376 continua `OUT 9,6:OUT 8,87:PRINT INP(8)`, imprime 168):

```basic
10 OUT -1,65
20 PRINT "ENVIO: ";PEEK(724)
```

### PEEK(endereco)

Lê byte da memória. Endereço trunca em 16 bits. Úteis: **62
resultado do último `WAIT`** (0 condição, 1 timeout; Capítulo 16),
**240 resultado da última operação SD e 241 código de erro SD**
(0–8; Capítulo 14), 262 modo, 283 tecla, 285 tecla pressionada,
724 resultado da última operação serial/PS/2 ou da mailbox,
864 `FAST`/`SLOW` (Apêndice E).

Exemplo (resultado/código da última operação SD e flag do bip):

```basic
10 LIST ""
20 PRINT PEEK(240);PEEK(241);PEEK(242);PEEK(243);PEEK(244)
```

### PLOT x,y [TO x,y ...] / PLOT TO x,y

Ponto e polilinha com a cor atual, coordenadas absolutas do modo.
Em `TEXT`: `?TI ERRO`; fora da faixa: `?PI ERRO`. **CORRIGIDO:**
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

### PR#0 | PR#1 | PR#2 | PR#3 | PR#4 | PR#5 — NOVO (PR#3/PR#4/PR#5)

Destino de `PRINT`/`LIST` numérico e fonte de `INPUT`: `PR#0` tela;
`PR#1` impressora; `PR#2` tela + impressora; `PR#3` arquivo SD 1 e
`PR#4` arquivo SD 2 (`SAVE "NOME"` abre o arquivo daquele `PR#` para
saída, `PRINT`/`LIST` numérico gravam, `LOAD "NOME"` abre para
leitura, `INPUT` lê, `EXIT` fecha só o daquele `PR#`); `PR#5` serial
RS-232 (`PRINT`/`LIST` numérico enviam, `INPUT` lê campos e
`INPUT A$,n` lê bytes; init 9600 8N1 na primeira ativação,
preservando baud configurado; `EXIT` só volta ao `PR#0`, sem fechar
arquivo; `SAVE`/`LOAD` de nome não operam, código 3).
`PR#0`/`PR#1`/`PR#2`/`PR#5` não fecham arquivo nenhum. Acima de 5:
`?PI ERRO`. `PR#3`/`PR#4`/`PR#5` persistem após o prompt;
`PR#1`/`PR#2` voltam à tela no prompt; warm volta ao `PR#0`.
**CORRIGIDO:** impressora ausente não trava mais (timeout ~1,4 s).

Capítulos 14 e 16.

Exemplo (arquivo sequencial no cartão e serial; `PR#1`/`PR#2` são a impressora):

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
cláusulas `TAB(n)`/`SPC(n)`/`VTAB(n)`. Em modo gráfico escreve na
VRAM. `VTAB` **CORRIGIDO**; `TAB(0)` dá `?PI ERRO`. Destino pelo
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

### READ var[,var...]

Lê constantes dos `DATA` na ordem. Fim dos dados: `?FD ERRO`.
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

### RESTORE [linha]

Reposiciona a leitura de `DATA` no início (ou na linha dada).

Exemplo:

```basic
10 READ A:PRINT A
20 RESTORE:READ B:PRINT B
30 DATA 42
```

### RETURN

Retorno de `GOSUB`. Sem `GOSUB`: `?RG ERRO`.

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

### SAVE "nome" | SAVE expr$ | SAVE nome / SAVE* matriz[,"nome"|,expr$] — NOVO (cartão)

Com aspas e **`PR#5` ativo**: não opera — código 3 em `PEEK(241)`,
sem parar e sem tocar cartão, arquivos ou programa (Capítulo 16).
Com aspas e **sem `PR#3`/`PR#4`/`PR#5`**: grava o programa no cartão SD
(diretório atual, fechando os dois arquivos sequenciais antes); erro
não para o BASIC e fica em `PEEK(240)`/`PEEK(241)`;
`SAVE "/NOME"` cria subdiretório no atual, sem entrar. Com aspas e
**`PR#3`/`PR#4` ativo**: `SAVE "NOME"` cria/trunca o arquivo daquele
`PR#` e o deixa aberto para saída (`PRINT`/`LIST` numérico gravam;
`EXIT` fecha só ele). `SAVE* AB,"ARQ.BIN"` grava dados de matriz no
cartão, fechando os dois arquivos antes. Sem aspas: fita, nome de até
5 caracteres — **CORRIGIDO:** faixa inválida rejeitada, retorno com
interrupções restauradas. `SAVE`/`LOAD` consomem o resto da linha.
Capítulo 14.

Exemplo (programa no cartão; nome por expressão também vale):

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
dar `?DZ ERRO`.

Exemplo:

```basic
PRINT SIN(0);COS(0);TAN(0)
```

### SOUND nota,duracao,canal

Toca nota (código da tabela de 96 notas), duração 0–255, canal 1–3.
Fora da faixa: `?PI ERRO`. **CORRIGIDO:** não trava mais sem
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

Raiz quadrada — é `SQR`, não `SQRT`. x < 0: `?PI ERRO`.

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

Envelope 0–255, compasso 0–3, canal 1–3. Fora da faixa: `?PI ERRO`.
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

### TLOAD ["nome"] — NOVO (cartão)

Com aspas: carrega bloco binário do cartão SD, fechando os dois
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

Grava bloco binário no cartão SD (token `$E7`; fecha os dois
arquivos sequenciais antes). O nome é literal 8.3 entre aspas, sem
expressão string; endereço e tamanho são expressões numéricas:
`TSAVE "BLOCO.BIN",A+16,N*16`. Grava cabeçalho início/fim + dados,
compatível com `TLOAD "nome"` se o endereço for `$0100`. Tamanho
zero ou fim acima de `$BFFF`: `?PI ERRO`. Encerra a linha: `:` após
os argumentos dá `?SN ERRO`. Resultado em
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
`?PI ERRO`. Livre para o usuário também nos modos de texto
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
Expoente absurdo: `?SE ERRO` — **CORRIGIDO** (antes dava a volta).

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
original: espera para sempre. **NOVO, só na B/PL48:** `tempo` é
float em segundos, resolução de 0,01 s truncada, máximo 655,35;
negativo ou maior dá `?PI ERRO`, string dá `?TI ERRO`, lixo após o
tempo dá `?SN ERRO`, e o tempo exige o `xor` explícito
(`WAIT p,m,0,tempo`). Tempo zero testa uma vez, sem esperar. O
resultado fica em `PEEK(62)` em toda saída: 0 = condição,
1 = timeout (boot frio zera; reset quente/`DEBUG` preservam;
`PEEK(63)` é scratch, não use). Nas portas -1 (RS-232) e -2 (PS/2)
o `WAIT` espera disponibilidade **sem consumir**: pseudo-byte
`$FF` se há dado/tecla, `$00` se não há, com máscara/xor aplicados
como sempre — `WAIT -1,1,0,2` espera byte serial,
`WAIT -2,1,0,5` espera tecla, `WAIT -1,1,1,0.1` espera ausência e
máscara 0 só sai por timeout. Outra porta negativa: `?PI ERRO`.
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
disso, `?PI ERRO`. Antes qualquer valor era aceito e quebrava a
tabulação.

Exemplo:

```basic
10 WIDTH 20:PRINT "LINHA CURTA"
20 WIDTH 32:PRINT "NORMAL"
```

## Apêndice A — Mensagens de erro

Formato: `?XX ERRO` em modo direto, `?XX ERRO EM n` em programa, onde
`XX` é o código e `n` a linha. A lista do Apêndice A do manual de 1985
é imagem na transcrição; a tabela abaixo é a tabela real de códigos
da ROM (19 códigos), com o significado medido nas rotinas que os
geram.

| Código | Significado | Causas típicas |
|---|---|---|
| `?NF` | `NEXT` sem `FOR` | `NEXT` solto; variável de `FOR` reusada em laço interno |
| `?SN` | erro de sintaxe | comando malformado; lixo após o tempo do `WAIT`; `AB%` antes do `CLEAR2`; nome começando com palavra reservada |
| `?RG` | `RETURN` sem `GOSUB` | `RETURN` solto ou caindo em sub-rotina |
| `?FD` | fim dos dados | `READ` além do último `DATA` |
| `?PI` | parâmetro inválido | coordenada/cor/canal fora da faixa; `SQR`/`LOG` fora do domínio; `WIDTH` fora da tela; `TAB(0)`; `USR` sem vetor; `PR#` acima de 5; `TSAVE` com tamanho/endereço fora da faixa; porta negativa outra que -1/-2; tempo do `WAIT` negativo ou acima de 655,35 |
| `?SE` | estouro numérico | float acima de ~1,7×10³⁸; `1E256`; inteiro fora da faixa ou `+`/`-` estourando |
| `?FM` | falta memória | programa/array/recursão grandes demais |
| `?LI` | linha inexistente | `GOTO`/`GOSUB`/`RUN`/`RESTORE` para linha que não existe |
| `?II` | índice fora da faixa | acesso além do `DIM` |
| `?MR` | redimensionamento | `DIM` repetido no mesmo array |
| `?DZ` | divisão por zero | inclusive `0/0` e `0^-1` |
| `?DI` | só em programa | `INPUT` de teclado/`DEF FN` em modo direto (o `INPUT` de arquivo com `PR#3`/`PR#4` e o da serial com `PR#5` funcionam direto) |
| `?TI` | tipo incompatível | string em variável numérica e vice-versa; tempo do `WAIT` em string; `PLOT`/`CIRCLE` em `TEXT`; comandos gráficos dentro dos modos de texto `COLUMN` |
| `?FC` | chamada de função inválida | literal de string acima de 255; raio de `CIRCLE` fora de 0–127 |
| `?CL` | string longa demais | concatenação acima de 255 caracteres |
| `?CC` | expressão de string complexa demais | temporários de string esgotados numa expressão só |
| `?NC` | não pode continuar | `CONT` sem pausa válida |
| `?FI` | recurso indisponível | operação inválida para o recurso (ex.: nome de arquivo SD inválido) |
| `?FO` | falta operando | expressão ou comando incompleto |

Mensagens que não são erro: `OK` (prompt), `PAUSA EM n` (`STOP`/^C),
`?REENTRE DADOS` (dado inválido no `INPUT`, pede de novo),
`?IGNOROU EXTRA` (dado sobrando no `INPUT`) e
`REBOBINE A FITA E / REAPERTE O BOTAO PLAY` (cassete pedindo a fita).

## Apêndice B — Palavras reservadas

São 104 palavras-chave tokenizadas: as 96 originais, na mesma
tabela e com os mesmos tokens (`$80`–`$DF`), mais 8 novas
(`$E0`–`$E7`). Nome de variável não pode começar com nenhuma
delas — inclusive as novas, em nenhum tipo (`BEEP=5`, `CIRCLE=5`,
`TSAVE=5` dão `?SN ERRO`).

Comandos originais (54): `END FOR NEXT DATA EXIT INPUT DIM READ LET
GOTO RUN IF RESTORE GOSUB RETURN REM STOP OUT ON HOME WAIT DEF POKE
PRINT PR# SOUND GR HGR COLOR TEXT PLOT TRO UNPLOT SET CALL DRAW
UNDRAW TEMPO WIDTH CONT LIST CLEAR LOAD SAVE NEW TLOAD COLUMN AUTO
FAST SLOW EDIT INVERSE NORMAL DEBUG`.

Cláusulas e operadores originais (18): `TAB( TO FN SPC( THEN NOT STEP
VTAB( + - * / ^ AND OR > = <`.

Funções originais (24): `SGN INT ABS USR FRE INP POS SQR RND LOG EXP
COS SIN TAN ATN PEEK LEN STR$ VAL ASC CHR$ LEFT$ RIGHT$ MID$`.

**NOVO — 8 comandos com token próprio:**

| Token | Palavra | Uso |
|---|---|---|
| `$E0` | `CIRCLE` | `CIRCLE X,Y,R`, sem parênteses |
| `$E1` | `BEEP` | liga o bip de tecla |
| `$E2` | `NOBEEP` | desliga o bip de tecla |
| `$E3` | `GR6` | modo gráfico 128×192 em 4 cores |
| `$E4` | `COLOR2` | `COLOR2=n`, segunda paleta |
| `$E5` | `HGR2` | alta resolução preto/verde |
| `$E6` | `CLEAR2` | ativa os inteiros exatos |
| `$E7` | `TSAVE` | `TSAVE "NOME",endereço,tamanho` no cartão SD |

A palavra nova é uma só, colada: `GR 6`, `HGR 2`, `COLOR 2=1` e
`CLEAR 2` (com espaço) são os comandos originais com argumento.
Colado a dígito, o dígito é argumento do comando novo:
`CLEAR25` é `CLEAR2` com argumento 5. `TRON`/`TROF` são o token
`TRO` seguido de `N`/`F`. Sem token próprio, mas parte da sintaxe:
`PR#3`/`PR#4` como dispositivos de arquivo, `PR#5` como
dispositivo serial, `INPUT A$,n` com
quantidade, nome por expressão string em `SAVE`/`LOAD`, os
sufixos de tipo `%` e `!`, as portas -1/-2 de `INP`/`OUT`/`WAIT`
e o tempo do `WAIT` (Capítulo 16). Não existem nesta ROM: `ELSE`, `INKEY$`
(use `PEEK(285)`/`PEEK(283)`), `SCRN`, `SQRT` (é `SQR`), `?` para
`PRINT`.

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
  `PEEK(285)`/`PEEK(283)` fazem o mesmo papel sem hook.
- Programa com recursos novos (`GR6`, `CIRCLE X,Y,R`, `BEEP`/
  `NOBEEP`, `AB%`/`AB!`, `PR#5`, portas -1/-2 de `INP`/`OUT`/`WAIT`
  e timeout do `WAIT` etc.) só roda nesta ROM: na A/original,
  `PR#5` e porta negativa dão `?PI ERRO` e o `WAIT` não tem timeout. Porta 0–255 e
  `WAIT` sem tempo se comportam como no original. as linhas levam os
  tokens novos `$E0`–`$E7`, que a ROM original não conhece. Fitas antigas, `LOAD`/`SAVE`/`TLOAD`,
  Freeway e H.E.R.O. continuam compatíveis.
- Código de máquina: tabela de saltos `$C000`, variáveis de sistema,
  tabela original de 96 palavras e formatos preservados; os 8 tokens
  novos ocupam `$E0`–`$E7`. Residente, gate de troca de banco e
  bootstrap do SD reutilizam código morto comprovado: chamar
  diretamente endereços internos de código morto pode quebrar. Todos
  os comandos BASIC estão presentes; o `DEBUG` é integral no banco 0,
  E/S, tokens novos e bootstrap SD moram no banco 1, driver SD +
  texto `COLUMN` no
  banco 2 e inteiros `CLEAR2` no banco 3, com o bloco comum
  `$FF9F`–`$FFFF` idêntico nos quatro e 36.476 bytes livres na
  EEPROM. Escrever direto na porta `$0A` fora do gate
  troca a ROM debaixo do código em execução.
- Com inteiros ativos, `POKE` nos vetores `$0070`–`$00CB` ou no
  estado de sistema `$006B`–`$006F`/`$019B`–`$01FA` pode quebrar
  inteiros, texto ou cartão.
- Cartão SD: erro de operação não para o BASIC (resultado em
  `PEEK(240)`/`PEEK(241)`, quantidade lida em
  `PEEK(242)`/`PEEK(243)`); operação SD não sequencial
  fecha os dois arquivos sequenciais antes.

### Esta ROM, em resumo

Imagem `pl48-27c512.bin` (64 KiB, 4 bancos de 16 KiB, CRC32
`c29d2f5c`; por banco: `9a283fc4`, `c883bdfb`, `0035d7bb`,
`a5324db2`): banco 0
principal com `DEBUG` integral, banco 1 E/S Centronics/RS-232/PS/2 +
tokens novos `$E0`–`$E7` + bootstrap SD, banco 2 driver
SD + texto `COLUMN` e banco 3 inteiros `CLEAR2`, com o bloco comum
`$FF9F`–`$FFFF` idêntico nos quatro e 36.476 bytes livres na EEPROM.
Com a PL48 conectada são sempre 48 KiB de RAM, banner
`MC-1000B CCE COLOR COMPUTER` e `47386 BYTES`; `FRE(0)` sem programa
vale 47.382 no boot/`COLUMN`/SD e 47.370 com `CLEAR2`. Cartão SD por
`PR#3`/`PR#4` (dois arquivos sequenciais, `INPUT A$,n`), programa,
matriz e binário com aspas, `TSAVE`, subdiretórios e resultado em
`PEEK(240)`–`PEEK(243)`; o cartão guarda só arquivos do usuário, e
`CLEAR2`/`COLUMN` ativam de imediato, direto da ROM. RS-232 como
dispositivo `PR#5` (`PRINT`/`LIST`/`INPUT`), RS-232 e PS/2 por
`INP`/`OUT` -1/-2 e `WAIT` com timeout em segundos
(resultado em `PEEK(62)`), Capítulo 16; mailbox como acesso
avançado, Apêndice F.

## Apêndice D — As 25 correções, uma a uma

Resumo para o programador; o registro técnico completo (endereços
e patches) está nos documentos da ROM. “Antes” é a ROM original.

| # | Correção | Antes → agora |
|---:|---|---|
| 1 | Tecla segurada | congelava o BASIC/LIST → não congela; `PEEK(285)`/`PEEK(283)` como `INKEY$`; ^C quebra sem soltar, ^S pausa, espaço freia |
| 2 | Diagonal `PLOT` 45° até x=255 | laço infinito → termina, nos dois sentidos |
| 3 | `SLOW` | caía no `SET` e dava erro → liga a flag 864; `FAST` desliga |
| 4 | `VTAB(n)` | cursor fora da VRAM → linha certa, coluna preservada, 32/80 colunas |
| 5 | `CHR$(12)` e ^H/^J/^K/^L | cursor não avançava na tela → avança; última célula bipa e fica |
| 6 | `CHR$(127)` DEL | impresso como caractere → apaga uma célula à esquerda e recua uma |
| 7 | `ESC =` posicionar | uma linha abaixo em 32 colunas → linha/coluna certas, codificação crua e +32 |
| 8 | `JSTICK` (código de máquina) | desvio para o meio da varredura → todas as teclas retornam; colisões S/C e L/;/M mantidas como sinônimos |
| 9 | Cassete sem validação | cabeçalho inválido carregava ~64 KiB sobre tudo → rejeitado sem escrever; paridade com retry |
| 10 | Leitura de fita sem timeout | esperava para sempre → timeout ~3,9 s/fase, limites de pulso, mensagem e retry |
| 11 | Scroll | última linha recebia lixo de além da VRAM → copia certo e limpa a última linha |
| 12 | Expoente de número | `1E256` = 1 → `?SE ERRO`; `1E-999` = 0; cancelamento legítimo exato |
| 13 | Literal de string > 255 | comprimento dava a volta (`LEN` 256 = 0) → `?FC ERRO` |
| 14 | `INPUT` dado inválido | `?SN ERRO` → `?REENTRE DADOS` e pede de novo |
| 15 | `SAVE`/`LOAD`/`TLOAD` | retornavam com interrupções desligadas → restauram; jogo entra com `EI` |
| 16 | Bip/leitura do AY | religavam interrupções sem avisar → preservam o estado do chamador |
| 17 | IRQ de música × AY | monopolizava o chip → restaura direção das portas combinada aos tons |
| 18 | Varredura de teclado × AY | assumia direção deixada por outro → configura a própria direção |
| 19 | Bip × AY | destruía registradores/sombra → salva e restaura |
| 20 | Shape/placar/record (código de máquina) | sem limite de VRAM/valor/ponteiro → limites conferidos, fora não escreve |
| 21 | `SOUND` sem IRQ | travava esperando o canal → descarta a nota; com IRQ, espera com teto ~7,3 s |
| 22 | `WIDTH` | qualquer valor aceito, quebrava tabulação → valida 1..largura da tela, fora `?PI ERRO` |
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
| 240 (`$00F0`) | resultado/quantidade da última operação SD ou serial `PR#5`: 1 sucesso, 0 falha/não encontrado/timeout; no `LIST ""`, quantidade de entradas; no `INPUT A$,n`, bytes lidos (Capítulos 14 e 16) |
| 241 (`$00F1`) | código de erro SD/serial `PR#5` 0–8 (Capítulos 14 e 16) |
| 242 (`$00F2`) | quantidade de bytes lida na última operação de leitura, byte baixo |
| 243 (`$00F3`) | quantidade de bytes lida na última operação de leitura, byte alto |
| 244 (`$00F4`) | flag do bip de tecla: 1 = ligado (`BEEP`), 0 = desligado (`NOBEEP`) |
| 262 (`$0106`) | flag de modo: 255 = BASIC, 0 = jogo, 1 = carregando. Não use `POKE` como atalho (Capítulo 15) |
| 283 (`$011B`) | `KEY0`: código da última tecla detectada |
| 284 (`$011C`) | cópia de `KEY0` consumida pela varredura |
| 285 (`$011D`) | em BASIC: ≠ 0 se há tecla pressionada; em jogo: `KEY2` |
| 286 (`$011E`) | em BASIC: código da tecla já tratado; em jogo: `KEY3` |
| 288 (`$0120`) | hook `JOB` (chamado na varredura). Não instale a rotina antiga do Ensjo nesta ROM |
| 304 (`$0130`) | hook do cursor: `POKE 304,201` cursor estável, `POKE 304,195` piscante |
| 349 (`$015D`) | coluna atual do cursor |
| 724 (`$02D4`) | resultado da última operação serial/PS/2 (`INP`/`OUT` -1/-2) ou da mailbox: 0 ok, 1 timeout/sem dado, 2 erro/sem ACK (Capítulo 16, Apêndice F) |
| 725 (`$02D5`) | valor devolvido pela última chamada da mailbox (Apêndice F) |
| 864 (`$0360`) | flag `FAST` (0) / `SLOW` (1) |
| 910 (`$038E`) | coluna interna do `PRINT` (ver resíduo no Capítulo 7) |

Driver SD, texto e inteiros moram na ROM paginada; em RAM ficam só
estado e buffers de sistema (`$006B`–`$006F`, `$019B`–`$01FA`,
`$0280`–`$02FF`). Com inteiros ativos, vetores em `$0070`–`$00CB`.
`FRE(0)` sem programa: 47.382 no boot/`COLUMN`/SD, 47.370 com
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

Funções: 1 init Centronics, 2 status, 3 envia byte; 4 baud serial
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

*Fim do Manual do BASIC MC-1000B (ROM MC-1000B paginada de 64 KiB, expansão PL48 com cartão SD).
Estrutura e cobertura a partir do Manual de Instruções e BASIC da CCE
(1985), transcrição em
<https://sites.google.com/site/ccemc1000/manual-do-basic>;
comportamento, correções e recursos novos conferidos na ROM e nos
documentos da ROM MC-1000B.*
