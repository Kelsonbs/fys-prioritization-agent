# FYS Insight & Prioritization Agent

## Agente de Inteligência Geocomercial para Priorização de Padarias

O **FYS Insight & Prioritization Agent** é uma solução de IA voltada para apoiar decisões comerciais e de Trade Marketing da marca **FYS**, refrigerante do Grupo Heineken.

A proposta do projeto é usar inteligência artificial para analisar dados de padarias, identificar pontos de venda com maior potencial comercial e recomendar estratégias de ativação remota, reduzindo a dependência de vendedores físicos na etapa inicial de prospecção.

Este projeto foi desenvolvido como parte do desafio **Copiloto de Vendas com IA para Atendimento ao Cliente**, utilizando como inspiração o conteúdo da live sobre a marca FYS e o repositório de apoio disponibilizado pela DIO.

---

## Tema Escolhido

O tema escolhido foi uma solução de IA aplicada a **Trade Marketing, inteligência comercial e priorização de pontos de venda** para a marca FYS.

Em vez de criar um chatbot tradicional de atendimento ao consumidor final, o projeto propõe um agente analítico capaz de apoiar equipes comerciais na tomada de decisão.

O foco principal é o canal de **padarias na cidade de São Paulo e Região Metropolitana**, considerado estratégico para refrigerantes em embalagens individuais.

---

## Usuário Principal da Solução

O usuário principal do agente é a equipe comercial e de Trade Marketing da FYS, incluindo:

* Analistas de Trade Marketing.
* Gerentes regionais.
* Equipes de inteligência comercial.
* Times responsáveis por ativação de pontos de venda.
* Profissionais que precisam priorizar PDVs com base em dados.

---

## Problema de Negócio

A FYS possui uma oportunidade relevante de crescimento no canal padarias, especialmente em São Paulo.

Apesar do alto potencial de consumo de refrigerantes em lata nesse canal, muitas padarias acabam sendo pouco exploradas comercialmente. Isso ocorre porque a força de vendas tradicional tende a priorizar canais com maior giro de cerveja, como bares, restaurantes noturnos, baladas e casas de show.

Como consequência, padarias com grande potencial para venda de refrigerantes podem não receber atenção comercial suficiente.

O desafio central é responder perguntas como:

* Quais padarias devem ser priorizadas?
* Quais PDVs têm maior aderência ao público da FYS?
* Qual produto FYS combina melhor com cada padaria?
* Qual campanha deve ser usada?
* Como ativar o ponto de venda sem depender de um vendedor físico?

---

## Solução Proposta

O **FYS Insight & Prioritization Agent** funciona como uma consultoria de IA para apoiar decisões de Trade Marketing.

A solução analisa dados simulados de padarias e gera recomendações com base em:

* Localização do PDV.
* Perfil do público.
* Fluxo de consumidores.
* Presença de jovens adultos.
* Proximidade com escritórios e universidades.
* Potencial de consumo individual.
* Espaço disponível para exposição.
* Maturidade digital do ponto de venda.
* Potencial para happy hour.
* Aderência ao posicionamento da FYS.

A partir dessas informações, o agente gera:

* Score de prioridade de 0 a 10.
* Classificação do PDV.
* Justificativa estratégica.
* Produto FYS recomendado.
* Campanha recomendada.
* Estratégia de ativação sem vendedor.
* Próxima ação para a equipe de Trade Marketing.

---

## Abordagem Utilizada

A abordagem escolhida foi a de um **agente de análise estratégica e recomendação comercial**.

O projeto não é um chatbot comum. Ele atua como um agente de apoio à decisão, cruzando informações da marca, dados simulados de mercado e regras de priorização.

Tipo de solução:

* Agente de IA.
* Análise de oportunidades.
* Priorização de leads/PDVs.
* Apoio a vendas B2B.
* Recomendação de Trade Marketing.
* Ativação comercial remota.

---

## Base de Conhecimento

A base de conhecimento foi organizada em arquivos Markdown dentro da pasta `knowledge/`.

```text
knowledge/
├── perfil_marca_fys.md
├── desafio_comercial_padarias.md
├── dados_padarias_sp.md
├── regras_de_priorizacao.md
└── estrategias_sem_vendedor.md
```

### `perfil_marca_fys.md`

