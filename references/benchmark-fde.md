# Benchmark: o que o mercado pede de um FDE

Levantado em 2027-01-01. Vagas mudam: quando houver web disponível, confira a vaga real da empresa-alvo e prefira o texto dela.

O alvo desta skill é o **FDE de mercado**: a função que hoje existe em empresas de software, IA, fintech, jurídico e outros setores. A Palantir entra como origem do método, não como destino. A pessoa é avaliada contra a barra de mercado (seção 2). As variantes (seção 3) só ajustam a leitura quando ela tem um tipo de empresa em mente.

Grau de confiança de cada fonte:

- **Primária:** página de vaga da própria empresa, lida inteira.
- **Trecho:** página oficial da empresa, lida só pelo trecho devolvido na busca.
- **Secundária:** agregador, blog ou curso. Serve de contexto, não de requisito.

## Índice

1. O método que nasceu na Palantir
2. A barra de mercado
3. Variantes por tipo de empresa
4. Funções adjacentes
5. O que reprova
6. Fontes

## 1. O método que nasceu na Palantir

A Palantir popularizou o modelo e o mercado copiou a estratégia, não a empresa. O que se espalhou foram estas práticas, e são elas que um FDE de qualquer empresa precisa saber executar:

- **Embutir-se no cliente.** O engenheiro trabalha dentro da realidade do cliente, com os usuários, até o problema estar resolvido. A vaga de Londres descreve isso como ficar "until the problem is theirs" (primária).
- **Muitas capacidades para um cliente.** O engenheiro de produto constrói uma capacidade para muitos clientes. O FDE habilita muitas capacidades para um cliente só (secundária, descrição recorrente das vagas).
- **Dono do resultado de ponta a ponta.** Da ideia vaga até estar em uso, incluindo arquitetura, código, implantação e adoção (primária).
- **Do usuário ao executivo.** A mesma pessoa conversa com quem opera o sistema e com quem decide o orçamento (primária).
- **Decompor o problema antes de construir.** O processo seletivo pesa mais o recorte do problema do que o código em si (secundária).
- **Agir na ambiguidade.** Decidir com informação incompleta e pouca supervisão (primária).
- **Par técnico e par de negócio.** Na Palantir o FDE se chama Delta e trabalha junto com o Echo (Deployment Strategist), que cuida da missão do cliente e da adoção. A fronteira entre os dois é difusa (secundária). Em empresa menor, uma pessoa só faz os dois papéis.
- **O campo alimenta o produto.** O que se aprende em um cliente volta para o produto e vira capacidade para os próximos.

Uma pessoa pode ter praticado tudo isso sem nunca ter tido o título de FDE. É isso que a avaliação procura.

## 2. A barra de mercado

Um FDE é um engenheiro que programa em produção e responde pelo resultado do cliente. As duas metades são obrigatórias: quem só programa é engenheiro de software, quem só atende cliente é consultor ou implantação.

**Habilidades mais pedidas** em 14 vagas de FDE analisadas em agosto de 2026, em EUA, Reino Unido, Irlanda e Índia (Interview Kickstart, secundária, amostra pequena e sem critério de seleção publicado):

| Habilidade | Vagas |
|---|---|
| Comunicação com stakeholders | 13 de 14 |
| Código em produção | 12 de 14 |
| Desenvolvimento com LLM ou agentes | 12 de 14 |
| Descoberta com o cliente | 11 de 14 |
| Responsabilidade pela adoção | 10 de 14 |
| APIs e integrações | 9 de 14 |
| Infraestrutura em nuvem | 8 de 14 |
| Entrega full-stack, sistemas de dados, segurança | 7 de 14 cada |
| Viagem | 6 de 14 |

**Traços** que líderes de times de FDE dizem ter visto nos melhores (First Round Review, secundária com entrevistas nomeadas):

- não dependem de manual pronto;
- garra ("willingness to eat pain", Shilpa Balaji, ex-Palantir);
- barra técnica alta (os melhores "poderiam ter virado staff engineer", James Honsa, ex-Ironclad);
- entregam continuamente;
- curiosidade sobre como o negócio do cliente funciona.

**Experiência:** varia muito, de recém-formados excepcionais a vários anos de carreira (Pragmatic Engineer, secundária). Nas vagas vistas, a faixa mais comum fica entre 2 e 5 anos de engenharia com alguma exposição a cliente.

**Históricos aceitos como equivalentes:** Founding Engineer, Solutions Engineer, Product Engineer, Solutions Architect, consultoria técnica e pré-vendas técnica (vagas de mercado, secundária).

**Linguagens:** Python aparece em quase tudo, acompanhado de TypeScript/JavaScript, Java ou Go. Espera-se código de produção, em geral nas duas pontas (frontend e backend).

**Tamanho do mercado:** as vagas de FDE quadruplicaram em doze meses (Pragmatic Engineer, secundária).

## 3. Variantes por tipo de empresa

Use só para ajustar a leitura quando a pessoa tiver um alvo. Sem alvo, vale a seção 2.

