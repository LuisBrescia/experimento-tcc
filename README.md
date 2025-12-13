# TCC: Benchmark de Tecnologias Front-end JavaScript sob a Perspectiva da Produtividade, Qualidade de Código e Experiência do Desenvolvedor

## 1. Identificação básica

### 1.1 Título do experimento

Avaliação empírica de produtividade, legibilidade, qualidade de código e curva de aprendizado entre frameworks frontend Javascript.

### 1.2 ID / código

2025-2-TCC-1-001

### 1.3 Versão do documento e histórico de revisão

| Data       | Versão | Descrição                                              | Autor                             |
| ---------- | ------ | ------------------------------------------------------ | --------------------------------- |
| 2025-12-08 | 1.0    | Versão inicial do documento                            | Luís Felipe Teixeira Dias Brescia |
| 2025-12-13 | 2.0    | Formatação com novo template, revisão e ajustes finais | Luís Felipe Teixeira Dias Brescia |

**Versão atual:** v2.0

### 1.4 Datas (criação, última atualização)

- Criação: 2025-12-08
- Última atualização: 2025-12-13

### 1.5 Autores (nome, área, contato)

Luís Felipe Teixeira Dias Brescia, Engenharia de Software, [luisfelipebrescia@gmail.com](mailto:luisfelipebrescia@gmail.com)

### 1.6 Responsável principal (PI / dono do experimento)

Luís Felipe Teixeira Dias Brescia.

### 1.7 Projeto / produto / iniciativa relacionada

Trabalho de Conclusão de Curso (TCC) – Engenharia de Software – PUC Minas.

---

## 2. Contexto e problema

### 2.1 Descrição do problema / oportunidade

A escolha de frameworks JavaScript para desenvolvimento front-end é amplamente influenciada por popularidade, tendências de mercado e preferências pessoais, com base principalmente em percepções disseminadas na comunidade técnica. Embora existam benchmarks técnicos consolidados que comparam frameworks sob a ótica de desempenho em tempo de execução — como tempo de renderização, consumo de memória e tempo de carregamento —, não foram identificados estudos empíricos controlados que avaliem, de forma sistemática e mensurável, aspectos como produtividade de desenvolvimento, qualidade do artefato produzido e experiência do desenvolvedor.

Em paralelo, observa-se a ampla circulação de comparações informais em vídeos, como os conteúdos populares produzidos por canais como o Fireship, que discutem produtividade e “qual framework é melhor” a partir de exemplos simplificados e demonstrações rápidas. Embora esses materiais sejam relevantes do ponto de vista didático e de divulgação, eles não utilizam métricas replicáveis, nem tarefas representativas de cenários reais de desenvolvimento, limitando seu valor como evidência científica.

Além disso, há estudos baseados em surveys que exploram preferências e percepções de desenvolvedores, fornecendo uma visão ampla sobre satisfação e adoção tecnológica, mas sem controle sobre variáveis contextuais ou mensuração direta do esforço e da qualidade do artefato produzido. Assim, observa-se uma separação clara entre evidências técnicas rigorosas focadas em runtime e análises pouco estruturadas sobre o processo de desenvolvimento, reforçando a necessidade de abordagens empíricas mais integradas.

Essa lacuna entre benchmarks de runtime metodologicamente robustos e análises informais, desprovidas de métricas de produtividade, qualidade de código e DX, motiva a realização de um experimento controlado. O presente estudo busca mensurar o desempenho do desenvolvedor por meio de métricas objetivas e subjetivas, de forma estruturada e replicável, contribuindo para uma avaliação empírica mais sólida no contexto do desenvolvimento front-end com frameworks JavaScript.

### 2.2 Contexto organizacional e técnico

O estudo será conduzido em um ambiente acadêmico controlado, com foco em simular condições próximas às enfrentadas em projetos reais de desenvolvimento front-end. Para isso, serão utilizados frameworks JavaScript amplamente adotados no mercado — React, Vue e Angular — escolhidos por representarem abordagens distintas de arquitetura e abstração no ecossistema front-end moderno.

