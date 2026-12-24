# Ferramentas Z80 e C para o CCE MC-1000 — Manual de uso

Manual das ferramentas usadas para criar o código Z80 dos programas
convertidos e utilitários do MC-1000: o **z88dk** com o alvo
`+mc1000`, o compilador C **sccz80**, o montador **z88dk-z80asm** e
o gerador de fitas **z88dk-appmake**.

Preparado por Marcelo Coelho Silva.

## 1. Visão geral

Todo o código de máquina dos projetos segue um de dois caminhos,
que terminam nos mesmos formatos de carga:

| Caminho | Fonte | Ferramenta principal | Uso típico |
|---|---|---|---|
| C | `.c` (com assembly inline) | `zcc +mc1000` (sccz80) | jogos convertidos |
| Assembly puro | `.asm` | `z88dk-z80asm` | utilitários e rotinas (ex.: Format Pendrive) |

Os formatos de saída são:

- **BIN** — bloco binário cru, origem `$0100`, entrada `$0200`
  (modo de jogo), para `TLOAD` a partir do pendrive da PL48
  (com cabeçalho de início/fim de 4 bytes) ou para emuladores;
- **CAS** — imagem de fita cassete;
- **WAV** — áudio de fita, em velocidade normal (hardware real) e
  rápida (`--fast`, emulador).

## 2. Instalação e ambiente

O z88dk é um kit de desenvolvimento cruzado (roda no PC e gera
código para o Z80). Nos projetos, ele fica numa pasta própria
(`tools/z88dk`) ou instalado no sistema. Para usar a cópia local,
aponte as variáveis de ambiente para ela:

```sh
export Z88DK_HOME=$HOME/tools/z88dk
export PATH=$Z88DK_HOME/bin:$PATH
export ZCCCFG=$Z88DK_HOME/lib/config
```

Confira se o alvo do MC-1000 está presente: deve existir a pasta
`libsrc/target/mc1000` dentro do z88dk e o comando `zcc +mc1000`
deve ser aceito sem erro de alvo desconhecido.

Ferramentas do kit usadas nos projetos:

| Comando | Papel |
|---|---|
| `zcc` | comando principal: compila, monta, liga e gera a aplicação |
| `z88dk-sccz80` | compilador C (chamado pelo `zcc`) |
| `z88dk-z80asm` | montador assembly Z80 |
| `z88dk-appmake` | gera CAS/WAV a partir do BIN (alvo `+mc`) |
| `z88dk-z80nm` | inspeciona símbolos de objetos/bibliotecas |
| `z88dk-copt` | otimizador de código gerado (automático no `-O3`) |

## 3. Programas em C com o alvo `+mc1000`

### 3.1. Compilação básica (modo de jogo)

Os jogos usam o **modo de jogo** (gaming mode) do MC-1000:
carregamento por `TLOAD`, origem `$0100`, entrada em `$0200` e a
página de variáveis de sistema do modo de jogo em `$0100`–`$01FF`.

```sh
zcc +mc1000 -subtype=gaming -create-app -m -O3 \
    -Cz--audio -Cz--fast -o jogo src/jogo.c
```

O que cada opção faz:

| Opção | Efeito |
|---|---|
| `+mc1000` | alvo CCE MC-1000 |
| `-subtype=gaming` | modo de jogo: `TLOAD`, origem `$0100`, entrada `$0200` |
| `-create-app` | gera também CAS e WAV (via appmake) |
| `-m` | gera o arquivo `.map` com os endereços dos símbolos |
| `-O3` | otimização máxima do código gerado |
| `-Cz--audio` | repassa `--audio` ao appmake: gera o WAV |
| `-Cz--fast` | WAV em velocidade rápida, para emulador |
| `-o jogo` | nome-base dos arquivos gerados |

Saídas: `jogo` (BIN), `jogo.cas`, `jogo.wav` e `jogo.map`.

Para a fita em velocidade normal (hardware real), compile sem o
`-Cz--fast`. Nos projetos, as duas fitas são geradas: a normal
para o MC-1000 de verdade e a rápida para o emulador.

