# MC-1000A COLUNA-SEM-USR — mono 64×32 e colorido 32 colunas, uma fita só

Nova ROM do MC-1000A: tudo que a ROM COLUNA-DIRETA já tinha — transição direta mono → colorido num comando só — sem o `USR` de impressão de texto, que não é necessário: escreve-se com `PRINT`/`INPUT`, e o `USR` fica livre para a rotina do usuário (25 correções,
`GR6`/`COLOR2`/`HGR2`/`CIRCLE`, inteiros `AB%`/`AB!` pelo `CLEAR2`,
banner `MC-1000A CCE COLOR COMPUTER`) com os dois modos de texto
**unificados num payload só**, como pedido:

- **`COLUMN 80`** — texto **mono 64×32** em `HGR` (célula 4×6),
  `PRINT`/`INPUT`/`LIST`/edição na grade, cursor piscante, rolagem.
- **`GR` ou `GR6`, depois `COLUMN 32`** — texto **colorido 32
  colunas** sobre a tela colorida: **32×10 em `GR`**, **32×32 em
  `GR6`**, frente = índice `COLOR` corrente, fundo = índice 0,
  `INVERSE` troca frente/fundo.
- **`COLUMN 32` dentro do mono 64×32** — transição **direta** para
  o colorido em `GR6` (32×32), num comando só, sem fita e sem limpar
  variáveis. Para sair do mono para o texto normal, agora é `TEXT`.
- **`WIDTH n` voltou a ser só largura de saída**, em qualquer modo:
  nunca carrega fita nem ativa modo. `WIDTH 32` no mono ou no
  colorido só muda a quebra do `PRINT` (validação 1..DLNG: 32 no
  texto/colorido, 64 no mono; fora disso, `?PI`).
- **Carga única**: a primeira ativação — por `COLUMN 80` ou por
  `GR`/`GR6` + `COLUMN 32` — carrega da fita o bloco único **`TXPRN`**
  (~17 s). Depois, **alternar entre mono e colorido nunca pede fita
  de novo**, nem limpa variáveis. É uma única tabela de glifos 4×6
  par/ímpar (288 B) e um único núcleo de `PRINT` parametrizado pela
  grade; o mesmo nibble do glifo é expandido para 1 bit (mono) ou
  2 bits (colorido) ao desenhar.
- **`USR` livre**: o payload não instala gancho de impressão nem toca
  no vetor `USR` (`$0303`) ou no primário do interpretador. A rotina
  do usuário via `USR(x)` funciona antes, durante e depois dos modos
  de texto, e os inteiros do `CLEAR2` não são substituídos ao ativar
  o texto. Sem rotina instalada, `USR("texto")` dá `?PI`, como no
  original — não imprime.

Nenhum comando BASIC foi sacrificado. O residente da ROM é de
**775 bytes de 820 fragmentados (folga 45)** — o mesmo tamanho da
COLUNA-DIRETA; o que encolheu foi o payload de fita, de 1.862 para
1.430 bytes (economia de 432), e a RAM livre do BASIC subiu.

## Como usar

1. Faça backup do seu `mc1000.zip` atual. Renomeie
   `mc1000a-coluna-sem-usr.zip` para `mc1000.zip` na pasta de ROMs do
   MAME4droid (dentro vão `mc1000.ic12` e `mc1000.ic17`, minúsculas).
2. Inicie o MC-1000: banner `MC-1000A CCE COLOR COMPUTER`, `14618
   BYTES`, `OK`.
3. Monte `texto-sem-usr-bloco.wav` no cassete (não aperte play ainda).
4. Primeira ativação, um dos dois caminhos:
   - mono: digite `COLUMN 80` e Enter; ou
   - colorido: digite `GR6` (ou `GR`) e Enter, depois `COLUMN 32`.
   Quando aparecer o pedido de rebobinar, aperte play. Em ~17 s o
   modo ativa e o `OK` volta já na grade nova. Blocos de outro nome
   na fita (inclusive os antigos `TXUNI`/`TX64B`/`TX32C`/`INT32`) são
   pulados — a fita antiga do `TXUNI` não serve nesta ROM.
