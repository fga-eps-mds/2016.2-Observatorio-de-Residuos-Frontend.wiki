##**Histórico de Versões**

[Política de Versionamento](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Plano-de-Gerenciamento-do-Projeto#pol%C3%ADtica-de-versionamento)

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 21/09/2016 | Criação do Documento                                           | Cauê            |
| 0.2        | 21/09/2016 | Inserção das imagens dos testes                                | Cauê            |
| 0.3        | 21/09/2016 | Comentários sobre os testes                                    | Cauê            |
| 1.0        | 21/09/2016 | Adaptação para a wiki do relatório de teste                    | Cauê            |
| 1.1        | 03/09/2016 | Refatoração total do relatório de teste                        | Cauê            |     
     
     
## [**TC04 - Criar Cadastro**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-teste#tc04---criar-cadastro)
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




## [**TC05 - Fazer Login**](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-teste#tc05---fazer-login)
|     Casos de teste    |        Entrada       |                                                                Validado                                                                |                                           Invalidado                                          |
|:---------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
| TC05 - Fazer Login    | Login com Google+    | Ter uma conta no google+.                                                                                                              | Não ter uma conta no google+.                                                                 |
| TC05 - Fazer Login    | Login com Facebook   | Ter uma conta no facebook.                                                                                                             | Não ter uma conta no facebook.                                                                |
| TC05 - Fazer Login    | Email                | Email cadastrado.                                                                                                                      | Email não cadastrado ou sem preenchimento.                                                    |
| TC05 - Fazer Login    | Senha                | Senha correta de acordo com o e-mail cadastrado.                                                                                       | Senha incorreta de acordo com o e-mail cadastrado ou sem preenchimento.                       |