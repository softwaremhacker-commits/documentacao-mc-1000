# Documentação MC 1000

Manuais e documentos em PDF sobre o CCE MC-1000 e os projetos ao redor dele: as ROMs A, B e C, as expansões PL48 e PEN1000, a linguagem MCS LOGO, o simulador EMU1000, o core ZX-Uno MC 1000, utilitários e conversões de outras plataformas.

As fontes em Markdown dos manuais ficam nas pastas por tema, junto da cópia de cada PDF.

Preparado por Marcelo Coelho Silva.

## MCS LOGO

- [Manual do MCS LOGO](mcs-logo/manual-mcs-logo.pdf) — PDF, 27 páginas; [fonte Markdown](mcs-logo/manual-mcs-logo.md). Linguagem Logo em português nas ROMs B e C, adaptada do HOT-LOGO da Sharp/Epcom e do MSX-Logo da Philips: tartaruga, procedimentos, figuras 0–59 com `MUDEFIG`/`EDFIG`, RAM de 16/32/48 KiB e arquivos no pendrive.

## ROM A

Conjunto unificado da ROM A, com padrão de nomes `manual-<assunto>-rom-a`:

- [Manual do BASIC da ROM A](rom-a/manual-basic-rom-a.pdf) — PDF, 68 páginas; [fonte Markdown](rom-a/manual-basic-rom-a.md)
- [Manual dos payloads da ROM A](rom-a/manual-payloads-rom-a.pdf) — PDF, 7 páginas; [fonte Markdown](rom-a/manual-payloads-rom-a.md). Payloads numerados por fita: tipo 1, inteiros (`CLEAR2`); tipo 2, gráficos e texto (`COLUMN`/`GR6`, `PRINT`/`HOME` em gráfico, `INPUT$`/`PUT$`).
- [Manual de referência da ROM A](rom-a/manual-referencia-rom-a.pdf) — PDF, 32 páginas; [fonte Markdown](rom-a/manual-referencia-rom-a.md)
- [Manual de conversão da ROM A para o MC-1000 original](rom-a/manual-conversao-rom-a.pdf) — PDF, 12 páginas; [fonte Markdown](rom-a/manual-conversao-rom-a.md)

## ROM B e expansão PL48

A PL48 vigente é a de pendrive, com flash de 512 KiB em 32 bancos; a ROM C da PEN1000 usa a mesma flash, com tudo residente e o pendrive só para arquivos.

- [Manual do BASIC da ROM B](rom-b-pl48/manual-basic-mc1000b-incorporada.pdf) — PDF, 96 páginas; [fonte Markdown](rom-b-pl48/manual-basic-mc1000b-incorporada.md)
- [Manual de referência da ROM B](rom-b-pl48/manual-referencia-rom-mc1000b-incorporada.pdf) — PDF, 244 páginas; [fonte Markdown](rom-b-pl48/manual-referencia-rom-mc1000b-incorporada.md)
- [PL48 — Manual de montagem](rom-b-pl48/pl48-manual-montagem.pdf) — PDF, 4 páginas; [fonte Markdown](rom-b-pl48/pl48-manual-montagem.md)

## ROMs — referência comum

- [CCE MC-1000 — Rotinas fixas e variáveis do sistema das ROMs](roms/rotinas-e-variaveis-rom-mc1000.pdf) — PDF, 41 páginas; [fonte Markdown](roms/rotinas-e-variaveis-rom-mc1000.md)

## EMU1000 (simulador para Windows)

- [EMU1000 — Manual de instalação](emu1000/manual-instalacao-emu1000.pdf) — PDF, 4 páginas; [fonte Markdown](emu1000/manual-instalacao-emu1000.md)
- [EMU1000 — Manual de utilização](emu1000/manual-utilizacao-emu1000.pdf) — PDF, 5 páginas; [fonte Markdown](emu1000/manual-utilizacao-emu1000.md)

## ZX-Uno MC 1000 (core FPGA)

- [ZX-Uno MC 1000 — Manual de instalação](zx-uno/manual-instalacao-zxuno-mc1000.pdf) — PDF, 2 páginas; [fonte Markdown](zx-uno/manual-instalacao-zxuno-mc1000.md)
- [ZX-Uno MC 1000 — Manual de utilização](zx-uno/manual-utilizacao-zxuno-mc1000.pdf) — PDF, 2 páginas; [fonte Markdown](zx-uno/manual-utilizacao-zxuno-mc1000.md)

## Utilitários

- [wav_txt MC1000 — Manual de utilização](utilitarios/manual-utilizacao-wav-txt-mc1000.pdf) — PDF, 4 páginas; [fonte Markdown](utilitarios/manual-utilizacao-wav-txt-mc1000.md)

## Conversões

- [Ferramentas Z80 e C para o CCE MC-1000 — Manual de uso](conversoes/manual-ferramentas-z80-c-mc1000.pdf) — PDF, 7 páginas; [fonte Markdown](conversoes/manual-ferramentas-z80-c-mc1000.md)
- [Catálogo completo de candidatos — NEC PC-6001 original](conversoes/catalogo-pc6001-candidatos.pdf) — PDF, 35 páginas; [fonte Markdown](conversoes/catalogo-pc6001-candidatos.md)
