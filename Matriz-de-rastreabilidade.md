## Sumário

1. [Problema](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#1-problema)
2. [Necessidade](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#2-necessidade)
3. [Característica](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#3-caracter%C3%ADsticas)
4. [Caso de Uso](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#4-casos-de-uso)
5. [Matriz de rastreabilidade (Necessidades X Características)](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#5-matriz-de-rastreabilidade-necessidades-x-caracter%C3%ADsticas)
6. [Matriz de rastreabilidade (Característica X Casos de uso)](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#6-matriz-de-rastreabilidade-caracter%C3%ADstica-x-casos-de-uso)
7. [Diagrama de Rastreabilidade](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Matriz-de-rastreabilidade#7-diagrama-de-restreabilidade)

## Histórico de Revisão

| Data       | Versão | Descrição                                                                                                                                                                         | Autor            |
|------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| 29/08/2016 | 0.1  | Problema, Necessidade, Características, Casos de Uso, Matriz de rastreabilidade (Necessidades X Características), Matriz de rastreabilidade (Característica X Casos de uso),  Diagrama de rastreabilidade| Flávio Costa |
| 29/08/2016 | 1.0  | Formatação e Postagem na Wiki | Antonio Carvalho |

## 1. Problema

| ID  | O Problema                                                                                                | Afeta             | Cujo Impacto                                                                                                                                                                               | Uma boa Solução seria                                                |
|-----|-----------------------------------------------------------------------------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| P01 | O problema de descarte de resíduos sólidos de forma erronia pela população, fabricantes e distribuidores. | Todas as pessoas. | Causa doenças, poluição do solo, poluição do ar, poluição da água, entupimento das redes de drenagem, enchentes, degradação ambiental, depreciação imobiliária e a transmissão de doenças. | Uma ferramenta auxiliadora na gestão responsável de resíduos sólidos |

## 2. Necessidade

| ID   | Necessidade                                                      | Solução atual                                                 | Solução proposta                                                                                                      |
|------|------------------------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| NC01 | Encontrar Pontos de Entrega Voluntária de resíduos.              | Buscas no google.                                             | Marcações geográficas dos pontos de entrega voluntários próximos através do celular para ampliar o acesso aos mesmos. |
| NC02 | Falta de formas de denunciar problemas ambientais e de resíduos. | Reclame aqui e canais de televisão.                           | Marcações geográficas dos acidentes ambientais através do celular, acelerando o processo de reclamação.               |
| NC03 | Falta de espaço para divulgação de projetos ambientais.          | Publicações na internet e Universidades.                      | Uma plataforma exclusiva para este tipo de projetos e divulgações.                                                    |
| NC04 | Gerenciamento de usuários                                        | Perfis de usuário selecionáveis sem a necessidade de cadastro | Gestão de usuários para utilização de funcionalidades especificas do sistema.                                         |

##3. Características 

| ID   | Características                                                                                       |
|------|-------------------------------------------------------------------------------------------------------|
| CH01 | O sistema deverá permitir que o Usuário visualize os incidentes de resíduos sólidos nas proximidades. |
| CH02 | O sistema deverá permitir que o Usuário cadastrado marque incidentes de resíduos próximos.            |
| CH03 | O sistema deverá permitir que o Usuário visualize os Pontos de Entrega Voluntário.                    |
| CH04 | O sistema deverá permitir que o Usuário cadastrado marque Pontos de Entrega Voluntário.               |
| CH05 | O sistema deverá permitir que o Usuário visualize conteúdos publicados por outros usuários.           |
| CH06 | O sistema deverá permitir que o Usuário contribua com conteúdos próprios.                             |
| CH07 | O sistema deverá permitir que o Usuário crie um perfil de usuário cadastrado.                         |
| CH08 | O sistema deverá permitir que o Administrador tenha total controle da aplicação.                      |

##4. Casos de Uso


| ID   | Casos de Uso                    |
|------|---------------------------------|
| UC01 | Visualizar Tô de Olho           |
| UC02 | Visualizar Tô Contribuindo      |
| UC03 | Visualizar PEV’s                |
| UC04 | Criar cadastro                  |
| UC05 | Fazer login                     |
| UC06 | Informar incidentes             |
| UC07 | Editar incidente                |
| UC08 | Apagar incidente                |
| UC09 | Monitorar incidentes            |
| UC10 | Eu vi / não vi incidente        |
| UC11 | Informar PEV´s                  |
| UC12 | Editar PEV                      |
| UC13 | Apagar PEV                      |
| UC14 | Eu vi / não vi PEV              |
| UC15 | Denunciar irregularidade        |
| UC16 | Visualizar cadastro de usuários |
| UC17 | Excluir cadastros               |


##5. Matriz de rastreabilidade (Necessidades X Características)

| ---  | CH01 | CH02 | CH3 | CH4 | CH5 | CH6 | CH7 | CH8 |
|------|------|------|-----|-----|-----|-----|-----|-----|
| NC01 |      |      | X   | X   |     |     |     |     |
| NC02 | X    | X    |     |     |     |     |     |     |
| NC03 |      |      |     |     | X   | X   |     |     |
| NC04 |      |      |     |     |     |     | X   | X   |


##6. Matriz de rastreabilidade (Característica X Casos de uso)
| ------ | CH01 | CH02 | CH03 | CH04 | CH05 | CH06 | CH07 | CH08 |
|--------|------|------|------|------|------|------|------|------|
| UC01   | X    |      |      |      |      |      |      |      |
| UC02   |      |      |      |      | X    |      |      |      |
| UC03   |      |      | X    |      |      |      |      |      |
| UC04   |      |      |      |      |      |      | X    |      |
| UC05   |      |      |      |      |      |      | X    |      |
| UC06   |      | X    |      |      |      |      |      |      |
| UC07   |      | X    |      |      |      |      |      |      |
| UC08   |      | X    |      |      |      |      |      |      |
| UC09   | X    | X    |      |      |      |      |      |      |
| UC10   | X    | X    |      |      |      |      |      |      |
| UC11   |      |      | X    | X    |      |      |      |      |
| UC12   |      |      |      | X    |      |      |      |      |
| UC13   |      |      |      | X    |      |      |      |      |
| UC14   |      |      | X    | X    |      |      |      |      |
| UC15   | X    | X    | X    | X    |      |      |      |      |
| UC16   |      |      |      |      |      |      |      | X    |
| UC17   |      |      |      |      |      | X    |      | X    |

##6. Matriz de rastreabilidade (Caso de uso X Casos de uso)

| ---  | UC01 | UC02 | UC03 | UC04 | UC05 | UC06 | UC07 | UC08 | UC09 | UC10 | UC11 | UC12 | UC13 | UC14 | UC15 | UC16 | UC17 |
|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|
| UC01 |      |      |      |      |      |      |      |      |      |      |      |      |      |      | X    |      |      |
| UC02 |      |      |      |      |      |      |      |      |      |      |      |      |      |      | X    |      |      |
| UC03 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC04 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      | X    | X    |
| UC05 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC06 | X    |      |      |      |      |      | X    | X    | X    | X    |      |      |      |      |      |      |      |
| UC07 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC08 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC09 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC10 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC11 |      |      | X    |      |      |      |      |      |      |      |      | X    | X    | X    |      |      |      |
| UC12 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC13 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC14 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC15 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC16 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |
| UC17 |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |      |

##7. Diagrama de Rastreabilidade

![Imgur](https://camo.githubusercontent.com/97b299149f513175fa7b4aa0558607721af51163/687474703a2f2f692e696d6775722e636f6d2f645749795061372e706e67)


