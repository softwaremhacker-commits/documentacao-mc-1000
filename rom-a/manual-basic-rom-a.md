# Manual do BASIC da ROM A do MC-1000

## ROM A de 16 KiB (fita cassete; inteiros e escrita gráfica por payload de fita)

Preparado por Marcelo Coelho Silva.

> **MC-1000A CCE COLOR COMPUTER** · **14618 BYTES** (16 KiB)
>
> Manual em português brasileiro para programador BASIC. Ele descreve a
> **ROM A**: as 25 correções de lógica, os modos `GR6`/`HGR2`, as
> paletas `COLOR=n`/`COLOR2=n`, o comando `CIRCLE X,Y,R` com plot
> direto na VRAM, `BEEP`/`NOBEEP`, a função `INKEY$`, o `TSAVE`, os
> inteiros exatos `AB%`/`AB!`, os modos de texto **mono 64×32**
> (`COLUMN 80`) e **colorido 32 colunas** (`COLUMN 32`), o `PRINT` e o
> `HOME` legíveis em modo gráfico e as funções `INPUT$`/`PUT$` de
> bloco da VRAM. O código dos inteiros e o da escrita gráfica não mora
> na ROM: são **payloads numerados** carregados de fita na primeira
> ativação — o tipo 1 (inteiros, bloco `INT32`), ativado pelo
> `CLEAR2`, e o tipo 2 (gráficos/texto, bloco `TXPRN`), ativado pelo
> `COLUMN` **ou pelo `GR6`** — e empilhados no topo da RAM detectada
> (16, 32 ou 48 KiB), em qualquer ordem. Depois da primeira carga,
> repetir o ativador não pede fita de novo. O armazenamento é só a
> fita cassete: `SAVE`/`LOAD`/`SAVE*`/`LOAD*`/`TLOAD` pelo nome de até
> 5 caracteres, como sempre, e o `TSAVE` pelo nome literal de 1 a 12
> caracteres (Capítulo 14). Para linguagem de máquina há ainda os 6
> vetores avulsos de salto (Capítulo 17). As instruções das expansões
> de armazenamento e da placa PL48 (`KILL`/`RENAME`/`COPY`/`MOVE`/
> `FORMAT`, `PR#3`–`PR#6`) são **reconhecidas** nesta ROM e falham com
> `?FI ERRO` por limitação de hardware — não como erro de sintaxe
> (Capítulo 16). **Nenhum comando original foi sacrificado.**
>
> Este é um de quatro documentos do conjunto da ROM A:
> `manual-basic-rom-a.md` (este, uso do BASIC),
> `manual-payloads-rom-a.md` (payloads numerados, ativação, memória),
> `manual-referencia-rom-a.md` (arquitetura e linguagem de máquina) e
> `manual-conversao-rom-a.md` (voltar ao MC-1000 original).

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

Os exemplos e comportamentos descritos seguem a imagem vigente da
ROM A (`MC1000_ROM_A.zip`, CRC32 do zip `ef03bf1c`, com
`mc1000.ic17` CRC32 `c551f159` e `mc1000.ic12` CRC32 `70f05876`, em
minúsculas; no emulador, o zip vai para a pasta de ROMs renomeado
para `mc1000.zip`). O residente ocupa 1.626 de 1.674 bytes
fragmentados (folga de 48 bytes; 88 bytes de folga conhecida no
total, em fragmentos de 2 bytes ou mais). Os payloads de fita são o
bloco `INT32` (tipo 1, 2.215 bytes, CRC32 `0eef723a`) e o bloco
`TXPRN` (tipo 2, 2.672 bytes, CRC32 `50c76f49`): ROM e fitas andam
juntas — fita de payload de desenho anterior é recusada com `?FI
ERRO`, sem ativar nada. A tabela de RAM livre deste manual
(`FRE(0)` 14.614 no boot, 12.655 só com inteiros, 12.198 só com
gráficos/texto e 9.983 com os dois, em 16 KiB) foi medida na imagem
anterior `af0b9abc`, com os mesmos tamanhos de payload; a imagem
vigente `ef03bf1c` difere no código residente, e a medição deve ser
reconfirmada nela antes de qualquer publicação. Se algo aqui
divergir do que a máquina mostrar, a máquina vence — e vale anotar a
divergência.

## Sumário

- Capítulo 1 — Introdução: o que é a ROM A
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
- Capítulo 12 — Gráficos e cores: TEXT, GR, GR6, HGR, HGR2, CIRCLE
- Capítulo 13 — Strings, matrizes e bloco da VRAM (`INPUT$`/`PUT$`)
- Capítulo 14 — Fita cassete e payloads numerados: CLEAR2, COLUMN, GR6, SAVE, LOAD, TSAVE, TLOAD
- Capítulo 15 — Sistema: memória, PEEK/POKE, portas, modo de jogo
- Capítulo 16 — Outros comandos: PR#, TRON/TROF, TAB/SPC/VTAB, WIDTH
- Capítulo 17 — Linguagem de máquina: CALL, USR e os vetores avulsos
- Capítulo 18 — O monitor DEBUG
- Capítulo 19 — Precisão numérica na prática
- Capítulo 20 — Referência alfabética de comandos e funções
- Apêndice A — Mensagens de erro
- Apêndice B — Palavras reservadas
- Apêndice C — Compatibilidade
- Apêndice D — As 25 correções, uma a uma
- Apêndice E — Variáveis de sistema úteis

## Capítulo 1 — Introdução: o que é a ROM A

O MC-1000 é o microcomputador colorido da CCE, com BASIC residente em
ROM de 16 KiB (`$C000`–`$FFFF`), vídeo do tipo MC6847, som de três
canais (AY-3-8910) e armazenamento em fita cassete. Um programa é uma
sequência de instruções numeradas que o interpretador executa linha a
linha; BASIC (*Beginner's All-purpose Symbolic Instruction Code*) é a
linguagem dessas instruções.

A **ROM A** (banner `MC-1000A`) é a edição corrigida e ampliada dessa ROM para a
máquina de 16 KiB, sem expansão. Ela mantém os 96 tokens
originais sem alterá-los, acrescenta 16 tokens novos
(`$E0`–`$EF`: `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`, `COLOR2`,
`HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`, `KILL`, `RENAME`, `COPY`,
`MOVE`, `INPUT$`, `PUT$` e `FORMAT` — Apêndice B; os de arquivo e o
`FORMAT` só executam com a expansão de armazenamento), o formato de
programa e o formato de fita do BASIC original, corrige os 25 erros
de lógica conhecidos e soma gráficos novos, inteiros exatos e modos
de texto com minúsculas. O código dos inteiros e o da escrita
gráfica vem em fita (payloads numerados) e mora no topo da RAM
detectada depois da primeira ativação; a ROM em si continua sendo uma só, de 16 KiB, com o
monitor `DEBUG` integral. Ao ligar, o banner diz
`MC-1000A CCE COLOR COMPUTER` e `14618 BYTES`. Em resumo, o que muda
para quem programa:

| Recurso | Estado |
|---|---|
| 25 erros de lógica da ROM original | **CORRIGIDO** (Apêndice D) |
| Tecla segurada durante o programa | **CORRIGIDO**: não congela mais; ^C quebra, ^S pausa, espaço só freia em `SLOW` (Capítulo 8) |
| `INKEY$` | **NOVO**: função de string sem parênteses; `""` sem tecla, 1 caractere com tecla, sem bloquear (Capítulo 8) |
| `GR6` 128×192 em 4 cores | **NOVO** |
| `COLOR2=n` (segunda paleta) | **NOVO** |
| `HGR2` preto/verde | **NOVO** (o `HGR` sempre foi preto/branco) |
| `CIRCLE X,Y,R`, R até 127 | **NOVO** |
| `BEEP` / `NOBEEP` | **NOVO**: liga/desliga só o bip de tecla (Capítulo 11) |
| `TSAVE "NOME",endereco,tamanho` | **NOVO**: grava bloco de máquina em fita, no formato que o `TLOAD` lê (Capítulo 14) |
| `AB%` inteiro de 16 bits, `AB!` de 32 bits exatos | **NOVO**, via `CLEAR2` (bloco `INT32` carregado de fita) |
| `CLEAR2` | **NOVO**: carrega os inteiros da fita na primeira vez e ativa; depois, só limpa |
| Texto mono 64×32 e colorido 32 colunas | **NOVO**, via `COLUMN` (payload tipo 2, bloco `TXPRN` de fita, carga única) |
| `PRINT`/`HOME` legíveis em gráfico | **NOVO**, com o payload tipo 2 carregado (por `COLUMN` ou `GR6`): grade sobre o desenho, sem sair do modo |
| `INPUT$(X,Y,M,N)` / `PUT$(W$,X,Y,M,N)` | **NOVO**: bloco retangular da VRAM ↔ string, após ativar o payload tipo 2; antes, `?FC ERRO` (Capítulo 13) |
| `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`, `PR#3`–`PR#6` | reconhecidos; sem a expansão, `?FI ERRO` por limitação de hardware |
| `FAST`/`SLOW` | **CORRIGIDO**: em `FAST`, espaço sem efeito e teclado rareado 1 em 8 comandos; em `SLOW`, leitura a cada comando e espaço freia (Capítulo 8) |
| Fita cassete | único armazenamento: `SAVE`/`LOAD`/`SAVE*`/`LOAD*`/`TLOAD` como sempre e o novo `TSAVE`, com as correções do Capítulo 14 |
| Monitor `DEBUG` | integral, na ROM |
| 6 vetores avulsos de salto | **NOVO** (extensão A/B): `PLOT_POINT` `$CCB7`, `LINE_DRAW` `$D48F`, `GFX_CLEAR` `$D4D9`, `VRAM_SHOW` `$DB39`, `VRAM_HIDE` `$F8A4`, `PRINT_INT` `$FCFD` sem sinal — programa que os usa não roda na original (Capítulo 17) |

Programas antigos rodam iguais, com as exceções de comportamento
corrigido listadas no Apêndice C — a principal é remover o hook `JOB`
do Ensjo, que ficou desnecessário e é incompatível com esta ROM.

## Capítulo 2 — Instalando e ligando

### No emulador (MAME4droid)

1. Faça backup do seu `mc1000.zip` atual.
2. Renomeie `MC1000_ROM_A.zip` para **`mc1000.zip`** e
   coloque na pasta de ROMs (dentro vão `mc1000.ic12` e
   `mc1000.ic17`, em minúsculas — o MAME no Android diferencia
   maiúsculas de minúsculas nos nomes).
3. Inicie o MC-1000 e confira o banner
   `MC-1000A CCE COLOR COMPUTER`, `14618 BYTES` e o prompt `OK` com o
   cursor piscante.
4. Para os recursos novos, monte a fita correspondente no cassete do
   emulador antes do primeiro uso: a fita do bloco `INT32` para o
   `CLEAR2`, a do bloco `TXPRN` para o `COLUMN` ou para o primeiro
   `GR6`. Quando o comando pedir para rebobinar e apertar o play,
   aperte o play do cassete virtual. Depois da primeira carga de cada
   payload, a fita não é mais pedida (Capítulo 14 e
   `manual-payloads-rom-a.md`).

### No hardware original

O procedimento de 1985 continua válido: TV PAL-M no canal 13 pelo cabo
RF (balun), fonte de 9 V DC conferindo a voltagem da rede (110/220 V),
gravador cassete ligado pelos cabos EAR/MIC com volume em torno de 3/4
do máximo e controles de tom no meio. Nunca conecte ou desconecte
periférico com o micro ligado. Para os blocos `INT32` e `TXPRN`, monte a fita do bloco antes do
primeiro ativador (`CLEAR2`, `COLUMN` ou `GR6`) e aperte o play
quando o pedido de rebobinar aparecer.

### O teclado

Só há letras maiúsculas: o SHIFT combinado a uma letra produz um dos
26 comandos mais usados com uma tecla só (a lista impressa no teclado;
na transcrição do manual essa tabela é imagem e não foi recuperada —
os comandos em si estão todos no Capítulo 20). Ao apertar uma tecla
ouve-se um bip, exceto em programas que o suprimem (jogos) ou
depois de um `NOBEEP` (Capítulo 11); `BEEP` religa. Exemplo
direto: `NOBEEP` cala o bip de tecla e `BEEP` volta a ligá-lo.

Teclas especiais:

- **RETURN** encerra cada entrada: linha de comando, linha de programa
  ou resposta a `INPUT`.
- **RUBOUT** apaga o caractere à esquerda do cursor ao digitar.
- **CTRL** combina com outra tecla: neste manual, `^C` significa CTRL+C.
  Os controles que importam estão no Capítulo 7 e na referência.
- **SHIFT+RESET** é o reset quente (*warm reset*): **CORRIGIDO** — ele
  restaura vetor de interrupção, hooks, modo BASIC, vídeo texto de 32
  colunas, `PR#0`, `FAST` e silencia o som, **preservando o programa**
  (variáveis são limpas). Os inteiros do `CLEAR2` continuam ativos e
  o modo de texto do `COLUMN` desliga, mas reativar é sem fita. Na
  ROM original ele não restaurava estado nenhum e apagava o
  programa. Desligar e religar é o reset frio: programa, inteiros e
  texto se perdem, como no boot normal.
- **@** apaga a linha corrente inteira durante a digitação (ela continua
  na tela, mas sai do buffer).

Durante a execução: **^C** interrompe (`PAUSA EM n`, retomável com
`CONT`), **^S** pausa até outra tecla ser apertada e solta (nos dois
modos), e **espaço** só tem efeito em `SLOW`, onde provoca uma pausa
breve a cada comando enquanto segurado; em `FAST` o espaço não
atrapalha a execução. **CORRIGIDO:** na ROM original, segurar *qualquer* tecla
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
ou o novo `GR6`, com `COLOR=n` — repare no sinal de igual. Atenção:
o primeiro `GR6` carrega o payload gráfico/texto da fita (Capítulo
14); monte a fita do bloco `TXPRN` antes, ou rode o exemplo depois
de um `COLUMN` já feito:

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

Exemplo: `PRINT (12 AND 10);(12 OR 10);NOT 0` imprime
` 8  14 -1`. Empate de prioridade resolve da esquerda para a direita. Não há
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

> **Divergência do manual original:** ele descreve os reais como “seis
> dígitos após a vírgula” e faixa de 1E±38; o real é 6 dígitos
> significativos impressos sobre mantissa de ~7 dígitos, faixa
> ±1,7×10³⁸. O Capítulo 19 mostra como tirar precisão prática disso —
> e dos inteiros novos.

### Palavras reservadas

São 105 palavras-chave tokenizadas: as 96 originais, sem
alteração, mais 9 novas com token próprio (`$E0` `CIRCLE`,
`$E1` `BEEP`, `$E2` `NOBEEP`, `$E3` `GR6`, `$E4` `COLOR2`,
`$E5` `HGR2`, `$E6` `CLEAR2`, `$E7` `TSAVE`, `$E8` `INKEY$` —
Apêndice B). Nome de variável não pode começar com palavra
reservada: `TOTAL=5` dá `?SN ERRO`, porque tokeniza `TO`+`TAL`;
`PRINTX=5` idem — e `CIRCLE=5` e `BEEP=5` também não valem
mais como variável, porque `CIRCLE` e `BEEP` são comandos, e
`INKEY$` é função reservada. Programas antigos tokenizam
idênticos: os 96 tokens originais não mudaram.
Espaços são em geral ignorados: `GO TO` e `FORI=1TO3`
funcionam. Repare no caso do `CLEAR2`: `CLEAR25` tokeniza
`CLEAR2` seguido de `5` (é o `CLEAR2` com espaço de strings
5); já `CLEAR 25`, com espaço, é o `CLEAR` original com 25.


## Capítulo 5 — Variáveis e tipos

### Os quatro tipos

| Sintaxe | Tipo | Faixa | Bytes do valor | Precisão |
|---|---|---|---:|---|
| `AB` | float (MBF) | ±2,9×10⁻³⁹ a ±1,7×10³⁸ | 4 | ~6–7 dígitos |
| `AB$` | string | até 255 caracteres | descritor + caracteres | exata |
| `AB%` | inteiro curto, 16 bits | -32768 a 32767 | 2 | exata |
| `AB!` | inteiro longo, 32 bits | -2147483648 a 2147483647 | 4 | exata |

`AB`, `AB$`, `AB%` e `AB!` são **quatro variáveis distintas**. Os tipos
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
  de sintaxe. Não há tipo `#`. As 9 palavras novas são reservadas
  como as originais: `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`,
  `COLOR2`, `HGR2`, `CLEAR2`, `TSAVE` e `INKEY$` não servem como
  nome de variável nem no início de um nome (`CIRCLE=5` e
  `BEEP=5` dão erro).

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

A passagem explícita entre string e número é por `VAL` e `STR$`:

```basic
10 AB$="42.9":CD%=VAL(AB$):PRINT CD%
20 AB!=2000000001:CD$=STR$(AB!):PRINT CD$
```

Saída: ` 42 ` e ` 2000000001`. `VAL` lê o número do texto (e a
atribuição ao destino trunca e valida como acima:
`AB$="-3.9":CD!=VAL(AB$)` grava `-3`; `VAL("2000000000")` em `AB!`
é exato). `STR$` devolve o número como texto, com todos os dígitos
do inteiro longo e o espaço inicial dos positivos, como no `PRINT`:
`STR$(-32768)` é `"-32768"`, sem espaço.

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
`CHR$(0)` embutido. Exemplo: `A$="MC":PRINT A$+"-1000A"`
imprime `MC-1000A`.

## Capítulo 6 — Pronto para programar

### LET e atribuição

`LET A=4+3+84` atribui; a palavra `LET` é opcional (`A=4+3+84`). Vale
para os quatro tipos, com as conversões do Capítulo 5.

```basic
10 LET A=6*7
20 PRINT A
```

Saída: ` 42 `.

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
32 colunas). **CORRIGIDO:** `VTAB` jogava o cursor para fora da VRAM;
agora `PRINT VTAB(12);"X"` põe o X na linha 12, preservando a coluna.
Detalhes no Capítulo 16.

