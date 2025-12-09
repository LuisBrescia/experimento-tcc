# Proposta de TCC – Benchmark de frameworks JavaScript

| Item                       | Informação                                                                                                |
| -------------------------- | --------------------------------------------------------------------------------------------------------- |
| Título Provisório          | **Avaliação de Produtividade entre Frameworks JavaScript: Um Estudo Empírico Quantitativo e Qualitativo** |
| Autor                      | _Luís Felipe Teixeira Dias Brescia_                                                                       |
| Curso                      | _Engenharia de Software_                                                                                  |
| Instituição                | _Pontíficia Universiade Católica de Minas Gerais_                                                         |
| Orientador(a)              | _Danilo de Quadros Maia Filho_                                                                            |
| Data Prevista de Conclusão | _[12/2025]_                                                                                               |
| Natureza do Trabalho       | Trabalho de Conclusão de Curso (TCC)                                                                      |

## Contexto

O ecossistema JavaScript tornou-se um dos mais expressivos e dinâmicos do desenvolvimento web moderno. Atualmente, existe uma grande variedade de frameworks e bibliotecas dedicadas a resolver problemas semelhantes com abordagens diferentes — React, Vue.js, Angular, Svelte, entre outros. Essa diversidade trouxe versatilidade ao mercado, mas também gerou um ambiente altamente polarizado, onde comunidades e preferências ideológicas frequentemente influenciam decisões técnicas.

Discussões sobre “qual framework é melhor” são comuns, mas raramente baseadas em medições reais e comparativas. Na prática, muitos materiais se limitam a exemplos simples e análises superficiais, tornando o processo decisório mais dependente de popularidade, boca a boca ou percepção subjetiva do que de dados concretos. Esse cenário se torna ainda mais crítico quando escolhas tecnológicas são tomadas por pessoas sem experiência com desenvolvimento, resultando em decisões arriscadas para projetos de médio e longo prazo.

## Problema

Embora existam análises comparativas e vídeos ilustrativos — como o popular _"I built the same app 10 times // Which JS Framework is best?"_ (Fireship), a maioria deles carece de profundidade metodológica. Falta no meio acadêmico e profissional **um benchmark estruturado, sistemático e replicável** que avalie produtividade, curva de aprendizado e qualidade de código gerado em diferentes frameworks JavaScript.

Sem métricas reais, a decisão sobre qual framework utilizar tende a ser:

- baseada em hype e marketing;
- guiada por opinião e fanbase;
- determinada por familiaridade e não por adequação técnica;
- adotada por influência e não por evidência.

Portanto, existe uma lacuna clara: **não há uma comparação científica robusta, com dados mensuráveis e repetíveis, que permita afirmar qual framework entrega maior produtividade em determinado contexto.**

### Tema

Avaliação comparativa empírica de produtividade, qualidade de código e curva de aprendizado entre os principais frameworks front-end JavaScript modernos (e.g., React, Vue.js, Angular).

### Hipótese

Existe uma diferença estatisticamente significativa na produtividade, na manutenibilidade do código e na curva de aprendizado inicial entre frameworks JavaScript populares, sugerindo que a escolha baseada apenas no market share pode ser subótima para projetos específicos.

### Objetivo Geral

Estabelecer uma comparação quantitativa e qualitativa do processo de desenvolvimento, da qualidade do código gerado e da experiência do desenvolvedor (DX) ao implementar tarefas equivalentes em frameworks JavaScript selecionados, fornecendo um guia de decisão baseado em dados.

## Objetivos Específicos e Detalhamento da Metodologia

1.  **Medir a Produtividade de Implementação:** Implementar um conjunto de tarefas de complexidade progressiva (e.g., componente estático, componente com estado e requisição, componente com roteamento e manipulação de estado complexo) em cada framework por desenvolvedores com o mesmo nível de proficiência inicial no framework.
2.  **Avaliar a Legibilidade e Complexidade Estrutural do Código Gerado:** Utilizar ferramentas de análise estática (e.g., SonarQube, linters de complexidade) para obter métricas de manutenibilidade e complexidade.
3.  **Identificar e Quantificar Code Smells:** Aplicar ferramentas de linting e análise de qualidade de código para detectar e contar a ocorrência de code smells comuns no desenvolvimento front-end.
4.  **Comparar a Curva de Aprendizado e a Experiência do Desenvolvedor (DX):** Aplicar questionários padronizados (surveys) e registrar o desempenho de desenvolvedores iniciantes no framework durante a execução das tarefas.

# Modelo GQM (Goal-Question-Metric)

### 1. Medir Produtividade de Implementação