O ambiente técnico será padronizado, incluindo IDE, sistema operacional, controle de versão (Git) e conjunto de ferramentas auxiliares, de modo a reduzir interferências externas na medição das variáveis de interesse. As tarefas de desenvolvimento propostas envolvem funcionalidades progressivamente mais complexas, refletindo práticas comuns do desenvolvimento de aplicações web, como gerenciamento de estado, consumo de APIs e organização modular do código.

### 2.3 Trabalhos e evidências prévias (internos e externos)

Uma busca extensiva conduzida em bases acadêmicas relevantes — incluindo Google Scholar, IEEE Xplore, ACM Digital Library e ResearchGate — não identificou estudos empíricos controlados com participantes humanos que comparem frameworks JavaScript front-end utilizando tarefas equivalentes e métricas combinadas de produtividade (por exemplo, tempo de implementação), qualidade do artefato (como tamanho, complexidade e code smells) e experiência do desenvolvedor. Essa constatação foi consistente ao longo das diferentes fontes consultadas e corroborada por revisões secundárias e levantamentos automatizados, indicando uma ausência sistemática desse tipo de investigação na literatura atual.

Dessa forma, os trabalhos existentes podem ser organizados em três grandes grupos: (i) benchmarks automatizados de performance runtime, (ii) estudos baseados em surveys e preferências declaradas, e (iii) análises qualitativas ou relatos de experiência. A inexistência de estudos que integrem controle experimental, participação humana e métricas objetivas do processo de desenvolvimento evidencia um espaço pouco explorado na literatura, no qual o presente estudo se insere.

### 2.4 Referencial teórico e empírico essencial

Este estudo fundamenta-se nos princípios da Engenharia de Software Empírica, em especial na condução de experimentos controlados com participantes humanos e no uso do paradigma Goal–Question–Metric (GQM) para garantir alinhamento entre objetivos, questões de pesquisa e métricas coletadas. Essa abordagem permite estruturar a investigação de forma sistemática, reduzindo ambiguidades e fortalecendo a validade dos resultados.

Aqui, qualidade de código será compreendida como um conjunto de atributos relacionados à manutenibilidade, legibilidade e estrutura do artefato produzido, mensurados por métricas objetivas de software e inspeção automatizada. Especificamente, são consideradas: tamanho do código (LOC), complexidade estrutural e ocorrências de code smells (o que significa não aderência à boas práticas amplamente aceitas no ecossistema JavaScript).

---

## 3. Objetivos e questões (Goal / Question / Metric)

### 3.1 Objetivo geral (Goal template)

Analisar e comparar frameworks JavaScript front-end quanto à produtividade de desenvolvimento, à qualidade do código produzido e à experiência do desenvolvedor (DX), com o propósito de gerar evidências empíricas que apoiem decisões técnicas fundamentadas, sob a perspectiva de desenvolvedores, em um contexto acadêmico controlado.

Embora o estudo trate frameworks JavaScript front-end de forma geral, a avaliação empírica concentra-se em React, Vue e Angular, por representarem abordagens amplamente adotadas e conceitualmente distintas no ecossistema atual.

### 3.2 Objetivos específicos

- Medir e comparar a produtividade de implementação entre frameworks.
- Avaliar a qualidade do código produzido segundo a definição desse estudo.
- Identificar a incidência de problemas recorrentes de design e implementação.
- Analisar a experiência do desenvolvedor durante o processo de implementação.
- Investigar possíveis trade-offs entre produtividade, qualidade do código e DX.

### 3.3 Questões de pesquisa / de negócio

As questões de pesquisa foram organizadas em três dimensões: **produtividade**, **qualidade do código** e **experiência do desenvolvedor**.

**Produtividade**

