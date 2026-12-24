# ZX-Uno MC 1000 — Manual de instalação

Core do CCE MC-1000 para a placa ZX-Uno oficial v4
(Xilinx Spartan-6 XC6SLX9-2TQG144C), do conjunto MC 1000 Life,
**Release 0.03** (somente fontes e manuais).

Preparado por Marcelo Coelho Silva.

O cartão SD citado neste manual é o da placa ZX-Uno, usado pela
BIOS para instalar cores — não é o armazenamento do MC-1000.

## O que você precisa

- Placa ZX-Uno v4 com BIOS instalada e cartão SD
- Teclado PS/2 (ou USB com adaptador passivo PS/2)
- Cabo RGB/VGA do ZX-Uno (Molex de 9 pinos) ou TV/monitor com
  entrada de vídeo composto NTSC
- Joystick DB9 norma Atari (opcional)
- Fonte de áudio/cassete para a entrada EAR (opcional, fita)

## Instalando o core pronto (.zx1)

1. Copie o arquivo `COREn.ZX1` do core para a raiz do SD
   (o `n` é o slot desejado; com flash de 4 MB são até 9 cores).
2. Ligue o ZX-Uno segurando **F2** para entrar na BIOS
   (ou Esc para o menu de boot).
3. Menu **Upgrade**: escolha um slot vazio ou o core a
   substituir e carregue o arquivo do SD.
4. Salve e saia; selecione o core MC 1000 no menu de boot.

A ROM A já vai embutida no core — não é preciso carregar ROM
do SD. A máquina liga direto no banner do MC-1000A.

## Compilando a partir das fontes

Pré-requisitos: git e Xilinx ISE 14.7 (o Spartan-6 não é
suportado pelo Vivado).

```sh
tools/busca_componentes.sh   # baixa T80 e MC6847/CharRom p/ src/vendor/
xtclsh tools/sintetiza.tcl   # gera o bitstream em build/
```

Depois converta o `.bit` para `.zx1` com a ferramenta
`bit2bin` do projeto ZX-Uno (repositório zxdos/zxuno) e
instale como acima. As licenças dos componentes baixados
estão declaradas no README do projeto; confira os cabeçalhos
em `src/vendor/` após o download.

Para regenerar a ROM embutida a partir de imagens novas:

```sh
python3 tools/gera_rom_a.py mc1000.ic17 mc1000.ic12 > src/rom_a.vhd
```

## Conferência rápida após instalar

- Banner `MC-1000A CCE COLOR COMPUTER` e prompt `OK`
- `PRINT 2+2` responde `4`
- `GR6` entra no modo gráfico 128×192; `TEXT` volta
- Teclas do PS/2 digitam; ENTER, espaço e backspace funcionam
- F12 reinicia a máquina

Se a tela sair sem cor no composto, confira se a TV aceita
NTSC; no RGB/VGA a cor não depende do padrão. Se o teclado
não responder, teste outro teclado PS/2 — adaptadores USB
ativos nem sempre falam o protocolo PS/2 de verdade.