**PRINT em modo gráfico:** com o payload de texto `TXPRN` já
carregado uma vez (por um `COLUMN` ou `GR6` anterior, sem
precisar repetir a fita), `PRINT` em `GR`/`GR6`/`HGR`/`HGR2` escreve
texto legível numa grade sobre a tela gráfica — 32×10 no `GR`,
32×32 no `GR6`, 64×32 no `HGR`/`HGR2` — com o mesmo cursor, quebra,
rolagem, `TAB`/`SPC`/`VTAB`, zonas, `INVERSE`/`NORMAL` e cores do
modo de texto, sem apagar o desenho fora da grade e sem travar os
comandos gráficos (`PLOT`/`CIRCLE` seguem desenhando sobre o texto;
um novo comando gráfico desativa a grade e a próxima saída a reativa
no modo novo). A grade automática nasce na linha 0; cursor posicionado depois da
entrada no modo segue valendo. `INPUT`, mensagens de erro e `LIST` também saem legíveis na
grade. Sem o payload carregado, `PRINT` em gráfico mantém o
comportamento original de escrever os bytes crus na VRAM gráfica
(útil como cópia rápida de bytes para a VRAM, com `;` no fim).

### HOME, RUN, NEW

- `HOME` limpa a tela e põe o cursor no canto superior esquerdo.
  Funciona direto e em programa. Em modo gráfico, limpa a tela
  gráfica e o cursor volta ao canto **sem sair do modo gráfico**
  (com ou sem o payload de texto carregado); `PLOT` depois do
  `HOME` desenha visível, como antes dele.
- `RUN` executa do início; `RUN 30` executa a partir da linha 30.
  `RUN` limpa variáveis antes.
- `NEW` apaga programa, variáveis, arrays e `DEF FN` e reinicia a
  execução — é o mesmo `NEW` nas três ROMs (token `$AC`, rotina
  `$D9A1`). Não limpa a tela nem o modo de vídeo, não desativa
  `CLEAR2`/`COLUMN`/inteiros e preserva o teto de memória vigente.
  Antes de digitar programa novo, dê `NEW` — senão as linhas velhas
  se misturam com as novas. Contraste: `CLEAR` limpa só
  variáveis/strings/`DATA`/`CONT`, preservando o programa; `EXIT`
  é warm reset — restaura o estado e limpa variáveis, preservando
  o programa (Capítulo 15); `NEW` é o único que apaga o programa.

```basic
10 HOME:PRINT "CANTO SUPERIOR"
20 PRINT "SEGUNDA LINHA"
RUN
RUN 20
NEW
```

O `RUN` executa as duas linhas, o `RUN 20` só a segunda e o
`NEW` apaga o programa.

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
`?SN ERRO`. ^C aborta o `INPUT`. `INPUT AB!` lê inteiro exato de 32 bits depois do `CLEAR2`
(Capítulo 14).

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
Capítulo 7. É só numérico nesta ROM — o `LIST` com string (filtro
de diretório do armazenamento) dá `?FI ERRO` nesta ROM, sem a expansão. Com `PR#1`/`PR#2`, a
listagem vai para a impressora. `AUTO` numera as linhas sozinho a partir de 10
(`AUTO 100` a partir de 100; `AUTO 100-200` com teto); saia com ^C.

```basic
LIST
LIST 10-20
AUTO 100
```

As duas primeiras formas listam o programa inteiro e só as
linhas de 10 a 20; a terceira começa a numeração automática
em 100 (100, 110, 120…), e ^C sai dela.

### REM, END, STOP, CONT

- `REM` comenta: tudo até o fim da linha é ignorado na execução e
  aparece no `LIST`.
- `END` encerra o programa (útil para separar o principal das
  sub-rotinas). Sem `END`, o programa acaba na última linha.
- `STOP` pausa com `PAUSA EM n`; `CONT` retoma de onde parou. ^C
  durante a execução pausa do mesmo jeito e também aceita `CONT`.
- Editar o programa invalida o `CONT` (`?NC ERRO`).

```basic
10 REM EXEMPLO DE PAUSA
20 PRINT "ANTES":STOP
30 PRINT "DEPOIS":END
40 PRINT "NAO CHEGA AQUI"
RUN
CONT
```

O `RUN` imprime `ANTES` e pausa com `PAUSA EM 20`; o `CONT`
retoma, imprime `DEPOIS` e o `END` encerra antes da linha 40.

### CLEAR e CLEAR2 (resumo)

`CLEAR` zera variáveis, strings, `DATA` e `CONT`, sem apagar o
programa: `CLEAR`, `CLEAR 1000` (1000 bytes de espaço de strings;
padrão de boot: 512) e `CLEAR 1000,12288` (com himem). **NOVO:**
`CLEAR2` é o mesmo comando mais a ativação dos inteiros,
carregando o bloco `INT32` da fita na primeira vez — Capítulo 14.
Repare: `CLEAR25` é o `CLEAR2` com espaço de strings 5 (o
token `CLEAR2` seguido do número 5); já `CLEAR 25`, com
espaço, é o `CLEAR` comum com 25 — e `CLEAR 2` idem, o
`CLEAR` comum com 2.

```basic
10 A=5:CLEAR:PRINT A
20 CLEAR2
30 AB!=2000000000:PRINT AB!+1
RUN
```

Saída: ` 0 ` e depois ` 2000000001` (na primeira vez, o
`CLEAR2` pede a fita do bloco `INT32`).

## Capítulo 7 — Editando seu programa

### LIST com faixa

| Forma | Mostra |
|---|---|
| `LIST` | programa inteiro |
| `LIST 50` | só a linha 50 |
| `LIST 50-90` | da linha 50 à 90 |
| `LIST 50-` | da 50 ao fim |
| `LIST -90` | do começo à 90 |

`LIST` é só numérico nesta ROM (o `LIST` string com filtro
`*`/`?` e nome exato silencioso é da expansão de armazenamento);
com `PR#1`/`PR#2` a listagem vai para a impressora. Exemplo: `LIST 50-90` mostra só as linhas de 50 a
90; `LIST -90`, do começo até a 90.

Durante a listagem, ^S pausa (outra tecla continua) e ^C interrompe.
**CORRIGIDO:** tecla comum segurada não congela mais a listagem, e o
scroll copia a tela corretamente — na ROM original a última linha
recebia lixo de além da VRAM em vez de ser limpa.

### Corrigir digitando

- Antes do RETURN: **RUBOUT** apaga à esquerda; **@** apaga a linha
  corrente inteira do buffer.
- Depois do RETURN: redigite o número da linha com o conteúdo certo,
  ou só o número + RETURN para apagar a linha.
- Inserir linha entre duas existentes: use um número intermediário.

### EDIT

`EDIT 50` entra no editor da linha 50 (só modo direto). As teclas de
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

Exemplo: com a linha `10 PRINT "OLA"` no programa, digite
`EDIT 10` no modo direto, avance com espaço até o `O`, tecle
`I`, digite `MUNDO ` e RETURN — a linha vira
`10 PRINT "MUNDO OLA"`.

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
`THEN`; sem `ELSE`.

```basic
10 INPUT "1 OU 2";X
20 ON X GOTO 40,50
30 PRINT "FORA DA LISTA":END
40 PRINT "UM":END
50 PRINT "DOIS"
```

`ON X GOTO 40,50,60` desvia para a X-ésima linha
da lista; `ON X GOSUB ...` idem para sub-rotinas. `X` trunca
(`ON 1.9` = 1); `X=0` ou maior que a lista simplesmente continua no
comando seguinte; `X` negativo ou acima de 255 dá `?PI ERRO`. GOTO
para linha inexistente dá `?LI ERRO`.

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
pausa até outra tecla apertada+solta nos dois modos, espaço em
`FAST` não tem efeito e em `SLOW` provoca a pausa breve a cada
comando enquanto segurado, e o bip toca uma vez por tecla nova, só
em modo BASIC.

**NOVO:** sobre essa checagem, a ROM tem a função `INKEY$` (token
`$E8`, palavra reservada), que lê a tecla **sem bloquear**. A sintaxe
é sem parênteses e sem argumento, como função de string dentro de
uma expressão: `A$=INKEY$`, `IF INKEY$="Q" THEN END`,
`PRINT INKEY$`. `INKEY$()` dá `?SN ERRO`, e `INKEY$` como comando
solto também: ela só existe dentro de expressão.

O retorno é `""` (string vazia) se nenhuma tecla está pressionada,
ou uma string de 1 caractere com a tecla. A leitura é **fresca**: a
primeira avaliação do `INKEY$` num comando varre o teclado na hora,
e avaliações repetidas no mesmo comando veem o mesmo estado. Não há
fila nem consumo: tecla segurada repete a cada comando. O joystick entra como tecla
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
com muitas contas) só percebe ao terminar — toque apertado e solto
durante um comando longo não entra no `INKEY$` (não há fila), embora
`PEEK(283)` guarde o código dessa última tecla. O `INKEY$` funciona
antes e depois do `CLEAR2` e do `COLUMN`, nos modos de texto
inclusive, e é idêntico em `TEXT` e em `GR`/`GR6`/`HGR`/`HGR2`:
mesmos códigos (`WASD`, `Q`, RETURN = 13, espaço = 32, SHIFT+letra
minúscula), sem bloquear. Tecla comum segurada repete a cada volta
e desacelera qualquer laço cerca de 4×, em texto e em gráfico;
para um cursor de jogo andar uma casa por toque, aceite só tecla
nova ou espere soltar após cada ação.

Os endereços de estado seguem existindo, em modo BASIC:

- `PEEK(285)` ≠ 0 se havia tecla pressionada na última varredura
  (em `FAST` rodando, pode estar até 7 comandos atrás; o `INKEY$`
  sempre lê fresco e atualiza esses endereços);
- `PEEK(283)` (`KEY0`) é o código da última tecla detectada — é por
  ele que o joystick também entra;
- `PEEK(220)` é **reservado** ao contador/flags internos da leitura
  rareada: o valor não é garantido, não use nem grave nele.

Use os `PEEK` quando quiser o código numérico da tecla; para
comparar com letra, o `INKEY$` dispensa o `CHR$`.

^C e ^S continuam sendo do laço de comandos, não do programa: em
programa rodando, ^C quebra e ^S pausa **antes** do próximo comando,
e o `INKEY$` não devolve `CHR$(3)` nem `CHR$(19)`; a tecla que retoma
da pausa também não é entregue ao programa. Já o espaço é lido
normalmente pelo `INKEY$` nos dois modos: em `FAST` sem efeito sobre
a execução, em `SLOW` provocando a pausa breve a cada comando
enquanto segurado.

> **Atenção — hook JOB:** a solução antiga da comunidade (rotina do
> Ensjo instalada no hook `JOB` em `$0120`) é **incompatível** com esta
> ROM, porque ela espera o padrão antigo de chamada. Programa que a
> instala deve removê-la; o `INKEY$` da ROM (e `PEEK(285)`/`PEEK(283)`,
> sua base) faz o mesmo papel, sem ocupar hook nenhum.

### FAST e SLOW

Em `FAST`, o espaço não atrapalha nem freia a execução, e a leitura
de teclado entre comandos é **rareada 1 em 8 comandos** enquanto o
programa roda — é isso que deixa o laço de jogo rápido, ao custo de
^C/^S poderem levar até 8 comandos para agir (o `INKEY$` lê fresco
na hora, sem essa latência). Em `SLOW`, a leitura de teclado é feita
a cada comando (é essa leitura que constitui a pausa breve do modo),
sem pausa automática adicional entre comandos; apertar o espaço em
`SLOW` provoca a pausa breve a cada comando enquanto ele estiver
segurado, e a execução segue — quem coloca a execução em pausa é o
^S, nos dois modos. No modo direto, no editor, no `INPUT`, no `LIST`
e na pausa do ^S a leitura é contínua nos dois modos. Os hooks
`JOB`/`JOBM` (cursor piscante) e o `RANDOM`, que moram dentro da
varredura, acompanham a cadência: 1 em 8 comandos em `FAST` rodando
(cursor piscando mais devagar por comando), contínua nos demais
casos, mais no máximo uma varredura extra por comando via `INKEY$`.
Rotinas em linguagem de máquina chamadas por `CALL`/`USR` e os
vetores de teclado (`KEY`, `KEY_SCAN`) leem o teclado diretamente,
sem relação com a cadência entre comandos do BASIC. A flag é o
endereço 864:

```basic
SLOW:PRINT PEEK(864)
FAST:PRINT PEEK(864)
```

Imprime ` 1 ` e depois ` 0 `. **CORRIGIDO:** na
ROM original `SLOW` caía dentro do `SET` e dava erro (`?TI` em texto,
`?FO` em gráfico) sem ligar nada; só `POKE 864,1` contornava.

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

Exemplo com todas elas:

```basic
10 PRINT SIN(0);COS(0);TAN(0);ATN(1)
20 PRINT ABS(-3);INT(-2.5);SGN(-9);SQR(144)
30 PRINT LOG(10);EXP(1);INT(RND(1)*6)+1
```

Saída: ` 0  1  0  .785398 `, ` 3 -3 -1  12 ` e
` 2.30259  2.71828 ` seguido do dado de 1 a 6.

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

### BEEP e NOBEEP — NOVO

`NOBEEP` desliga o bip ao apertar tecla — no prompt, no editor,
no `INPUT` e durante a execução do programa — e `BEEP` religa.
São dois comandos de palavra única, cada um com seu token
(`BEEP` é `$E1`, `NOBEEP` é `$E2`), sem argumento. É só o bip
de tecla: `PRINT CHR$(7)`, o bip de fim de linha, o do boot e
`SOUND`/`TEMPO` continuam como sempre, e a leitura do teclado
(editor, `INPUT`, CTRL-C/CTRL-S, `PEEK(283)`/`PEEK(285)`) não
muda em nada. Ao ligar o micro o bip nasce ligado, como no
original; reset quente (`EXIT`, SHIFT+RESET) e o monitor
`DEBUG` preservam o estado escolhido. `BEEP` e `NOBEEP` são
palavras reservadas: não servem como nome de variável.

O estado pode ser consultado com `PEEK(244)`: **1 = ligado,
0 = desligado**. `POKE 244,0` e `POKE 244,1` equivalem a
`NOBEEP` e `BEEP`. Endereço e sentido são os mesmos da ROM B:
um programa que consulta ou ajusta o bip por `PEEK`/`POKE`
funciona igual nas duas.

O `CHR$(7)` é independente dos comandos nos dois sentidos:
`NOBEEP` não o impede de bipar — `PRINT CHR$(7)` toca mesmo
com o bip de tecla desligado — e bipar pelo `CHR$(7)` não
altera o estado: depois dele, `PEEK(244)` continua valendo o
que valia antes, e o bip de tecla segue ligado ou desligado
como estava.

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
(ligado). Durante o `INPUT` da linha 40, digitar não bipa.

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

