##**Sumário**
[1. Introdução](#1-introdu%C3%A7%C3%A3o)

* [1.1 Finalidade](#11-finalidade)

* [1.2 Escopo](#12-escopo)

* [1.3 Definições, Acrônimos e Abreviações](#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)

* [1.4 Referências](#14-refer%C3%AAncias)

* [1.5 Visão Geral](#15-vis%C3%A3o-geral)

[2. Representação Arquitetural](#2-representa%C3%A7%C3%A3o-arquitetural)

[3. Metas e Restrições da Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)

[4. Visão de Casos de Uso](#4-vis%C3%A3o-de-casos-de-uso)

* [4.1 Realizações de Casos de Uso](#41-realiza%C3%A7%C3%B5es-de-casos-de-uso)

* [4.2 Atores](#42-atores)

[5. Visão Lógica](#5-vis%C3%A3o-l%C3%B3gica)

* [5.1 Visão Geral](#51-vis%C3%A3o-geral)

* [5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)

[[6. Visão de Processos]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#6-vis%C3%A3o-de-processos)

[7. Visão de Implantação](#7-vis%C3%A3o-de-implanta%C3%A7%C3%A3o)

[[8. Visão de Implementação]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#8-vis%C3%A3o-da-implementa%C3%A7%C3%A3o)

* [[8.1 Visão Geral]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#81-vis%C3%A3o-geral)

* [[8.2 Camadas]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#82-camadas)

[[9. Visão de Dados]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#9-vis%C3%A3o-de-dados)

[[10. Tamanho e Desempenho]](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Documento-de-Arquitetura#10-tamanho-e-desempenho)

[11. Qualidade](#11-qualidade)

##**Histórico de Versões**
[Política de Versionamento](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Plano-de-Gerenciamento-do-Projeto#pol%C3%ADtica-de-versionamento)

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 28/08/2016 | Criação do Documento                                           | Luiz            |
| 0.2        | 30/08/2016 | Tópicos 2, 3 e 7                                               | Pablo           |       
| 0.3        | 02/09/2016 | Tópicos 1, 4, 5 e 11                                           | Luiz            |
| 0.4        | 03/09/2016 | Formatação e Figuras                                           | Luiz            |
| 1.0        | 04/09/2016 | Adaptação para o Github e Correções de ortografia              | Luiz            |

##1. Introdução
###1.1 Finalidade
Este documento oferece uma visão geral arquitetural abrangente do sistema, usando diversas visões arquiteturais para representar diferentes aspectos do sistema. O objetivo deste documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao sistema e implementá-las de acordo com a demanda proposta pelo Arquiteto de Software, como descrito nos principios do Rational Unified Process, o RUP.

Apesar de não possuir uma definição amplamente aceita, a Arquitetura de Software é descrita por Paul Clements e Len Bass, como sendo a estrutura das estruturas, que abrange elementos, seus comportamentos externamente visíveis e as relações entre esses elementos. A boa compreensão deste artefato é de extrema importância para total entendimento do projeto e um documento essencial para qualquer desenvolvedor envolvido.

###1.2 Escopo
O documento de arquitetura de software provém uma visão geral da arquitetura sobre a versão para aparelhos móveis do Observatório de Resíduos, um projeto atualmente em testes em sua versão web que permite o cadastro de incidentes, projetos sociais e pontos de coleta. 

As categorias deste documento foram retiradas da documentação oficial da IBM para o Rational Unified Process e adaptadas para o português.     

###1.3 Definições, Acrônimos e Abreviações
Alguns termos utilizados nesse documento, são derivados de outra língua, possui origem estrangeira, são abreviações ou acrônimos. Os mais relevantes são os seguintes:
* **RUP**: Rational Unified Process - Metodologia atualmente mantida pela IBM que visa ser customizável, prevê a colaboração entre as equipes e busca a qualidade na processo de criação de um software.
* **UML**: Unified Modelling Language - Linguagem de representação de modelos, apresentados de forma padronizada e independente de uma linguagem de programação.
* **Ionic Framework**: Framework para criação de aplicativos híbridos, utilizando HTML5, AngularJS e CSS. Utiliza um interpretador Cordova.
* **Google Firebase**: Ferramenta para utilização de arquitetura em nuvem com suporte para implementação das funções em AngularJS
* **Ruby on Rails**: Framework para criação de projetos orientados à banco de dados. Utiliza a linguagem Ruby. Possui uma comunidade muito ativa.

###1.4 Referências
1. **BASS**, Len. Software architecture in practice. Pearson Education India, 2007.
2. **KRUCHTEN**, Philippe. The rational unified process: an introduction. Addison-Wesley Professional, 2004.
3. **RUMBAUGH**, James; JACOBSON, Ivar; BOOCH, Grady. Unified Modeling Language Reference Manual, The. Pearson Higher Education, 2004.
4. **Documento de Caso de Uso**. Observatório de Resíduos - MDS/GPP 2/2016. Universidade de Brasília. 2016     

###1.5 Visão Geral      
Este documento de arquitetura de software está organizado de acordo com os padrões estabelecidos pelo IBM RUP e suas subcategorias estão organizadas dessa forma:
* **Seção 2**: Definição das constantes arquiteturais do projeto
* **Seção 3**: Estabelecimento dos objetivos da arquitetura e suas restrições
* **Seção 4**: Requisitos funcionais e não-funcionais do projeto
* **Seção 5**: Modo de realização dos principais requisitos estabelecidos
* **Seção 6**: Definição dos aspectos de design do projeto
* **Seção 7**: Processos de lançamento do projeto para testes e público
* **Seção 8**: Estabelecimento das camadas e sub camadas do projeto
* **Seção 9**: Estrutura de persistência e armazenamento de dados
* **Seção 10**: Descreve os padrões esperados para desempenho do software
* **Seção 11**: Descreve os padrões de qualidade e avaliação do projeto    

##2. Representação Arquitetural          

A arquitetura do projeto que propomos seguirá o padrão Model, View e Controller. Utilizando este padrão iremos separar estruturalmente a interação com o usuário das regras de negócio buscando facilitar o mapeamento do domínio da aplicação e a manutenção do aplicativo.
As camadas serão utilizadas da seguinte maneira:

* **Model**: Será responsável por definir o domínio da aplicação e as regras de negócio, sendo possível a identificação rápida das informações que estamos trabalhando.
* **View**: Será a responsável por toda a parte visual e de interação com o aplicativo, incluindo layouts e telas para mapear as entradas dos usuário.
* **Controller**: Será a camada central da estrutura realizando a comunicação entre as duas outras camadas, responsável por trafegar as informações entre camadas com segurança.

![MVC Architecture](http://www.moock.org/lectures/mvc/images/mvc-02.jpg)

Figura 1: Diagrama simplificado de apresentação do MVC

##3. Metas e Restrições da Arquitetura
Nossa arquitetura tem as seguintes metas e restrições:
* A aplicação deverá ser implementada em Ionic 1;
* Suporte para o sistema Android e IOS;
* Oferecer uma solução confiável;
* Utilizar boas práticas de desenvolvimento para garantir a qualidade do código;
* Disponibilidade do serviço a qualquer momento.
O observatório de resíduos estará disponível no seu site e no aplicativo, permitindo que o usuário acesse suas funções a qualquer momento tendo informações atualizadas e verificadas pela própria comunidade.

##4. Visão de Casos de Uso     
###4.1 Realizações de Casos de Uso
Alguns casos de uso são relevantes para a arquitetura do produto, são eles:
* **UC001** - Consultar o banco de dados relacionado ao ‘Tô de olho’
* **UC002** - Consultar o banco de dados relacionado ao ‘Tô contribuindo’
* **UC003** - Consultar o banco de dados relacionado aos ‘P.E.Vs’
* **UC004** - Criar cadastro sem vínculos, com Facebook ou com conta do Google
* **UC005** - Fazer login, com conta previamente criada
* **UC006** - Informar incidente - ‘Tô de olho’
* **UC007** - Informar ‘P.E.Vs’
* **UC008** - Denunciar irregularidades
* **UC009** - Verificar usuário como especial
* **UC010** - Excluir e modificar cadastros

![Case Use Diagram](https://s15.postimg.io/hmapiaror/Use_Case_Diagram0.png)

Figura 2: Diagrama de Caso de Uso

###4.2 Atores
**Visitante**: Qualquer pessoa, interessada no projeto, que pode visualizar todo o conteúdo gerado para o Observatório, isso inclui todas as funções estabelecidas, porém sem a capacidade de acrescentamento ou edição. Este ator ainda pode se cadastrar e se tornar um Cadastrado.

**Cadastrado**: Qualquer visitante, que agora registrado, possui agora permissões para adicionar conteúdo na plataforma, além de herdar todas as opções de visualização. O cadastrado ainda pode passar por uma análise se tornar um cadastrado verificado, que tem preferências durante a visualização, quem analisa os perfis são os administradores.

**Administrador**: Criadores e responsáveis pela aplicação, que herdam todas as funções de um usuário cadastrado, possuindo o poder de deletar qualquer conta e alterar o status de um cadastrado para um cadastrado verificado.

##5. Visão Lógica
###5.1 Visão Geral    

![Package Structure](https://s16.postimg.io/tp37r1yqb/packages.png)

Figura 3: Representação em Pacotes da Arquitetura

###5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
A arquitetura MVC definida previamente descreve que existem Models, Views e Controllers essenciais e são estes pacotes significativos para a arquitetura definida:
* **Modelos (models)** - Armazenamento de dados, definição dos estados das camadas e interpretação de requisições. 
* **Visão (views)** - Controle de layout e definição de design. A visão é controlada pelo Ionic e o Firebase.
* **Controles (controllers)** - Tráfego de informações entre todas as camadas, principalmente entre o Ruby on Rails e o Ionic Framework 

##6. Visão de Processos        
Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.

##7. Visão de Implantação
O projeto do site do observatório de resíduos foi desenvolvido em PHP e hoje se encontra funcionando em um servidor web e banco de dados MySQL. Utilizando Ionic desenvolveremos o aplicativo para Android e IOS sendo assim disponibilizado nas respectivas lojas dos sistemas, mas além dos recursos do próprio celular em que foi instalado o aplicativo iremos utilizar um servidor web com Ruby on Rails para responder algumas requisições do aplicativo e conectar os usuários com o banco de dados central do projeto.  

##8. Visão da Implementação

Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e os subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.

###8.1 Visão Geral

Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. 

###8.2 Camadas

Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.

##9. Visão de Dados

Uma descrição da perspectiva de armazenamento de dados persistentes do sistema. Esta seção será opcional se os dados persistentes forem poucos ou inexistentes ou se a conversão entre o Modelo de Design e o Modelo de Dados for trivial.

##10. Tamanho e Desempenho  
             
Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.

##11. Qualidade

Na arquitetura do sistema, são estabelecidas metas de qualidade e elas estão definidas desta forma:

**Escalabilidade**: 
* Descrição: Aumento da demanda dos servidores com o crescimento de usuários do aplicativo
* Solução: Os servidores são hospedados na nuvem e podem ser escalados facilmente de acordo com a necessidade

**Disponibilidade, Confiabilidade**:
* Descrição: Quedas de servidores e tempo de espera até restabelecimento
* Solução: Servidores de backup,  banco de dados organizado em núcleos e suporte ao usuário.

**Portabilidade**:
* Descrição: Utilizar outra arquitetura de dados e servidores
* Solução: Leveza na adaptação devido ao Ionic e o Ruby on Rails serem desconectados, podendo ser trocados facilmente.

**Segurança**:
* Descrição: Login autenticado e autorização ao acesso de dados
* Solução: Sistemas integrados com Facebook e Google para utilização de dados e autorização modularizada à permissões
