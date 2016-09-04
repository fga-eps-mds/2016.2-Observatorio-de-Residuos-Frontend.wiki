##**Sumário**
[TC01 - Visualizar Tô de Olho] (#tc01---visualizar-t%C3%B4-de-olho)

[TC02 - Visualizar Tô Contribuindo] (#tc02---visualizar-t%C3%B4-contribuindo)

[TC03 - Visualizar PEVs] (#tc03---visualizar-pevs)

[TC04 - Criar cadastro] (#tc04---criar-cadastro)

[TC05 - Fazer login] (#tc05---fazer-login)

[TC06 - Informar Incidente] (#tc06---informar-incidente)

[TC07 - Editar Incidente] (#tc07---editar-incidente)

[TC08 - Apagar incidente] (#tc08---apagar-incidente)

[TC09 - Monitorar incidentes] (#tc09---monitorar-incidentes)

[TC10 - Eu vi / não vi incidente] (#tc10---eu-vi--n%C3%A3o-vi-incidente)

[TC11 - Informar PEV] (#tc11---informar-pev)

[TC12 - Editar PEV] (#tc12---editar-pev)

[TC13 - Apagar PEV] (#tc13---apagar-pev)

[TC14 - Eu vi / não vi PEV] (#tc14---eu-vi--n%C3%A3o-vi-pev)

[TC15 - Denunciar irregularidade] (#tc15---denunciar-irregularidade)

[TC16 - Verificar cadastro de usuários] (#tc16---verificar-cadastro-de-usu%C3%A1rios)

[TC17 - Excluir Cadastros] (#tc17---excluir-cadastros)


##**Histórico de Versões**

A política de versionamento desse documento segue o seguinte padrão:

* Versões 0.X - Representam o desenvolvimento do documento fora da wiki, nesse período o documento ainda está em sua versão beta, incompleto.
* Versão 1.0 - Representa a versão estável do documento e, consequentemente, sua postagem na wiki.
* Versões 1.X - As versões subsequentes representam mudanças no documento após a validação do coach e/ou GPP.

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 30/08/2016 | Criação do documento                                           | Cauê            |
| 0.2        | 01/08/2016 | Início do preenchimento dos casos de teste                     | Cauê            |
| 0.3        | 02/09/2016 | Finalização do preenchimento dos casos de teste                | Cauê            |
| 1.0        | 04/09/2016 | Adaptação para a wiki do projeto, sumário interativo e versão estável | Cauê     |


## TC01 - Visualizar Tô de Olho
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Este caso de teste tem como objetivo testar se a função de visualizar o “Tô de olho” está mostrando aos usuários os incidentes de resíduos sólidos nas proximidades no mapa.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Ter ao menos um incidente cadastrado.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Seleção do “Tô de olho” no menu principal.</td>  
  </tr>
  <tr>
    <td>2. Caso esteja com acesso à internet, gps ligado e tenha ao menos um incidente cadastrado, é mostrado os incidentes no mapa.</td>
  </tr>
  <tr>    
    <td>3. Caso não esteja com acesso à internet ou gps desligado ou não tenha nenhum incidente cadastrado, não é mostrado os incidentes no mapa.</td>
  </tr>
</table>

## TC02 - Visualizar Tô Contribuindo
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Este caso de teste tem como objetivo testar se a função de visualizar o “Tô contribuindo” está mostrando aos usuários artigos já publicados por outros usuários.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Ter ao menos um artigo cadastrado.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Seleção do “Tô contribuindo” no menu principal.</td>  
  </tr>
  <tr>
    <td>2. Caso esteja com acesso à internet e tenha ao menos um artigo cadastrado, é mostrado os artigos.</td>
  </tr>
  <tr>    
    <td>3. Caso não esteja com acesso à internet ou não tenha nenhum artigo cadastrado, não é mostrado os artigos.</td>
  </tr>
</table>

## TC03 - Visualizar PEVs
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar se a função de visualizar o “PEV” está mostrando aos usuários os pontos de entrega voluntária disponíveis nas proximidades.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Ter ao menos uma PEV cadastrada.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Seleção do “PEV” no menu principal.</td>  
  </tr>
  <tr>
    <td>2. Caso esteja com acesso à internet e tenha ao menos um PEV cadastrado, é mostrado os pontos de entrega voluntária disponíveis.</td>
  </tr>
  <tr>    
    <td>3. Caso não esteja com acesso à internet ou não tenha nenhum PEV cadastrado, não é mostrado os pontos de entrega voluntária disponíveis.</td>
  </tr>
</table>

## TC04 - Criar cadastro
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a efetivação de um cadastro com e-mail e senha.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* E-mail válido;</td>
  </tr>
  <tr>  
    <td>* Senha com 6 caracteres.</td>
  </tr>
  <tr>
    <th rowspan="4">Procedimento</th>
    <td>1. Selecionar a opção no menu principal de criar cadastro.</td>  
  </tr>
  <tr>
    <td>2. Inserção de e-mail uma vez e senha duas vezes para confirmação.</td>
  </tr>
  <tr>    
    <td>3. Caso a conta seja ativada por o e-mail o cadastro será confirmado.</td>
  </tr>
  <tr>    
    <td>4. Caso a conta não seja ativada por o e-mail o cadastro não será confirmado.</td>
  </tr>
</table>

## TC05 - Fazer login
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Nesse caso de teste será testado se ao fazer login do usuário cadastrado ele conseguirá acessar sua conta.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Cadastro confirmado;</td>
  </tr>
  <tr>  
    <td>* E-mail e senha corretos.</td>
  </tr>
  <tr>
    <th rowspan="4">Procedimento</th>
    <td>1. Selecionar a opção de fazer login no menu principal.</td>  
  </tr>
  <tr>
    <td>2. Inserção de e-mail e senha nos campos de e-mail e senha respectivamente.</td>
  </tr>
  <tr>    
    <td>3. Caso o login tenha sucesso o usuário será redirecionado ao menu principal logado na conta.</td>
  </tr>
  <tr>    
    <td>4. Caso o login não tenha sucesso uma mensagem de erro aparecerá.</td>
  </tr>
</table>

## TC06 - Informar Incidente
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a adição de um incidente de resíduo solido no mapa, através da funcionalidade “Tô de Olho”.</td>
  </tr>
  <tr>
    <th rowspan="4">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta;</td>
  </tr>
  <tr>  
    <td>* Acesso a galeria de fotos.</td>
  </tr>
  <tr>
    <th rowspan="5">Procedimento</th>
    <td>1. Selecionar a funcionalidade “Tô de olho”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para informar um incidente.</td>
  </tr>
  <tr>    
    <td>3. Preenchimento das informações referente ao incidente podendo adicionar uma foto e o local do incidente.</td>
  </tr>
  <tr>    
    <td>4. Caso todas as informações obrigatórias tenham sido preenchidas a ocorrência é feita.</td>
  </tr>
  <tr>    
    <td>5. Caso esteja faltando algum campo obrigatório a ser preenchido aparecerá uma mensagem de erro.</td>
  </tr>
</table>

## TC07 - Editar Incidente
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a edição dos incidentes registrados no “Tô do olho”.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="6">Procedimento</th>
    <td>1. Seleção do “Tô de olho” no menu principal.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para editar um incidente.</td>
  </tr>
  <tr>    
    <td>3. Edição das informações desejadas  e confirmação delas.</td>
  </tr>
  <tr>
    <td>4. Caso a edição tenha deixado todas as informações obrigatórias preenchidas ela é confirmada.</td>
  </tr>
  <tr>    
    <td>5. Caso a edição não tenha deixado todas as informações obrigatórias preenchidas ela não é confirmada.</td>
  </tr>
  <tr>    
    <td>6. Caso seja feito uma edição no local do incidente o gps deverá estar ligado para ser vista e colocada no mapa.                                           </td>
  </tr>
</table>

## TC08 - Apagar incidente
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a remoção de incidentes registrados no “Tô de olho”.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Selecionar a funcionalidade “Tô de olho”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para apagar um incidente.</td>
  </tr>
  <tr>    
    <td>3. Remoção do incidente.</td>
  </tr>
</table>

## TC09 - Monitorar incidentes
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar o monitoramento dos incidentes marcados no mapa.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="4">Procedimento</th>
    <td>1. Selecionar a funcionalidade “Tô de olho”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para monitorar um incidente.</td>
  </tr>
  <tr>    
    <td>3. Caso esteja com acesso à internet, gps ligado e tenha ao menos um incidente cadastrado, é mostrado os incidentes no mapa para monitoramento e também tendo acesso as informações do registro de incidentes.</td>
  </tr>
  <tr>    
    <td>4. Caso não esteja com acesso à internet, gps desligado ou não tenha nenhum incidente cadastrado, não é mostrado os incidentes no mapa para monitoramento.</td>
  </tr>
</table>

## TC10 - Eu vi / não vi incidente
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a funcionalidade do “Eu vi/Não vi incidente” dentro do “Tô de olho”.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="4">Procedimento</th>
    <td>1. Selecionar a funcionalidade “Tô de olho”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para monitorar um incidente</td>
  </tr>
  <tr>    
    <td>3. Marcar nos incidentes do trajeto que o usuário fez, caso tenha algum, se ele viu ou não viu o incidente.</td>
  </tr>
  <tr>
    <td>4. Caso esteja com gps desligado ou sem internet a funcionalidade “Eu vi/Não vi incidente” não funcionará.</td>
  </tr>
</table>

## TC11 - Informar PEV
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a adição de um ponto de entrega voluntária(PEV) no mapa.</td>
  </tr>
  <tr>
    <th rowspan="4">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta;</td>
  </tr>
  <tr>
    <td>* Acesso a galeria de fotos.</td>
  </tr>
  <tr>
    <th rowspan="4">Procedimento</th>
    <td>1. Selecionar a funcionalidade “PEVs”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para adicionar um PEV.</td>
  </tr>
  <tr>    
    <td>3. Preenchimento de informações sobre o ponto de entrega voluntária.</td>
  </tr>
  <tr>    
    <td>4. Caso esteja sem internet, com gps desligado ou não preencher todas as informações obrigatórias aparecerá uma mensagem de erro.</td>
  </tr>
</table>

## TC12 - Editar PEV
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a modificação dos PEVs.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="6">Procedimento</th>
    <td>1. Selecionar a funcionalidade “PEVs”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para editar um PEV.</td>
  </tr>
  <tr>    
    <td>3. Edição das informações desejadas  e confirmação delas.</td>
  </tr>
  <tr>
    <td>4. Caso a edição tenha deixado todas as informações obrigatórias preenchidas ela é confirmada.</td>
  </tr>
  <tr>    
    <td>5. Caso a edição não tenha deixado todas as informações obrigatórias preenchidas ela não é confirmada.</td>
  </tr>
  <tr>    
    <td>6. Caso seja feito uma edição no local do ponto de entrega voluntária o gps deverá estar ligado para ser vista e colocada no mapa.</td>
  </tr>
</table>

## TC13 - Apagar PEV
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a remoção de um PEV.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Selecionar a funcionalidade “PEVs”.</td>  
  </tr>
  <tr>
    <td>2. Selecionar a opção para apagar um PEV.</td>
  </tr>
  <tr>    
    <td>3. Remoção do PEV.</td>
  </tr>
</table>

## TC14 - Eu vi / não vi PEV
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a funcionalidade do “Eu vi/Não vi PEV” dentro do “PEVs”.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Selecionar a funcionalidade “PEVs”.</td>  
  </tr>
  <tr>
    <td>2. Marcar nos Pevs do trajeto que o usuário fez, caso tenha algum, se ele viu ou não viu o ponto de entrega voluntária.</td>
  </tr>
  <tr>    
    <td>3. Caso esteja com gps desligado ou sem internet a funcionalidade “Eu vi/Não vi PEV” não funcionará.</td>
  </tr>
</table>

## TC15 - Denunciar irregularidade
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>
Esse caso de teste tem como objetivo testar a denúncia de irregularidades decorrentes do mau uso das funcionalidades feito por outros.</td>
  </tr>
  <tr>
    <th rowspan="3">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* GPS ligado;</td>
  </tr>
  <tr>  
    <td>* Usuário logado em sua conta.</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Selecionar a funcionalidade “Tô de olho” ou “PEVs”.</td>  
  </tr>
  <tr>
    <td>2. Denunciar pontos de entrega voluntária ou incidentes que tenham sido postos, mas nunca existiram ou deixaram de existir.</td>
  </tr>
  <tr>    
    <td>3. Caso esteja sem internet ou com gps desligado a denúncia não poderá ser feita.</td>
  </tr>
</table>

## TC16 - Verificar cadastro de usuários
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem como objetivo testar a verificação de cadastro de usuário.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Administrador;</td>
  </tr>
  <tr>
    <th rowspan="3">Procedimento</th>
    <td>1. Selecionar a funcionalidade de administrador para acompanhar denúncias.</td>  
  </tr>
  <tr>
    <td>2. Verificar quantidade de denúncias de incidentes por usuário.</td>
  </tr>
  <tr>    
    <td>3. Tomar medidas contra usuários com muitas denúncias.</td>
  </tr>
</table>

## TC17 - Excluir Cadastros
<table>
  <tr>
    <th></th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>Resumo</th>
    <td>Esse caso de teste tem o objetivo testar a exclusão de cadastro.</td>
  </tr>
  <tr>
    <th rowspan="2">Requisitos</th>
    <td>* Acesso à internet;</td>
  </tr>     
  <tr>
    <td>* Administrador</td>
  </tr>
  <tr>
    <th rowspan="2">Procedimento</th>
    <td>1. Selecionar a funcionalidade de administrador para exclusão de cadastros.</td>  
  </tr>
  <tr>
    <td>2. Excluir cadastro escolhido.</td>
  </tr>
</table>