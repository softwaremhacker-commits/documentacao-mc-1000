# Manual dos payloads da ROM A do MC-1000

## Payloads numerados de fita: inteiros (tipo 1) e gráficos/texto (tipo 2)

Preparado por Marcelo Coelho Silva.

A ROM A é uma ROM única de 16 KiB (`$C000`–`$FFFF`) sem nenhum
comando original sacrificado. Dois conjuntos de recursos novos não
moram na ROM: vêm em **payloads numerados** carregados de fita na
primeira ativação e empilhados no topo da RAM detectada (16, 32 ou
48 KiB utilizáveis; a sonda de boot devolve no máximo 48 em
`PEEK(100)`).

| Tipo | Recurso | Bloco de fita | Ativador(es) | Tamanho | CRC32 |
|---:|---|---|---|---:|---|
| 1 | inteiros exatos `AB%`/`AB!` | `INT32` | `CLEAR2` | 2.215 B | `0eef723a` |
| 2 | gráficos/texto: `COLUMN 32`/`80`, `PRINT`/`HOME` em gráfico, `INPUT$`/`PUT$` | `TXPRN` | `COLUMN` ou `GR6` | 2.672 B | `50c76f49` |
| 3 | extensão de armazenamento (SD/pendrive) | — | — | — | sem a expansão, as instruções dão `?FI ERRO` |

Imagem da ROM a que este manual se refere: `MC1000_ROM_A.zip`,
CRC32 `ef03bf1c` (`mc1000.ic17` `c551f159`, `mc1000.ic12`
`70f05876`). ROM e fitas de payload andam juntas: payload de desenho
anterior (endereço fixo, mágico antigo) é recusado com `?FI ERRO`,
sem ativar nada. O uso dos comandos está no
`manual-basic-rom-a.md`; a arquitetura, no
`manual-referencia-rom-a.md`.

## Como ativar

1. Monte a fita do bloco no cassete (sem apertar o play ainda).
2. Dê o ativador: `CLEAR2` para os inteiros; `COLUMN 80` (mono),
   `GR`/`GR6` + `COLUMN 32` (colorido) ou o primeiro `GR6` para
   gráficos/texto.
3. Quando aparecer `REBOBINE A FITA E / REAPERTE O BOTAO PLAY`,
   aperte o play. No fim da carga, o prompt `OK` volta já com o
   recurso ativo — ou, dentro de um programa, a execução continua na
   instrução seguinte ao ativador.

Na primeira carga de cada payload há um `CLEAR` com teto de memória
antes de carregar: **variáveis são limpas, o programa fica**. Depois
disso, repetir o ativador com o payload íntegro em RAM **não pede
fita de novo**: `CLEAR2` só faz a limpeza normal do `CLEAR`, e
alternar entre mono e colorido é imediato, sem limpar variáveis.
Payload corrompido em memória (por `POKE`, `LOAD` de programa grande
ou jogo via `TLOAD`) é detectado na conferência do ativador e
recarregado da fita na mesma base.

Teste rápido dos inteiros:

```basic
CLEAR2
AB!=2000000000:PRINT AB!+1
 2000000001
```

Teste rápido do texto:

```basic
10 COLUMN 80
20 PRINT "MONO 64x32"
30 COLUMN 32
40 COLOR=3:PRINT "COLORIDO 32x32"
50 COLUMN 80
60 PRINT "MONO DE NOVO, SEM FITA"
70 TEXT
```

## Empilhamento e memória

Os payloads são independentes de posição e empilham em qualquer
ordem: o primeiro encosta no topo da RAM detectada, o segundo
encosta abaixo dele, e cada um reduz o himem só pelo próprio
tamanho. Ativar um não desativa nem desloca o outro, e nenhum força
a redução do outro se ele não tiver sido carregado. Em 48 KiB os
dois ficam acima de `$A000`, sem cruzar a janela de vídeo
`$8000`–`$9FFF`.

RAM livre sem programa em 16 KiB (`FRE(0)`):

