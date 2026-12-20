# EMU1000 — Manual de Instalação

**EMU1000, versão 0.01 — Marcelo Coelho Silva**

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

1. Descompacte o arquivo `emu1000-0.01.zip` numa pasta qualquer,
   por exemplo `C:\EMU1000` ou uma pasta nos Documentos. Evite
   pastas protegidas do sistema (como `Arquivos de Programas`),
   porque o EMU1000 grava a configuração, as fitas e os arquivos
   do SD na própria pasta de instalação.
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
    pl48-27c512.bin
  sd\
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
| `rom-b` | ROM B (MC-1000B) da PL48, `pl48-27c512.bin` (64 KiB, 4 bancos de 16 KiB) | Usada com a PL48 ligada. Também são aceitos `rom-b.bin` ou `mc1000b.bin`. |
| `sd` | Arquivos do cartão SD simulado da PL48 | O BASIC enxerga esta pasta como o cartão: `SAVE "NOME"`, `PR#3`/`PR#4`, diretórios etc. Arquivos criados no BASIC aparecem aqui; arquivos copiados para cá aparecem no BASIC. Nomes longos são truncados na listagem do BASIC, como no CH376. |
| `fitas` | Fitas cassete em arquivos `.wav` | O player de fita do simulador lê e grava WAV nesta pasta (o diálogo de abrir/salvar já começa nela). |

As ROMs incluídas são as imagens vigentes do projeto: ROM A com
`GR6`/`COLOR2`/`HGR2`/`CIRCLE`/`BEEP`/`NOBEEP`/`CLEAR2`/`TSAVE` e
ROM B com SD, `PR#0`–`PR#5`, `INP`/`OUT` −1/−2, `WAIT` com timeout,
`CLEAR2` e `COLUMN` incorporados.

## 4. Primeira execução

Ao abrir, o EMU1000 mostra a tela de abertura com o nome do autor
e a versão (0.01) e em seguida liga a máquina simulada. Na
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
- **Nada é salvo** (configuração, fita, SD): a pasta de instalação
  está somente leitura ou numa área protegida. Mova a pasta para
  um local gravável.
- **A janela abre e fecha**: execute a partir de uma pasta
  descompactada por completo; não execute o `.exe` de dentro do
  visualizador do zip.
