---
title: "1Password invadida: o ataque passou pelo GitHub de um funcionário e o código malicioso rodou no backend"
description: "A 1Password confirmou que um invasor entrou em sistemas internos na semana passada e copiou nomes e e-mails de login de parte dos clientes. O caminho foi uma conta corporativa do GitHub usada para empurrar código malicioso aos serviços de backend — e também atingiu o CI/CD, que guarda credenciais de infraestrutura. Os cofres e as chaves não foram afetados."
pubDate: 2026-11-26
tags: ["segurança", "dev", "senhas", "supply-chain"]
cover: "/images/news/1password-invasao-backend-github-ci-cd.jpg"
---

A **1Password** divulgou na quarta-feira (25) o que ela chama de "incidente de segurança envolvendo os sistemas de backend" da empresa. Um invasor entrou em parte da infraestrutura interna, copiou dados de conta de uma parcela dos clientes — **nomes e e-mails usados para entrar no 1Password** entre eles — e saiu com código-fonte de repositórios privados e acesso ao sistema de build da companhia. O que **não** foi tocado, segundo a empresa, são os cofres: os itens dentro deles, as chaves que os protegem e a Secret Key continuam fora do alcance do atacante.

A frase do anúncio é explícita: *"Your vault data, the items in them, and the keys that protect them are safe and were not affected."* O texto também afirma que *"at no time were customer vault contents accessed by, or available to, the attacker"*.

O caso é o segundo maior assunto de tecnologia do dia no Hacker News, com **1.460 pontos e 633 comentários** até as 8h30 desta quinta (26) — e a discussão de lá não é sobre o cofre, é sobre o pipeline.

## O que foi copiado

A 1Password descreve a ação como o download de registros administrativos de "um subconjunto" de usuários. A lista publicada é esta:

- nomes e e-mails de login;
- identificadores de conta e de usuário;
- data de criação da conta e do último login;
- chaves públicas (públicas por design, sem impacto na segurança);
- parâmetros do protocolo **SRP** (*Secure Remote Password*), que não servem para acessar a conta;
- tokens presentes em alguns e-mails de convite, provisionamento e recuperação de conta;
- metadados internos não secretos, como identificadores numéricos de versão e de arquivo.

A empresa não informou **quantos** clientes estão nesse subconjunto. É a crítica mais repetida na thread do Hacker News: "um subconjunto" pode ser 0,01% ou 75%, e o cliente não tem como saber se está dentro dele.

## Por que o cofre ficou de fora

Não é sorte de arquitetura: é o desenho do produto. A 1Password **não armazena a senha da conta nem a Secret Key** — as duas coisas ficam só com o usuário, e a chave que abre o cofre é derivada delas no aparelho. Um invasor que entra nos servidores encontra o cofre cifrado e não tem com o que abri-lo. As chaves de recuperação de conta também não foram afetadas, e os aplicativos e extensões de navegador continuam funcionando normalmente.

O ponto que a empresa faz questão de repetir: **não há nada para o usuário trocar**. Senha, Secret Key e itens do cofre seguem válidos.

## O caminho do ataque: do GitHub ao backend

Segundo a cronologia divulgada, a investigação começou em **19 de novembro**, quando a 1Password viu sinais de que um invasor havia obtido acesso à **conta corporativa do GitHub de um funcionário**. Dali, o atacante:

1. acessou código-fonte de repositórios privados;
2. empurrou código malicioso para serviços de backend — que, ao rodar, baixaram os dados administrativos dos clientes;
3. chegou ao **CI/CD**, o sistema que compila e publica o produto.

O trecho central do anúncio: *"The actor used the account to access source code and push malicious code to backend services, which downloaded administrative data pertaining to our customers."*

É aqui que o caso deixa de ser "só" um vazamento de e-mails. O próprio texto admite: *"CI/CD contains infrastructure related secrets in order for our product to work"* — o CI/CD "contém segredos de infraestrutura necessários para o produto funcionar", em tradução nossa. E o código-fonte copiado não tem dados de cliente, mas também não é inofensivo. Quem tem o código e o pipeline pode, em tese, estudar falhas e chegar ao aplicativo que o cliente instala. A 1Password diz ter rotacionado **todas** as credenciais que podem ter sido expostas e afirma que não há impacto na disponibilidade ou na segurança do produto.

