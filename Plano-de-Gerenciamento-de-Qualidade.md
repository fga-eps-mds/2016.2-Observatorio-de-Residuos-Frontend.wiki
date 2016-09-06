# Plano de gerenciamento de Qualidade
 
**Versão 1.0**   

##Histórico da Revisão 

| Data       | Versão | Descrição                                                  | Autor            |  
| ---        | ---    | ---                                                        | ---              |
| 23/08/2016 | 0.1    | Criação e Fomatação do Documento                           | Antonio Carvalho |
| 03/09/2016 | 0.2    | Definição das Entregas do Projeto e Critérios de Aceitação | Vitor Nere       |
| 06/09/2016 | 0.3    | Definição das Ferramentas e das Métricas de Qualidade      | Lucas Amoêdo     | 

#1. Objetivo do Plano de Gerenciamento da Qualidade do Projeto  

  O Plano de gerenciamento da qualidade define requisitos e padrões da qualidade aplicáveis do projeto e as suas entregas e descreve como será verificado a conformidade das entregas respeitando a política de qualidade da empresa.
  
#2. Gerenciamento da Qualidade
  
  Gerenciar a qualidade do projeto requer um plano de qualidade englobado os principais processos de qualidade definidos abaixo. O plano de qualidade é desenvolvido durante a fase de planejamento do projeto para confirmar requisitos e padrões da qualidade aplicáveis ao projeto e as suas entregas e gerenciar os processos de projeto aprovados.
 
##2.1. Processos de Gerenciamento da Qualidade  
 
Garantia de Qualidade

 
Controle de Qualidade
 
##2.2. Requisitos de sucesso do projeto  
  
  O projeto será considerado um sucesso se atender a todos os critérios de aceitação das entregas, respeitar as restrições e cumprir o cronograma de execução e principalmente atender os requisitos e padrões de qualidade detalhados no plano de projeto.
           
##2.3. Métricas de Qualidade
  
| ID  | Nome                      | Definição | Nível de Aceitação | Ação para Alcançar |
| --- | ---                       | ---       | ---                | ---                |
|     | Grade Point Average (GPA) | Métrica definida pela ferramenta Code Climate, que funciona de forma análoga ao sistema de avaliação dos estudantes do Ensino Médio e Superior dos Estados Unidos. O GPA atribui uma nota que varia de 0.0 a 4.0 ao repositório do produto, baseado no tamanho do código e quantidade de problemas encontrados. | 3.5 ou mais. | Solucionar problemas de qualidade relacionados à outras métricas definidas. |
|     | Churn                     | Métrica informativa, que representa a quantidade que um mesmo arquivo foi alterado em um dado período de tempo. | Subjetivo. Arquivos alterados com frequência podem estar sujeitos à problemas de qualidade. | Prestar atenção em arquivos com Churn alto. |
|     | Complexidade Ciclomática  | Representa a quantidade de pontos de decisão em um bloco de código. Estruturas condicionais (if, else) e de repetição (for, while) contribuem para aumentar a complexidade ciclomática. | Subjetivo. Quanto menor a complexidade de um bloco de código, melhor. | Refatorar código. |
|     | Duplicação de Código      | Partes idênticas, ou muito similares, de código identificadas em um mesmo arquivo ou arquivo diferente. | Código duplicado deve sempre ser corrigido, salvo raros casos em que há uma justificativa para sua existência. | Refatorar código. |
|     | Cobertura de Código       | Representa a quantidade do código que foi testada por casos de teste. | 30% ou mais, durante a primeira entrega (release) do produto; 90% ou mais, durante a última release do produto. | Utilizar ferramentas para encontrar código não testado; produzir casos de teste. |
  
##2.4. Ferramentas de Qualidade  
  
  As ferramentas a seguir serão usadas para a verificação e assegurabilidade da qualidade do produto.
 
| Ferramenta   | Descrição da aplicação                                   | Quando aplicar | Responsável |
| ---          | ---                                                      | ---            | ---         |
| Code Climate | Verifica cobertura, complexidade e duplicação de código. | Automaticamente aplicado sempre que ocorre atualização nas branches do repositório do produto. | Gerente do Projeto |
| Jasmine      | Possibilita o desenvolvimento de testes unitários para AngularJS. | Código deve ser testado antes da atualização de cada branch do repositório do produto. | Gerente e Desenvolvedor do Projeto |
| RSpec        | Possibilita o desenvolvimento de testes unitários para Ruby on Rails | Código deve ser testado antes da atualização de cada branch do repositório do produto. | Gerente e Desenvolvedor do Projeto |
| SimpleCov    | Ferramenta de analise de cobertura de código para Ruby on Rails. | Uma vez a cada dois dias, ou imediatamente antes da realização de um merge entre branches. | Gerente do Projeto |
| Karma Coverage | Ferramenta de análise de cobertura de código que pode ser usada para AngularJS. | Uma vez a cada dois dias, ou imediatamente antes da realização de um merge entre branches. | Gerente do Projeto |
  
##2.5. Entregas do Projeto e Critérios de Aceitação  
   
| Cód. EAP | Entrega | Critérios de aceitação | Quando será verificado |
| ---      | ---     | ---                    | ---                    |
| 4.1      | Tô de Olho | 1. 100% dos casos de uso definidos para o sistema desenvolvidos.  
2. Zero erros gramaticais nas tela de usuário.  
3. Todos os testes unitários passando.  
4. Cobertura de teste no mínimo em 30%. |Ao término do desenvolvimento da Release 1 |
6.1
Tô Contribuindo
1.                  100% dos casos de uso definidos para o sistema desenvolvidos.
2.                  Zero erros gramaticais nas tela de usuário.
3.                  Todos os testes unitários passando.
4.                  Cobertura de teste no mínimo em 90%
Ao término do desenvolvimento da Release 2
6.1
Ponto de Entrega Voluntária
1.                  100% dos casos de uso definidos para o sistema desenvolvidos.
2.                  Zero erros gramaticais nas tela de usuário.
3.                  Todos os testes unitários passando.
4.                  Cobertura de teste no mínimo em 90%
Ao término do desenvolvimento da Release 2
 
