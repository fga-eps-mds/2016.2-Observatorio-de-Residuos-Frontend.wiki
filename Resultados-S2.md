##Esclarecimentos

As métricas do time são analisadas com o objetivo de proporcionar uma melhora continua ao decorrer das sprints e ela ocorre da seguinte forma:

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

![](http://i.imgur.com/KVJG4t1.jpg)
###2.Burn Down
![](http://i.imgur.com/ZZnYanO.png)
###3.Velocity
![](http://i.imgur.com/joQ2pEZ.png)
##4.Débito Técnico

| Estória | Pontuação | Posição Kanban |
|----------|-----------|----------------|
|     Eu como usuário desejo visualizar todas as funcionalidades da aplicação para selecionar a funcionalidade que desejo     |      3     |          In Progress     |
|Eu, como usuário desejo visualizar Incidentes no mapa para me informar sobre incidentes próximos	|8	|Planned|

###5.EVM Agile
![](http://i.imgur.com/UJdhrwq.jpg)

| -   | Sprint 2  | Significado                       |
|-----|-----------|-----------------------------------|
| RPC | 31        | Pontos completados da release     |
| APC | 30.59%    | Porcentagem completada da release |
| PPC | 18.82%    | Porcentagem planejada concluída   |
| AC  | $4,848.14 | Valor Real                        |
| PV  | $2,502.26 | Valor Planejado                   |
| EV  | $4,066.18 | Valor Agregado                    |
| CV  | -$1,720.31  | Variação de Custos                |
| SV  | $0.00 | Variação de Prazos                |
| SPI | 0.738     | Indíce de Desempenho de Prazo     |
| CPI | 1.000     | Indíce de Desempenho de Custos    |
**Análise Scrum Master:**

###6.Retrospectiva


| Gostei                                                                | Gostaria                                                     |
|-----------------------------------------------------------------------|--------------------------------------------------------------|
| Hangouts bem sucedidos                                                | Mais slackbot, menos geekbot                                 |
| Trabalhos da sprint bem sucedidos                                     | Que o trabalho não fosse deixado para domingo                |
| De ver todo mundo empenhado                                           | Que certas pessoas tivessem mais commits                     |
| Da iteração do grupo                                                  | Mais felicidade                                              |
| De aprender Jasmine                                                   | De ser o amoedo                                              |
| De terminar minha US                                                  | De matar o slackbot                                          |
| GPP muito mais participativo                                          | De estar de férias                                           |
| Várias pessoas usaram Jasmine                                         | Que as pessoas olhassem os critérios de aceitação            |
| Velocity bom                                                          | De ter critérios de aceitação melhor definidos.              |
| Slackbot                                                              | Que as atividades fossem terminadas na segunda antes das 0h. |
| Daylies com o Geekbot, as respostas de certas pessoas são fantásticas | Que os jogos realmente parassem de influenciar o DEV.        |
| Do desempenho do grupo                                                | De melhorar a daily.                                         |
| Da iteração do grupo                                                  | Pessoal começar a fazer as coisas mais cedo.                 |
| De ter ficado mais animado                                            | Não deixar as coisas para última hora.                       |
| Pessoal mais integrado                                                | Parar de sumir, comos um time.                               |
| Slack ta bem mais agitado, o que facilita a comunicação               | Continuar os pareamento constante.                           |
| Integração do time                                                    | O Geekbot precisa melhorar                                   |
| Melhor controle e planejamento                                        | Pontualidade dos integrantes.                                |
| Estar indo bem com testes com ionic                                   |                                                              |
| A comunicação do time melhorou                                        |                                                              |
| A equipe aparenta está mais empenhada                                 |                                                              |
| As histórias começaram a sair                                         |                                                              |
| Fazer testes é legal                                                  |                                                              |

**Análise Scrum Master:**  
Pode ser observado que, nessa sprint, a interação entre os membros aumentou. As mudanças realizadas com foco nos ítens de "gostaria" da sprint anterior obtiveram um bom nível de sucesso, especialmente a automatização das dailies por meio da ferramenta _geekbot_. Alguns problemas de comunicação ainda existem neste momento - isto pois alguns membros do grupo reduzem suas atividade em determinados dias da semana. Apesar de a utilização do _geekbot_ para realizar as dailies automatizadas, ainda há certos detalhes que devem ser melhorados, especialmente com relação às perguntas realizads pelo mesmo. 

##Métricas Produto
###1.GPA Front-End
![](http://i.imgur.com/dN7Jq5b.png)
###2.GPA Back-End
![](http://i.imgur.com/XEfoWHk.png)
###3.Coverage Front-End
![](http://i.imgur.com/slSUPOp.png)
###4.Coverage Back-End
![](http://i.imgur.com/cPU7TO5.png)

**Análise Scrum Master e Tracker:** Foi dividido o repositório em dois repositórios diferentes, sendo um para o backend e outro para o frontend, o gpa se manteve alto, pelo fato da quantidade de código ainda não influenciar no mesmo, a cobertura do backend acabou abaixando devido a complicações nos testes, entretanto foi observado um avanço nos testes no frontend, porém não alcançamos a marca desejada de testes, sendo o foco para a próxima sprint.

##Relatório - Reunião com PO

###Decisões Técnicas

* Necessidade de mudança do nome da funcionalidade "Mapa"  
* Decisões de design da tela intermediária do aplicativo  
  
    >Utilização de uma barra de navegação;  
    >Tela introdutória no primeiro acesso;  
    >Iniciar no mapa a partir do segundo acesso;  
    >Gerar um protótipo para a próxima reunião com o P.O.  
  
* Detalhes das marcações criadas  
  
    >Não necessitam de título;  
    >O primeiro detalhe deve ser o tipo do incidente;  
    >Deve ser recuperado o endereço da marcação (pelo GPS).  
