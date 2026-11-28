---
title: "A IA fez os caçadores de bugs de cripto acharem mais falhas — e as plataformas agora usam IA para dar conta do volume"
description: "Os relatos de bug bounty dispararam com os modelos de fronteira: na HackenProof, de 2.564 por mês em dezembro de 2025 para um pico de 7.785 em maio. A HackerOne teve o maior volume da história no 3º trimestre, 130% acima do ano anterior. A resposta veio de dentro: 70% dos envios da HackenProof são triados sem nenhum humano no circuito — em boa parte spam e duplicata —, e o programa da Firedancer passou a exigir 1 SOL queimado por relato."
pubDate: 2026-11-27
tags: ["ia", "blockchain", "segurança", "cripto"]
cover: "/images/news/ia-bug-bounty-cripto-triagem-autonoma.jpg"
---

Um bug bounty funciona com uma troca simples: a plataforma paga quem achar a falha antes de alguém explorá-la. Em 2026, quem acha ficou muito mais rápido. Modelos de fronteira passaram a ler código e a seguir caminhos de ataque com competência suficiente para transformar qualquer pesquisador em uma equipe — e o resultado chegou às centrais de triagem como uma enxurrada.

As plataformas de bug bounty que atendem cripto publicaram, nas últimas semanas, os números desse ano — todos autorreportados, sem auditoria externa. Não são de detecção: são de **fila**.

## O dilúvio em números

| Plataforma | O que publicou | Número |
|---|---|---|
| HackenProof | relatos por mês | **2.564** em dez/2025 → pico de **7.785** em maio/2026; depois entre **5.700 e 6.700** |
| HackenProof | triagem sem humano | **70%** dos envios hoje, meta de **85%** até o fim de 2026 |
| HackerOne | volume do 3º trimestre | **+130%** sobre o ano anterior e **+22%** sobre o 2º trimestre |
| HackerOne | críticos validados em 24h | **92%**, em outubro |
| Immunefi | envios nos 9 primeiros meses | **+136%**, com os achados válidos únicos **dobrando** |
| Immunefi | duplicatas desde abril | **1 em cada 4** repetia um bug já confirmado |