- **Pergunta 1.1:** Quanto tempo é despendido na implementação da tarefa?
  - **Métricas:**
    - Tempo Total de Implementação (min)
    - Tempo de Debug (min)
- **Pergunta 1.2:** Qual a economia ou dispêndio de código para realizar a tarefa?
  - **Métricas:**
    - LOC (Lines of Code)
    - Funções Criadas (Contagem)
- **Pergunta 1.3:** Quão custosa é a correção de erros na execução?
  - **Métricas:**
    - Total de Erros Reportados (Contagem)
    - Tempo de Correção (min)

## 2. Avaliar Legibilidade e Complexidade Estrutural

- **Pergunta 2.1:** Quão difícil é a compreensão do código gerado por um terceiro?
  - **Métricas:**
    - Índice de Legibilidade/Manutenibilidade (Pontuação)
    - Métrica de Aninhamento (Nesting Depth)
- **Pergunta 2.2:** Quão grande é a dependência de pacotes externos?
  - **Métricas:**
    - Contagem de Dependências Externas
    - Peso Total das Dependências (KB/MB)
- **Pergunta 2.3:** Quão aderente o código está aos padrões idiomáticos do framework?
  - **Métricas:**
    - Aderência ao Estilo (Linting Score)
    - Violações de Estilo (Contagem)

## 3. Identificar e Quantificar Code Smells

- **Pergunta 3.1:** Qual o grau de repetição lógica no código?
  - **Métricas:**
    - Percentual de Duplicação de Código (%)
- **Pergunta 3.2:** Qual a complexidade das unidades de código (componentes/funções)?
  - **Métricas:**
    - Complexidade Ciclomática Média
    - Funções Acima do Limite (Contagem)
- **Pergunta 3.3:** O código apresenta acoplamento excessivo ou baixa coesão?
  - **Métricas:**
    - Coesão e Acoplamento (Metrics Score)

## 4. Comparar Curva de Aprendizado e DX (Developer Experience)

- **Pergunta 4.1:** Qual o tempo inicial para alcançar a proficiência mínima?
  - **Métricas:**
    - Tempo para Completar Tarefa Inicial (min)
    - Dúvidas Registradas (Contagem)
- **Pergunta 4.2:** Qual o custo inicial de adaptação e resolução de problemas?
  - **Métricas:**
    - Erros Iniciais Críticos (Contagem)
    - Tempo de Busca de Solução (Help Seeking Time - min)
- **Pergunta 4.3:** Qual a avaliação subjetiva da experiência de desenvolvimento?
  - **Métricas:**
    - Nota de Usabilidade (0-10)
    - Dificuldades Reportadas (Contagem/Qualitativa)

## Tabela de Métricas Detalhada

| Métrica                                     | Descrição                                                                                | Unidade de Medida                  |
| :------------------------------------------ | :--------------------------------------------------------------------------------------- | :--------------------------------- |
| **Tempo Total de Implementação**            | Tempo gasto desde o início até a conclusão e validação da tarefa.                        | Minutos (min)                      |
| **Arquivos Modificados**                    | Quantidade de arquivos alterados ou criados para a tarefa.                               | Contagem                           |
| **LOC**                                     | Total de linhas de código não-comentário/não-vazias.                                     | Linhas                             |
| **Complexidade Ciclomática**                | Medida do número de caminhos de execução independentes em um componente/função.          | Pontuação (Número de Ramificações) |
| **Nesting Depth**                           | Níveis máximos de aninhamento de estruturas de controle.                                 | Níveis                             |
| **Índice de Legibilidade/Manutenibilidade** | Pontuação composta que avalia legibilidade, complexidade e duplicação (e.g., SonarQube). | Pontuação (0-100)                  |
| **Percentual de Duplicação**                | Razão entre linhas duplicadas e LOC total.                                               | Percentual (%)                     |
| **Funções Acima do Limite**                 | Funções ou componentes com tamanho ou complexidade acima de um limite pré-definido.      | Contagem                           |
| **Contagem de Dependências**                | Número de pacotes de terceiros utilizados no projeto.                                    | Contagem                           |
| **Peso das Dependências**                   | Tamanho agregado dos pacotes de terceiros instalados.                                    | KB/MB                              |
| **Nota de Usabilidade (DX)**                | Avaliação pessoal do desenvolvedor sobre a facilidade de uso e a experiência geral.      | Nota 0-10 (ou Escala Likert)       |
| **Dificuldades Reportadas**                 | Problemas e obstáculos mencionados ativamente pelo desenvolvedor durante a tarefa.       | Contagem                           |

## Variáveis do Estudo