| Situação | `FRE(0)` |
|---|---:|
| Ao iniciar | 14.614 |
| Só inteiros (tipo 1) | 12.655 |
| Só gráficos/texto (tipo 2) | 12.198 |
| Os dois, em qualquer ordem | 9.983 |

Esta medição é da imagem `af0b9abc`, com os mesmos tamanhos de
payload (2.215 e 2.672 bytes); a imagem vigente `ef03bf1c` difere no
código residente, e a medição deve ser reconfirmada nela antes de
qualquer publicação. Em 32 e 48 KiB vale o mesmo empilhamento a
partir do topo detectado.

Se o programa já ocupa o espaço onde o payload entraria, o ativador
dá `?FM ERRO` **antes** de destruir qualquer coisa: programa e
variáveis ficam como estavam. Com payload ativo, o `CLEAR` comum
também respeita o teto dos payloads alocados, para não desprotegê-los
sem querer; antes de qualquer ativação, o `CLEAR` se comporta
exatamente como o original.

### A flag `PEEK(256)`

O byte em 256 guarda um campo de 2 bits por área alocada,
identificando o tipo de cada uma, da primeira área (bits 0–1) em
diante: `00` não usada, `01` tipo 1, `10` tipo 2, `11` tipo 3.

| Situação | `PEEK(256)` |
|---|---:|
| Boot, nenhum payload | 0 |
| Só inteiros | 1 |
| Só gráficos/texto | 2 |
| Gráficos/texto depois de inteiros | 6 |
| Inteiros depois de gráficos/texto | 9 |

As bases registradas são `TXBASE` em 217–218 (tipo 2) e `INTBASE`
em 240–241 (tipo 1), e a flag dos inteiros ativos fica em 239.
`POKE` nesses endereços, nos vetores `$0070`–`$00CB` ou nos próprios
payloads pode quebrar os recursos — a conferência de mágico, tipo,
tamanho e checksum só acontece no ativador.

## Tipo 1 — inteiros exatos (`CLEAR2`)

`CLEAR2 [strings[,himem]]` tem os argumentos do `CLEAR`: sem
argumentos, o espaço de strings atual é preservado (padrão de boot:
512); o himem pedido é limitado ao teto dos payloads alocados, e
himem menor é respeitado. Como o `CLEAR`, limpa variáveis, strings,
`DATA` e `CONT` e descarta quadros de `FOR`/`GOSUB` abertos — dentro
de programa, ponha-o no começo:

```basic
10 CLEAR2
20 FOR I%=1 TO 3:PRINT I%;:NEXT
30 AB!=2000000000:PRINT AB!+1
RUN
 1  2  3  2000000001
```

- `CLEAR2` é token próprio (`$E6`): `CLEAR25` é o `CLEAR2` com
  espaço de strings 5; `CLEAR 25` e `CLEAR 2`, com espaço, são o
  `CLEAR` comum.
- Antes de ativar, `AB%`/`AB!` dão `?SN ERRO`, como na ROM original.
- `AB%`: −32768 a 32767. `AB!`: −2147483648 a 2147483647. Coexistem
  com `AB` (float) e `AB$` (string); não atribuída vale 0.
- Atribuição trunca a fração em direção a zero (`AB%=3.9` → 3); fora
  da faixa dá `?SE ERRO` e nada é gravado; tipo errado dá `?TI ERRO`.
- Literal, `INPUT`/`READ`, `PRINT`, `STR$`/`VAL` são exatos:
  `PRINT 2000000000+1` com inteiros não perde o 1.
- `+`, `-` e comparações entre inteiros são exatos em 32 bits
  (estouro dá `?SE ERRO`, inclusive negar −2147483648); `*`, `/`,
  `^`, `AND`/`OR`/`NOT` e funções promovem para float como no BASIC
  comum.
- Funcionam em `FOR`/`NEXT`, `DIM`/arrays, `IF`, `DEF FN` (o
  parâmetro continua float) e como argumentos de `CIRCLE`/`PLOT`
  etc. Raio gigante em `CIRCLE` dá `?FC ERRO`.

## Tipo 2 — gráficos/texto (`COLUMN` e `GR6`)

### Modos de texto