Nenhum detalhe foi dado sobre **como** a conta do funcionário foi comprometida — se por phishing, malware na máquina ou token vazado. A menção a "token" no singular sugere um token de acesso pessoal do GitHub, mas isso é leitura da comunidade, não afirmação da empresa.

## O que mudou na prática

- conta GitHub afetada desativada, token roubado revogado e os acessos criados pelo invasor removidos;
- rotação de credenciais internas e reforço de controles no GitHub, no CI/CD e nos endpoints, com novas detecções para esse tipo de ataque;
- **códigos de convite e recuperação passaram de 6 dígitos numéricos para 10 caracteres alfanuméricos** — a 1Password diz que isso torna a adivinhação por força bruta "praticamente impossível" (*"This makes brute force guessing practically impossible."*, em tradução nossa). O token sozinho nunca bastou: ele só vale junto com login por SSO ou com o código de seis dígitos enviado ao e-mail cadastrado;
- contratação de especialistas independentes em segurança cibernética para validar a contenção;
- checagem interna sem evidência de tomada de conta de clientes com os tokens expostos.

A empresa diz que vai manter o comunicado atualizado caso algo mude.

## O que fazer agora

O risco real para o usuário comum é **phishing**, e ele já está acontecendo. Com nome e e-mail em mãos, o golpista monta mensagens convincentes sobre convites, compartilhamentos e recuperação de conta. Nas discussões desta quinta, usuários relatam e-mails falsos citando o endereço cadastrado e até o nome do titular.

As regras que a 1Password repete no anúncio:

- desconfie de qualquer mensagem inesperada sobre 1Password, convite ou recuperação de conta;
- a empresa **nunca** pede sua senha de conta nem sua Secret Key;
- digite senha e Secret Key apenas no aplicativo oficial ou no site oficial, com o endereço digitado por você;
- a Secret Key só é necessária na primeira entrada em um aparelho ou navegador novo;
- dúvida? Escreva para support@1password.com.

Vale lembrar o padrão que o blog já cobriu: o [RevStealer disfarçado de app do Claude](/posts/revstealer-claude-falso-roubo-carteiras/) roubava justamente senhas e carteiras de cripto, e a [Operação Asterix](/posts/operacao-asterix-phishing-cripto-ia/) mostrou como um e-mail bem feito basta para abrir a porta. O mesmo tipo de isca deve aparecer agora com a marca 1Password.

## O que ainda não se sabe

- **Quantos clientes** tiveram dados copiados. "Um subconjunto" não é número.
- **Como** a conta corporativa do GitHub foi tomada — a empresa não detalhou.
- Se o **código malicioso chegou** a alguma versão distribuída a clientes. A 1Password afirma que não há evidência de comprometimento, mas não publicou auditoria externa nem laudo de terceiros.
- **Se os cofres cifrados chegaram a ser copiados.** O comunicado afirma que o conteúdo não foi acessado nem ficou disponível ao invasor, mas não diz se arquivos cifrados saíram dos servidores — e, sem a Secret Key, copiá-los não abre nada.
- Há uma divergência de data entre as fontes: a [Decrypt](https://decrypt.co/384002/1password-breach-vaults-phishing-emails) fala em divulgação "na terça-feira", enquanto o comunicado da 1Password está datado de **25 de novembro**, quarta-feira. A data do comunicado é a que vale.

Enquanto isso, o produto que guarda as chaves de tudo continua sendo o mesmo alvo óbvio — e a lição do dia não está na criptografia do cofre, e sim em quem consegue empurrar código para o servidor.

---

**Fonte primária:** [1Password — "Update on a security incident involving 1Password's backend systems"](https://1password.com/blog/update-on-nov-2026-security-incident) (25/11/2026). Reportagem: [Decrypt](https://decrypt.co/384002/1password-breach-vaults-phishing-emails) e [Cointelegraph](https://cointelegraph.com/news/1password-hacker-stole-customer-names-and-emails-but-vaults-safe) (25 e 26/11/2026). Discussão: [Hacker News](https://news.ycombinator.com/item?id=50644817) (1.460 pontos, 633 comentários às 8h30 de 26/11/2026).
