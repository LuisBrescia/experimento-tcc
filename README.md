# Proposta de TCC: Avaliação de Produtividade entre Frameworks JavaScript

## Escopo do Projeto

### Tema

Avaliação comparativa empírica de produtividade, qualidade de código e curva de aprendizado entre os principais frameworks front-end JavaScript modernos (e.g., React, Vue.js, Angular).

### Problema

A escolha de frameworks em desenvolvimento front-end é frequentemente guiada pela popularidade (hype) e pela demanda do mercado, em detrimento de uma análise técnica aprofundada de produtividade real, manutenibilidade e eficiência do desenvolvimento em projetos com escopo definido.

### Hipótese

Existe uma diferença estatisticamente significativa na produtividade, na manutenibilidade do código e na curva de aprendizado inicial entre frameworks JavaScript populares, sugerindo que a escolha baseada apenas no market share pode ser subótima para projetos específicos.

### Objetivo Geral

Estabelecer uma comparação quantitativa e qualitativa do processo de desenvolvimento, da qualidade do código gerado e da experiência do desenvolvedor (DX) ao implementar tarefas equivalentes em frameworks JavaScript selecionados, fornecendo um guia de decisão baseado em dados.

## Objetivos Específicos e Detalhamento da Metodologia

1.  **Medir a Produtividade de Implementação:** Implementar um conjunto de tarefas de complexidade progressiva (e.g., componente estático, componente com estado e requisição, componente com roteamento e manipulação de estado complexo) em cada framework por desenvolvedores com o mesmo nível de proficiência inicial no framework.
2.  **Avaliar a Legibilidade e Complexidade Estrutural do Código Gerado:** Utilizar ferramentas de análise estática (e.g., SonarQube, linters de complexidade) para obter métricas de manutenibilidade e complexidade.
3.  **Identificar e Quantificar Code Smells:** Aplicar ferramentas de linting e análise de qualidade de código para detectar e contar a ocorrência de code smells comuns no desenvolvimento front-end.
4.  **Comparar a Curva de Aprendizado e a Experiência do Desenvolvedor (DX):** Aplicar questionários padronizados (surveys) e registrar o desempenho de desenvolvedores iniciantes no framework durante a execução das tarefas.

---

# Modelo GQM (Goal-Question-Metric)

| Objetivo (Goal)                                       | Perguntas (Question)                                                  | Métricas (Metric)                                                                           |
| :---------------------------------------------------- | :-------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **1. Medir Produtividade de Implementação**           | 1.1 Quanto tempo é despendido na implementação da tarefa?             | Tempo Total de Implementação (min), Tempo de Debug (min)                                    |
|                                                       | 1.2 Qual a economia ou dispêndio de código para realizar a tarefa?    | LOC (Lines of Code), Funções Criadas (Contagem)                                             |
|                                                       | 1.3 Quão custosa é a correção de erros na execução?                   | Total de Erros Reportados (Contagem), Tempo de Correção (min)                               |
| **2. Avaliar Legibilidade e Complexidade Estrutural** | 2.1 Quão difícil é a compreensão do código gerado por um terceiro?    | Índice de Legibilidade/Manutenibilidade (Pontuação), Métrica de Aninhamento (Nesting Depth) |
|                                                       | 2.2 Quão grande é a dependência de pacotes externos?                  | Contagem de Dependências Externas, Peso Total das Dependências (KB/MB)                      |
|                                                       | 2.3 Quão aderente o código está aos padrões idiomáticos do framework? | Aderência ao Estilo (Linting Score), Violações de Estilo (Contagem)                         |
| **3. Identificar e Quantificar Code Smells**          | 3.1 Qual o grau de repetição lógica no código?                        | Percentual de Duplicação de Código (%)                                                      |
|                                                       | 3.2 Qual a complexidade das unidades de código (componentes/funções)? | Complexidade Ciclomática Média, Funções Acima do Limite (Contagem)                          |
|                                                       | 3.3 O código apresenta acoplamento excessivo ou baixa coesão?         | Coesão e Acoplamento (Metrics Score)                                                        |
| **4. Comparar Curva de Aprendizado e DX**             | 4.1 Qual o tempo inicial para alcançar a proficiência mínima?         | Tempo para Completar Tarefa Inicial (min), Dúvidas Registradas (Contagem)                   |
|                                                       | 4.2 Qual o custo inicial de adaptação e resolução de problemas?       | Erros Iniciais Críticos (Contagem), Tempo de Busca de Solução (Help Seeking Time - min)     |
|                                                       | 4.3 Qual a avaliação subjetiva da experiência de desenvolvimento?     | Nota de Usabilidade (0-10), Dificuldades Reportadas (Contagem/Qualitativa)                  |

---

# Tabela de Métricas Detalhada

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

---

## Contribuições Esperadas

- **Contribuição Científica:** Fornecer um estudo empírico e replicável que quantifica as diferenças entre frameworks em aspectos de produtividade e qualidade de código, servindo como base para futuras pesquisas em Engenharia de Software.
- **Contribuição Prática:** Oferecer um guia técnico baseado em dados para auxiliar líderes de projeto e arquitetos de software na tomada de decisão sobre a escolha de frameworks, indo além da popularidade.