- **Q1**: Qual framework permite menor tempo total de implementação para tarefas equivalentes?
- **Q2**: Qual framework apresenta maior variação de produtividade entre participantes?
- **Q3**: Existe correlação entre experiência prévia do participante e produtividade em cada framework?
- **Q4**: Existem padrões recorrentes de código ou estruturas obrigatórias que concentram esforço de implementação, caracterizando trechos de código repetitivo ou boilerplate associados a gargalos de produtividade?

**Qualidade do código**

- **Q5**: Qual framework resulta em menor tamanho de código (LOC) para funcionalidades equivalentes?
- **Q6**: Qual framework apresenta menor complexidade estrutural no código produzido?
- **Q7**: Qual framework apresenta menor incidência de code smells detectados por análise automatizada?
- **Q8**: Há relação entre maior produtividade e redução da qualidade do código produzido?

**Experiência do desenvolvedor (DX)**

- **Q9**: Qual framework é percebido como mais fácil de usar durante a implementação inicial?
- **Q10**: Qual framework apresenta melhor clareza conceitual e organização percebida pelo desenvolvedor?
- **Q11**: Qual framework gera menor frustração cognitiva durante a resolução das tarefas?
- **Q12**: Há diferença significativa na experiência geral do desenvolvedor entre os frameworks avaliados?

### Tabela de Métricas Detalhada

| Métrica                      | Descrição                                | Unidade             |
| ---------------------------- | ---------------------------------------- | ------------------- |
| Tempo total de implementação | Tempo total para concluir a tarefa       | Minutos             |
| Tempo por etapa              | Tempo gasto em cada etapa da tarefa      | Minutos             |
| Variação do tempo            | Variabilidade entre participantes        | Desvio padrão (min) |
| Frequência de boilerplate    | Ocorrência de código repetitivo          | Contagem            |
| Linhas de código (LOC)       | Total de linhas efetivas de código       | Linhas              |
| Número de arquivos           | Total de arquivos ou componentes criados | Contagem            |
| Complexidade estrutural      | Complexidade medida por análise estática | Pontuação           |
| Code smells                  | Problemas de qualidade identificados     | Contagem            |
| Duplicação de código         | Percentual de código duplicado           | Percentual (%)      |
| Índice de manutenibilidade   | Indicador agregado de manutenibilidade   | Pontuação           |
| Facilidade de uso percebida  | Avaliação subjetiva de facilidade        | Escala Likert       |
| Clareza conceitual percebida | Avaliação da organização conceitual      | Escala Likert       |
| Esforço mental percebido     | Avaliação de esforço cognitivo           | Escala Likert       |
| Satisfação geral (DX)        | Avaliação global da experiência          | Escala Likert       |

## 3.4 Métricas associadas (GQM)

As questões de pesquisa são operacionalizadas por meio de métricas quantitativas e qualitativas, alinhadas ao paradigma Goal–Question–Metric (GQM), de modo a permitir análise objetiva, comparável e replicável.

### Métricas de produtividade

Relacionadas às questões **Q1, Q2, Q3 e Q4**:

- Tempo total de implementação por tarefa (em minutos)
- Tempo por etapa da tarefa (quando aplicável)
- Desvio padrão do tempo de implementação entre participantes
- Frequência e extensão de trechos de código repetitivo ou boilerplate
- Número de arquivos, componentes ou estruturas obrigatórias criadas para cumprir a tarefa

### Métricas de qualidade do código

Relacionadas às questões **Q5, Q6, Q7 e Q8**:

- Linhas de código (Plato)
- Complexidade estrutural (Plato)
- Número de code smells identificados por ferramentas de análise estática (SonarQube)
- Duplicação de código (em % pelo SonarQube)
- Indicadores de manutenibilidade fornecidos por inspeção automatizada (SonarQube + Plato)

### Métricas de experiência do desenvolvedor (DX)

Relacionadas às questões **Q9, Q10, Q11 e Q12**:

- Questionário pós-tarefa baseado em escala Likert
- Avaliação subjetiva de facilidade de uso
- Avaliação de clareza conceitual e organização do framework
- Nível de esforço mental percebido
- Satisfação geral com o processo de desenvolvimento

