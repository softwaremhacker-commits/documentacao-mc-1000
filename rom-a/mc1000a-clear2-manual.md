# MC-1000A com CLEAR2 — inteiros exatos carregados da fita

Esta variante junta tudo sem sacrificar nenhum comando original: as 25
correções da ROM, `GR6`/`COLOR`/`COLOR2`/`HGR`/`HGR2`/`CIRCLE` e as
variáveis inteiras exatas `AB%` (16 bits) e `AB!` (32 bits). A diferença
para a ROM completa é que o código dos inteiros **não mora na ROM**: ele
vem numa fita de ~21 segundos e o comando novo **`CLEAR2`** carrega essa
fita para a memória alta (`$3800`) e volta ao BASIC de onde foi chamado —
linha de comando ou dentro de um programa.

## Arquivos

| Arquivo | O que é |
|---|---|
| `mc1000a-clear2.zip` | ROM (dentro: `mc1000.ic12` + `mc1000.ic17`) |
| `inteiros-mc1000a.wav` | fita dos inteiros, versão rápida (21,13 s) — use esta no MAME4droid |
| `inteiros-mc1000a-normal.wav` | mesma fita, velocidade normal (24,13 s) — hardware real |
| `inteiros-mc1000a.cas` | mesma fita em formato `.cas` |

## Instalação no MAME4droid

1. Guarde uma cópia do seu `mc1000.zip` atual (backup).
2. Renomeie `mc1000a-clear2.zip` para **`mc1000.zip`** e coloque no lugar
   do atual (ou substitua os dois chips dentro do zip).
3. Inicie o MC-1000: o banner mostra
   `MC-1000A CCE COLOR COMPUTER` e `14618 BYTES`.
4. Monte `inteiros-mc1000a.wav` no cassete do emulador (sem apertar play
   ainda).
5. Digite **`CLEAR2`** e Enter. Aparece
   `REBOBINE A FITA E / REAPERTE O BOTAO PLAY`.
6. Aperte o **play** do cassete. A carga leva ~21 s; no fim volta o
   prompt `OK` — os inteiros estão ativos.

Teste rápido:

```basic
AB!=2000000000:PRINT AB!+1
 2000000001
```

A segunda vez que você der `CLEAR2` (com os inteiros já carregados e
íntegros) **não recarrega a fita**: só faz a limpeza normal do `CLEAR`.
Só volta a pedir fita depois de reset frio/desligar, ou se algo tiver
sobrescrito a memória alta (a ROM confere um checksum antes de ativar).

## Sintaxe

```basic
CLEAR2                  ' ativa os inteiros (carrega se preciso)
CLEAR2 100              ' idem, com 100 bytes de espaço de strings
CLEAR2 100,12288        ' idem, com himem em 12288 ($3000)
```

- Os argumentos são os mesmos do `CLEAR`: `[espaço de strings[, himem]]`.
- O himem é **limitado a $3800 (14336)** para proteger os inteiros:
  `CLEAR2 100,16000` resulta em himem $3800. Himem menor é respeitado.
- Sem argumentos, o espaço de strings atual é preservado (o padrão de
  boot é 512; a pilha vai para $3600).
- Como o `CLEAR`, o `CLEAR2` **limpa variáveis, strings, DATA e CONT** e
  descarta quadros de `FOR`/`GOSUB` abertos — dentro de um programa,
  coloque-o no começo. O programa em si é preservado e a execução
  continua na instrução seguinte:

```basic
10 CLEAR2
20 FOR I%=1 TO 3:PRINT I%;:NEXT
30 AB!=2000000000:PRINT AB!+1
RUN
 1  2  3  2000000001
```

- `CLEAR 2` (com espaço) e `CLEAR25` continuam sendo o `CLEAR` comum com
  espaço de strings 2 e 25. Só `CLEAR2` colado é o comando novo.
- Com os inteiros ativos, o **`CLEAR` comum também respeita o teto
  $3800**, para não desproteger o payload sem querer. Antes de ativar, o
  `CLEAR` comum se comporta exatamente como o original.

## Memória

- Payload dos inteiros: **$3800–$3F73** (1.908 bytes); sobram 140 bytes
  até $3FFF.
- Himem com inteiros ativos: **$3800**. `FRE(0)` logo após o boot é
  14614; após o `CLEAR2`, 12822 (sem programa).
- Se o programa já ocupa até perto de $3800, o `CLEAR2` dá **`?FM`**
  antes de destruir qualquer coisa.
