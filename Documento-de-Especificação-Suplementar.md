##**Sumário**
[1. Introdução](#1-introdu%C3%A7%C3%A3o)

* [1.1 Finalidade](#11-finalidade)

* [1.2 Escopo](#12-escopo)

* [1.3 Definições, Acrônimos e Abreviações] (#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)

* [1.4 Referências](#14-refer%C3%AAncias)

* [1.5 Visão Geral](#15-vis%C3%A3o-geral)

[2. Funcionalidade](#2-funcionalidade)

* [2.1 Requisitos Funcionais](#21-requisitos-funcionais)

[3. Usabilidade](#3-usabilidade)

* [3.1 Requisitos de Usabilidade](#31-requisitos-de-usabilidade)

[4. Confiabilidade](#2-representa%C3%A7%C3%A3o-arquitetural)

* [4.1 Requisitos de Confiabilidade](#41-requisitos-de-confiabilidade)

[5. Desempenho](#5-desempenho)

* [5.1 Requisitos de Desempenho](#51-requisitos-de-desempenho)

[6. Interfaces](#6-interfaces)

* [6.1 Interfaces do Usuário] (#61-interfaces-do-usu%C3%A1rio)

* [6.3 Observações Legais, de Copyright e Outras] (#62-observa%C3%A7%C3%B5es-legais-de-copyright-e-outras)

##**Histórico de Versões**
[Política de Versionamento](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Plano-de-Gerenciamento-do-Projeto#pol%C3%ADtica-de-versionamento)

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 06/09/2016 | Criação do Documento                                           | Luiz            |
| 0.2        | 07/09/2016 | Tópicos 1, 2, 3, 4, 5, 6 e 7                                   | LUiz            |     
| 1.0        | 08/09/2016 | Adaptação para a Wiki                                          | Luiz            |

##1. Introdução
###1.1 Finalidade

O objetivo deste documento de especificação suplementar é detalhar todos os aspectos não abordados diretamente nos documentos de visão, caso de uso ou arquitetura. São estes aspectos, legais e reguladores, como as normas estabelecidas para bom funcionamento do sistema, atributos de qualidade, como padrões de usabilidade, confiabilidade, desempenho e suportabilidade.

###1.2 Escopo

Associado a este documento, está o projeto da versão para aparelhos móveis do Observatório de Resíduos e influencia, complementando, os documentos de visão, caso de uso e arquitetura, com informações adicionais e mais detalhadas relacionadas.

###1.3 Definições, Acrônimos e Abreviações
Alguns termos utilizados nesse documento, são derivados de outra língua, possui origem estrangeira, são abreviações ou acrônimos. Os mais relevantes são os seguintes:
* **RUP**: Rational Unified Process - Metodologia atualmente mantida pela IBM que visa ser customizável, prevê a colaboração entre as equipes e busca a qualidade na processo de criação de um software.
* **Ionic Framework**: Framework para criação de aplicativos híbridos, utilizando HTML5, AngularJS e CSS. Utiliza um interpretador Cordova.
* **Google Firebase**: Ferramenta para utilização de arquitetura em nuvem com suporte para implementação das funções em AngularJS
* **Ruby on Rails**: Framework para criação de projetos orientados à banco de dados. Utiliza a linguagem Ruby. Possui uma comunidade muito ativa.

###1.4 Referências
1. **BASS**, Len. Software architecture in practice. Pearson Education India, 2007.
2. **DAVIS**, Alan M. Software requirements: objects, functions, and states. Prentice-Hall, Inc., 1993.
3. **KRUCHTEN**, Philippe. The rational unified process: an introduction. Addison-Wesley Professional, 2004.

###1.5 Visão Geral       

Este artefato entrega todas as informações adicionais desejáveis na criação do sistema, seguindo os padrões estabelecidos pelo RUP e pela IBM. Todos os processos são de acordo com os outros artefatos definidos anteriormente. São eles, o documento de visão, o documento de arquitetura, o documento de caso de uso e o documento de caso de teste.

Todas as especificações de requisitos; funcionais e não-funcionais, interfaces e interações com o usuário são detalhadas neste artefato.

##2. Funcionalidade
###2.1 Requisitos Funcionais      
   
**[RF01] Visualização dos incidentes de resíduos sólidos nas proximidades**

A visualização dos incidentes é necessária para todos os usuários, pois consiste uma das principais funções da aplicação. A visualização é feita em dois momentos diferentes dentro da utilização do sistema, ou durante a navegação no mapa principal, ao clicar sobre um incidente ou através de uma lista, encontrada no menu lateral, que possui um filtro de proximidade e permite que o usuário visualize os incidentes dentro da distãncia estabelecida.
Ao clicar em um incidente específico, o usuário é levado para uma descrição completa do incidente, com um nome, o autor da requisição, o tipo da mesma, uma foto e a localização da marcação correspondente. O registro destas informações são realizados durante a marcação do incidente por um usuário cadastrado. Nenhum software adicional é utilizado para a resolução deste requisito. Será necessária a localização do aparelho utilizado.

**Importância**: Essencial  

**[RF02] Marcação de incidentes de resíduos pelos usuários cadastrados**

A marcação dos incidentes somente é possível, se realizada por um usuário previamente cadastrado na aplicação por qualquer um dos meios de cadastro. O cadastro somente é realizado em um momento; quando uma posição na mapa é pressionada e mantida pressionada, retornando um submenu flutuante que permite a criação de um novo incidente naquele local.
No cadastro desse incidente, é permitido tirar uma foto do local ou acessar uma já existente na memória do aparelho. As informações são preenchidas brevemente e o registro persistido na banco de dados. Nenhum software adicional é utilizado para resolução deste requisito. Os recursos utilizados do aparelho serão a localização, a câmera e o acesso ao armazenamento interno. 

**Importância**: Essencial

**[RF03] Visualização dos Pontos de Entrega Voluntária**

Possui características idẽnticas ao RF01, porém é acessado por um item diferente do menu lateral ou ao clicar no mapa principal. A diferenciação entre os incidentes é feita pelos diferentes ícones das funções. Exceto a localização do aparelho, nenhum recurso adicional é utilizado, assim com nenhum software adicional.

**Importância**: Essencial

**[RF04] Marcação dos Pontos de Entrega Voluntária pelos usuários cadastrados**

Possui características idênticas ao RF02, entretanto, os pontos de entrega voluntária só podem ser adicionados por comerciantes ou empresários (pessoa jurídica). Serão acessadas as funções de armazenamento na memoria do aparelho, acesso à memória interna, localização e câmera. 

**Importância**: Essencial

**[RF05] Visualização dos conteúdos publicados por outros usuários**

Os conteúdos publicados por usuários, constituem a funcionalidade “Tô contribuindo”, que permite a publicação de um projeto social relacionado com a preservação ambiental e a coleta de resíduos sólidos. Este requisito fundamenta a divulgação dos projetos e deve permitir o compartilhamento do projeto em redes sociais para todos os usuários. Os acessos aos projetos em sua totalidade é realizado por um navegador dentro da aplicação, acessando a versão web do Observatório de resíduos.

**Importância**: Essencial

**[RF06] Contribuição com conteúdos próprios pelos usuários cadastrados**

A criação de conteúdo próprio, deriva da funcionalidade “Tô contribuindo” e permite a divulgação de um projeto autoral, que deseja divulgação e novas ideias provindas da comunidade utilizadora da aplicação. O nível de detalhe desejado, é de acordo com a necessidade e escopo definidos pelo usuário cadastrado; Os dados desejados são, nome; responsável; tipo do projeto; descrição e fotos, sendo que as fotos podem ser tiradas durante o processo da contribuição ou acessadas da memória do dispositivo.

**Importância**: Essencial

**[RF07] Criação de um perfil de usuário cadastrado**

O perfil de usuário é criado utilizando vários métodos diferentes; O primeiro método consiste na criação direta sem sincronia com redes sociais, o cadastro é salvo diretamente na banco de dados do sistema; O segundo método é com autenticação do Facebook, que sincroniza-se pelo Google Firebase, retornando todas as informações da conta. O terceiro método é muito similar ao segundo, mas utilizando o Google para autenticação. Serão utilizados os dados provindos do Facebook e do Google e o software para intermediar a comunicação é o Google Firebase.

**Importância**: Essencial

**[RF08] Efetuação de Login por um usuário cadastrado**

O login é realizado após a autenticação do servidor, com os dados retornados do servidor de autenticação. Cada usuário é individual e uma mesma conta não pode estar em utilização em dois aparelhos simultaenamente. Serão utilizados os dados provindos do servidor de autenticação e nenhuma função adicional será utilizada.

**Importância**: Essencial

**[RF09] Atribuição de permissões totais aos administradores do sistema**

Durante o processo de desenvolvimento de software, todos os programadores e gestores participantes do time possuem acesso total em uma conta especial para testes, manutenção e evolução do software. Todas as funcionalidades estão liberadas para esse usuário e todas as funções do aplicativo podem ser utilizadas.

**Importância**: Essencial

**[RF10] Verificação de usuário por administradores para destaque de usuários cadastrados**

Os desenvolvedores e mantenedores do sistema, podem oferecer ao usuário cadastrado, privilégios especiais de utilização, como um símbolo especial de destaque e um peso diferente para confirmação de incidentes e PEVs. 

**Importância**: Essencial

##3. Usabilidade
###3.1 Requisitos de Usabilidade

**[RU01] Pequena curva de aprendizado**

O sistema deve oferecer à todos os usuários, uma curva de aprendizado muito pequena e que independente da idade ou familiaridade. Prevê-se um tutorial de utilização durante a primeira utilização

**Importância**: Necessário

**[RU02] Tempo médio de utilização**

São esperados uma utilização moderada da aplicação, onde o público-alvo não são especialistas em aplicativos, mas sim cidadãos comuns, de 18 a 50 anos. Não é esperada uma utilização constante ou diária, mas sim esporádica, com 15 minutos de utilização, duas vezes ao dia por usuário.

**Importância**: Relevante 

**[RU03] Tempo esperado para primeira utilização**

O processo de download do aplicativo de uma das lojas cadastradas não durará mais do que 	um minuto, de acordo com a velocidade média da internet na Brasil. A criação de conta não é 
confirmada por email e o login acontece logo após, porém na primeira utilização é previsto um tutorial de primeira utilização para o usuário que desejar, totalizando de 3-5 minutos para primeira utilização do software.	

**Importância**: Pouco relevante

##4. Confiabilidade
###4.1 Requisitos de Confiabilidade

**[RC01] Disponibilidade**

O sistema desenvolvido, deve estar disponível em todo território nacional brasileiro nas devidas plataformas abrangidas por 90% do tempo, devidamente estável e testado. Para garantir esta disponibilidade, serão utilizados os servidores em Ruby on Rails, hospedados gratuitamente na 'Nuvem'. Todo o serviço é gratuito e não prevê cobranças para o usuário final. Para um bom funcionamento do software em um aparelho, é necessário que o mesmo atenda os requisitos mínimos recomendados.

**Importância**: Essencial

**[RC02] Tempo Médio entre Falhas (MTBF)**

O tempo médio entre falhas, é um cálculo realizado utilizando o tempo total do funcionamento, o tempo total sem funcionamento e o número de falhas. Durante o desenvolvimento, apenas estima-se esse valor, mas a tabela encontrada abaixo será atualizada com valores mensais de acordo com o tempo utilizado.

| **Periodo**      | **Numero de Erros**   | **MTBF**                             |
| -----            | -----                 | -----                                |
| Pré-Lançamento*  | 8                     | 720-72/8 = **81 horas entre falhas** |
| Dezembro /2016   | -                     | -                                    |
| Janeiro  /2017   | -                     | -                                    |

Obs*: Valores estimados apenas, não representam estatísitcas reais.

**Importância**: Muito Relevante

**[RC03] Tempo Médio para Reparo (MTTR)**

O tempo médio para Reparo se assemelha ao MTBF, porém o intuito é entender quanto tempo será necessário para reparar os erros encontrados no sistema. O cálculo utiliza o total de horas do sistema sem funcionamento e o número de falhas encontradas. 

| **Periodo**      | **Numero de Erros**   | **MTBF**                             |
| -----            | -----                 | -----                                |
| Pré-Lançamento*  | 8                     | 72/8 = **9 horas reparando falhas**  |
| Dezembro /2016   | -                     | -                                    |
| Janeiro  /2017   | -                     | -                                    |

Obs*: Valores estimados apenas, não representam estatísitcas reais.

**Importância**: Relevante
	
**[RC04] Exatidão**

A precisão retornada para o usuário pela aplicação varia em diversos aspectos. Como uma aplicação com seus dados atestados pela comunidade, o retorno não é preciso se o número de usuários não forem significamente grandes e este discernimento cabe ao usuário final do produto. Valores de localização, posicionamento e GPS podem estar sujeitos à alterações por variações de posição, localização específica ou problemas no aparelho utilizado.

O Observatório de resíduos não se responsabiliza por marcações indevidas, porém empenha-se em evitá-las	

**Importância**: Relevante
	
**[RC05] Taxa máxima de erros ou defeitos**

Como estimado no MTTR, existe uma taxa de falhas e/ou erros durante a execução do software, porém, todo o processo de desenvolvimento é testado para evitar qualquer falha e exterminar erros fatais para o maior número de aparelhos compatíveis com o sistema. A taxa máxima de erros aceitável, segue os padrões do projeto e é baseada nos 10% utilizados até o momento, com uma margem de erro de 2%, possuindo assim, uma taxa máxima de 12% do tempo total de execução indisponível.

**Importância**: Muito Relevante

##5. Desempenho
###5.1 Requisitos de Desempenho    

**[RD01] Tempo de resposta de uma transação**

Não é possível estabelecer um tempo de resposta adequado para uma transação, porém, de acordo com a média para uma aplicação de médio porte arquitetônico, como é o projeto, as transações podem variar de 0,5 à 3 segundos, sempre desejando o menor tempo possível para execução

**Importância**: Muito Relevante

**[RD02] Taxa de transferência**

A taxa de transferência da aplicação varia de acordo com a loja, a distância do servidor mais próximo do Google Play ou da App Store e a internet desejada. Já o tempo de transferência das requisições até o servidor Rails não necessita ser tão imediato, visto que não existe autenticação em tempo real. A taxa esperada é de 150MB/s; visto que é utilizado um hospedador gratuito e não especializado. 

**Importância**: Relevante
	
**[RD04] Uso de Recursos**

O aplicativo, tanto no Android como no iOS, precisa de acesso constante com a internet, suportando quedas temporárias, pois a autenticação é feita a cada requisição do usuário. Recusos como armazenamento interno, câmera, localização e postagem previamente autorizada em redes sociais também estão previstos para utilização.

**Importância**: Muito Relevante

##6. Interfaces
###6.1 Interfaces do Usuário

O software, conta como modelo de visão, diferentes, porém semelhantes layouts dedicados às duas diferentes plataformas utilizadas. Para o android, serão seguidas as recomendações de design do Google e também da Apple, no iOS. A interface preza pela familiarização do usuário com a plataforma, sem mesmo não tendo utilizado a mesma alguma vez. Existem telas de carregamento, cadastro, login, mapa com marcações, menu lateral, perfil e também telas para edição de informações, resumo de projetos sociais do "Tô Colaborando", informações sobre incidentes do "Tô de Olho" e das "PEVs". Existem também listas filtráveis para encontrar algo desejado e uma ferramenta de busca.

###6.2 Observações Legais, de Copyright e Outras

Todos os direitos são livres para distribuição, reprodução e todas as imagens, logomarcas não são registradas. O código está sob licença GNU General Public License (GNU/GPL)
