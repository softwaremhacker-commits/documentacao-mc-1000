# Manual de conversão da ROM A para o MC-1000 original

## Como converter os programas BASIC do conjunto MC 1000 - BASIC by INPUT para o hardware de fábrica

Preparado por Marcelo Coelho Silva.

---

## Sumário

1. Visão geral: o que muda e o que não muda
2. Tabela de conversão comando a comando
3. GR6 → GR (colorido) ou HGR (detalhe): as duas rotas
4. COLOR2=n → COLOR=n: a troca de paleta
5. HGR2 → HGR
6. CIRCLE → sub-rotina BASIC com PLOT
7. BEEP e NOBEEP → apagar
8. Comportamentos corrigidos na ROM A que voltam no original
9. Tokenização: por que a fita da ROM A não serve
10. Passo a passo prático, programa a programa
11. Os 43 programas: comandos exclusivos e grau de trabalho
12. Ressalvas honestas

---

## 1. Visão geral: o que muda e o que não muda

Os 43 programas do conjunto **MC 1000 - BASIC by INPUT** foram convertidos
para a **ROM A** (banner `MC-1000A`), que acrescenta 16 palavras novas
ao BASIC de fábrica (tokens `$E0`–`$EF`) sem alterar nenhum dos 96
originais e sem sacrificar nenhum comando original. Este manual mostra como
levar esses programas de volta ao **MC-1000 original** (ROM de fábrica,
16 KB, sem expansão).

A boa notícia: a maior parte de cada programa já é BASIC original e roda
igual. O levantamento feito nos 43 fontes (`.bas`) encontrou apenas
**seis** comandos exclusivos da ROM A em uso:

| Comando novo | Token | Programas | Ocorrências | Equivalente no original |
|---|---|---:|---:|---|
| `GR6` | `$E3` | 22 | 68 | `GR` (128×64, 4 cores) ou `HGR` (256×192, 2 cores) |
| `COLOR2=n` | `$E4` | 22 | 213 | `COLOR=n` (paleta 1) |
| `CIRCLE x,y,r` | `$E0` | 18 | 64 | sub-rotina com `PLOT` (capítulo 6) |
| `BEEP` | `$E1` | 33 | 55 | apagar (o bip de tecla volta) |
| `NOBEEP` | `$E2` | 31 | 32 | apagar |
| `HGR2` | `$E5` | 1 | 8 | `HGR` |

E o que **não** aparece em nenhum dos 43: `TSAVE`, `CLEAR2`, `COLUMN`,
`INKEY$`, `INPUT$`/`PUT$`, inteiros `AB%`/`AB!` — foi proibido nas conversões justamente para cada
programa rodar só com a ROM A e a própria fita. Isso facilita muito a
volta: não há payload para remover nem tipo numérico para traduzir.
Também fora do conjunto: as instruções da expansão de
armazenamento/PL48 (`KILL`/`RENAME`/`COPY`/`MOVE`/`FORMAT`, tokens
`$E9`–`$EC` e `$EF`, `PR#3`–`PR#6`, `FRE(1)`–`FRE(5)` especiais,
`LIST` string, `EXIT [N]`) e os 6
vetores avulsos de salto (`PLOT_POINT` `$CCB7`, `LINE_DRAW`
`$D48F`, `GFX_CLEAR` `$D4D9`, `VRAM_SHOW` `$DB39`, `VRAM_HIDE`
`$F8A4`, `PRINT_INT` `$FCFD`) — programa que os usa não roda no
original e precisa de conversão própria, fora do levantamento dos
43. Para programa fora do conjunto que use os recursos novos, a
regra geral é a mesma: payload tipo 1 (inteiros) e tipo 2
(`COLUMN`, `PRINT`/`HOME` em gráfico, `INPUT$`/`PUT$`) não têm
equivalente no original — inteiros viram float (com perda acima de
~16 milhões), texto em gráfico volta a ser `TEXT` 32×16 ou desenho
pixel a pixel, e bloco de VRAM vira laço de `PEEK`/`POKE` com a
janela `$8000`–`$9FFF` comutada pela porta `$80`.