`GR6` e `HGR2` são **NOVOS**. O primeiro `GR6` também é ativador do
payload tipo 2: se o bloco `TXPRN` ainda não estiver na RAM, ele é
carregado da fita (com o `CLEAR` da primeira carga) antes de entrar
no modo; nas vezes seguintes, entra direto, sem fita. `GR`, `HGR` e
`HGR2` não ativam payload nenhum. Entrar em modo gráfico limpa a tela (com
a cor 0, nos coloridos); `TEXT` volta ao texto. Origem (0,0) no canto
superior esquerdo, x para a direita, y para baixo. Não há janela de
texto reservada: com o payload `TXPRN` carregado, `PRINT` em modo
gráfico escreve texto legível na grade sobre o desenho (Capítulo 6);
sem ele, escreve os bytes crus na VRAM gráfica. `HOME` em gráfico
limpa a tela sem sair do modo. Não existe `SCRN` nesta ROM.

Exemplo, um modo de cada vez (cada entrada limpa a tela):

```basic
10 GR:COLOR=3:PLOT 0,0 TO 127,63
20 FOR I=1 TO 500:NEXT
30 HGR:PLOT 0,0 TO 255,191
40 FOR I=1 TO 500:NEXT
50 HGR2:PLOT 0,191 TO 255,0
60 FOR I=1 TO 500:NEXT:TEXT
70 PRINT "DE VOLTA AO TEXTO"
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

`UNPLOT`, `DRAW`, `UNDRAW` e `SET` no mesmo desenho:

```basic
10 GR6:COLOR=3
20 PLOT 10,10 TO 60,10
30 DRAW 0,40
40 UNDRAW 0,-40
50 UNPLOT 60,10
60 SET 64,96:PLOT TO 127,191
70 GOTO 70
```

A linha 30 desce 40 pontos a partir de (60,10); a 40 apaga
subindo de volta; a 50 apaga o ponto (60,10); a 60 redefine a
origem para (64,96) e traça até (127,191).

### CIRCLE X,Y,R

**NOVO.** Desenha círculo de centro (X,Y) e raio R, com a cor/paleta
atuais, em `GR`, `GR6`, `HGR` e `HGR2`:

```basic
10 GR6
20 COLOR=3:CIRCLE 64,96,60
30 COLOR=1:CIRCLE 64,96,40
40 COLOR2=2:CIRCLE 64,96,20
50 GOTO 50
```

- Sintaxe sem parênteses, com vírgulas: `CIRCLE 64,96,60` —
  centro X, centro Y e raio R, nessa ordem. `CIRCLE` é palavra
  reservada (token `$E0`): não serve como nome de variável.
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
  volta ao normal.

```basic
10 INVERSE:PRINT "INVERTIDO"
20 NORMAL:PRINT "NORMAL"
```

  Nos modos de texto (abaixo), o `INVERSE`
  do sistema é respeitado por `PRINT` e `INPUT` (e `CHR$(14)`/
  `CHR$(15)` dentro do `PRINT` ligam/desligam o mesmo `INVERSE`).
- `COLUMN 80` ativa o **texto mono 64×32**; `GR` ou `GR6` seguido de
  `COLUMN 32` ativa o **texto colorido de 32 colunas**. Parâmetro
  diferente de 32/80 dá `?PI ERRO`. Com o cartão de 80 colunas
  presente, o modo 80 original mantém prioridade.

### Modos de texto: mono 64×32 e colorido 32 colunas — NOVO

Os dois modos moram no payload tipo 2, o bloco único de fita
**`TXPRN`** (2.672 bytes). A primeira ativação — por `COLUMN 80`,
por `GR`/`GR6` + `COLUMN 32` ou pelo primeiro `GR6` — carrega esse
bloco da fita (com o pedido de rebobinar e apertar o play; blocos de
outro nome são pulados) e retorna ao BASIC ou ao programa já no modo
novo. Na primeira carga há um `CLEAR` com teto de memória: variáveis
são limpas, o programa fica. Depois, alternar entre os modos nunca
pede fita de novo e não limpa variáveis. Conteúdo que não confere na
carga dá `?FI ERRO`, sem ativar o modo e preservando o programa
(Capítulo 14).

- **`COLUMN 80`** — texto mono **64 colunas × 32 linhas** sobre o
  `HGR`, caracteres 4×6 com maiúsculas e minúsculas. `PRINT`,
  `INPUT`, `LIST` e a edição da linha de comando funcionam na grade,
  com cursor piscante, quebra automática e rolagem.
- **`GR`/`GR6` + `COLUMN 32`** — texto **colorido de 32 colunas**
  (32×10 em `GR`, 32×32 em `GR6`), cada bit do glifo com 2 bits:
  frente no índice `COLOR` corrente, fundo no índice 0; `INVERSE`
  troca frente e fundo. `COLOR=n`/`COLOR2=n` mudam a cor dos próximos
  caracteres e a paleta dos já desenhados. Se `COLOR` estiver em 0 ao
  ativar o colorido, ele vira 1 (senão o texto nasceria invisível);
  `COLOR=0` depois continua permitido. Em `GR` são 10 linhas de texto
  (as 4 linhas de pixels inferiores ficam como fundo e a rolagem não
  as toca).
- **`COLUMN 32` dentro do mono 64×32** — transição direta para o
  colorido em `GR6`, num comando só. Do colorido para o mono,
  `COLUMN 80` direto. `COLUMN 32` já no colorido e `COLUMN 80` já no
  mono não fazem nada (não limpam a tela). Para sair de qualquer modo
  para o texto normal, `TEXT`.
- Com o payload carregado, `PRINT` em `GR`/`GR6`/`HGR`/`HGR2` também
  escreve legível na grade do modo (32×10, 32×32, 64×32, 64×32), e o
  `HOME` gráfico limpa sem sair do modo (Capítulo 6). Nos modos
  ativos, `PLOT` e `CIRCLE` desenham sobre o texto normalmente;
  `VTAB(n)` aceita 0–31 (mono e `GR6`) e 0–9 (`GR`), fora disso
  `?PI ERRO`.
- **`WIDTH n`** continua sendo só a largura da linha de saída, em
  qualquer modo: nunca carrega fita nem ativa modo.
- Controles no `PRINT` agem como terminal, sem imprimir glifo
  (BEL bipa, BS volta, LF desce, VT sobe, FF avança uma célula, CR
  início da linha, 14/15 ligam/desligam o `INVERSE` do sistema, 26
  limpa a tela, 30 canto, DEL apaga à esquerda e volta), e a
  sequência **`ESC = linha coluna`** posiciona o cursor, igual ao
  `PRINT` original, adaptada à grade: parâmetros são bytes crus após
  o `=` (linha conforme o modo; coluna mono 0–63 crua, colorida 0–31
  crua ou 32+coluna); fora da faixa, a sequência inteira é ignorada.
  Escrever sobre uma célula apaga o desenho anterior sem tocar nos
  vizinhos. Sem acentos: os glifos são os 95 caracteres ASCII 32–126.
- Escreve-se nos modos de texto com `PRINT`. O `USR` fica livre para
  a rotina do usuário (vetor `$0303`), antes, durante e depois dos
  modos de texto; sem rotina instalada, `USR("texto")` dá `?PI ERRO`,
  como no original.
- RAM livre sem programa em 16 KiB (`FRE(0)`): 14.614 ao iniciar;
  12.655 só com os inteiros; 12.198 só com gráficos/texto; 9.983 com
  os dois (medição e ressalva nas Notas desta edição; Capítulo 14).

```basic
10 COLUMN 80
20 PRINT "MONO 64x32"
30 COLUMN 32
40 COLOR=3:PRINT "COLORIDO 32x32"
50 COLUMN 80
60 PRINT "MONO DE NOVO"
70 TEXT
```

## Capítulo 13 — Strings, matrizes e bloco da VRAM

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
| `INKEY$` — **NOVO** | `""` sem tecla, ou a tecla em 1 caractere | sem parênteses e sem argumento; não bloqueia (Capítulo 8) |
| `INPUT$(X,Y,M,N)` — **NOVO** | bytes crus do retângulo da VRAM, como string | só após ativar o payload tipo 2; abaixo |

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
` 23 -56 0` na segunda. As demais funções:

```basic
10 A$="ABCDEF"
20 PRINT LEFT$(A$,2);"-";RIGHT$(A$,2);"-";MID$(A$,3,2)
30 PRINT CHR$(65);CHR$(66);ASC("A");STR$(42)+"!"
```

Saída: `AB-EF-CD` e `AB 65  42!`.

### Bloco da VRAM: `INPUT$` e `PUT$` — NOVO

Com o payload tipo 2 ativado (por `COLUMN` ou `GR6`), duas funções
copiam um retângulo retangular da memória de vídeo (VRAM) de e para
uma string, byte a byte, linha a linha:

```basic
A$=INPUT$(X,Y,M,N)   ' le o retangulo (X,Y)-(M,N) da VRAM
PUT$(W$,X,Y,M,N)     ' grava a string W$ no retangulo
```

- `X`/`M` são colunas de byte da VRAM (0–31) e `Y`/`N` linhas de byte
  (0–191); o retângulo é inclusivo nos dois cantos. Coordenada fora
  da faixa ou retângulo invertido dá `?PI ERRO`.
- `INPUT$` devolve os bytes crus como string, inclusive byte zero.
  Área maior que 255 bytes dá `?FC ERRO`.
- `PUT$` aceita expressão string completa: string curta grava só o
  que tem, longa trunca no tamanho do retângulo, vazia não grava nem
  erra. Área maior que 255 bytes dá `?FC ERRO` antes de qualquer
  escrita.
- Antes de ativar o payload tipo 2, os dois dão `?FC ERRO`; `GR`,
  `HGR` e `HGR2` não ativam o payload. Como comando solto,
  `INPUT$(...)` dá `?SN ERRO`.
- É o caminho para guardar e restaurar pedaços da tela (sprites,
  fundos) sem laço de `PEEK`/`POKE`: a janela `$8000`–`$9FFF` é
  mostrada e escondida pela própria rotina, restaurando o byte de
  modo de vídeo ao sair (Capítulo 15).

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

## Capítulo 14 — Fita cassete e payloads numerados: CLEAR2, COLUMN, GR6, SAVE, LOAD, TSAVE, TLOAD

O armazenamento desta ROM é só a fita cassete, pelo nome de até 5
caracteres, como sempre foi — mais o `TSAVE`, que grava bloco de
máquina pelo nome literal de 1 a 12 caracteres. Dois recursos novos
também vêm em fita, como **payloads numerados**, cada um no seu
bloco, carregado na primeira ativação e empilhado no topo da RAM
detectada:

| Tipo | Recurso | Bloco de fita | Ativador(es) | Tamanho |
|---:|---|---|---|---:|
| 1 | inteiros exatos `AB%`/`AB!` | `INT32` | `CLEAR2` | 2.215 B |
| 2 | gráficos/texto: modos `COLUMN`, `PRINT`/`HOME` em gráfico, `INPUT$`/`PUT$` | `TXPRN` | `COLUMN 32`/`COLUMN 80` ou `GR6` | 2.672 B |
| 3 | extensão de armazenamento (SD/pendrive) | — | — | sem a expansão, `?FI ERRO` |

Os payloads 1 e 2 carregam em qualquer ordem: o primeiro encosta no
topo da RAM detectada (16, 32 ou 48 KiB), o segundo encosta abaixo
dele, e cada um reduz o himem só pelo próprio tamanho — ativar um
não desativa o outro. O byte `PEEK(256)` guarda um campo de 2 bits
por área alocada, identificando o tipo de cada uma (`00` não usada,
`01` tipo 1, `10` tipo 2, `11` tipo 3): no boot vale 0; só com o
payload gráfico, 2; só com inteiros, 1; gráfico depois de inteiros,
6; inteiros depois de gráfico, 9. O detalhe de ativação, memória e
erros está em `manual-payloads-rom-a.md`; o uso segue abaixo.

### CLEAR2: os inteiros vêm da fita

**NOVO.** `CLEAR2` faz tudo que o `CLEAR` faz e, além disso, ativa
os inteiros exatos (payload tipo 1). Na primeira vez, ele carrega o
bloco `INT32` da fita e volta ao ponto de chamada — linha de comando
ou dentro de um programa. Com os inteiros já carregados e íntegros,
`CLEAR2` não recarrega a fita: só faz a limpeza normal do `CLEAR`
(a ROM confere mágico, tipo, tamanho e checksum antes de ativar).

Sintaxe — os argumentos são os do `CLEAR`:

```basic
CLEAR2
CLEAR2 100
CLEAR2 100,12288
```

- `CLEAR2` é token próprio (`$E6`): `CLEAR25` é o `CLEAR2`
  com espaço de strings 5. Já `CLEAR 25` e `CLEAR 2`, com
  espaço, são o `CLEAR` comum com 25 e 2.
- Sem argumentos, o espaço de strings atual é preservado (padrão de
  boot: 512). O himem pedido é limitado ao teto dos payloads já
  alocados, para protegê-los; himem menor definido pelo usuário é
  respeitado. Com payload ativo, o `CLEAR` comum também respeita
  esse teto; antes de qualquer ativação, comporta-se exatamente
  como o original.
- Como o `CLEAR`, o `CLEAR2` **limpa variáveis, strings, `DATA` e
  `CONT`** e descarta quadros de `FOR`/`GOSUB` abertos. Dentro de
  programa, ponha-o no começo; o programa é preservado e a execução
  continua na instrução seguinte:

```basic
10 CLEAR2
20 FOR I%=1 TO 3:PRINT I%;:NEXT
30 AB!=2000000000:PRINT AB!+1
RUN
```

Saída: ` 1  2  3  2000000001`. Antes de ativar, `AB%`/`AB!` dão
`?SN ERRO`, como na ROM original.

- Se o programa já ocupa o espaço onde o payload entraria, o
  `CLEAR2` dá `?FM ERRO` antes de destruir qualquer coisa. `LOAD` de
  programa grande pode sobrescrever o payload; o próximo `CLEAR2`
  detecta pelo checksum e recarrega da fita na mesma base.
- No warm reset (`EXIT`/SHIFT+RESET), programa e payloads são
  preservados e o himem já volta limitado: os inteiros continuam
  ativos, sem fita, e o modo de texto desliga mas reativa sem fita.
  No reset frio, os payloads desativam e o próximo ativador carrega
  da fita de novo. `NEW` não desativa payload nenhum.

### COLUMN e GR6: gráficos/texto vêm da fita

**NOVO.** A primeira ativação do payload tipo 2 — `COLUMN 80` (mono
64×32), `GR`/`GR6` + `COLUMN 32` (colorido 32 colunas) ou o primeiro
`GR6` — carrega o bloco único `TXPRN` da fita e ativa o modo,
retornando ao BASIC ou ao programa. Na primeira carga há um `CLEAR`
com teto de memória antes de carregar: variáveis são limpas, o
programa fica. Daí em diante, alternar entre mono e colorido é
imediato, sem fita e sem limpar variáveis: `COLUMN 80` vai ao mono,
`COLUMN 32` dentro do mono vai direto ao colorido em `GR6`, e `TEXT`
sai para o texto normal (Capítulo 12). Com o payload carregado,
`PRINT`/`HOME` em gráfico e `INPUT$`/`PUT$` também funcionam
(Capítulos 6 e 13); antes dele, `INPUT$`/`PUT$` dão `?FC ERRO` e o
`PRINT` em gráfico escreve os bytes crus na VRAM, como no original.
Exemplo: `COLUMN 80:PRINT "MONO"` entra no mono 64×32 e `TEXT` sai;
`GR6:COLUMN 32:PRINT "COR"` entra no colorido de 32 colunas (na
primeira vez, qualquer um dos caminhos pede a fita do bloco
`TXPRN`).

### A carga dos blocos: mensagens e erros

Vale para `INT32` e `TXPRN`, pelo mesmo núcleo de cassete do
`LOAD`:

- Ao pedir a carga, aparece `REBOBINE A FITA E / REAPERTE O BOTAO
  PLAY`. Monte a fita do bloco e aperte o play; no fim, o `OK`
  volta já com o recurso ativo.
- **Fita errada ou ausente:** a mensagem de rebobinar se repete e a
  busca recomeça — rebobine, monte a fita certa e aperte o play.
  Não há BREAK durante a carga (como no `LOAD` original); para
  abortar, reset.
- **Bloco com nome errado** na fita é pulado e a busca continua no
  bloco seguinte.
- **Erro de paridade:** mensagem e nova tentativa automática.
- **`?FI ERRO`:** o bloco carregou, mas o conteúdo não confere
  (mágico, tipo, tamanho ou checksum — inclusive fita de payload de
  desenho anterior, ou os blocos `INT32`/`TXPRN` trocados). Nada é
  ativado, o programa é preservado e as variáveis já foram limpas
  pelo `CLEAR` da tentativa; corrija a fita e dê o comando de novo.

Memória sem programa em 16 KiB (`FRE(0)`): 14.614 no boot; 12.655 só
com inteiros; 12.198 só com gráficos/texto; 9.983 com os dois, em
qualquer ordem (medição e ressalva nas Notas desta edição). Em 32 e
48 KiB os payloads empilham no topo da RAM detectada do mesmo jeito,
sem cruzar a janela de vídeo.

### Fita cassete: SAVE, LOAD, SAVE*, LOAD*, TSAVE, TLOAD

```basic
SAVE nome
LOAD nome
SAVE* AB
LOAD* AB
TSAVE "NOME",endereco,tamanho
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
matriz de strings é rejeitada. Exemplo de matriz:
`DIM AB(2):AB(2)=7` e, na linha seguinte, `SAVE* AB`; para
trazer de volta, `DIM AB(2)` e `LOAD* AB` em outra linha.
`TLOAD` carrega código de
máquina da fita e o executa a partir de `$0200`, no modo de jogo
(flag de modo 262 = 0; Capítulo 15) — é o caminho dos jogos em
assembly. Para sair de um jogo, SHIFT+RESET (warm) volta ao BASIC
preservando o programa que estava na memória.

