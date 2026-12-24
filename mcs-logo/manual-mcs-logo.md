# MCS LOGO

## Manual de uso para o CCE MC-1000 — ROMs B e C

Preparado por Marcelo Coelho Silva.

---

O MCS LOGO é uma linguagem de programação em português para o MC-1000
equipado com a ROM B (expansão PL48) ou com a ROM C (expansão PEN1000).
Ele mora em páginas próprias da memória flash de 512 KiB dessas expansões
e convive com o BASIC: você entra no Logo a partir do BASIC, trabalha,
e volta ao BASIC quando quiser, sem desligar a máquina.

A linhagem é declarada: o MCS LOGO retoma o espírito do HOT-LOGO, o
cartucho brasileiro de Logo em português lançado pela Sharp/Epcom para
o MSX em 1986, e a cobertura ampla de comandos do MSX-Logo da Philips,
desenvolvido pela LCSI (Logo Computer Systems Inc.). Os nomes em
português seguem, quando existem, os do HOT-LOGO e os já consagrados
pelo ensino de Logo no Brasil. Este manual foi escrito para o
MC-1000: a tela, as cores, a memória e o pendrive são os desta máquina,
não os do MSX.

### Como ler este manual

- Os comandos aparecem em **MAIÚSCULAS e sem acento**: `PARAFRENTE`,
  `PARATRAS`, `SENAO`, `DIRECAO`. É assim que se digitam.
- O sinal `?` é o prompt do Logo: ele aparece na tela quando o Logo
  está esperando uma ordem sua. Não digite o `?`.
- Depois de digitar uma linha, aperte **RETURN** para o Logo executar.
- Um comando marcado com **ᵖ** tem nome ou sintaxe **propostos** para
  esta versão do MCS LOGO. Ele faz parte do conjunto descrito aqui,
  mas o nome pode ser ajustado antes da publicação definitiva. Os
  comandos sem a marca têm nome confirmado no HOT-LOGO, consagrado no
  Logo brasileiro ou traduzido diretamente da primitiva correspondente
  do MSX-Logo.
- *Entrada* é o valor que um comando recebe: em `PARAFRENTE 50`, o
  número 50 é a entrada. Alguns comandos **devolvem** um valor, que
  pode servir de entrada para outro: em `ESCREVA RAIZQ 81`, o `RAIZQ`
  devolve 9 e o `ESCREVA` mostra o 9.
- `:NOME` é o valor da variável chamada NOME. `"NOME` é a palavra
  NOME, ela mesma. `[ ... ]` é uma lista. Números não levam aspas e o
  decimal usa ponto, como no BASIC: `3.14`.

---

## 1. Entrar e sair

### Entrar: o comando LOGO no BASIC

No BASIC da ROM B ou da ROM C, digite:

```
LOGO
```

A tela muda para o ambiente do Logo: a maior parte é a área de
desenho, com a tartaruga no centro, e no rodapé ficam as linhas de
diálogo, onde você digita e onde o Logo responde. A tela de abertura
mostra a quantidade de RAM identificada na máquina e quantos bytes
livres a área de trabalho do Logo tem naquela entrada.

`LOGO` também pode aparecer dentro de um programa BASIC: ao sair do
Logo, a execução do programa continua logo depois dele.

Duas coisas acontecem na entrada e vale saber:

- Arquivos abertos pelos canais `PR#3`/`PR#4` do BASIC são fechados
  ao entrar no Logo. Feche ou grave o que estiver aberto antes.
- Se a memória livre entre o programa BASIC e a pilha for menor que
  2 KiB, a entrada é recusada com uma mensagem e você volta ao BASIC
  sem que nada seja alterado. Nesse caso, encurte o programa BASIC
  residente ou limpe as variáveis dele e tente de novo.

### Sair: o comando BASIC

No prompt do Logo, digite:

```
BASIC ᵖ
```

Você volta ao BASIC com a tela de texto limpa. O programa, as
variáveis e as strings do BASIC são preservados: sair do Logo não
apaga o trabalho que estava no BASIC.

Antes de sair, grave o seu trabalho do Logo no pendrive com `GUARDE`
(capítulo 14). Não conte com os procedimentos do Logo continuarem na
memória depois de sair e reentrar: o caminho seguro é gravar e
recarregar com `CARREGUE`.

### Interromper um programa

Se um programa do Logo entrar em laço sem fim ou demorar demais,
aperte **CTRL+C**: a execução para e o prompt `?` volta, sem apagar
procedimentos nem variáveis. Dentro de um procedimento, o comando
`PARE` ᵖ encerra só aquele procedimento, e `SAIA` ᵖ abandona tudo e
volta ao prompt.

---

## 2. A memória: 16, 32 ou 48 KiB de RAM

O MCS LOGO identifica quanta RAM a máquina tem — 16, 32 ou 48 KiB
(uma máquina com 64 KiB internos é tratada como 48 KiB) — e usa o
espaço livre como **área de trabalho**: é lá que ficam os seus
procedimentos, variáveis e listas.

O que muda com a RAM:

| RAM | O que esperar |
|---|---|
| 16 KiB | O Logo funciona inteiro, mas a área de trabalho é pequena, ainda mais se houver um programa BASIC grande residente. Procedimentos curtos e listas modestas. Ao abrir o editor ou uma listagem em tela cheia, o desenho é guardado na área de trabalho quando cabe; se não couber, o editor sobrepõe o desenho e avisa. |
| 32 KiB | Folga confortável para programas de desenho, jogos simples e listas de tamanho médio. |
| 48 KiB | A maior área de trabalho: procedimentos longos, recursão profunda e listas grandes sem aperto. |

O que **não** muda com a RAM:

- São sempre **30 atores** (tartarugas) numerados de 0 a 29, e
  **60 figuras** numeradas de 0 a 59.
- O conjunto de comandos é o mesmo nas ROMs B e C e em qualquer RAM.
- O pendrive funciona nas duas ROMs, B e C.

Para saber quanto espaço resta na área de trabalho, use `ESPACO`:

```
?ESCREVA ESPACO
```

Se a área de trabalho encher, o Logo avisa com uma mensagem e indica
a saída: apague procedimentos ou variáveis que não usa mais (`APAGUE`,
`APAGUENOME` ᵖ) ou grave o trabalho com `GUARDE` e limpe a área.

---

## 3. A tela, as cores e as coordenadas

### Os dois modos de vídeo

O modo principal é o **CG6: 128×192 pontos, 4 cores**. A área de
desenho ocupa a parte de cima da tela e o diálogo com você fica em
6 linhas próprias no rodapé, com 32 colunas de texto. É nesse modo
que a tartaruga desenha colorido.

Existe um modo alternativo monocromático, o **RG6: 256×192 pontos**,
com o dobro de resolução horizontal e diálogo de 64 colunas, útil
para desenhos de linha fina e para listagens longas. A troca é pelo
comando `MODO` ᵖ:

```
?MODO "RG6
?MODO "CG6
```

Trocar de modo limpa a tela de desenho. Os procedimentos e variáveis
não são afetados.

### Cores

No CG6 há 4 cores, numeradas de 0 a 3, nesta ordem da paleta:
**0 verde, 1 amarelo, 2 azul, 3 vermelho**. O fundo começa no
índice 0. Os comandos de cor recebem um número; número fora da faixa
é reduzido módulo a faixa (por exemplo, `MUDECL 6` equivale a
`MUDECL 2`).

- `MUDECL cor` — cor do lápis, isto é, do traço que a tartaruga deixa.
- `MUDECF cor` — cor do fundo; trocar o fundo preenche a tela com a
  nova cor.
- `MUDECA cor` ᵖ — cor do ator (da figura da tartaruga).
- `MUDECP cor` — cor de preenchimento usada pelo `PINTE`.

No RG6, monocromático, os comandos de cor continuam aceitos, mas o
desenho aparece numa cor só.

### Coordenadas e direção

A tartaruga vive num plano com **origem no centro da tela**: a
coordenada x cresce para a direita e a y cresce para cima. A posição
`[0 0]` é o centro. `POSICAO` devolve a posição atual como lista
`[x y]`; `COORDX` e `COORDY` devolvem cada coordenada separada.

A **direção** é medida em graus, com **0 apontando para cima**
(norte) e crescendo no sentido horário: 90 aponta para a direita,
180 para baixo, 270 para a esquerda. `DIRECAO` devolve a direção
atual; `MUDED` ᵖ fixa uma direção absoluta.

Por padrão, quem sai por um lado da tela **reentra pelo lado
oposto** (modo `ENVOLVA`): a tartaruga não se perde. Com `JANELA`, a
tela passa a ser uma janela sobre uma área maior e a tartaruga pode
sair de vista, continuando a desenhar fora dela. Trocar entre
`ENVOLVA` e `JANELA` limpa a tela.

Como o ponto do MC-1000 não é quadrado, existe `MUDEPROPORCAO` para
ajustar a razão entre o passo horizontal e o vertical, de modo que um
quadrado desenhado pareça quadrado. O valor padrão já vem calibrado;
mexa só se quiser deformar o desenho de propósito. `PROPORCAO`
devolve o valor atual.

---

## 4. Primeiros comandos: a tartaruga anda e desenha

