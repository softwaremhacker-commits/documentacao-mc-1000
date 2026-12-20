# MC-1000A COLUNA-DIRETA — mono 64×32 e colorido 32 colunas, uma fita só

Nova ROM do MC-1000A: tudo que a ROM TEXTO-UNIFICADO já tinha, mais a transição direta mono → colorido num comando só, (25 correções,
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
  `GR`/`GR6` + `COLUMN 32` — carrega da fita o bloco único **`TXUNI`**
  (~21 s). Depois, **alternar entre mono e colorido nunca pede fita
  de novo**, nem limpa variáveis. É uma única tabela de glifos 4×6
  par/ímpar (288 B) e um único núcleo de terminal/`PRINT`/`USR`
  parametrizado pela grade; o mesmo nibble do glifo é expandido para
  1 bit (mono) ou 2 bits (colorido) ao desenhar.

Nenhum comando BASIC foi sacrificado. O residente da ROM é de
**775 bytes** (de 820 fragmentados, folga 45): a transição direta
custou 7 bytes líquidos sobre os 768 da TEXTO-UNIFICADO.

## Como usar

1. Faça backup do seu `mc1000.zip` atual. Renomeie
   `mc1000a-coluna-direta.zip` para `mc1000.zip` na pasta de ROMs do
   MAME4droid (dentro vão `mc1000.ic12` e `mc1000.ic17`, minúsculas).
2. Inicie o MC-1000: banner `MC-1000A CCE COLOR COMPUTER`, `14618
   BYTES`, `OK`.
3. Monte `texto-unificado-bloco.wav` no cassete (não aperte play ainda).
4. Primeira ativação, um dos dois caminhos:
   - mono: digite `COLUMN 80` e Enter; ou
   - colorido: digite `GR6` (ou `GR`) e Enter, depois `COLUMN 32`.
   Quando aparecer o pedido de rebobinar, aperte play. Em ~21 s o
   modo ativa e o `OK` volta já na grade nova. Blocos de outro nome
   na fita (inclusive os antigos `TX64B`/`TX32C`/`INT32`) são pulados.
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
20 PRINT "MONO 64x32 - uma fita so (TXUNI)"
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
linha, 26 limpa a tela, 30 canto, DEL (127) apaga à esquerda e volta.
Os demais controles são ignorados. Sobrescrever uma célula apaga o
desenho anterior sem tocar nos vizinhos (mono: nibble isolado por
XOR; colorido: byte inteiro reescrito).

### ESC igual ao PRINT

A única sequência ESC que o `PRINT`/`PUTCHAR` da ROM reconhece é
**`ESC = linha coluna`** (posicionar cursor), igual nos dois modos e
na string do `USR`:

```basic
PRINT CHR$(27);"=";CHR$(5);CHR$(10);"X"
```

- Parâmetros são **bytes crus** após o `=`: linha válida conforme o
  modo (0–31 mono/`GR6`, 0–9 `GR`); coluna mono 0–63 crua ou forma
  deslocada **96+coluna** (96–159); coluna colorida 0–31 crua ou
  **32+coluna** (32–63), como no `PRINT` original de 32 colunas.
  Linha e coluna zero = canto. Fora da faixa, a sequência inteira é
  ignorada (cursor não se move, nada imprime).
- `ESC` seguido de qualquer coisa que não seja `=` cancela a sequência
  e o caractere seguinte é processado normalmente. Sequência
  incompleta persiste para a chamada seguinte, como no original.
  Nem o `ESC` nem os parâmetros imprimem glifo.

## USR nos dois modos

Com o payload carregado (por qualquer gatilho), o gancho `USR`
escreve conforme o modo gráfico vigente — mono em `HGR`/`HGR2`,
colorido em `GR`/`GR6`, nada em `TEXT` — mesmo sem o modo ativo:

```basic
10 GR6:COLOR=3
20 X=USR(1)
30 X=USR("Ola, mundo! Maiusculas e minusculas.")
40 A$="variavel":X=USR(A$)
50 X=USR(CHR$(13)+"direto "+A$+" concatenado")
60 TX$="Via TX$ tambem funciona":X=USR(0)
70 INVERSE:X=USR("segue o INVERSE do sistema"):NORMAL
80 HGR:X=USR(1):X=USR("E em HGR escreve mono 64 colunas")
```

- `X=USR("string")` escreve na posição do cursor e avança; aceita
  literal, variável, concatenação, `CHR$`, `STR$`. Retorna 0.
- `X=USR(0)` escreve `TX$`; `X=USR(1)` limpa e canto (só em gráfico);
  `X=USR(2)` cursor no canto; `X=USR(3)` alterna o `INVERSE` do
  sistema. Ao trocar de modo gráfico só para o `USR`, use `USR(1)`
  para limpar e recentrar o cursor na grade nova.
- Controles na string agem como terminal (0 ignorado, 1 canto, 7 bip,
  8 volta e apaga, 9 tabula de 8 em 8, 10 desce mantendo a coluna,
  12 limpa, 13 início da linha seguinte, 14/15 invertido, 27
  `ESC = linha coluna`, 127 apaga para trás, 128–255 viram `?`).

Manual, sem os gatilhos (payload já na RAM em `$30B0`, himem
protegido com `CLEAR 512,12463`): `CALL 12464` instala só o `USR`;
`CALL 12470` ativa o mono; `POKE 215,2:CALL 12470` ativa o colorido
(entre em `GR`/`GR6` antes); `CALL 12467` desativa.

## Memória e conta de bytes

O payload único tem **1.862 bytes** em `$30B0–$37F5` (magic `IA` em
`$37E4`, checksum soma16 do prefixo = 0, 924 palavras validadas,
estado mutável de 14 B fora do checksum), contra **3.571 B** da soma
dos dois payloads anteriores (TEXTO64 1.791 + TEXTO32C 1.780):
**economia de 1.709 B (48%)**, incluindo a fonte única (288 B contra
576 B duplicados). O núcleo compartilhado mais os dois desenhos não
coube no slot antigo `$3100–$37FF` (1.792 B; faltaram 70 B), então a
base desceu para `$30B0`: o himem nos modos de texto fica em
**`$30AF`** (80 B abaixo do antigo `$30FF`), sobrando
**`FRE(0)` = 10.950** para programa/variáveis/strings nos 16 KiB
(boot: 14.618 BYTES, `FRE(0)` = 14.614). É o preço da carga única:
80 B de RAM de programa por nunca mais recarregar fita ao alternar.
O payload de inteiros do `CLEAR2` (`$3800`, 1.908 B) coexiste sem
recarga ao alternar; `CLEAR` comum respeita o teto vigente. Warm
reset desliga o modo (volta ao texto, himem no teto) e a reativação
— para qualquer dos modos — é sem fita.

| Peça | Bytes |
|---|---:|
| ROM: residente total (CLEAR2 + COLUMN 80/32 unificado + transição direta) | 775 de 820 fragmentados (folga 45) |
| — residente TEXTO-UNIFICADO anterior | 768 de 820 (transição direta: +7) |
| Payload TXUNI na RAM (`$30B0–$37F5`) | 1.862 |
| — soma anterior TEXTO64 + TEXTO32C | 3.571 (economia de 1.709) |
| — fonte única 4×6 par/ímpar (95 glifos) | 288 |
| Payload inteiros na RAM (`$3800–$3F73`) | 1.908 |
| Folga TXUNI até os inteiros | 10 |

O loader é o genérico de sempre, agora com uma tabela só: carrega
`INT32` para o `CLEAR2` e `TXUNI` para os dois gatilhos de texto,
parametrizado por bloco em RAM; um flag (`TXFLAG`) diz se o TXUNI já
está na RAM e o `ACTMODE` diz qual modo ativar. A paleta nasce
zerada no boot: `GR`/`GR6` logo após ligar já monta a porta certa,
sem precisar de `COLOR=` antes. Sem acentos (128–255 viram `?`).
Após um `CLEAR2` com modo de texto ativo, o gancho `USR` é
substituído pelo dos inteiros (como antes): reativar o modo
(`COLUMN 80` ou `GR`/`GR6` + `COLUMN 32`, sem fita) reinstala o
`USR` preservando `AB%`/`AB!`.

## Arquivos

- `mc1000a-coluna-direta.zip` — ROM nova (`mc1000.ic17` CRC32
  `29f59273`, `mc1000.ic12` CRC32 `8c1a1fc9`). As ROMs anteriores não
  foram apagadas. O payload não mudou: a mesma fita
  `texto-unificado-bloco.wav` serve.
- `texto-unificado-bloco.wav` (rápida, 20,9 s) /
  `texto-unificado-bloco-normal.wav` (hardware, 23,9 s) /
  `texto-unificado-bloco.cas` — bloco único `TXUNI` para os dois modos.
- `texto-unificado-mc1000a.asm` — fonte completo do payload unificado,
  montável.
- `texto-unificado-preview.png` — telas de teste mono e colorido
  (paletas 1 e 2).
- `inteiros-mc1000a.wav` — fita do `CLEAR2`, a mesma de antes.

Testado em emulador Z80 com a ROM real: 100 verificações do residente
(carga única começando pelo mono e pelo colorido, transição direta
mono → colorido GR6 com um `COLUMN 32` só, alternância repetida sem
fita nos dois sentidos, `TEXT` como saída do mono, matriz de transições,
`WIDTH 32` inerte em TEXT/GR/GR6/HGR/HGR2/mono/colorido, `?FI`,
fita ausente, payload corrompido recarregando, warm reset reativando
qualquer modo, coexistência com `CLEAR2`, programa alternando modos
com `INPUT`), 152 do payload (95 glifos nos dois modos byte a byte,
cores/paletas/`INVERSE`/ESC/rolagem em `GR`/`GR6`/mono, controles
0–31/127, `USR` string/variável/concatenação/`TX$`/`USR(0–3)` nos
dois modos, cursor piscante, `INPUT`/`LIST`/editor, `PLOT`/`CIRCLE`
sobre o texto) e as suítes do `CLEAR2` (128/128 e 47/47). WAVs
decodificados de volta byte a byte contra os `.cas`.
