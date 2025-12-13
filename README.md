## 1. Identificação básica

### 1.1 Título do experimento

Avaliação empírica de produtividade, qualidade de código e curva de aprendizado entre frameworks JavaScript front-end.

### 1.2 ID / código

2025-2-TCC-1-001

### 1.3 Versão do documento e histórico de revisão

| Data       | Versão | Descrição                                              | Autor                             |
| ---------- | ------ | ------------------------------------------------------ | --------------------------------- |
| 2025-12-08 | 1.0    | Versão inicial do documento                            | Luís Felipe Teixeira Dias Brescia |
| 2025-12-13 | 2.0    | Formatação com novo template, revisão e ajustes finais | Luís Felipe Teixeira Dias Brescia |

**Versão atual: v2.0**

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

A escolha de frameworks JavaScript é frequentemente guiada por popularidade e opinião subjetiva, sem base empírica sólida sobre produtividade, qualidade de código e curva de aprendizado.

### 2.2 Contexto organizacional e técnico

Ambiente acadêmico, com foco em desenvolvimento front-end web utilizando frameworks JavaScript modernos (React, Vue e Angular), IDEs padronizadas e ferramentas de análise estática.

### 2.3 Trabalhos e evidências prévias (internos e externos)

Vídeos comparativos populares (ex.: Fireship) e estudos empíricos limitados na literatura acadêmica sobre produtividade em frameworks front-end.

### 2.4 Referencial teórico e empírico essencial

Engenharia de Software Empírica, GQM (Goal–Question–Metric), métricas de código (LOC, complexidade ciclomática), DX e estudos comparativos de frameworks.

---

## 3. Objetivos e questões (Goal / Question / Metric)

### 3.1 Objetivo geral (Goal template)

Analisar e comparar frameworks JavaScript front-end quanto à produtividade, qualidade do código e experiência do desenvolvedor, com o propósito de apoiar decisões técnicas baseadas em evidências, sob a perspectiva de desenvolvedores, em um contexto acadêmico controlado.

### 3.2 Objetivos específicos

- Medir produtividade de implementação.
- Avaliar legibilidade e complexidade estrutural.
- Identificar e quantificar code smells.
- Comparar curva de aprendizado e DX.

### 3.3 Questões de pesquisa / de negócio

- Q1: Qual framework permite maior produtividade?
- Q2: Qual gera código mais manutenível?
- Q3: Qual apresenta melhor DX inicial?

### 3.4 Métricas associadas (GQM)

Tempo de implementação, LOC, complexidade ciclomática, duplicação de código, número de erros, nota DX.

---

## 4. Escopo e contexto do experimento

### 4.1 Escopo funcional / de processo (incluído e excluído)

Inclui implementação de tarefas front-end equivalentes. Exclui cenários de produção em larga escala.

### 4.2 Contexto do estudo (tipo de organização, projeto, experiência)

Projeto acadêmico com desenvolvedores de perfil similar e treinamento nivelado.

### 4.3 Premissas

Ambiente estável, ferramentas disponíveis e treinamento equivalente.

### 4.4 Restrições

Tempo limitado e número reduzido de participantes.

### 4.5 Limitações previstas

Generalização limitada ao contexto acadêmico.

---

## 5. Stakeholders e impacto esperado

### 5.1 Stakeholders principais

Estudantes, orientador, comunidade acadêmica e desenvolvedores.

### 5.2 Interesses e expectativas dos stakeholders

Obter evidências objetivas para apoiar decisões técnicas.

### 5.3 Impactos potenciais no processo / produto

Impacto mínimo, restrito ao esforço experimental.

---

## 6. Riscos de alto nível, premissas e critérios de sucesso

### 6.1 Riscos de alto nível (negócio, técnicos, etc.)

Viés de proficiência e limitações estatísticas.

### 6.2 Critérios de sucesso globais (go / no-go)

Coleta completa de dados e análises estatísticas válidas.

### 6.3 Critérios de parada antecipada (pré-execução)

Indisponibilidade de participantes ou ambiente.

---

## 7. Modelo conceitual e hipóteses

### 7.1 Modelo conceitual do experimento

Framework influencia produtividade, qualidade e DX.

### 7.2 Hipóteses formais (H0, H1)

H0: Não há diferença significativa entre frameworks.
H1: Há diferença estatisticamente significativa.

### 7.3 Nível de significância e considerações de poder

α = 0,05; poder limitado pelo tamanho da amostra.

---

