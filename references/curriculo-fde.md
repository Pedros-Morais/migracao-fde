# Currículo de FDE baseado em resultados

O currículo precisa responder a duas perguntas em trinta segundos: essa pessoa programa em produção? Ela resolve problema de cliente de ponta a ponta? Tudo que não ajuda nessas duas respostas sai.

Este arquivo define o conteúdo. O currículo é entregue sempre em quatro versões (espanhol, inglês dos EUA, português do Brasil e modelo europeu), e a forma de cada uma está em `modelos-de-curriculo.md`. Os exemplos abaixo estão em inglês só para ilustrar.

## 1. Minerar métricas

A maioria das pessoas tem números e nunca os escreveu. Para cada experiência que vai entrar, pergunte o que faltar desta lista:

- **Escala:** quantos usuários, clientes, requisições, registros, lojas, países?
- **Antes e depois:** quanto tempo levava antes e quanto leva agora? Quantos erros, chamados, passos manuais?
- **Dinheiro:** gerou ou protegeu receita? Cortou custo? Fechou ou renovou contrato?
- **Velocidade:** em quanto tempo saiu do zero até estar em uso?
- **Adoção:** quantas pessoas passaram a usar? Substituiu o quê?
- **Qualidade:** nota na loja, taxa de falha, disponibilidade, tempo de resposta?
- **Tamanho da sua parte:** fez sozinho ou em time de quantos? O que era seu?

Como tratar a resposta:

| A pessoa diz | O que fazer |
|---|---|
| Número exato que ela sabe defender | Usar como está |
| "Mais ou menos X" | Usar arredondado para baixo, com "~" ou "mais de", depois de confirmar com ela |
| "Não sei o número" | Perguntar se dá para consultar (painel, loja, repositório). Se não der, usar escopo concreto sem percentual |
| Número que é do time ou da empresa | Deixar claro que é do time ("contribuiu para") ou tirar |
| Nada mensurável | Descrever o que foi entregue e para quem. Um bullet honesto sem número vale mais que um número inventado |

Nunca complete um número por conta própria, nem "para ilustrar". Se precisar mostrar o formato, use `[X]` e peça o valor.

## 2. Escrever os bullets

Formato: **resultado, o que você construiu, para quem ou em que contexto.**

Comece pelo verbo no passado, sem "responsável por".

Antes: `Responsible for integrations with payment providers.`

Depois: `Built the payment integration for [N] merchants across 2 providers, cutting failed checkouts from [X]% to [Y]%.`

Antes: `Worked on the mobile app using React Native and Supabase.`

Depois: `Designed, built and shipped a React Native + Supabase app solo, from first user interview to App Store release in [N] weeks; [N] active users.`

Os colchetes marcam valores que a pessoa precisa fornecer. O currículo final não pode conter colchetes.

Para FDE, os melhores bullets contam a história inteira: qual problema do cliente foi entendido, o que foi construído, onde foi implantado e o que mudou depois. Dê preferência a bullets que mostrem:

- contato direto com o cliente ou usuário;
- decisão tomada com informação incompleta;
- algo entregue rápido e que ficou em uso;
- integração com sistema que não era seu;
- IA ou LLM em uso real, com a forma de medir.

De três a cinco bullets por experiência recente, de um a dois nas antigas. Um bullet ocupa no máximo duas linhas.

## 3. Estrutura

Uma coluna, nesta ordem:

1. **Cabeçalho:** nome, cidade e país, e-mail, LinkedIn, GitHub ou portfólio. Sem foto, endereço completo, idade ou estado civil.
2. **Resumo:** opcional, no máximo duas linhas. Só vale a pena para quem está migrando, porque explica a transição. Exemplo de forma: `Software engineer who ships end to end and works directly with customers. [N] years building [tipo de produto]; now focused on forward deployed roles.`
3. **Experience:** ordem cronológica inversa. Empresa, cargo, local, período.
4. **Projects:** para produto próprio, código aberto e trabalhos que provam autonomia. Para quem migra, esta seção pode valer mais que a experiência formal e pode subir para antes dela.
5. **Skills:** uma ou duas linhas agrupadas (Languages, Frameworks, Data and Cloud, AI). Só o que a pessoa defenderia numa entrevista técnica.
6. **Education:** curta. Certificações só se a vaga pedir.
7. **Languages:** idiomas e nível, quando a pessoa não for nativa em inglês.

