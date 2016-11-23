##Métricas Time

####Esclarecimentos

As métricas do time são analisadas com o objetivo de proporcionar uma melhora continua ao decorrer das sprints e ela ocorre da seguinte forma:

1. **Participação de Reuniões:** Por meio desse controle pode-se inferir, além da participação, que todos os integrantes estão cientes do que está ocorrendo no projeto como um todo, facilitando, inclusive, a solução de problemas.
2. **Burn down:** Por meio desse controle mede-se o progresso da Sprint e ajuda na extração de indicadores do processo de trabalho da equipe.
3. **Velocity:** Expressa o quanto de trabalho o time consegue concluir em uma Sprint. Servindo de base para o planejamento das próximas e em caso de queda, tentar identificar o que a causou. 
4. **Débito técnico:** Indica quais estórias não foram integralmente implementadas e em que posição no kanban permaneceram, ajudando assim a identificar problemas e replanejamento da execução das mesmas.
5. **EVM Agile:** Indica como está sendo empregado o custo, o cronograma e o escopo, auxiliando a verificar objetivamente como está o desempenho e o progresso do projeto.
6. **GPA:** Métrica definida pela ferramenta Code Climate, ele atribui uma nota que varia de 0.0 a 4.0 ao repositório do produto, baseado no tamanho do código e quantidade de problemas encontrados, como a duplicação de código.
7. **Cobertura de código:** Uma porcentagem indicativa da cobertura alcançada pelos teste sobre o código, a fim de garantir que o código está operando da maneira correta. Está cobertura está sincronizada com a ferramenta Code Climate, entretanto foi feita utilizando o simplecov e o karma coverage para análise da cobertura antes de sincronizar com a branch default do projeto de ambos os repositórios.

Essas métricas associadas refletem muitos dos itens abordados na **retrospectiva**, item 6, por meio do gostei/gostaria e dão embasamento para a discussão de melhorias. 

###1. Participação em Reuniões

Abaixo pode-se visualizar a presenças nas reuniões de retrospectiva/planejamento e daily meetings, onde P significa presente e F, falta.

![](http://i.imgur.com/QXsBvcG.jpg)

###2.Burn Down
![](http://i.imgur.com/Hu49Wrl.png)
###3.Velocity
![](http://i.imgur.com/RWgbftZ.png)

###4.Débito Técnico

###5.EVM Agile

![](http://i.imgur.com/R1uMCgf.jpg)

| -   | Sprint 3   | Significado                       |
|-----|------------|-----------------------------------|
| RPC | 53         | Pontos completados da release     |
| APC | 25.88%     | Porcentagem completada da release |
| PPC | 12.94%     | Porcentagem planejada concluída   |
| AC  | $8,288.75  | Valor Real                        |
| PV  | $1,720.31  | Valor Planejado                   |
| EV  | $3,440.61  | Valor Agregado                    |
| CV  | -$4,848.14 | Variação de Custos                |
| SV  | $1,720.31  | Variação de Prazos                |
| SPI | 1.000      | Indíce de Desempenho de Prazo     |
| CPI | 1.000      | Indíce de Desempenho de Custos    |

**Análise Scrum Master:**

###6.Retrospectiva

| Gostei                                     | Gostaria                                                       |
|--------------------------------------------|----------------------------------------------------------------|
| Aprendi a fazer os testes de JS no Jarmine | Dia com 30 horas                                               |
| Consegui arrumar uma parada no JS          | Que verificassem as estórias depois de feitas ou a cada status |
| Terminamos a edição das PEVs               | Target parasse de bugar                                        |
| Aprendi melhor teste                       | Ter uma sprint mais organizada                                 |
| Melhorei meu rendimento                    | Parar de dormir tão tarde por conta de teste                   |
| De o apk ter sido gerado                   | Mais tempo para as outras matérias                             |
| De não ter sobrado débito técnico          | Melhorar daily, continuo achando as perguntas repetitivas      |
| Ter rodado o app                           |                                                                |
| Geral codando                              |                                                                |
| Coverege bonito                            |                                                                |

**Análise Scrum Master:**  
A partir dos resultados dessa retrospectiva, podemos observar que alguns dos problemas vistos na sprint anterior, como o distanciamento de alguns membros, foram sanados. Entretanto, ainda devem ser feitos ajustes nas dailies automatizadas, assim como no planejamento das sprints. Um problema levantado foi a priorização das estórias de usuário. Por falta de experiência, a equipe está tendo dificuldades em negociar com o cliente de forma correta a priorização, e isto acaba afetando o desenvolvimento. 

##Métricas Produto

###1.GPA Front-End
![](http://i.imgur.com/J8hr3vb.png)
###2.GPA Back-End
![](http://i.imgur.com/r7HiaRy.png)
###3.Covrage Back-end
![](http://i.imgur.com/cuXu0ZG.png)
###4.Coverge fom-End
![](http://i.imgur.com/1ppblQD.png)
###5.Retrospectiva

**Análise Scrum Master e Tracker:** Não conseguimos manter o GPA alto devido a quantidade de duplicação no código, e a quantidade de código gerado nessa sprint foi maior que nas anteriores. A cobertura dos testes no backend se mantiveram no valor da sprint passada, porem tivemos mais um avanço nos testes do backend demonstrando um avanço no conhecimento da equipe de desenvolvimento sobre os testes em javscript.

##Relatório - Reunião com PO

* Idéias para tornar aplicação mais intuitiva: 
  
    >**Tutorial inicial;**  
    >Pop-up.  

* Nomenclatura das funcionalidades: 

    >'P.E.Vs' não muda; 
    >'Incidentes' pode ser alterado (Buscar alternativas) - Primeiras ideias: Lixo encontrado e lixo point.

* Prioridades para próxima Sprint:
  
    >Intuição;  
    >Integração do Banco de dados.  
