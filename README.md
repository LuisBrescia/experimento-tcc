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

A escolha de frameworks JavaScript para desenvolvimento front-end é frequentemente orientada por popularidade, tendências de mercado ou preferências pessoais, sem o suporte de evidências empíricas sólidas relacionadas à produtividade, qualidade do código e experiência do desenvolvedor.
Embora existam benchmarks técnicos robustos que comparam desempenho em tempo de execução (tempo de renderização, consumo de memória, load time), há também muitas comparações informais em vídeo e posts técnicos — por exemplo, os vídeos populares do Fireship — que comparam produtividade e “quem é melhor” com exemplos superficiais, sem métricas replicáveis.
Essas comparações informais costumam usar tasks simplificadas que não refletem cenários reais de desenvolvimento e raramente aplicam medidas rigorosas de produtividade ou qualidade de código. Essa lacuna — entre benchmarks de runtime bem estruturados e análises de produtividade raso-superficiais — motiva a realização de um experimento controlado que mensure o desempenho do desenvolvedor (tempo, qualidade do artefato e DX) de forma replicável.

### 2.2 Contexto organizacional e técnico

O experimento será conduzido em ambiente acadêmico controlado, utilizando frameworks JavaScript modernos (React, Vue e Angular), com IDEs padronizadas, versionamento via Git e ferramentas de análise estática de código.

### 2.3 Trabalhos e evidências prévias (internos e externos)

Estudos comparativos existentes sobre tecnologias front-end JavaScript concentram-se majoritariamente em benchmarks de desempenho runtime, utilizando aplicações equivalentes para medir tempo de carregamento, consumo de memória e outros indicadores técnicos (por exemplo, JS Web Frameworks Benchmark, análises com Lighthouse e PageSpeed).
Paralelamente, a Internet contém diversas comparações informais de produtividade e “quem é melhor” apresentadas em vídeos e artigos populares (ex.: Fireship), que muitas vezes não adotam métricas, têm tarefas pouco representativas e não seguem protocolos experimentais reproduzíveis.
Há também pesquisas baseadas em surveys e preferências declaradas por desenvolvedores, que tratam de satisfação e percepção, mas sem controle experimental. Em resumo: existem resultados técnicos sólidos sobre runtime, e muitos relatos informais sobre produtividade — porém faltam estudos controlados com desenvolvedores humanos que combinem medidas quantitativas (tempo, LOC, complexidade) e qualitativas (DX) de forma replicável.

### 2.4 Referencial teórico e empírico essencial

O experimento fundamenta-se nos princípios da Engenharia de Software, com ênfase em experimentos controlados com participantes humanos e no uso do paradigma GQM. Diferentemente de benchmarks tradicionais focados em desempenho e tempo de execução, este estudo adota métricas associadas ao processo de desenvolvimento e ao artefato produzido, sob a perspectiva da produtividade, da qualidade do código e da experiência do desenvolvedor (DX).

Neste trabalho, qualidade de código é compreendida como um conjunto de atributos relacionados à manutenibilidade, legibilidade e estrutura do artefato produzido, mensurados por métricas objetivas de software e inspeção automatizada. Especificamente, são consideradas: tamanho do código (LOC), complexidade estrutural e ocorrências de code smells (o que significa não aderência à boas práticas amplamente aceitas no ecossistema JavaScript).

Dessa forma, o estudo dialoga com trabalhos comparativos existentes sobre tecnologias JavaScript front-end, mas avança ao deslocar o foco do desempenho do software em execução para o desempenho do desenvolvedor durante o processo de implementação.

---

## 3. Objetivos e questões (Goal / Question / Metric)

### 3.1 Objetivo geral (Goal template)

Analisar e comparar tecnologias JavaScript front-end quanto à produtividade, qualidade do código e experiência do desenvolvedor, com o propósito de apoiar decisões técnicas baseadas em evidências empíricas, sob a perspectiva de desenvolvedores, em um contexto acadêmico controlado.
Embora o estudo trate de frameworks JavaScript front-end de forma geral, a avaliação empírica concentra-se em React, Vue e Angular, por representarem as soluções mais amplamente adotadas no ecossistema atual.

### 3.2 Objetivos específicos

- Medir a produtividade de implementação em cada framework.
- Avaliar legibilidade e complexidade estrutural do código produzido.
- Identificar e quantificar ocorrências de code smells.
- Comparar a curva de aprendizado e a experiência do desenvolvedor (DX).

### 3.3 Questões de pesquisa / de negócio

- Q1: Qual framework permite maior produtividade?
- Q2: Qual framework gera código mais manutenível?
- Q3: Qual framework apresenta melhor DX inicial?

### 3.4 Métricas associadas (GQM)

Tempo de implementação, LOC, complexidade ciclomática, duplicação de código, número de erros, nota de DX coletada por questionário.

---

## 4. Escopo e contexto do experimento

### 4.1 Escopo funcional / de processo (incluído e excluído)

Inclui a implementação de tarefas front-end equivalentes em cada framework. Exclui cenários de produção em larga escala, deploy e manutenção de longo prazo.

### 4.2 Contexto do estudo (tipo de organização, projeto, experiência)

Projeto acadêmico conduzido com participantes de perfil similar, com conhecimento prévio básico em JavaScript e treinamento nivelado antes da execução.

### 4.3 Premissas

- Ambiente de desenvolvimento estável e padronizado.
- Ferramentas e documentação igualmente disponíveis.
- Participantes submetidos ao mesmo treinamento inicial.

### 4.4 Restrições

Tempo limitado para execução do experimento e número reduzido de participantes.

### 4.5 Limitações previstas

Resultados limitados ao contexto acadêmico e a tarefas de escopo reduzido.

---

## 5. Stakeholders e impacto esperado

### 5.1 Stakeholders principais

Estudantes, orientador, banca avaliadora, comunidade acadêmica e desenvolvedores iniciantes.

### 5.2 Interesses e expectativas dos stakeholders

Obter evidências objetivas que auxiliem na escolha e ensino de frameworks front-end.

### 5.3 Impactos potenciais no processo / produto

Impacto restrito ao esforço experimental e à geração de conhecimento acadêmico.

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

## 13. Avaliação de validade (ameaças e mitigação)

### 13.1 Validade de conclusão

Risco de baixo poder estatístico mitigado por testes adequados.

### 13.2 Validade interna

Viés de seleção mitigado por desenho em blocos.

### 13.3 Validade de constructo

Limitações das métricas mitigadas por uso combinado de indicadores.

### 13.4 Validade externa

Os resultados do experimento são diretamente aplicáveis apenas às tecnologias avaliadas (React, Vue e Angular).

### 13.5 Resumo das principais ameaças e estratégias de mitigação

Discussão explícita das limitações no relatório final.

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