Contém informações sobre a marca FYS, seu posicionamento, diferenciais de produto, público-alvo, território de comunicação e atributos competitivos.

### `desafio_comercial_padarias.md`

Apresenta o contexto comercial do canal padarias, o tamanho da oportunidade, o baixo market share atual, as barreiras do ponto de venda e a dor relacionada à força de vendas física.

### `dados_padarias_sp.md`

Contém uma base simulada de padarias localizadas em São Paulo, com informações como região, perfil do público, fluxo de consumidores, espaço de geladeira, presença de concorrentes e maturidade digital.

### `regras_de_priorizacao.md`

Define os critérios usados pelo agente para atribuir scores de prioridade aos PDVs, considerando fatores como localização, público, consumo individual, fluxo no almoço, potencial digital e aderência às campanhas da FYS.

### `estrategias_sem_vendedor.md`

Lista estratégias de ativação remota que podem ser recomendadas pelo agente, como push no app B2B, e-mail marketing, WhatsApp comercial, QR Code, kit de degustação, display de balcão e carta de drinks.

---

## Estrutura do Projeto

```text
fys-insight-prioritization-agent/

├── README.md
│
├── knowledge/
│   ├── perfil_marca_fys.md
│   ├── desafio_comercial_padarias.md
│   ├── dados_padarias_sp.md
│   ├── regras_de_priorizacao.md
│   └── estrategias_sem_vendedor.md
│
├── prompts/
│   └── system_prompt.md
│
└── examples/
    ├── exemplo_analise_zona_oeste.md
    ├── exemplo_plano_ativacao_santana.md
    └── exemplo_fys_tonica_happy_hour.md
```

---

## Como o Agente Funciona

O agente recebe uma pergunta estratégica feita por um usuário de negócio.

Exemplo:

```text
Quais padarias da Zona Oeste têm maior fit com a campanha Humor CLT e devem ser priorizadas para ativação digital da FYS?
```

Em seguida, ele consulta a base de conhecimento e analisa os dados disponíveis.

A resposta esperada segue uma estrutura como:

* Ranking dos PDVs prioritários.
* Score de cada padaria.
* Produto FYS recomendado.
* Estratégia de ativação.
* Justificativa comercial.
* Próxima ação recomendada.

---

## Exemplo de Saída Gerada

### Pergunta do Usuário

```text
Quais padarias da Zona Oeste têm maior fit com a campanha Humor CLT e devem ser priorizadas para ativação digital da FYS?
```

### Resposta Esperada do Agente

# Relatório de Priorização FYS — Zona Oeste

## Objetivo da Análise

Identificar as padarias da Zona Oeste com maior aderência à campanha **Humor CLT** e maior potencial de ativação digital ou remota para a marca FYS.

---

## Ranking de Padarias Prioritárias

| Posição | PDV                          |                        Região | Score | Classificação     | Produto Recomendado            | Estratégia Principal                |
| ------- | ---------------------------- | ----------------------------: | ----: | ----------------- | ------------------------------ | ----------------------------------- |
| 1       | Padaria Faria Lima Business  |                    Zona Oeste |   9,8 | Prioridade Máxima | FYS Guaraná da Amazônia        | Push B2B + Cartaz Humor CLT         |
| 2       | Padaria Estrela de Pinheiros |                    Zona Oeste |   9,4 | Prioridade Máxima | FYS Guaraná da Amazônia        | Push B2B + Display de Balcão        |
| 3       | Empório Padaria Jardins      | Zona Oeste / Centro Expandido |   8,7 | Prioridade Alta   | FYS Laranja Pera               | E-mail Segmentado + Material de PDV |
| 4       | Bella Villa Madalena         |                    Zona Oeste |   8,6 | Prioridade Alta   | FYS Tônica com Limão Siciliano | Carta de Drinks + QR Code           |

---

## Exemplo de Análise Individual

### Padaria Faria Lima Business

**Score:** 9,8/10
**Classificação:** Prioridade Máxima

**Motivo da priorização:**

A Padaria Faria Lima Business apresenta altíssima aderência à campanha Humor CLT por estar localizada em um polo financeiro e corporativo, com presença muito alta de jovens profissionais, trabalhadores CLT e consumidores em horário de almoço e pós-expediente.