### Tabelas de métricas

| Métrica                      | Descrição                                                         | Unidade             |
| ---------------------------- | ----------------------------------------------------------------- | ------------------- |
| Tempo total de implementação | Tempo total para concluir a tarefa                                | Minutos             |
| Tempo por etapa              | Tempo gasto em cada etapa da tarefa                               | Minutos             |
| Variação do tempo            | Variabilidade entre participantes (estabilidade da produtividade) | Desvio padrão (min) |
| Frequência de boilerplate    | Ocorrência de código repetitivo ou estruturas obrigatórias        | Contagem            |

| Métrica                          | Descrição                                                                                   | Unidade        |
| -------------------------------- | ------------------------------------------------------------------------------------------- | -------------- |
| Linhas de código (LOC - Plato)   | Total de linhas efetivas de código (excluindo comentários/linhas vazias)                    | Linhas         |
| Linhas de código (Plato)         | Total de linhas de código, conforme reportado pelo Plato                                    | Linhas         |
| Número de arquivos               | Total de arquivos ou componentes criados                                                    | Contagem       |
| Complexidade estrutural (Plato)  | Complexidade do código medida por análise estática (ex.: Complexidade Ciclomática Agregada) | Pontuação      |
| Complexidade Ciclomática (Plato) | Complexidade do fluxo de controle, conforme reportado pelo Plato                            | Pontuação      |
| Code smells                      | Problemas de qualidade identificados por análise estática (SonarQube)                       | Contagem       |
| Duplicação de código             | Percentual de código duplicado (SonarQube)                                                  | Percentual (%) |
| Índice de manutenibilidade       | Indicador agregado de manutenibilidade (SonarQube + Plato)                                  | Pontuação      |

| Métrica                      | Descrição                                                                   | Unidade       |
| ---------------------------- | --------------------------------------------------------------------------- | ------------- |
| Facilidade de uso percebida  | Avaliação subjetiva de facilidade na implementação inicial                  | Escala Likert |
| Clareza conceitual percebida | Avaliação da organização conceitual e estrutura do framework                | Escala Likert |
| Esforço mental percebido     | Avaliação de esforço cognitivo / frustração durante a resolução das tarefas | Escala Likert |

---

## 4. Escopo e contexto do experimento

Esta seção define explicitamente os limites do experimento conduzido, detalhando o que está incluído e excluído da investigação, bem como o contexto, as premissas e as restrições que orientaram seu desenho e execução.

### 4.1 Escopo funcional e de processo (incluído e excluído)

O escopo do experimento inclui a implementação de tarefas front-end funcionalmente equivalentes em cada um dos frameworks avaliados, abrangendo funcionalidades comuns ao desenvolvimento de aplicações web modernas, como manipulação de estado, consumo de APIs, roteamento e organização modular do código.

Estão excluídos do escopo cenários de produção em larga escala, atividades de deploy, configuração de pipelines de CI/CD, testes automatizados extensivos, manutenção evolutiva de longo prazo e avaliação de desempenho em ambiente produtivo. Essas exclusões visam concentrar a análise no processo de desenvolvimento inicial e no artefato produzido, alinhando o escopo aos objetivos de produtividade, qualidade do código e experiência do desenvolvedor.

**Incluído**

- Implementação de tarefas front-end equivalentes (CRUD, consumo de API, roteamento e gerenciamento de estado).
- Uso controlado de frameworks JavaScript front-end: React, Vue e Angular.
- Medição de produtividade, qualidade do código e experiência do desenvolvedor.
- Análise estática automatizada e coleta de dados experimentais.

**Excluído**

- Cenários de produção em larga escala.
- Atividades de deploy, CI/CD e manutenção de longo prazo.
- Avaliação de desempenho em runtime sob carga real.
- Métricas funcionais formais (ex.: Pontos de Função, EE, EO, EQ, ILF, EIF).

### 4.2 Contexto do estudo

