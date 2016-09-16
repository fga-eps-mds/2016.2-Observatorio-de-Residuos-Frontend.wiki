#1. Papéis e Responsabilidades

| Papel  | Responsabilidade |
|--------|------------------|
| Gestor | Identificar riscos com impactos negativos ao projeto, planejar uma eficiente gerência de riscos, coordenar ações para prevenção e mitigação de riscos, auxiliar a equipe do projeto a se recuperar de um risco de impacto negativo. |
| Desenvolvedor | Garantir qualidade do produto, diminuir a complexidade do trabalho, manter um bom nível de desempenho do produto, contornar riscos relacionado ao nível técnico do trabalho. |

#2. Identificar os riscos

Os gestores realizaram uma reunião onde levantou-se todos os riscos inerentes ao projeto em questão. A partir desse levantamento, os demais itens presentes nesse artefato foram realizados.

##2.1. Estrutura Analítica dos Riscos
A Estrutura Analítica dos Riscos (EAR) define a classificação mais comum de riscos por tipo, e serve como um guia durante o levantamento de riscos do projeto. (Fonte: PMBOK)  
  
![](http://i.imgur.com/nBgADgD.png)

##2.2. Riscos

| Cód. | Categoria      | Subcategoria | Descrição do risco                                       |
|------|----------------|--------------|----------------------------------------------------------|
| 1    | Técnica        | Tecnologia   | Dificuldade na implementação da Linguagem                |
| 2    | Técnica        | Requisitos   | Alteração dos requisitos por parte do cliente            |
| 3    | Técnica        | Qualidade    | Falta de cobertura de testes unitários                   |
| 4    | Técnica        | Requisitos   | Coleta errônea de requisitos                             |
| 5    | Organizacional | Recursos     | Abandono de membro da equipe                             |
| 6    | Organizacional | Priorização  | Priorização errônea dos requisitos                       |
| 7    | Organizacional | Dependência  | Impossibilidade de acesso ao banco de dados da aplicação |
| 8    | Gerencial      | Estimativas  | Estimativas equivocadas de tempo de atividades           |
| 9    | Gerencial      | Comunicação  | Risco não comunicado                                     |
| 10   | Gerencial      | Controle     | Atraso no cumprimento das atividades do cronograma       |

#3. Realizar análise qualitativa e quantitativa

A análise qualitativa e quantitativa dos riscos do projeto é feita a partir da probabilidade de ocorrência, do impacto gerado e a partir desses dois valores a análise do grau de risco. As tabelas a seguir mostram como esses valores são definidos.

| Probabilidade | % de certeza |
|---------------|--------------|
| 1-Muito baixa | 0 a 20%      |
| 2-Baixa       | 20 a 40%     |
| 3-Média       | 40 a 60%     |
| 4-Alta        | 60 a 80%     |
| 5-Muito Alta  | > 80%        |

O impacto varia levando em consideração a área impactada. Caso o risco gere impacto em mais de uma área, a com maior gravidade deve ser considerada.

| Impacto | Muito baixo (1)       | Baixo (2)                  | Médio (3)                             | Alto (4)                                      | Muito alto (5)            |
|---------|-----------------------|----------------------------|---------------------------------------|-----------------------------------------------|---------------------------|
| Custo   | Até 2% no orçamento   | De 2 a 5% no orçamento     | De 5 a 8% no orçamento                | De 8 a 10% no orçamento                       | Acima de 10% no orçamento |
| Tempo   | Até 2% no prazo total | De 2 a 5% no prazo         | De 5 a 8% no prazo                    | De 8 a 10% no prazo                           | Acima de 10% no prazo     |
| Escopo  |                       | Mudança impactará no custo | Mudança impactará no custo e no tempo | Mudança impactará no custo, tempo e qualidade |                           |

O grau de risco é definido pela multiplicação da probabilidade pelo impacto. Conforma tabela abaixo.

![](http://i.imgur.com/tqUHTNI.png)

Os graus de riscos serão priorizados da seguinte forma: 
* Vermelho (>14): risco elevado;
* Amarelo (>5 e <15): risco médio; 
* Verde (<6): risco baixo.

| Cód. | Risco | Categoria      | Subcategoria | Descrição do risco                                       | Prob. | Imp. |
|------|-------|----------------|--------------|----------------------------------------------------------|-------|------|
| 10   | 16    | Gerencial      | Controle     | Atraso no cumprimento das atividades do cronograma       | 4     | 4    |
| 1    | 15    | Técnica        | Tecnologia   | Dificuldade na implementação da Linguagem                | 3     | 5    |
| 9    | 12    | Gerencial      | Comunicação  | Risco não comunicado                                     | 3     | 4    |
| 3    | 10    | Técnica        | Qualidade    | Falta de cobertura de testes unitários                   | 2     | 5    |
| 4    | 10    | Técnica        | Requisitos   | Coleta errônea de requisitos                             | 2     | 5    |
| 2    | 8     | Técnica        | Requisitos   | Alteração dos requisitos por parte do cliente            | 2     | 4    |
| 5    | 8     | Organizacional | Recursos     | Abandono de membro da equipe                             | 2     | 4    |
| 8    | 6     | Gerencial      | Estimativas  | Estimativas equivocadas de tempo de atividades           | 3     | 2    |
| 6    | 3     | Organizacional | Priorização  | Priorização errônea dos requisitos                       | 1     | 3    |
| 7    | 3     | Organizacional | Dependência  | Impossibilidade de acesso ao banco de dados da aplicação | 1     | 3    |

#4. Planejar as respostas aos riscos

| Cód. | Risco | Categoria      | Subcategoria | Descrição do risco                                       | Probabilidade | Impacto | Ação     | Descrição da ação                                                                                                                               | Responsável                   |
|------|-------|----------------|--------------|----------------------------------------------------------|---------------|---------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| 10   | 16    | Gerencial      | Controle     | Atraso no cumprimento das atividades do cronograma       | 4             | 4       | Prevenir | Monitoramento diário das atividades da equipe em relação às atividades do cronograma do projeto, auxílio mútuo quando percebido risco de atraso | Antonio Carvalho              |
| 1    | 15    | Técnica        | Tecnologia   | Dificuldade na implementação da Linguagem                | 3             | 5       | Mitigar  | Realizar treinamentos e produzir e disponibilizar tutoriais                                                                                     | Lucas Amoêdo                  |
| 9    | 12    | Gerencial      | Comunicação  | Risco não comunicado                                     | 3             | 4       | Prevenir | Incentivar a comunicação de riscos entre os membros da equipe                                                                                   | Leonardo Sagmeister           |
| 3    | 10    | Técnica        | Qualidade    | Falta de cobertura de testes unitários                   | 2             | 5       | Prevenir | Monitorar a cobertura destes testes, não aceitar trabalho não testado como trabalho completo                                                    | Vitor Nere                    |
| 4    | 10    | Técnica        | Requisitos   | Coleta errônea de requisitos                             | 2             | 5       | Previnir | Todos os requisitos coletados devem ser validados com o cliente.                                                                                | Flávio Costa                  |
| 2    | 8     | Técnica        | Requisitos   | Alteração dos requisitos por parte do cliente            | 2             | 4       | Aceitar  | Analisar todos os requisitos afetados por meio da rastreabilidade e realizar as alterações necessárias, adequando o trabalho às novas decisões  | Flávio Costa                  |
| 5    | 8     | Organizacional | Recursos     | Abandono de membro da equipe                             | 2             | 4       | Aceitar  | Redistribuir o trabalho entre os membros restantes da equipe                                                                                    | Leonardo Sagmeister           |
| 8    | 6     | Gerencial      | Estimativas  | Estimativas equivocadas de tempo de atividades           | 3             | 2       | Prevenir | Alocar um gestor experiente para a elaboração do cronograma, utilizando a análise PERT                                                          | Antonio Carvalho e Vitor Nere |
| 6    | 3     | Organizacional | Priorização  | Priorização errônea dos requisitos                       | 1             | 3       | Mitigar  | Reanalisar a priorização dos requisitos e realocar esforços para os requisitos de maior prioridade                                              | Flávio Costa                  |
| 7    | 3     | Organizacional | Dependência  | Impossibilidade de acesso ao banco de dados da aplicação | 1             | 3       | Aceitar  | Criar e utilizar um banco de dados próprio com novos dados não relacionados à aplicação web                                                     | Lucas Amoêdo                  |