Resumo do esforço, detalhado no capítulo 11:

- **6 programas** não usam comando novo nenhum: já rodam no original
  como estão (só é preciso gravar a fita de novo, capítulo 9).
- **15 programas** só usam `BEEP`/`NOBEEP`: apagar essas palavras e
  pronto.
- **22 programas** usam a tela `GR6` (17 deles também `CIRCLE`): esses
  pedem redesenho da parte gráfica, conforme os capítulos 3 a 6.

> **Atenção:** mesmo os programas "já prontos" não podem ser carregados
> da fita gravada para a ROM A se ela contiver tokens novos — e os de
> grau A, por não conterem, até carregam. O caminho seguro, para todos,
> é editar o fonte texto e gerar uma fita nova (capítulos 9 e 10).

## 2. Tabela de conversão comando a comando

Exemplos tirados de linhas reais dos fontes do conjunto.

| Na ROM A | No original | Exemplo real (antes → depois) |
|---|---|---|
| `GR6` | `GR` ou `HGR` + reescalar Y | `2010 GR6:COLOR2=3:PLOT 2,2 TO 125,2 TO 125,189` (jogo-da-senha) → `2010 GR:COLOR=3:PLOT 2,1 TO 125,1 TO 125,63` |
| `COLOR2=n` | `COLOR=n` | `2050 COLOR2=CC:CIRCLE PX,70,12` (jogo-da-senha) → `2050 COLOR=CC:GOSUB 9000` (com `CX=PX:CY=23:CR=12` antes) |
| `CIRCLE x,y,r` | `CX=x:CY=y:CR=r:GOSUB 9000` | `460 IF F=1 OR F=3 OR F=5 THEN CIRCLE X+10,Y+12,2` (dados-vao-rolar) → `460 IF F=1 OR F=3 OR F=5 THEN CX=X+10:CY=(Y+12)/3:CR=2:GOSUB 9000` |
| `HGR2` | `HGR` | teste-do-video: os padrões "HGR2 (VERDE)" viram padrões em `HGR` preto/branco |
| `BEEP` | *(apagar)* | `630 OL(OI)=0:BEEP` (jogo-de-aventura) → `630 OL(OI)=0` |
| `NOBEEP` | *(apagar)* | `110 N=0:HL=0:NOBEEP` (agenda-eletronica) → `110 N=0:HL=0` |
| `INKEY$` | `A$="":IF PEEK(285) THEN A$=CHR$(PEEK(283))` | não aparece nos 43 (a leitura já é por `PEEK`); vale para programa da família que use a função — ver capítulo 8 |

Detalhes que a tabela não mostra:

- Apagar `BEEP`/`NOBEEP` de uma linha com vários comandos exige apagar
  também um dos dois-pontos vizinhos (`:NOBEEP` no fim, `NOBEEP:` no
  meio). Linha que ficar só com o comando pode ser apagada inteira —
  confira antes se algum `GOTO`/`GOSUB` aponta para ela; se apontar,
  troque por `REM`.
- `COLOR2=n` e `COLOR=n` têm a mesma sintaxe (com `=`); a troca é só do
  nome, mas a **paleta muda** (capítulo 4).
- `GR6` por `GR` sem mexer nas coordenadas dá erro `?PI ERRO` na
  primeira linha que plotar com y > 63 — o reescalonamento do capítulo 3
  não é opcional.

## 3. GR6 → GR (colorido) ou HGR (detalhe): as duas rotas

### O que cada modo oferece

| Comando | Resolução | Cores | Coordenadas | Existe no original? |
|---|---|---|---|---|
| `GR` | 128×64 | 4 | x 0–127, y 0–63 | sim |
| `GR6` | 128×192 | 4 | x 0–127, y 0–191 | **não** (novo na A) |
| `HGR` | 256×192 | preto/branco | x 0–255, y 0–191 | sim |
| `HGR2` | 256×192 | preto/verde | x 0–255, y 0–191 | **não** (novo na A) |