#### TSAVE: gravar bloco de máquina — NOVO

`TSAVE` é a contraparte de gravação do `TLOAD`: grava um bloco
de memória em fita no mesmo formato que o `TLOAD` lê (nome,
endereço de carga e dados), para o bloco voltar depois com
`TLOAD` — ou com a carga dos blocos `INT32`/`TXPRN`, que usam
o mesmo formato. Sintaxe:

```basic
TSAVE "JOGO",512,2048
```

Grava 2048 bytes a partir do endereço 512 (`$0200`, o endereço
de onde o `TLOAD` executa), com o nome `JOGO`. Aperte
RECORD+PLAY antes do RETURN e espere o `OK`, como no `SAVE`.

Regras:

- O nome é **literal entre aspas**, de 1 a 12 caracteres:
  `TSAVE "JOGO",512,2048` vale; nome sem aspas, vazio ou com
  mais de 12 caracteres dá `?SN ERRO`. Não é variável nem
  expressão de string.
- Endereço e tamanho são expressões numéricas
  (`TSAVE "JOGO",A,50+50` vale). O endereço deve ser **256 ou
  mais**, o tamanho **maior que zero** e o fim do bloco,
  endereço + tamanho, **menor que 49152** (`$C000`, o início da
  ROM): fora disso, `?PI ERRO` e nada é gravado.
- O `TSAVE` **encerra a linha**: nada pode vir depois dele na
  mesma linha, nem outro comando depois de `:` — o que vier
  dá `?SN ERRO`. Ponha-o sozinho na linha (ou no modo direto).
- `TSAVE` é palavra reservada (token `$E7`): não serve como
  nome de variável.

O que foi corrigido no cassete:

- **Validação:** cabeçalho com fim ≤ início, destino abaixo de
  `$0100` ou fim acima de `$C000` (com volta de 16 bits) é rejeitado
  sem escrever nada.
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
| `$0000`–`$00FF` | vetores e área de trabalho (com inteiros ativos, vetores em `$0070`–`$00CB`; `PEEK(256)` é a flag dos payloads) |
| `$0100`–`$01FF` | variáveis de sistema (Apêndice E); pilha cresce sobre a área livre |
| `$0200` em diante | buffer de linha, programa BASIC, variáveis, arrays, strings |
| topo da RAM detectada | payloads tipo 1/2 empilhados, quando carregados (himem logo abaixo deles) |
| `$8000`–`$9FFF` | janela: VRAM (6 KiB em `$8000`–`$97FF`) ou RAM de expansão, conforme o bit 0 do byte de modo enviado à porta `$80` |
| `$C000`–`$FFFF` | ROM de 16 KiB |

A RAM é detectada no boot: 16, 32 ou 48 KiB utilizáveis (a sonda
devolve no máximo 48 em `PEEK(100)`; máquina com 64 KiB internos cai
no modo 48 KiB, sem expor RAM sob a ROM). Em 16 KiB o banner mostra
`14618 BYTES`. O mapa detalhado do manual original é imagem na
transcrição; o resumo acima é o que o programador BASIC precisa, e
os endereços úteis estão no Apêndice E. Um jogo carregado por
`TLOAD` assume a máquina e pode sobrescrever os payloads e as
variáveis de sistema; retorno ao BASIC após jogo não é garantido.

Quem seleciona RAM ou VRAM na janela `$8000`–`$9FFF` é o bit 0 do
byte de modo de vídeo enviado à porta `$80` — vale para qualquer
expansão de memória, em 16, 32 ou 48 KiB. Em repouso, a porta recebe
exatamente a sombra do byte de modo: em `GR`/`GR6` a janela mostra a
VRAM (e `POKE` direto alcança a tela), em `TEXT`/`HGR`/`HGR2` mostra
a RAM de expansão, se houver. `PEEK`/`POKE` é acesso cru, sem desvio;
as rotinas da ROM que desenham mostram a VRAM transitoriamente e
restauram o byte de modo ao sair. Com 48 KiB e programa/dados
grandes em `GR`/`GR6`, a RAM atrás da janela fica escondida durante
o modo gráfico (não é apagada; volta ao sair): limite o himem a
`$7FFF` ou mantenha programa, variáveis, arrays e strings fora de
`$8000`–`$9FFF`.

### FRE, PEEK, POKE

- `FRE(0)` devolve a memória livre para programa e variáveis;
  `FRE("")` devolve o espaço de strings livre. É função sempre com
  parênteses e argumento — `FRE 0` e `FRE()` dão `?SN ERRO` — e o
  argumento pode ser expressão. Nesta ROM (e na original) só
  `FRE(0)` e `FRE("")` são formas especiais: qualquer outro
  número, inclusive `FRE(1)` a `FRE(5)`, devolve a memória livre
  como `FRE(0)` — os valores 1–5 de contagem são da expansão de
  armazenamento. Sem programa em 16 KiB: 14.614 no boot; 12.655 só
  com inteiros; 12.198 só com gráficos/texto; 9.983 com os dois
  (Capítulo 14).
- `PEEK(endereco)` lê um byte (endereço trunca em 16 bits:
  `PEEK(65536)` lê o endereço 0).
- `POKE endereco,valor` escreve um byte (`POKE -1,65` escreve em
  `$FFFF`, sem erro). `POKE` em ROM não faz nada; `POKE` em variável
  de sistema faz o que a variável manda — com o risco
  correspondente. `POKE` nos vetores `$0070`–`$00CB`, nas bases dos payloads ou nos
  próprios payloads pode quebrar inteiros e texto; o checksum só é
  conferido no ativador (`CLEAR2`/`COLUMN`/`GR6`).

```basic
PRINT FRE(0);FRE("")
POKE 12288,65:PRINT PEEK(12288);PEEK(244)
```

Saída no modo direto, sem programa e sem blocos carregados:
` 14614  512 ` e ` 65  1 `. Exemplos clássicos: `POKE 304,201` deixa o cursor estável,
`POKE 304,195` volta o cursor piscante. `PRINT PEEK(864)` mostra a
flag `FAST`/`SLOW`; `PEEK(283)`/`PEEK(285)` são a tecla (Capítulo 8).

### Portas: OUT, INP, WAIT

- `OUT porta,valor` escreve na porta de E/S (0–255).
- `INP(porta)` lê a porta.
- `WAIT porta,mascara` espera até `(INP(porta) AND mascara) <> 0`;
  `WAIT porta,mascara,xor` espera até `((INP(porta) XOR xor) AND
  mascara) <> 0`. `WAIT` não tem timeout: porta errada é travamento
  “correto”, só sai com reset.

Portas que importam: vídeo `$80` (128) — é ela que
`GR`/`GR6`/`HGR`/`HGR2`/`COLOR` programam, incluindo o bit CSS das
paletas; som AY nas portas `$20`/`$40`/`$60`; impressora `$04`/`$05`;
cartão de 80 colunas `$10`–`$12`. Mexer direto na porta
de vídeo sem atualizar a sombra que o BASIC mantém dessincroniza os
comandos gráficos — prefira os comandos.

```basic
10 PRINT INP(128)
20 OUT 128,PEEK(245)
30 WAIT 128,128
```

A linha 10 mostra o byte lido da porta de vídeo; a 20 regrava
nela o valor da sombra que o BASIC mantém no endereço 245,
sem mudar o modo de vídeo; a 30 espera o bit 7 da porta subir
— se ele nunca subir, o programa fica esperando, porque
`WAIT` não tem timeout.

### Modo de jogo e a flag 262

O byte em 262 (`$0106`) é a flag de modo: **255 = modo BASIC**,
**0 = modo de jogo** (gravado pelo `TLOAD` antes de saltar para o
jogo em `$0200`), 1 = transitório de carregamento. No modo de jogo a
varredura guarda até 4 teclas simultâneas em `KEY0`–`KEY3` (283–286)
sem a tradução de ENTER/espaço/DEL do BASIC, e a tecla não bipa.

**Atenção:** `POKE 262,0` no BASIC **não** resolve tecla segurada
(isso já foi corrigido de verdade, Capítulo 8) — só desliga o bip e
quebra editor/`INPUT`, porque muda a decodificação do teclado. Não
use como atalho; para calar só o bip de tecla, o comando é
`NOBEEP` (Capítulo 11). E note o conflito de endereços: em modo BASIC,
285/286 são a flag de tecla pressionada e o código tratado do
conserto; em modo de jogo, são `KEY2`/`KEY3`. Cada modo usa os seus.

Joystick é tecla: o joystick 1 equivale às teclas I/Q/Y/1/9
(cima/baixo/esquerda/direita/botão) e o 2, a H/P/X/0/@. Em BASIC, ler
joystick é ler tecla com `PEEK(283)`/`PEEK(285)`; em código de
máquina, a rotina `JSTICK` da ROM foi corrigida (**CORRIGIDO**: um
rótulo trocado desviava para o meio da varredura de teclado).
O residente do `CLEAR2`/`COLUMN` reutiliza áreas mortas
comprovadas da ROM: programa em linguagem de máquina deve chamar
pelos pontos documentados (tabela de saltos `$C000`), não por
endereços internos de código morto. As colisões de bit S/C e L/;/M do mapa de dois
jogadores são sinônimos intencionais e foram mantidas.

### EXIT

`EXIT` é o warm reset por comando: volta ao BASIC restaurando vetor
de interrupção, hooks, modo BASIC, vídeo texto 32 colunas, `PR#0`,
`FAST`, silenciando o som e limpando variáveis, **preservando o
programa** — e preservando os inteiros ativados pelo `CLEAR2`, com
o himem já limitado. O modo de texto do `COLUMN` desliga, mas a
reativação é sem fita. **CORRIGIDO:** na ROM original, `EXIT`/warm
não restaurava estado (IRQ de jogo continuava viva dentro do BASIC)
e apagava o programa. Mudança de semântica assumida: quem usava
`EXIT` para apagar programa deve usar `NEW`. Nesta ROM o `EXIT`
não aceita parâmetro — `EXIT N` dá `?SN ERRO`; o `EXIT [N]` de
fechamento seletivo de arquivos é da expansão de armazenamento. Contraste: `CLEAR`
limpa variáveis preservando programa, modo e teto; `NEW` apaga
programa e variáveis sem desativar `CLEAR2`/`COLUMN`; `EXIT`
restaura o estado e limpa variáveis preservando o programa.
Exemplo: com um programa na memória, digite `EXIT` no modo direto
— o prompt volta, as variáveis somem e `LIST` mostra o programa
intacto.

## Capítulo 16 — Outros comandos

### PR#: tela, impressora e expansão

`PR#0` saída na tela; `PR#1` na impressora; `PR#2` em tela +
impressora. `PR#3`–`PR#6` são os canais da expansão de
armazenamento e da placa PL48 (arquivos sequenciais, RS-232, PS/2 em
modo comunicação): nesta ROM, sem a placa, dão `?FI ERRO` por
limitação de hardware, sem alterar o canal. `PR#7` em diante dá
`?PI ERRO`. `PR#1`/`PR#2` voltam para a tela no prompt.
**CORRIGIDO:** a espera pela impressora tem timeout de ~1,4 s — sem
impressora, o `PRINT` com `PR#1` não trava mais para sempre.

```basic
10 PR#0:PRINT "SO NA TELA"
20 PR#2:PRINT "TELA E IMPRESSORA"
30 PR#0
```

A linha 20 supõe a impressora ligada; sem ela, a espera tem
timeout e o programa segue.

### TRON e TROF

`TRON` liga o rastreio: cada linha executada é mostrada entre
colchetes, `[linha]`. `TROF` desliga. (O token é `TRO` seguido de `N`
ou `F`; digite `TRON`/`TROF` por extenso.)

```basic
10 TRON
20 PRINT "X"
30 TROF
RUN
```

Saída: `[10][20]X` e `[30]`, cada número entre colchetes
antes da linha executada.

### TAB, SPC, VTAB

Dentro do `PRINT`: `TAB(n)` avança até a coluna n (1-based; `TAB(0)`
dá `?PI ERRO` — **divergência do manual original**, que dizia 0–31);
`SPC(n)` imprime n espaços (n ≥ 0; `SPC(-1)` dá `?PI ERRO`);
`VTAB(n)` posiciona na linha n (0–15 em 32 colunas, 0–23 em 80),
preservando a coluna — **CORRIGIDO**, ver Capítulo 6.

```basic
10 HOME
20 PRINT TAB(5);"X";SPC(3);"Y"
30 PRINT VTAB(12);"LINHA 12"
```

O `X` sai na coluna 5, o `Y` três espaços depois dele e
`LINHA 12` na linha 12 da tela.

### WIDTH

`WIDTH n` define a largura da linha de saída (quebra automática do
`PRINT`). **CORRIGIDO:** agora valida 1 até a largura da tela; fora
disso, `?PI ERRO` (`WIDTH 0` e `WIDTH 200` são rejeitados em tela de
32; no mono 64×32 o limite é 64). `WIDTH` só define a largura da
linha de saída; quem ativa modo de texto é o `COLUMN`. Na ROM
original qualquer valor era
aceito e quebrava a tabulação. Mudança de semântica assumida: largura
maior que a tela (por exemplo, largura de impressora) não é mais
aceita. Se a TV corta a direita, `WIDTH 29` ajuda. Exemplo:
`WIDTH 29:PRINT "LINHA CURTA"` passa a quebrar a saída em 29
colunas; `WIDTH 32` volta à largura cheia da tela de texto.

## Capítulo 17 — Linguagem de máquina: CALL, USR e os vetores avulsos

### CALL e USR

`CALL endereco` chama sub-rotina em código de máquina no endereço
decimal dado; a rotina deve terminar com `RET` (`$C9`). `USR(x)` chama
a rotina apontada pelo vetor em RAM (`$0303`); sem vetor instalado, dá
`?PI ERRO`. O argumento e o resultado passam pelo acumulador float da
ROM — interface para quem já conhece os endereços internos. Os modos
de texto `COLUMN` (Capítulo 12) não instalam gancho de impressão
nem tocam nesse vetor: `USR(x)` continua sendo só da rotina do
usuário, dentro e fora das grades mono/colorida.

Exemplo mínimo de `CALL` — grava um `RET` (`$C9` = 201) em
12288 e chama esse endereço, que volta na hora:

```basic
10 POKE 12288,201
20 CALL 12288:PRINT "VOLTOU"
```

Pontos de chamada preservados nesta ROM: a tabela de 33 saltos em
`$C000` (`$C000`–`$C060`, agrupados por sistema, teclado/texto,
fita, matemática/tempo, vídeo/modo de jogo e impressora/som; mesmos
endereços nas três ROMs, com a única diferença de destino no
`$C003`, o EXIT/warm), as variáveis de sistema `$0100`–`$01FF`, os
96 tokens originais inalterados e os 16 tokens novos `$E0`–`$EF`, e
os formatos. Somam-se os 6 vetores avulsos abaixo, nos mesmos
endereços nas ROMs da família: programa que os usa não roda na
ROM original.
O residente do `CLEAR2`/`COLUMN` reutiliza código morto comprovado
(sem chamadores na ROM): programa em linguagem de máquina que chame
diretamente endereços internos de código morto pode quebrar; chame
pelos pontos documentados. Todos os comandos BASIC estão presentes,
e o `DEBUG` é integral na ROM.


### Os 6 vetores avulsos de salto — NOVO (extensão A/B)

Seis vetores de 3 bytes (`JP` para rotina interna existente, sem
código novo), para chamar direto de linguagem de máquina:

| Vetor | Endereço | Destino | Convenção |
|---|---|---|---|
| `PLOT_POINT` | `$CCB7` | `JP $D3DA` | A = x, B = y; modo em `$0358`, cor em `$00F6`, desenha/apaga em `$0354`, sem checagem de limites; preserva BC/DE/HL |
| `LINE_DRAW` | `$D48F` | `JP $D233` | H = x1, L = y1, A = x2, B = y2 (modo/cor/`$0354` como no `PLOT_POINT`) |
| `GFX_CLEAR` | `$D4D9` | `JP $D4DC` | limpa os 6 KiB da VRAM; preserva HL/DE |
| `VRAM_SHOW` | `$DB39` | `JP $C886` | mostra a VRAM à CPU (porta `$80`, sombra `$00F5`); preserva AF e os demais |
| `VRAM_HIDE` | `$F8A4` | `JP $C879` | esconde a VRAM (portas `$12`/`$80`, sombra `$00F5`); preserva AF e os demais |
| `PRINT_INT` | `$FCFD` | `JP $EE8B` | imprime HL decimal **sem sinal**, 0–65535, sem CRLF; destrói o FAC. HL = `$FFD6` imprime `65494`, não `-42` |

O despachante `B_EXT` em `$C14E` (SD, E/S, texto e inteiros de
32 bits por registradores) é da placa PL48: nesta ROM, `$C14E` é
código comum e não deve ser chamado como despachante — a detecção
segura pela assinatura está no manual da B.

### USR na prática: a hipotenusa com dois parâmetros

O `USR(x)` é uma função como `SQR(x)`, mas quem faz a conta é uma
rotina sua, em linguagem de máquina. O contrato é simples:

- O vetor em `$0303` (decimal 771) guarda um salto `JP` para a sua
  rotina. Sem instalar esse salto, `USR(x)` dá `?PI ERRO`, porque o
  vetor nasce apontando para a rotina de erro da ROM.
- Ao entrar na rotina, o argumento `x` já está no acumulador float
  da ROM, o **FAC**, em `$03BF`–`$03C2` (4 bytes, formato MBF32).
- A rotina termina com `RET`, e o valor que estiver no FAC nesse
  momento é o resultado da função no BASIC.

Instalar o vetor são três `POKE`s: 195 é o código do `JP`, seguido do
endereço da rotina, byte baixo e byte alto. Para uma rotina em
`$3F00` (decimal 16128): `POKE 771,195:POKE 772,0:POKE 773,63`.

**E para passar dois parâmetros?** O `USR` só aceita um argumento por
chamada. A convenção deste exemplo é chamar duas vezes: a primeira
chamada guarda o primeiro cateto e devolve o próprio valor; a
segunda recebe o outro cateto, faz a conta e devolve a hipotenusa,
raiz quadrada da soma dos quadrados. Uma bandeira (flag) dentro da
rotina lembra em qual das duas chamadas ela está, e volta a zero ao
fim de cada par — inclusive se a conta der erro.

O programa abaixo instala a rotina no topo da RAM de 16 KiB,
protegida pelo `CLEAR` para o BASIC não usar aquela área, e calcula
a hipotenusa dos catetos 3 e 4:

```basic
10 CLEAR 256,16127
20 FOR I=0 TO 63:READ X:POKE 16128+I,X:NEXT
30 POKE 771,195:POKE 772,0:POKE 773,63
40 A=3:B=4
50 X=USR(A):H=USR(B)
60 PRINT "HIPOTENUSA =";H
70 DATA 58,59,63,183,32,17,33,191,3,17,60,63,1,4,0,237,176,62,1,50,59,63,201,175,50,59,63,205,31,237,205,207
80 DATA 235,205,4,237,33,60,63,205,34,237,205,20,237,205,31,237,205,207,235,193,209,205,154,234,195,129,239,0,0,0,0,0
```

Saída: `HIPOTENUSA = 5`. Troque a linha 40 por outros catetos:
5 e 12 dão 13; 1 e 1 dão 1.41421; 2.5 e 6 dão 6.5.

A rotina não faz conta nenhuma por conta própria: ela chama as
rotinas de ponto flutuante da própria ROM. Os pontos usados são
estes, todos documentados no manual de referência:

| Endereço | Rotina |
|---|---|
| `$ED1F` | carrega `BCDE` com o valor do FAC |
| `$ED22` | carrega `BCDE` com o float apontado por `HL` |
| `$ED14` | guarda `BCDE` no FAC |
| `$ED04` | empilha o FAC (recupera-se com `POP BC`/`POP DE`) |
| `$EBCF` | multiplicação: FAC = FAC × `BCDE` |
| `$EA9A` | soma: FAC = FAC + `BCDE` |
| `$EF81` | `SQR`: FAC = raiz quadrada do FAC |

Em assembly Z80, a rotina de 64 bytes instalada pelos `DATA` é esta:

```asm
        org $3F00
HIPOT:  ld a,(FLAG)     ; ja temos o 1o cateto?
        or a
        jr nz,CALC      ; sim: vai calcular
        ld hl,$03BF     ; FAC: o argumento chegou aqui
        ld de,CAT1
        ld bc,4
        ldir            ; guarda o 1o cateto (4 bytes)
        ld a,1
        ld (FLAG),a     ; proxima chamada e a segunda
        ret             ; devolve o proprio valor no FAC
CALC:   xor a
        ld (FLAG),a     ; o par recomeca na proxima chamada
        call $ED1F      ; BCDE = FAC (2o cateto)
        call $EBCF      ; FAC = FAC * BCDE (quadrado)
        call $ED04      ; empilha o quadrado do 2o
        ld hl,CAT1
        call $ED22      ; BCDE = 1o cateto guardado
        call $ED14      ; FAC = BCDE
        call $ED1F      ; BCDE = FAC
        call $EBCF      ; FAC = quadrado do 1o
        pop bc
        pop de          ; BCDE = quadrado do 2o
        call $EA9A      ; FAC = soma dos quadrados
        jp $EF81        ; SQR da ROM; o RET dela volta ao BASIC
FLAG:   db 0            ; 0 = esperando o 1o cateto
CAT1:   ds 4            ; o 1o cateto, em float MBF32
```

Repare no truque do quadrado: carregar `BCDE` com o próprio FAC e
chamar a multiplicação eleva ao quadrado sem precisar de constante
nenhuma. E o salto final para o `SQR` dispensa o `RET`: quem volta
ao BASIC é o `RET` da rotina da ROM, com o resultado no FAC.

Limites e cuidados:

- Cateto negativo entra ao quadrado, então o sinal some:
  `USR(-3)` seguido de `USR(4)` também dá 5. Catetos zero dão 0.
- Cateto grande demais estoura o float no quadrado: acima de
  aproximadamente 1,3×10¹⁹, o quadrado passa do teto de
  1,7×10³⁸ e o BASIC para com `?SE ERRO`. A bandeira já voltou a
  zero, então o próximo par de chamadas funciona normalmente.
- Faça as duas chamadas em comandos separados, como na linha 50.
  Não intercale outro uso do `USR` entre elas: a primeira chamada
  de qualquer par é sempre tratada como o primeiro cateto.
- O argumento deve ser float comum. Com os inteiros do `CLEAR2`
  ativos, passe variável ou expressão float, não `AB%`/`AB!`: a
  rotina lê o FAC como float MBF32.
- A rotina ocupa 64 bytes em `$3F00`–`$3F3F`. O `CLEAR 256,16127`
  da linha 10 baixa o teto da memória do BASIC para logo abaixo
  dela; sem isso, variáveis e strings podem atropelar a rotina.

O monitor de linguagem de máquina, que se entra com o comando
`DEBUG`, tem capítulo próprio: o Capítulo 18.

## Capítulo 18 — O monitor DEBUG

O `DEBUG` é o monitor de linguagem de máquina integral da ROM: um
programa separado do BASIC, com prompt próprio, para examinar e
alterar memória e registradores, escrever bytes de uma rotina,
executá-la com pontos de parada (breakpoints) e voltar ao BASIC.
É a ferramenta de bancada para quem escreve código Z80 na própria
máquina, combinando com o `CALL` e o `USR` do Capítulo 17.

O monitor convive com os inteiros e os modos de texto: ao entrar,
o estado do `CLEAR2`/`COLUMN` é guardado e o monitor roda no texto
normal de 32 colunas; ao sair com `Q`, o estado é restaurado e o
modo de texto que estava ativo volta sem pedir fita. Programa,
variáveis, `AB%`/`AB!` e o `USR` do usuário atravessam a visita ao
monitor intactos.

### Entrando e saindo

Digite `DEBUG` e RETURN. O prompt do BASIC some e aparece o prompt
do monitor:

```text
DEBUG

>
```

Dentro do monitor, **tudo é hexadecimal** — endereços, dados e
registradores — e os comandos são de **uma letra só**, sem espaço
depois da letra. Entre dois números vai um espaço ou uma vírgula.
Letra minúscula é aceita e convertida. Comando ou número inválido
não dá mensagem: o monitor responde `#` e volta ao prompt, e a linha
digitada é anulada. Durante uma listagem longa, ^S pausa e qualquer
tecla continua; ^C interrompe e volta ao prompt.

Para voltar ao BASIC, `Q` e RETURN (só `Q`: `QX` dá `#`):

```text
>Q


OK
```

O programa BASIC e as variáveis ficam intactos — `Q` restaura a
pilha salva na entrada e volta ao laço principal, sem limpar nada.
Mas atenção a dois detalhes: se o `DEBUG` estava numa linha de
programa, o `Q` **não retoma** a linha seguinte; volta ao prompt
`OK`, como se o programa tivesse terminado. Se um modo de texto
estava ativo, ele volta sozinho no `Q`, sem fita.

Não há desmontador: o monitor mostra bytes, nunca mnemônicos. Para
ler uma rotina, despeje os bytes com `D` e desmonte à mão ou com a
listagem do manual de referência.

### Examinar memória: D

`Dinicio fim` mostra os bytes do intervalo, inclusive os dois
extremos, 8 por linha no modo de 32 colunas (16 no de 80). O
endereço da linha vem primeiro:

```text
>DC000 C00F

C000 C3 63 C0 C3 D6 CE C3 1B
C008 C3 C3 47 C3 C3 97 C8 C3
```

É a tabela de saltos do kernel: `C3` é `JP`, e cada três bytes são
um salto. Vírgula também separa: `DC000,C00F` faz o mesmo. Sem o
segundo endereço, ou com número inválido, vem `#` e nada é listado.

Com a rotina da hipotenusa do Capítulo 17 instalada em `$3F00`,
depois do `RUN` que imprime `HIPOTENUSA = 5`:

```text
DEBUG

>D3F00 3F0F

3F00 3A 3B 3F B7 20 11 21 BF
3F08 03 11 3C 3F 01 04 00 ED

>Q
```

Confira com o assembly do capítulo anterior: `3A 3B 3F` é
`LD A,(FLAG)`, `B7` é `OR A`, `20 11` é `JR NZ,CALC`. Depois do
`Q`, `PRINT H` continua dando `5` e o `LIST` mostra o programa
inteiro: o monitor não mexeu nele.

### Preencher e mover: F e M

`Finicio fim valor` preenche o intervalo inteiro com o byte dado:

```text
>F3000 300F 5A

>D3000 300F

3000 5A 5A 5A 5A 5A 5A 5A 5A
3008 5A 5A 5A 5A 5A 5A 5A 5A
```

Valor com mais de dois dígitos é truncado pelo byte baixo:
`F3000 3003 2C3` preenche com `C3`, sem avisar.

`Minicio fim destino` copia o bloco para o destino, byte a byte,
para a frente; o original fica intacto:

```text
>M3000 3007 3010

>D3010 3017

3010 5A 5A 5A 5A 5A 5A 5A 5A
```

Cuidado com destino sobreposto ao bloco e maior que a origem: como
a cópia anda para a frente, ela relê bytes já copiados e o padrão
se repete borrado pelo bloco. Para deslocar para cima com
sobreposição, copie em pedaços de trás para a frente.

### Alterar memória: S

`Sendereco` e RETURN entra no modo de substituição: o monitor mostra
o endereço e o byte atual, e espera você digitar. RETURN mantém o
byte e avança; um valor em hexadecimal seguido de RETURN grava e
avança; espaço sai do comando. Continuando o exemplo, trocando os
dois primeiros bytes da área preenchida:

```text
>S3000

3000 5A AA

3001 5A BB

3002 5A  

>
>D3000 3003

3000 AA BB 5A 5A
```

Repare no espaço digitado em `3002`: ele sai do `S` sem gravar nada
naquele endereço. Valor seguido de espaço, em vez de RETURN, grava
aquele byte e já sai.

É com o `S` que se escreve uma rotina byte a byte. Esta conta de 0
a 5, guarda o resultado em `$3000` e para:

```asm
        org $3F40
        ld a,0          ; 3E 00
LOOP:   inc a           ; 3C
        cp 5            ; FE 05
        jr nz,LOOP      ; 20 FB
        ld ($3000),a    ; 32 00 30
        rst $30         ; F7  volta ao monitor
```

Digitando os bytes com `S3F40` (RETURN depois de cada um, espaço no
fim) e conferindo com `D`:

```text
>S3F40

3F40 00 3E

3F41 00 00

3F42 00 3C

3F43 00 FE

3F44 00 05

3F45 00 20

3F46 00 FB

3F47 00 32

3F48 00 00

3F49 00 30

3F4A 00 F7

3F4B 00  

>
>D3F40 3F4A

3F40 3E 00 3C FE 05 20 FB 32
3F48 00 30 F7
```

O `F7` final, `RST $30`, é a instrução de parada do monitor: ao
executá-la, a máquina volta ao prompt `>` com os registradores
salvos, como se verá no `G`. Rotina chamada do BASIC por `CALL` ou
`USR` termina com `RET` (`C9`), como no Capítulo 17; rotina
executada pelo monitor termina com `F7`, porque não há endereço de
retorno esperando na pilha — um `RET` solto desempilha o que estiver
no topo da pilha da imagem de registradores e salta para lá.

### Registradores: X e R

`X` e RETURN mostra a imagem de registradores principais; `R` mostra
a dos alternativos (os com apóstrofo, `A'`–`L'`). Ao entrar no
monitor, a imagem nasce com valores-padrão de reconhecimento:

```text
>X

 A=AA B=BB C=CC D=DD E=EE F=FF H=00 I=FB L=29 M=0029 X=FFFF Y=FFFF P=0653 S=0200 

>R

 A=AA B=BB C=CC D=DD E=EE F=FF H=06 I=FB L=53 M=0653 X=FFFF Y=FFFF P=0653 S=0200 
```

As letras são: `A`–`F`, `H` e `L` os registradores de 8 bits (`F` é
o de flags, `I` o byte de imagem correspondente); `M` é o par `HL`
inteiro; `X` é o `IX`, `Y` o `IY`; `P` é o contador de programa
(PC) e `S` o ponteiro de pilha (SP) com que o `G` vai executar.
Repare que `P=0653` e `S=0200` são só valores iniciais da imagem:
antes de executar qualquer coisa com `G`, confira se são os que você
quer.

`X` seguido da letra mostra só aquele registrador, com um `-` no
fim esperando o que fazer: RETURN mantém e volta ao prompt; um valor
seguido de RETURN troca; espaço mantém (ou troca, se houver valor) e
passa ao próximo registrador da lista.

```text
>XA AA-

>XA AA-BB

>XA BB-
```

Na primeira linha, `XA` e RETURN só olhou. Na segunda, `XABB` e
RETURN trocou `A` para `BB` — o monitor ecoa `XA AA-` e o `BB`
digitado completa a linha. Na terceira, `XA` confirma o novo valor.
O mesmo vale para o `R` com os alternativos, e para os pares:
`XM0029-` e afins aceitam quatro dígitos.

### Executar: G e os pontos de parada

`Gendereco` executa a partir do endereço, com os registradores da
imagem `X`/`R`. `G` sozinho, só RETURN, continua do `P` atual da
imagem — é assim que se retoma depois de uma parada.

Depois do endereço, espaço faz o monitor mostrar `-` e aceitar um
**ponto de parada**: ele grava `F7` (`RST $30`) naquele endereço,
guardando o byte original, e ao chegar lá restaura o byte, salva os
registradores, mostra `#` seguido do endereço e volta ao prompt.
Aceita até dois pontos de parada, separados do mesmo jeito. Com a
rotina escrita acima, parando na instrução que guarda o resultado:

```text
>G3F40 -3F47

#3F47

>XA 05-

>G

#3F4B

>XA 05-
```