### Plataforma de dados e software corporativo (inclui a Palantir)

Fonte primária: três vagas de Forward Deployed Software Engineer da Palantir (Chicago, Londres, San Diego).

- Pesa mais: profundidade de engenharia, dados em escala, decisão de arquitetura.
- Experiência mínima baixa: 1 ano ou mais (Chicago), 6 meses ou mais (Londres).
- Formação em computação, matemática, engenharia ou física é preferida.
- Viagem de 25% a 50%.
- Vagas de governo pedem habilitação de segurança, o que na prática exige cidadania do país.
- Mais de dez anos em big tech e postura dogmática foram citados como sinais negativos por quem liderou esse recrutamento (secundária).

### Laboratório de IA

Fontes: OpenAI e Anthropic, por trecho.

- É a variante mais sênior: 5 anos ou mais na OpenAI, 4 ou mais na Anthropic, sempre com responsabilidade direta pelo cliente.
- Pesa mais: LLM em produção, entender como o comportamento do modelo afeta o produto, cliente corporativo.
- A Anthropic valoriza experiência anterior como FDE ou em serviços profissionais e vivência em um setor, como serviços financeiros ou saúde.
- Projeto pessoal com API de LLM ajuda, mas não substitui ter colocado um sistema desses na mão de um cliente.

### Startup de IA

Fontes: vagas da Ramp em agregadores e First Round Review (secundárias).

- O perfil é o "mini-fundador". Jake Stauch (Serval): "são muitas vezes ex-fundadores ou futuros fundadores".
- Pesa mais: produto lançado sozinho, velocidade, agentes, lidar com os primeiros clientes.
- Ramp: fundamentos de ML e IA generativa, mais histórico em soluções, consultoria técnica, FDE ou pré-vendas. Vaga sênior pede 3 anos ou mais de engenharia.
- É a variante mais aberta a caminhos não lineares. Pesa menos o diploma e mais o que a pessoa colocou no ar.

### FDE setorial

Fontes: First Round Review (secundária) e vagas da Ramp (secundária).

- O mesmo método aplicado a um setor: a Ironclad chamava seus FDEs de "legal engineers", a Ramp pede familiaridade com operações financeiras.
- Pesa mais: conhecer o trabalho do cliente por dentro. Quem vem do setor (saúde, jurídico, finanças, logística, varejo) e também programa tem vantagem real aqui.
- É a porta mais realista para quem migra de outra carreira com conhecimento de domínio.

## 4. Funções adjacentes

Títulos próximos de FDE, segundo a Pragmatic Engineer (secundária): Agent Engineer, Solutions Architect, Sales Engineer e Technical Delivery Engineer.

| Função | Encaixa quando a pessoa | Caminho até FDE |
|---|---|---|
| Deployment Strategist | é forte em cliente, análise e negócio, e programa pouco | aumentar a parte de código em produção |
| Solutions Engineer, Sales Engineer | é boa em demonstração e pré-venda técnica | assumir a entrega pós-venda e código que fica em produção |
| Implementation, Technical Delivery | configura e integra produto para clientes | passar de configurar para construir |
| Software Engineer de produto | programa bem e nunca falou com cliente | buscar projeto com exposição direta a cliente |

Tiffany Siu (First Round) observa que algumas buscas por "FDE" na verdade precisam de um engenheiro de software ou de alguém de implantação. Vale ler a vaga, não o título.

## 5. O que reprova

- Nenhuma evidência de código em produção. É o eliminatório mais comum.
- Currículo de lista de tarefas, sem resultado nem cliente.
- Postura dogmática sobre ferramenta ou processo.
- Nunca ter sido responsável por algo do começo ao fim.
- Logística: sem autorização de trabalho no país da vaga, sem disponibilidade de viagem ou inglês insuficiente para conduzir reunião.

## 6. Fontes

Primárias (lidas em 2027-01-01):

- https://jobs.lever.co/palantir/7ea66860-ae93-4139-9388-b7284cb33f37 (Chicago)
- https://jobs.lever.co/palantir/5168e8fd-fec1-4fea-b7a1-81bdaea65850 (Londres)
- https://jobs.lever.co/palantir/84131e3f-455e-47fc-9c11-898d95f09048 (San Diego, governo dos EUA)

Trecho:

- https://openai.com/careers/forward-deployed-engineer-(fde)-sf/
- https://openai.com/careers/forward-deployed-engineer-london/
- https://job-boards.greenhouse.io/anthropic/jobs/4985877008

Secundárias:

- https://review.firstround.com/so-you-want-to-hire-a-forward-deployed-engineer.md
- https://interviewkickstart.com/blogs/articles/forward-deployed-engineer-skills-job-posting-analysis
- https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers
- https://www.datacamp.com/blog/what-is-forward-deployed-engineer
- https://jobs.generalcatalyst.com/companies/ramp-2/jobs/97905779-software-engineer-forward-deployed
- https://www.paraform.com/blog/forward-deployed-engineer-vs-deployment-strategist
