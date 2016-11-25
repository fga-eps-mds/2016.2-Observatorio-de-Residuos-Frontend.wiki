##Esclarecimentos

As métricas são analisadas com o objetivo de proporcionar uma melhora continua ao decorrer das sprints e ela ocorre da seguinte forma:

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

![](http://i.imgur.com/egkXZ33.png)

###2.Burn Down
![](http://i.imgur.com/jPZZT6T.png)
###3.Velocity
![](http://i.imgur.com/KvDdmvI.png)
###4.Débito Técnico

Não houve.
###5.EVM Agile
![](http://i.imgur.com/J4R5XAR.png)

| -   | Sprint 7    | Significado                       |
|-----|-------------|-----------------------------------|
| RPC | 103         | Pontos completados da release     |
| APC | 17.65%      | Porcentagem completada da release |
| PPC | 11.76%      | Porcentagem planejada concluída   |
| AC  | $16,108.33  | Valor Real                        |
| PV  | $1,563.92   | Valor Planejado                   |
| EV  | $2,345.87   | Valor Agregado                    |
| CV  | $0.00 | Variação de Custos                |
| SV  | $0.00    | Variação de Prazos                |
| SPI | 1.000       | Indíce de Desempenho de Prazo     |
| CPI | 1.000       | Indíce de Desempenho de Custos    |
###6.Retrospectiva


| Gostei                                | Gostaria                        |
|---------------------------------------|---------------------------------|
| Acabou!                               | Que o ano acabasse logo         |
| Deu tudo certo!                       | De ter o app para IOS           |
| Wiki ficou bem completa               | Que nao aparecessem bugs no app |
| Documentação ficou boa                |                                 |
| De terminar minha US em um dia        |                                 |
| Ver a galera preocupada em terminar   |                                 |
| Final de semestre, tudo acabando      |                                 |
| Hangouts exóticos nessa última sprint |                                 |

**Análise Scrum Master:**  
  
Essa foi a sprint final de desenvolvimento. Percebe-se por meio da retrospectiva que, pela visão da equipe, o projeto foi finalizado com sucesso. A última sprint foi prolongada e utilizada para finalizar todos os débitos e dívidas ainda existentes, e todos os seus objetivos foram atingidos com sucesso. O ânimo e a produtividade da equipe atingiram níveis inéditos neste momento, com a chegada do término das atividades, todas sendo concluídas a tempo e de forma organizada.  
##Métricas Produto
###1. GPA Back-end
[GPA - back-end](https://codeclimate.com/github/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Backend)
###2. GPA Front-end
[GPA - Front-end](https://codeclimate.com/github/fga-gpp-mds/2016.2-Observatorio-de-Residuos)
###3. Coverage Back-end
[coverage - back-end](https://codeclimate.com/github/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Backend/coverage)
###4. Coverage Front-end
[coverage - Front-end](https://codeclimate.com/github/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/coverage)

**Análise Scrum Master e Tracker:** Ao final dessa última sprint tivemos alguns problemas nos quais prejudicaram o gpa em ambos os repositórios, sendo focado apenas na finalização de nosso app, e dando uma importância a mais na cobertura do código, conseguimos com isso alcançar o valor desejado da cobertura em ambos repositórios. 

##Relatório - Reunião com PO  
* Aprovações das funcionalidades atuais:  
> Pop ups de intordução ao aplicativo;  
> Novos ícones para PEVs e incidentes no mapa;  
> Novo layout;  
> Funcionalidade de desativação de conta de usuário;  

* Considerações do PO:  
> Inverter ordem dos ícones de "Mapa" e "Criar Marcação" no layout;  
> Alterar o termo "contribuinte" na página de dados de incidente;  
> Retirar informações do autor de uma marcação de sua página - anonimato;  