5. Daí em diante alterne à vontade, sem fita:
   - colorido → mono: `COLUMN 80` direto;
   - mono → colorido: `COLUMN 32` direto (entra em `GR6` sozinho);
   - sair de qualquer modo para o texto normal: `TEXT`.
   `COLUMN 32` já no colorido e `COLUMN 80` já no mono não fazem nada
   (não limpam a tela). Na primeira carga há um `CLEAR` com teto de
   memória antes de carregar — variáveis são limpas, o programa fica.
   Nas ativações e trocas seguintes, variáveis são preservadas.
   Sem fita ou com fita errada: pede `REBOBINE A FITA E REAPERTE O
   BOTAO PLAY` e repete a busca, igual ao `CLEAR2`. Checksum inválido:
   `?FI ERRO`, modo não ativado, programa preservado.

```basic
10 COLUMN 80
20 PRINT "MONO 64x32 - uma fita so (TXPRN)"
30 INPUT "NUMERO";N
40 PRINT "DOBRO=";N*2
50 COLUMN 32
60 COLOR=3:PRINT "COLORIDO 32x32, SEM RECARREGAR"
70 COLOR=1:PRINT "AMARELO SOBRE VERDE, N=";N
80 COLOR2=2:PRINT "PALETA 2: MAGENTA SOBRE BUFF"
90 COLOR=3:INVERSE:PRINT " INVERTIDO ":NORMAL
100 COLUMN 80
110 PRINT "MONO DE NOVO, N=";N;" - NENHUMA FITA"
120 INPUT "ENTER PARA VOLTAR";A$
130 TEXT
```

## Matriz de transições

Estado nas linhas, comando nas colunas. "Carrega" só na primeiríssima
ativação (depois é sem fita e sem `CLEAR`).

| Estado | `TEXT` | `GR`/`GR6`/`HGR`/`HGR2` | `COLUMN 32` | `COLUMN 80` | `WIDTH n` |
|---|---|---|---|---|---|
| TEXT | TEXT | entra no gráfico | TEXT (home) | **mono** (carrega) | largura 1–32 |
| GR | TEXT | troca de gráfico | **colorido 32×10** (carrega) | **mono** (carrega) | largura 1–32 |
| GR6 | TEXT | troca de gráfico | **colorido 32×32** (carrega) | **mono** (carrega) | largura 1–32 |
| HGR | TEXT | troca de gráfico | texto* | **mono** (carrega) | largura 1–32 |
| HGR2 | TEXT | troca de gráfico | texto* | **mono** (carrega) | largura 1–32 |
| mono 64×32 | sai p/ TEXT | `?TI` | **colorido GR6 direto**, sem fita | nada | largura 1–64 |
| colorido GR | sai p/ TEXT | `?TI` | nada | **mono**, sem fita | largura 1–32 |
| colorido GR6 | sai p/ TEXT | `?TI` | nada | **mono**, sem fita | largura 1–32 |

\* Como na ROM original: a tela volta ao texto (`HOME_INIT`), mas o
`GFX_MODE` interno segue 2; só a saída pelo modo ativo (`TEXT`)
zera o `GFX_MODE`. `COLUMN` com outro
valor (`COLUMN 81`) dá `?PI`, como sempre.

Nos modos ativos: `PLOT` e `CIRCLE` **desenham sobre o texto**
normalmente; `HOME` limpa a grade com o fundo vigente; `VTAB(n)`
aceita 0–31 (mono e `GR6`) e 0–9 (`GR`), fora disso `?PI`;
`INVERSE`/`NORMAL` valem nos dois modos (fonte única `$0352`).
No colorido, `COLOR=n`/`COLOR2=n` mudam a cor dos próximos
caracteres e a paleta de tudo que já está desenhado (na VRAM só
moram índices 0–3). Paleta 1: verde, amarelo, azul, vermelho (fundo
índice 0 = verde). Paleta 2: buff, ciano, magenta, laranja (fundo =
buff). Se `COLOR` estiver em 0 ao ativar o colorido, ele vira 1
(senão o texto nasceria invisível); `COLOR=0` depois continua
permitido. Em `GR` são 10 linhas de texto (as 4 linhas de pixels
inferiores ficam como fundo e a rolagem não as toca).

## PRINT e INPUT nas grades