Ao entrar no Logo, só o ator 0 está visível e selecionado, no centro
da tela, apontando para cima, com o lápis abaixado: por onde ele
anda, deixa traço. Experimente, uma linha de cada vez:

```
?PARAFRENTE 50
?PARADIREITA 90
?PARAFRENTE 50
```

A tartaruga subiu 50 passos desenhando, virou 90 graus para a direita
e andou mais 50. Continue o quadrado:

```
?PARADIREITA 90
?PARAFRENTE 50
?PARADIREITA 90
?PARAFRENTE 50
```

Para apagar o desenho e recomeçar do centro, `TAT`:

```
?TAT
```

`TAT` apaga o desenho, volta ao centro, direção 0 (para cima) e lápis
abaixado. Já `LIMPE` apaga só o desenho, sem mover a tartaruga.

### O lápis: desenhar, não desenhar, apagar

- `USELAPIS` — lápis abaixado: anda desenhando.
- `USENADA` — lápis levantado: anda sem desenhar.
- `USEBORRACHA` — borracha: apaga o traço por onde passa.
- `USEINVERSO` ᵖ — caneta inversa: desenha onde está vazio e apaga
  onde já há traço; passar duas vezes pelo mesmo caminho desfaz.

Vários comandos podem ir na mesma linha, separados por espaço:

```
?USENADA PARAFRENTE 40 USELAPIS PARAFRENTE 40
```

A tartaruga anda 40 sem desenhar e depois 40 desenhando.

### Abreviações

Os comandos de movimento mais usados têm forma curta ᵖ, para digitar
rápido:

| Abreviação | Comando |
|---|---|
| `PF` | `PARAFRENTE` |
| `PT` | `PARATRAS` |
| `PD` | `PARADIREITA` |
| `PE` | `PARAESQUERDA` |
| `UN` | `USENADA` |
| `UL` | `USELAPIS` |
| `UB` | `USEBORRACHA` |
| `PC` | `PARACENTRO` |
| `MT` | `MOSTRETARTARUGA` ᵖ |
| `ET` | `ESCONDETARTARUGA` ᵖ |

`TAT` já é curto por natureza. As abreviações valem em qualquer lugar
onde o comando inteiro vale, inclusive dentro de procedimentos.

### O helicóptero

Este é o exemplo clássico do HOT-LOGO, publicado na revista INPUT em
1986, e funciona no MCS LOGO tal como está. A tartaruga vira um
helicóptero (figura 7), levanta o lápis para voar sem desenhar, e faz
um passeio com pausas:

```
?MUDEFIG 7
?USENADA
?PARAFRENTE 20
?ESPERE 300
?PARADIREITA 90
?PARAFRENTE 90
?ESPERE 300
?PARATRAS 30
?PARADIREITA 90
?PARAFRENTE 50
```

Linha a linha:

- `MUDEFIG 7` — o ator adota a figura 7, o helicóptero. As figuras
  fixas de 0 a 9 não giram com as viradas: o helicóptero continua
  "de pé" mesmo andando de lado.
- `USENADA` — levanta o lápis: o voo não deixa traço.
- `PARAFRENTE 20` — sobe 20 passos.
- `ESPERE 300` — pausa. O `ESPERE` conta em **quinquagésimos de
  segundo**: `ESPERE 50` é 1 segundo, `ESPERE 300` são 6 segundos.
- `PARADIREITA 90` e `PARAFRENTE 90` — vira para a direita e voa 90
  passos. Se sair pela borda, reentra pelo lado oposto (modo
  `ENVOLVA`, o padrão).
- `ESPERE 300` — outra pausa de 6 segundos.
- `PARATRAS 30` — recua 30 passos, sem virar.
- `PARADIREITA 90` e `PARAFRENTE 50` — vira para baixo e desce 50.

Para voltar à tartaruga comum e ao centro: `TAT` redesenha a cena do
zero (a figura volta a ser a tartaruga quando você mandar
`MUDEFIG` numa figura de tartaruga, de 36 a 59 — veja o capítulo 10).

### Repetir sem digitar de novo: REPITA

O quadrado do começo da seção pode ser uma linha só:

```
?REPITA 4 [PARAFRENTE 50 PARADIREITA 90]
```

`REPITA numero [lista]` executa a lista o número de vezes indicado.
Trocando os números, nascem outras figuras:

```
?REPITA 3 [PARAFRENTE 60 PARADIREITA 120]
?REPITA 36 [PARAFRENTE 10 PARADIREITA 10]
```

Um triângulo e um círculo aproximado de 36 lados. Experimente
`REPITA 5 [PARAFRENTE 70 PARADIREITA 144]` para a estrela de cinco
pontas.


---

## 5. Procedimentos: ensinar palavras novas ao Logo

Um **procedimento** é um comando novo, definido por você, feito de
comandos que o Logo já conhece. Define-se com `APRENDA` e `FIM`:

```
?APRENDA QUADRADO
```

O editor de procedimentos abre com o título `APRENDA QUADRADO` já
escrito. Complete o corpo e feche com `FIM`:

```
APRENDA QUADRADO
REPITA 4 [PARAFRENTE 50 PARADIREITA 90]
FIM
```

Aperte **ESC** para gravar e voltar ao prompt. A partir daí,
`QUADRADO` é um comando como outro qualquer:

```
?QUADRADO
?PARADIREITA 45 QUADRADO
```

Se desistir no meio da edição, **CTRL+STOP** abandona sem gravar. O
que estiver no editor fora de um procedimento (linhas soltas) é
executado ao gravar com ESC, como se tivesse sido digitado no prompt.

### Parâmetros: procedimentos que recebem entradas

Um procedimento pode receber entradas, como os comandos primitivos.
Os parâmetros são escritos no título, com dois-pontos:

```
APRENDA QUADRADO :LADO
REPITA 4 [PARAFRENTE :LADO PARADIREITA 90]
FIM
```

Agora `QUADRADO 30` desenha um quadrado de lado 30 e `QUADRADO 80`,
um de lado 80. Dentro do procedimento, `:LADO` vale o que foi passado
na chamada. Pode haver vários parâmetros:

```
APRENDA RETANGULO :BASE :ALTURA
REPITA 2 [PARAFRENTE :ALTURA PARADIREITA 90 PARAFRENTE :BASE PARADIREITA 90]
FIM
```

`RETANGULO 80 40` desenha um retângulo de base 80 e altura 40.

Procedimentos chamam procedimentos:

```
APRENDA FLOR
REPITA 8 [QUADRADO 40 PARADIREITA 45]
FIM
```

### Recursão: o procedimento que chama a si mesmo

Um procedimento pode chamar a si mesmo. Com uma condição de parada,
isso desenha espirais, árvores e fractais com pouquíssimas linhas:

```
APRENDA ESPIRAL :LADO
SE :LADO > 100 [PARE]
PARAFRENTE :LADO PARADIREITA 90
ESPIRAL :LADO + 5
FIM
```

`ESPIRAL 5` desenha uma espiral quadrada crescente, até o lado passar
de 100. O `SE ... [PARE]` é a condição de parada: sem ela, a recursão
não termina e só o CTRL+C salva.

Um procedimento também pode **devolver um valor**, virando uma
operação como o `RAIZQ`. Quem devolve é o `RETORNE` ᵖ:

```
APRENDA FATORIAL :N
SE :N = 0 [RETORNE 1]
RETORNE :N * FATORIAL :N - 1
FIM
```

```
?ESCREVA FATORIAL 5
120
```

### Ver, editar e apagar procedimentos

- `LISTETITULOS` ᵖ — mostra os títulos (nome e parâmetros) de todos
  os procedimentos da área de trabalho.
- `LISTE "QUADRADO` ᵖ — mostra o texto de um procedimento.
  `LISTEPROCS` ᵖ mostra todos.
- `EDITE "QUADRADO` — abre o editor com o procedimento, para corrigir
  ou ampliar. `EDITE [QUADRADO FLOR]` abre vários de uma vez.
- `APAGUE "QUADRADO` — apaga o procedimento da área de trabalho.
  `APAGUEPROCS` ᵖ apaga todos.
- `DEFINIDO? "QUADRADO` — devolve `CERTO` se o procedimento existe.

Redefinir um procedimento com `APRENDA` de mesmo nome substitui a
definição anterior.

---

## 6. Variáveis

Uma **variável** guarda um valor sob um nome. Cria-se e muda-se com
`ATRIBUA`, e lê-se com dois-pontos:

```
?ATRIBUA "LADO 50
?PARAFRENTE :LADO
?ATRIBUA "LADO :LADO + 10
?ESCREVA :LADO
60
```

Repare nas aspas: `ATRIBUA "LADO 50` usa a **palavra** LADO (o nome),
e `:LADO` usa o **valor** guardado. Esquecer as aspas ou os
dois-pontos é o erro mais comum de quem começa — o Logo avisa em
português o que faltou.

Variáveis criadas com `ATRIBUA` são globais: valem em qualquer
procedimento. Os parâmetros de um procedimento, ao contrário, valem
só durante aquela chamada e não mexem numa variável global de mesmo
nome.

Outros comandos de variáveis:

- `COISA "LADO` — o valor da variável de nome dado; útil quando o
  nome vem calculado, por exemplo `COISA PALAVRA "LADO 1`.