- **`COLUMN 80`** — texto **mono 64×32** sobre o `HGR` (célula 4×6,
  maiúsculas e minúsculas), `PRINT`/`INPUT`/`LIST`/edição na grade,
  cursor piscante, rolagem.
- **`GR` ou `GR6`, depois `COLUMN 32`** — texto **colorido 32
  colunas** sobre a tela colorida: **32×10 em `GR`**, **32×32 em
  `GR6`**, frente no índice `COLOR` corrente, fundo no índice 0,
  `INVERSE` troca frente e fundo. Se `COLOR` estiver em 0 ao ativar,
  ele vira 1; `COLOR=0` depois continua permitido. Em `GR`, as 4
  linhas de pixels inferiores ficam como fundo e a rolagem não as
  toca.
- **`COLUMN 32` dentro do mono 64×32** — transição direta para o
  colorido em `GR6`, num comando só, sem fita e sem limpar
  variáveis. Do colorido para o mono, `COLUMN 80` direto. Para sair
  de qualquer modo para o texto normal, `TEXT`. `COLUMN 32` já no
  colorido e `COLUMN 80` já no mono não fazem nada (não limpam a
  tela). `COLUMN` com outro valor dá `?PI ERRO`.
- **`WIDTH n`** é só a largura da linha de saída, em qualquer modo:
  nunca carrega fita nem ativa modo; valida 1 até a largura da grade
  vigente (32 no texto/colorido, 64 no mono), fora disso `?PI ERRO`.
- Com o cartão de 80 colunas presente, o modo 80 original mantém
  prioridade.

### Matriz de transições

Estado nas linhas, comando nas colunas. "Carrega" só na primeiríssima
ativação do payload (depois é sem fita e sem `CLEAR`).

| Estado | `TEXT` | `GR`/`GR6`/`HGR`/`HGR2` | `COLUMN 32` | `COLUMN 80` | `WIDTH n` |
|---|---|---|---|---|---|
| TEXT | TEXT | entra no gráfico (`GR6` carrega, se preciso) | TEXT (home) | **mono** (carrega) | largura 1–32 |
| GR | TEXT | troca de gráfico | **colorido 32×10** (carrega) | **mono** (carrega) | largura 1–32 |
| GR6 | TEXT | troca de gráfico | **colorido 32×32** | **mono** | largura 1–32 |
| HGR | TEXT | troca de gráfico | texto* | **mono** (carrega) | largura 1–32 |
| HGR2 | TEXT | troca de gráfico | texto* | **mono** (carrega) | largura 1–32 |
| mono 64×32 | sai p/ TEXT | `?TI ERRO` | **colorido GR6 direto**, sem fita | nada | largura 1–64 |
| colorido GR | sai p/ TEXT | `?TI ERRO` | nada | **mono**, sem fita | largura 1–32 |
| colorido GR6 | sai p/ TEXT | `?TI ERRO` | nada | **mono**, sem fita | largura 1–32 |

\* Como na ROM original: a tela volta ao texto, mas o modo gráfico
interno segue registrado; só a saída pelo modo ativo (`TEXT`) o
zera.

Nos modos ativos: `PLOT` e `CIRCLE` desenham sobre o texto
normalmente; `HOME` limpa a grade com o fundo vigente; `VTAB(n)`
aceita 0–31 (mono e `GR6`) e 0–9 (`GR`), fora disso `?PI ERRO`;
`INVERSE`/`NORMAL` valem nos dois modos. No colorido,
`COLOR=n`/`COLOR2=n` mudam a cor dos próximos caracteres e a paleta
de tudo que já está desenhado (na VRAM só moram índices 0–3).
Paleta 1: verde, amarelo, azul, vermelho (fundo índice 0 = verde).
Paleta 2: buff, ciano, magenta, laranja (fundo = buff).

### `PRINT` e `HOME` em modo gráfico

