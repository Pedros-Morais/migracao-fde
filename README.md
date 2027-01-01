# migracao-fde

Skill para o Claude que conversa com você, avalia com honestidade se você está apto a migrar de carreira para **Forward Deployed Engineer (FDE)** e, se estiver, devolve o seu currículo baseado em resultados em quatro versões.

O alvo é o FDE de mercado. A função nasceu na Palantir e se espalhou para empresas de software, IA, fintech, jurídico, saúde e outros setores. A skill avalia contra a barra comum do mercado e trata a Palantir como uma variante entre outras.

## O que você recebe

- **Leitura inicial** logo depois de mandar o perfil: perto, no meio do caminho ou longe de FDE.
- **Veredito** com seis notas de 0 a 3: código em produção, contato com cliente, autonomia, negócio, dados e integrações, IA.
- **Currículo em quatro versões**, no próprio chat: Español, US English, Português (Brasil) e modelo europeu (estrutura do Europass).
- **Plano de próximas etapas** com prazo e resultado verificável.
- **Sob pedido:** arquivo `.docx` de cada versão, treino de entrevista e texto para o LinkedIn.

## Instalação

A skill funciona no Claude Code e em qualquer cliente do Claude que carregue skills de uma pasta.

Para todos os seus projetos:

```bash
git clone https://github.com/Pedros-Morais/migracao-fde.git ~/.claude/skills/migracao-fde
```

Só para um projeto:

```bash
git clone https://github.com/Pedros-Morais/migracao-fde.git .claude/skills/migracao-fde
```

## Como usar

Abra uma conversa e chame:

```
/migracao-fde
```

Depois mande o seu perfil de uma destas formas:

- o PDF do LinkedIn (no seu perfil: Mais → Salvar como PDF);
- o texto das seções Sobre e Experiência colado;
- o seu currículo atual.

A skill não abre o link do LinkedIn, porque a página exige login.

## Como a conversa acontece

1. **Primeira leitura.** Você recebe a leitura inicial antes de qualquer pergunta.
2. **Entrevista em quatro temas**, um por mensagem, com até três perguntas cada: carreira, uso de IA, ownership de produto e skills.
3. **Veredito e números.** O veredito vem com as seis notas e com as perguntas que faltam para quantificar os seus resultados.
4. **Currículo.** As quatro versões, com a recomendada para o seu caso em primeiro lugar.
5. **Plano.** De três a cinco etapas, mais um resumo para você guardar e colar quando voltar.

Se você estiver com pressa, diga isso: a entrevista vira uma mensagem só, com uma pergunta de cada tema.

## Os quatro vereditos

| Veredito | O que significa |
|---|---|
| Apto agora | O perfil passa na triagem de FDE como está. |
| Apto com ajustes | Faltam ajustes que fecham em cerca de três meses sem trocar de emprego. |
| Ainda não apto | Falta algo que leva mais tempo. Você recebe um plano de 30, 60 e 90 dias. |
| Ainda não apto, com rota adjacente | Existe uma função que já cabe hoje, como Deployment Strategist ou Solutions Engineer, e o currículo sai para ela. |

## O que a skill não faz

- **Não inventa.** Cada linha do currículo vem do seu perfil ou do que você disse na conversa. Número que você não deu não entra.
- **Não promove.** Cargos, diplomas e níveis de idioma ficam como você declarou.
- **Não envia nada.** Nenhuma candidatura, e-mail ou mensagem sai dela.
- **Não promete contratação.** O veredito diz se o perfil passa na triagem, não se você passa nas entrevistas.
- **Não gera relatórios nem HTML.** Tudo acontece no chat.

## Estrutura

```
migracao-fde/
├── SKILL.md                         roteiro da conversa
├── references/
│   ├── benchmark-fde.md             o que o mercado pede de um FDE, com fontes
│   ├── rubrica-aptidao.md           as seis dimensões e as regras de veredito
│   ├── curriculo-fde.md             como minerar métricas e escrever os bullets
│   └── modelos-de-curriculo.md      a forma de cada uma das quatro versões
└── evals/                           casos de teste com perfis fictícios
```

## Limitações conhecidas

- **Benchmark com data.** Foi levantado em 2027-01-01 e as vagas mudam. Só as vagas da Palantir foram lidas inteiras; OpenAI, Anthropic e Ramp entraram por trechos ou por agregadores. Cada fonte está marcada com o grau de confiança em `references/benchmark-fde.md`.
- **Rubrica não validada.** Os limites das notas foram definidos a partir de vagas e de relatos públicos, sem comparação com contratações reais.
- **Testes simulados.** A skill foi testada com perfis fictícios e conversas simuladas, ainda não com pessoas reais.

Todos os perfis em `evals/` são fictícios.