O PDV também possui alto potencial de consumo individual, boa estrutura de geladeira, espaço para material de PDV e alta maturidade digital, o que favorece uma ativação remota via canal B2B.

**Produto recomendado:**
FYS Guaraná da Amazônia.

**Campanha recomendada:**
Humor CLT.

**Estratégia de ativação sem vendedor:**

* Push notification no aplicativo Heineken B2B Right.
* Combo inicial com FYS Guaraná da Amazônia.
* Cartaz com frase de humor CLT.
* Display de balcão próximo ao caixa.
* QR Code para recompra.

**Próxima ação:**
Enviar push no app B2B com condição de primeiro pedido e incluir material de PDV no pacote de ativação.

---

## Exemplos Incluídos no Projeto

A pasta `examples/` contém demonstrações práticas de uso do agente:

### `exemplo_analise_zona_oeste.md`

Mostra como o agente prioriza padarias da Zona Oeste com maior aderência à campanha Humor CLT.

### `exemplo_plano_ativacao_santana.md`

Mostra como o agente cria um plano de ativação sem vendedor para uma padaria de potencial médio.

### `exemplo_fys_tonica_happy_hour.md`

Mostra como o agente identifica padarias com maior potencial para FYS Tônica com Limão Siciliano em campanhas de happy hour.

---

## Prompt do Agente

O comportamento do agente foi definido no arquivo:

```text
prompts/system_prompt.md
```

Esse arquivo orienta a IA sobre:

* Quem ela é.
* Qual problema deve resolver.
* Como deve analisar os PDVs.
* Como deve atribuir scores.
* Como deve recomendar produtos.
* Como deve sugerir estratégias sem vendedor.
* Qual formato de resposta deve usar.

---

## Diferenciais do Projeto

Este projeto se diferencia por não tratar IA apenas como um chatbot de perguntas e respostas.

A proposta usa IA como ferramenta de apoio estratégico para:

* Análise comercial.
* Priorização de oportunidades.
* Recomendação de ações.
* Apoio ao Trade Marketing.
* Redução de dependência da força de vendas presencial.
* Transformação de dados em planos de ação.

O agente atua como um copiloto para decisões comerciais B2B.

---

## Possíveis Melhorias Futuras

Algumas melhorias possíveis para evoluir o projeto:

* Criar uma interface em Streamlit.
* Permitir upload de planilhas CSV com dados reais de PDVs.
* Integrar com uma API de IA, como OpenAI ou Gemini.
* Implementar busca em base de conhecimento usando RAG.
* Gerar rankings automaticamente a partir de dados estruturados.
* Criar dashboards com scores por região.
* Adicionar filtros por zona, bairro, produto ou campanha.
* Integrar com WhatsApp comercial.
* Simular campanhas de recompra.
* Criar histórico de análises realizadas.
* Permitir exportação dos relatórios em PDF.

---

## Limitações

Este projeto utiliza dados simulados para fins educacionais.

As padarias listadas na base são fictícias e foram criadas apenas para demonstrar o funcionamento do agente.

O score gerado pela IA deve ser interpretado como uma recomendação estratégica, não como uma previsão garantida de vendas.

Em um cenário real, seria necessário utilizar dados atualizados de mercado, histórico de compras, informações comerciais internas e validação da equipe de campo.

---

## Resultado Esperado

Ao final, o projeto demonstra como uma solução de IA pode apoiar vendas e atendimento comercial de forma estratégica.

O agente ajuda a transformar dados de mercado em recomendações práticas, permitindo que equipes comerciais identifiquem oportunidades, priorizem pontos de venda e criem planos de ativação remota para a marca FYS.

---

## Tecnologias e Conceitos Utilizados

* Inteligência Artificial Generativa.
* Engenharia de Prompt.
* Base de conhecimento em Markdown.
* Análise de oportunidades comerciais.
* Priorização de pontos de venda.
* Trade Marketing.
* Geomarketing.
* Estratégias B2B.
* Ativação comercial remota.

---

## Créditos

Projeto desenvolvido para o desafio **Copiloto de Vendas com IA para Atendimento ao Cliente**.

Tema inspirado na marca **FYS**, do Grupo Heineken, com base no conteúdo da live e no repositório de apoio disponibilizado pela DIO.
