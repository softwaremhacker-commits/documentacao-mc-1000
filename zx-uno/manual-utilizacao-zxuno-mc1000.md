# ZX-Uno MC 1000 — Manual de utilização

O core (**Release 0.03**, somente fontes e manuais) reproduz o CCE
MC-1000 com a ROM A (MC-1000A) embutida: BASIC com gráficos
`GR`/`GR6`/`HGR`/`HGR2`, `CIRCLE`, `BEEP`/`NOBEEP`, `INKEY$`,
inteiros exatos via `CLEAR2` e modos de texto via `COLUMN`, como
nos manuais da ROM A do MC 1000 Life. A imagem exata da ROM A
embutida é a gerada pelas fontes da Release (ver o manual de
instalação para regenerá-la a partir de imagens novas).

Preparado por Marcelo Coelho Silva.

## Teclado

O teclado PS/2 é mapeado para a matriz do MC-1000: letras,
dígitos e pontuação nas posições correspondentes, com Shift e
Ctrl como no hardware. ENTER, espaço e backspace fazem o papel
de ENTER, espaço e DEL do MC-1000. As setas funcionam como o
joystick 1 (cima/baixo/esquerda/direita). **F12** reinicia a
máquina (reset frio); **F11** reinicia sem a sobreposição de
boot. Para sair de um programa, o `EXIT` do BASIC e o
Ctrl-C continuam valendo.

Algumas pontuações seguem a posição do MC-1000, não a do
teclado de PC: por exemplo `=` é Shift+`-` na matriz, e `:`
é Shift+`;`, como no teclado original.

## Joystick

O DB9 da placa (norma Atari) atua em paralelo à linha 1 da
matriz — cima=I, baixo=Q, esquerda=Y, direita=1, botão=9 —
que é como os jogos do MC-1000 leem o joystick 1.

## Vídeo e som

Saída RGB/VGA pelo cabo do ZX-Uno e vídeo composto NTSC pelo
conector RCA. O som do AY-3-8910 sai nos dois canais do jack
de áudio, em mono.

## Fita cassete

Ligue a fonte de áudio (gravador, celular ou computador
tocando o WAV) na entrada **EAR** da placa, digite `LOAD` ou
`TLOAD "NOME"` no BASIC e dê play, como no MC-1000 real. As
fitas do projeto (`CLEAR2`, `COLUMN`, jogos) carregam assim.

Para gravar, ligue a saída de áudio da placa à entrada de
gravação e use `SAVE`/`TSAVE`: o sinal MIC sai misturado em
nível baixo junto com o som. Grave sem tocar música do AY ao
mesmo tempo para não sujar a fita.

## Memória e expansões

A máquina liga com 16 KiB de RAM, como o MC-1000 de fábrica.
O genérico `EXPAND48` do núcleo libera 48 KiB na compilação.
A opção PL48 desta versão é parcial (RAM e paginação da ROM B
pela porta `$0A`, sem loader, sem pendrive/RS-232/Centronics) e
não vem ligada no bitstream padrão — não é a PL48 vigente
(flash de 512 KiB/32 bancos, latch de 5 bits, só pendrive); o
cartão SD da placa é usado pela BIOS do ZX-Uno para instalar
cores. Não há cartão de 80 colunas: `COLUMN 80` carrega o
payload de fita, como na ROM A sem o cartão.

## Limites conhecidos

- Vídeo inverso (bit 7 da VRAM) aproximado; conferir na tela.
- Fonte de caracteres padrão MC6847, não medida do MC-1000.
- F11 não preserva o programa (não é o EXIT quente).
- Temporização de vídeo a confirmar em placa real.