O `GR6` é o único modo **colorido com 192 linhas** — e é justamente o
que o hardware original não tem como comando (o chip de vídeo até
suporta o modo, mas a ROM de fábrica não o expõe ao BASIC). Ao voltar,
escolha uma das duas rotas por programa, conforme o que a tela usa mais:

### Rota 1 — `GR`: mantém as 4 cores, perde altura

- Troque `GR6` por `GR` e **divida todo y por 3** (192 → 64 linhas):
  `y_novo = INT(y/3)`. O x não muda.
- Vale para `PLOT`, `UNPLOT`, `DRAW`/`UNDRAW` (o `dy` também divide por
  3), `SET` e para as variáveis que guardam posição vertical.
- Desenhos feitos com laços de preenchimento (`FOR YY=13 TO 34: PLOT
  0,YY TO 127,YY`, como no pintor-aloprado) passam a cobrir `YY` de 4 a
  11 — confira o resultado visual: faixas finas de 1–2 linhas podem
  sumir ou se fundir.
- Texto desenhado pixel a pixel na tela gráfica (rotinas de "texto
  pequeno" dos fontes) fica ilegível a 1/3 da altura: redesenhe a fonte
  para a grade 128×64 ou troque o placar para a tela de texto (`TEXT`,
  32×16) antes/depois da cena.
- Círculos viram elipses achatadas se o raio vertical não for dividido
  junto — a sub-rotina do capítulo 6 já trata disso com o fator `KY`.

Exemplo (jogo-da-senha, abertura):

```basic
REM ANTES (ROM A)
2010 GR6:COLOR2=3:PLOT 2,2 TO 125,2 TO 125,189
REM DEPOIS (ORIGINAL, ROTA GR)
2010 GR:COLOR=3:PLOT 2,1 TO 125,1 TO 125,63
```

### Rota 2 — `HGR`: mantém as 192 linhas, perde as cores

- Troque `GR6` por `HGR`, **dobre todo x** (128 → 256) e mantenha o y.
  Raio de círculo dobra em x e fica em y (a sub-rotina usa `KX=2`).
- `COLOR=n`/`COLOR2=n` deixam de ter efeito visível: tudo sai
  preto/branco. Onde o programa usa cor para distinguir objetos (pinos
  do jogo-da-senha, dados, peças), substitua por padrão de preenchimento
  (xadrez, listras), contorno duplo ou letra/número dentro da forma.
- É a rota melhor para desenho de linha: desenho-arquitetonico,
  organizacao-de-projetos (rede PERT), assistente-de-arte e os gráficos
  de reuna-dados-graficos mantêm a geometria exata.

### Qual rota para cada programa

Regra prática: se a cor carrega informação do jogo (senha, dados,
pintor, aranha, tiro ao pato), rota `GR`; se a tela é desenho de linha
ou gráfico, rota `HGR`. Nos dois casos, o programa continua jogável —
o que se perde é resolução vertical (rota 1) ou cor (rota 2). Não há
rota que preserve as duas coisas: 4 cores em 128×192 não existe no
BASIC original.

## 4. COLOR2=n → COLOR=n: a troca de paleta

`COLOR=n` e `COLOR2=n` selecionam a cor de desenho `n` (0–3) e forçam a
paleta da tela inteira. O que fica na memória de vídeo é só o índice
0–3; trocar de paleta muda a cor de todos os pixels na hora, sem
redesenhar.

| Índice | `COLOR=n` — paleta 1 (original e A) | `COLOR2=n` — paleta 2 (só A) |
|---:|---|---|
| 0 | verde | buff (bege) |
| 1 | amarelo | ciano |
| 2 | azul | magenta |
| 3 | vermelho | laranja |

No original só existe a paleta 1. A conversão mecânica é trocar
`COLOR2=` por `COLOR=`, mantendo o índice — o desenho fica idêntico,
com as cores da coluna da esquerda: o fundo buff vira verde, o ciano
vira amarelo, o magenta vira azul e o laranja vira vermelho.

Se alguma cor ficar ruim (por exemplo, fundo verde com desenho azul,
contraste fraco), remapeie os índices procurando o tom mais próximo:
buff → amarelo (1), ciano → azul (2), magenta → vermelho (3),
laranja → amarelo (1) ou vermelho (3). Faça isso numa tabela no início
do programa ou trocando os valores onde as cores são atribuídas — nos
fontes, muitas cores já passam por variável (`COLOR2=CC`), o que
facilita: basta ajustar os valores de `CC`.

Programas que **piscam a paleta** alternando `COLOR=`/`COLOR2=` para
animar sem redesenhar perdem o efeito no original: substitua por
redesenho da forma com outra cor, ou por `INVERSE`/`NORMAL` se for tela
de texto.

## 5. HGR2 → HGR

`HGR2` é o `HGR` com a outra paleta do chip: preto/verde em vez de
preto/branco, mesma resolução 256×192 e mesmas coordenadas. Só o
teste-do-video usa (8 ocorrências), justamente para mostrar o modo.
No original, troque `HGR2` por `HGR`: o desenho sai igual, em
preto/branco, e os textos que anunciam "HGR2 (VERDE)" devem ser
ajustados para não prometer o que a máquina não faz. Nenhuma
coordenada muda.

## 6. CIRCLE → sub-rotina BASIC com PLOT

O original não tem círculo. A sub-rotina abaixo desenha o contorno com
`PLOT`, recortando o que sair da tela (o `PLOT` fora da faixa dá
`?PI ERRO`, então o recorte é obrigatório). Ela usa simetria de 8
pontos: calcula um oitavo do círculo e espelha — cerca de 8× menos
contas que varrer os 360°.

Contrato: antes do `GOSUB 9000`, defina

- `CX`, `CY` — centro, já nas coordenadas do modo escolhido;
- `CR` — raio em x;
- `KX`, `KY` — escala do raio em cada eixo: rota `GR` (y dividido por
  3) usa `KX=1:KY=1/3`; rota `HGR` (x dobrado) usa `KX=2:KY=1`;
  desenho novo direto no modo, `KX=1:KY=1`;
- `MX`, `MY` — maior x e maior y do modo (`GR`: 127,63; `HGR`: 255,191).

```basic
9000 REM CIRCULO CX,CY,CR COM ESCALA KX,KY E LIMITE MX,MY
9010 IF CR=0 THEN PX=CX:PY=CY:GOSUB 9200:RETURN
9020 ST=1/(CR+1)
9030 FOR A=0 TO 0.7854 STEP ST
9040 DX=CR*COS(A):DY=CR*SIN(A)
9050 PX=CX+DX*KX:PY=CY+DY*KY:GOSUB 9200
9060 PX=CX-DX*KX:PY=CY+DY*KY:GOSUB 9200
9070 PX=CX+DX*KX:PY=CY-DY*KY:GOSUB 9200
9080 PX=CX-DX*KX:PY=CY-DY*KY:GOSUB 9200
9090 PX=CX+DY*KX:PY=CY+DX*KY:GOSUB 9200
9100 PX=CX-DY*KX:PY=CY+DX*KY:GOSUB 9200
9110 PX=CX+DY*KX:PY=CY-DX*KY:GOSUB 9200
9120 PX=CX-DY*KX:PY=CY-DX*KY:GOSUB 9200
9130 NEXT A:RETURN
9200 REM PLOTA PX,PY SE DENTRO DA TELA
9210 PX=INT(PX+0.5):PY=INT(PY+0.5)
9220 IF PX<0 OR PX>MX OR PY<0 OR PY>MY THEN RETURN
9230 PLOT PX,PY:RETURN
```

Notas:

- **Aspecto:** no `GR` (128×64) o pixel é bem mais alto que largo; um
  círculo "de verdade" na tela pede `KY` menor que 1. O valor `KY=1/3`
  acima não é correção de aspecto — é a conversão de quem desenhava em
  `GR6` e dividiu os y por 3: o círculo convertido ocupa a mesma fração
  da tela que ocupava. Se desenhar do zero no `GR` e quiser aparência
  redonda no monitor, experimente `KY` entre 0,4 e 0,6 e ajuste a olho.
- **Velocidade:** BASIC interpretado com `SIN`/`COS` é lento para raios
  grandes e muitos círculos (a abertura do consulta-aos-astros, a roda
  do zodíaco, vai demorar segundos). Para círculos pequenos e repetidos
  (os pontos dos dados, raio 2), troque por `PLOT` direto dos poucos
  pixels ou por um desenho pré-calculado em `DATA`.
- **Preenchimento:** onde o programa preenche o círculo desenhando
  vários raios concêntricos (`CIRCLE PX,70,12:CIRCLE PX,70,7` no
  jogo-da-senha são dois contornos), a sub-rotina serve igual, um
  `GOSUB` por raio.
- Confira se as linhas 9000–9230 estão livres no programa; se não,
  renumere a sub-rotina para um bloco livre e ajuste os `GOSUB`.

Exemplo completo de troca (dados-vao-rolar, pontos do dado, rota `GR`):

```basic
REM ANTES
460 IF F=1 OR F=3 OR F=5 THEN CIRCLE X+10,Y+12,2
REM DEPOIS (MX=127:MY=63:KX=1:KY=1/3 DEFINIDOS NA ABERTURA)
460 IF F=1 OR F=3 OR F=5 THEN CX=X+10:CY=(Y+12)/3:CR=2:GOSUB 9000
```

## 7. BEEP e NOBEEP → apagar

`NOBEEP` desliga o bip ao apertar tecla e `BEEP` religa — recurso novo
da ROM A, sem equivalente no original: lá, o bip de tecla é sempre
ligado. A conversão é **apagar os dois comandos** onde aparecerem
(55 + 32 ocorrências em 33/31 programas). Consequências:

- Digitar no `INPUT`, no editor e durante o programa volta a bipar a
  cada tecla. É só ruído: nenhuma lógica depende disso.
- `PRINT CHR$(7)` continua bipando igual — ele sempre foi independente
  do bip de tecla, nas duas ROMs. Os avisos sonoros dos programas
  (acerto, erro) não mudam.
- Nenhum fonte lê a flag do bip com `PEEK(244)` (conferido), então não
  há leitura para ajustar. Se um dia houver, no original esse endereço
  não é flag de bip — apague a leitura junto.
- Não substitua por `POKE`: não existe endereço no original que desligue
  o bip de tecla.

## 8. Comportamentos corrigidos na ROM A que voltam no original

A ROM A corrige 25 defeitos da original. Os programas INPUT foram
escritos e testados sobre o comportamento corrigido; ao voltar, estes
são os pontos que podem aparecer — nenhum impede o uso, mas convém
conhecer:

- **Tecla segurada e `INKEY$`.** Na ROM A, segurar uma tecla
  não congela o BASIC, e os programas leem o teclado com `PEEK(283)`
  (código da tecla) e `PEEK(285)` (há tecla pressionada; em `FAST`
  rodando, a leitura entre comandos é rareada 1 em 8, e o `INKEY$`
  lê fresco na hora), esperando
  soltar com laços como `IF PEEK(285) THEN 3040`
  (adivinhacao-de-palavras). A função `INKEY$` (token `$E8`, sem parênteses) lê a tecla sem
  bloquear: na volta ao original,
  troque cada `A$=INKEY$` por essa forma com `PEEK` — nos 43 fontes
  ela não aparece, porque a leitura já é por `PEEK`. No original, esse
  padrão continua funcionando, mas segurar a tecla pode congelar a
  execução/`LIST` até soltar, e ^C/^S só agem depois de soltar. Se um
  programa parecer "travado" com o dedo na tecla, solte a tecla.
- **Posicionamento `ESC =`.** Vários programas posicionam o cursor com
  `PRINT CHR$(27);"=";CHR$(linha);CHR$(coluna)`. A ROM A corrigiu um
  erro de uma linha; **no original o texto sai uma linha abaixo** do
  pretendido. Para compensar, subtraia 1 do valor da linha em cada
  `ESC =` (cuidado com linha 0: vira −1 e quebra — nesses casos,
  redesenhe a tela descendo tudo uma linha, ou aceite o deslocamento).
- **Diagonal até x=255 no `HGR`.** No original, diagonal exata de 45°
  terminando em x=255 trava a máquina em laço infinito (só reset).
  Relevante na rota `HGR` do capítulo 3: evite `PLOT` diagonal que
  termine na coluna 255; termine em 254.
- **`INPUT` com dado inválido.** Na A, ele pede o dado de novo
  (`?REENTRE DADOS`); no original, dá `?SN ERRO` e o programa para.
  Quem digitar letra onde se espera número derruba o programa —
  comportamento de época, sem conserto simples no fonte.
- **`SOUND` com interrupções desligadas** pode travar no original
  esperando o canal liberar (a A descarta a nota). Nos programas INPUT,
  que não desligam interrupções, o risco é baixo; aparece se o usuário
  carregar algo antes que deixe a máquina nesse estado.
- **Scroll e última linha.** No original, a rolagem pode deixar lixo na
  última linha da tela de texto. Cosmético.
- **Cassete sem validação/timeout.** Fita errada ou ausente no original
  pode esperar para sempre ou carregar lixo sobre a memória; confira o
  nome e a posição da fita antes do `LOAD`, e tenha a fita de reserva.
- **`WIDTH`, `VTAB`, `SLOW`:** nenhum fonte usa `WIDTH`/`VTAB`/`SLOW`
  (conferido), então as correções deles não afetam o conjunto.

O hook `JOB` antigo (rotina de `INKEY$` do Ensjo) não é usado pelos
fontes — a leitura é toda por `PEEK(283)`/`PEEK(285)`, que existem nas
duas ROMs nos mesmos endereços; e na ROM A ele é incompatível e deve ser
removido, pois a função `INKEY$` da ROM faz o papel sem hook.

## 9. Tokenização: por que a fita da ROM A não serve

O BASIC guarda o programa na fita **tokenizado**: cada palavra-chave
vira um byte. Os 96 tokens originais são os mesmos nas duas ROMs, mas
os 16 novos (`$E0`–`$EF`: `CIRCLE`, `BEEP`, `NOBEEP`, `GR6`,
`COLOR2`, `HGR2`, `CLEAR2`, `TSAVE`, `INKEY$`, `KILL`, `RENAME`,
`COPY`, `MOVE`, `INPUT$`, `PUT$`, `FORMAT`) **não existem na ROM
original**. Uma fita gravada
com eles, carregada no original, até entra na memória, mas o `LIST`
mostra lixo no lugar dos comandos novos e a execução dá erro ao chegar
neles. Não adianta carregar e corrigir na tela: o texto original das
palavras se perdeu na tokenização.

O caminho é sempre partir do **fonte texto** (o `.bas` de cada programa,
que acompanha o conjunto) já convertido pelos capítulos anteriores, e
gerar uma fita nova só com comandos originais. Três jeitos:

1. **Na própria máquina original:** digite ou transfira o programa
   convertido e grave com `SAVE nome` (nome alfanumérico de até 5
   caracteres; RECORD+PLAY antes do RETURN, esperar o `OK`). A ROM
   original tokeniza só com os 96 tokens dela — se sobrar algum comando
   novo no texto, ele não tokeniza e o erro aparece na digitação, o que
   serve de conferência.
2. **Com o MC 1000 WAV-BASIC** (aplicativo Windows do conjunto): ele
   converte TXT → WAV tokenizando pela tabela da ROM A (96 originais
   + 16 novos) e avisa quando encontra comando novo. Com o fonte já
   convertido — só comandos originais — o WAV gerado usa apenas tokens
   originais e carrega no hardware de fábrica com `LOAD nome`. Se o
   aviso de comando novo aparecer, ainda sobrou algo para converter.
3. **Em emulador com a ROM original:** carregue o fonte convertido,
   rode, confira a tela e grave o WAV/`SAVE` a partir daí.

Nos três casos, o nome de fita continua o mesmo de até 5 caracteres já
usado no conjunto (`SENHA`, `DISCO`, `DADOS`, `VIDEO` etc.) — o `LOAD`
compara só os 5 primeiros caracteres.

## 10. Passo a passo prático, programa a programa

1. **Identifique** os comandos exclusivos no fonte: busque no `.bas` por
   `GR6`, `COLOR2`, `CIRCLE`, `HGR2`, `BEEP`, `NOBEEP` (a tabela do
   capítulo 11 já diz o que cada programa usa).
2. **Apague** `BEEP`/`NOBEEP` (capítulo 7), cuidando dos dois-pontos.
3. Se houver `GR6`, **escolha a rota** (`GR` ou `HGR`, capítulo 3) e
   reescale as coordenadas: y÷3 na rota `GR`, x×2 na rota `HGR`.
   Não esqueça variáveis de posição, laços de preenchimento, `DRAW`
   relativo e limites de comparação (`IF Y>191` vira `IF Y>63`).
4. Troque `COLOR2=` por `COLOR=` e ajuste a paleta se precisar
   (capítulo 4). Troque `HGR2` por `HGR` (capítulo 5).
5. Troque cada `CIRCLE x,y,r` por `CX=x:CY=y:CR=r:GOSUB 9000` e cole a
   sub-rotina do capítulo 6 num bloco de linhas livre, definindo
   `KX`, `KY`, `MX`, `MY` na abertura do programa.
6. Compense o `ESC =` (linha −1) se a tela de texto ficar deslocada
   (capítulo 8) e confira diagonais terminando em x=255 na rota `HGR`.
7. **Teste** no emulador com a ROM original (não a A): rode o programa
   inteiro, passe por todas as telas e jogue uma partida. Erro
   `?PI ERRO` em `PLOT` quase sempre é coordenada fora da faixa nova.
8. **Grave a fita nova** por um dos jeitos do capítulo 9, com o nome de
   até 5 caracteres, e confira carregando de volta na máquina original
   (`LOAD nome`, `RUN`).

## 11. Os 43 programas: comandos exclusivos e grau de trabalho

Graus: **A** já roda no original · **B** só apagar `BEEP`/`NOBEEP` ·
**C** redesenhar a tela `GR6` em `GR`/`HGR` · **D** idem + rotina de
círculo · **E** mostruário de modos (redesenho com ajuste de textos).
Levantamento feito nos fontes `.bas` do conjunto.

| Programa | Comandos exclusivos | Grau |
|---|---|---|
| adivinhacao-de-palavras | BEEP, NOBEEP | B — só apagar o bip |
| adivinhacao | — | A — já roda no original |
| agenda-eletronica | BEEP, NOBEEP | B — só apagar o bip |
| ampliador-grafico | GR6, COLOR2, BEEP, NOBEEP | C — redesenhar em GR/HGR |
| apontar-fogo | GR6, COLOR2, CIRCLE | D — GR6 + rotina de círculo |
| aranha-marciana | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| assistente-de-arte | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| assistente-para-o-dos | BEEP, NOBEEP | B — só apagar o bip |
| ataque-extraterrestre | GR6, COLOR2, CIRCLE | D — GR6 + rotina de círculo |
| bandido-de-um-braco-so | BEEP, NOBEEP | B — só apagar o bip |
| blocos-graficos | GR6, COLOR2, BEEP | C — redesenhar em GR/HGR |
| campo-minado | — | A — já roda no original |
| carteado | BEEP, NOBEEP | B — só apagar o bip |
| consulta-aos-astros | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| conversoes-no-computador | BEEP, NOBEEP | B — só apagar o bip |
| dados-vao-rolar | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| desenho-arquitetonico | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| editor-de-discos | BEEP, NOBEEP | B — só apagar o bip |
| editor-de-textos | BEEP, NOBEEP | B — só apagar o bip |
| editor-musical | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| escreva-cartas | — | A — já roda no original |
| indexador-de-programas | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| jogo-da-cobra | BEEP, NOBEEP | B — só apagar o bip |
| jogo-da-senha | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| jogo-da-vida | GR6, COLOR2, BEEP, NOBEEP | C — redesenhar em GR/HGR |
| jogo-de-aventura | BEEP | B — só apagar o bip |
| jogos-de-guerra | BEEP, NOBEEP | B — só apagar o bip |
| labirinto | — | A — já roda no original |
| modulo-lunar | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| organizacao-de-projetos | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| organize-colecoes | — | A — já roda no original |
| otelo | BEEP, NOBEEP | B — só apagar o bip |
| papel-pedra-tesoura | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| pintor-aloprado | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| planilha-eletronica | BEEP, NOBEEP | B — só apagar o bip |
| ponha-ordem-contas | — | A — já roda no original |
| professor-datilografia | BEEP, NOBEEP | B — só apagar o bip |
| raposa-e-os-gansos | BEEP, NOBEEP | B — só apagar o bip |
| reuna-dados-graficos | GR6, COLOR2 | C — redesenhar em GR/HGR |
| serra-pelada | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| simulador-de-voo | GR6, COLOR2, CIRCLE, BEEP, NOBEEP | D — GR6 + rotina de círculo |
| teste-do-video | GR6, COLOR2, CIRCLE, BEEP, NOBEEP, HGR2 | E — redesenho (mostruário de modos) |
| tiro-ao-pato | GR6, COLOR2, CIRCLE | D — GR6 + rotina de círculo |

Totais: 6 de grau A, 15 de grau B, 4 de grau C, 17 de grau D e 1 de
grau E. Ou seja: **21 dos 43** ficam prontos só apagando o bip (ou sem
tocar em nada), e 22 pedem o redesenho gráfico dos capítulos 3 a 6.

## 12. Ressalvas honestas

- **Não há equivalente fiel do `GR6`.** Quatro cores em 128×192 não
  existe no BASIC original: ou se perde 2/3 da altura (rota `GR`), ou
  se perdem as cores (rota `HGR`). Telas desenhadas com detalhe fino
  vertical — rostos, mapas, a roda do zodíaco — vão sair visivelmente
  mais pobres numa rota ou na outra. O jogo continua o mesmo; a
  apresentação, não.
- **A paleta 2 não volta.** Buff/ciano/magenta/laranja viram
  verde/amarelo/azul/vermelho. Em monitor colorido da época, o fundo
  verde da paleta 1 domina a tela — é o visual original do MC-1000.
- **Círculo em BASIC é lento.** A sub-rotina do capítulo 6 resolve, mas
  aberturas com muitos círculos grandes levam segundos a mais que o
  `CIRCLE` da ROM A. Onde der, pré-desenhe ou reduza.
- **O bip de tecla volta e não desliga.** Nos 31 programas que usavam
  `NOBEEP`, digitar volta a bipar. Sem conserto no original.
- **Defeitos corrigidos voltam** (capítulo 8): tecla segurada congela,
  `ESC =` desce uma linha, diagonal até x=255 trava, `INPUT` inválido
  derruba o programa, fita errada pode travar a carga. Nada disso é
  culpa da conversão — é a máquina de fábrica sendo ela mesma.
- **Facilidades a favor:** nenhum programa usa `CLEAR2`, `COLUMN`,
  `TSAVE`, `INKEY$`, `INPUT$`/`PUT$` nem inteiros `AB%`/`AB!`; a lógica, os textos, o som
  (`SOUND`/`TEMPO`/`CHR$(7)`) e a leitura de teclado por
  `PEEK(283)`/`PEEK(285)` são idênticos nas duas ROMs. Convertida a
  parte gráfica e apagado o bip, o programa é o mesmo.

---

*Manual de conversão dos programas do conjunto MC 1000 - BASIC by INPUT
(ROM A) para o CCE MC-1000 original. Semântica dos comandos conferida
no `manual-basic-rom-a.md` (capítulos 11 e 12, apêndices B, C e D); levantamento de comandos feito nos 43 fontes do conjunto.*

Preparado por Marcelo Coelho Silva.
