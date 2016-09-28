# Política de Repositório

##**Sumário**

##Histórico de Revisão
| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1      | 09/08/2016 | Criação do Documento e Elaboração da Política de Desenvolvimento da Segunda Release| Vitor |
| 0.2      | 07/09/2016 | Elaboração da Política de Desenvolvimento da Primeira Release e Ferramenta de Integração Contínua| Lucas, Flávio |
| 1.0      | 28/09/2016 | Postagem na Wiki                                                 | Vitor          |

O desenvolvimento do projeto será guiado por duas políticas diferentes para o versionamento do produto, uma para cada entrega (release) planejada.

## Políticas de GIT
### Commit
 * Em inglês.
 * Suscintos e resumidos.

### Branches
 * Existe uma branch Master e uma branch Devel. Ambas estas branches não devem receber commits diretos por parte do time de desenvolvimento.

### Merge
 * O merge deve ser realizado por outra pessoa ou pessoas, que não tenham trabalhado na implementação daquele Caso de Uso.
Antes de cada release, a equipe de gerenciamento do projeto realiza um merge entre a branch Devel e a branch Master.

### Conflitos
 * Caso haja conflitos no Pull Request, a equipe de desenvolvimento responsável deve ser acompanhada por um gestor do projeto para aplicar as soluções cabíveis.
Após resolvidos os conflitos, um novo Pull Request deve ser realizado.

## Primeira Release

![release1](http://i.imgur.com/4Tu3a1p.png)

## Casos de Uso e Branches
* Para cada caso de uso a ser implementado, cria-se uma nova branch derivada da branch Devel.
O nome das branches deve seguir o seguinte modelo: use_case_[número do caso de uso]_[nome_do_caso_de_uso_em_inglês]
* Exemplo: use_case_3_sign_up
* Ao final da implementação do Caso de Uso, gera-se um Pull Request entre a branch implementada e a branch Devel. 

## Segunda Release

![release2](http://i.imgur.com/UO4FPmj.png)

Utiliza-se, para a segunda release, o conceito de Issues. 

## Issues e Branches
* Uma Issue é criada a partir de uma demanda que será desenvolvida.
* A Issue deve conter a descrição e especificação do que será desenvolvido.
* Pode ser criada por um gerente que irá designar a demanda a alguém de desenvolvimento ou por alguém de desenvolvimento que irá implementar uma demanda que ainda não possui uma Issue de referência.
* Para cada Issue a ser implementada, cria-se uma nova branch derivada da branch Devel.
* O nome das branches deve seguir o seguinte modelo: issue_[número da Issue]_[nome_da_issue_em_inglês]
* Exemplo: issue_3_sign_up

## Ferramenta de Integração Contínua
* A ferramenta utilizada para integração contínua aplicada em nosso projeto será o TRAVIS-CI, que através da cobertura de testes irá validar se a aplicação está se comportando conforme a maneira esperada de acordo com as alterações efetuadas dentro das branches de desenvolvimento.
Essa validação é feita através de cada build automatizado que inclui os testes para detectar os erros de integração.
