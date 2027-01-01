# Rubrica de aptidão para FDE

Seis dimensões, cada uma de 0 a 3. A nota vem de evidência, não de cargo nem de tempo de casa.

Escala geral:

- **0:** nenhuma evidência, mesmo depois de perguntar.
- **1:** exposição. Participou, ajudou ou estudou.
- **2:** fez de verdade, com responsabilidade própria, pelo menos uma vez com resultado verificável.
- **3:** fez repetidas vezes, em contexto exigente, com resultado que a pessoa sabe quantificar.

## Dimensões

### 1. Código em produção

O que conta: software que a pessoa escreveu e que usuários reais usam. Aplicativo publicado, serviço em produção, pipeline de dados que roda, contribuição relevante a código aberto.

O que não conta: curso, tutorial, script pessoal sem usuário, low-code apresentado como engenharia.

- Nota 2: mantém código em produção como parte central do trabalho, ou manteve até uns dois anos atrás, com pelo menos um ano fazendo isso.
- Recência conta: quem parou de programar há mais de dois anos fica com nota 1 até voltar a entregar, por mais sênior que tenha sido.
- Nota 3: projetou e entregou sistemas inteiros, decide arquitetura, trabalha em mais de uma camada (frontend, backend, dados).

Pergunta de lacuna: "Qual foi o último sistema que você escreveu e que está no ar? Quantas pessoas usam? Qual parte é sua?"

### 2. Responsabilidade direta pelo cliente

O que conta: falar com o cliente ou usuário sem intermediário, levantar requisito, apresentar, negociar escopo, dar suporte ao que entregou. Cliente interno conta com peso menor. Freelancer e fundador que atende os próprios clientes contam com peso cheio.

- Nota 2: foi o ponto de contato técnico de pelo menos um cliente ou grupo de usuários.
- Nota 3: conduziu relação com clientes corporativos, incluindo gente não técnica e liderança.

Pergunta de lacuna: "Conte uma vez em que você descobriu, conversando com o cliente, que o problema real era outro. O que você mudou?"

### 3. Autonomia de ponta a ponta

A entrevista de ownership de produto alimenta esta dimensão e a seguinte. Ter sido dono de um produto, funcionalidade ou cliente, decidindo o que construir e acompanhando o resultado, é a evidência mais forte. Ter o título de Product Owner sem ter construído nada conta para a dimensão 4, não para esta.


O que conta: ter sido a pessoa responsável por algo desde o problema vago até estar em uso, sem manual e sem alguém quebrando o trabalho em tarefas. Produto próprio lançado é evidência forte.

- Nota 2: conduziu um projeto inteiro sozinho ou como líder técnico.
- Nota 3: faz isso como padrão, em ambiente com pouca estrutura.

Pergunta de lacuna: "Qual projeto você levou do zero até o uso real tendo que decidir sozinho o que construir?"

### 4. Decomposição de problema e visão de negócio

O que conta: transformar um problema mal definido em algo que dá para construir, e ligar o que foi construído a um resultado do negócio (receita, custo, tempo, risco).

- Nota 2: consegue explicar por que construiu o que construiu em termos do negócio do cliente.
- Nota 3: já mudou a direção de um projeto por entender o negócio melhor que o pedido original.

Pergunta de lacuna: "Escolha um projeto seu. Que número do negócio ele moveu, e como você sabe?"

### 5. Dados, integrações e sistemas

O que conta: APIs, integração entre sistemas de terceiros, SQL, pipelines, nuvem, autenticação, implantação. O FDE passa boa parte do tempo ligando o produto ao ambiente bagunçado do cliente.

- Nota 2: já integrou sistemas reais e cuida da própria implantação.
- Nota 3: lida com dado em escala ou com ambiente corporativo restrito (segurança, legado, conformidade).

Pergunta de lacuna: "Qual foi a integração mais chata que você já fez funcionar? O que havia do outro lado?"

### 6. IA, LLM e agentes em produção

O que conta: recurso com LLM ou agente usado por gente real, com avaliação de qualidade, custo e falha. Já aparece na maioria das vagas de mercado e é crítica em laboratório e startup de IA.

- Nota 2: colocou um recurso com LLM em produção e sabe dizer como mediu se funcionava.
- Nota 3: construiu sistemas com agentes ou avaliação sistemática para clientes.

Uso diário de IA no próprio trabalho (assistente de código, agentes, automações) vale nota 1 quando a pessoa dá um exemplo concreto e sabe dizer onde a ferramenta erra. É o mínimo esperado hoje; não ter nem isso é sinal de alerta.