O experimento foi conduzido em um contexto acadêmico controlado, com participantes selecionados a partir de um perfil homogêneo em termos de formação e conhecimento prévio em desenvolvimento web. Todos os participantes possuíam familiaridade básica com JavaScript, reduzindo o impacto de diferenças extremas de background técnico.

Antes da execução das tarefas, os participantes passaram por um treinamento nivelado, com acesso às mesmas fontes de documentação, exemplos e orientações, de forma a minimizar vieses relacionados à familiaridade desigual com os frameworks avaliados.

### 4.3 Premissas

O desenho experimental adotou as seguintes premissas:

- Ambiente de desenvolvimento estável, padronizado e equivalente para todos os participantes.
- Disponibilização uniforme de ferramentas, bibliotecas, documentação oficial e materiais de apoio.
- Execução das tarefas sob instruções claras e idênticas.
- Participantes submetidos ao mesmo treinamento inicial e às mesmas condições de execução.

Essas premissas foram fundamentais para garantir comparabilidade entre os resultados obtidos nos diferentes frameworks.

### 4.4 Restrições

O experimento esteve sujeito a restrições de tempo e de recursos, refletidas no número limitado de participantes e na duração controlada das sessões de desenvolvimento. Tais restrições são inerentes a estudos empíricos com participantes humanos e influenciaram o tamanho do escopo funcional das tarefas propostas.

Além disso, a necessidade de padronização do ambiente e das tarefas impôs limites à complexidade dos cenários avaliados, priorizando clareza metodológica em detrimento de abrangência funcional.

### 4.5 Limitações previstas

Os resultados do estudo são limitados ao contexto acadêmico em que o experimento foi conduzido, às tarefas definidas e às versões específicas dos frameworks avaliados. Dessa forma, não se pretende generalizar diretamente os resultados para projetos industriais de grande escala ou para cenários com ciclos longos de manutenção.

Ainda assim, as limitações previstas foram consideradas desde a definição do escopo, permitindo que o estudo se concentre de forma objetiva e controlada nos aspectos de interesse, sem comprometer a validade das conclusões dentro dos limites estabelecidos.

---

## 5. Stakeholders e impacto esperado

### 5.1 Stakeholders principais

Os principais stakeholders deste estudo incluem desenvolvedores front-end que buscam embasamento técnico para decidir qual framework aprender ou adotar em seus projetos; instrutores e educadores da área de desenvolvimento web, interessados em apoiar o processo de ensino com evidências empíricas; pesquisadores acadêmicos voltados a estudos experimentais em Engenharia de Software; e tomadores de decisão técnica em equipes de desenvolvimento front-end, responsáveis pela definição de padrões tecnológicos e arquiteturais.

### 5.2 Interesses e expectativas dos stakeholders

Espera-se que os stakeholders obtenham evidências empíricas e comparáveis que auxiliem na avaliação de frameworks JavaScript front-end sob a perspectiva da produtividade, qualidade do código e experiência do desenvolvedor. Essas evidências podem apoiar tanto decisões individuais de aprendizado quanto escolhas técnicas em contextos educacionais, acadêmicos e profissionais.

### 5.3 Impactos potenciais no processo / produto

Embora o impacto direto do estudo esteja restrito ao esforço experimental e à geração de conhecimento acadêmico, seus resultados podem contribuir para escolhas tecnológicas mais adequadas a diferentes contextos de desenvolvimento. A adoção de frameworks alinhados às necessidades do projeto e ao perfil do desenvolvedor tem potencial para aumentar a produtividade, melhorar a eficiência do processo de desenvolvimento e elevar a qualidade do software produzido. Indiretamente, tais benefícios podem refletir em ciclos de desenvolvimento mais curtos, maior sustentabilidade técnica dos projetos e melhoria da qualidade de vida dos desenvolvedores, ao reduzir esforço cognitivo desnecessário e retrabalho. Nesse sentido, a compreensão empírica dos trade-offs entre tecnologias torna-se um fator relevante para decisões técnicas mais conscientes.

---

