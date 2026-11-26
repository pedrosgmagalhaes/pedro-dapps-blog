---
title: "OpenAI diz ter provado que o expoente da multiplicação de matrizes é 9/4 — o que, se se sustentar, derruba a conjectura de que ele chegaria a 2"
description: "Um preprint da OpenAI de 24 de novembro afirma que o expoente ω é exatamente 9/4 sobre qualquer corpo: para todo n ≥ 2, um circuito que multiplica duas matrizes n × n precisa de pelo menos n^9/4/2 multiplicações ou divisões. Se estiver certo, encerra 57 anos de busca por algoritmos mais rápidos e refuta a conjectura ω = 2. O texto tem formalização em Lean (só circuitos sem divisão), mas a comunidade ainda não emitiu parecer."
pubDate: 2026-11-26
tags: ["ia", "matemática", "algoritmos", "openai"]
cover: "/images/news/openai-prova-expoente-multiplicacao-matrizes.jpg"
---

A OpenAI publicou na terça-feira (24) um preprint de **111 páginas** com a afirmação mais forte que a área de complexidade algébrica viu em décadas: o **expoente da multiplicação de matrizes é exatamente 9/4**, sobre qualquer corpo, e nenhum circuito consegue fazer melhor que isso. Se a prova se sustentar, cai a conjectura **ω = 2** — a aposta que organizou a área desde 1969 — e o assunto sai da lista de problemas abertos.