A leitura fácil seria "IA gera spam". Os dados das plataformas dizem o contrário. *"The obvious suspect was low-effort AI spam. The data said otherwise: most of the new reports were valid findings."* — "O suspeito óbvio era spam de baixo esforço feito por IA. Os dados disseram outra coisa: a maioria dos relatos novos era de achados válidos", escreveu a HackenProof no seu [post técnico de outubro](https://hackenproof.com/blog/autonomous-ai-triage/).

O problema era outro: repetição. No caso que a empresa usa como exemplo, **uma única vulnerabilidade real chegou como mais de 40 relatos separados**, cada um descrevendo o mesmo bug de um jeito diferente. Spam se filtra em segundos. Quarenta versões do mesmo achado válido exigem que alguém leia, compare e responda — quarenta vezes.

## Fevereiro foi o divisor

As três plataformas apontam o mesmo mês. Até **janeiro de 2026**, a HackerOne descreve o ambiente como "human-only submission" — só humanos enviavam. Em **fevereiro**, com modelos mais capazes na mão de todo mundo, o volume explodiu: a HackerOne registrou uma alta de mais de 100% na indústria e a HackenProof diz que a virada veio com o **Claude Opus 4.6**, que passou a trabalhar em bases de código maiores e a sustentar tarefas por mais tempo.

O efeito não é uniforme: programas **públicos** sentem mais que os privados, e os que têm repositórios de código aberto no escopo sentem mais ainda — várias pessoas rodam a mesma varredura contra o mesmo código e chegam à mesma conclusão. Daí a duplicata em série.

## O gargalo não era spam, era julgamento

A HackenProof tentou três soluções antes de automatizar a triagem, e só a terceira funcionou:

1. **Dar alavanca aos triadores.** Em março, lançou um servidor MCP com 16 ferramentas para assistentes de IA puxarem contexto de relato, checar escopo e agir. Cada triador ficou mais rápido — e continuou sendo uma pessoa lendo milhares de relatos por mês.
2. **Punir o spam.** Criou pontos de reputação: enviar lixo queima a reputação, e quem queima demais perde o direito de enviar. Falhou pelo motivo mais inesperado: *"There was no junk to punish."* ("Não havia lixo para punir".)
3. **Cobrar pelo envio.** A partir de junho, o pesquisador passou a apostar para enviar: relato inválido perde a aposta, válido recebe de volta com o prêmio. Cortou volume de verdade — e outras plataformas adotaram o modelo rápido.

A conclusão da empresa cabe em uma frase: *"Spam was never the bottleneck. Judgment was."* ("O spam nunca foi o gargalo. O julgamento era.")

Daí veio o triador automático, montado como um grafo de nove estágios que vai do mais barato ao mais caro: carregar o relato e o escopo, buscar precedentes, checar duplicata, triar lixo óbvio com um modelo barato, tentar reproduzir em sandbox, julgar os casos difíceis com um modelo profundo, **argumentar a favor do pesquisador**, propor o desfecho e registrar quem decidiu. Duas travas importam: um modelo barato só fecha um relato com **duas amostras independentes** concordando, e nenhum relato é encerrado sem um comentário escrito para o pesquisador — que nunca revela o relato de outra pessoa.

Hoje, **70% dos envios são triados sem nenhum humano no circuito**. Mas o próprio texto separa as coisas: *"A valid finding reaches a human"* ("um achado válido chega a uma pessoa"). O que roda sozinho é o que já foi julgado antes ou o que é lixo evidente: famílias de duplicata seguem precedente, e o lixo claro é descartado por um modelo barato, **sem julgamento anterior**. E o que muda de verdade é que decisões aprovadas por gente viram precedente para as próximas.

## O outro lado: quem já processava muito

A HackerOne, que atende programas de cripto e de fora dela, descreve a mesma curva em outra escala. O 3º trimestre foi o de maior volume da história e também o de maior capacidade de triagem: **130% de crescimento no ano**, **22% sobre o trimestre anterior**, e outubro logo abaixo do pico de setembro. Em outubro, a **vazão de triagem** — quantos relatos saem do estado "novo" para um desfecho — ficou em cerca de **2,4 vezes** a do mesmo mês do ano anterior, e **92% dos relatos críticos novos foram validados em menos de 24 horas**.

O arsenal é parecido: os agentes da plataforma fecham casos óbvios — spam, duplicata, informativo, "não se aplica" — e já processam **quase 50% do volume total**, com acurácia igual ou melhor que a dos analistas humanos nesses vereditos simples. Contesta um fechamento automático e o caso volta para uma pessoa. Tony Lee, vice-presidente de operações, diz esperar que os relatos continuem subindo *"for the foreseeable future"*.

A HackerOne também passou a exigir **verificação de identidade** para enviar a programas de bounty e deu aos clientes mais controle sobre o volume dos programas públicos. É o mesmo movimento da HackenProof por outro caminho: **encarecer o envio antes de acelerar a análise**.

## Immunefi: o custo de chegar em segundo

A Immunefi mede o problema pelo bolso do pesquisador. Além dos **+136% de envios** em nove meses, a plataforma aponta que a taxa de achados válidos únicos dobrou no período. E o dado que dói: **uma em cada quatro duplicatas desde abril repetiu um bug já confirmado**.

*"AI made reports cheap, but it didn't make good reports cheap"*, disse o CEO **Mitchell Amador** — "a IA barateou relatos, mas não barateou bons relatos". A solução da casa: um verificador que compara o rascunho com o histórico da plataforma antes do envio, com veredito em cerca de três minutos — e sem taxa quando o rascunho passa. No teste fechado com 24 pesquisadores, o grupo que usou a ferramenta teve taxa de acerto **2,5 vezes maior** e foi fechado como duplicata **63% menos vezes**. A própria empresa ressalva: é um grupo pequeno, e o resultado descreve o que aconteceu, não uma promessa.

O pano de fundo: segundo a DefiLlama, foram **290 hacks** nos nove primeiros meses de 2026, contra **111** um ano antes. Relatos sobem porque ataques sobem — e a IA acelera os dois lados. O blog já mostrou essa corrida no [Mantis, do Google](/posts/google-mantis-ia-vulnerabilidades-open-source/), que usa agentes para achar e corrigir falhas em código aberto, e no [Astra, da OpenAI](/posts/openai-astra-limiar-ciberseguranca/), que a empresa diz ser o primeiro modelo a cruzar seu "limiar crítico de cibersegurança".

## Quem paga a conta: 1 SOL queimado por relato

No meio dessa conta apareceu a solução mais direta. O programa de bug bounty da **Firedancer**, o cliente validador de Solana desenvolvido pela Jump Crypto, passou a exigir que o pesquisador **queime SOL para enviar**. Os [termos atualizados em 24 de novembro](https://bounty.firedancer.io/terms) são explícitos: *"Reports require SOL to be burned to prevent spam"* ("relatos exigem SOL queimado para evitar spam") e *"The 1 SOL submission fee is non-refundable, including for duplicate, out-of-scope, or invalid reports"* ("a taxa de envio de 1 SOL não é reembolsável, inclusive para relatos duplicados, fora de escopo ou inválidos") — 1 SOL que não volta, nem quando o relato é duplicado, fora de escopo ou inválido.

O desenho é econômico, não técnico: se gerar um relato com IA custa quase zero, o custo de **submeter** precisa deixar de ser. Queimar o token, em vez de pagar uma taxa que fica com a plataforma, tira o dinheiro de circulação sem que ninguém lucre com o filtro. O risco também é óbvio, e ninguém mediu: taxa fixa pesa muito mais para o pesquisador independente que para uma equipe, e pode afastar justamente quem encontra os bugs difíceis.

## O que isso ensina

Nenhuma delas é sobre a IA achar bug melhor:

- **Detecção virou commodity; julgamento não.** Quando o custo de encontrar cai, o valor se move para quem decide o que é verdadeiro, grave e inédito — e essa decisão continua sendo humana por desenho nas três plataformas.
- **Duplicata é imposto invisível sobre pesquisa.** Um bug achado por 40 pessoas é pago uma vez, com 39 pagando o custo do trabalho. Checar antes do envio ataca esse desperdício melhor que qualquer filtro de spam.
- **O incentivo age no nascimento do relato, não na fila.** Cobrar pelo envio, queimar SOL, exigir identidade: tudo isso muda o comportamento antes da análise — a mesma lição que o [exploit do Tectonic na Cronos](/posts/cronos-tectonic-exploit-75-milhoes/) deixou do outro lado da mesa.

## O que ainda não se sabe

- **Os números são autorreportados.** HackenProof, HackerOne e Immunefi publicam as próprias métricas, sem auditoria externa.
- **"70% sem humano" precisa de contexto.** A fatia inclui justamente os casos que são fechados automaticamente — spam, duplicata, fora de escopo. Os achados válidos, por regra declarada, seguem para uma pessoa.
- **Não se sabe quantos relatos válidos foram fechados por erro**, quantos foram reabertos nem a taxa de recurso bem-sucedido em cada plataforma.
- **O efeito da taxa de 1 SOL não foi medido** por nenhuma das fontes.
- **Não existe recorte do Brasil.** Nenhuma das três publica número por país ou por idioma.
- **O número do dia varia com a fonte.** A Cointelegraph calcula uma média de cerca de 6.100 relatos por mês no 3º trimestre na HackenProof (2,4 vezes o volume de dezembro, não a vazão de triagem); o post da empresa publica a faixa de 5.700 a 6.700. A conta fecha, mas a faixa é o número oficial.

---

**Fontes primárias:** [HackenProof — "Autonomous AI Triage: How We Built It"](https://hackenproof.com/blog/autonomous-ai-triage/) (22/10/2026) · [HackerOne — "Navigating the AI Wave: How We're Keeping Security Research Meaningful"](https://www.hackerone.com/blog/ai-driven-report-volume-insights-and-actions) (24/11/2026, Tony Lee) · [Immunefi — "Immunefi Studio: The All-in-One Research Suite for the AI era"](https://immunefi.com/blog/company-announcement/immunefi-studio-the-all-in-one-research-suite-for-the-ai-era/) (18/11/2026) · [Firedancer — termos do programa de bug bounty](https://bounty.firedancer.io/terms) (atualizados em 24/11/2026). Reportagem: [Cointelegraph](https://cointelegraph.com/news/ai-driving-flood-of-crypto-bug-reports-now-helping-sort-them) (27/11/2026).