- `NOMEADO? "LADO` ᵖ — `CERTO` se a variável existe.
- `LISTENOMES` ᵖ — mostra as variáveis e seus valores.
  `EDITENOMES` abre o editor com as variáveis, para ajustar valores.
- `APAGUENOME "LADO` ᵖ — apaga uma variável. `APAGUENOMES` ᵖ apaga
  todas.

---

## 7. Decisões e repetições

### SE e SENAO

`SE condicao [lista]` executa a lista só se a condição for `CERTO`.
Com a cláusula `SENAO` ᵖ, há um caminho para o caso contrário:

```
?SE :X > 10 [ESCREVA "GRANDE] SENAO [ESCREVA "PEQUENO]
```

As comparações são `=`, `<`, `>`, e também `<=`, `>=` e `<>`
(diferente) ᵖ. Os valores-verdade chamam-se `CERTO` e `FALSO`, e
combinam-se com `E`, `OU` e `NAO`:

```
?SE E :X > 0 :X < 10 [ESCREVA "DENTRO]
?SE OU :X < 0 :X > 10 [ESCREVA "FORA]
?SE NAO VISIVEL? [MOSTRETARTARUGA]
```

Com parênteses, `E` e `OU` aceitam mais de duas condições:
`(E :A :B :C)`.

### REPITA e ENQUANTO

`REPITA numero [lista]` repete um número fixo de vezes (capítulo 4).
`ENQUANTO [condicao] [lista]` ᵖ repete enquanto a condição for
`CERTO`, testando antes de cada volta:

```
?ENQUANTO [COORDX < 40] [PARAFRENTE 5 PARADIREITA 90 PARAFRENTE 5 PARAESQUERDA 90]
```

Cuidado com o laço que nunca termina: se a condição nunca virar
`FALSO`, só o CTRL+C interrompe.

### EXECUTE

`EXECUTE lista` executa uma lista como se fosse uma linha de comandos.
É a ponte entre listas (capítulo 9) e programas: um procedimento pode
montar uma lista de ordens e mandá-la executar.

```
?EXECUTE [PARAFRENTE 50 PARADIREITA 90]
```

---

## 8. Números e matemática

Os operadores entre valores são `+  -  *  /  =  <  >`, com parênteses
para agrupar e menos unário para negar. A multiplicação e a divisão
vêm antes da soma e da subtração:

```
?ESCREVA 3 * (5 + 2)
21
?ESCREVA 10 - 2 * 3
4
```

Os números têm parte fracionária com ponto (`3.14`) e faixa de
aproximadamente ±32767. Dentro dessa faixa, as contas são exatas até
a quinta casa decimal, aproximadamente.

Operações matemáticas:

- `SOMA`, `DIFERENCA`, `PRODUTO`, `QUOCIENTE` — as quatro operações
  em forma de comando: `ESCREVA SOMA 6 4` mostra 10. `SOMA` e
  `PRODUTO` aceitam mais entradas entre parênteses: `(SOMA 1 2 3)`.
- `RESTO a b` — resto da divisão inteira: `RESTO 10 3` é 1.
- `RAIZQ numero` — raiz quadrada: `RAIZQ 81` é 9.
- `SENO graus` e `COSSENO graus` — seno e cosseno com o ângulo em
  **graus** (não radianos): `SENO 30` é 0.5.
- `ARCTANG numero` ᵖ — arco-tangente, devolvendo graus entre −90 e 90.
- `INTEIRO numero` — trunca para inteiro: `INTEIRO 3.9` é 3.
- `ARREDONDE numero` — inteiro mais próximo: `ARREDONDE 3.7` é 4.
- `ABS numero` ᵖ — valor absoluto: `ABS -5` é 5.
- `ALEATORIO numero` ᵖ — inteiro ao acaso de 0 até numero−1:
  `ALEATORIO 10` devolve um valor de 0 a 9. É a base de jogos e de
  desenhos imprevisíveis:

```
?REPITA 20 [MUDED ALEATORIO 360 PARAFRENTE 20]
```

- `SEMENTE numero` ᵖ — fixa a semente do `ALEATORIO`, para a sequência
  de sorteios se repetir igual a cada execução (útil para testar um
  jogo): `SEMENTE 7` e os sorteios seguintes são sempre os mesmos.

Dividir por zero ou pedir a raiz de número negativo gera mensagem de
erro em português e volta ao prompt, sem apagar nada.

---

## 9. Palavras e listas

Além de números, o Logo trabalha com **palavras** e **listas**:

- Palavra: `"GATO` — uma sequência de caracteres sem espaço.
- Lista: `[GATO CAO PEIXE]` — elementos entre colchetes, que podem
  ser palavras, números ou outras listas: `[OLA [MUNDO CRUEL]]`.

Comandos para desmontar e montar:

```
?ESCREVA PRIMEIRO [GATO CAO]
GATO
?ESCREVA SEMPRIMEIRO [GATO CAO]
CAO
?ESCREVA ULTIMO [GATO CAO]
CAO
?ESCREVA ELEMENTO 2 [GATO CAO]
CAO
?ESCREVA CONTA [GATO CAO PEIXE]
3
?ESCREVA JUNTE [BOM] [DIA]
BOM DIA
?MOSTRE LISTA "GATO [CAO]
[GATO [CAO]]
?ESCREVA PALAVRA "PORTA "MALAS
PORTAMALAS
```

- `PRIMEIRO`, `ULTIMO` — primeiro/último elemento da lista, ou
  primeira/última letra da palavra.
- `SEMPRIMEIRO`, `SEMULTIMO` ᵖ — a lista (ou palavra) sem o primeiro
  ou sem o último elemento.
- `ELEMENTO numero objeto` — o elemento da posição indicada, contando
  a partir de 1.
- `CONTA objeto` — quantos elementos (ou letras) há.
- `JUNTE a b` ᵖ — junta tudo numa lista só, desfazendo os colchetes
  internos. Entre parênteses aceita mais entradas.
- `LISTA a b` — lista com as entradas como elementos, sem desfazer
  nada.
- `PALAVRA a b` — cola palavras numa só, sem espaço.
- `PONHAPRIMEIRO objeto lista` ᵖ e `PONHAULTIMO objeto lista` ᵖ —
  devolvem a lista com o objeto acrescentado no começo ou no fim.

Perguntas sobre objetos, sempre devolvendo `CERTO` ou `FALSO`:
`VAZIO?`, `LISTA?`, `PALAVRA?`, `NUMERO?` e `IGUAL? a b` (o mesmo que
`a = b`). E a conversão entre caractere e código: `ASCII "A` devolve
o código da letra, `CARACTERE 65` devolve a letra do código.

Um uso clássico: guardar ordens numa lista e executá-las, ou montar
frases por sorteio:

```
APRENDA SORTEIO
ESCREVA ELEMENTO 1 + ALEATORIO 3 [PEDRA PAPEL TESOURA]
FIM
```

---

## 10. Texto: escrever e ler

- `ESCREVA objeto` — escreve o objeto na área de diálogo e pula de
  linha. Lista sai sem colchetes: `ESCREVA [OLA MUNDO]` mostra
  `OLA MUNDO`. Entre parênteses, escreve várias coisas separadas por
  espaço: `(ESCREVA "UM "DOIS)`.
- `MOSTRE objeto` — escreve com os colchetes, mostrando a estrutura:
  `MOSTRE [OLA [MUNDO]]` mostra `[OLA [MUNDO]]`. É o comando de
  conferir listas.
- `DIGA objeto` ᵖ — escreve **sem** pular de linha, para montar uma
  frase aos poucos.
- `ROTULE [texto]` — escreve o texto **na tela de desenho**, na
  posição e na direção do ator: serve para assinar o desenho ou
  rotular uma figura.

```
?USENADA MUDEXY -40 -80 ROTULE [MC-1000]
```

Leitura do teclado:

- `LEIATECLA` ᵖ — espera uma tecla e devolve o caractere dela.
- `TECLA?` — `CERTO` se há uma tecla apertada esperando leitura; com
  ele um jogo pergunta pelo teclado sem travar:

```
?SE TECLA? [ESCREVA LEIATECLA]
```

- `LEIALISTA` — lê uma linha inteira e devolve como lista de palavras:

```
?ESCREVA [COMO VOCE SE CHAMA?]
?ATRIBUA "RESPOSTA LEIALISTA
?ESCREVA JUNTE [OLA] :RESPOSTA
```

O cursor da área de diálogo pode ser posicionado com
`MUDECURSOR [coluna linha]` ᵖ, e `CURSOR` devolve a posição atual
como lista. `LIMPETEXTO` ᵖ apaga só a área de diálogo, sem tocar no
desenho; `LIMPETUDO` ᵖ apaga texto e desenho e devolve os atores ao
centro, parados, direção 0 e lápis abaixado.


---

## 11. Figuras e atores: mais de uma tartaruga

### As 60 figuras

Cada ator tem uma **figura**, numerada de 0 a 59, trocada com
`MUDEFIG numero`:

| Figuras | O que são |
|---|---|
| 0 | círculo |
| 1 | coração |
| 2 | gato |
| 3 | cachorro |
| 4 | caminhão |
| 5 | foguete |
| 6 | tijolo |
| 7 | helicóptero |
| 8 | locomotiva |
| 9 | vagão |
| 10–35 | figuras programáveis por você, no editor `EDFIG` |
| 36–59 | tartarugas em vários ângulos e posições |

As figuras fixas de 0 a 9 não mudam de orientação quando o ator vira
(o helicóptero do capítulo 4 voa "de pé"). As tartarugas de 36 a 59
são as que acompanham a direção: ao virar com `PARADIREITA` ou
`PARAESQUERDA`, o Logo escolhe a figura do ângulo correspondente.
`FIGURA` devolve o número da figura atual do ator.

### Desenhar a própria figura: EDFIG

`EDFIG numero` abre o editor de figuras, uma grade de 16×16 pontos,
para a figura indicada — no uso normal, uma das programáveis, de 10
a 35. As teclas são as do HOT-LOGO:

| Tecla | Efeito |
|---|---|
| Setas | movem o cursor pela grade |
| Espaço | acende ou apaga o ponto sob o cursor |
| CTRL+K | sobrepõe (ou tira) a grade de referência |
| ESC | grava a figura e volta ao Logo |
| CTRL+STOP | cancela, sem gravar |

Depois de gravar, `MUDEFIG 10` veste o ator com a sua figura. Para
aproveitar um desenho pronto como ponto de partida, `COPIEFIG origem
destino` copia uma figura sobre outra: `COPIEFIG 5 13` copia o
foguete para a figura 13, pronta para ser retocada no `EDFIG`.

Uma figura também pode ser guardada como dados: `OBTENHAFIG numero`
devolve uma lista de 32 números que codifica o desenho 16×16 (dois
números por linha), e `PONHAFIG numero lista` impõe à figura o
desenho de uma lista dessas. Assim uma figura viaja dentro de uma
variável ou de um arquivo, junto com o programa que a usa:

```
?ATRIBUA "MEUDESENHO OBTENHAFIG 10
?PONHAFIG 11 :MEUDESENHO
```

### Os 30 atores

Há 30 atores, de 0 a 29, cada um com posição, direção, figura, cor,
estado do lápis e velocidade próprios. Só o ator 0 nasce visível e
selecionado. Os comandos de movimento e de desenho valem para os
atores **selecionados**; as consultas (`POSICAO`, `DIRECAO` etc.)
respondem pelo primeiro selecionado.

- `ESCOLHA ator` ᵖ ou `ESCOLHA [lista]` ᵖ — seleciona quem recebe os
  comandos seguintes: `ESCOLHA [0 1 2]` seleciona três atores de uma
  vez, e todos andam juntos ao próximo `PARAFRENTE`.
- `TODOS` — devolve a lista de todos os atores, de 0 a 29:
  `ESCOLHA TODOS` seleciona a turma inteira.
- `QUEM` — devolve a lista dos atores selecionados.
- `PECA ator [lista]` — manda aquele ator executar a lista, sem mudar
  a seleção atual: `PECA 1 [MOSTRETARTARUGA PARACENTRO]` acorda o
  ator 1 no centro. Também aceita lista de atores:
  `PECA [1 2] [MOSTRETARTARUGA]`.
- `CADA [lista]` — cada ator selecionado executa a lista, um de cada
  vez; é o jeito de consultar cada um individualmente:

```
?ESCOLHA [0 1 2]
?CADA [ESCREVA QUEM]
```

Mostrar e esconder: `MOSTRETARTARUGA` ᵖ (`MT`) torna o ator visível;
`ESCONDETARTARUGA` ᵖ (`ET`) o torna invisível — ele continua
desenhando, só não aparece. `VISIVEL?` diz se o ator está visível.
Esconder a tartaruga no fim é o toque final de um desenho pronto.

Os atores são desenhados por software (o MC-1000 não tem sprite de
hardware como o MSX): os 30 existem para compatibilidade de programa,
mas animar os 30 ao mesmo tempo é mais lento do que animar dois ou
três. Para jogos e animações, poucos atores bem usados rendem mais.

### Velocidade própria

Um ator pode andar sozinho, sem comando de movimento, com velocidade
própria na direção atual:

- `MUDEVEL numero` ᵖ — velocidade do ator, de −128 a 128; 0 é parado
  e número negativo é marcha à ré.
- `MUDEVELX numero` ᵖ e `MUDEVELY numero` ᵖ — componentes horizontal
  e vertical da velocidade.
- `VELOCIDADE`, `VELX`, `VELY` — consultam a velocidade atual.
- `CONGELE` — suspende a velocidade de todos os atores (para uma
  pausa ou para montar a cena); `DESCONGELE` restaura.

```
?MUDEFIG 5
?MUDEVEL 20
?ESPERE 250
?MUDEVEL 0
```

O foguete sobe sozinho por 5 segundos e para. Combinando velocidade
com os demônios do capítulo 12, montam-se animações e jogos.

### Carimbar, pintar, pontuar

- `CARIMBE` — estampa a figura do ator no desenho, como um carimbo;
  o ator pode sair de cima que a estampa fica.
- `PONTO [x y]` — marca um ponto na cor do lápis, sem mover o ator.
- `PINTE` — preenche a área fechada onde o ator está, na cor de
  preenchimento (`MUDECP`). Desenhe um contorno fechado, ponha o ator
  dentro dele e pinte:

```
?REPITA 4 [PARAFRENTE 50 PARADIREITA 90]
?USENADA PARAFRENTE 25 PARADIREITA 90 PARAFRENTE 25
?MUDECP 2 PINTE
```

- `CORABAIXO` ᵖ — a cor do desenho sob a caneta do ator. É o sensor
  dos jogos de labirinto: `SE CORABAIXO = 2 [ESCREVA "ACHOU]`.
- `CORLAPIS` ᵖ, `CORFUNDO`, `CORATOR` ᵖ — as cores atuais do lápis,
  do fundo e do ator.
- `RUMO [x y]` — a direção que aponta do ator para o ponto indicado;
  `MUDED RUMO [50 50]` vira o ator para o ponto [50 50].
- `DISTANCIA [x y]` — a distância do ator ao ponto.
- `MUDEXY x y`, `MUDEPOS [x y]` ᵖ, `MUDEX x`, `MUDEY y` — posição
  absoluta, mantendo a direção. `PARACENTRO` (`PC`) volta ao centro
  [0 0] com direção 0, desenhando no caminho se o lápis estiver
  abaixado.
- `REINICIEGRAFICOS` ᵖ — volta ao estado inicial dos gráficos e apaga
  os demônios.

---

## 12. Demônios: quando algo acontecer

Um **demônio** é uma lista de ordens que o Logo executa sozinho
quando um acontecimento ocorre, mesmo com outro programa rodando. É
o mecanismo de animação e de jogo do Logo clássico.

### QUANDO: demônio de evento

`QUANDO evento [lista]` arma um demônio. Os eventos desta versão:

| Evento | Acontece |
|---|---|
| 0 | cerca de uma vez por segundo |
| 1 | quando uma tecla é apertada |

```
?QUANDO 0 [PARADIREITA 10]
```

A tartaruga passa a virar 10 graus a cada segundo, sozinha, enquanto
você digita outras ordens. Para desarmar, arme com lista vazia:
`QUANDO 0 []`.

Os eventos de botão e de movimento de controle (joystick) do Logo
clássico **não estão nesta versão** — veja o capítulo 16.

### EMCONTATO: demônio de colisão

`EMCONTATO ator1 ator2 [lista]` executa a lista sempre que os dois
atores se encontrarem:

```
?EMCONTATO 0 1 [PARADIREITA 180]
```

O ator 0 rebate ao encostar no ator 1. Lista vazia desarma:
`EMCONTATO 0 1 []`.

### Administrar demônios

- `LISTEDEMONIOS` ᵖ — mostra os demônios ativos e suas listas.
- `APAGUEDEMONIOS` ᵖ — apaga todos de uma vez.
- `REINICIEGRAFICOS` ᵖ também apaga os demônios, junto com o
  reinício dos gráficos.