O gancho é no `PUTCHAR` da ROM: todo o resto é o BASIC original.
Funcionam nos dois modos: `PRINT` de strings, números, `;`, `,`
(zonas de 15), `TAB`, `SPC`, `VTAB`, quebra automática na largura da
grade, rolagem, `INVERSE`/`NORMAL`, `LIST`, mensagens de erro e o
prompt `OK`. `INPUT` numérico e string, com ou sem prompt, eco na
grade, cursor piscante, apagar com BS/DEL, `CTRL-C` cancela
(`PAUSA EM linha`). A edição da linha de comando também é na grade.
`INPUT` direto (fora de programa) continua dando `?DI`.

Controles dentro do `PRINT` têm a semântica do `PUTCHAR` original,
adaptada à grade: BEL (7) bipa, BS (8) volta sem apagar, LF (10)
desce, VT (11) sobe, FF (12) avança uma célula, CR (13) início da
linha, 14 liga o `INVERSE` do sistema, 15 volta ao `NORMAL`, 26
limpa a tela, 30 canto, DEL (127) apaga à esquerda e volta. Os
demais controles são ignorados. Sobrescrever uma célula apaga o
desenho anterior sem tocar nos vizinhos (mono: nibble isolado por
XOR; colorido: byte inteiro reescrito).

### ESC igual ao PRINT

A única sequência ESC que o `PRINT`/`PUTCHAR` da ROM reconhece é
**`ESC = linha coluna`** (posicionar cursor), igual nos dois modos:

```basic
PRINT CHR$(27);"=";CHR$(5);CHR$(10);"X"
```

- Parâmetros são **bytes crus** após o `=`: linha válida conforme o
  modo (0–31 mono/`GR6`, 0–9 `GR`); coluna mono 0–63 crua; coluna
  colorida 0–31 crua ou **32+coluna** (32–63), como no `PRINT`
  original de 32 colunas.
  Linha e coluna zero = canto. Fora da faixa, a sequência inteira é
  ignorada (cursor não se move, nada imprime).
- `ESC` seguido de qualquer coisa que não seja `=` cancela a sequência
  e o caractere seguinte é processado normalmente. Sequência
  incompleta persiste para a chamada seguinte, como no original.
  Nem o `ESC` nem os parâmetros imprimem glifo.

## USR livre para o usuário

Não há `USR` de impressão nesta ROM: para escrever nas grades usa-se
`PRINT` (e `INPUT`, `LIST`, edição), como acima. O payload não
instala gancho no primário do interpretador nem escreve no vetor
`USR` (`$0303`), então a rotina do usuário apontada por esse vetor
funciona normalmente antes de carregar o texto, dentro do mono,
dentro do colorido, depois do `TEXT` e com os inteiros do `CLEAR2`
ativos — ativar, alternar ou sair dos modos de texto não altera os
três bytes do vetor nem o destino do primário. Sem rotina instalada,
`USR("texto")` segue o comportamento original e dá `?PI ERRO`.

Manual, sem os gatilhos (payload já na RAM em `$326A`, himem
protegido com `CLEAR 512,12905`): `CALL 12906` instala o cursor/
`JOBM` (sem tocar em `USR`/primário); `CALL 12912` ativa o mono;
`POKE 215,2:CALL 12912` ativa o colorido (entre em `GR`/`GR6`
antes); `CALL 12909` desativa.

## Memória e conta de bytes

O payload único tem **1.430 bytes** em `$326A–$37FF` (magic `IA` em
`$37F2`, checksum soma16 do prefixo = 0, 710 palavras validadas,
estado mutável de 10 B fora do checksum): **432 bytes a menos** que
os 1.862 do `TXUNI` com `USR` de impressão. Sem o gancho
`USR("string")`/variável/concatenação, os comandos `USR(0)`–`USR(3)`,
a busca de `TX$`, a escrita por descritor e o núcleo de terminal que
só servia a essa escrita, o payload subiu na memória e o himem nos
modos de texto fica em **`$3269`**. RAM livre para o BASIC nos
16 KiB, sem programa (`FRE(0)`):

| Situação | `FRE(0)` |
|---|---:|
| Ao iniciar | 14.614 |
| Após carregar o `CLEAR2` | 12.822 |
| Após carregar o `COLUMN 80` (ou o colorido) | 11.392 |
| Após carregar os dois | 11.392 |

O bloco de texto manda no limite, porque mora abaixo do bloco dos
inteiros; carregar o `CLEAR2` depois dele não tira mais nada. O
payload de inteiros do `CLEAR2` (`$3800`, 1.908 B) coexiste sem
recarga ao alternar; `CLEAR` comum respeita o teto vigente. Warm
reset desliga o modo (volta ao texto, himem no teto) e a reativação
— para qualquer dos modos — é sem fita.

