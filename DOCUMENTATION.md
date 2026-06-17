# Countersheet Extension para Inkscape - Documentacao Completa

## Sumario

1. [Introducao](#1-introducao)
2. [Requisitos e Instalacao](#2-requisitos-e-instalacao)
3. [Conceitos Basicos](#3-conceitos-basicos)
4. [Estrutura do Arquivo CSV](#4-estrutura-do-arquivo-csv)
5. [Tipos de Colunas no Cabecalho](#5-tipos-de-colunas-no-cabecalho)
6. [Registros de Dados e Sistema de Repeticao](#6-registros-de-dados-e-sistema-de-repeticao)
7. [Substituicao de Texto](#7-substituicao-de-texto)
8. [Formatacao de Texto](#8-formatacao-de-texto)
9. [Substituicao de Imagens](#9-substituicao-de-imagens)
10. [Counters de Dois Lados (Frente e Verso)](#10-counters-de-dois-lados-frente-e-verso)
11. [Sistema de Layout](#11-sistema-de-layout)
12. [Atributos e Estilos SVG](#12-atributos-e-estilos-svg)
13. [Opcoes da Interface (INX)](#13-opcoes-da-interface-inx)
14. [Exportacao (PNG e PDF)](#14-exportacao-png-e-pdf)
15. [Recursos Avancados](#15-recursos-avancados)
16. [Exemplos Praticos](#16-exemplos-praticos)
17. [Resolucao de Problemas](#17-resolucao-de-problemas)

---
## 1. Introducao

A **Countersheet Extension** e uma extensao para o Inkscape que permite criar folhas de counters (fichas, tiles, cartas ou marcadores) para jogos de tabuleiro. Embora tenha sido originalmente desenvolvida para counters de wargames, a ferramenta e generica o suficiente para ser usada como uma ferramenta de templates (similar a mala direta ou data merge).

### O que a extensao faz

- Gera folhas de counters a partir de um template SVG e um arquivo CSV de dados
- Suporta counters de dois lados (frente e verso) com espelhamento adequado
- Substitui textos, imagens e atributos automaticamente para cada counter
- Combina multiplos templates em um unico counter
- Gera automaticamente tantas folhas quanto necessario
- Adiciona marcas de registro para corte manual
- Exporta para PNG (individual ou folha completa) e PDF
- Suporta formatacao simples de texto (negrito, italico, imagens inline)
- Permite controle preciso do posicionamento dos counters na folha

### Licenca

Copyright (C) 2008-2025 Pelle Nilsson et al. Distribuido sob a GNU General Public License v2.
A documentacao esta sob a licenca Creative Commons Attribution 3.0.

---

## 2. Requisitos e Instalacao

### Requisitos

- **Inkscape 1.1.2** (outras versoes podem funcionar, mas nao sao oficialmente suportadas)
- Sistema operacional: Windows, macOS ou Linux

### Instalacao

1. Baixe os arquivos `countersheet.py` e `countersheet.inx`
2. Copie ambos os arquivos para o diretorio de extensoes do Inkscape:

| Sistema Operacional | Diretorio de Extensoes |
|---|---|
| **Linux** | `~/.config/inkscape/extensions/` |
| **macOS** | `~/.config/inkscape/extensions/` |
| **Windows** | `C:\Program Files\Inkscape\share\extensions\` |

3. Reinicie o Inkscape
4. A extensao estara disponivel em: **Extensoes > Boardgames > Create Countersheet**

> **Nota:** Para versoes mais antigas do Inkscape, utilize versoes anteriores desta extensao.

---

## 3. Conceitos Basicos

### Fluxo de Trabalho

O processo de criacao de counters segue tres etapas:

1. **Criar o Template SVG** - Desenhe os elementos do counter no Inkscape, atribuindo IDs significativos aos elementos que serao modificados (textos, imagens, retangulos de fundo)

2. **Criar o Arquivo CSV** - Defina em uma planilha (ou editor de texto) quais counters gerar, com que textos, imagens e opcoes

3. **Executar a Extensao** - A extensao le o template SVG e o CSV, gerando as folhas de counters como novas camadas no documento SVG

### Elementos Importantes no Template SVG

- **Retangulos de fundo**: Definem o tamanho e o agrupamento dos elementos do counter. Devem ter um ID unico.
- **Elementos de texto**: Elementos SVG de texto cujo conteudo sera substituido. O ID deve corresponder a uma coluna no CSV.
- **Elementos de imagem**: Elementos `<image>` cujo arquivo de origem sera substituido.
- **Grupos**: Conjuntos de elementos agrupados no Inkscape. O retangulo de fundo identifica o grupo.

### Terminologia

| Termo | Significado |
|---|---|
| **Counter** | Uma unica ficha/carta/tile gerada |
| **Sheet** | Uma folha completa contendo multiplos counters |
| **Template** | O desenho SVG original com os elementos modelo |
| **Background** | O retangulo que define a area e agrupamento de um counter |
| **Layout** | A camada que define onde os counters serao posicionados |

---

## 4. Estrutura do Arquivo CSV

### Formato Geral

O arquivo CSV segue esta estrutura:

```
[cabecalho]
[registro]
[registro]
...
[linha vazia]
[novo cabecalho]
[registro]
[registro]
...
[fim do arquivo]
```

### Separadores

Os campos podem ser separados por **virgula** (`,`) ou **ponto-e-virgula** (`;`). A extensao detecta automaticamente qual separador esta sendo usado.

### Codificacao

Recomenda-se utilizar codificacao **UTF-8** para suportar caracteres especiais e acentuados.

### Multiplos Grupos de Registros

Um unico arquivo CSV pode conter varios grupos de counters. Para separar grupos:
- Insira uma **linha completamente vazia** entre o ultimo registro de um grupo e o cabecalho do proximo grupo
- Alternativamente, o cabecalho pode ser identificado automaticamente se a primeira coluna contiver um valor nao numerico

### Aspas em Valores

Valores alfanumericos devem idealmente comecar e terminar com aspas duplas (`"`). O parser tenta ser inteligente sobre isso, mas usar aspas sempre que possivel evita problemas.

### Exemplo de Estrutura Basica

```csv
fundo,nome,valor
3,Infantaria,4
2,Cavalaria,6

fundo2,tipo,custo
1,Mago,8
1,Guerreiro,5
```

Neste exemplo, ha dois grupos de counters separados por uma linha vazia, cada um com seu proprio cabecalho.

---

## 5. Tipos de Colunas no Cabecalho

O cabecalho (primeira linha de cada grupo) define como cada coluna sera interpretada. A primeira coluna tem um papel especial (quantidade de copias nos registros), e as demais colunas podem ter varios tipos.

### 5.1. Primeira Coluna - Background

O primeiro campo do cabecalho identifica o **retangulo de fundo** (background) do counter. Este e o ID de um retangulo no SVG que:
- Define o tamanho do counter
- Identifica o grupo de elementos que compoem o template

Se todos os counters do grupo usam o mesmo background, coloque o ID aqui. Se o background varia por counter, deixe este campo vazio e use a sintaxe `+` nas outras colunas.

### 5.2. ID Simples - Substituicao de Texto

```
nome
```

Um ID simples no cabecalho corresponde ao ID de um elemento de texto no SVG. O conteudo desse elemento sera substituido pelo valor encontrado na celula correspondente de cada registro.

**Exemplo:**
- Cabecalho: `unit,nome,ataque`
- SVG contem elementos de texto com IDs "nome" e "ataque"
- Cada linha do CSV substitui o texto desses elementos

### 5.3. Prefixo `+` - Parte Adicional do Template

```
+retangulo_id
```

O prefixo `+` indica que o retangulo com este ID deve ser copiado junto com todo o grupo ao qual pertence. Funciona como o campo de background, adicionando uma parte extra ao counter.

**Exemplo:**
```csv
base,+icone,nome
,infantaria,1 Divisao
```

Aqui, alem do template "base", o grupo contendo o retangulo "icone" tambem e copiado, usando o valor "infantaria" para localizar o elemento.

### 5.4. Prefixo `@` - Grupo sem Retangulo

```
@retangulo_id
```

Similar ao `+`, mas o retangulo referenciado **nao e incluido** na copia. O retangulo serve apenas como referencia para identificar o grupo e obter as coordenadas relativas dos elementos.

**Exemplo:**
```csv
unit,@simbolo,nome
,nato_inf,Infantaria
```

### 5.5. `@` Sozinho - Template Dinamico

```
@
```

Quando o cabecalho contem apenas `@` (sem ID), o valor em cada registro e usado como o ID do template a ser copiado. Isso permite variar o template de linha para linha.

**Exemplo:**
```csv
unit,@,nome,tamanho
,inf,1 Batalhao,grande
,arm,2 Esquadrao,medio
```

### 5.6. Sufixo `?` - Opcao (Mostrar/Ocultar)

```
elemento_id?
```

O sufixo `?` transforma a coluna em um controle de visibilidade. Se o valor na celula for `y`, `Y`, `yes` ou `x`, o elemento com o ID especificado sera **mostrado**. Caso contrario, sera **ocultado**.

**Exemplo:**
```csv
unit,nome,estrela?
,Comandante,y
,Soldado,
```

No exemplo acima, apenas o counter "Comandante" tera o elemento "estrela" visivel.

### 5.7. Sufixo `-?` - Multi-Opcao

```
elemento_id-?
```

O sufixo `-?` permite controlar multiplos elementos com base em sufixos. O valor da celula e uma lista separada por espacos de sufixos que devem ser mostrados. Elementos com IDs no padrao `elemento_id-sufixo` serao mostrados apenas se o sufixo correspondente estiver na lista.

**Exemplo:**
```csv
unit,icone-?
,infantaria artilharia
,cavalaria
```

Se o SVG contem elementos com IDs `icone-infantaria`, `icone-artilharia` e `icone-cavalaria`:
- Primeiro counter: mostra `icone-infantaria` e `icone-artilharia`
- Segundo counter: mostra apenas `icone-cavalaria`

### 5.8. Sufixo `>` - Copiar para o Verso

```
elemento_id>
```

O sufixo `>` indica que a substituicao deve ser aplicada tambem ao verso do counter (back side). Pode ser combinado com outros modificadores.

**Exemplo:**
```csv
unit>,combat,move>,BACK,combat_back
3,5,4,BACK,3
```

Aqui, `unit>` copia o template para frente e verso, e `move>` aplica o mesmo valor de movimento em ambos os lados.

### 5.9. Colchetes `[atributo]` - Definir Atributo SVG

```
elemento_id[atributo]
```

Permite definir qualquer atributo SVG do elemento especificado. O valor da celula sera usado como o novo valor do atributo.

**Exemplo:**
```csv
unit,rect[width],rect[height]
,100,50
```

### 5.10. Colchetes `[style:propriedade]` - Definir Propriedade de Estilo

```
elemento_id[style:propriedade]
```

Caso especial dos colchetes que modifica apenas uma propriedade especifica dentro do atributo `style` do elemento.

**Exemplo:**
```csv
unit,fundo[style:fill],texto[style:font-size]
,#ff0000,14px
,blue,12px
```

### 5.11. `BACK` - Marcador de Verso

```
BACK
```

A palavra `BACK` no cabecalho indica que todas as colunas a direita deste ponto definem o **verso** dos counters. Apenas registros que tambem contenham `BACK` (ou `yes`/`y`) na celula correspondente terao verso gerado.

### 5.12. `ID` - Identificador do Counter

```
ID
```

A coluna `ID` define o atributo `id` do grupo SVG gerado para cada counter. Este valor tambem e usado como nome do arquivo ao exportar bitmaps individuais (acrescido de `.png`).

### 5.13. Sufixo `=valor` - Valor Padrao

```
elemento_id=valor_padrao
```

O sufixo `=` seguido de um valor define um valor padrao que sera usado quando a celula correspondente estiver vazia.

**Exemplo:**
```csv
unit,steploss?=n
,y
,
```

No exemplo acima, se a celula estiver vazia, o valor padrao `n` sera usado (ocultando o elemento).

### Tabela Resumo dos Tipos de Cabecalho

| Sintaxe | Tipo | Descricao |
|---|---|---|
| `id` | Texto | Substitui conteudo do elemento de texto |
| `+id` | Parte adicional | Copia grupo com retangulo incluso |
| `@id` | Parte sem retangulo | Copia grupo sem o retangulo |
| `@` | Template dinamico | ID vem do valor em cada linha |
| `id?` | Opcao | Mostra/oculta elemento |
| `id-?` | Multi-opcao | Mostra/oculta por sufixos |
| `id>` | Copiar para verso | Aplica tambem ao back side |
| `id[attr]` | Atributo | Define atributo SVG |
| `id[style:prop]` | Estilo | Define propriedade CSS no style |
| `BACK` | Verso | Marca inicio das colunas do verso |
| `ID` | Identificador | Define ID do counter gerado |
| `id=val` | Valor padrao | Valor usado se celula vazia |

---

## 6. Registros de Dados e Sistema de Repeticao

### Estrutura de um Registro

Cada linha abaixo do cabecalho e um registro que define um counter (ou conjunto de counters identicos):

```
[quantidade],[valor1],[valor2],...,[valorN]
```

### Primeira Coluna - Quantidade de Copias

A primeira coluna controla quantas copias daquele counter serao geradas:

| Valor | Comportamento |
|---|---|
| (vazio) | Gera **1** copia |
| `N` (numero) | Gera exatamente **N** copias |
| `N+` | Gera no minimo N copias, preenchendo o restante da **linha** atual |
| `N++` | Gera no minimo N copias, preenchendo o restante da **caixa** (area de layout) atual |
| `N+++` | Gera no minimo N copias, preenchendo o restante da **folha** atual |

### Exemplos de Repeticao

```csv
unit,nome
3,Infantaria
1+,Espaco Vazio
```

- Gera 3 counters "Infantaria"
- Gera pelo menos 1 counter "Espaco Vazio", preenchendo o restante da linha

```csv
unit,nome
2,Elite
0+++,Base
```

- Gera 2 counters "Elite"
- Preenche toda a folha restante com counters "Base"

### Palavras-Chave Especiais em Registros

Em vez de valores, um registro pode conter uma palavra-chave (em MAIUSCULAS) que controla o posicionamento:

| Palavra-Chave | Efeito |
|---|---|
| `ENDBOX` | Pula para a proxima area de layout (caixa), ignorando espacos restantes na caixa atual |
| `ENDROW` | Pula para a proxima linha dentro da caixa atual |

**Exemplo com ENDBOX:**

```csv
counter,texto
3,A
ENDBOX
2,B
```

Aqui, os 3 counters "A" preenchem parte da primeira caixa de layout. O `ENDBOX` forca o inicio na proxima caixa, onde os 2 counters "B" serao colocados.

---

## 7. Substituicao de Texto

### Funcionamento Basico

Quando o ID de uma coluna no cabecalho corresponde ao ID de um elemento de texto no SVG, o conteudo desse elemento e substituido pelo valor da celula correspondente.

**Template SVG:** Elemento de texto com `id="nome"` contendo "placeholder"
**CSV:**
```csv
unit,nome
,Infantaria
```
**Resultado:** O texto "placeholder" e substituido por "Infantaria"

### Substituicao por Padrao `%nome%`

Alem da substituicao direta, e possivel usar marcadores `%nome%` em qualquer texto do template. Se o cabecalho contem uma coluna que corresponde a um "nome valido para substituicao", todos os textos no template que contenham `%nome%` terao essa marcacao substituida pelo valor da celula.

**Exemplo:**
- Template SVG: elemento de texto contendo "Unidade: %tipo% - Forca: %forca%"
- CSV com colunas `tipo` e `forca`
- Resultado: "Unidade: Infantaria - Forca: 5"

Isso funciona quando o ID no cabecalho nao corresponde diretamente a nenhum elemento no SVG por ID (mas e um nome valido para substituicao com `%`).

### Globs (Padroes Curinga)

Os IDs no cabecalho suportam padroes glob para corresponder a multiplos elementos:

| Padrao | Significado |
|---|---|
| `*` | Corresponde a um ou mais caracteres quaisquer |
| `?` | Corresponde a exatamente um caractere qualquer |

**Exemplo:**
```csv
unit,texto-*
,Valor Comum
```

Isso aplicaria "Valor Comum" a todos os elementos cujo ID comeca com "texto-" (como `texto-a`, `texto-b`, `texto-c`).

### Leitura de Arquivo Externo

Se o valor de uma celula comeca com `<<`, o conteudo sera lido do arquivo nomeado apos o `<<`:

```csv
unit,descricao
,<<descricao_longa.txt
```

O conteudo do arquivo `descricao_longa.txt` sera usado como se tivesse sido digitado diretamente na celula. Quebras de linha no arquivo sao preservadas.

---

## 8. Formatacao de Texto

### Marcacao de Texto

Quando a opcao "Text Markup" esta habilitada (padrao), os seguintes formatos sao suportados nos valores de texto:

| Sintaxe | Resultado |
|---|---|
| `*texto*` | **Negrito** |
| `/texto/` | *Italico* |
| `{arquivo.png}` | Imagem inline |

**Exemplo:**
```csv
unit,descricao
,*Elite* - Unidade /especial/
,Tropa com {icone_forca.png} alta
```

### Regras de Formatacao

- Negrito e italico podem ser combinados no mesmo texto
- Formatacao mal formada resulta no texto inteiro sem formatacao
- As marcacoes podem aparecer em qualquer posicao do texto

### Imagens Inline

A sintaxe `{nome_arquivo.png}` insere uma imagem no meio do texto:

- O tamanho da imagem inline e controlado pela opcao "Inline Images Size (%)"
- A posicao vertical e ajustada pela opcao "Inline Image Offset"
- Um caractere placeholder (padrao: "X") e usado para calcular o espaco

**Exemplo com multiplas formatacoes:**
```csv
unit,texto
,{icone.png}*negrito*{icone.png}normal{icone.png}/italico/{icone.png}
```

### Texto Multilinha

Para elementos de texto do tipo "caixa de texto" (flowRoot no SVG, criados arrastando um retangulo com a ferramenta de texto), quebras de linha podem ser inseridas usando `\n`:

```csv
unit,descricao
,Linha 1\nLinha 2\nLinha 3
```

> **Nota:** Quebras de linha com `\n` so funcionam em elementos flowRoot (caixas de texto). Elementos de texto simples (criados com um clique) ignoram o `\n`.

---

## 9. Substituicao de Imagens

### Como Funciona

Quando o ID no cabecalho corresponde ao ID de um elemento `<image>` no SVG, o valor da celula e usado para substituir o arquivo de imagem referenciado (atributo `href` ou `xlink:href`).

### Uso Basico

**Template SVG:** Elemento de imagem com `id="foto"` apontando para "placeholder.png"
**CSV:**
```csv
unit,foto
,soldado.png
,tanque.png
```

**Resultado:** Cada counter tera sua respectiva imagem.

### Caminho das Imagens

O caminho base para imagens e definido pela opcao "Image Path" na interface da extensao. Se especificado, o valor da celula sera relativo a esse diretorio.

### Valor Vazio

Se a celula estiver vazia, a imagem e **removida** do counter (o elemento de imagem nao aparecera).

### Substituicao em Elementos Use/Clone

Quando o ID corresponde a um elemento `<use>` (clone no Inkscape), o valor da celula altera a referencia do clone (`xlink:href`). A posicao e ajustada automaticamente com base nas coordenadas centrais do alvo antigo e do novo.

### Substituicao por Padrao em href

Se o ID no cabecalho nao corresponder diretamente a um elemento de imagem, mas for um nome valido para substituicao, a extensao procura por `%nome%` nos atributos `href` dos elementos de imagem e faz a substituicao.

**Exemplo:**
- Elemento de imagem com href="imagens/%tipo%_frente.png"
- Coluna `tipo` no CSV com valor "guerreiro"
- Resultado: href se torna "imagens/guerreiro_frente.png"

---

## 10. Counters de Dois Lados (Frente e Verso)

### Conceito

Muitos jogos de tabuleiro usam counters com informacoes diferentes na frente e no verso. A extensao suporta isso nativamente, gerando camadas separadas para frente e verso com espelhamento correto para impressao.

### Configuracao no Cabecalho

Use a palavra `BACK` no cabecalho para separar as colunas da frente das colunas do verso:

```csv
unit,ataque,defesa,BACK,ataque_reduzido,defesa_reduzida
```

Tudo a esquerda de `BACK` define a **frente**. Tudo a direita define o **verso**.

### Marcacao nos Registros

Para que um counter tenha verso, a celula na coluna `BACK` deve conter `BACK`, `y`, `Y` ou `yes`:

```csv
unit,combat,move,BACK,combat_back
3,5,4,BACK,3
2,2,3,yes,1
1,7,2,,
```

No exemplo acima:
- Os dois primeiros counters terao frente e verso
- O terceiro counter tera apenas frente (celula BACK vazia)

### Sufixo `>` para Copiar ao Verso

O sufixo `>` em uma coluna do cabecalho indica que o valor deve ser aplicado tanto na frente quanto no verso:

```csv
unit>,combat,move>,BACK,combat_back
3,5,4,BACK,3
```

- `unit>`: O template e copiado para ambos os lados
- `move>`: O valor de movimento aparece em ambos os lados

### Camadas Geradas

A extensao cria camadas separadas para frente e verso:
- **Frente:** Camada com o nome normal (ex: "countersheet_1")
- **Verso:** Camada com sufixo "_back" (ex: "countersheet_1_back"), com os counters espelhados horizontalmente para alinhamento correto na impressao

### Opcao One-Sided Sheets

Se habilitada, frente e verso sao colocados na **mesma camada** em vez de camadas separadas. Util para impressao em face unica.

### Offsets do Verso

As opcoes "Back Side Horizontal Offset" e "Back Side Vertical Offset" permitem deslocar a posicao do verso em relacao a frente, util para ajustes finos de alinhamento na impressao.

### Rotacao

As opcoes "Rotate Fronts" e "Rotate Backs" permitem rotacionar os counters (0, 90, 180 ou -90 graus) independentemente para frente e verso.

---

## 11. Sistema de Layout

### Camada de Layout

O posicionamento dos counters na folha e controlado por uma camada especial no SVG chamada:
- `cs_layout` ou
- `countersheet_layout`

Opcionalmente, pode ter um sufixo (ex: `countersheet_layout_meugrupo`), que corresponde ao parametro "Suffix" na interface.

### Como Funciona

A camada de layout contem **retangulos** que definem as areas (caixas) onde os counters serao posicionados. Os counters preenchem cada retangulo da esquerda para a direita, de cima para baixo.

### Multiplas Caixas

Se a camada de layout contiver varios retangulos, os counters preenchem o primeiro retangulo completamente antes de passar para o proximo. Isso permite criar layouts complexos com areas de tamanhos diferentes na mesma folha.

### Sem Camada de Layout

Se nenhuma camada de layout existir no documento, a extensao utiliza o documento inteiro como uma unica area de layout (descontando margens para marcas de registro, se habilitadas).

### Controle de Fluxo com Palavras-Chave

| Palavra-Chave | Efeito |
|---|---|
| `ENDBOX` | Pula para o proximo retangulo de layout |
| `ENDROW` | Pula para a proxima linha dentro do retangulo atual |

### Multiplas Folhas

Quando todos os retangulos de layout de uma folha estao cheios, a extensao cria automaticamente uma nova folha (nova camada) e continua posicionando os counters restantes.

### Exemplo de Uso

1. Crie uma camada chamada `cs_layout`
2. Nessa camada, desenhe um ou mais retangulos definindo onde os counters devem aparecer
3. A extensao usara essas areas automaticamente

### Espacamento

A opcao "Spacing" na interface define o espaco entre counters adjacentes. O valor padrao e 0mm (counters encostados uns nos outros).

---

## 12. Atributos e Estilos SVG

### Sintaxe de Atributos

A sintaxe `id[atributo]` permite modificar qualquer atributo SVG de um elemento:

```csv
unit,meurect[width],meurect[height],meurect[rx]
,100,50,5
,200,100,10
```

### Sintaxe de Estilos

A sintaxe `id[style:propriedade]` modifica apenas uma propriedade especifica dentro do atributo `style`, mantendo as demais intactas:

```csv
unit,fundo[style:fill],fundo[style:opacity],texto[style:font-size]
,#ff0000,0.8,14px
,blue,1.0,12px
```

### Cores Disponiveis

Os valores de cores podem ser especificados como:
- Nomes de cores SVG: `red`, `blue`, `darkseagreen`, `khaki`, etc.
- Codigos hexadecimais: `#ff0000`, `#00ff00`
- Referencias a gradientes/padroes definidos no SVG: `url(#meu_gradiente)`

### Copiar Atributo de Outro Elemento

Para copiar o valor de um atributo de outro elemento, use o prefixo `<` seguido do ID do elemento de origem:

```csv
unit,rect1[style:fill]
,<rect_modelo
```

Neste exemplo, o fill de `rect1` sera copiado do elemento `rect_modelo`.

### Lookup de Cores em Defs

Quando uma cor referencia um ID (para gradientes ou padroes), a extensao procura na secao `<defs>` do SVG pelo elemento correspondente e usa `url(#id)` como valor.

### Combinacao com Outros Modificadores

Atributos podem ser combinados com o sufixo `>` para aplicar tambem ao verso:

```csv
unit,fundo[style:fill]>,BACK,
,#ff0000,BACK,
```

---

## 13. Opcoes da Interface (INX)

A extensao apresenta uma janela de dialogo no Inkscape com cinco abas de configuracao:

### 13.1. Aba Input (Entrada)

| Opcao | Tipo | Padrao | Descricao |
|---|---|---|---|
| **Data File (CSV)** | Arquivo | - | Caminho para o arquivo CSV com os dados dos counters |
| **Image Path** | Pasta | - | Diretorio base para imagens externas referenciadas no CSV |
| **Text Markup** | Booleano | true | Habilita formatacao de texto (`*negrito*`, `/italico/`) |
| **Only One** | Booleano | false | Ignora os numeros da primeira coluna, gerando apenas 1 de cada counter |

### 13.2. Aba Layout

| Opcao | Tipo | Padrao | Descricao |
|---|---|---|---|
| **Suffix** | Texto | (vazio) | Sufixo para nome das camadas geradas e para selecionar camada de layout |
| **One-Sided Sheets** | Booleano | false | Coloca frente e verso na mesma camada |
| **Folding line** | Booleano | false | Adiciona linha de dobra no meio da folha |
| **Back Side Horizontal Offset** | Texto | 0mm | Deslocamento horizontal do verso |
| **Back Side Vertical Offset** | Texto | 0mm | Deslocamento vertical do verso |
| **Rotate Fronts** | Enum | 0 | Rotacao da frente: 0, 90, 180 ou -90 graus |
| **Rotate Backs** | Enum | 0 | Rotacao do verso: 0, 90, 180 ou -90 graus |

### 13.3. Aba Style (Estilo)

| Opcao | Tipo | Padrao | Descricao |
|---|---|---|---|
| **Registration Marks Length** | Texto | 15mm | Comprimento das marcas de registro (corte) |
| **Registration Marks Distance** | Texto | 2mm | Distancia das marcas em relacao a borda do counter |
| **Full Registration Marks** | Booleano | false | Marcas em todos os 4 lados de cada counter |
| **Registration Marks Both Sides** | Booleano | false | Marcas tambem nas folhas de verso |
| **Outline (Outset Distance)** | Texto | 10mm | Distancia do retangulo de contorno externo |
| **Bleed** | Booleano | false | Estende os graficos do counter alem das bordas |
| **Spacing** | Texto | 0mm | Espaco entre counters adjacentes |
| **Inline Images Size (%)** | Inteiro | 200 | Tamanho das imagens inline em texto (percentual) |
| **Inline Image Placeholder** | Texto | X | Caractere usado como placeholder para imagens inline |
| **Inline Image Offset** | Float | 0.20 | Deslocamento vertical das imagens inline (-1.0 a 1.0) |

### 13.4. Aba Output (Saida)

| Opcao | Tipo | Padrao | Descricao |
|---|---|---|---|
| **ID Bitmap Width** | Inteiro | 56 | Largura (px) dos bitmaps individuais por counter |
| **ID Bitmap Height** | Inteiro | 56 | Altura (px) dos bitmaps individuais por counter |
| **Export Complete Sheets DPI** | Inteiro | 0 | DPI para exportar folhas completas como bitmap (0 = desabilitado) |
| **Bitmap Output Directory** | Texto | (vazio) | Diretorio de saida para bitmaps PNG |
| **PDF Output Directory** | Texto | (vazio) | Diretorio de saida para arquivos PDF |

### 13.5. Aba Debug (Depuracao)

| Opcao | Tipo | Padrao | Descricao |
|---|---|---|---|
| **Log File** | Arquivo | (vazio) | Caminho para arquivo de log de depuracao |

---

## 14. Exportacao (PNG e PDF)

### Exportacao de Counters Individuais (PNG por ID)

Para exportar cada counter como uma imagem PNG individual:

1. Use a coluna `ID` no cabecalho para atribuir um identificador unico a cada counter
2. Configure o diretorio de saida em "Bitmap Output Directory"
3. Ajuste as dimensoes em "ID Bitmap Width" e "ID Bitmap Height"

**Exemplo:**
```csv
unit,nome,ID
,Infantaria,inf_01
,Cavalaria,cav_01
```

Isso gerara os arquivos `inf_01.png` e `cav_01.png` no diretorio especificado, cada um com 56x56 pixels (padrao).

### Exportacao de Folhas Completas (PNG por DPI)

Para exportar cada folha gerada como uma imagem PNG:

1. Configure "Export Complete Sheets DPI" com o DPI desejado (ex: 300)
2. Configure "Bitmap Output Directory" com o diretorio de saida

> **Nota:** Um valor de 0 para DPI desabilita esta funcionalidade.

### Exportacao para PDF

Para exportar as folhas em formato PDF:

1. Configure "PDF Output Directory" com o diretorio de saida
2. Cada folha gerada sera salva como um arquivo PDF separado

### Consideracoes

- A exportacao utiliza o Inkscape em modo linha de comando para converter SVG em PNG/PDF
- Imagens de alta resolucao podem demorar mais para serem geradas
- Certifique-se de que o diretorio de saida existe antes de executar a extensao

---

## 15. Recursos Avancados

### 15.1. Autonumber (Numeracao Automatica)

Se o template SVG contiver um elemento de texto com o ID `autonumber`, cada counter gerado recebera automaticamente um numero sequencial unico, comecando em 1.

Isso e util para identificar counters individuais ou para criar sequencias numeradas sem precisar especificar cada numero no CSV.

**Uso:** Basta criar um elemento de texto no template com `id="autonumber"`. Nenhuma coluna no CSV e necessaria.

### 15.2. Camadas de Background

A extensao reconhece camadas especiais que sao copiadas para cada folha gerada:

| Nome da Camada | Funcao |
|---|---|
| `cs_background_front` | Copiada para cada folha de frente |
| `cs_background_back` | Copiada para cada folha de verso |

Essas camadas podem conter elementos decorativos, bordas, logotipos ou qualquer grafico que deva aparecer em todas as folhas.

#### Substituicoes em Backgrounds

Dentro das camadas de background, os seguintes marcadores sao substituidos automaticamente:

| Marcador | Valor |
|---|---|
| `%SHEET%` | Numero da folha atual |
| `%SHEETS%` | Numero total de folhas |

### 15.3. Estilos Personalizados

A extensao procura elementos especiais no SVG para personalizar o estilo de linhas geradas:

| ID do Elemento | Funcao |
|---|---|
| `cs_regstyle` | Define o estilo das marcas de registro |
| `cs_foldstyle` | Define o estilo da linha de dobra |

Crie um elemento (como uma linha ou retangulo) com esses IDs e aplique o estilo desejado. A extensao usara esse estilo em vez do padrao.

### 15.4. Valores Padrao com `=`

O sufixo `=valor` em um cabecalho define o valor a ser usado quando a celula esta vazia:

```csv
unit,tipo=infantaria,forca=1
,cavalaria,5
,,3
,artilharia,
```

Resultado:
- Primeiro counter: tipo="cavalaria", forca="5"
- Segundo counter: tipo="infantaria" (padrao), forca="3"
- Terceiro counter: tipo="artilharia", forca="1" (padrao)

### 15.5. Multi-Opcao com `-?`

A sintaxe `id-?` permite controlar a visibilidade de multiplos elementos com um unico campo:

```csv
unit,icone-?
,a b c
,b d
,
```

Para cada counter, a extensao:
1. Procura todos os elementos com IDs no padrao `icone-*`
2. Mostra apenas aqueles cujo sufixo esta na lista separada por espacos
3. Oculta todos os demais

### 15.6. Globs em IDs

Os IDs no cabecalho suportam caracteres curinga (glob):

- `*` corresponde a qualquer sequencia de caracteres
- `?` corresponde a um unico caractere

**Exemplo:**
```csv
unit,texto-*[style:fill]
,red
```

Isso altera a cor de preenchimento de **todos** os elementos cujo ID comeca com "texto-".

### 15.7. Elementos Use/Clone

Quando o cabecalho referencia um elemento `<use>` (clone), o valor da celula altera o alvo do clone. A extensao ajusta automaticamente a posicao com base nas coordenadas centrais dos alvos antigo e novo.

### 15.8. Bleed (Sangria)

Quando habilitado, o bleed estende os graficos dos counters alem de suas bordas definidas. Isso e util para impressao profissional onde o corte pode nao ser perfeito - o conteudo extra garante que nao haja bordas brancas.

### 15.9. Marcas de Registro

As marcas de registro sao linhas finas nos cantos dos counters que servem como guia para corte manual. Opcoes disponiveis:

- **Comprimento**: Tamanho das linhas de marcacao
- **Distancia**: Espaco entre a marca e a borda do counter
- **Full**: Marcas em todos os 4 lados (nao apenas nos cantos)
- **Both Sides**: Marcas tambem nas folhas de verso

---

## 16. Exemplos Praticos

### 16.1. Counters de Wargame com Simbolos NATO

Este exemplo demonstra counters militares com simbolos NATO, cores variaveis e opcao de step-loss:

**CSV (`nato_counters.csv`):**
```csv
unit,@,name,size,parent,attack,defend,move,unit[style:fill],icon-rect-*[style:fill],steploss?=n
,inf,1,battalion,23,3,4,4,darkseagreen,seagreen
,arm,112,company,23,4,4,6,darkseagreen,seagreen
,inf,2,battalion,23,2,4,4,khaki,darkkhaki,y
```

**Explicacao:**
- `unit`: Retangulo de fundo do counter (sempre incluso)
- `@`: Template dinamico - cada linha usa um simbolo diferente (inf, arm)
- `name`, `size`, `parent`, `attack`, `defend`, `move`: Textos substituidos
- `unit[style:fill]`: Cor de fundo do counter
- `icon-rect-*[style:fill]`: Cor de preenchimento de todos os retangulos de icone (usando glob)
- `steploss?=n`: Mostra marca de step-loss apenas se valor for "y" (padrao: "n" = oculto)

### 16.2. Counters de Dois Lados

**CSV (`counters-2sides.csv`):**
```csv
unit>,combat,move>,BACK,combat
3,5,4,BACK,3
2,2,3,yes,1
```

**Explicacao:**
- `unit>`: Template copiado para frente E verso
- `combat`: Valor de combate apenas na frente
- `move>`: Movimento aparece em ambos os lados
- `BACK`: Marca divisao entre frente e verso
- `combat` (apos BACK): Valor de combate do verso
- Primeira linha: 3 counters com frente (5/4) e verso (3/4)
- Segunda linha: 2 counters com frente (2/3) e verso (1/3)

### 16.3. Standees (Miniaturas de Papel)

**CSV (`standees.csv`):**
```csv
sif20x20,sif20x20fi,sif20x20ftext,sif20x20fbar[style:fill],sif20x20fbg[style:fill],sif20x20bbg[style:fill]
,artillery_small.png,STANDEE1,khaki,white,ghostwhite
,cavalry.png,STANDEE2,darkgreen,lightyellow,ivory
```

**Explicacao:**
- `sif20x20`: Background do standee (20x20mm)
- `sif20x20fi`: Imagem da frente do standee
- `sif20x20ftext`: Texto identificador
- `sif20x20fbar[style:fill]`: Cor da barra decorativa
- `sif20x20fbg[style:fill]`: Cor de fundo da frente
- `sif20x20bbg[style:fill]`: Cor de fundo do verso

### 16.4. Formatacao de Texto

**CSV (`textformat.csv`):**
```csv
text,example
,{g4452.png}
,*bold text*
,*bold text* normal text /italics text/
,{g4452.png}*bold text*{g4452.png}normal text{g4452.png}/italics text/{g4452.png}
```

**Explicacao:**
- Linha 1: Apenas uma imagem inline
- Linha 2: Texto em negrito
- Linha 3: Combinacao de negrito, texto normal e italico
- Linha 4: Multiplas imagens intercaladas com texto formatado

### 16.5. Uso de ENDBOX com Backgrounds

**CSV (`backgrounds.csv`):**
```csv
counter>,text,BACK,text,
,A,BACK,B,
,C,BACK,D,
ENDBOX
,I,BACK,J,
```

**Explicacao:**
- `counter>`: Template copiado para ambos os lados
- Counters A/B e C/D sao colocados na primeira caixa de layout
- `ENDBOX` forca o proximo counter a comecar na segunda caixa
- Counter I/J e colocado na segunda caixa de layout

### 16.6. Counters com Tamanhos Diferentes

E possivel misturar counters de tamanhos diferentes na mesma folha. Basta usar templates com retangulos de background de tamanhos diferentes e separa-los em grupos distintos no CSV:

```csv
counter_grande,nome
2,Tanque
1,Artilharia

counter_pequeno,nome
6,Infantaria
4,Suporte
```

O primeiro grupo usa o template "counter_grande" e o segundo usa "counter_pequeno". Ambos serao posicionados na mesma folha.

---

## 17. Resolucao de Problemas

### Problemas Comuns

#### A extensao nao aparece no menu do Inkscape

- Verifique se ambos os arquivos (`countersheet.py` e `countersheet.inx`) estao no diretorio correto de extensoes
- Reinicie o Inkscape completamente
- Verifique se a versao do Inkscape e compativel (1.1.2 recomendado)

#### Erro ao executar: arquivo CSV nao encontrado

- Use o caminho completo (absoluto) para o arquivo CSV
- Verifique se o arquivo existe e esta acessivel
- No Windows, use barras normais (`/`) ou barras duplas (`\\`) no caminho

#### Textos nao sao substituidos

- Verifique se o ID do elemento de texto no SVG corresponde exatamente ao nome da coluna no cabecalho
- IDs sao case-sensitive (diferenciam maiusculas de minusculas)
- Verifique se o elemento realmente e um elemento de texto (nao um grupo contendo texto)

#### Imagens nao aparecem ou nao sao substituidas

- Verifique se o caminho da imagem esta correto em relacao ao "Image Path" configurado
- Verifique se o arquivo de imagem existe no local especificado
- Confirme que o ID no cabecalho corresponde a um elemento `<image>` no SVG

#### Counters nao cabem na folha

- Verifique se a camada de layout tem retangulos grandes o suficiente
- A extensao cria folhas adicionais automaticamente quando necessario
- Verifique o valor de "Spacing" - espacamento grande reduz a area disponivel

#### Formatacao de texto (*negrito*, /italico/) nao funciona

- Verifique se a opcao "Text Markup" esta habilitada na aba Input
- Certifique-se de que a marcacao esta bem formada (abre e fecha corretamente)
- Formatacao mal formada resulta em texto sem formatacao

#### Verso nao e gerado

- Certifique-se de que existe `BACK` no cabecalho
- Cada registro que deve ter verso precisa de `BACK`, `y`, `Y` ou `yes` na coluna BACK
- Verifique se existem colunas apos o marcador BACK no cabecalho

#### Erro com caracteres especiais

- Salve o CSV em codificacao UTF-8
- Evite caracteres especiais nos IDs dos elementos SVG
- Cuidado com editores de planilha que alteram a codificacao ao salvar

#### Marcas de registro nao aparecem

- Verifique se "Registration Marks Length" e maior que 0
- As marcas so aparecem quando nao ha camada de layout (usando documento inteiro) ou nas bordas externas dos counters

#### Desempenho lento

- Reducir o numero de counters por execucao
- Simplificar os templates SVG (menos elementos)
- Desabilitar exportacao de bitmaps durante o desenvolvimento
- Usar "Only One" para testes rapidos

### Dicas de Depuracao

1. **Habilite o Log File** na aba Debug para ver informacoes detalhadas sobre o processamento
2. **Use "Only One"** para gerar apenas um de cada counter durante o desenvolvimento
3. **Verifique os IDs** no editor XML do Inkscape (Edit > XML Editor)
4. **Comece simples**: crie um CSV minimo com poucos counters e va adicionando complexidade gradualmente
5. **Consulte os exemplos**: os arquivos na pasta `templates/` e `svgtests/input/` sao referencias uteis

---

## Referencias

- [Repositorio no GitHub](https://github.com/lifelike/countersheetsextension)
- [Wiki do Projeto](https://github.com/lifelike/countersheetsextension/wiki/)
- [Instrucoes de Instalacao Detalhadas](https://github.com/lifelike/countersheetsextension/wiki/Install)
- [Changelogs](https://github.com/lifelike/countersheetsextension/wiki/Changelogs)

---

*Documentacao gerada com base no codigo-fonte versao compativel com Inkscape 1.1.2.*
*Licenca da documentacao: Creative Commons Attribution 3.0*