| Variável                 | Tipo         | Descrição                    | Forma de Medição               |
| ------------------------ | ------------ | ---------------------------- | ------------------------------ |
| Framework                | Independente | Tecnologia utilizada         | React / Vue / Angular          |
| Tempo de Desenvolvimento | Dependente   | Mede produtividade em tempo  | Cronometragem total por tarefa |
| LOC                      | Dependente   | Linhas efetivas de código    | Contagem automática            |
| Erros                    | Dependente   | Falhas encontradas           | Alertas, falhas e linter       |
| Complexidade Ciclomática | Dependente   | Profundidade de fluxo lógico | Ferramentas estáticas          |
| Duplicação de Código     | Dependente   | Código repetido (%)          | SonarQube / análise estática   |
| Nota DX                  | Dependente   | Experiência subjetiva        | Escala Likert (0–10)           |

## Fatores, Tratamentos e Combinações

### Fatores

| Fator                   | Descrição                         |
| ----------------------- | --------------------------------- |
| Framework               | Tecnologia usada no front-end     |
| Tipo de Tarefa          | Nível progressivo de complexidade |
| Perfil do Desenvolvedor | Mesmo nível de proficiência base  |

### Tratamentos

| Fator         | Tratamentos Aplicados                                  |
| ------------- | ------------------------------------------------------ |
| Framework     | React · Vue · Angular                                  |
| Tarefa        | Estática · CRUD simples · CRUD com API · Estado Global |
| Desenvolvedor | 1 desenvolvedor treinado igualmente para todos         |

### Combinação Experimental

| Framework | Tarefa    | Execução |
| --------- | --------- | -------- |
| React     | 4 tarefas | R1–R4    |
| Vue       | 4 tarefas | V1–V4    |
| Angular   | 4 tarefas | A1–A4    |

Total: **12 execuções controladas**

## Fluxograma do Experimento e Procedimento Metodológico

Para garantir reprodutibilidade e rastreabilidade experimental, o fluxo operacional do estudo segue etapas claramente definidas, desde o planejamento até a publicação dos resultados.
Este fluxograma descreve a sequência metodológica adotada, incluindo instrumentos, coletas, participantes, métricas, variáveis analisadas e responsáveis (stakeholders).

![Fluxograma do Experimento](fluxograma.svg)

## Ameaças à Validade do Experimento

### 1. Validade Interna

Refere-se à garantia de que as diferenças observadas são causadas exclusivamente pelos frameworks selecionados.

**Riscos identificados:**

- Proficiência desigual dos participantes por familiaridade prévia com algum framework
- Diferenças no tempo de estudo/treinamento antes da execução
- Ambiente de execução pode influenciar produtividade (máquina, IDE, extensões)

**Mitigação:**
Treinamento nivelado, orientação padronizada, ambiente controlado e checklist antes da coleta.

### 2. Validade Externa

Relação entre o experimento e sua capacidade de generalização para o mundo real.

**Riscos identificados:**

- Tarefas propostas podem não representar cenários reais de produção
- Frameworks escolhidos podem não refletir todo o ecossistema JS
- Número reduzido de participantes reduz força estatística da generalização

**Mitigação:**
Tarefas com maior complexidade, frameworks amplamente utilizados, recrutamento de mais participantes.

### 3. Validade de Construção

Confiabilidade das métricas escolhidas para mensurar produtividade, qualidade e DX.

**Riscos identificados:**

- LOC pode não refletir esforço cognitivo real
- SonarQube pode ignorar nuances semânticas da qualidade do código
- Questionários subjetivos podem introduzir vieses cognitivos

**Mitigação:**
Múltiplas métricas trianguladas — quantitativas + qualitativas + self-report.

### 4. Validade de Conclusão

Relaciona-se a quão sólidas são as inferências estatísticas feitas a partir dos dados.

**Riscos identificados:**

- Amostra pequena → baixo poder estatístico
- Variabilidade alta entre participantes
- Falta de testes estatísticos adequados

**Mitigação:**
Uso de testes estatísticos paramétricos/ não paramétricos, IC95%, análise de variância.

## Contribuições Esperadas

- **Científica:** Fornecer um estudo empírico e replicável que quantifica as diferenças entre frameworks em aspectos de produtividade e qualidade de código, servindo como base para futuras pesquisas em Engenharia de Software.
- **Prática:** Oferecer um guia técnico baseado em dados para auxiliar líderes de projeto e arquitetos de software na tomada de decisão sobre a escolha de frameworks, indo além da popularidade.
- **Acadêmica:** avanço na discussão sobre produtividade e engenharia de software front-end.