Demônio esquecido é fonte de comportamento estranho ("a tartaruga
anda sozinha!"). Se algo se mexer sem ordem sua, `LISTEDEMONIOS`
mostra o culpado.

---

## 13. Som

O som sai pelo chip AY-3-8910 do MC-1000, com três canais de tom e um
gerador de ruído. A duração conta em quinquagésimos de segundo, o
mesmo relógio do `ESPERE`.

- `SOM canal frequencia amplitude duracao` — um tom: canal de 0 a 2,
  frequência em hertz, amplitude de 0 a 15, duração em 1/50 s.

```
?SOM 0 440 10 50
```

Um lá de 440 Hz, amplitude 10, por 1 segundo, no canal 0. Uma
melodia é uma sequência de `SOM` com `ESPERE` entre as notas, ou um
procedimento com a lista de frequências.

- `RUIDO tom amplitude duracao` — ruído do AY: tom de 0 a 31,
  amplitude de 0 a 15, duração em 1/50 s. Serve para explosão, vento,
  percussão:

```
?RUIDO 10 12 50
```

---

## 14. O editor e a área de trabalho

O editor de procedimentos é onde `APRENDA` e `EDITE` trabalham: tela
de edição com cursor, o texto do procedimento à vista. As teclas
essenciais:

| Tecla | Efeito |
|---|---|
| Setas | movem o cursor |
| ESC | grava o que foi editado e volta ao prompt; linhas fora de procedimento são executadas |
| CTRL+STOP | abandona a edição sem gravar |

`EDITENOMES` abre o mesmo editor com as variáveis e seus valores,
para ajustar um valor sem redigitar o `ATRIBUA`.

Comandos da área de trabalho:

- Listar: `LISTE "nome` ᵖ, `LISTEPROCS` ᵖ, `LISTETITULOS` ᵖ,
  `LISTENOMES` ᵖ e `LISTETUDO` ᵖ (procedimentos e variáveis).
- Apagar: `APAGUE "nome` ou `APAGUE [nomes]`, `APAGUEPROCS` ᵖ,
  `APAGUENOME "nome` ᵖ ou `APAGUENOME [nomes]` ᵖ, `APAGUENOMES` ᵖ e
  `APAGUETUDO` ᵖ (procedimentos e variáveis).
- `COPIEDEF "nome "novonome` — duplica a definição com outro nome,
  para variar sem perder o original. `RENOMEIE "nome "novonome` ᵖ
  muda o nome do procedimento.
- `DEFINA "nome lista` — define um procedimento a partir de uma
  lista, sem editor: a primeira sublista são os parâmetros, a segunda
  é o corpo. `DEFINA "OLA [[] [ESCREVA "OLA]]` cria o procedimento
  OLA sem parâmetros.
- `TEXTO "nome` — devolve a definição do procedimento como lista, no
  mesmo formato que o `DEFINA` recebe. Juntos, permitem programas que
  escrevem programas.
- `DEFINIDO? "nome` — `CERTO` se o procedimento existe.
- `PRIMITIVAS` — lista os nomes de todos os comandos primitivos do
  MCS LOGO: a referência embutida na máquina.
- `ESPACO` — a memória livre da área de trabalho.
- `VERSAO` — imprime a versão do MCS LOGO.

---

## 15. Arquivos no pendrive

O MCS LOGO grava e carrega no **pendrive**, nas ROMs B e C, no mesmo
sistema de arquivos FAT que o BASIC dessas ROMs já usa. O arquivo do
Logo é **texto puro** com extensão `.LOG`: dentro dele estão os
procedimentos em forma de `APRENDA ... FIM` e as variáveis simples,
legíveis em qualquer editor de texto fora do MC-1000.

O nome do arquivo é uma palavra com aspas, em maiúsculas, no formato
8.3 (até 8 letras, ponto, até 3 de extensão). Se o nome não tiver
ponto, a extensão `.LOG` é acrescentada:

```
?GUARDE "MEUPROG
```

grava `MEUPROG.LOG` com todos os procedimentos e variáveis da área de
trabalho.

```
?CARREGUE "MEUPROG
```

carrega o arquivo de volta. O `CARREGUE` **soma** ao que já existe na
área de trabalho: procedimentos de mesmo nome são substituídos pelos
do arquivo, os demais ficam. Para carregar sobre uma área limpa,
apague antes com `APAGUETUDO` ᵖ.

Outros comandos de arquivo:

- `DIRETORIO` — lista os arquivos do pendrive.
- `LISTEARQ "nome` ᵖ — mostra o conteúdo do arquivo sem carregá-lo:
  bom para conferir o que há num `.LOG` antes de somá-lo à área.
- `APAGUEARQ "nome` ᵖ — apaga o arquivo do pendrive.
- `GUARDEDESENHO "nome` ᵖ — grava a tela de desenho no pendrive, no
  formato de desenho das ROMs B/C.
- `CARREGUEDESENHO "nome` ᵖ — carrega um desenho gravado para a tela.

Cuidados:

- Grave com `GUARDE` antes de sair com `BASIC` ᵖ ou desligar: a área
  de trabalho vive na RAM e some com a máquina desligada.
- `GUARDE` sobre um nome que já existe substitui o arquivo. Confira
  com `DIRETORIO` antes, se o nome for importante.
- Sem pendrive, ou com o pendrive cheio ou protegido, os comandos de
  arquivo respondem com mensagem de erro em português e nada é
  alterado na área de trabalho.

---

## 16. Erros, limites e o que ficou fora desta versão

### Mensagens de erro

Erro no MCS LOGO interrompe a execução, volta ao prompt e diz em
português, por extenso, o que houve. Exemplos do que você pode ver:

- `NAO SEI FAZER QUADRAD0` — nome desconhecido (aqui, um zero no
  lugar da letra O). Confira a digitação e o `LISTETITULOS` ᵖ.
- `PARAFRENTE QUER UM NUMERO` — entrada de tipo errado.
- `FALTA ENTRADA PARA REPITA` — entrada faltando.
- `DIVISAO POR ZERO`
- `FIGURA FORA DE 0 A 59` / `ATOR FORA DE 0 A 29`
- `VARIAVEL :LADO NAO TEM VALOR` — variável lida antes de receber
  valor com `ATRIBUA`.
- `SEM ESPACO NA AREA DE TRABALHO` — apague o que não usa ou grave e
  limpe, como a própria mensagem indica.

Dentro de um procedimento, a mensagem nomeia o procedimento e o
comando que falhou, para você ir direto ao ponto com `EDITE`. Não há
comando de tratamento de erro: erro para o programa, e o CTRL+C para
o que estiver rodando sem erro mas sem fim.

### Limites reais

- **RAM**: a área de trabalho é o espaço livre da máquina (16, 32 ou
  48 KiB, menos o programa BASIC residente). `ESPACO` mostra o que
  resta; recursão profunda e listas grandes consomem esse espaço.
- **Números**: faixa de aproximadamente ±32767, com fração de até
  cerca de cinco casas decimais.
- **Atores**: 30, desenhados por software. Muitos atores animados ao
  mesmo tempo custam velocidade; o desenho de linhas é rápido, o
  limite prático é a quantidade de figuras se mexendo.
- **Cores**: 4 no modo CG6, 1 no RG6. É a paleta do vídeo do
  MC-1000, não a de 16 cores do MSX.
- **Figuras**: 60, das quais 26 programáveis (10–35), cada uma de
  16×16 pontos.
- **Comandos sem acento**: os nomes são digitados sem acento
  (`PARATRAS`, `SENAO`), como no teclado da máquina.

### Fora desta versão (cortes nomeados)

Os recursos abaixo existem no Logo clássico completo, mas **não estão
nesta versão** do MCS LOGO. Estão nomeados para ninguém procurá-los
em vão — digitá-los responde que o Logo não sabe fazê-los:

- **Listas de propriedades**: `PONHAPROP`, `OBTENHAPROP`,
  `LISTAPROPS`, `REMOVAPROP`, `LISTEPROPS`, `APAGUEPROPS`.
- **Primitivas com ponto** (acesso direto a memória e portas):
  `.EXAMINE`, `.DEPOSITE`, `.CHAME`, `.ENTRE`, `.SAIA`.
- **Impressora**: `LIGUEIMPRESSORA`, `DESLIGUEIMPRESSORA`.
- **Fita cassete**: `GUARDEFITA`, `CARREGUEFITA`. O suporte de
  arquivo desta versão é o pendrive.
- **Controle (joystick)**: `CONTROLE`, `BOTAO?`, `CONTROLE?` — e, com
  eles, os eventos de controle do `QUANDO` (eventos 2 a 5 do Logo
  clássico). Os eventos 0 (tempo) e 1 (tecla) estão na versão.
- **Efeitos de figura e cor**: `MISTURE` (o ator adota o desenho sob
  ele como figura), `SOMBREE` (preenche com cópias da figura) e
  `TROQUECOR` (recolore o desenho).
- **Coleta de lixo manual**: `RECICLE` — a coleta é automática.
- **Outros**: `NOMEIE` (o `ATRIBUA` com entradas invertidas),
  `LEIALINHA`, `MUDETEXTO` e `PRIMITIVA?`.


---

## 17. Referência de comandos

Todos os comandos desta versão, agrupados por assunto, com sintaxe e
um exemplo curto. ᵖ marca nome ou sintaxe propostos (veja "Como ler
este manual"). Entradas entre colchetes na sintaxe são listas; em
`[x y]`, uma lista de dois números.

### 17.1 Entrada, saída e tela

- **LOGO** — comando do BASIC das ROMs B/C: entra no MCS LOGO.
  Ex. (no BASIC): `LOGO`
- **BASIC** ᵖ — `BASIC`. Sai do Logo e volta ao BASIC, preservando
  programa e variáveis do BASIC. Ex.: `BASIC`
- **MODO** ᵖ — `MODO "CG6` ou `MODO "RG6`. Troca o modo de vídeo
  (CG6 colorido 128×192; RG6 monocromático 256×192) e limpa o
  desenho. Ex.: `MODO "RG6`
- **ENVOLVA** — `ENVOLVA`. Quem sai de um lado da tela reentra pelo
  outro (padrão). Limpa a tela ao trocar. Ex.: `ENVOLVA PARAFRENTE 500`
- **JANELA** — `JANELA`. A tela é janela de uma área maior; o ator
  pode sair de vista. Limpa a tela ao trocar. Ex.: `JANELA PARAFRENTE 500`
- **MUDEPROPORCAO** — `MUDEPROPORCAO numero`. Razão entre passo
  horizontal e vertical, para corrigir o ponto não quadrado.
  Ex.: `MUDEPROPORCAO 1`
- **PROPORCAO** — `PROPORCAO`. Devolve a proporção atual.
  Ex.: `ESCREVA PROPORCAO`
- **LIMPE** — `LIMPE`. Apaga só o desenho; os atores ficam onde estão.
  Ex.: `LIMPE`
- **TAT** — `TAT`. Apaga o desenho e volta ao centro, direção 0,
  lápis abaixado. Ex.: `TAT`
- **LIMPETEXTO** ᵖ — `LIMPETEXTO`. Apaga só a área de diálogo.
  Ex.: `LIMPETEXTO`
- **LIMPETUDO** ᵖ — `LIMPETUDO`. Apaga texto e desenho; atores ao
  centro, parados, direção 0, lápis abaixado. Ex.: `LIMPETUDO`
- **REINICIEGRAFICOS** ᵖ — `REINICIEGRAFICOS`. Estado inicial dos
  gráficos e apaga os demônios. Ex.: `REINICIEGRAFICOS`

### 17.2 Movimento e caneta

- **PARAFRENTE** (`PF`) — `PARAFRENTE passos`. Anda para a frente, na
  direção atual, desenhando se o lápis estiver abaixado.
  Ex.: `PARAFRENTE 50`
- **PARATRAS** (`PT`) — `PARATRAS passos`. Anda para trás, sem virar.
  Ex.: `PARATRAS 30`
- **PARADIREITA** (`PD`) — `PARADIREITA graus`. Vira para a direita.
  Ex.: `PARADIREITA 90`
- **PARAESQUERDA** (`PE`) — `PARAESQUERDA graus`. Vira para a
  esquerda. Ex.: `PARAESQUERDA 45`
- **PARACENTRO** (`PC`) — `PARACENTRO`. Vai ao centro [0 0], direção
  0, sem apagar; desenha no caminho se o lápis estiver abaixado.
  Ex.: `PARACENTRO`
- **MUDEXY** — `MUDEXY x y`. Posição absoluta, mantém a direção.
  Ex.: `MUDEXY 40 -20`
- **MUDEPOS** ᵖ — `MUDEPOS [x y]`. Posição absoluta em forma de
  lista, a mesma que `POSICAO` devolve. Ex.: `MUDEPOS [40 -20]`
- **MUDEX** — `MUDEX x`. Fixa a coordenada x, mantendo y e direção.
  Ex.: `MUDEX 60`
- **MUDEY** — `MUDEY y`. Fixa a coordenada y, mantendo x e direção.
  Ex.: `MUDEY -30`
- **MUDED** ᵖ — `MUDED graus`. Direção absoluta (0 = para cima,
  sentido horário). Ex.: `MUDED 180`
- **USELAPIS** (`UL`) — `USELAPIS`. Lápis abaixado: desenha ao andar.
  Ex.: `USELAPIS PARAFRENTE 40`
- **USENADA** (`UN`) — `USENADA`. Lápis levantado: anda sem desenhar.
  Ex.: `USENADA PARAFRENTE 40`
- **USEBORRACHA** (`UB`) — `USEBORRACHA`. Apaga o traço por onde
  passa. Ex.: `USEBORRACHA PARATRAS 40`
- **USEINVERSO** ᵖ — `USEINVERSO`. Caneta inversa: desenha onde está
  vazio, apaga onde há traço.
  Ex.: `USEINVERSO REPITA 4 [PARAFRENTE 50 PARADIREITA 90]`
- **MOSTRETARTARUGA** ᵖ (`MT`) — `MOSTRETARTARUGA`. Torna o ator
  visível. Ex.: `MOSTRETARTARUGA`
- **ESCONDETARTARUGA** ᵖ (`ET`) — `ESCONDETARTARUGA`. Torna o ator
  invisível; ele continua desenhando. Ex.: `ESCONDETARTARUGA`
- **PONTO** — `PONTO [x y]`. Marca um ponto na cor do lápis, sem
  mover o ator. Ex.: `PONTO [20 50]`
- **CARIMBE** — `CARIMBE`. Estampa a figura do ator no desenho.
  Ex.: `CARIMBE PARAFRENTE 30`
- **PINTE** — `PINTE`. Preenche a área fechada onde o ator está, na
  cor de preenchimento. Ex.: `MUDECP 2 PINTE`

### 17.3 Cores, velocidade e consultas

- **MUDECL** — `MUDECL cor`. Cor do lápis (0–3 no CG6; fora da faixa,
  reduz módulo a faixa). Ex.: `MUDECL 2`
- **MUDECF** — `MUDECF cor`. Cor do fundo; preenche a tela com ela.
  Ex.: `MUDECF 0`
- **MUDECA** ᵖ — `MUDECA cor`. Cor do ator. Ex.: `MUDECA 3`
- **MUDECP** — `MUDECP cor`. Cor de preenchimento do `PINTE`.
  Ex.: `MUDECP 2 PINTE`
- **MUDEVEL** ᵖ — `MUDEVEL numero`. Velocidade própria do ator
  (−128 a 128; 0 parado, negativo ré). Ex.: `MUDEVEL 30`
- **MUDEVELX** ᵖ — `MUDEVELX numero`. Componente horizontal da
  velocidade. Ex.: `MUDEVELX 10`
- **MUDEVELY** ᵖ — `MUDEVELY numero`. Componente vertical da
  velocidade. Ex.: `MUDEVELY -10`
- **CONGELE** — `CONGELE`. Suspende a velocidade de todos os atores.
  Ex.: `CONGELE ESPERE 50 DESCONGELE`
- **DESCONGELE** — `DESCONGELE`. Restaura as velocidades suspensas.
  Ex.: `DESCONGELE`
- **POSICAO** — `POSICAO`. Devolve `[x y]` do primeiro ator
  selecionado. Ex.: `ESCREVA POSICAO`
- **COORDX** — `COORDX`. Devolve a coordenada x. Ex.: `ESCREVA COORDX`
- **COORDY** — `COORDY`. Devolve a coordenada y. Ex.: `ESCREVA COORDY`
- **DIRECAO** — `DIRECAO`. Devolve a direção atual, em graus.
  Ex.: `ESCREVA DIRECAO`
- **RUMO** — `RUMO [x y]`. Devolve a direção do ator para o ponto.
  Ex.: `MUDED RUMO [50 50]`
- **DISTANCIA** — `DISTANCIA [x y]`. Devolve a distância do ator ao
  ponto. Ex.: `ESCREVA DISTANCIA [0 0]`
- **CORLAPIS** ᵖ — `CORLAPIS`. Devolve a cor atual do lápis.
  Ex.: `ESCREVA CORLAPIS`
- **CORFUNDO** — `CORFUNDO`. Devolve a cor atual do fundo.
  Ex.: `ESCREVA CORFUNDO`
- **CORATOR** ᵖ — `CORATOR`. Devolve a cor atual do ator.
  Ex.: `ESCREVA CORATOR`
- **CORABAIXO** ᵖ — `CORABAIXO`. Devolve a cor do desenho sob a
  caneta. Ex.: `SE CORABAIXO = 2 [ESCREVA "ACHOU]`
- **VELOCIDADE** — `VELOCIDADE`. Devolve a velocidade do ator.
  Ex.: `ESCREVA VELOCIDADE`
- **VELX** — `VELX`. Devolve a componente horizontal da velocidade.
  Ex.: `ESCREVA VELX`
- **VELY** — `VELY`. Devolve a componente vertical da velocidade.
  Ex.: `ESCREVA VELY`
- **VISIVEL?** — `VISIVEL?`. Devolve `CERTO` se o ator está visível.
  Ex.: `SE VISIVEL? [ESCREVA "SIM]`
- **FIGURA** — `FIGURA`. Devolve o número da figura atual do ator.
  Ex.: `ESCREVA FIGURA`

### 17.4 Atores, figuras e demônios

- **MUDEFIG** — `MUDEFIG figura`. O ator selecionado adota a figura
  de 0 a 59. Ex.: `MUDEFIG 7`
- **EDFIG** — `EDFIG figura`. Editor de figuras 16×16 (uso normal:
  10–35). Setas movem, espaço acende/apaga, CTRL+K grade, ESC grava,
  CTRL+STOP cancela. Ex.: `EDFIG 10`
- **COPIEFIG** — `COPIEFIG origem destino`. Copia o desenho de uma
  figura para outra. Ex.: `COPIEFIG 5 13`
- **OBTENHAFIG** — `OBTENHAFIG figura`. Devolve a lista de 32 números
  que codifica a figura. Ex.: `ATRIBUA "DESENHO OBTENHAFIG 10`
- **PONHAFIG** — `PONHAFIG figura lista`. Impõe à figura o desenho da
  lista de 32 números. Ex.: `PONHAFIG 12 :DESENHO`
- **ESCOLHA** ᵖ — `ESCOLHA ator` ou `ESCOLHA [lista]`. Seleciona o(s)
  ator(es) que recebem os comandos seguintes. Ex.: `ESCOLHA [0 1 2]`
- **PECA** — `PECA ator [lista]` ou `PECA [atores] [lista]`. Manda
  aquele(s) ator(es) executar a lista, sem mudar a seleção; pode
  devolver valor. Ex.: `PECA 1 [MOSTRETARTARUGA PARACENTRO]`
- **CADA** — `CADA [lista]`. Cada ator selecionado executa a lista,
  um de cada vez. Ex.: `ESCOLHA [0 1 2] CADA [ESCREVA QUEM]`
- **QUEM** — `QUEM`. Devolve a lista dos atores selecionados.
  Ex.: `ESCREVA QUEM`
- **TODOS** — `TODOS`. Devolve a lista de todos os atores, 0 a 29.
  Ex.: `ESCOLHA TODOS`
- **QUANDO** — `QUANDO evento [lista]`. Demônio de evento: 0 ≈ uma
  vez por segundo, 1 tecla apertada. Lista vazia desarma.
  Ex.: `QUANDO 1 [PARADIREITA 90]`
- **EMCONTATO** — `EMCONTATO ator1 ator2 [lista]`. Demônio de
  colisão entre dois atores. Lista vazia desarma.
  Ex.: `EMCONTATO 0 1 [PARADIREITA 180]`
- **APAGUEDEMONIOS** ᵖ — `APAGUEDEMONIOS`. Apaga todos os demônios.
  Ex.: `APAGUEDEMONIOS`
- **LISTEDEMONIOS** ᵖ — `LISTEDEMONIOS`. Lista os demônios ativos.
  Ex.: `LISTEDEMONIOS`

### 17.5 Procedimentos, controle e variáveis

- **APRENDA** — `APRENDA nome :param1 :param2 ...` ... `FIM`. Define
  um procedimento (abre o editor); chama-se pelo nome. Recursão
  permitida. Ex.: `APRENDA QUADRADO :L` / `REPITA 4 [PARAFRENTE :L PARADIREITA 90]` / `FIM`, depois `QUADRADO 50`
- **FIM** — fecha o `APRENDA`. Ex.: (última linha da definição)
- **REPITA** — `REPITA numero [lista]`. Executa a lista o número de
  vezes indicado. Ex.: `REPITA 4 [PARAFRENTE 50 PARADIREITA 90]`
- **SE** — `SE condicao [lista]`. Executa a lista se a condição for
  `CERTO`. Ex.: `SE :X > 10 [ESCREVA "GRANDE]`
- **SENAO** ᵖ — `SE condicao [lista] SENAO [lista]`. Cláusula do
  caso contrário. Ex.: `SE :X > 10 [ESCREVA "GRANDE] SENAO [ESCREVA "PEQUENO]`
- **ENQUANTO** ᵖ — `ENQUANTO [condicao] [lista]`. Repete enquanto a
  condição for `CERTO`. Ex.: `ENQUANTO [COORDX < 40] [PARAFRENTE 5]`
- **PARE** ᵖ — `PARE`. Sai do procedimento atual, sem devolver valor.
  Ex. (dentro de procedimento): `SE :N = 0 [PARE]`
- **RETORNE** ᵖ — `RETORNE valor`. Sai do procedimento devolvendo um
  valor. Ex.: `APRENDA DOBRO :N` / `RETORNE :N * 2` / `FIM`
- **SAIA** ᵖ — `SAIA`. Aborta tudo e volta ao prompt (CTRL+C faz o
  mesmo pelo teclado). Ex.: `SAIA`
- **EXECUTE** — `EXECUTE lista`. Executa a lista como comandos; se
  ela devolver valor, repassa. Ex.: `EXECUTE [PARAFRENTE 50]`
- **ATRIBUA** — `ATRIBUA "nome valor`. Cria ou muda uma variável
  global. Ex.: `ATRIBUA "LADO 50`
- **:nome** — devolve o valor da variável. Ex.: `ESCREVA :LADO`
- **COISA** — `COISA "nome`. Valor da variável de nome dado, quando o
  nome vem calculado. Ex.: `ESCREVA COISA "LADO`
- **NOMEADO?** ᵖ — `NOMEADO? "nome`. Devolve `CERTO` se a variável
  existe. Ex.: `SE NOMEADO? "LADO [ESCREVA :LADO]`
- **CERTO** — valor-verdade. Ex.: `ESCREVA CERTO`
- **FALSO** — valor-falsidade. Ex.: `ESCREVA FALSO`
- **E** — `E cond1 cond2` ou `(E c1 c2 c3)`. `CERTO` se todas forem
  `CERTO`. Ex.: `SE E :X > 0 :X < 10 [ESCREVA "DENTRO]`
- **OU** — `OU cond1 cond2` ou `(OU c1 c2 c3)`. `CERTO` se alguma for
  `CERTO`. Ex.: `SE OU :X < 0 :X > 10 [ESCREVA "FORA]`
- **NAO** — `NAO condicao`. Inverte o valor-verdade.
  Ex.: `SE NAO VISIVEL? [MOSTRETARTARUGA]`

### 17.6 Palavras e listas

- **PRIMEIRO** — `PRIMEIRO objeto`. Primeiro elemento da lista ou
  primeira letra da palavra. Ex.: `ESCREVA PRIMEIRO [GATO CAO]`
- **SEMPRIMEIRO** — `SEMPRIMEIRO objeto`. O resto da lista ou da
  palavra. Ex.: `ESCREVA SEMPRIMEIRO [GATO CAO]`
- **ULTIMO** — `ULTIMO objeto`. Último elemento ou última letra.
  Ex.: `ESCREVA ULTIMO [GATO CAO]`
- **SEMULTIMO** ᵖ — `SEMULTIMO objeto`. Sem o último elemento.
  Ex.: `ESCREVA SEMULTIMO [GATO CAO]`
- **ELEMENTO** — `ELEMENTO numero objeto`. Elemento da posição
  indicada, a partir de 1. Ex.: `ESCREVA ELEMENTO 2 [GATO CAO]`
- **CONTA** — `CONTA objeto`. Número de elementos ou de letras.
  Ex.: `ESCREVA CONTA [GATO CAO]`
- **JUNTE** ᵖ — `JUNTE a b` ou `(JUNTE a b c)`. Junta tudo numa lista
  só, desfazendo colchetes internos. Ex.: `ESCREVA JUNTE [BOM] [DIA]`
- **LISTA** — `LISTA a b` ou `(LISTA a b c)`. Lista com as entradas
  como elementos, sem desfazer. Ex.: `MOSTRE LISTA "GATO [CAO]`
- **PALAVRA** — `PALAVRA a b` ou `(PALAVRA a b c)`. Cola palavras
  numa só, sem espaço. Ex.: `ESCREVA PALAVRA "PORTA "MALAS`
- **PONHAPRIMEIRO** ᵖ — `PONHAPRIMEIRO objeto lista`. Lista com o
  objeto na frente. Ex.: `MOSTRE PONHAPRIMEIRO 1 [2 3]`
- **PONHAULTIMO** ᵖ — `PONHAULTIMO objeto lista`. Lista com o objeto
  no fim. Ex.: `MOSTRE PONHAULTIMO 4 [2 3]`
- **VAZIO?** — `VAZIO? objeto`. `CERTO` se a lista ou palavra é
  vazia. Ex.: `SE VAZIO? [] [ESCREVA "VAZIA]`
- **LISTA?** — `LISTA? objeto`. `CERTO` se o objeto é lista.
  Ex.: `ESCREVA LISTA? [A B]`
- **PALAVRA?** — `PALAVRA? objeto`. `CERTO` se o objeto é palavra.
  Ex.: `ESCREVA PALAVRA? "GATO`
- **NUMERO?** — `NUMERO? objeto`. `CERTO` se o objeto é número.
  Ex.: `ESCREVA NUMERO? 3.14`
- **IGUAL?** — `IGUAL? a b`. O mesmo que `a = b`.
  Ex.: `ESCREVA IGUAL? 2 1 + 1`
- **ASCII** — `ASCII "caractere`. Código do caractere.
  Ex.: `ESCREVA ASCII "A`
- **CARACTERE** — `CARACTERE numero`. Caractere do código.
  Ex.: `ESCREVA CARACTERE 65`

### 17.7 Matemática, aleatório e espera

Operadores entre valores: `+  -  *  /  =  <  >`, com parênteses e
menos unário. Também `<=`, `>=` e `<>` ᵖ. Ex.: `ESCREVA 3 * (5 + 2)`

- **SOMA** — `SOMA a b` ou `(SOMA a b c)`. Equivale a `+`.
  Ex.: `ESCREVA SOMA 6 4`
- **DIFERENCA** — `DIFERENCA a b`. Equivale a `−`.
  Ex.: `ESCREVA DIFERENCA 10 5`
- **PRODUTO** — `PRODUTO a b` ou `(PRODUTO a b c)`. Equivale a `*`.
  Ex.: `ESCREVA PRODUTO 3 5`
- **QUOCIENTE** — `QUOCIENTE a b`. Equivale a `/`.
  Ex.: `ESCREVA QUOCIENTE 6 3`
- **RESTO** — `RESTO a b`. Resto da divisão inteira.
  Ex.: `ESCREVA RESTO 10 3`
- **SENO** — `SENO graus`. Seno do ângulo em graus.
  Ex.: `ESCREVA SENO 30`
- **COSSENO** — `COSSENO graus`. Cosseno do ângulo em graus.
  Ex.: `ESCREVA COSSENO 60`
- **ARCTANG** ᵖ — `ARCTANG numero`. Arco-tangente, em graus de −90 a
  90. Ex.: `ESCREVA ARCTANG 1`
- **RAIZQ** — `RAIZQ numero`. Raiz quadrada. Ex.: `ESCREVA RAIZQ 81`
- **INTEIRO** — `INTEIRO numero`. Trunca para inteiro.
  Ex.: `ESCREVA INTEIRO 3.9`
- **ARREDONDE** — `ARREDONDE numero`. Inteiro mais próximo.
  Ex.: `ESCREVA ARREDONDE 3.7`
- **ABS** ᵖ — `ABS numero`. Valor absoluto. Ex.: `ESCREVA ABS -5`
- **ALEATORIO** ᵖ — `ALEATORIO numero`. Inteiro ao acaso de 0 a
  numero−1. Ex.: `ESCREVA ALEATORIO 10`
- **SEMENTE** ᵖ — `SEMENTE numero`. Fixa a semente do `ALEATORIO`,
  para a sequência se repetir. Ex.: `SEMENTE 7 ESCREVA ALEATORIO 100`
- **ESPERE** — `ESPERE numero`. Pausa de numero quinquagésimos de
  segundo (50 = 1 s; 300 = 6 s). Ex.: `ESPERE 50`

### 17.8 Texto: escrever e ler

- **ESCREVA** — `ESCREVA objeto` ou `(ESCREVA a b c)`. Escreve sem
  colchetes e pula de linha. Ex.: `ESCREVA [OLA MUNDO]`
- **MOSTRE** — `MOSTRE objeto`. Escreve com colchetes, mostrando a
  estrutura. Ex.: `MOSTRE [OLA [MUNDO]]`
- **DIGA** ᵖ — `DIGA objeto` ou `(DIGA a b)`. Escreve sem pular de
  linha. Ex.: `DIGA "OLA`
- **ROTULE** — `ROTULE [texto]`. Escreve na tela de desenho, na
  posição e direção do ator. Ex.: `ROTULE [MC-1000]`
- **LEIATECLA** ᵖ — `LEIATECLA`. Espera uma tecla e devolve o
  caractere. Ex.: `ATRIBUA "T LEIATECLA`
- **TECLA?** — `TECLA?`. `CERTO` se há tecla apertada esperando
  leitura. Ex.: `SE TECLA? [ESCREVA LEIATECLA]`
- **LEIALISTA** — `LEIALISTA`. Lê uma linha e devolve como lista de
  palavras. Ex.: `ATRIBUA "RESPOSTA LEIALISTA`
- **MUDECURSOR** ᵖ — `MUDECURSOR [coluna linha]`. Posiciona o cursor
  da área de diálogo. Ex.: `MUDECURSOR [10 5] ESCREVA "AQUI`
- **CURSOR** — `CURSOR`. Devolve `[coluna linha]` do cursor.
  Ex.: `ESCREVA CURSOR`

### 17.9 Editor e área de trabalho

- **EDITE** — `EDITE "nome` ou `EDITE [nomes]`. Abre o editor com o(s)
  procedimento(s). Ex.: `EDITE "QUADRADO`
- **EDITENOMES** — `EDITENOMES`. Abre o editor com variáveis e
  valores. Ex.: `EDITENOMES`
- **LISTE** ᵖ — `LISTE "nome` ou `LISTE [nomes]`. Mostra o texto do(s)
  procedimento(s). Ex.: `LISTE "QUADRADO`
- **LISTEPROCS** ᵖ — `LISTEPROCS`. Mostra todos os procedimentos.
  Ex.: `LISTEPROCS`
- **LISTETITULOS** ᵖ — `LISTETITULOS`. Só os títulos dos
  procedimentos. Ex.: `LISTETITULOS`
- **LISTENOMES** ᵖ — `LISTENOMES`. Variáveis e valores.
  Ex.: `LISTENOMES`
- **LISTETUDO** ᵖ — `LISTETUDO`. Procedimentos e variáveis.
  Ex.: `LISTETUDO`
- **APAGUE** — `APAGUE "nome` ou `APAGUE [nomes]`. Apaga
  procedimento(s). Ex.: `APAGUE "QUADRADO`
- **APAGUEPROCS** ᵖ — `APAGUEPROCS`. Apaga todos os procedimentos.
  Ex.: `APAGUEPROCS`
- **APAGUENOME** ᵖ — `APAGUENOME "nome` ou `APAGUENOME [nomes]`.
  Apaga variável(is). Ex.: `APAGUENOME "LADO`
- **APAGUENOMES** ᵖ — `APAGUENOMES`. Apaga todas as variáveis.
  Ex.: `APAGUENOMES`
- **APAGUETUDO** ᵖ — `APAGUETUDO`. Apaga procedimentos e variáveis.
  Ex.: `APAGUETUDO`
- **COPIEDEF** — `COPIEDEF "nome "novonome`. Duplica a definição com
  outro nome. Ex.: `COPIEDEF "QUADRADO "CAIXA`
- **RENOMEIE** ᵖ — `RENOMEIE "nome "novonome`. Renomeia o
  procedimento. Ex.: `RENOMEIE "QUADRADO "CAIXA`
- **DEFINA** — `DEFINA "nome lista`. Define procedimento a partir de
  lista (primeira sublista: parâmetros; segunda: corpo), sem editor.
  Ex.: `DEFINA "OLA [[] [ESCREVA "OLA]]`
- **TEXTO** — `TEXTO "nome`. Devolve a definição como lista.
  Ex.: `MOSTRE TEXTO "QUADRADO`
- **DEFINIDO?** — `DEFINIDO? "nome`. `CERTO` se o procedimento existe.
  Ex.: `SE DEFINIDO? "QUADRADO [QUADRADO 50]`
- **PRIMITIVAS** — `PRIMITIVAS`. Lista os nomes de todos os comandos
  primitivos. Ex.: `PRIMITIVAS`
- **ESPACO** — `ESPACO`. Memória livre da área de trabalho.
  Ex.: `ESCREVA ESPACO`
- **VERSAO** — `VERSAO`. Imprime a versão do MCS LOGO. Ex.: `VERSAO`

### 17.10 Arquivos no pendrive

Nome de arquivo é palavra com aspas, maiúsculas, formato 8.3; sem
ponto no nome, a extensão `.LOG` é acrescentada.

- **GUARDE** — `GUARDE "nome`. Grava procedimentos e variáveis no
  pendrive, em texto puro `.LOG`. Ex.: `GUARDE "MEUPROG`
- **CARREGUE** — `CARREGUE "nome`. Carrega do pendrive, somando ao
  que já existe na área de trabalho. Ex.: `CARREGUE "MEUPROG`
- **DIRETORIO** — `DIRETORIO`. Lista os arquivos do pendrive.
  Ex.: `DIRETORIO`
- **APAGUEARQ** ᵖ — `APAGUEARQ "nome`. Apaga arquivo do pendrive.
  Ex.: `APAGUEARQ "MEUPROG`
- **LISTEARQ** ᵖ — `LISTEARQ "nome`. Mostra o conteúdo do arquivo sem
  carregá-lo. Ex.: `LISTEARQ "MEUPROG`
- **GUARDEDESENHO** ᵖ — `GUARDEDESENHO "nome`. Grava a tela de desenho
  no pendrive. Ex.: `GUARDEDESENHO "CENA`
- **CARREGUEDESENHO** ᵖ — `CARREGUEDESENHO "nome`. Carrega um desenho
  gravado para a tela. Ex.: `CARREGUEDESENHO "CENA`

### 17.11 Som

- **SOM** — `SOM canal frequencia amplitude duracao`. Tom do AY:
  canal 0–2, frequência em Hz, amplitude 0–15, duração em 1/50 s.
  Ex.: `SOM 0 440 10 50`
- **RUIDO** — `RUIDO tom amplitude duracao`. Ruído do AY: tom 0–31,
  amplitude 0–15, duração em 1/50 s. Ex.: `RUIDO 10 12 50`

---

## 18. Um programa completo para fechar

Uma casa com telhado, porta e assinatura — procedimentos, parâmetros,
cores e preenchimento juntos:

```
APRENDA QUADRADO :L
REPITA 4 [PARAFRENTE :L PARADIREITA 90]
FIM

APRENDA CASA
TAT
MUDECL 3
QUADRADO 60
PARAFRENTE 60 PARADIREITA 30
PARAFRENTE 60 PARADIREITA 120
PARAFRENTE 60
USENADA PARACENTRO PARAFRENTE 30 PARADIREITA 90 PARAFRENTE 30
MUDECP 1 PINTE
USENADA MUDEXY -30 -55 ROTULE [MINHA CASA]
ESCONDETARTARUGA
FIM
```

Digite `CASA` e veja. Depois mude os números, troque as cores, ponha
uma janela com outro `QUADRADO` menor, grave com `GUARDE "CASA` e
mostre para alguém. É assim que o Logo funciona: uma palavra nova de
cada vez, até o programa ser seu.

Preparado por Marcelo Coelho Silva.