## 6. Riscos de alto nível, premissas e critérios de sucesso

### 6.1 Riscos de alto nível (negócio, técnicos, etc.)

- Viés de proficiência prévia dos participantes.
- Baixo poder estatístico devido ao tamanho da amostra.

### 6.2 Critérios de sucesso globais (go / no-go)

Coleta completa de dados, execução conforme protocolo e análises estatísticas válidas.

### 6.3 Critérios de parada antecipada (pré-execução)

Indisponibilidade de participantes ou falhas críticas no ambiente experimental.

---

## 7. Modelo conceitual e hipóteses

### 7.1 Modelo conceitual do experimento

A tecnologia JavaScript front-end utilizada — seja ela classificada formalmente como framework ou biblioteca — influencia o processo de desenvolvimento, afetando produtividade, qualidade estrutural do código e experiência do desenvolvedor.
Neste estudo, React é tratado conceitualmente como uma biblioteca, porém analisado experimentalmente em conjunto com Vue e Angular, uma vez que, na prática, é utilizado como solução completa de desenvolvimento front-end em aplicações reais.

### 7.2 Hipóteses formais (H0, H1)

- H0: Não há diferença estatisticamente significativa entre os frameworks avaliados.
- H1: Existe diferença estatisticamente significativa entre pelo menos dois frameworks.

### 7.3 Nível de significância e considerações de poder

Nível de significância adotado: α = 0,05. O poder estatístico será limitado pelo tamanho da amostra disponível.

---

## 8. Variáveis, fatores, tratamentos e objetos de estudo

### 8.1 Objetos de estudo

Conjunto de tarefas front-end equivalentes, previamente definidas.

### 8.2 Sujeitos / participantes (visão geral)

Desenvolvedores com conhecimento básico em JavaScript e sem especialização profunda em um único framework.

### 8.3 Variáveis independentes (fatores) e seus níveis

Tecnologia JavaScript front-end utilizada no desenvolvimento da tarefa, com os seguintes níveis: React, Vue e Angular.

Apesar das diferenças conceituais — sendo React formalmente uma biblioteca e Vue/Angular frameworks —, todas as tecnologias são consideradas comparáveis do ponto de vista operacional, pois suportam o desenvolvimento completo de interfaces front-end modernas.

### 8.4 Tratamentos (condições experimentais)

Execução das mesmas tarefas em cada framework, seguindo protocolo idêntico.

### 8.5 Variáveis dependentes (respostas)

Tempo de implementação, LOC, número de erros, complexidade ciclomática e DX.

### 8.6 Variáveis de controle / bloqueio

Ambiente de desenvolvimento, tarefas propostas e treinamento inicial.

### 8.7 Possíveis variáveis de confusão conhecidas

Experiência prévia específica, motivação individual e familiaridade com ferramentas auxiliares.

---

## 9. Desenho experimental

### 9.1 Tipo de desenho (completamente randomizado, blocos, fatorial, etc.)

Desenho em blocos controlados.

### 9.2 Randomização e alocação

A ordem de execução dos frameworks será balanceada entre os participantes.

### 9.3 Balanceamento e contrabalanço

Treinamento e tarefas padronizadas para todos os sujeitos.

### 9.4 Número de grupos e sessões

3 frameworks × 4 tarefas por participante.

---

## 10. População, sujeitos e amostragem

### 10.1 População-alvo

Desenvolvedores front-end JavaScript em formação.

### 10.2 Critérios de inclusão de sujeitos

Conhecimento básico em JavaScript e disponibilidade para todas as sessões.

### 10.3 Critérios de exclusão de sujeitos

Especialistas avançados em apenas um dos frameworks avaliados.

### 10.4 Tamanho da amostra planejado (por grupo)

Entre 6 e 10 participantes, considerando desenho intra-sujeitos.

### 10.5 Método de seleção / recrutamento

Convite a estudantes do curso de Engenharia de Software.

### 10.6 Treinamento e preparação dos sujeitos