## 8. Variáveis, fatores, tratamentos e objetos de estudo

### 8.1 Objetos de estudo

Tarefas front-end equivalentes.

### 8.2 Sujeitos / participantes (visão geral)

Desenvolvedores com proficiência base semelhante.

### 8.3 Variáveis independentes (fatores) e seus níveis

Framework: React, Vue, Angular.

### 8.4 Tratamentos (condições experimentais)

Execução das mesmas tarefas em cada framework.

### 8.5 Variáveis dependentes (respostas)

Tempo, LOC, erros, complexidade, DX.

### 8.6 Variáveis de controle / bloqueio

Ambiente, tarefas e treinamento.

### 8.7 Possíveis variáveis de confusão conhecidas

Experiência prévia e motivação.

---

## 9. Desenho experimental

### 9.1 Tipo de desenho (completamente randomizado, blocos, fatorial, etc.)

Desenho em blocos controlados.

### 9.2 Randomização e alocação

Ordem de execução balanceada.

### 9.3 Balanceamento e contrabalanço

Treinamento e tarefas padronizadas.

### 9.4 Número de grupos e sessões

3 frameworks × 4 tarefas.

---

## 10. População, sujeitos e amostragem

### 10.1 População-alvo

Desenvolvedores front-end JavaScript.

### 10.2 Critérios de inclusão de sujeitos

Conhecimento básico em JS.

### 10.3 Critérios de exclusão de sujeitos

Especialistas em apenas um framework.

### 10.4 Tamanho da amostra planejado (por grupo)

### 10.5 Método de seleção / recrutamento

### 10.6 Treinamento e preparação dos sujeitos

Treinamento nivelado.

---

## 11. Instrumentação e protocolo operacional

### 11.1 Instrumentos de coleta (questionários, logs, planilhas, etc.)

Logs, cronômetros, SonarQube e surveys.

### 11.2 Materiais de suporte (instruções, guias)

Guias e checklists.

### 11.3 Procedimento experimental (protocolo – visão passo a passo)

Planejamento → treinamento → execução → coleta → análise.

### 11.4 Plano de piloto (se haverá piloto, escopo e critérios de ajuste)

---

## 12. Plano de análise de dados (pré-execução)

### 12.1 Estratégia geral de análise (como responderá às questões)

Comparação estatística entre frameworks.

### 12.2 Métodos estatísticos planejados

ANOVA, testes não paramétricos.

### 12.3 Tratamento de dados faltantes e outliers

### 12.4 Plano de análise para dados qualitativos (se houver)

Análise temática.

---

## 13. Avaliação de validade (ameaças e mitigação)

### 13.1 Validade de conclusão

Baixo poder estatístico.

### 13.2 Validade interna

Viés de seleção.

### 13.3 Validade de constructo

Limitações das métricas.

### 13.4 Validade externa

Contexto acadêmico.

### 13.5 Resumo das principais ameaças e estratégias de mitigação

---

## 14. Ética, privacidade e conformidade

### 14.1 Questões éticas (uso de sujeitos, incentivos, etc.)

### 14.2 Consentimento informado

### 14.3 Privacidade e proteção de dados

### 14.4 Aprovações necessárias (comitê de ética, jurídico, DPO, etc.)

---

## 15. Recursos, infraestrutura e orçamento

### 15.1 Recursos humanos e papéis

### 15.2 Infraestrutura técnica necessária

### 15.3 Materiais e insumos

### 15.4 Orçamento e custos estimados

---

## 16. Cronograma, marcos e riscos operacionais

### 16.1 Macrocronograma (até o início da execução)

### 16.2 Dependências entre atividades

### 16.3 Riscos operacionais e plano de contingência

---

## 17. Governança do experimento

### 17.1 Papéis e responsabilidades formais

### 17.2 Ritos de acompanhamento pré-execução

### 17.3 Processo de controle de mudanças no plano

---

## 18. Plano de documentação e reprodutibilidade

### 18.1 Repositórios e convenções de nomeação

### 18.2 Templates e artefatos padrão

### 18.3 Plano de empacotamento para replicação futura

---

## 19. Plano de comunicação

### 19.1 Públicos e mensagens-chave pré-execução

### 19.2 Canais e frequência de comunicação

### 19.3 Pontos de comunicação obrigatórios

---

## 20. Critérios de prontidão para execução (Definition of Ready)

### 20.1 Checklist de prontidão (itens que devem estar completos)

### 20.2 Aprovações finais para iniciar a operação