O texto se chama **"The matrix multiplication exponent is nine fourths"** e está no [repositório `openai/math`](https://github.com/openai/math), onde a empresa arquiva resultados produzidos por um modelo interno não lançado. No Hacker News, chegou ao **topo da página inicial com 669 pontos e 354 comentários** em poucas horas — e a discussão não é sobre o título, é sobre se o argumento fecha.

## O que é o expoente ω

Multiplicar duas matrizes n × n do jeito que se aprende na escola custa **n³** multiplicações. Em 1969, **Volker Strassen** mostrou no artigo *"Gaussian elimination is not optimal"* que dá para fazer em **n^2,807** — dividindo as matrizes em blocos e reaproveitando produtos. A partir daí a área passou a perseguir um número só: o **expoente ω**, a menor potência de n que descreve o custo assintótico da operação.

O melhor limite conhecido até 2026 estava perto de **2,37**. Cada melhoria custou anos de trabalho e rendeu teoremas inteiros. A pergunta que organizava tudo era se ω poderia descer até **2** — ou seja, se para todo ε > 0 existe um algoritmo em O(n^(2+ε)). A resposta da OpenAI é que **não**: existe um piso, e ele fica um quarto de expoente acima do tamanho da saída.

Isso importa fora da matemática porque a multiplicação de matrizes é o tijolo do aprendizado de máquina: treinar uma rede neural é, no fim, encadear produtos de matrizes em GPU. Um piso assintótico não muda o hardware de amanhã, mas fecha a porta que a indústria vinha empurrando há décadas.

## O que o paper afirma, em números

O **Teorema 1.1** diz que, para todo corpo F, o expoente ω_F é **9/4**. A prova vem com uma cota explícita, não só assintótica: para cada **n ≥ 2**, um circuito aritmético formal que multiplica duas matrizes n × n precisa de pelo menos **⌈n^9/4/2⌉** portas de multiplicação ou divisão — e isso contando operações lineares como gratuitas.

Dois corolários acompanham o teorema:

- a **rank de borda geométrica** do tensor de multiplicação de matrizes é de pelo menos **n^9/4**, e sua rank assintótica sobre F **é igual** a n^9/4;
- para matrizes retangulares, a cota vira **max{ab, bc, ca, (abc)^(3/4)}**.

O paper também registra que o resultado contradiz a **conjectura de Strassen para tensores tight**, que previa rank assintótica n² nesse caso.

## Como a prova funciona

A estratégia é indireta e é a parte que dá aula. Suponha que exista um algoritmo que economize uma potência fixa abaixo de 9/4. A partir dele, o paper constrói uma **rede de tensores** que resolve, de forma barata demais, um problema banal de enunciar: dado um conjunto de listas de palavras, dizer se **todos os elementos de cada lista são distintos**.

Esse teste tem um piso conhecido: mesmo com liberdade para compartilhar trabalho entre listas independentes, o volume de rede por bit de entrada cresce com o tamanho das palavras. Um algoritmo de multiplicação de matrizes rápido demais permitiria **comprimir** essas redes repetidamente, até furar o piso. A contradição fecha o argumento.

O detalhe técnico que aparece no meio do caminho: preços de tensores vêm de geometrias — a geometria euclidiana dá razão **2** entre perímetro e rótulo compartilhado, e é preciso uma geometria diferente para chegar a **9/4**. É aí que entram os dois papers companheiros da mesma leva, um sobre **geometria euclidiana no espectro assintótico de tensores** e outro sobre **cotas inferiores de circuitos para ciclo hamiltoniano e o permanente**.

## O limite superior veio antes — e teve exposição de fora

O paper não prova o 9/4 inteiro sozinho: ele prova a **cota inferior** que casa com um limite superior já publicado. Em **2 de outubro de 2026**, a própria OpenAI publicou *"An Upper Bound of 9/4 for the Matrix Multiplication Exponent"*, e a extensão para **todo corpo** veio de **Alimzhan Amanov, Maxim van den Berg e Jeroen Zuiddam** (arXiv:2610.30054), em cima de uma extensão para característica arbitrária de Houxi Lü.

Há também uma exposição **fora da empresa**: o cientista da computação **Amir Shpilka** publicou no ECCC o relatório TR26-281, *"Exposition of OpenAI's matrix multiplication in exponent 9/4 (and an explicit algorithm)"*. Ou seja: antes do anúncio de terça, o limite superior de 9/4 já tinha sido digerido por gente de fora e transformado em algoritmo explícito. É a cota inferior que é nova.

## O que ninguém verificou ainda

Aqui a leitura precisa ser cuidadosa, porque este é o pedaço da matemática em que "publicado" e "conferido" são coisas diferentes.

- **O paper tem formalização em Lean**, ao contrário de boa parte do acervo. O README do próprio paper diz que a formalização cobre o **expoente quadrado para circuitos sem divisão** sobre todo corpo, e que o documento de escopo também declara os expoentes **dual e retangular**. É um escopo mais estreito que o do teorema, que vale para circuitos com divisão.
- **O site independente que acompanha o acervo** ([oai-math-revised](https://mathcommunity.github.io/oai-math-revised/), sem vínculo com a OpenAI) ainda não tem **nenhuma nota** sobre este paper. Em outros casos da mesma leva, esse site registrou correções e problemas apontados por matemáticos.
- **A própria OpenAI pede cautela.** No README do repositório: *"In our view, these manuscripts are best understood as a form of raw research data, rather than polished academic papers"* — em tradução nossa, esses manuscritos são melhor entendidos como dados brutos de pesquisa do que como artigos acadêmicos acabados. E, mais direto: *"Some of the unformalized results could have issues."*
- **O volume é o argumento e o problema.** O acervo agora tem **730 manuscritos em 375 famílias**, com **cerca de 42% dos resultados principais formalizados em Lean** — o número é do próprio README. Em **outubro**, o catálogo tinha **721 manuscritos em 373 famílias** e o mesmo patamar de 42%: em um mês, entraram nove manuscritos e duas famílias. A média declarada de custo por resultado é de **três horas de computação de raciocínio do ChatGPT Pro** com um modelo interno, depois de o modelo ser submetido a cerca de **4.000 problemas**.
- **O título do post no Hacker News já virou discussão.** Ele dizia "Matrix Multiplication is Θ(n^2.25)", o que é impreciso: Θ descreve uma função, não um algoritmo, e o resultado é sobre o **expoente** do problema, não sobre o custo de qualquer algoritmo específico.

Quem acompanha o blog já viu esse enredo três dias atrás: [um matemático afirmou ter provado a hipótese de Riemann com o Claude, com 17,4 milhões de linhas de Lean e nenhuma verificação independente](/posts/claude-hipotese-riemann-prova-lean/). A diferença de escala aqui é o tipo de resultado — não é uma prova isolada de um problema famoso, é a **estrutura de um método** que a OpenAI está usando para atacar centenas de problemas de uma vez.

E há um limite prático que o anúncio não apaga: os algoritmos que realizam esses limites têm constantes gigantescas e não são os que rodam em produção. O ganho, quando existe, é **assintótico** — vale para n grande o bastante para não caber em nenhuma máquina atual.

## O que ainda não se sabe

- **Nenhuma verificação independente da cota inferior foi divulgada até agora.** A formalização em Lean existe e tem escopo declarado; ninguém de fora revisou o argumento completo, com divisão.
- **Não se sabe** se o enunciado formalizado corresponde exatamente ao teorema como os teóricos da complexidade o formulam — o Lean confere que o teorema segue do enunciado, não que o enunciado é o problema.
- **Não há prazo nem compromisso** de submissão a periódico ou conferência, nem de revisão por pares.
- **Não se sabe** o impacto sobre a fronteira prática: se a cota se mantiver, a área perde o incentivo de perseguir algoritmos com expoente menor, mas mantém todo o trabalho de constantes, esparsidade e hardware.
- **Não verifiquei** o repositório de formalização linha a linha, nem se os arquivos Lean compilam numa versão pública conhecida do assistente.

Se a prova passar pelo escrutínio, o dia 24 de novembro de 2026 entra na história da computação como o dia em que um limite que todo mundo acreditava ser 2 foi fixado em 2,25 — por um modelo que ninguém pode usar, num artigo que ninguém leu inteiro.

---

**Fonte primária:** [OpenAI — "The matrix multiplication exponent is nine fourths"](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) (24/11/2026), com o [README do acervo](https://github.com/openai/math) e a [página do paper no oai-math-revised](https://mathcommunity.github.io/oai-math-revised/papers/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/). Limite superior anterior: [OpenAI — "An Upper Bound of 9/4 for the Matrix Multiplication Exponent"](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026) (02/10/2026) e Amanov, van den Berg e Zuiddam, arXiv:2610.30054. Exposição independente: Amir Shpilka, ECCC TR26-281. Discussão: [Hacker News](https://news.ycombinator.com/item?id=50637220) (25/11/2026, 669 pontos, 354 comentários).