Leia a sessão: `G3F40`, espaço (o monitor mostra o `-`), `3F47` e
RETURN executa e para **antes** de executar o `LD ($3000),A` de
`$3F47`, com `A=05` — o laço já contou. `G` sozinho continua dali,
grava o 5 em `$3000` e bate no `F7` de `$3F4A`; o monitor mostra
`#3F4B`, o endereço seguinte ao `RST $30`. Depois do `Q`,
`PRINT PEEK(12288)` no BASIC dá `5`, confirmando a gravação.

Detalhes que importam:

- Ponto de parada é de **uso único**: ao parar, o byte original é
  restaurado e o ponto some. Para parar de novo no mesmo lugar,
  repita o `G` com o ponto.
- O `F7` escrito na própria rotina também para, mesmo sem ponto
  declarado, e o `#` mostra o endereço **seguinte** ao `F7`. No
  ponto declarado, o `#` mostra o endereço do próprio ponto, que
  ainda não executou.
- Executar com `G` usa a pilha da imagem (`S`, padrão `$0200`).
  Rotina que usa `PUSH`/`CALL` escreve abaixo desse endereço;
  confira se a área está livre e se o `S` não aponta para cima do
  programa BASIC ou da própria rotina.
- Não há passo a passo (single-step): o controle é só pelos pontos
  de parada e pelo `F7` na rotina.

### Cuidados

- **Não há proteção nenhuma.** `F`, `M` e `S` escrevem em qualquer
  endereço de RAM, incluindo o programa BASIC, as variáveis, a
  página zero, a área do próprio monitor (`$00C0`–`$00F6`) e a
  cópia do estado guardada na entrada (`$0240`–`$02D6`, no buffer
  do editor — escrever ali compromete a restauração do `Q`); `G`
  executa qualquer endereço, incluindo o meio de uma instrução.
  Endereço errado em `F`/`M` pode apagar o programa sem aviso.
  Salve antes de experimentar.
- Escrever em ROM (`$C000`–`$FFFF`) não grava nada, mas ponto de
  parada em ROM também não funciona: o `F7` não fica gravado e a
  execução não para ali.
- Rotina em laço infinito executada com `G` não responde a ^C: o
  monitor só retoma o controle num `F7` ou ponto de parada. Saída é
  reset; depois de um reset frio, reative `CLEAR2`/`COLUMN` pela
  fita, como de costume.
- `DEBUG` dentro de programa não é ponto de retomada: o `Q` volta ao
  prompt `OK` e o programa não continua da linha seguinte.

## Capítulo 19 — Precisão numérica na prática

O float MBF tem teto físico: mantissa de 24 bits, ~6–7 dígitos
decimais, inteiros exatos só até 16.777.216. Nenhum truque cria um 8º
dígito real. Mas há quatro caminhos práticos, do mais barato ao mais
forte — o primeiro deles é tipo da linguagem.

### 1. Inteiro exato: AB% e AB!

Para contador, placar, posição, mapa, dinheiro em centavos e qualquer
valor que precise ser exato: `AB%` até ±32 mil, `AB!` até ±2,1
bilhões, com `+`/`-`/comparação exatos (Capítulo 5). Lembre da
promoção: `*`/`/`/`^`/funções passam pelo float. Exemplo,
depois do `CLEAR2`: `AB!=2000000000:PRINT AB!+147483647` imprime
` 2147483647`, dígito a dígito, até o teto do tipo.

### 2. Ponto fixo escalado sobre o float

Guardar o valor multiplicado por uma escala fixa dá decimal exato sem
tipo novo, porque inteiro até 16.777.216 é exato no float:

- escala 100 (centavos): exato até 167.772,16, passo 0,01;
- escala 1000 (milésimos): exato até 16.777,216, passo 0,001.

Soma, subtração e comparação são exatas; multiplicação e divisão
precisam reescalar e podem sair da faixa exata — é onde a convenção
exige cuidado. Com `AB!` a mesma convenção ganha faixa muito maior:
centavos exatos até 21.474.836,47, desde que a conta fique em
`+`/`-`/comparação. Exemplo em centavos no float:
`C=123456:PRINT C/100` imprime ` 1234.56 `, e somar centavos
em `C` nunca perde um centavo no caminho.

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

Exemplo: `PRINT ABS(-3);ABS(3)` → ` 3  3 `.

### AND

E bit a bit entre inteiros de 16 bits convertidos do float
(Capítulo 4). Com inteiro `AB%`/`AB!`, promove para float.

Exemplo: `PRINT (12 AND 10)` → ` 8 `.

### ASC(a$)

Código do primeiro caractere. `PRINT ASC("A")` → ` 65 `. `ASC("")` dá
`?PI ERRO`.

Exemplo: `PRINT ASC("A")` → ` 65 `.

### ATN(x)

Arco-tangente em radianos. `PRINT ATN(1)` → ` .785398 `.

Exemplo: `PRINT ATN(1)` → ` .785398 ` (π/4).

### AUTO [inicio[-fim]]

Numeração automática de linhas a partir de 10 (ou de `inicio`, até
`fim`). Saia com ^C. Só modo direto.

Exemplo: `AUTO 100` no modo direto numera 100, 110, 120…; ^C sai.

### BEEP / NOBEEP — NOVO

`BEEP` liga e `NOBEEP` desliga só o bip ao apertar tecla:
prompt, editor, `INPUT` e tecla durante o programa. Comandos
de palavra única, sem argumento, com token próprio (`BEEP`
`$E1`, `NOBEEP` `$E2`) e reservados como nome de variável.
`CHR$(7)`, bip de fim de linha, boot e `SOUND`/`TEMPO` não são
afetados — em especial, `PRINT CHR$(7)` bipa mesmo depois de
`NOBEEP` e não altera o estado. Para saber o estado:
`PRINT PEEK(244)` imprime `1` se ligado e `0` se desligado
(`POKE 244,1`/`POKE 244,0` equivalem a `BEEP`/`NOBEEP`).
Nasce ligado ao ligar o micro; reset quente e `DEBUG`
preservam o estado. Capítulo 11.

Exemplo: `NOBEEP:PRINT PEEK(244)` imprime ` 0 `; depois,
`BEEP:PRINT PEEK(244)` imprime ` 1 `.

### CALL endereco

Chama rotina em linguagem de máquina no endereço decimal; ela deve
terminar com `RET`. `CALL 49169` chama `$C001`. Chame pelos pontos
documentados, não por endereços internos: ver Capítulo 17.

Exemplo: `POKE 12288,201:CALL 12288:PRINT "VOLTOU"` grava um `RET` em 12288, chama e volta.

### CHR$(n)

String de um caractere, código n de 0 a 255; fora disso, `?PI ERRO`.
Códigos de controle movem o cursor (Capítulo 7) — **CORRIGIDO**:
`CHR$(12)` avança, `CHR$(127)` apaga à esquerda, `ESC =` posiciona na
linha/coluna certas.

Exemplo: `PRINT CHR$(65);CHR$(66)` → `AB`; `PRINT CHR$(7)` bipa.

### CIRCLE x,y,r — NOVO

Círculo de centro (x,y), raio r de 0 a 127, em `GR`/`GR6`/`HGR`/
`HGR2`, cor/paleta atuais, recorte nas bordas. Sintaxe sem
parênteses; `CIRCLE` é palavra reservada (token `$E0`). `r`
fora de 0–127: `?FC ERRO`; em `TEXT`: `?TI ERRO`. Capítulo 12.

Exemplo: `GR6:COLOR=3:CIRCLE 64,96,60` desenha o círculo;
volte com `TEXT`.

### CLEAR [strings[,himem]]

Zera variáveis/strings/`DATA`/`CONT`, opcionalmente redefine espaço
de strings e himem, sem apagar o programa.
`CLEAR 1000` é o remédio para string longa em laço.

Exemplo: `A=5:CLEAR:PRINT A` → ` 0 `; `CLEAR 1000` reserva 1000 bytes de strings.

### CLEAR2 [strings[,himem]] — NOVO

Ativa os inteiros exatos (payload tipo 1): na primeira vez carrega o
bloco `INT32` da fita; já íntegro, só limpa como o `CLEAR`. Himem
limitado ao teto dos payloads alocados; programa que invade o espaço
do payload dá `?FM ERRO`; conteúdo que não confere dá `?FI ERRO`.
Token `$E6`. Capítulo 14.

### COLOR=n

Seleciona cor de desenho n (0–3) e força a paleta 1
(verde/amarelo/azul/vermelho) em `GR`/`GR6`; em `HGR`/`HGR2` troca o
CSS sem apagar; em `TEXT` guarda para depois. Sem o `=`, erro de
sintaxe. Fora de 0–3: `?PI ERRO`. `COLOR=3:PLOT 0,0`.

Exemplo: `GR:COLOR=3:PLOT 0,0 TO 127,63` traça a diagonal em vermelho.

### COLOR2=n — NOVO

Como `COLOR=n`, forçando a paleta 2 (buff/ciano/magenta/laranja).
Trocar de paleta recolore a tela inteira sem redesenhar. Tabela no
Capítulo 12.

Exemplo: `GR6:COLOR2=2:CIRCLE 64,96,20` desenha em magenta (paleta 2).

### COLUMN 32 | COLUMN 80 — NOVO

Ativa o payload tipo 2 e o modo de texto: `COLUMN 80` mono 64×32;
`COLUMN 32` colorido 32 colunas (em `GR`/`GR6`; dentro do mono, vai
direto ao colorido em `GR6`). Primeira ativação carrega o bloco
`TXPRN` da fita e limpa variáveis; depois, alterna sem fita e sem
limpar. Outro parâmetro dá `?PI ERRO`. Capítulos 12 e 14.

### CONT

Retoma programa pausado por `STOP` ou ^C. Sem pausa válida (ou após
editar): `?NC ERRO`.

Exemplo:

```basic
10 PRINT "ANTES":STOP
20 PRINT "DEPOIS"
RUN
CONT
```

O `RUN` pausa em `PAUSA EM 10`; o `CONT` imprime `DEPOIS`.

### COS(x)

Cosseno, x em radianos.

Exemplo: `PRINT COS(0)` → ` 1 `.

### DATA constantes

Lista de constantes numéricas/strings para `READ`. Executado, é
pulado. String pode ir sem aspas; palavra-chave vira texto.

Exemplo:

```basic
10 READ A$:PRINT A$
20 DATA "MC-1000A"
```

### DEBUG

Entra no monitor de linguagem de máquina integral da ROM (prompt
`>`, comandos de uma letra `D`/`F`/`G`/`M`/`Q`/`R`/`S`/`X`, tudo em
hexadecimal). Capítulo 18. Convive com `CLEAR2`/`COLUMN`: o `Q`
restaura o estado e reativa o modo de texto sem fita.

Exemplo: digite `DEBUG` no modo direto para entrar e `Q` no monitor para voltar ao BASIC.

### DEF FN nome(parametro)=expr

Define função de um parâmetro float; chama-se com `FN nome(expr)`. Em
modo direto: `?DI ERRO`. Parâmetro com sufixo inteiro: erro de
sintaxe.

Exemplo:

```basic
10 DEF FN D(X)=2*X
20 PRINT FN D(21)
```

Saída: ` 42 `.

### DIM nome(dimensoes)[,...]

Dimensiona array (índices de 0 ao limite dado), de qualquer tipo,
inclusive `DIM A%(100),B!(10)`. Sem `DIM`, primeiro uso cria 0–10.
Redimensionar: `?MR ERRO`.

Exemplo: `DIM A(3):A(3)=9:PRINT A(3)` → ` 9 `.

### DRAW dx,dy / UNDRAW dx,dy

Linha relativa ao último ponto (deslocamentos podem ser negativos);
`UNDRAW` apaga. Em `TEXT`: `?TI ERRO`; resultado fora da tela:
`?PI ERRO`. **CORRIGIDO:** diagonal de 45° até x=255 não trava mais.

Exemplo: `GR:COLOR=3:PLOT 10,10:DRAW 20,0:UNDRAW 20,0` traça e apaga a mesma linha.

### EDIT linha

Editor da linha dada (subcomandos `L I D S H X Q`, espaço, RETURN).
Capítulo 7. Só modo direto.

Exemplo: com a linha 10 no programa, `EDIT 10` no modo direto entra no editor dela (Capítulo 7).

### END

Encerra o programa. Separa o principal das sub-rotinas.

Exemplo:

```basic
10 PRINT "FIM":END
20 PRINT "NAO CHEGA"
```

### EXIT — CORRIGIDO

Warm reset por comando: restaura estado, preserva o programa e os
inteiros do `CLEAR2`, limpa variáveis e desliga o modo de texto
(reativação sem fita). Sem parâmetro nesta ROM — `EXIT N` dá
`?SN ERRO` (o `EXIT [N]` é só da B). Para apagar o programa,
`NEW`. Capítulo 15.

Exemplo: digite `EXIT` no modo direto — variáveis somem, o programa fica (`LIST` confere).

### EXP(x)

e elevado a x. Estouro: `?SE ERRO`; x muito negativo: 0.

Exemplo: `PRINT EXP(1)` → ` 2.71828 `.

### FAST / SLOW — CORRIGIDO (SLOW)

`SLOW` liga o modo de leitura de teclado a cada comando, com o
espaço provocando a pausa breve enquanto segurado (flag 864 = 1);
`FAST` desliga, o espaço não tem efeito e a leitura entre comandos
é rareada 1 em 8 enquanto o programa roda (latência de ^C/^S de no
máximo 8 comandos; `INKEY$` lê fresco). Sem pausa automática
adicional entre comandos; ^S pausa nos dois modos. Na ROM original
`SLOW` caía no `SET` e dava erro.

Exemplo: `SLOW:PRINT PEEK(864):FAST:PRINT PEEK(864)` imprime ` 1 ` e depois ` 0 `.

### FORMAT — NOVO

Formatação do armazenamento da expansão (pendrive/SD): reconhecida
nesta ROM, sem a expansão dá `?FI ERRO` por limitação de hardware.
Token `$EF`.

### FOR var=inicio TO fim [STEP passo] … NEXT [var]

Laço contado; teste só no `NEXT` (corpo executa ao menos uma vez);
`STEP 0` não termina. Variável pode ser `I%`/`I!` com `STEP` inteiro.
`NEXT` sem `FOR`: `?NF ERRO`.

Exemplo: `FOR I=1 TO 3:PRINT I;:NEXT` → ` 1  2  3 `.

### FRE(expr) / FRE(a$)

Função sempre com parênteses e argumento (`FRE 0`/`FRE()` dão
`?SN ERRO`); o argumento pode ser expressão. `FRE(0)`: memória
livre para programa e variáveis — sem programa em 16 KiB, 14.614 no
boot, 12.655 só com inteiros, 12.198 só com gráficos/texto e 9.983
com os dois. `FRE("")`: espaço de strings livre. Qualquer outro
número, inclusive 1–5, devolve memória livre como `FRE(0)` — os
valores especiais 1–5 são da expansão de armazenamento.

Exemplo: `PRINT FRE(0);FRE("")` → ` 14614  512 ` sem programa e sem payloads carregados.

### FN nome(expr)

Chama função definida com `DEF FN`.

Exemplo:

```basic
10 DEF FN D(X)=2*X
20 PRINT FN D(21)
```

Saída: ` 42 `.

### GOSUB linha / RETURN

Sub-rotina e retorno. `RETURN` sem `GOSUB`: `?RG ERRO`.

Exemplo:

```basic
10 GOSUB 30:PRINT "VOLTOU":END
30 PRINT "SUB":RETURN
```

Saída: `SUB` e depois `VOLTOU`.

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

Exemplo: `GR:COLOR=3:PLOT 0,0 TO 127,63`; volte com `TEXT`.

### GR6 — NOVO

Modo gráfico colorido 128×192 em 4 cores (x 0–127, y 0–191), limpa a
tela ao entrar. O primeiro `GR6` também ativa o payload tipo 2,
carregando o bloco `TXPRN` da fita se preciso (com o `CLEAR` da
primeira carga); depois entra direto. Com o payload, `PRINT`/`HOME`
legíveis na grade 32×32 e `INPUT$`/`PUT$` disponíveis. Token `$E3`.
Capítulos 12–14.

### HGR

Alta resolução 256×192 **preto/branco** (CSS=1), limpa a tela.
x 0–255, y 0–191.

Exemplo: `HGR:PLOT 0,0 TO 255,191`; volte com `TEXT`.

### HGR2 — NOVO

Alta resolução 256×192 **preto/verde** (CSS=0), limpa a tela. Mesmas
coordenadas do `HGR`. `COLOR=n`/`COLOR2=n` alternam branco/verde sem
apagar a imagem.