- `LOAD` de programa grande pode sobrescrever o payload; o próximo
  `CLEAR2` detecta pelo checksum e recarrega da fita (ou dá `?FM` se o
  programa invadir $3800). `POKE` nos vetores $0070–$00CB ou no payload
  também pode quebrar os inteiros — o checksum só é conferido no
  `CLEAR2`.

## Erros e fita

- **Fita errada ou ausente:** o núcleo de cassete mostra a mensagem de
  rebobinar e **repete a busca** — rebobine, monte a fita certa e aperte
  play. Não há BREAK durante a carga (como no `LOAD` original); para
  abortar, reset.
- **Bloco com nome errado** na fita: é pulado e a busca continua no
  bloco seguinte.
- **Erro de paridade:** mensagem + nova tentativa automática.
- **`?FI ERRO`:** o bloco `INT32` carregou mas o conteúdo não confere
  (checksum/mágico). Nada é ativado, o programa é preservado e o himem
  já fica em $3800; corrija a fita e dê `CLEAR2` de novo.
- Antes de ativar, `AB%`/`AB!` dão `?SN`, como na ROM original.

## Warm reset e reset frio

- **`EXIT` (warm):** programa, vetores e inteiros são preservados e o
  himem já volta limitado a $3800 — os inteiros continuam ativos e
  protegidos, sem precisar de fita.
- **Reset frio / desligar:** os inteiros desativam (`AB%` volta a `?SN`)
  e o programa é apagado, como no boot normal. Dê `CLEAR2` de novo; na
  prática a pilha no topo da RAM corrompe o payload antigo, então ele
  recarrega da fita.

## Os inteiros

- `AB%`: −32768 a 32767. `AB!`: −2147483648 a 2147483647. Coexistem com
  `AB` (float) e `AB$` (string); não atribuída vale 0.
- Atribuição trunca a fração (`AB%=3.9` → 3); fora da faixa dá `?SE`;
  tipo errado dá `?TI`.
- Literal, `INPUT`/`READ`, `PRINT`, `STR$`/`VAL` são exatos:
  `PRINT 2000000000+1` com inteiros não perde o 1.
- `+`, `−` e comparações são exatos (overflow dá `?SE`); `*`, `/`, `^` e
  funções promovem para float como no BASIC comum.
- Funcionam em `FOR`/`NEXT`, `DIM`/arrays, `IF`, `NOT`/`AND`/`OR`,
  `DEF FN` (parâmetro continua float) e como argumentos de
  `CIRCLE`/`PLOT` etc. Raio gigante em `CIRCLE` dá `?FC`.
- Gráficos intactos: `GR6`, `COLOR=`, `COLOR2=`, `HGR`, `HGR2`,
  `CIRCLE(x,y,r)` com r até 127 no GR6.

## Notas

- Os WAVs foram decodificados byte a byte contra o `.cas`.
- Para caber na ROM sem sacrificar comando BASIC, o residente reutiliza
  código morto comprovado (JSTICK, helpers, um bloco do editor e uma
  entrada de erro, todos sem chamadores na ROM). Programas em linguagem
  de máquina que chamem **diretamente** `$CC2C` (JSTICK), `$CF41–$CF75`,
  `$DB30` ou `$EA18` quebram. Nenhum comando BASIC é afetado.
- Uma fita chamada `INT32` com comprimento gigante poderia escrever
  acima de $4000 antes de o checksum rejeitar (o programa abaixo de
  $3800 fica seguro). Use só a fita entregue.

## CRCs

| Arquivo | Tamanho | CRC32 | SHA256 |
|---|---:|---|---|
| `mc1000.ic17` ($C000–$DFFF) | 8192 | `00b98df6` | `8d92a1b28c93592462548ce046351e2a1ba28e05b589e791e799f915ce61b4d0` |
| `mc1000.ic12` ($E000–$FFFF) | 8192 | `b244306a` | `7e21786db0d827633cda4f5a8fb5bcc8e35dce93f448f92e79805fa2ec727f74` |
| `inteiros-mc1000a.wav` | 931868 | `fa119c90` | `db6f2e5c8f4e64a4adfa8f71543820a9216dbd4ae3311f8f747ae191bfa7e814` |
| `inteiros-mc1000a-normal.wav` | 1064004 | `c0863aba` | `f82e8b7c913481cfe047c24ff64a9267c778d220ffa59904284e6ea262e45051` |
| `inteiros-mc1000a.cas` | 1919 | `3080df04` | `aa821314b59ae33a92a2193f2358e48bfa6b97d82e9e90cf98cf1c2833b90c6e` |
| `mc1000a-clear2.zip` | 13467 | `86f03cca` | `ac0059bc4f657cd7d1216b36ea3e55d2371e76d43cff0c891d2597aed1260222` |
