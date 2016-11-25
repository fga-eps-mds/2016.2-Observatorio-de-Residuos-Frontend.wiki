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

![](http://i.imgur.com/TKVA6uA.jpg)

###2.Burn Down
![](http://i.imgur.com/dK6mWbO.jpg)
###3.Velocity
![](http://i.imgur.com/3rY7Jci.jpg)
###4.Débito Técnico

| Estória | Pontuação | Posição Kanban |
|----------|-----------|----------------|
|      Eu, como usuário cadastro desejo excluir meu próprio cadastro para deletar minha inscrição do aplicativo    |    2       |     Planned           |
|      Eu, como desenvolvedor desejo refatorar o layout para padronizar com a aplicação web    |      5     |    In Progress            |


###5.EVM Agile
![](http://i.imgur.com/cDqqYrm.jpg)

| -   | Sprint 5    | Significado                       |
|-----|-------------|-----------------------------------|
| RPC | 78          | Pontos completados da release     |
| APC | 7.06%       | Porcentagem completada da release |
| PPC | 9.41%       | Porcentagem planejada concluída   |
| AC  | $12,198.54  | Valor Real                        |
| PV  | $1,251.13   | Valor Planejado                   |
| EV  | $938.35     | Valor Agregado                    |
| CV  | -$11,260.19 | Variação de Custos                |
| SV  | -$312.78    | Variação de Prazos                |
| SPI | 0.918       | Indíce de Desempenho de Prazo     |
| CPI | 1.000       | Indíce de Desempenho de Custos    |
**Análise Scrum Master:**

###6.Retrospectiva

| Gostei | Gostaria |  
|--------|----------|  
|        | Que GPP voltasse a trabalhar com ânimo, estamos atrasados |  
|        | De mais foco no projeto pelo Scrum Master e Product Owner |  
|        | Que os jogos realmente parassem de impactar no desenvolvimento |  
|        | Maior presença de GPP                                     |
|        | Melhor escolha das US                                     |  
|        | De terminar essa coisa logo                               |
|        | De superar a depressão                                    |  
|        | De que quando alguém pareasse comigo não me esquecesse    |  
|        | De que alguém não sumisse e terminasse a US dele de 2 Sprints já |  
|        | Presença de membros                                       |  
|        | GPP tem que entender de código                            |
|        | Planejar melhor as Sprints                                |  
|        | Fazer merge na terça-feira                                |  
|        | Mais GPP                                                  |  
|        | Dormir mais                                               |  
|        | Grupo com mais conhecimento técnico                       |  
|        | Coaches mais presentes                                    |  
|        | MDS não desanimasse                                       |  

**Análise Scrum Master:**  
Essa sprint foi um momento crítico do desenvolvimento. Como é possível observar pelo resultado da retrospectiva, houve um distanciamento dos membros da equipe. Alguns tiveram problemas pessoais e outros diminuíram a produtividade por outros motivos. É clara a necessidade de mudanças na dinâmica da equipe, tanto em comunicação, quanto em trabalho. Um dos principais problemas enfrentados neste momento foi a falta de motivação que se alastrou pelos membros. A maior presença dos papéis de Scrum Master e Product Owner seria uma forma de amenizar esta dificuldade.

##Métricas Produto
###1. GPA Back-end
![](http://i.imgur.com/fBF77Mn.png)
###2. GPA Front-end
![](http://i.imgur.com/1xKovFS.png)
###3. Coverage Back-end
![](http://i.imgur.com/qIVULE1.png)
###4. Coverage Front-end
![](http://i.imgur.com/ks8t3Az.png)

**Análise Scrum Master e Tracker:** Conseguimos concertar o coverage badge na ferramenta Code Climate para ambos os repositórios. Sobre o GPA, ele se manteve alto no backend, e isso se deve ao fato de ser baixo a quantidade de código gerado nesse repositório, no frontend muito código foi alterado para reduzir a quantidade de duplicação dentro do mesmo. A cobertura no backend foi se mantendo a mesma, e isso está se tornando um problema, a cobertura baixa apresentada no frontend se deve ao fato de terensido alterado códigos em algumas controllers e não terem sido refeito os testes além de outros testes que foram negligenciados. O foco para a proxima sprint será garantir a cobertura em ambos backend e frontend.

##Relatório - Reunião com PO


* Aprovação das funcionalidades atuais: 
  
    >**Aprovação do novo layout**  
    >Polir algumas funcionalidades e layout.  

* Esclarecimento de dúvidas sobre o banco de dados da aplicação: 
  
    > PEVs podem ter mais de um tipo; 
    > As tabelas 'cores' e 'tonalidades' são dispensáveis para a aplicação.

* Prioridades para próxima Sprint:
  
    >Polimento;  
    >Finalização das funcionalidades programadas.  