### 3.2. Variante BASIC (reserva)

Sem `-subtype=gaming`, o programa carrega pelo BASIC (`LOAD` +
`RUN`). Nos jogos, essa variante é só reserva para se o `TLOAD`
falhar; o código é o mesmo:

```sh
zcc +mc1000 -create-app -m -O3 -Cz--audio -Cz--fast \
    -o jogo-basic src/jogo.c
```

### 3.3. Economizando memória

A RAM é o limite duro: 16 KB na máquina de fábrica, 48 KB com a
PL48. Opções úteis:

- `-pragma-define:CRT_ENABLE_STDIO=0` — desliga a biblioteca de
  entrada/saída padrão quando o programa não usa `printf` e
  afins; economiza vários KB:

```sh
zcc +mc1000 -subtype=gaming -create-app -m -O3 \
    -pragma-define:CRT_ENABLE_STDIO=0 \
    -Cz--audio -Cz--fast -o jogo src/jogo.c
```

- Confira o tamanho final no `.map` e no BIN: o bloco precisa
  caber na RAM do destino (16 KB ou 48 KB) junto com a VRAM e as
  variáveis do sistema.

### 3.4. Exemplo mínimo em C

Programa que pinta a primeira linha da VRAM e para:

```c
#include <string.h>

static unsigned char *vram = (unsigned char *)0x8000;

int main(void) {
    memset(vram, 0x80, 32);
    for (;;) { }
    return 0;
}
```

Compilado com o comando da seção 3.1, gera BIN, CAS, WAV e MAP
prontos para `TLOAD`.

### 3.5. Assembly inline dentro do C

Trechos críticos (IRQ própria, acesso direto ao hardware, laços
de desenho) vão em assembly dentro do próprio C, de duas formas:

```c
__asm__("di\n");        /* instrução única */
__asm__("ei\n");
```

```c
#asm
    ld a, $80
    ld ($8000), a
#endasm
```

Regras práticas aprendidas nos projetos:

- a IRQ da ROM (música, shape, varredura de teclado) **não** é
  encadeada nos jogos: ela mexe no AY-3-8910 e na tela no meio do
  quadro. Os jogos usam IRQ própria (NE555, 368 Hz) só para ritmo
  e cronômetro, com entrada, som e desenho diretos no hardware;
- na partida, o jogo reinicializa a página de variáveis do modo
  de jogo (`$0100`–`$01FF`) nos valores seguros: serviços não
  usados desligados com `$FF`, ganchos como `RET`, placares
  zerados;
- **evite soma de comparações booleanas** no C
  (`x = (a > b) + (c > d);`): o sccz80 já compilou esse padrão
  errado uma vez (VZ Invaders v1.0, em que nenhuma bomba saía).
  Escreva com `if` separados e contagem explícita.

## 4. Programas em assembly Z80 puro

Utilitários como o Format Pendrive são escritos direto em assembly e
montados com o `z88dk-z80asm`:

```sh
z88dk-z80asm -b -l -m -s -o=programa.bin src/programa.asm
```

| Opção | Efeito |
|---|---|
| `-b` | gera o binário (`.bin`) |
| `-l` | gera a listagem (`.lis`) com endereços e bytes |
| `-m` | gera o mapa de símbolos (`.map`) |
| `-s` | gera a tabela de símbolos |
| `-o=programa.bin` | nome do binário |

### 4.1. Estrutura do fonte (modo de jogo)

O bloco carrega em `$0100` e a entrada é `$0200`; a página
`$0100`–`$01FF` é das variáveis do sistema do modo de jogo:

```asm
        org $0100
        defs $0100, $ff     ; pagina de variaveis do sistema
inicio: di                  ; entrada em $0200
        ld sp, $3ff0        ; pilha propria
loop:   jr loop
```

### 4.2. Gerando CAS e WAV do binário

O `z88dk-appmake` com o alvo `+mc` transforma o BIN em fita:

```sh
# fita normal (hardware real)
z88dk-appmake +mc -b programa.bin --org 256 \
    --blockname PROGRAMA --audio -o programa.cas

# fita rapida (emulador)
z88dk-appmake +mc -b programa.bin --org 256 \
    --blockname PROGRAMA --audio --fast -o programa-fast.cas
```

