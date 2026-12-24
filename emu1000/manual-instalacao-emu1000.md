# EMU1000 — Manual de Instalação

**EMU1000, versão 0.02 entregue (0.04 local em preparação)**

Preparado por Marcelo Coelho Silva.

A versão entregue do simulador é a **0.02**. A **0.04** é a versão
local em preparação, que simula a PL48 vigente (pendrive e flash
de 512 KiB/32 bancos, abaixo); recurso descrito como da 0.04 ainda
não faz parte da versão entregue.

Simulador do CCE MC-1000 para Windows 32 bits, com as expansões
IP1000, EM1000 e PL48, fita cassete em arquivo WAV, joystick e
teclado do Windows, som, impressora e porta serial.

## 1. Requisitos

- Windows 32 ou 64 bits (o programa é um executável de 32 bits e
  roda nos dois).
- Nenhuma instalação de runtime: o `emu1000.exe` usa somente DLLs
  do próprio Windows.
- Cerca de 15 MB livres para o pacote descompactado (a maior parte
  são as fitas WAV de exemplo).
- Opcionais: joystick do Windows, impressora instalada, porta
  serial COM (física ou adaptador USB-serial) e saída de áudio.

## 2. Instalação

1. Descompacte o arquivo `emu1000-0.02.zip` (na 0.04 local, `emu1000-0.04.zip`) numa pasta qualquer,
   por exemplo `C:\EMU1000` ou uma pasta nos Documentos. Evite
   pastas protegidas do sistema (como `Arquivos de Programas`),
   porque o EMU1000 grava a configuração, as fitas e a imagem do
   pendrive na própria pasta de instalação.
2. Confira se a estrutura ficou assim:

```
EMU1000\
  emu1000.exe
  manual-instalacao-emu1000.md / .pdf
  manual-utilizacao-emu1000.md / .pdf
  rom-a\
    mc1000.ic17
    mc1000.ic12
  rom-b\
    pl48-rom-b-512k.bin
  pendrive\
    pendrive.img
  fitas\
    freeway-mc1000.wav
    hero-mc1000.wav
    inteiros-mc1000a.wav
    inteiros-mc1000a-normal.wav
    texto-sem-usr-bloco.wav
    texto-sem-usr-bloco-normal.wav
```

3. Execute `emu1000.exe`. Não há instalador nem registro no
   Windows: para desinstalar, apague a pasta.

## 3. As pastas

| Pasta | Conteúdo | Observações |
|---|---|---|
| `rom-a` | ROM A (MC-1000A), nos arquivos `mc1000.ic17` e `mc1000.ic12` (8 KiB cada) | Usada sem a PL48. Também é aceito um único arquivo de 16 KiB chamado `mc1000a.bin`, `rom-a.bin` ou `mc1000.bin`. |
| `rom-b` | ROM B (MC-1000B) da PL48, `pl48-rom-b-512k.bin` (512 KiB, 32 bancos de 16 KiB, latch de 5 bits na porta `$0A`) | Usada com a PL48 ligada (0.04 local). Também são aceitos outros nomes de imagem de 512 KiB (`rom-b.bin`, `mc1000b.bin` etc.); imagem de 64 KiB é aceita e espelhada nos 32 bancos. |
| `pendrive` | Imagem do pendrive simulado da PL48, `pendrive.img` | Arquivo-imagem cru (setores de 512 B) com FAT real dentro: é o pendrive USB simulado (0.04 local). Na primeira vez é criado virgem, com 512 MiB; formate com o `FORMAT` da ROM B ou com o programa Format Pendrive. Para trocar de pendrive, feche o EMU1000 e substitua o arquivo. O BASIC enxerga a imagem como o pendrive: `SAVE "NOME"`, `PR#3`/`PR#4`, diretórios etc. |
| `fitas` | Fitas cassete em arquivos `.wav` | O player de fita do simulador lê e grava WAV nesta pasta (o diálogo de abrir/salvar já começa nela). |

As ROMs incluídas são as imagens do projeto: ROM A com
`GR6`/`COLOR2`/`HGR2`/`CIRCLE`/`BEEP`/`NOBEEP`/`CLEAR2`/`TSAVE`/
`INKEY$`/`INPUT$`/`PUT$` e, na 0.04 local, a ROM B vigente da PL48
(flash de 512 KiB/32 bancos) com pendrive, `FORMAT` real,
`PR#0`–`PR#6`, `INP`/`OUT` −1/−2, `WAIT` com timeout, `CLEAR2`,
`COLUMN` e `INPUT$`/`PUT$` incorporados e erros por extenso em
português.

## 4. Primeira execução

Ao abrir, o EMU1000 mostra a tela de abertura com o nome do autor
e a versão e em seguida liga a máquina simulada. Na
configuração inicial, sem PL48, aparece o banner da ROM A:

```
MC-1000A CCE COLOR COMPUTER
14618 BYTES
OK
```

Digite `PRINT 2+3` e tecle Enter: deve aparecer ` 5` e `OK`.

Para ligar a PL48, use o menu **Expansões → PL48**. A máquina
reinicia (reset frio) já com a ROM B e 48 KiB:

```
MC-1000B CCE COLOR COMPUTER
47386 BYTES
OK
```

O estado das expansões e das demais opções é salvo no arquivo
`emu1000.ini`, criado ao lado do executável, e vale na próxima
execução.

## 5. Configuração inicial recomendada

- **Expansões**: ligue somente o que for usar. Sem PL48: ROM A e
  16 KiB (ou 64 KiB com a EM1000). Com PL48: ROM B e 48 KiB; a
  EM1000 é ignorada nesse caso, porque as duas ocupam a mesma
  porta de expansão. Alternar qualquer expansão com a máquina
  ligada faz **reset frio** — o programa em memória se perde,
  como ao conectar/desconectar a placa de verdade.
- **Joystick**: menu **Teclado/Joystick → Joystick do Windows
  ligado**. O primeiro joystick do Windows vira o joystick 1 do
  MC-1000 e o segundo, o joystick 2. As setas do teclado e o
  Ctrl direito também acionam o joystick 1.
- **Som**: menu **Som** liga/desliga e ajusta o volume da saída
  de áudio do Windows (AY-3-8910 e bip de tecla).
- **Serial**: menu **Serial RS-232** escolhe nenhuma, loopback
  (teste, o que sai volta) ou COM1–COM16. A velocidade e o
  formato seguem a UART simulada da PL48 (padrão 9600 8N1 na
  primeira ativação do `PR#5`/`INP(-1)`).
- **Impressora**: por padrão, a saída Centronics/IP1000 vai para
  a impressora padrão do Windows como trabalho RAW. No menu
  **Impressora** dá para enviar na hora ou desviar para o arquivo
  `impressora.txt` na pasta de instalação.

## 6. Atualizar as ROMs

Para testar uma imagem nova, feche o EMU1000, substitua os
arquivos em `rom-a` ou `rom-b` mantendo os nomes e reabra o
programa. Guarde uma cópia das imagens incluídas antes de
substituir.

## 7. Problemas comuns na instalação

- **"ROM nao encontrada"**: as pastas `rom-a`/`rom-b` não estão ao
  lado do `emu1000.exe` ou os arquivos foram renomeados. Mantenha
  a estrutura do pacote.
- **Nada é salvo** (configuração, fita, pendrive): a pasta de instalação
  está somente leitura ou numa área protegida. Mova a pasta para
  um local gravável.
- **A janela abre e fecha**: execute a partir de uma pasta
  descompactada por completo; não execute o `.exe` de dentro do
  visualizador do zip.