Exemplo: `HGR2:PLOT 0,191 TO 255,0`; volte com `TEXT`.

### HOME

Limpa a tela de texto, cursor no canto superior esquerdo.

Exemplo: `HOME:PRINT "CANTO"` limpa a tela e escreve no canto superior esquerdo.

### IF cond THEN linha|comando / IF cond GOTO linha

Desvio condicional; sem `ELSE`. Condição é expressão: diferente de 0
é verdadeiro.

Exemplo: `A=7:IF A>5 THEN PRINT "MAIOR"` → `MAIOR`.

### INP(porta)

Lê byte da porta de E/S (0–255).

Exemplo: `PRINT INP(128)` mostra o byte lido da porta de vídeo.

### INPUT ["prompt";] var[,var...]

Lê dados do teclado. Dado inválido: `?REENTRE DADOS` e pede de novo —
**CORRIGIDO** (antes: `?SN ERRO`). Sobrando dado: `?IGNOROU EXTRA`.
Em modo direto: `?DI ERRO`. `INPUT AB!` lê inteiro exato depois do
`CLEAR2`.

Exemplo:

```basic
10 INPUT "IDADE";A
20 PRINT "DAQUI A 10 ANOS: ";A+10
```

### INKEY$ — NOVO

Função de string sem parênteses e sem argumento (token `$E8`,
palavra reservada): devolve `""` se nenhuma tecla estava
pressionada na última checagem do laço de comandos, ou uma string
de 1 caractere com a tecla. Não bloqueia, não consome e não tem
fila: tecla segurada repete a cada comando, e avaliações repetidas
no mesmo comando veem o mesmo estado; em modo direto vale o estado
da última checagem. `INKEY$()` e `INKEY$` como comando solto dão
`?SN ERRO`. Equivale a `A$="":IF PEEK(285) THEN
A$=CHR$(PEEK(283))` (Capítulo 8). ^C quebra e ^S pausa antes do
próximo comando, sem entregar `CHR$(3)`/`CHR$(19)` ao programa;
espaço devolve `" "` nos dois modos (em `FAST` sem frear; em `SLOW`
com a pausa breve por comando). O joystick entra como tecla pelo
mesmo caminho.

Exemplo (espera uma tecla; Q sai):

```basic
10 A$=INKEY$:IF A$="" THEN 10
20 IF A$="Q" THEN END
30 PRINT A$;:GOTO 10
```

### INPUT$(X,Y,M,N) — NOVO

Lê o retângulo de bytes (X,Y)–(M,N) da VRAM e devolve como string
crua, inclusive byte zero. X/M 0–31, Y/N 0–191, inclusivo; área
acima de 255 bytes dá `?FC ERRO`, fora da faixa ou invertido dá
`?PI ERRO`. Só após ativar o payload tipo 2 (`COLUMN` ou `GR6`);
antes, `?FC ERRO`. Token `$ED`. Capítulo 13.

### INT(x)

Maior inteiro menor ou igual a x. `INT(-2.5)` = -3. Não é truncamento
para negativos — para truncar em direção a zero, atribua a `AB%`/`AB!`
ou use `SGN(x)*INT(ABS(x))`.

Exemplo: `PRINT INT(2.9);INT(-2.5)` → ` 2 -3 `.

### INVERSE / NORMAL

Vídeo de texto invertido / normal.

Exemplo: `INVERSE:PRINT "INVERTIDO":NORMAL:PRINT "NORMAL"`.

### KILL / RENAME / COPY / MOVE — NOVO

Operações de arquivo da expansão de armazenamento: reconhecidas
nesta ROM, sem a expansão dão `?FI ERRO` por limitação de hardware.
Tokens `$E9`–`$EC`.

### LEFT$(a$,n) / RIGHT$(a$,n) / MID$(a$,i[,n])

Pedaços de string, com clamp nas bordas; `MID$` é 1-based e `i ≤ 0`
dá `?PI ERRO`. Capítulo 13.

Exemplo: `PRINT LEFT$("ABCDEF",2);"-";RIGHT$("ABCDEF",2);"-";MID$("ABCDEF",3,2)` → `AB-EF-CD`.

### LEN(a$)

Comprimento da string. Literal acima de 255 caracteres dá `?FC ERRO`
— **CORRIGIDO** (antes o comprimento dava a volta).

Exemplo: `PRINT LEN("MC-1000A")` → ` 8 `.

### LET var=expr

Atribuição; `LET` é opcional. Conversões e erros no Capítulo 5
(`?SE` fora da faixa do inteiro, `?TI` tipo errado).

Exemplo: `LET A=6*7:PRINT A` → ` 42 ` (o `LET` pode ser omitido).

### LIST [faixa]

Lista o programa ou faixa de linhas (`LIST`, `LIST 50`,
`LIST 50-90`, `LIST 50-`, `LIST -90`) no `PR#` ativo. ^S pausa,
^C interrompe; tecla segurada não congela — **CORRIGIDO**. Só
numérico nesta ROM: o `LIST` string com filtro/nome exato é só da
B. Com `PR#1`/`PR#2`, a listagem vai para a impressora.

Exemplo: `LIST 10-20` lista só as linhas de 10 a 20; `LIST` lista tudo.

### LOAD nome / LOAD* matriz

Carrega programa da fita pelo nome de até 5 caracteres — **CORRIGIDO:**
cabeçalho inválido rejeitado sem escrever memória, leitura com
timeout, paridade com retry, retorno com interrupções restauradas.
`LOAD* AB` carrega dados de matriz numa matriz já dimensionada com as
mesmas dimensões. Capítulo 14.

Exemplo: com a fita rebobinada e PLAY apertado, `LOAD JOGO` carrega o programa de nome `JOGO`; matriz: `DIM AB(2)` numa linha e `LOAD* AB` na seguinte.

### LOG(x)

Logaritmo natural. x ≤ 0: `?PI ERRO`.

Exemplo: `PRINT LOG(10)` → ` 2.30259 ` (logaritmo natural).

### NEW

Apaga programa, variáveis, arrays e `DEF FN` e reinicia a
execução — idêntico nas três ROMs (token `$AC`, rotina `$D9A1`).
Não limpa tela/modo, não desativa `CLEAR2`/`COLUMN`/inteiros e
preserva o teto de memória. Contraste: `CLEAR` preserva o
programa; `EXIT` faz warm reset preservando o programa.

Exemplo: digite `NEW` no modo direto antes de começar um programa novo.

### NEXT [var]

Fecha o `FOR`. Sem `FOR` correspondente: `?NF ERRO`.

Exemplo: `FOR I=1 TO 2:PRINT I;:NEXT I` → ` 1  2 `.

### NOBEEP — NOVO

Desliga só o bip de tecla; `BEEP` religa. Ver `BEEP / NOBEEP`
e o Capítulo 11.

Exemplo: `NOBEEP:PRINT PEEK(244)` → ` 0 `.

### NORMAL

Ver `INVERSE`.

Exemplo: `NORMAL:PRINT "NORMAL"` volta ao vídeo normal depois de um `INVERSE`.

### NOT expr

Negação bit a bit (sobre inteiro de 16 bits convertido). `NOT 0` = -1,
`NOT -1` = 0. Com inteiro `AB%`/`AB!`, promove para float.

Exemplo: `PRINT NOT 0;NOT -1` → `-1  0 `.

### ON expr GOTO linhas / ON expr GOSUB linhas

Desvio múltiplo: valor trunca; 0 ou acima da lista continua no comando
seguinte; negativo ou acima de 255: `?PI ERRO`.

Exemplo:

```basic
10 A=2:ON A GOTO 30,40
30 PRINT "UM":END
40 PRINT "DOIS"
```

Saída: `DOIS`.

### OR

Ou bit a bit entre inteiros de 16 bits convertidos do float
(Capítulo 4). Com inteiro `AB%`/`AB!`, promove para float.

Exemplo: `PRINT (12 OR 10)` → ` 14 `.

### OUT porta,valor

Escreve byte na porta de E/S (0–255).

Exemplo: `OUT 128,PEEK(245)` regrava na porta de vídeo o valor da sombra do BASIC (endereço 245), sem mudar o modo.

### PEEK(endereco)

Lê byte da memória. Endereço trunca em 16 bits. Úteis: 262 modo,
283 tecla, 285 tecla pressionada, 864 `FAST`/`SLOW` (Apêndice E).

Exemplo: `PRINT PEEK(244);PEEK(262)` → ` 1  255 ` (bip ligado, modo BASIC).

### PLOT x,y [TO x,y ...] / PLOT TO x,y

Ponto e polilinha com a cor atual, coordenadas absolutas do modo.
Em `TEXT`: `?TI ERRO`; fora da faixa: `?PI ERRO`. **CORRIGIDO:**
diagonal de 45° até x=255 termina.

Exemplo: `GR:COLOR=3:PLOT 10,10 TO 60,10 TO 60,50`; volte com `TEXT`.

### POKE endereco,valor

Escreve byte na memória. Sem validação de faixa além do truncamento
de 16 bits — responsabilidade do programador.

Exemplo: `POKE 12288,65:PRINT PEEK(12288)` → ` 65 `.

### POS(expr)

Coluna atual de saída. O argumento é pseudo-parâmetro.

Exemplo: `PRINT "ABC";POS(0)` → `ABC 3 `, a coluna de saída depois do `ABC`.

### PR#n

Canal de saída: `PR#0` tela, `PR#1` impressora, `PR#2` tela +
impressora. `PR#3`–`PR#6` são da expansão de armazenamento/PL48:
nesta ROM dão `?FI ERRO`, sem alterar o canal. `PR#7` em diante dá
`?PI ERRO`. Capítulo 16.

### PRINT [lista]

Imprime expressões/strings com separadores `;` e `,` (campo de 14),
cláusulas `TAB(n)`/`SPC(n)`/`VTAB(n)`. Em modo gráfico escreve na
VRAM; nos modos de texto do `COLUMN`, escreve na grade. `VTAB`
**CORRIGIDO**; `TAB(0)` dá `?PI ERRO`. Destino pelo `PR#`: tela,
impressora ou ambos.

Exemplo: `PRINT "A=";6*7` → `A= 42 `.

### PUT$(W$,X,Y,M,N) — NOVO

Grava a expressão string `W$` no retângulo de bytes (X,Y)–(M,N) da
VRAM, truncando no tamanho do retângulo. Mesmas faixas e erros do
`INPUT$`; área acima de 255 bytes dá `?FC ERRO` antes de escrever.
Só após ativar o payload tipo 2. Token `$EE`. Capítulo 13.

### READ var[,var...]

Lê constantes dos `DATA` na ordem. Fim dos dados: `?FD ERRO`.
`READ AB!` é exato.

Exemplo:

```basic
10 READ A,B:PRINT A+B
20 DATA 20,22
```

Saída: ` 42 `.

### REM comentario

Comentário até o fim da linha; aparece no `LIST`, não executa.

Exemplo:

```basic
10 REM COMENTARIO
20 PRINT "OK"
```

### RESTORE [linha]

Reposiciona a leitura de `DATA` no início (ou na linha dada).

Exemplo:

```basic
10 READ A:RESTORE:READ B:PRINT A;B
20 DATA 7
```

Saída: ` 7  7 `.

### RETURN

Retorno de `GOSUB`. Sem `GOSUB`: `?RG ERRO`.

Exemplo:

```basic
10 GOSUB 30:END
30 PRINT "SUB":RETURN
```

### RND(x)

Aleatório em [0,1): x > 0 próximo, x < 0 ressemeia/repete, `RND(0)`
repete o último (`.811635` se nenhum).

Exemplo: `PRINT INT(RND(1)*6)+1` sorteia um dado de 1 a 6.

### RUN [linha]

Executa o programa (do início ou da linha dada), limpando variáveis.

Exemplo: `RUN` executa do início; `RUN 30` começa na linha 30.

### SAVE nome / SAVE* matriz

Grava programa na fita pelo nome de até 5 caracteres — **CORRIGIDO:**
faixa inválida rejeitada, retorno com interrupções restauradas.
`SAVE* AB` grava só os dados da matriz dimensionada `AB`.
`SAVE`/`LOAD` consomem o resto da linha. Capítulo 14.

Exemplo: com RECORD+PLAY apertados, `SAVE JOGO` grava o programa com o nome `JOGO`; matriz: `DIM AB(2):AB(2)=7` numa linha e `SAVE* AB` na seguinte.

### SET x,y

Redefine a origem gráfica para (x,y).

Exemplo: `GR:COLOR=3:SET 64,32:PLOT TO 127,63` traça do ponto de origem (64,32) até (127,63).

### SGN(x)

Sinal de x: -1, 0 ou 1.

Exemplo: `PRINT SGN(-9);SGN(0);SGN(9)` → `-1  0  1 `.

### SIN(x) / COS(x) / TAN(x)

Trigonométricas em radianos, precisão ~1e-6. `TAN` perto de π/2 pode
dar `?DZ ERRO`.

Exemplo: `PRINT SIN(0);COS(0);TAN(0)` → ` 0  1  0 `.

### SOUND nota,duracao,canal

Toca nota (código da tabela de 96 notas), duração 0–255, canal 1–3.
Fora da faixa: `?PI ERRO`. **CORRIGIDO:** não trava mais sem
interrupções (nota descartada) e a espera tem teto.

Exemplo: `TEMPO 100,2,1:SOUND 87,15,1` toca uma nota no canal 1.

### SPC(n) / TAB(n) / VTAB(n)

Cláusulas do `PRINT`: espaços, coluna (1-based), linha. `VTAB`
**CORRIGIDO**. Capítulo 16.

Exemplo: `PRINT TAB(5);"X";SPC(3);"Y"` põe o `X` na coluna 5 e o `Y` três espaços depois.

### SQR(x)

Raiz quadrada — é `SQR`, não `SQRT`. x < 0: `?PI ERRO`.

Exemplo: `PRINT SQR(144)` → ` 12 `.

### STEP

Cláusula do `FOR`: passo do laço. Com variável inteira, use passo
inteiro.

Exemplo: `FOR I=10 TO 0 STEP -5:PRINT I;:NEXT` → ` 10  5  0 `.

### STOP

Pausa com `PAUSA EM n`; retoma com `CONT`.

Exemplo:

```basic
10 PRINT "ANTES":STOP
20 PRINT "DEPOIS"
RUN
CONT
```

O `RUN` pausa com `PAUSA EM 10`; o `CONT` imprime `DEPOIS`.

### STR$(x)

Número como string, no formato do `PRINT`. Exato para `AB!`:
`STR$(AB!)` com `AB!=2000000000` devolve `"2000000000"`.

Exemplo: `PRINT STR$(42)+"!"` → ` 42!`.

### TEMPO envelope,compasso,canal

Envelope 0–255, compasso 0–3, canal 1–3. Fora da faixa: `?PI ERRO`.
Uma vez por canal, salvo redefinir compasso.

Exemplo: `TEMPO 100,2,1:SOUND 87,15,1` prepara o canal 1 e toca uma nota.

### TEXT

Volta ao modo texto 32×16.

Exemplo: `TEXT:PRINT "TEXTO"` volta ao modo texto e escreve.

### THEN

Cláusula do `IF`: `IF cond THEN linha|comando`.

Exemplo: `IF 2>1 THEN PRINT "SIM"` → `SIM`.

### TLOAD

Carrega código de máquina da fita e executa em `$0200`, no modo de
jogo (flag de modo 262 = 0) — **CORRIGIDO:** validação/timeout de
cassete e entrada com interrupções ligadas. Capítulo 14.

Exemplo: com a fita do jogo rebobinada e PLAY apertado, digite `TLOAD` — o bloco carrega em `$0200` e executa.

### TO

Cláusula do `FOR` e do `PLOT` (polilinha).

Exemplo: `FOR I=1 TO 3:PRINT I;:NEXT` → ` 1  2  3 ` (no `PLOT`, `TO` liga os pontos da polilinha).

### TRON / TROF

Rastreio de linhas `[n]` ligado/desligado.

Exemplo:

```basic
10 TRON
20 PRINT "X"
30 TROF
```

Com `RUN`, sai `[10][20]X` e `[30]`.

### TSAVE "nome",endereco,tamanho — NOVO

Grava bloco de memória em fita no formato que o `TLOAD` lê:
nome literal entre aspas, de 1 a 12 caracteres (sem aspas,
vazio ou maior: `?SN ERRO`); endereço e tamanho são expressões,
com endereço ≥ 256, tamanho > 0 e endereço + tamanho < 49152
(`$C000`) — fora disso, `?PI ERRO` e nada é gravado. Encerra a
linha: nada pode vir depois dele, nem após `:` (`?SN ERRO`).
Palavra reservada (token `$E7`). Capítulo 14.