Treinamento nivelado introdutório em cada framework antes da execução.

---

## 11. Instrumentação e protocolo operacional

### 11.1 Instrumentos de coleta (questionários, logs, planilhas, etc.)

Cronômetros, logs de commits, SonarQube e questionários de DX.

### 11.2 Materiais de suporte (instruções, guias)

Guias de tarefas, checklist de execução e documentação oficial dos frameworks.

### 11.3 Procedimento experimental (protocolo – visão passo a passo)

Planejamento → treinamento → execução das tarefas → coleta de métricas → análise.

### 11.4 Plano de piloto (se haverá piloto, escopo e critérios de ajuste)

Será realizado piloto com 1 ou 2 participantes para ajuste do protocolo.

---

## 12. Plano de análise de dados (pré-execução)

### 12.1 Estratégia geral de análise (como responderá às questões)

Comparação estatística das métricas entre frameworks.

### 12.2 Métodos estatísticos planejados

ANOVA ou testes não paramétricos equivalentes, conforme distribuição dos dados.

### 12.3 Tratamento de dados faltantes e outliers

Dados faltantes serão descartados; outliers analisados caso a caso.

### 12.4 Plano de análise para dados qualitativos (se houver)

Análise temática das respostas abertas dos questionários.

---

## 13. Avaliação de validade (ameaças e estratégias de mitigação)

Esta seção apresenta as principais ameaças à validade do experimento e as estratégias adotadas para mitigá-las, considerando limitações inerentes ao desenho experimental, às métricas utilizadas e ao contexto tecnológico avaliado.

### 13.1 Validade de conclusão

Uma ameaça potencial à validade de conclusão está relacionada ao tamanho da amostra, característica comum em experimentos controlados com participantes humanos, o que pode impactar o poder estatístico das análises. Para mitigar esse risco, foram empregados testes estatísticos adequados ao perfil dos dados, complementados por análises descritivas e medidas de dispersão, evitando inferências baseadas exclusivamente em valores médios.

A coleta das métricas seguiu um procedimento padronizado e, sempre que possível, automatizado ao longo do pipeline experimental, reduzindo erros de medição, aumentando a consistência dos dados coletados e fortalecendo a confiabilidade das conclusões obtidas.

### 13.2 Validade interna

Entre as principais ameaças consideradas estão o viés de seleção dos participantes, diferenças de experiência prévia com os frameworks e possíveis efeitos de aprendizagem ao longo da execução das tarefas. Essas ameaças foram mitigadas por meio de um desenho experimental controlado, que incluiu definição prévia do escopo, seleção balanceada dos participantes, tarefas funcionalmente equivalentes, ambiente técnico uniforme e instruções padronizadas para todos os participantes.

Além disso, a preparação do ambiente, a execução das tarefas e a coleta das métricas seguiram uma sequência previamente definida, reduzindo a influência de fatores externos não relacionados às tecnologias avaliadas e reforçando a relação entre os tratamentos aplicados e os resultados observados.

### 13.3 Validade de constructo

O estudo não contempla todas as métricas clássicas utilizadas em Engenharia de Software para mensuração de produtividade e qualidade. Em particular, métricas baseadas em Análise por Pontos de Função — como entradas externas, saídas externas, consultas externas, arquivos lógicos internos e arquivos de interface externa — não foram consideradas, em razão de sua menor adequação a aplicações front-end modernas baseadas em componentes e interfaces reativas.

Adicionalmente, reconhece-se que produtividade, qualidade do código e experiência do desenvolvedor são construtos multifacetados, que não podem ser plenamente capturados por um único indicador. Para reduzir essa limitação, adotou-se um conjunto combinado de métricas objetivas e subjetivas, coletadas de forma sistemática ao longo do pipeline experimental, incluindo cronometragem da execução, análise estática automatizada do código e aplicação de instrumentos padronizados de avaliação de DX.

### 13.4 Validade externa