O desenho em texto puro de cada versão está em `modelos-de-curriculo.md`. Quando o perfil não traz um dado que o modelo pede, como a cidade de um emprego ou o ano de um projeto, deixe de fora em vez de supor.

## 4. Regras de limpeza

- Uma página. Duas só com mais de dez anos de experiência relevante.
- Uma fonte, preto sobre branco, sem ícones, barras de nível, gráficos, tabelas ou colunas. Isso lê bem para gente e para sistema de triagem.
- Títulos de seção padrão de cada versão, como estão em `modelos-de-curriculo.md`, para o sistema de triagem reconhecer.
- Datas em um formato só (`Mar 2023 – Present`).
- Sem pronome pessoal, sem adjetivo sobre si mesmo ("passionate", "results-driven"), sem jargão vazio.
- Nomes de tecnologia escritos como o fabricante escreve.
- Uma grafia só dentro de cada versão (americana na versão dos EUA, britânica no modelo europeu).

## 5. Versão de mercado e adaptações

A versão padrão do currículo é a de mercado: serve para qualquer vaga de FDE e mostra, nesta ordem de destaque, código em produção, responsabilidade pelo cliente e entrega de ponta a ponta.

Adapte só quando a pessoa tiver um tipo de empresa em mente:

| Variante | Puxar para cima |
|---|---|
| Plataforma de dados | profundidade de engenharia, dados em escala, decisões de arquitetura, problema ambíguo resolvido |
| Laboratório de IA | LLM em produção, cliente corporativo, avaliação de qualidade |
| Startup de IA | produto lançado sozinho, velocidade, primeiros clientes, agentes |
| Setorial | conhecimento do setor, o trabalho do cliente que a pessoa entende por dentro |
| Função adjacente | o que a função pede, com a mesma regra de evidência |

Adaptar é reordenar e escolher o que entra. Não é mudar os fatos.

Quando a experiência tiver trabalhos para clientes e produto próprio, separe os dois em grupos (`Customer deployments` e `Own product`). O primeiro grupo é o que mais se parece com o dia a dia de um FDE e deve vir antes.

## 6. Conferir antes de entregar

Faça esta conferência por conta própria, sem mostrar a lista:

- cada bullet tem origem no perfil ou na conversa;
- nenhum colchete, campo a preencher, número sem confirmação ou afirmação que a pessoa não saberia defender;
- cargos, empresas, datas e formação estão exatamente como no LinkedIn, sem promover nem supor (se o perfil diz "Administração", não escreva "Bachelor's degree");
- pelo menos metade dos bullets tem número ou escopo concreto;
- a primeira metade da página já mostra código em produção e contato com cliente;
- cabe em uma página (duas no modelo europeu);
- as quatro versões têm os mesmos fatos, e nenhuma tradução ficou mais forte que o original.

## 7. Dúvidas se resolvem antes, não depois

Se um número foi arredondado por você, um verbo é interpretação sua ou um detalhe não foi dito pela pessoa, pergunte antes de escrever. Sem confirmação, a linha fica de fora. Não entregue currículo com linha duvidosa e um aviso para ela conferir depois: a pessoa envia do jeito que recebeu.

Cada bullet vira pergunta de entrevista. Se a pessoa não consegue contar a história de uma linha em dois minutos, a linha sai.

## 8. Ajustes no LinkedIn

Ofereça no plano de próximas etapas e escreva só se a pessoa quiser: o texto pronto do título e da seção Sobre, na língua do perfil dela, para o perfil contar a mesma história do currículo. Não altere o perfil por conta própria.