Exemplo: com RECORD+PLAY apertados, `TSAVE "JOGO",512,2048`
grava 2048 bytes a partir de 512 (`$0200`); depois, `TLOAD`
carrega e executa esse bloco.

### UNDRAW dx,dy / UNPLOT ...

Apagam linha relativa / ponto e polilinha. Mesmas regras de
`DRAW`/`PLOT`, inclusive a diagonal corrigida.

Exemplo: `GR:COLOR=3:PLOT 10,10 TO 60,10:UNPLOT 60,10:UNDRAW -50,0` apaga o ponto final e a linha de volta.

### USR(x)

Chama rotina de máquina pelo vetor em RAM (`$0303`); sem vetor,
`?PI ERRO`. Livre para o usuário também nos modos de texto
`COLUMN`: escreve-se com `PRINT`. Exemplo com dois parâmetros
(hipotenusa) no Capítulo 17.

Exemplo: `POKE 771,195:POKE 772,0:POKE 773,48:POKE 12288,201:PRINT USR(7)` instala um `RET` em 12288 como rotina e imprime ` 7 ` (Capítulo 17).

### VAL(a$)

Número lido do início da string; para no primeiro caractere inválido.
Exato para inteiro de 32 bits: `VAL("2000000000")` não perde dígito.
Expoente absurdo: `?SE ERRO` — **CORRIGIDO** (antes dava a volta).

Exemplo: `PRINT VAL("42ABC");VAL("ABC")` → ` 42  0 `.

### VTAB(n)

Cláusula do `PRINT`: linha 0–15 (32 colunas) ou 0–23 (80), coluna
preservada. **CORRIGIDO**: antes jogava o cursor para fora da VRAM.

Exemplo: `HOME:PRINT VTAB(12);"LINHA 12"` escreve na linha 12 da tela.

### WAIT porta,mascara[,xor]

Espera condição na porta de E/S. Sem timeout.

Exemplo: `WAIT 128,128` espera o bit 7 da porta de vídeo subir — sem timeout, só sai quando a condição vale.

### WIDTH n — CORRIGIDO

Largura da linha de saída, validada de 1 até a largura da tela; fora
disso, `?PI ERRO`. Antes qualquer valor era aceito e quebrava a
tabulação.

Exemplo: `WIDTH 29:PRINT "LINHA CURTA"` quebra a saída em 29 colunas; `WIDTH 32` volta ao normal.

## Apêndice A — Mensagens de erro

Formato: `?XX ERRO` em modo direto, `?XX ERRO EM n` em programa, onde
`XX` é o código e `n` a linha. A lista do Apêndice A do manual de 1985
é imagem na transcrição; a tabela abaixo é a tabela real de códigos
da ROM (19 códigos), com o significado medido nas rotinas que os
geram.

| Código | Significado | Causas típicas |
|---|---|---|
| `?NF` | `NEXT` sem `FOR` | `NEXT` solto; variável de `FOR` reusada em laço interno |
| `?SN` | erro de sintaxe | comando malformado; `AB%` antes do `CLEAR2`; nome começando com palavra reservada; nome do `TSAVE` sem aspas, vazio ou com mais de 12 caracteres; comando depois do `TSAVE` na mesma linha |
| `?RG` | `RETURN` sem `GOSUB` | `RETURN` solto ou caindo em sub-rotina |
| `?FD` | fim dos dados | `READ` além do último `DATA` |
| `?PI` | parâmetro inválido | coordenada/cor/canal fora da faixa; `SQR`/`LOG` fora do domínio; `WIDTH` fora da tela; `TAB(0)`; `USR` sem vetor; `PR#7` em diante; `INPUT$`/`PUT$` fora da faixa ou invertido; `TSAVE` com endereço menor que 256, tamanho zero ou fim em `$C000` ou acima |
| `?SE` | estouro numérico | float acima de ~1,7×10³⁸; `1E256`; inteiro fora da faixa ou `+`/`-` estourando |
| `?FM` | falta memória | programa/array/recursão grandes demais |
| `?LI` | linha inexistente | `GOTO`/`GOSUB`/`RUN`/`RESTORE` para linha que não existe |
| `?II` | índice fora da faixa | acesso além do `DIM` |
| `?MR` | redimensionamento | `DIM` repetido no mesmo array |
| `?DZ` | divisão por zero | inclusive `0/0` e `0^-1` |
| `?DI` | só em programa | `INPUT`/`DEF FN` em modo direto |
| `?TI` | tipo incompatível | string em variável numérica e vice-versa; `PLOT`/`CIRCLE` em `TEXT`; comandos gráficos dentro dos modos de texto `COLUMN` |
| `?FC` | chamada de função inválida | literal de string acima de 255; raio de `CIRCLE` fora de 0–127; `INPUT$`/`PUT$` antes do payload tipo 2 ou com área acima de 255 bytes |
| `?CL` | string longa demais | concatenação acima de 255 caracteres |
| `?CC` | expressão de string complexa demais | temporários de string esgotados numa expressão só |
| `?NC` | não pode continuar | `CONT` sem pausa válida |
| `?FI` | recurso indisponível | bloco de fita `INT32`/`TXPRN` que não confere; `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT` e `PR#3`–`PR#6` sem a expansão de armazenamento/PL48 |
| `?FO` | falta operando | expressão ou comando incompleto |

Mensagens que não são erro: `OK` (prompt), `PAUSA EM n` (`STOP`/^C),
`?REENTRE DADOS` (dado inválido no `INPUT`, pede de novo),
`?IGNOROU EXTRA` (dado sobrando no `INPUT`) e
`REBOBINE A FITA E / REAPERTE O BOTAO PLAY` (cassete pedindo a fita).

## Apêndice B — Palavras reservadas

São 112 palavras-chave tokenizadas: as 96 originais, sem
alteração, mais 16 novas com token próprio (a lista do
Apêndice B do manual de 1985 é imagem na transcrição; esta é a
tabela real). Nome de variável não pode começar com nenhuma
delas. Programas antigos tokenizam idênticos. Não há abreviação de
três letras nesta ROM: palavra-chave se digita por extenso.

Comandos originais (54): `END FOR NEXT DATA EXIT INPUT DIM READ LET GOTO RUN IF
RESTORE GOSUB RETURN REM STOP OUT ON HOME WAIT DEF POKE PRINT PR#
SOUND GR HGR COLOR TEXT PLOT TRO UNPLOT SET CALL DRAW UNDRAW TEMPO
WIDTH CONT LIST CLEAR LOAD SAVE NEW TLOAD COLUMN AUTO FAST SLOW EDIT
INVERSE NORMAL DEBUG`.

Cláusulas e operadores originais (18): `TAB( TO FN SPC( THEN NOT STEP VTAB(
+ - * / ^ AND OR > = <`.

Funções originais (24): `SGN INT ABS USR FRE INP POS SQR RND LOG EXP COS SIN TAN
ATN PEEK LEN STR$ VAL ASC CHR$ LEFT$ RIGHT$ MID$`.

**Palavras novas (16), token próprio acrescentado sem alterar
os 96 originais:**

| Token | Palavra | Uso |
|---|---|---|
| `$E0` | `CIRCLE` | `CIRCLE x,y,r` (Capítulo 12) |
| `$E1` | `BEEP` | liga o bip de tecla (Capítulo 11) |
| `$E2` | `NOBEEP` | desliga o bip de tecla (Capítulo 11) |
| `$E3` | `GR6` | modo gráfico 128×192; ativador do payload tipo 2 (Capítulos 12 e 14) |
| `$E4` | `COLOR2` | `COLOR2=n`, segunda paleta (Capítulo 12) |
| `$E5` | `HGR2` | alta resolução preto/verde (Capítulo 12) |
| `$E6` | `CLEAR2` | `CLEAR` + inteiros exatos de fita (Capítulo 14) |
| `$E7` | `TSAVE` | `TSAVE "NOME",endereco,tamanho` (Capítulo 14) |
| `$E8` | `INKEY$` | função de string sem parênteses: tecla sem bloquear (Capítulo 8) |
| `$E9` | `KILL` | arquivo da expansão; sem ela, `?FI ERRO` |
| `$EA` | `RENAME` | idem |
| `$EB` | `COPY` | idem |
| `$EC` | `MOVE` | idem |
| `$ED` | `INPUT$` | `INPUT$(X,Y,M,N)`, bloco da VRAM (Capítulo 13) |
| `$EE` | `PUT$` | `PUT$(W$,X,Y,M,N)`, bloco da VRAM (Capítulo 13) |
| `$EF` | `FORMAT` | formatação da expansão; sem ela, `?FI ERRO` |

Como as 16 são palavras reservadas, nenhuma serve como nome de
variável nem no início de um nome — `CIRCLE=5` e `BEEP=5` dão
erro, `INKEY$` não serve como variável de string, e programa
antigo com variável chamada `CIRCLE` ou `BEEP` precisa renomear
a variável. Repare também que
`CLEAR25` tokeniza `CLEAR2` seguido de `5` (o `CLEAR2` com
espaço de strings 5), enquanto `CLEAR 25`, com espaço, é o
`CLEAR` original com 25.

Sem palavra nova, só uso novo: `COLUMN 32`/`COLUMN 80` (o
`COLUMN` já era token original; os parâmetros e os modos são
novos) e os sufixos de tipo `%` e `!` dos inteiros exatos.
`TRON`/`TROF` são o token `TRO` seguido de `N`/`F`. O token
`DEBUG` é o monitor integral da ROM. Não existem nesta ROM:
`ELSE`, `SCRN`, `SQRT` (é `SQR`), `?` para `PRINT`, nem `EXISTS`.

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
- Fita com recursos novos (`GR6`, `CIRCLE`, `BEEP`, `NOBEEP`,
  `TSAVE`, `INKEY$`, `INPUT$`/`PUT$`, `AB%`/`AB!` etc.) só roda nas
  ROMs da família, que têm as mesmas instruções BASIC (mesmos
  tokens, sintaxe e semântica, com limitações só de hardware): os 96
  tokens originais estão inalterados e os 16 novos (`$E0`–`$EF`)
  não existem na ROM original, que lista mas dá erro ao executar.
  Programa que usa `KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`,
  `FRE(1)`–`FRE(5)` especiais, `LIST` string ou `EXIT [N]` depende
  da expansão de armazenamento: nesta ROM essas instruções são
  reconhecidas e falham por limitação de hardware (`?FI ERRO` onde
  aplicável), não como erro de sintaxe.
  Fitas antigas, `LOAD`/`SAVE`/`TLOAD`, Freeway e H.E.R.O.
  continuam compatíveis.
- Variável chamada `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`, `COLOR2`,
  `HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`, `KILL`, `RENAME`, `COPY`,
  `MOVE`, `INPUT$`, `PUT$` ou `FORMAT` não vale mais: as 16
  palavras são reservadas e o programa precisa renomear a
  variável. Fora isso, programa antigo tokeniza idêntico. E
  `CLEAR25` agora é o `CLEAR2` com espaço de strings 5 — quem
  queria o `CLEAR` comum com 25 escreve `CLEAR 25`, com espaço.
- Código de máquina: tabela de saltos `$C000` (33 vetores, mesmos
  endereços nas três ROMs; só o destino do `$C003` difere),
  variáveis de sistema, os 96 tokens originais e os formatos
  preservados, com os 16 tokens novos acrescentados e os 6 vetores
  avulsos de salto (Capítulo 17) — programa que usa os avulsos não
  roda na original, e o despachante de extensão da placa PL48 não
  existe nesta ROM. O residente do `CLEAR2`/`COLUMN`
  reutiliza código morto comprovado: chamar diretamente endereços
  internos de código morto pode quebrar. Todos os comandos BASIC
  estão presentes e o `DEBUG` é integral na ROM.
- Com payloads carregados, `POKE` nos vetores `$0070`–`$00CB`, nas
  bases registradas ou nos próprios payloads pode quebrar inteiros
  ou texto; o checksum só é conferido na ativação.
- Erro de carga de bloco não ativa nada e preserva o programa:
  fita errada/ausente repete a busca com mensagem, checksum
  inválido dá `?FI ERRO`.

### Esta ROM, em resumo

Imagem `MC1000_ROM_A.zip` (CRC32 do zip `ef03bf1c`;
ROM única de 16 KiB, `$C000`–`$FFFF`, chips `mc1000.ic17`
CRC32 `c551f159` e `mc1000.ic12` CRC32 `70f05876`; residente
1.626/1.674 bytes, folga de 48 no residente e 88 no total em fragmentos $FF de 2 B ou mais): banner
`MC-1000A CCE COLOR COMPUTER` e `14618 BYTES`; `FRE(0)` sem
programa vale 14.614 no boot, 12.655 só com inteiros, 12.198 só com
gráficos/texto e 9.983 com os dois (medição na imagem `af0b9abc`;
ressalva nas Notas desta edição). A fita cassete é o único
armazenamento, e os inteiros e a escrita gráfica vêm em payloads
numerados de fita (`INT32` tipo 1 e `TXPRN` tipo 2), carregados uma
vez e empilhados no topo da RAM detectada. Nenhum comando original
foi sacrificado.

## Apêndice D — As 25 correções, uma a uma

Resumo para o programador; o registro técnico completo (endereços
e patches) está nos documentos da ROM. “Antes” é a ROM original.

| # | Correção | Antes → agora |
|---:|---|---|
| 1 | Tecla segurada | congelava o BASIC/LIST → não congela; `INKEY$` novo lê a tecla sem bloquear (base `PEEK(285)`/`PEEK(283)`); ^C quebra sem soltar, ^S pausa nos dois modos, espaço só freia em `SLOW` |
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
| 100 (`$0064`) | RAM detectada no boot: 16, 32 ou 48 (KiB utilizáveis) |
| 217–218 (`$00D9`) | base do payload tipo 2 (`TXBASE`), quando alocado |
| 220 (`$00DC`) | reservado: contador/flags da leitura de teclado rareada (Capítulo 8) |
| 239 (`$00EF`) | flag dos inteiros ativos |
| 240–241 (`$00F0`) | base do payload tipo 1 (`INTBASE`), quando alocado |
| 256 (`$0100`) | flag dos payloads: campo de 2 bits por área alocada (Capítulo 14) |
| 244 (`$00F4`) | flag do bip de tecla: 1 = ligado (`BEEP`), 0 = desligado (`NOBEEP`) |
| 245 (`$00F5`) | sombra do byte de modo de vídeo enviado à porta `$80` |
| 262 (`$0106`) | flag de modo: 255 = BASIC, 0 = jogo, 1 = carregando. Não use `POKE` como atalho (Capítulo 15) |
| 283 (`$011B`) | `KEY0`: código da última tecla detectada (base do `INKEY$`, Capítulo 8) |
| 284 (`$011C`) | cópia de `KEY0` consumida pela varredura |
| 285 (`$011D`) | em BASIC: ≠ 0 se há tecla pressionada na última checagem (base do `INKEY$`); em jogo: `KEY2` |
| 286 (`$011E`) | em BASIC: código da tecla já tratado; em jogo: `KEY3` |
| 288 (`$0120`) | hook `JOB` (chamado na varredura). Não instale a rotina antiga do Ensjo nesta ROM |
| 304 (`$0130`) | hook do cursor: `POKE 304,201` cursor estável, `POKE 304,195` piscante |
| 349 (`$015D`) | coluna atual do cursor |
| 864 (`$0360`) | flag `FAST` (0) / `SLOW` (1) |
| 910 (`$038E`) | coluna interna do `PRINT` (ver resíduo no Capítulo 7) |

Os payloads moram empilhados no topo da RAM detectada, com o himem
logo abaixo deles; com inteiros ativos, vetores em `$0070`–`$00CB`.
`FRE(0)` sem programa em 16 KiB: 14.614 no boot, 12.655 só com
inteiros, 12.198 só com gráficos/texto, 9.983 com os dois. O banner
é `MC-1000A ` seguido de `CCE COLOR COMPUTER`; `PEEK(54601)` devolve
a letra da variante (`A`) e o byte seguinte, o caractere de versão
(espaço nesta versão).

---

*Fim do Manual do BASIC da ROM A (ROM de 16 KiB; inteiros e escrita
gráfica em payloads numerados de fita). Estrutura e cobertura a partir do Manual de
Instruções e BASIC da CCE (1985), transcrição em
<https://sites.google.com/site/ccemc1000/manual-do-basic>;
comportamento, correções e recursos novos conferidos na ROM e nos
documentos da ROM MC-1000A.*