Pergunta de lacuna: "Você já colocou algo com LLM na mão de usuário? Como soube que as respostas eram boas o suficiente?"

## Peso das dimensões

A coluna **mercado** é o padrão e decide o veredito. As outras só ajustam a leitura quando a pessoa tem um tipo de empresa em mente.

Dimensões **críticas** precisam de nota 2 ou mais. Dimensões **importantes** podem ter nota 1 se houver plano curto para subir.

| Dimensão | Mercado | Plataforma de dados | Laboratório de IA | Startup de IA | Setorial |
|---|---|---|---|---|---|
| 1. Código em produção | crítica | crítica | crítica | crítica | crítica |
| 2. Cliente | crítica | importante | crítica | crítica | importante |
| 3. Autonomia | crítica | crítica | crítica | crítica | crítica |
| 4. Decomposição e negócio | importante | crítica | importante | importante | crítica |
| 5. Dados e integrações | importante | crítica | importante | importante | importante |
| 6. IA e LLM | importante | importante | crítica | crítica | importante |

IA e LLM é importante na barra de mercado, mas 12 de 14 vagas analisadas já pedem. Nota 0 nessa dimensão fecha a maior parte das vagas atuais, então trate como a primeira lacuna a atacar.

Laboratório de IA também pede senioridade: cerca de 4 a 5 anos de experiência relevante. Abaixo disso, trate como meta de médio prazo mesmo com notas altas.

Na variante setorial, conhecimento de domínio vindo da carreira anterior conta a favor na dimensão 4.

**Atalho setorial.** Engenheiro forte (código em produção com nota 3) que conhece um setor por dentro e só não teve contato com cliente não deve sair como "ainda não apto". Dê "apto com ajustes" para a variante setorial daquele setor, desde que ela consiga alguma exposição a cliente ou usuário sem sair de onde está: quem passou anos construindo pagamentos é candidato real a FDE em fintech, mesmo sem ter atendido cliente. Deixe claro que o veredito vale para esse setor e que o ajuste é ganhar exposição a cliente.

## Regras de veredito

Aplique à coluna de mercado. Use as variantes para dizer onde o perfil encaixa melhor e pior, não para mudar o veredito.

- **Apto agora:** todas as críticas com 2 ou mais, nenhuma importante com 0, sem eliminatório de logística.
- **Apto com ajustes:** código em produção com 2 ou mais, e no máximo duas outras dimensões abaixo do exigido. Cada uma precisa ser fechável em até uns três meses sem trocar de emprego (um projeto, uma exposição a cliente que dá para conseguir onde ela está, inglês que já é quase suficiente), ou estar apenas mal documentada no perfil. Lacuna que exige mudar de emprego, anos de prática ou uma língua do zero não é ajuste: o veredito é "ainda não apto".
- **Ainda não apto:** código em produção com 0 ou 1, ou três ou mais críticas abaixo de 2. Diga qual lacuna decide.
- **Ainda não apto, com rota adjacente:** é o mesmo veredito "ainda não apto" quando existe uma função que já cabe hoje (veja as funções adjacentes no benchmark). Escreva sempre nesse formato, nomeando a função, e trate como um veredito só: o plano fecha a lacuna e o currículo é para a função adjacente.

Código em produção é a dimensão que mais pesa porque é a única que não se resolve reescrevendo o currículo. Cliente e autonomia muitas vezes existem na história da pessoa e só não estão escritas.

## Lacuna real e lacuna de evidência

Separe sempre as duas, porque o conselho é oposto:

- **Lacuna de evidência:** a pessoa fez, o perfil não mostra. Resolve-se no currículo, em dias.
- **Lacuna real:** a pessoa não fez. Resolve-se com trabalho novo, em meses.

Só classifique como lacuna real depois de perguntar. Se não deu para perguntar, marque como "não verificada".

## Sinais que costumam ser subestimados

Perfis não lineares escondem evidência boa de FDE:

- aplicativo ou produto próprio publicado, com usuários e suporte feito pela própria pessoa;
- freelas e consultoria em que ela levantou o requisito e entregou sozinha;
- ter sido a única pessoa técnica de uma empresa pequena;
- ferramenta interna que virou padrão do time;
- suporte técnico ou atendimento, se hoje ela também programa.

## Sinais que costumam ser superestimados

- título sênior em empresa grande sem contato com cliente;
- muitos certificados e cursos de IA sem nada implantado;
- lista longa de tecnologias em "competências";
- gestão de pessoas sem mão no código nos últimos anos.