Com o payload tipo 2 já carregado uma vez, `PRINT` em
`GR`/`GR6`/`HGR`/`HGR2` escreve texto legível numa grade sobre a
tela gráfica — 32×10 no `GR`, 32×32 no `GR6`, 64×32 no
`HGR`/`HGR2` — com o mesmo cursor, quebra, rolagem, `TAB`/`SPC`/
`VTAB`, zonas, `INVERSE`/`NORMAL` e cores do modo de texto, sem
apagar o desenho fora da grade e sem travar os comandos gráficos
(`PLOT`/`CIRCLE` seguem desenhando sobre o texto; um novo comando
gráfico desativa a grade e a próxima saída a reativa no modo novo).
`INPUT`, mensagens de erro e `LIST` também saem legíveis na grade.
O `HOME` gráfico limpa a tela e volta o cursor ao canto **sem sair
do modo gráfico**, com ou sem payload. Sem o payload carregado,
`PRINT` em gráfico mantém o comportamento original de escrever os
bytes crus na VRAM gráfica (útil como cópia rápida de bytes para a
VRAM, com `;` no fim).

### `PRINT` e `INPUT` nas grades

Funcionam nos dois modos: `PRINT` de strings, números, `;`, `,`
(zonas de 15), `TAB`, `SPC`, `VTAB`, quebra automática na largura da
grade, rolagem, `INVERSE`/`NORMAL`, `LIST`, mensagens de erro e o
prompt `OK`. `INPUT` numérico e string, com ou sem prompt, eco na
grade, cursor piscante, apagar com BS/DEL, `CTRL-C` cancela
(`PAUSA EM linha`). A edição da linha de comando também é na grade.
`INPUT` direto (fora de programa) continua dando `?DI ERRO`.

Controles dentro do `PRINT` têm a semântica do `PUTCHAR` original,
adaptada à grade: BEL (7) bipa, BS (8) volta sem apagar, LF (10)
desce, VT (11) sobe, FF (12) avança uma célula, CR (13) início da
linha, 14 liga o `INVERSE` do sistema, 15 volta ao `NORMAL`, 26
limpa a tela, 30 canto, DEL (127) apaga à esquerda e volta. Os
demais controles são ignorados. Sobrescrever uma célula apaga o
desenho anterior sem tocar nos vizinhos. Sem acentos: os glifos são
os 95 caracteres ASCII 32–126, numa única tabela 4×6 par/ímpar
(288 bytes) expandida para 1 bit (mono) ou 2 bits (colorido) ao
desenhar.

A única sequência ESC reconhecida é **`ESC = linha coluna`**
(posicionar cursor), igual nos dois modos:

```basic
PRINT CHR$(27);"=";CHR$(5);CHR$(10);"X"
```

Parâmetros são **bytes crus** após o `=`: linha válida conforme o
modo (0–31 mono/`GR6`, 0–9 `GR`); coluna mono 0–63 crua; coluna
colorida 0–31 crua ou **32+coluna** (32–63), como no `PRINT`
original de 32 colunas. Linha e coluna zero = canto. Fora da faixa,
a sequência inteira é ignorada (cursor não se move, nada imprime).
`ESC` seguido de qualquer coisa que não seja `=` cancela a sequência
e o caractere seguinte é processado normalmente. Sequência
incompleta persiste para a chamada seguinte, como no original. Nem o
`ESC` nem os parâmetros imprimem glifo.

### `INPUT$` e `PUT$`: bloco da VRAM

Com o payload tipo 2 ativado:

```basic
A$=INPUT$(X,Y,M,N)   ' le o retangulo de bytes (X,Y)-(M,N)
PUT$(W$,X,Y,M,N)     ' grava a string W$ no retangulo
```

`X`/`M` são colunas de byte da VRAM (0–31), `Y`/`N` linhas de byte
(0–191), retângulo inclusivo nos dois cantos, ordem linha a linha.
`INPUT$` devolve os bytes crus como string, inclusive byte zero;
área maior que 255 bytes dá `?FC ERRO`; coordenada fora da faixa ou
retângulo invertido dá `?PI ERRO`. `PUT$` aceita expressão string
completa: curta grava só o que tem, longa trunca no retângulo, vazia
não grava nem erra; área maior que 255 bytes dá `?FC ERRO` antes de
qualquer escrita. Antes de ativar o payload, os dois dão `?FC ERRO`
(`GR`/`HGR`/`HGR2` não ativam); como comando solto, `INPUT$(...)` dá
`?SN ERRO`. Tokens `$ED`/`$EE`.

