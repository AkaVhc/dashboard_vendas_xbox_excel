# Dashboard de Vendas do Xbox com Excel

## Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático proposto pela DIO (Digital Innovation One), com o objetivo de construir um Dashboard de Vendas utilizando Excel como ferramenta de análise e visualização de dados.

O projeto tem como principal finalidade transformar dados brutos em informações estratégicas, permitindo a análise do desempenho de vendas de assinaturas do Xbox através de indicadores visuais, métricas de negócio e filtros dinâmicos.

Além da construção visual do dashboard, o desafio também envolve conceitos fundamentais da área de dados, como organização de bases, estruturação de informações, modelagem lógica de indicadores e criação de análises orientadas à tomada de decisão.

---

# Objetivo do Dashboard

O dashboard foi desenvolvido para responder perguntas de negócio relacionadas ao desempenho de vendas de serviços e assinaturas da plataforma Xbox.

A proposta central consiste em demonstrar como os dados podem ser utilizados para gerar informações relevantes ao negócio, transformando registros operacionais em indicadores analíticos capazes de apoiar decisões estratégicas.

Dentro do contexto de análise de dados, uma informação pode ser definida como:

> Uma pergunta de negócio respondida através da análise e processamento de dados específicos.

---

# Estrutura Analítica do Projeto

A construção do projeto foi organizada seguindo uma estrutura lógica semelhante ao fluxo utilizado em projetos de Business Intelligence e Análise de Dados.

## Assets

A camada de Assets concentra os elementos visuais utilizados no desenvolvimento do dashboard. Essa etapa envolve a definição de identidade visual, padronização de cores, escolha de gráficos e organização visual das informações, visando melhorar a experiência de interpretação dos dados.

Os recursos visuais possuem papel fundamental na comunicação analítica, pois contribuem para tornar os indicadores mais intuitivos e acessíveis ao usuário final.

![assets](/assets.PNG)
---

## Bases

A camada de Bases corresponde ao conjunto de dados utilizado como fonte principal das análises.

Nesta etapa ocorre a organização e entendimento da base de dados, incluindo identificação de colunas relevantes, categorização das informações e validação dos dados necessários para construção dos indicadores.

Os dados utilizados contemplam informações relacionadas a:

- Assinaturas
- Planos anuais
- Receita de vendas
- Renovação automática
- Produtos específicos da plataforma Xbox

![database](/database.png)

---

## Cálculos

A etapa de cálculos representa a camada responsável por transformar os dados brutos em métricas analíticas.

Nessa fase foram desenvolvidas fórmulas e indicadores capazes de responder perguntas estratégicas do negócio, permitindo consolidar informações quantitativas relevantes para análise de desempenho.

Os cálculos foram estruturados para fornecer suporte à criação de KPIs e visualizações dinâmicas no dashboard.

![calculos](/calculos.png)

---

## Dashboard

A camada de Dashboard corresponde ao ambiente visual onde os indicadores e análises são apresentados de forma organizada e interativa.

O painel foi desenvolvido com foco em:

- Clareza visual
- Facilidade de navegação
- Leitura rápida de indicadores
- Interatividade através de filtros
- Atualização dinâmica conforme o período selecionado

O objetivo principal do dashboard é permitir que usuários consigam interpretar rapidamente os resultados de vendas e identificar padrões relevantes nos dados.

---

## Extras

A camada de Extras contempla elementos complementares utilizados para melhorar a organização e manutenção do projeto, incluindo ajustes visuais, estruturação de abas auxiliares e configurações adicionais do arquivo Excel.

---

# Etapas de Desenvolvimento

## Análise da Base de Dados

O desenvolvimento iniciou-se com a análise exploratória da base de dados disponibilizada para o desafio.

Essa etapa foi importante para compreender a estrutura das informações, identificar os principais atributos disponíveis e definir quais métricas seriam utilizadas na construção do dashboard.

---

## Construção dos Indicadores

Após a validação da base de dados, foram desenvolvidos os cálculos necessários para responder às principais perguntas de negócio propostas no desafio.

As análises construídas buscaram responder aos seguintes questionamentos:

### Pergunta de Negócio 1

Qual o faturamento total proveniente das vendas de planos anuais considerando todas as assinaturas agregadas?

### Pergunta de Negócio 2

Qual o faturamento total das vendas de planos anuais segmentado entre assinaturas com renovação automática e assinaturas sem renovação automática?

### Pergunta de Negócio 3

Qual o volume total de vendas das assinaturas do EA Play?

### Pergunta de Negócio 4

Qual o volume total de vendas das assinaturas do Minecraft Season Pass?

---

# Desenvolvimento do Dashboard

Com os indicadores definidos, iniciou-se a etapa de construção visual do dashboard.

O painel foi estruturado para permitir análise dinâmica dos dados através de filtros temporais, possibilitando visualizações em diferentes granularidades de tempo.

A proposta visual buscou equilibrar apresentação executiva e clareza analítica, permitindo rápida interpretação das métricas apresentadas.

---

## Visualização Anual

![annual](/annual.PNG)

---

## Visualização Mensal

![monthly](/monthly.PNG)

---

## Visualização Trimestral

![quarterly](/quarterly.PNG)

---

# Estrutura do Repositório

O repositório foi organizado de forma a separar os recursos utilizados no projeto, facilitando manutenção, compreensão e escalabilidade da solução.

```bash
📂 dashboard-xbox-excel
 ┣ 📊 base_projeto.xlsx
 ┣ 📊 dashboard_xbox_vendas.xlsx
 ┣ 🖼️ annual.png
 ┣ 🖼️ assets.png
 ┣ 🖼️ calculos.png
 ┣ 🖼️ database.png
 ┣ 🖼️ monthly.png
 ┣ 🖼️ quarterly.png
 ┗ 📜 README.md
````

---

# Ferramentas Utilizadas

O projeto foi desenvolvido utilizando Microsoft Excel como principal ferramenta de análise e visualização de dados.

Durante o desenvolvimento foram utilizados recursos como:

* Fórmulas analíticas
* Tabelas dinâmicas
* Segmentação de dados
* Criação de KPIs
* Estruturação visual de dashboard
* Modelagem de indicadores
* Organização analítica de dados

---

# Considerações Finais

Este projeto permitiu aplicar conceitos importantes relacionados à análise de dados, visualização de informações e construção de dashboards interativos.

Além da parte técnica envolvendo Excel, o desenvolvimento também contribuiu para reforçar habilidades relacionadas à interpretação de métricas de negócio, organização analítica e comunicação visual de dados.

O arquivo do dashboard foi disponibilizado com abas ocultas para preservar estruturas auxiliares utilizadas durante o desenvolvimento.