Os resultados obtidos são diretamente aplicáveis apenas aos frameworks JavaScript avaliados (React, Vue e Angular) e às versões específicas utilizadas durante o experimento. Considerando que tanto os frameworks quanto as linguagens e ferramentas do ecossistema front-end evoluem de forma contínua, alterações em APIs, padrões ou práticas recomendadas podem impactar os resultados caso o estudo seja replicado em versões futuras.

Além disso, o experimento foi conduzido em um ambiente acadêmico controlado, o que pode diferir de contextos industriais caracterizados por bases de código de maior escala, restrições organizacionais e pressões de prazo. Ainda assim, a disponibilização do protocolo experimental, das tarefas, dos scripts de análise e do código-fonte em repositório público favorece a replicação do estudo em outros contextos e contribui para a generalização incremental dos resultados.

### 13.5 Resumo das principais ameaças e estratégias de mitigação

Em síntese, as principais ameaças identificadas incluem limitações amostrais, influência da experiência prévia dos participantes, restrições no conjunto de métricas adotadas e a rápida evolução das tecnologias avaliadas. Essas ameaças foram mitigadas por meio de um desenho experimental controlado, padronização do ambiente técnico, uso combinado de métricas quantitativas e qualitativas e transparência na explicitação das limitações do estudo.

As limitações apresentadas não invalidam os resultados, mas delimitam claramente seu escopo de aplicação, alinhando o estudo às boas práticas de pesquisa empírica em Engenharia de Software e preservando a validade das conclusões e a contribuição científica do trabalho.

---

## 14. Ética, privacidade e conformidade

### 14.1 Questões éticas (uso de sujeitos, incentivos, etc.)

Participação voluntária, sem incentivos financeiros.

### 14.2 Consentimento informado

Consentimento obtido antes da participação.

### 14.3 Privacidade e proteção de dados

Dados anonimizados e armazenados localmente.

### 14.4 Aprovações necessárias (comitê de ética, jurídico, DPO, etc.)

Não aplicável ao contexto acadêmico local.

---

## 15. Recursos, infraestrutura e orçamento

### 15.1 Recursos humanos e papéis

Pesquisador principal e participantes.

### 15.2 Infraestrutura técnica necessária

Computadores pessoais, IDEs e ferramentas open source.

### 15.3 Materiais e insumos

Documentação, questionários e ferramentas de análise.

### 15.4 Orçamento e custos estimados

Sem custos financeiros diretos.

---

## 16. Cronograma, marcos e riscos operacionais

### 16.1 Macrocronograma (até o início da execução)

Planejamento e treinamento ao longo de um semestre.

### 16.2 Dependências entre atividades

Treinamento deve preceder execução experimental.

### 16.3 Riscos operacionais e plano de contingência

Reagendamento de sessões em caso de imprevistos.

---

## 17. Governança do experimento

### 17.1 Papéis e responsabilidades formais

Pesquisador principal responsável por execução e análise.

### 17.2 Ritos de acompanhamento pré-execução

Revisões semanais do plano.

### 17.3 Processo de controle de mudanças no plano

Mudanças documentadas e versionadas.

---

## 18. Plano de documentação e reprodutibilidade

### 18.1 Repositórios e convenções de nomeação

Repositório Git com versionamento semântico.

### 18.2 Templates e artefatos padrão

Templates de tarefas, questionários e planilhas.

### 18.3 Plano de empacotamento para replicação futura

Disponibilização pública do material experimental.

---

## 19. Plano de comunicação

### 19.1 Públicos e mensagens-chave pré-execução

Orientador e participantes.

### 19.2 Canais e frequência de comunicação

Reuniões presenciais e e-mail.

### 19.3 Pontos de comunicação obrigatórios

Início, ajustes e encerramento do experimento.

---

## 20. Critérios de prontidão para execução (Definition of Ready)

### 20.1 Checklist de prontidão (itens que devem estar completos)

- Protocolo definido
- Participantes recrutados
- Ferramentas configuradas

### 20.2 Aprovações finais para iniciar a operação

Aprovação do orientador.