### `USR` livre para o usuário

Não há `USR` de impressão: escreve-se nas grades com `PRINT` (e
`INPUT`, `LIST`, edição). O payload não instala gancho no primário
do interpretador nem escreve no vetor `USR` (`$0303`), então a rotina
do usuário apontada por esse vetor funciona normalmente antes de
carregar o payload, dentro do mono, dentro do colorido, depois do
`TEXT` e com os inteiros ativos — ativar, alternar ou sair dos modos
não altera o vetor. Sem rotina instalada, `USR("texto")` segue o
comportamento original e dá `?PI ERRO`. Ativar um payload não
substitui o outro: depois de um `CLEAR2` com modo de texto ativo, o
primário dos inteiros e o vetor `USR` do usuário permanecem, e
`AB%`/`AB!` seguem vivos ao alternar de modo.

## Erros e fita

- **Fita errada ou ausente:** o núcleo de cassete mostra a mensagem
  de rebobinar e **repete a busca** — rebobine, monte a fita certa e
  aperte o play. Não há BREAK durante a carga (como no `LOAD`
  original); para abortar, reset.
- **Bloco com nome errado** na fita: é pulado e a busca continua no
  bloco seguinte.
- **Erro de paridade:** mensagem e nova tentativa automática.
- **`?FI ERRO`:** o bloco carregou, mas o conteúdo não confere
  (mágico, tipo, tamanho ou checksum — inclusive payload de desenho
  anterior ou os blocos `INT32`/`TXPRN` trocados). Nada é ativado, o
  programa é preservado e as variáveis já foram limpas pelo `CLEAR`
  da tentativa; corrija a fita e dê o ativador de novo.
- **`?FM ERRO`:** o programa ocupa o espaço onde o payload entraria;
  nada é destruído.
- **`?FC ERRO`:** `INPUT$`/`PUT$` antes de ativar o payload tipo 2,
  ou área acima de 255 bytes.

Use só as fitas de payload que acompanham a imagem da ROM: um bloco
com o nome esperado e comprimento gigante poderia escrever acima da
área do payload antes de a conferência rejeitar. O programa abaixo
do teto dos payloads fica seguro.

## Warm reset e reset frio

- **Warm (`EXIT`/SHIFT+RESET):** programa, bases, flags e payloads
  são preservados e o himem já volta limitado ao teto dos payloads —
  inteiros continuam ativos e o modo de texto reativa, tudo sem
  fita. O modo de texto em si desliga (volta ao texto normal).
- **`NEW`:** apaga programa e variáveis sem desativar payload
  nenhum.
- **Reset frio / desligar:** os payloads desativam (`AB%` volta a
  `?SN ERRO`, `INPUT$`/`PUT$` voltam a `?FC ERRO`) e o programa é
  apagado, como no boot normal. Dê o ativador de novo; na prática a
  pilha no topo da RAM corrompe o payload antigo, então ele recarrega
  da fita.

## Contrato do bloco (resumo para linguagem de máquina)

Cada payload é um bloco independente de posição, com cabeçalho de
22 bytes (mágico `MP`, versão 2, tipo 1 = `INT32` / 2 = `TXPRN`,
tamanho total, checksum soma16 das palavras little-endian da região
sob checksum igual a zero, bytes sob checksum, número de entradas,
flags, offset/tamanho do estado mutável no fim, fora do checksum, e
offsets de ativação e dos ajudantes de chamada/salto relativos à
base), seguido dos offsets de entrada relativos à base. O residente
confere o primeiro byte do mágico e o tipo esperado; a validação do
próprio payload confere versão, tipo, tamanho contra o esperado e
checksum antes de comprometer base, flag e teto de memória. Chamadas
à ROM e endereços de sistema fixos seguem absolutos; saltos internos
são relativos ou passam pelos trampolins fixos em `$00E9`/`$00EC`.
O detalhe de entradas, vetores e registradores está no
`manual-referencia-rom-a.md`, capítulo 10.
