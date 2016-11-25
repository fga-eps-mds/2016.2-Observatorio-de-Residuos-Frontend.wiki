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

![](http://i.imgur.com/25tsaOB.jpg)
###2.Burn Down
![](http://i.imgur.com/29fjO00.png)
###3.Velocity
![](http://i.imgur.com/p3A76Nh.png)
###4.Débito Técnico

| Estória | Pontuação | Posição Kanban |
|----------|-----------|----------------|
|     Eu, como desenvolvedor desejo refatorar o layout para padronizar com a aplicação web	     |       5  |    In progress     |

###5.EVM Agile

| -   | Sprint 6    | Significado                       |
|-----|-------------|-----------------------------------|
| RPC | 88          | Pontos completados da release     |
| APC | 11.76%      | Porcentagem completada da release |
| PPC | 9.41%       | Porcentagem planejada concluída   |
| AC  | $13,762.45  | Valor Real                        |
| PV  | $1,251.13   | Valor Planejado                   |
| EV  | $1,563.92   | Valor Agregado                    |
| CV  | -$12,198.54 | Variação de Custos                |
| SV  | $312.78     | Variação de Prazos                |
| SPI | 0.946       | Indíce de Desempenho de Prazo     |
| CPI | 1.000       | Indíce de Desempenho de Custos    |

**Análise Scrum Master:**
###5.Retrospectiva

| Gostei                                                                                              | Gostaria                                                                                                            |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Estou empolgado para terminar a aplicação.                                                          | De terminar logo a aplicação, pois já estou cansado                                                                 |
| Do progresso do pessoal.                                                                            | De terminar a aplicação                                                                                             |
| Que a equipe estava mais unida do que na sprint passada.                                            | De gerar a build para IOS                                                                                           |
| Gostei de ver quase tudo do banco resolvido.                                                        | Que as pessoas olhassem as issues e trabalhassem nelas mais diretamente                                             |
| A sprint foi mais dinâmica.                                                                         | Que todo mundo utilizasse o aplicativo no celular pra ter ctz que tá rodando lá. ( mas a maioria nem baixou o sdk ) |
| Gostei de saber que já da pra rodar no android (mesmo que bugado).                                  | Semana bola de neve rolando                                                                                         |
| Aplicação andou bastante, estamos mais alinhados com as coisas que faltam e os ausentes apareceram. | GPP is dead                                                                                                         |
| Gostei de ver QUASE todo mundo aqui na retrospectiva.                                               | As issues não foram feitas                                                                                          |
| Alguns bugs do celular já foram solucionados.                                                       | O time parece muito cansado e acaba se descuidando                                                                  |
| Alguém arrumou a wiki e manteve toda a documentação sob controle.                                   | Gostaria que as pessoas do grupo me escutassem                                                                      |
| Os conhecimentos foram muito melhores destribuídos.                                                 |                                                                                                                     |
| Métricas de todas sprints terem sido geradas.                                                       |                                                                                                                     |
| Novo visual da wiki                                                                                 |                                                                                                                     |
| Todas ferramentas estarem em sincronia de informação.                                               |                                                                                                                     |
| Muitos atrasos foram feitos.                                                                        |                                                                                                                     |
**Análise Scrum Master:**

##Métricas Produto
###1. GPA Back-end
![](http://i.imgur.com/Lx3khGW.png)
###2. GPA Front-end
![](http://i.imgur.com/k3t3Ytn.png)
###3. Coverage Back-end
![](http://i.imgur.com/ahK2M0d.png)
###4. Coverage Front-end
![](http://i.imgur.com/r2qkjjh.png)

**Análise Scrum Master e Tracker:** GPA foi abaixo do ideal no backend por conta de ter sido gerado mais código no nesta parte, no frontend aconteceram novas altarações nas controller devido as alterações no backend o que resultou numa queda no seu GPA. Entretanto os testes do backend foram feitos, almentado a cobertura do código, porem por parte do frontend ainda não foi possível alcançado o valor ideal de cobertura devido terem quebrado novos testes nas funcionalidades feitas durante a sprint. 

##Relatório - Reunião com PO

Não houve Reunião devido a paralisação