Na **MC-1000B com a expansão PL48** (48 KiB), os dois blocos moram no
topo da RAM: inteiros em `$B88C–$BFFF` (himem `$B88B`) e texto em
`$B2F6–$B88B` (himem `$B2F5`), carregados das fitas
`inteiros-pl48.wav` e `texto-pl48-bloco.wav` (as fitas dos 16 KiB
são puladas pelo carregador). RAM livre sem programa: 47.382 ao
iniciar, 45.730 após o `CLEAR2`, 44.300 após o `COLUMN 80` e 44.300
com os dois. Sem a expansão, os gatilhos na ROM B dão `?FI ERRO`
imediato, sem pedir fita.

| Peça | Bytes |
|---|---:|
| ROM: residente total (CLEAR2 + COLUMN 80/32 + transição direta) | 775 de 820 fragmentados (folga 45) |
| Payload TXPRN na RAM (`$326A–$37FF`) | 1.430 |
| — payload anterior TXUNI com USR de impressão | 1.862 (economia de 432) |
| — fonte única 4×6 par/ímpar (95 glifos) | 288 |
| Payload inteiros na RAM (`$3800–$3F73`) | 1.908 |
| Folga TXPRN até os inteiros | 0 (encosta em `$3800`) |

O loader é o genérico de sempre, agora com uma tabela só: carrega
`INT32` para o `CLEAR2` e `TXPRN` para os dois gatilhos de texto,
parametrizado por bloco em RAM; um flag (`TXFLAG`) diz se o TXPRN já
está na RAM e o `ACTMODE` diz qual modo ativar. A paleta nasce
zerada no boot: `GR`/`GR6` logo após ligar já monta a porta certa,
sem precisar de `COLOR=` antes. Sem acentos: os glifos são os 95
caracteres ASCII 32–126. Após um `CLEAR2` com modo de texto ativo,
o primário dos inteiros e o vetor `USR` do usuário permanecem:
reativar o modo (`COLUMN 80` ou `GR`/`GR6` + `COLUMN 32`, sem fita)
não substitui nenhum dos dois, e `AB%`/`AB!` seguem vivos.

## Arquivos

- `mc1000a-coluna-sem-usr.zip` — ROM nova (`mc1000.ic17` CRC32
  `de604aad`, `mc1000.ic12` CRC32 `e9d8ffaa`). As ROMs anteriores não
  foram apagadas, mas a fita de texto é nova: a antiga `TXUNI` é
  pulada pelo loader.
- `texto-sem-usr-bloco.wav` (rápida, 16,9 s) /
  `texto-sem-usr-bloco-normal.wav` (hardware, 19,3 s) /
  `texto-sem-usr-bloco.cas` — bloco único `TXPRN` para os dois modos.
- `texto-sem-usr-mc1000a.asm` — fonte completo do payload sem USR,
  montável.
- `mc1000a-residente-coluna-sem-usr.asm` — fonte do residente da ROM.
- `texto-sem-usr-preview.png` — telas mono e colorido (paletas 1 e 2).
- `inteiros-mc1000a.wav` — fita do `CLEAR2`, a mesma de antes.

Verificação em emulador Z80 com a ROM real: 122 verificações do
residente (carga única começando pelo mono e pelo colorido, bloco
antigo `TXUNI` pulado, transição direta mono → colorido GR6 com um
`COLUMN 32` só, alternância repetida sem fita, `TEXT` como saída,
matriz de transições, `WIDTH` só largura, `?FI`, payload corrompido
recarregando, warm reset, coexistência com `CLEAR2`, `USR` do
usuário e primário intactos em todas as transições, `FRE(0)` nas
quatro hipóteses), 147 do payload (95 glifos nos dois modos byte a
byte, cores/paletas/`INVERSE`/`CHR$(14)`/`CHR$(15)`/ESC/rolagem em
`GR`/`GR6`/mono, controles `PRINT` 0–31/127, cursor piscante,
`INPUT`/`LIST`/editor, `PLOT`/`CIRCLE` sobre o texto, `USR` livre) e
as suítes do `CLEAR2` (128/128 e 47/47). WAVs decodificados de volta
byte a byte contra os `.cas`.