| Opção | Efeito |
|---|---|
| `+mc` | formato de fita da família MC (MC-1000) |
| `-b programa.bin` | binário de entrada |
| `--org 256` | endereço de carga (`$0100`) |
| `--blockname PROGRAMA` | nome do bloco na fita (até 8 letras) |
| `--audio` | gera também o `.wav` ao lado do `.cas` |
| `--fast` | WAV em velocidade rápida, para emulador |

### 4.3. Arquivo para o pendrive (PL48)

Para carregar com `TLOAD "NOME.BIN"` a partir do pendrive, o arquivo
leva um cabeçalho de 4 bytes — endereço inicial e final, em
little-endian — seguido do bloco:

```
00 01 LL HH <bloco>
```

em que `$0100` é o início e `$HHLL` é o fim (início + tamanho).
Exemplo: bloco de 9.579 bytes a partir de `$0100` termina em
`$266B`, cabeçalho `00 01 6B 26`.

## 5. Biblioteca C e BASIC PARA C

Além do z88dk, o projeto tem duas ferramentas próprias nos
utilitários:

- **Biblioteca C** — biblioteca de rotinas em C para os programas
  do MC-1000. Na ROM B, `mc_b_inicializar()` é obrigatória na
  partida; em modo de jogo, não encadear a IRQ de música.
- **BASIC PARA C** — converte programa BASIC para C, para compilar
  com o caminho da seção 3.

Este manual cobre o z88dk; a sintaxe e as rotinas das duas estão
nos manuais próprios delas.

## 6. Conferindo o resultado

- **Tamanho**: o BIN precisa caber na RAM de destino. Some o
  tamanho do bloco à origem (`$0100`) e confira se não invade a
  VRAM nem a área das variáveis do sistema.
- **Mapa de símbolos** (`.map`): mostra onde cada função e
  variável caiu; é a primeira fonte para caçar estouro de memória
  e sobreposição com buffers.
- **Listagem** (`.lis`, no assembly puro): endereços e bytes de
  cada instrução, para conferir saltos e tabelas.
- **Símbolos de objetos**: `z88dk-z80nm arquivo.o` lista os
  símbolos de um objeto ou biblioteca do kit.

## 7. Carregando no MC-1000

- **Do pendrive (PL48/ROM B)**: copie o `.BIN` com cabeçalho
  para a raiz do pendrive e digite `TLOAD "NOME.BIN"`. O pendrive
  pode ser formatado na própria máquina com o comando `FORMAT` da
  ROM B (FAT12/16/32 até 32 GiB) ou com o programa Format
  Pendrive.
- **Da fita**: monte o WAV/CAS, digite `TLOAD` e dê Play. A tela
  fica parada enquanto a máquina escuta a fita.
- **Variante BASIC**: `LOAD` da fita e `RUN`.

O `TLOAD` apaga o programa BASIC que estiver na memória. Se
houver arquivo aberto no pendrive, feche antes com `EXIT`.

## 8. Resumo dos comandos

```sh
# ambiente (copia local do z88dk)
export Z88DK_HOME=$HOME/tools/z88dk
export PATH=$Z88DK_HOME/bin:$PATH
export ZCCCFG=$Z88DK_HOME/lib/config

# jogo em C, modo de jogo, fita rapida
zcc +mc1000 -subtype=gaming -create-app -m -O3 \
    -Cz--audio -Cz--fast -o jogo src/jogo.c

# mesmo jogo, variante BASIC de reserva
zcc +mc1000 -create-app -m -O3 -Cz--audio -Cz--fast \
    -o jogo-basic src/jogo.c

# utilitario em assembly puro
z88dk-z80asm -b -l -m -s -o=programa.bin src/programa.asm
z88dk-appmake +mc -b programa.bin --org 256 \
    --blockname PROGRAMA --audio -o programa.cas
z88dk-appmake +mc -b programa.bin --org 256 \
    --blockname PROGRAMA --audio --fast -o programa-fast.cas
```
