##**Histórico de Versões**

[Política de Versionamento](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Plano-de-Gerenciamento-do-Projeto#pol%C3%ADtica-de-versionamento)

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 21/09/2016 | Criação do Documento                                           | Cauê            |
| 0.2        | 21/09/2016 | Inserção das imagens dos testes                                | Cauê            |
| 0.3        | 21/09/2016 | Comentários sobre os testes                                    | Cauê            |
| 1.0        | 21/09/2016 | Adaptação para a wiki do relatório de teste                    | Cauê            |
| 1.1        | 03/09/2016 | Refatoração total do relatório de teste                        | Cauê            | 
| 1.2        | 24/11/2016 | Inserção do TC01 ao TC03                                       | Cauê            |
| 1.3        | 25/11/2016 | Inserção do TC08 ao TC10 e TC13 ao TC17                        | Cauê            |
| 1.4        | 25/11/2016 | Inserção do TC06, TC07, TC11 e TC12                            | Cauê            |
     

## [**TC01 - Visualizar Tô de Olho**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc01---visualizar-t%C3%B4-de-olho)                                  
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC01 - Visualizar Tô de Olho | - | Aparecer todos os incidentes cadastrados no mapa                            | Apareceram todos os incidentes cadastrados no mapa                            | Sucesso |
| TC01 - Visualizar Tô de Olho | - | Aparecer os incidentes cadastrados pelo usuário na tela de minhas marcações | Apareceram os incidentes cadastrados pelo usuário na tela de minhas marcações | Sucesso |
| TC01 - Visualizar Tô de Olho | - | Aparecer os incidentes próximos ao usuário na tela de marcações próximas    | Apareceram os incidentes próximos ao usuário na tela de marcações próximas    | Sucesso |


## [**TC02 - Visualizar Tô Contribuindo**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc02---visualizar-t%C3%B4-contribuindo)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC02 - Visualizar Tô Contribuindo | - | Aparecer todos os artigos cadastrados do Observatório de Resíduos na tela do usuário  | Apareceu todos os artigos cadastrados do Observatório de Resíduos na tela do usuário  | Sucesso |
| TC02 - Visualizar Tô Contribuindo | - | Aparecer todos os projetos cadastrados do Observatório de Resíduos na tela do usuário | Apareceu todos os projetos cadastrados do Observatório de Resíduos na tela do usuário | Sucesso |
| TC02 - Visualizar Tô Contribuindo | - | Aparecer informações de um artigo ao clicar nele                                      | Apareceu informações de um  artigo ao clicar nele                                     | Sucesso |
| TC02 - Visualizar Tô Contribuindo | - | Aparecer informações de um projeto ao clicar nele                                     | Apareceu informações de um projeto ao clicar nele                                     | Sucesso |


## [**TC03 - Visualizar PEVs**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc03---visualizar-pevs)                                  
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC03 - Visualizar PEVs | - | Aparecer todos as pevs cadastradas no mapa                        | Apareceram todas as pevs cadastradas no mapa                        | Sucesso |
| TC03 - Visualizar PEVs | - | Aparecer as pevs cadastradas pelo usuário em minhas marcações     | Aparecer as pevs cadastradas pelo usuário em minhas marcações       | Sucesso |
| TC03 - Visualizar PEVs | - | Aparecer as pevs próximos ao usuário em marcações próximas        | Apareceram as pevs próximas ao usuário em marcações próximas        | Sucesso |

     
## [**TC04 - Criar Cadastro**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-teste#tc04---criar-cadastro)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC04 - Criar Cadastro | Primeiro nome        | Nome com caracteres de a-z e A-Z. Tamanho máximo de 30 caracteres.                                                                     | Números, caracteres especiais ou sem preenchimento. Tamanho superior a 30 caracteres.         |
| TC04 - Criar Cadastro | Último nome          | Nome com caracteres de a-z e A-Z.                                                                                                      | Números, caracteres especiais ou sem preenchimento.                                           |
| TC04 - Criar Cadastro | Email                | Caracteres A-Z, a-z, 0-9. Além desses caracteres, é permitido usar: “ - ”, “ _ ” , ” . ” , “+”, “@”. Tamanho máximo de 260 caracteres. | Outros caracteres, espaços em branco ou sem preenchimento. Tamanho superior a 260 caracteres. |
| TC04 - Criar Cadastro | Senha                | Qualquer caractere. Tamanho ilimitado.                                                                                                 | Sem preenchimento.                                                                            |
| TC04 - Criar Cadastro | Confirmação de Senha | Confirmação de senha igual a senha.                                                                                                    | Confirmação de senha diferente da senha.                                                      |
| TC04 - Criar Cadastro | Estado               | Opção selecionada.                                                                                                                     | Opção não selecionada.                                                                        |
| TC04 - Criar Cadastro | Gênero               | Opção selecionada.                                                                                                                     | Opção não selecionada.                                                                        |
| TC04 - Criar Cadastro | Tipo de Perfil       | Opção selecionada.                                                                                                                     | Opção não selecionada.                                                                        |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC04 - Criar cadastro | Primeiro nome válido                             | Primeiro nome cadastrado com sucesso.        | Primeiro nome cadastrado com sucesso.        | Sucesso |
| TC04 - Criar cadastro | Primeiro nome inválido                           | Primeiro nome não cadastrado.                | Primeiro nome não cadastrado.                | Sucesso |
| TC04 - Criar cadastro | Último nome válido                               | Último nome cadastrado com sucesso.          | Último nome cadastrado com sucesso.          | Sucesso |
| TC04 - Criar cadastro | Último nome inválido                             | Último nome não cadastrado.                  | Último nome não cadastrado.                  | Sucesso |
| TC04 - Criar cadastro | Email válido                                     | Email cadastrado com sucesso.                | Email cadastrado com sucesso.                | Sucesso |
| TC04 - Criar cadastro | Email inválido                                   | Email não cadastrado.                        | Email não cadastrado.                        | Sucesso |
| TC04 - Criar cadastro | Senha válida                                     | Senha cadastrada com sucesso.                | Senha cadastrada com sucesso.                | Sucesso |
| TC04 - Criar cadastro | Senha inválida                                   | Senha não cadastrada.                        | Senha não cadastrada.                        | Sucesso |
| TC04 - Criar cadastro | Confirmação de senha válida                      | Confirmação de senha cadastrada com sucesso. | Confirmação de senha cadastrada com sucesso. | Sucesso |
| TC04 - Criar cadastro | Confirmação de senha inválida                    | Confirmação de senha não cadastrada.         | Confirmação de senha não cadastrada.         | Sucesso |
| TC04 - Criar cadastro | Estado válido                                    | Estado cadastrado com sucesso.               | Estado cadastrado com sucesso.               | Sucesso |
| TC04 - Criar cadastro | Estado inválido                                  | Estado não cadastrado.                       | Estado não cadastrado.                       | Sucesso |
| TC04 - Criar cadastro | Gênero válido                                    | Gênero cadastrado com sucesso.               | Gênero cadastrado com sucesso.               | Sucesso |
| TC04 - Criar cadastro | Gênero inválido                                  | Gênero não cadastrado.                       | Gênero não cadastrado.                       | Sucesso |
| TC04 - Criar cadastro | Tipo de Perfil válido                            | Tipo de perfil cadastrado com sucesso.       | Tipo de perfil cadastrado com sucesso.       | Sucesso |
| TC04 - Criar cadastro | Tipo de Perfil inválido                          | Tipo de perfil não cadastrado.               | Tipo de perfil não cadastrado.               | Sucesso |


## [**TC05 - Fazer Login**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-teste#tc05---fazer-login)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC05 - Fazer Login    | Login com Google+    | Ter uma conta no google+.                                                                                                              | Não ter uma conta no google+.                                                                 |
| TC05 - Fazer Login    | Login com Facebook   | Ter uma conta no facebook.                                                                                                             | Não ter uma conta no facebook.                                                                |
| TC05 - Fazer Login    | Email                | Email cadastrado.                                                                                                                      | Email não cadastrado ou sem preenchimento.                                                    |
| TC05 - Fazer Login    | Senha                | Senha correta de acordo com o e-mail cadastrado.                                                                                       | Senha incorreta de acordo com o e-mail cadastrado ou sem preenchimento.                       |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC05 - Fazer login    | Login com google+ válido                         | Login com google+ cadastrado com sucesso.    | Login com google+ cadastrado com sucesso.    | Sucesso |
| TC05 - Fazer login    | Login com google+ inválido                       | Login com google+ não cadastrado.            | Login com google+ não cadastrado.            | Sucesso |
| TC05 - Fazer login    | Login com facebook válido                        | Login com facebook cadastrado com sucesso.   | Login com facebook cadastrado com sucesso.   | Sucesso |
| TC05 - Fazer login    | Login com facebook inválido                      | Login com facebook não cadastrado.           | Login com facebook não cadastrado.           | Sucesso |
| TC05 - Fazer login    | Email cadastrado                                 | Login com Email feito com sucesso.           | Login com Email feito com sucesso.           | Sucesso |
| TC05 - Fazer login    | Email não cadastrado                             | Login com Email não realizado.               | Login com Email não realizado.               | Sucesso |
| TC05 - Fazer login    | Senha está de acordo com o e-mail cadastrado     | Login com Senha correta feita com sucesso.   | Login com Senha correta feita com sucesso.   | Sucesso |
| TC05 - Fazer login    | Senha não está de acordo com o e-mail cadastrado | Login com Senha errado não realizado.        | Login com Senha errado não realizado.        | Sucesso |


## [**TC06 - Informar Incidente**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc06---informar-incidente)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC06 - Informar Incidente | Foto pela câmera  | Com ou sem foto        | -                        |
| TC06 - Informar Incidente | Foto pela galeria | Com ou sem foto        | -                        |
| TC06 - Informar Incidente | Nome              | Qualquer caractere     | Sem preenchimento        |
| TC06 - Informar Incidente | Tipo              | Qualquer tipo colocado | Sem nenhum tipo colocado |
| TC06 - Informar Incidente | Descrição         | Qualquer caractere     | Sem preenchimento        |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC06 - Informar Incidente | Foto pela câmera   | Foto da câmera cadastrada  | Foto da câmera cadastrada  | Sucesso |
| TC06 - Informar Incidente | Foto pela galeria  | Foto da galeria cadastrada | Foto da galeria cadastrada | Sucesso |
| TC06 - Informar Incidente | Nome válido        | Nome cadastrado            | Nome cadastrado            | Sucesso |
| TC06 - Informar Incidente | Nome inválido      | Nome não cadastrado        | Nome não cadastrado        | Sucesso |
| TC06 - Informar Incidente | Tipo inválido      | Tipo cadastrado            | Tipo cadastrado            | Sucesso |
| TC06 - Informar Incidente | Tipo inválido      | Tipo não cadastrado        | Tipo não cadastrado        | Sucesso |
| TC06 - Informar Incidente | Descrição válida   | Descrição cadastrada       | Descrição cadastrada       | Sucesso |
| TC06 - Informar Incidente | Descrição inválida | Descrição não cadastrada   | Descrição não cadastrada   | Sucesso |


## [**TC07 - Editar Incidente**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc07---editar-incidente)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC07 - Editar Incidente | Foto pela câmera  | Com ou sem foto        | -                        |
| TC07 - Editar Incidente | Foto pela galeria | Com ou sem foto        | -                        |
| TC07 - Editar Incidente | Nome              | Qualquer caractere     | Sem preenchimento        |
| TC07 - Editar Incidente | Tipo              | Qualquer tipo colocado | Sem nenhum tipo colocado |
| TC07 - Editar Incidente | Descrição         | Qualquer caractere     | Sem preenchimento        |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC07 - Editar Incidente | -                  | Aparecer a tela de editar incidente quando clicado para editar incidente | Apareceu a tela de editar incidente quando clicado para editar incidente | Sucesso |
| TC07 - Editar Incidente | Foto pela câmera   | Foto da câmera cadastrada  | Foto da câmera cadastrada  | Sucesso |
| TC07 - Editar Incidente | Foto pela galeria  | Foto da galeria cadastrada | Foto da galeria cadastrada | Sucesso |
| TC07 - Editar Incidente | Nome válido        | Nome cadastrado            | Nome cadastrado            | Sucesso |
| TC07 - Editar Incidente | Nome inválido      | Nome não cadastrado        | Nome não cadastrado        | Sucesso |
| TC07 - Editar Incidente | Tipo inválido      | Tipo cadastrado            | Tipo cadastrado            | Sucesso |
| TC07 - Editar Incidente | Tipo inválido      | Tipo não cadastrado        | Tipo não cadastrado        | Sucesso |
| TC07 - Editar Incidente | Descrição válida   | Descrição cadastrada       | Descrição cadastrada       | Sucesso |
| TC07 - Editar Incidente | Descrição inválida | Descrição não cadastrada   | Descrição não cadastrada   | Sucesso |


## [**TC08 - Apagar incidente**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc08---apagar-incidente)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC08 - Apagar Incidente | - | Ter apagado um incidente ao fazer uma denúncia | Incidente apagado ao fazer a denúncia     | Sucesso   |
| TC08 - Apagar Incidente | - | Ter apagado um incidente ao fazer uma denúncia | Incidente não apagado ao fazer a denúncia | Insucesso |


## [**TC09 - Monitorar incidentes**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc09---monitorar-incidentes)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC09 - Monitorar incidentes | - | Aparecer todas as informações do incidente cadastrado no mapa quando clica emcima do incidente no mapa. | Apareceram todas as informações do incidente clicado no mapa. | Sucesso |
| TC09 - Monitorar incidentes | - | Aparecer todas as informações do incidente cadastrado pelo usuário na tela de minhas marcações quando clicado emcima. | Apareceram todas as informações do incidente cadastrados pelo usuário na tela de minhas marcações. | Sucesso |
| TC09 - Monitorar incidentes | - | Aparecer todas as informações do incidente próximo ao usuário na tela de marcações próximas quando clicado emcima. | Apareceram todas as informações do incidente próximos ao usuário na tela de marcações próximas. | Sucesso |


## [**TC10 - Eu vi / não vi incidente**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc10---eu-vi--n%C3%A3o-vi-incidente)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC10 - Eu vi / não vi incidente | - | Aparecer mais 1 ponto no ícone do eu vi incidente quando clicar no eu vi incidente e subir 1 ponto na pontuação geral do incidente          | Apareceu mais 1 ponto no ícone do eu vi incidente e subiu 1 ponto na pontuação geral do incidente      | Sucesso |
| TC10 - Eu vi / não vi incidente | - | Aparecer mais 1 ponto no ícone do eu não vi incidente quando clicar no eu não vi incidente e descer 1 ponto na pontuação geral do incidente | Apareceu mais 1 ponto no ícone do eu não vi incidente e desceu 1 ponto na pontuação geral do incidente | Sucesso |


## [**TC11 - Informar PEV**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc11---informar-pev)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC11 - Informar Pev | Foto pela câmera  | Com ou sem foto        | -                        |
| TC11 - Informar Pev | Foto pela galeria | Com ou sem foto        | -                        |
| TC11 - Informar Pev | Nome              | Qualquer caractere     | Sem preenchimento        |
| TC11 - Informar Pev | Tipo              | Qualquer tipo colocado | Sem nenhum tipo colocado |
| TC11 - Informar Pev | Descrição         | Qualquer caractere     | Sem preenchimento        |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC11 - Informar PEV | Foto pela câmera   | Foto da câmera cadastrada  | Foto da câmera cadastrada  | Sucesso |
| TC11 - Informar PEV | Foto pela galeria  | Foto da galeria cadastrada | Foto da galeria cadastrada | Sucesso |
| TC11 - Informar PEV | Nome válido        | Nome cadastrado            | Nome cadastrado            | Sucesso |
| TC11 - Informar PEV | Nome inválido      | Nome não cadastrado        | Nome não cadastrado        | Sucesso |
| TC11 - Informar PEV | Tipo inválido      | Tipo cadastrado            | Tipo cadastrado            | Sucesso |
| TC11 - Informar PEV | Tipo inválido      | Tipo não cadastrado        | Tipo não cadastrado        | Sucesso |
| TC11 - Informar PEV | Descrição válida   | Descrição cadastrada       | Descrição cadastrada       | Sucesso |
| TC11 - Informar PEV | Descrição inválida | Descrição não cadastrada   | Descrição não cadastrada   | Sucesso |


## [**TC12 - Editar PEV**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc12---editar-pev)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC12 - Editar PEV | Foto pela câmera  | Com ou sem foto        | -                        |
| TC12 - Editar PEV | Foto pela galeria | Com ou sem foto        | -                        |
| TC12 - Editar PEV | Nome              | Qualquer caractere     | Sem preenchimento        |
| TC12 - Editar PEV | Tipo              | Qualquer tipo colocado | Sem nenhum tipo colocado |
| TC12 - Editar PEV | Descrição         | Qualquer caractere     | Sem preenchimento        |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC12 - Editar PEV | -                  | Aparecer a tela de editar pev quando clicado para editar pev | Apareceu a tela de editar pev quando clicado para editar pev | Sucesso |
| TC12 - Editar PEV | Foto pela câmera   | Foto da câmera cadastrada  | Foto da câmera cadastrada  | Sucesso |
| TC12 - Editar PEV | Foto pela galeria  | Foto da galeria cadastrada | Foto da galeria cadastrada | Sucesso |
| TC12 - Editar PEV | Nome válido        | Nome cadastrado            | Nome cadastrado            | Sucesso |
| TC12 - Editar PEV | Nome inválido      | Nome não cadastrado        | Nome não cadastrado        | Sucesso |
| TC12 - Editar PEV | Tipo inválido      | Tipo cadastrado            | Tipo cadastrado            | Sucesso |
| TC12 - Editar PEV | Tipo inválido      | Tipo não cadastrado        | Tipo não cadastrado        | Sucesso |
| TC12 - Editar PEV | Descrição válida   | Descrição cadastrada       | Descrição cadastrada       | Sucesso |
| TC12 - Editar PEV | Descrição inválida | Descrição não cadastrada   | Descrição não cadastrada   | Sucesso |


## [**TC13 - Apagar PEV**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc13---apagar-pev)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC08 - Apagar Pev | - | Ter apagado uma pev ao fazer uma denúncia | Pev apagada ao fazer a denúncia     | Sucesso   |
| TC08 - Apagar Pev | - | Ter apagado uma pev ao fazer uma denúncia | Pev não apagada ao fazer a denúncia | Insucesso |


## [**TC14 - Eu vi / não vi PEV**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc14---eu-vi--n%C3%A3o-vi-pev)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC14 - Eu vi / não vi PEV | - | Aparecer mais 1 ponto no ícone do eu vi pev quando clicar no eu vi pev e subir 1 ponto na pontuação geral da pev | Apareceu mais 1 ponto no ícone do eu vi pev e subiu 1 ponto na pontuação geral da pev | Sucesso |
| TC14 - Eu vi / não vi PEV | - | Aparecer mais 1 ponto no ícone do eu não vi pev quando clicar no eu não vi pev e descer 1 ponto na pontuação geral da pev | Apareceu mais 1 ponto no ícone do eu não vi pev e desceu 1 ponto na pontuação geral da pev | Sucesso |


## [**TC15 - Denunciar irregularidade**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc15---denunciar-irregularidade)
### **Entrada dos Testes**
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC15 - Denunciar irregularidade | Título    | Qualquer caractere | Sem preenchimento |
| TC15 - Denunciar irregularidade | Descrição | Qualquer caractere | Sem preenchimento |

### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC15 - Denunciar irregularidade | Título válido      | Título cadastrado com sucesso    | Título cadastrado com sucesso    | Sucesso |
| TC15 - Denunciar irregularidade | Título inválido    | Título não cadastrado            | Título não cadastrado            | Sucesso |
| TC15 - Denunciar irregularidade | Descrição válida   | Descrição cadastrada com sucesso | Descrição cadastrada com sucesso | Sucesso |
| TC15 - Denunciar irregularidade | Descrição inválida | Descrição não cadastrada         | Descrição não cadastrada         | Sucesso |


## [**TC16 - Verificar cadastro de usuários**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc16---verificar-cadastro-de-usu%C3%A1rios)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC16 - Verificar cadastro de usuários | - | Cadastro do usuário pode ser revisado por um administrador | Sem resultado     | Insucesso |


## [**TC17 - Excluir Cadastros**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos-Frontend/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-uso#uc17---excluir-cadastros)
### **Resultado dos Testes**
|     Casos de teste    |                      Entrada                     |              Resultado esperado              |               Resultado obtido               |  Obtido |
|:---------------------:|:------------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:-------:|
| TC17 - Excluir Cadastros | - | Desativar conta criada quando clicar em desativar conta na edição de perfil e confirmar a opção de desativar | Conta desativada quando clicado em desativar conta na edição de perfil e confirmado a opção de desativar | Sucesso |
| TC17 - Excluir Cadastros | - | Não desativar conta criada quando clicar em desativar conta na edição de perfil e não confirmar a opção de desativar | Conta não desativada quando clicado em desativar conta na edição de perfil e não confirmado a opção de desativar | Sucesso |