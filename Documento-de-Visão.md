##**Histórico de Versões**

A política de versionamento desse documento segue o seguinte padrão:

Versões 0.X - Representam o desenvolvimento do documento fora da wiki, nesse período o documento ainda está em sua versão beta, incompleto.
Versão 1.0 - Representa a versão estável do documento e, consequentemente, sua postagem na wiki.
Versões 1.X - As versões subsequentes representam mudanças no documento após a validação do couch e/ou GPP.

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1      | 16/08/2016 | Criação do Documento                                           | Cauê            |
| 0.2     | 17/08/2016 | [Introdução](#1-introdu%C3%A7%C3%A3o) e [Requisitos do Produto](#9-requisitos-do-produto) | Luiz            |
| 0.3      | 17/08/2016 | [Posicionamento](#2-posicionamento), [Restrições](#6-restri%C3%A7%C3%B5es) e [Faixas de Qualidade](#7-faixas-de-qualidade) | Cauê            |
| 0.4      | 17/08/2016 | [Descrições das Partes Interessadas e dos Usuários](#3-descri%C3%A7%C3%B5es-das-partes-interessadas-e-dos-usu%C3%A1rios) | Pablo           |
| 0.5      | 17/08/2016 | [Visão Geral do Produto](#4-vis%C3%A3o-geral-do-produto)       | Gustavo         |
| 0.6      | 17/08/2016 | [Recursos do Produto](#5-recursos-do-produto)                  | Jeferson        |
| 1.0      | 21/08/2016 | Adaptação para a wiki do projeto e sumário interativo          | Luiz            |
| 1.1      | 22/08/2016 | [Precedência e Prioridade](#8-preced%C3%AAncia-e-prioridade)   | Luiz            |
| 1.2      | 22/08/2016 | [Requisitos de Documentação](#10-requisitos-de-documenta%C3%A7%C3%A3o) | Jeferson        |
| 1.3      | 22/08/2016 | Revisão do documento de visão                                  | Cauê, Gustavo, Jeferson, Luiz e Pablo |
| 1.4      | 24/08/2016 | Atualização do documento de visão na wiki                      | Cauê            |


##**Sumário**
[1. Introdução](#1-introdu%C3%A7%C3%A3o)          
[1.1 Propósito](#11-prop%C3%B3sito)      
[1.2 Escopo](#12-escopo)      
[1.3 Definições, Acrônimos e Abreviações](#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)      
[1.4 Referências](#14-refer%C3%AAncias)      
[1.5 Visão Geral](#15-vis%C3%A3o-geral)      

[2. Posicionamento](#2-posicionamento)          
[2.1 Oportunidade de Negócios](#21-oportunidade-de-neg%C3%B3cios)      
[2.2 Instrução do Problema](#22-instru%C3%A7%C3%A3o-do-problema)      
[2.3 Instrução de Posição do Produto](#23-instru%C3%A7%C3%A3o-de-posi%C3%A7%C3%A3o-do-produto)     

[3. Descrições das Partes Interessadas e dos Usuários](#3-descri%C3%A7%C3%B5es-das-partes-interessadas-e-dos-usu%C3%A1rios)  
[3.1 Demografia dos Mercados](#31-demografia-dos-mercados)     
[3.2 Resumo das Partes Interessadas](#32-resumo-das-partes-interessadas)     
[3.3 Resumo dos Usuários](#33-resumo-dos-usu%C3%A1rios)     
[3.4 Ambiente do Usuário](#34-ambiente-do-usu%C3%A1rio)     
[3.5 Perfis das Partes Interessadas](#35-perfis-das-partes-interessadas)     
[3.6 Perfis dos Usuários](#36-perfis-dos-usu%C3%A1rios)     
[3.7 Principais Necessidades dos Usuários ou das Partes Interessadas](#37-principais-necessidades-dos-usu%C3%A1rios-ou-das-partes-interessadas)     
[3.8 Alternativas e Concorrência](#38-alternativas-e-concorr%C3%AAncia)

[4. Visão Geral do Produto](#4-vis%C3%A3o-geral-do-produto)      
[4.1 Perspectiva do Produto](#41-perspectiva-do-produto)     
[4.2 Resumo das Capacidades](#42-resumo-dos-recursos)     
[4.3 Suposições e Dependências](#43-suposi%C3%A7%C3%B5es-e-depend%C3%AAncias)     
[4.4 Custo e Preço](#44-custos-e-pre%C3%A7os)     
[4.5 Licenciamento e Instalação](#45-licenciamento-e-instala%C3%A7%C3%A3o)     

[5. Recursos do Produto](#5-recursos-do-produto)

[6. Restrições](#6-restri%C3%A7%C3%B5es)         

[7. Faixas de Qualidade](#7-faixas-de-qualidade)

[8. Precedência e Prioridade](#8-preced%C3%AAncia-e-prioridade)

[9. Requisitos do Produto](#9-requisitos-do-produto)         
[9.1 Padrões Aplicáveis](#91-padr%C3%B5es-aplic%C3%A1veis)     
[9.2 Requisitos do Sistema](#92-requisitos-do-sistema)     
[9.3 Requisitos de Desempenho](#93-requisitos-de-desempenho)     
[9.4 Requisitos Ambientais](#94-requisitos-ambientais)     

[10. Requisitos de Documentação](#10-requisitos-de-documenta%C3%A7%C3%A3o)               
[10.1 Leia-me](#101-leia-me)    
[10.2 Ajuda On-line](#102-ajuda-on-line)     
[10.3 Guias de Instalação](#103-guias-de-instala%C3%A7%C3%A3o)     
[10.4 Rotulação e Embalagem](#104-rotula%C3%A7%C3%A3o-e-embalagem)


##1. Introdução
###1.1 Propósito
Este documento tem como objetivo concretizar as ideias necessárias para criação de uma aplicação móvel do Observatório de Resíduos baseado no projeto original desenvolvido para web ([Website Oficial](http://observatorioderesiduos.unb.br/)).     

###1.2 Escopo
Os aspectos tratados nesse artefato são aqueles importantes e necessários para que um desenvolvedor entenda da concepção do projeto até sua implantação no mercado, porém não serão tratados aspectos técnicos, como arquitetura de servidores, tecnologias utilizadas e códigos-fonte utilizados.       

###1.3 Definições, Acrônimos e Abreviações
Para o melhor entendimento desse documento, alguns conceitos de documentação de software e processos de estruturação são desejáveis; São eles:

1. Rational Unified Process (RUP): O Processo Unificado da Rational conhecido como RUP (Rational Unified Process), é um processo de engenharia de software criado para apoiar o desenvolvimento orientado a objetos, fornecendo uma forma sistemática para se obter vantagens no uso da UML. Foi criado pela Rational Software Corporation e adquirido em fevereiro de 2003 pela IBM.
2. Unified Modelling Language (UML): Linguagem de modelagem que permite representar um sistema de forma padronizada, com intuito de facilitar a compreensão pré-implementação.      

###1.4 Referências
1. **KRUCHTEN**, Philippe. The rational unified process: an introduction. Addison-Wesley Professional, 2004.
2. **GUEDES**, Gilleanes TA. UML: uma abordagem prática. Novatec Editora, 2008.     

###1.5 Visão Geral      
O Observatório de Resíduos é um projeto criado em 2009 como um projeto conjunto entre o Laboratório do Ambiente Construído, Inclusão e Sustentabilidade; da Faculdade de Arquitetura e Urbanismo; do Centro de Desenvolvimento Sustentável da UnB e da Faculdade UnB Gama (LACIS/FAU/CDS/FGA-UnB) com apoio da Secretaria de Ciência e Tecnologia para Inclusão Social do Ministério da Ciência, Tecnologia e Inovação (SECIS/MCTI) e a aplicação móvel servirá como uma ferramenta de aproximação entre o cidadão e os responsáveis pelos resíduos.

O público-alvo da aplicação móvel são todos os cidadãos, usuários de smartphones, que se interessam pela preservação do meio-ambiente; que se sintam incomodados pelo acúmulo de resíduos; que são responsáveis pelo destino final dos resíduos ou ainda são pontos de coleta voluntários, que contribuem para a população de uma área.

A criação do Observatório de Resíduos, tanto em sua versão web quanto mobile, surge para suprir uma demanda de rastreamento e coleta de resíduos, que atualmente não possui um concorrente ou precedentes com a mesma ideologia implementados no Distrito Federal.

O documento está organizado de acordo com a metodologia RUP, o Rational Unified Process, definindo o problema a ser resolvido, os requisitos do software, o momento do mercado no qual o projeto se encaixa, a utilização da aplicação desejada e os usuários, levantamentos sobre metodologia de desenvolvimento do software e os processos utilizados, um esboço do cronograma de desenvolvimento e sua documentação.      

##2. Posicionamento          
###2.1 Oportunidade de Negócios      
O observatório de resíduos é um projeto que procura contribuir para uma gestão responsável dos resíduos sólidos e a aplicação mobile ajudará o projeto a alcançar o objetivo. Nosso produto terá funções em que a população, fabricantes e distribuidores poderão contribuir com a gestão mais responsável dos resíduos sólidos.

A aplicação móvel, desenvolvida nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólio e Projetos, vem não para lucrar em um mercado que necessita desse tipo de aplicação com cunho de responsabilidade social, mas sim para devolver para a sociedade o investimento realizado nos alunos da Universidade de Brasília, no curso de Engenharia de Software.      

###2.2 Instrução do Problema
O problema de descarte de resíduos sólidos de forma erronia pela população, fabricantes e distribuidores afeta todas as pessoas. O impacto do problema causa doenças, poluição do solo, poluição do ar, poluição da água, entupimento das redes de drenagem, enchentes, degradação ambiental, depreciação imobiliária e a transmissão de doenças.      

###2.3 Instrução de Posição do Produto     
O Observatório de Resíduos é completamente engajado em diminuir os impactos ambientais causados pela má administração de resíduos sólidos, se preocupando em educar, de forma simples e interativa o cidadão; o responsável pelo descarte e toda a população envolvida em todo ciclo de vida dos resíduos.           

##3. Descrições das Partes Interessadas e dos Usuários  
###3.1 Demografia dos Mercados
Atualmente não há dados concretos sobre a demografia do mercado de aplicativos móveis, de resíduos sólidos e de aplicativos com engajamento ecológico. Os dados serão atualizados posteriormente.             
     
###3.2 Resumo das Partes Interessadas
Os envolvidos fundamentais são as cooperativas e dirigentes de associação de catadores de materiais recicláveis. Normalmente buscam por tecnologias sociais para valorizar os resíduos de sua organização, além de direcionamentos para melhorias em segurança, maquinário e maior eficiência de produção.      

###3.3 Resumo dos Usuários     
Os maiores usuários do projeto são os cidadãos, pessoas que geram resíduos em suas atividades e em suas moradias. Mais especificamente o cidadão que busca identificar os tipos de resíduos gerados; quais resíduos separar para reciclagem; o que fazer com os resíduos especiais e onde há pontos de entrega voluntária de resíduos recicláveis.

Além de serem cidadãos os estudantes também estão interessados no projeto. A participação em um projeto de extensão ou de pesquisa é de extrema importância durante a graduação e este tema de reciclagem agrega muito conhecimento sobre a gestão de resíduos na prática. Normalmente os alunos buscam alternativas ou dicas para financiamento de seus projetos ou como elaborá-los.            

###3.4 Ambiente do Usuário  
O ambiente utilizado será o sistema operacional do smartphone do usuário, sendo os suportados o Android e o iOS.

Para desenvolvedores, também é requerido os framework Ionic e Ruby on Rails; uma chave para a API do Google Maps; um sistema operacional compatível para testes e um editor de texto para HTML5.       
   
###3.5 Perfis das Partes Interessadas
**Gestores**     
<table style="width:100%">
  <tr>
     <th>Representantes</th>
     <td>Vitor Nere Araújo Ribeiro, Flávio da Costa Paixão, Leonardo Sagmeister de Melo, Lucas Amoêdo, Antonio Carvalho de Oliveira Junior</td>
  </tr> 
  <tr>
     <th>Descrição</th>
     <td>Gerentes de projeto</td>
  </tr>
  <tr>
     <th>Tipo</th>
     <td>Alunos da Disciplina de Gestão de Portfólios e Projetos</td>
  </tr>
  <tr>
     <th>Responsabilidades</th>
     <td>Gerenciar o projeto e os desenvolvedores;    
         Medir a qualidade do software;    
         Monitorar o desenvolvimento do projeto;    
         Garantir que o cronograma e a metodologia estejam sendo cumpridos.</td>
  </tr>
  <tr>
     <th>Envolvimento</th>
     <td>Alto</td>
  </tr>
</table>        

**Desenvolvedores**
<table style="width:100%">
  <tr>
     <th>Representantes</th>
     <td>Cauê Mateus Oliveira, Luiz Guilherme Santos da Silva, Gustavo Vieira Braz Gonçalves, Jeferson Alves Ferreira, Pablo Diego Silva da Silva</td>
  </tr> 
  <tr>
     <th>Descrição</th>
     <td>Desenvolvedores</td>
  </tr>
  <tr>
     <th>Tipo</th>
     <td>Alunos da Disciplina de Métodos de Desenvolvimento de Software</td>
  </tr>
  <tr>
     <th>Responsabilidades</th>
     <td>Definir o escopo do projeto;     
         Realizar o levantamento de requisitos;     
         Elaborar a arquitetura do projeto;     
         Desenvolver o projeto;     
         Realizar todos os testes;      
         Entregar os devidos artefatos relacionados com cada uma das atividades acima.</td>
  </tr>
  <tr>
     <th>Envolvimento</th>
     <td>Alto</td>
  </tr>
</table>           
     
###3.6 Perfis dos Usuários
| Representantes | Descrição | Tipo | Responsabilidades | Envolvimento |
| -------------- | --------- | ---- | ----------------- | ------------ |
| Cidadão.        | Todo e qualquer cidadão preocupado com a geração e destino de resíduos. | Usuário com acesso à internet, sem conhecimentos adicionais. | O usuário será responsável pelas suas marcações geográficas na plataforma, podendo sofrer punições caso desrespeite os termos. | Médio. |          

###3.7 Principais Necessidades dos Usuários ou das Partes Interessadas
| Necessidade | Solução Atual | Soluções Propostas |
| ----------- | ------------- | ------------------ |
| Encontrar Pontos de Entrega Voluntária de resíduos. | Buscas no google. | Marcações geográficas dos PEV’s próximos através do celular para ampliar o acesso aos mesmos. |
| Falta de formas de denunciar problemas ambientais e de resíduos. | Reclame aqui e canais de televisão. | Marcações geográficas dos acidentes ambientais através do celular, acelerando o processo de reclamação. |
| Falta de espaço para divulgação de projetos ambientais. | Publicações na internet e Universidades. | Uma plataforma exclusiva para este tipo de projetos e divulgações. |                

###3.8 Alternativas e Concorrência     
Não é de conhecimento nenhum aplicativo semelhante em funcionamento.        

##4. Visão Geral do Produto      
###4.1 Perspectiva do Produto
O Observatório de resíduos servirá como uma ferramenta auxiliadora na gestão responsável de resíduos sólidos. O objetivo principal do projeto é contribuir com a decisão responsável relacionado ao descarte de um material ou produto no meio ambiente.      

###4.2 Resumo das Capacidades
Apesar do aplicativo ser de nicho bem específico, ele pretende alcançar um público geral que seja engajado e preocupado com as questões ambientais.  

O sistema contém três funcionalidades:

- “Tô de olho!”
- “Tô contribuindo!”
- “PEVs”   
 
###4.3 Suposições e Dependências  
O sistema necessita de um aparelho celular com GPS e que atenda os requisitos mínimos, citados no item 9.2. Em relação às suposições, o escopo das funcionalidades pode aumentar, caso o cliente deseje reavaliar os requisitos do sistema. Caso as solicitações do cliente sejam realmente necessárias, poderemos ver a possibilidade de adaptar ou criar uma nova versão.     
   
###4.4 Custo e Preço     

###4.5 Licenciamento e Instalação     
Instalação via Play Store, para dispositivos android, e App Store para dispositivos IOS.     

##5. Recursos do Produto         
O Observatório de resíduos servirá como uma ferramenta auxiliadora na gestão responsável de resíduos sólidos. O objetivo principal do projeto é contribuir com a decisão responsável relacionado ao descarte de um material ou produto no meio ambiente.

Sistema com três funcionalidades:

* O “Tô de olho!” onde o usuário pode identificar problemas de resíduos dispostos irregularmente em um mapa, alertando outros cidadãos.
* O “Tô contribuindo!” onde é possível compartilhar projetos e experiências de sucesso na coleta, segregação, reutilização e reciclagem.
* Os “PEVs” onde o usuário pode contribuir avisando os Pontos de Entrega Voluntária em sua cidade em que é possível entregar resíduos recicláveis.

As três funcionalidades tem a mesma base, tanto de dados quanto de modelo de desenvolvimento.      

##6. Restrições         
Com relação ao design a restrição ficará por conta do design ser no mesmo moldo do observatório de resíduos versão web. Na parte operacional devido ao tempo para realização da aplicação, provavelmente alguma das três funcionalidades principais da aplicação não serão feitas, porém após o término do projeto a funcionalidade que faltar ser implementada será feita pela equipe ou por outra equipe.        

##7. Faixas de Qualidade
O sistema possuirá uma interface limpa e intuitiva que facilite e aprimore a experiência do usuário. Em relação ao desempenho, tolerância e falhas o aplicativo buscará atender todas as funcionalidades mesmo com uma quantidade alta de usuários cadastrados sem quedas ou falhas comprometedoras.       

##8. Precedência e Prioridade
Casos de Uso:
* Reportar incidentes
A função “Tô de Olho” possibilita ao cidadão denunciar irregularidades na disposição de resíduos e verificar o estado de sua denuncia através das funções “Reportar Incidente” e “Ver incidentes no mapa”. Ao reportar um incidente o usuário marca a localização de uma irregularidade ou problema relacionado à disposição de resíduos no mapa, possibilitando às autoridades e responsáveis ter controle sobre estas e tomar uma decisão para resolvê-las.

* Monitorar incidentes
É possível monitorar incidentes através da função “ver incidentes no mapa”,  que apresenta um mapa da região com todos incidentes marcados por todos os contribuintes que usam o aplicativo e a situação do problema marcado.

* Colaborar com a rede de gestão de resíduos
A função “tô contribuindo” possibilita a troca de conhecimentos e experiências entre os usuários. Estes poderão propor sugestões, projetos e boas ideias para o tratamento, reciclagem, reutilização e gestão de resíduos.

* Informar pontos de entrega voluntária
Através da função “PEVs” o cidadão poderá marcar pontos de coleta e reciclagem no mapa.      
 
##9. Requisitos do Produto
###9.1 Padrões Aplicáveis  
A criação da aplicação móvel e de todo o sistema que a cerca, principalmente na arquitetura, no uso do usuário e no processo de desenvolvimento, deve seguir padrões internacionais que regulamenta a produção, autoriza o uso e certifica, mesmo que informalmente, o processo de desenvolvimento. 

No âmbito legislativo, a aplicação, tanto em sua versão mobile quanto na versão web está alinhada com a implementação da lei 12.305/2010, que implementa a política nacional de resíduos sólidos em território nacional e permite de forma simplificada que o transporte de resíduos não tóxicos seja feito em carros de passeio, permitindo o deslocamento do usuário da aplicação com o resíduo até sua disposição intermediária ou final.

O layout da aplicação móvel utilizado segue os padrões estabelecidos pelo Google de boas práticas de desenvolvimento em Android e o recomendado pela Apple para publicação na App Store. Ambos padrões são implementados de acordo com o material descrito na documentação do framework Ionic em sua versão 2.0.     
   
###9.2 Requisitos do Sistema
A aplicação móvel tem como base estrutural, de marca e design o website criado para o projeto e tem como objetivo ser uma aplicação de fácil acesso, gratuito, open-source e de simples utilização.

Os requisitos recomendados para Android são:
* Android 2.2 ou superior;
* Memória RAM de 512mb;
* 50mb de espaço interno;
* Serviço de localização e GPS.

E para iOS são os seguintes:
* iPhone 4s ou superior;
* iOS 7 ou superior;
* 50mb de espaço interno.

Esses requisitos estão sujeitos à alteração.     
     
###9.3 Requisitos de Desempenho  
A aplicação preza pelo desempenho e boa experência do usuário com o sistema, evitando ao máximo a sobrecarga da banda de internet no telefone do visitante ou do usuário cadastrado, funcionando com requisições client-side e respostas processadas no servidor, o server-side. Entretanto, os cálculos essenciais, como geolocalização ou acesso a câmera serão direcionados para maximizar a energia do aparelho e abranger a maior gama de categorias de celulares.      
  
###9.4 Requisitos Ambientais     
O software a ser utilizado pelo usuário, para boa interação com a comunidade e suporte técnico, deve ser baixado na loja de aplicativos nativa do sistema, no caso do Android, o Google Play e no iOS, na App Store. Aplicativos não-oficiais e adquiridos por métodos diferentes dos citados são não-aconselhados para uso.

Se ao utilizar a aplicação forem notificadas irregularidades, como erros ou bugs, entre em contato conosco pelos métodos citados no tópico 10.2 Ajuda On-line.

Eventualmente, ao localizar um ponto de entrega voluntária ou qualquer outra funcionalidade da aplicação, não transporte materiais tóxicos ou de transporte não autorizado; como lixo hospitalar, material radioativo e aparelhos desconhecidos sem uma autorização formal da entidade responsável em sua região.     

##10. Requisitos de Documentação               
###10.1 Leia-me  
O Observatório de resíduos propõe a participação ativa do cidadão no ciclo de vida dos resíduos.
Função do aplicativo: Este é um aplicativo para mapear incidentes com resíduos e pontos de entrega voluntária, além  de ser um espaço para encontrar conteúdos interessantes sobre o tema.

Características: Uma forma simples de enfrentar os problemas ambientais, sociais e econômicos decorrentes do manejo inadequado dos resíduos.
Descrição: Um aplicativo leve e simples de categoria social, com classificação livre para todas as faixas etárias.
Funcionalidades: Com o aplicativo do Observatório de resíduos você poderá informar e monitorar incidentes com resíduos no mapa para que autoridades e responsáveis tenham ciência e possam tomar uma decisão eficaz para resolvê-lo. Encontrar pontos de entrega voluntária onde você possa descartar corretamente o seu lixo, e  ter acesso a arquivos interessantes sobre resíduos.

Saiba mais sobre em:       
[https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki)       
Desenvolvedores e contatos em:       
[https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Contato](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Contato)      

###10.2 Ajuda On-line    
Caso o usuário necessite de ajuda online ele poderá entrar em contato pelo twitter: twitter.com/observatoriores ou então pelo email: observatorioderesiduos@gmail.com. Administradores do perfil no twitter e do email estarão disponíveis para ajudar os usuários com qualquer dúvida que tiverem com a utilização do aplicativo ou até mesmo com a detecção de um possível bug.      
 
###10.3 Guias de Instalação  
**10.3.1 Guia de Instalação - Android**       
  O aplicativo está disponível na Google Play e pode ser baixado seguindo os passos
a seguir:
1) Acesse a loja de aplicativos do Google no endereço https://play.google.com/store
2) Pesquise por "Observatório de Resíduos"
3) Selecione o aplicativo
4) Clique no botão "INSTALAR"
5) Observe as permissões especiais exigidas pelo aplicativo e, se estiver de acordo, clique no botão "ACEITAR".

Após seguir esses passos será feito o download da aplicação e ao fim do download o aplicativo será instalado no dispositivo e estará pronto para uso.

O Observatório de Resíduos precisa de acesso a:
Identidade: Usa um ou mais dos seguintes itens: contas no dispositivo, dados de perfil
Fotos/mídia/arquivos: Usa um ou mais dos seguintes itens: armazenamento externo e arquivos do dispositivo, como imagens, vídeos ou áudio
Agenda: Usar as informações da agenda
Localização: Usa o local do dispositivo
Câmera: Usar as câmeras do dispositivo

**10.3.2 Guia de Instalação - iOS**       
Será adicionado posteriormente.     
 
###10.4 Rotulação e Embalagem     
As rotulações e embalagens do aplicativo serão ainda desenvolvidas em etapas futuras e disponibilizados no início da fase de implementação, sendo que tudo que for utilizado será open-source.