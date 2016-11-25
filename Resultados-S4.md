##Esclarecimentos

As métricassão analisadas com o objetivo de proporcionar uma melhora continua ao decorrer das sprints e ela ocorre da seguinte forma:

1. **Participação de Reuniões:** Por meio desse controle pode-se inferir, além da participação, que todos os integrantes estão cientes do que está ocorrendo no projeto como um todo, facilitando, inclusive, a solução de problemas.
2. **Burn down:** Por meio desse controle mede-se o progresso da Sprint e ajuda na extração de indicadores do processo de trabalho da equipe.
3. **Velocity:** Expressa o quanto de trabalho o time consegue concluir em uma Sprint. Servindo de base para o planejamento das próximas e em caso de queda, tentar identificar o que a causou. 
4. **Débito técnico:** Indica quais estórias não foram integralmente implementadas e em que posição no kanban permaneceram, ajudando assim a identificar problemas e replanejamento da execução das mesmas.
5. **EVM Agile:** Indica como está sendo empregado o custo, o cronograma e o escopo, auxiliando a verificar objetivamente como está o desempenho e o progresso do projeto.
6. **GPA:** Métrica definida pela ferramenta Code Climate, ele atribui uma nota que varia de 0.0 a 4.0 ao repositório do produto, baseado no tamanho do código e quantidade de problemas encontrados, como a duplicação de código.
7. **Cobertura de código:** Uma porcentagem indicativa da cobertura alcançada pelos teste sobre o código, a fim de garantir que o código está operando da maneira correta. Está cobertura está sincronizada com a ferramenta Code Climate, entretanto foi feita utilizando o simplecov e o karma coverage para análise da cobertura antes de sincronizar com a branch default do projeto de ambos os repositórios.
 
Essas métricas associadas refletem muitos dos itens abordados na **retrospectiva**, item 6 de métricas do time, por meio do gostei/gostaria e dão embasamento para a discussão de melhorias. 

##Métricas Time

###1. Participação em Reuniões

Abaixo pode-se visualizar a presenças nas reuniões de retrospectiva/planejamento e daily meetings, onde P significa presente e F, falta.

![](http://i.imgur.com/bPDs1M9.jpg)
###2.Burn Down
![](http://i.imgur.com/OGLRoqC.jpg)
###3.Velocity
![](http://i.imgur.com/Hv7Ww26.jpg)
###4.Débito Técnico

| Estória | Pontuação | Posição Kanban |
|----------|-----------|----------------|
|    Eu, como desenvolvedor desejo refatorar o layout para padronizar com a aplicação web      |        5   |           Planned     |

###5.EVM Agile
![](http://i.imgur.com/LzPckNK.jpg)

| -   | Sprint 4   | Significado                       |
|-----|------------|-----------------------------------|
| RPC | 72         | Pontos completados da release     |
| APC | 22.35%     | Porcentagem completada da release |
| PPC | 28.24%     | Porcentagem planejada concluída   |
| AC  | $11,260.19 | Valor Real                        |
| PV  | $3,753.40  | Valor Planejado                   |
| EV  | $2,971.44  | Valor Agregado                    |
| CV  | -$8,288.75 | Variação de Custos                |
| SV  | -$781.96   | Variação de Prazos                |
| SPI | 0.935      | Indíce de Desempenho de Prazo     |
| CPI | 1.000      | Indíce de Desempenho de Custos    |
**Análise Scrum Master:**

###6.Retrospectiva


| Gostei                                                                                        | Gostaria                                        |
|-----------------------------------------------------------------------------------------------|-------------------------------------------------|
| Que aprendi banco o suficiente para saber que o banco da versão web da aplicação não está bom | que a sprint tivesse sido melhor elaborada      |
| Hangout até na chacará                                                                        | Que as US's fossem ordenadas                    |
| Trocar para o MySQL foi fácil                                                                 | não perder uma semana so com PIBIC              |
| Equipe dinâmica                                                                               | De perder meu bloqueio com front-end            |
| Comunicação boa                                                                               | Que a semana universitária tivesse rendido mais |
| Amendoim e jujuba na reunião                                                                  |                                                 |
| Ajuda do amoedo                                                                               |                                                 |
| Semana Universitária                                                                          |                                                 |
| Feriado essa semana                                                                           |                                                 |
| De dar commit no meio do mato                                                                 |                                                 |
| De adaptar o banco de dados                                                                   |                                                 |
| Da comunicação do time                                                                        |                                                 |
| Aprendi umas técnicas para debugar front-end                                                  |                                                 |

**Análise Scrum Master:**  
Durente essa sprint ocorreu a Semana Universitária, logo as aulas foram canceladas. Por motivos diversos, alguns membros da equipe se distanciaram durante este período. Isto pôde ser observado na retrospectiva pois os próprios membros que tiveram de se afastar trouxeram isto como um fator negativo da sprint. Ainda é possível se observar uma dificuldade em selecionar estórias significativas para a sprint, algo que ainda deve ser melhorado pela equipe. Sobre o GPA, ele apresentou um aumento no significativo no backend porem cse manteve o mesmo no frontend, a cobertura do backend se manteve novamente, sendo uma nova preocupação por parte da equipe, os testes do frontend ainda são complicados de serem realizados, pelo fato de algumas controllers apresentarem um comportamento diferente das já testadas.

##Métricas Produto
###1. GPA Back-end
![](http://i.imgur.com/dJ4bwke.png)
###2. GPA Front-end
![](http://i.imgur.com/DprClAi.png)
###3. Coverage Back-end
![](http://i.imgur.com/2EhGruD.png)
###4. Coverage Front-end
![](http://i.imgur.com/dhOQztz.png)

**Análise Scrum Master e Tracker:**
##Relatório - Reunião com PO

Não houve devido a semana universitária, todos os esclarecimentos e priorizações foram adiantadas na reunião da semana anterior, uma vez que já era sabido da impossibilidade de encontro.