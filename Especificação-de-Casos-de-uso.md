##**Sumário**
[UC01 - Visualizar Tô de Olho] (#uc01---visualizar-t%C3%B4-de-olho)

[UC02 - Visualizar Tô Contribuindo] (#uc02---visualizar-t%C3%B4-contribuindo)

[UC03 - Visualizar PEVs] (#uc03---visualizar-pevs)

[UC04 - Criar cadastro] (#uc04---criar-cadastro)

[UC05 - Fazer login] (#uc05---fazer-login)

[UC06 - Informar Incidente] (#uc06---informar-incidente)

[UC07 - Editar Incidente] (#uc07---editar-incidente)

[UC08 - Apagar incidente] (#uc08---apagar-incidente)

[UC09 - Monitorar incidentes] (#uc09---monitorar-incidentes)

[UC10 - Eu vi / não vi incidente] (#uc10---eu-vi--n%C3%A3o-vi-incidente)

[UC11 - Informar PEV] (#uc11---informar-pev)

[UC12 - Editar PEV] (#uc12---editar-pev)

[UC13 - Apagar PEV] (#uc13---apagar-pev)

[UC14 - Eu vi / não vi PEV] (#uc14---eu-vi--n%C3%A3o-vi-pev)

[UC15 - Denunciar irregularidade] (#uc15---denunciar-irregularidade)

[UC16 - Verificar cadastro de usuários] (#uc16---verificar-cadastro-de-usu%C3%A1rios)

[UC17 - Excluir Cadastros] (#uc17---excluir-cadastros)

##**Histórico de Versões**

[Política de Versionamento](https://github.com/fga-gpp-mds/2016.2-Observatorio-de-Residuos/wiki/Plano-de-Gerenciamento-do-Projeto#pol%C3%ADtica-de-versionamento)

| **Versão** | **Data**   | **Descrição da Mudança**                                       | **Responsável** |
| -----      | -----      | -----                                                          | -----           |
| 0.1        | 30/08/2016 | Criação do documento                                           | Jeferson        |
| 0.2        | 31/08/2016 | Casos de uso do [UC01](#uc01---visualizar-t%C3%B4-de-olho) ao [UC10](#uc10---eu-vi--n%C3%A3o-vi-incidente) | Gustavo         |
| 0.3        | 01/09/2016 | Casos de uso do [UC11](#uc11---informar-pev) ao [UC17](#uc17---excluir-cadastros)                                   | Jeferson        |
| 1.0        | 03/09/2016 | Adaptação para a wiki do projeto, sumário interativo e versão estável | Cauê            |
| 1.1        | 20/09/2016 | Pós condição adicionado                                        | Cauê            |


# UC01 - Visualizar Tô de Olho
## 1. Breve Descrição    
Este caso de uso tem como objetivo mostrar aos usuários os incidentes de resíduos sólidos nas proximidades.    
## 2. Atores    
Usuário visitante e usuário cadastrado.    
## 3. Condições 
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;    
* O usuário deve clicar na opção “Tô de olho” no menu principal. 

### 3.2 Pós-condições
* Mostrar incidentes de resíduos sólidos próximos no mapa.
   
## 4. Fluxo de eventos        
### 4.1 Fluxo principal        
* P1. O usuário seleciona o ícone no menu principal;     
* P2. Se tiver acesso à internet, o sistema abre o mapa da localização atual do usuário;    
* P3. O usuário visualiza os incidentes presentes na sua região.
       
### 4.2 Fluxo alternativo       
* P1. O usuário seleciona o ícone no menu principal;   
* P2. Se não houver acesso à rede, o sistema mostra uma mensagem ao usuário de que é necessário conectar;    
* P3. O usuário é redirecionado para o menu principal.   

# UC02 - Visualizar Tô Contribuindo    
## 1. Breve Descrição      
Este caso de uso tem como objetivo mostrar aos usuários os artigos já publicados por outros usuários.    
## 2. Atores   
Usuário cadastrado e usuário visitante.    
## 3. Condições     
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;   
* O usuário deve clicar na opção “Tô Contribuindo” no menu principal.

### 3.2 Pós-condições
* Mostrar artigos publicados.
  
## 4. Fluxo de eventos    
   
### 4.1 Fluxo principal       
* P1. O usuário seleciona o ícone no menu principal;    
* P2. Se tiver acesso à internet, o sistema abre a lista dos artigos publicados;    
* P3. O usuário visualiza os artigos. 
      
### 4.2 Fluxo alternativo       
* P1. O usuário seleciona o ícone no menu principal;    
* P2. Se não houver acesso à rede, o sistema mostra uma mensagem ao usuário de que é necessário conectar;   
* P3. O usuário é redirecionado para o menu principal.    

# UC03 - Visualizar PEVs     
## 1. Breve Descrição     
Esse caso de uso tem como objetivo mostrar ao usuário os pontos de entrega voluntária disponíveis na região.    
## 2. Atores    
Usuário cadastrado e usuário visitante.     
## 3. Condições    
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;    
* O usuário deve clicar na opção “PEVs” no menu principal. 

### 3.2 Pós-condições
* Mostrar pontos de entrega voluntária na região no mapa.
   
## 4. Fluxo de eventos      
  
### 4.1 Fluxo principal        
* P1. O usuário seleciona o ícone no menu principal;    
* P2. Se tiver acesso à internet, o sistema abre o mapa da localização atual do usuário;    
* P3. O usuário visualiza os PEVs presentes na sua região. 
      
### 4.2 Fluxo alternativo       
* P1. O usuário seleciona o ícone no menu principal;      
* P2. Se não houver acesso à rede, o sistema mostra uma mensagem ao usuário de que é necessário conectar;     
* P3. O usuário é redirecionado para o menu principal.    

# UC04 - Criar cadastro    
## 1. Breve Descrição    
Esse caso de uso tem como objetivo transformar o usuário visitante em usuário cadastrado, através da efetivação de um cadastro com e-mail e senha.    
## 2. Atores    
Usuário visitante.     
## 3. Condições     
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;    
* O usuário deve clicar no ícone “Cadastrar”;    
* O usuário precisa de um e-mail válido;    
* O usuário precisa de uma senha com no mínimo 6 caracteres.

### 3.2 Pós-condições
* Cadastro efetuado.
     
## 4. Fluxo de eventos       

### 4.1 Fluxo principal        
* P1. O usuário seleciona a opção cadastrar no menu superior;    
* P2. O sistema redireciona para a tela de login;    
* P3. O usuário insere um e-mail;    
* P4. O usuário insere uma senha duas vezes, para confirmação;     
* P5. Em seguida o usuário confirma o cadastro;     
* P6. O sistema retorna se o cadastro foi aceito ou não;     
* P7. Se sim, retorna à tela principal.    
    
### 4.2 Fluxo alternativo        
* P1. O usuário seleciona a opção cadastrar no menu superior;    
* P2. O sistema redireciona para a tela de login;    
* P3. O usuário insere um e-mail;     
* P4. O usuário insere uma senha duas vezes, para confirmação;    
* P5. Em seguida o usuário confirma o cadastro;    
* P6. O sistema retorna se o cadastro foi aceito ou não;    
* P7. Se não, o sistema mostra o que não foi aceito ao usuário.    

# UC05 - Fazer login    
## 1. Breve Descrição    
Nesse caso de uso o usuário que já possuir um cadastro poderá acessar as funcionalidades exclusivas de usuários cadastrados.    
## 2. Atores    
Usuários cadastrados.    
## 3. Condições      
### 3.1 Pré-condições e Condições    
* O aplicativo precisa ter acesso à internet;    
* O usuário precisa clicar na opção “Fazer Login” no menu superior;    
* O usuário tem que possuir um cadastro.

### 3.2 Pós-condições
* Acesso as funcionalidades do aplicativo.

## 4. Fluxo de eventos        

### 4.1 Fluxo principal        
* P1. O usuário clica na opção “Fazer login”;    
* P2. O sistema redireciona para a tela de login;     
* P3. O usuário insere os dados da sua conta, e-mail e senha;    
* P4. O sistema mostra se o login foi efetuado com sucesso ou não;    
* P5. Se sim, o sistema redireciona para a tela principal;        

### 4.2 Fluxo alternativo       
* P1. O usuário clica na opção “Fazer login”;    
* P2. O sistema redireciona para a tela de login;    
* P3. O usuário insere os dados da sua conta, e-mail e senha;    
* P4. O sistema mostra se o login foi efetuado com sucesso ou não;     
* P5. Se não, o sistema mostra uma mensagem de erro para o usuário;     
* P6. O usuário pode escolher em voltar à tela principal ou se cadastrar;     

# UC06 - Informar Incidente
## 1. Breve Descrição
Esse caso de uso tem como objetivo adicionar um incidente de resíduo solido no mapa, através da funcionalidade “Tô de Olho”.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa ser cadastrado;
* O usuário precisa utilizar a câmera fotográfica do celular;
* O sistema tem que ter acesso à localização do aparelho celular.

### 3.2 Pós-condições
* Ter incidente registrado no mapa.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clica na opção “Tô de Olho” no menu principal;
* P2. Dentro da opção o usuário seleciona “Informar incidente”;
* P3. O sistema automaticamente abre a câmera do celular;
* P4. O usuário tira a foto;
* P5. O usuário preenche a descrição do incidente;
* P6. O sistema acessa à localização do aparelho;
* P7. O sistema adiciona o incidente no mapa.    

### 4.2 Fluxo alternativo
Não se aplica.

# UC07 - Editar Incidente
## 1. Breve Descrição
Esse caso de uso tem como objetivo modificar os incidentes adicionados pelo usuário.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa se cadastrado;
* O usuário precisa ter indicado ao menos um incidente.

### 3.2 Pós-condições
* Incidente modificado.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Editar incidente”;
* P3. O sistema redireciona para uma página com os incidentes adicionados pelo usuário;
* P4. Se existir algum incidente, o usuário seleciona qual incidente pretende modificar;
* P5. Após a modificação o usuário confirma.

### 4.2 Fluxo alternativo
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Editar incidente”;
* P3. O sistema redireciona para uma página com os incidentes adicionados pelo usuário;		
* P4. Se não existir nenhum incidente, o usuário pode selecionar a opção de voltar;
* P5. O sistema redireciona para a tela do “Tô de Olho” novamente.

# UC08 - Apagar incidente
## 1. Breve Descrição
Esse caso de uso tem como objetivo deletar um incidente adicionado pelo usuário.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa se cadastrado;
* O usuário precisa ter indicado ao menos um incidente;

### 3.2 Pós-condições
* Incidente deletado.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Apagar incidente”;
* P3. O sistema redireciona para uma página com os incidentes adicionados pelo usuário;
* P4. Se existir algum incidente, o usuário seleciona qual incidente pretende apagar;
* P5. O sistema mostra uma mensagem se o usuário deseja realmente apagar o incidente;
* P6. Após a confirmação o sistema retira-o do mapa;
* P7. O sistema volta para a tela do “Tô de Olho”.

### 4.2 Fluxo alternativo
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Apagar incidente”;
* P3. O sistema redireciona para uma página com os incidentes adicionados pelo usuário;
* P4. Se não existir nenhum incidente, o usuário pode selecionar a opção voltar;	
* P5. O sistema volta para a tela do “Tô de Olho”.

# UC09 - Monitorar incidentes
## 1. Breve Descrição
O usuário pode visualizar os pontos marcados no mapa.
## 2. Atores
Usuários cadastrados.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;

### 3.2 Pós-condições
* Acesso a visualização dos incidentes no mapa.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Visualizar incidentes”;
* P3. O sistema redireciona para um mapa com as marcações;

### 4.2 Fluxo alternativo
Não se aplica.

# UC10 - Eu vi / não vi incidente
## 1. Breve Descrição
Confirmar um incidente marcado no mapa (eu vi), marcar como o incidente não se encontra mais (eu não vi).
## 2. Atores
Usuários cadastrados.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O sistema tem que ter acesso à localização do aparelho celular;

### 3.2 Pós-condições
* Ter a marcação de eu vi/eu não vi no incidente.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O caso de uso começa quando o usuário selecionar um ponto de incidente   no mapa;
* P2. Abre-se uma janela com o incidente selecionado;
* P3. No canto inferior pode-se selecionar um dos ícones e avaliar o incidente.
* P4. O ícone selecionado ganha evidência.

### 4.2 Fluxo alternativo
Não se aplica.

# UC11 - Informar PEV
## 1. Breve Descrição
Esse caso de uso tem como objetivo adicionar ao mapa um ponto de entrega voluntária.
## 2. Atores
Usuários cadastrados.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa ser cadastrado
* O uso da câmera é opcional;
* O sistema tem que ter acesso à localização do aparelho celular;

### 3.2 Pós-condições
* Ponto de entrega voluntária marcado no mapa.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clica na opção “PEVs” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Informar PEV”;
* P3. O usuário preenche a descrição do PEV;
* P4. O sistema acessa a localização do aparelho;
* P5. O usuário pode ou não adicionar uma foto;
* P6. O sistema adiciona o PEV no mapa;

### 4.2 Fluxo alternativo
Não se aplica.

# UC12 - Editar PEV
## 1. Breve Descrição
Esse caso de uso tem como objetivo modificar os PEVs adicionados pelo usuário.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa se cadastrado;
* O usuário precisa ter indicado ao menos um PEV;

### 3.2 Pós-condições
* Pev modificada.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Editar PEV”;
* P3. O sistema redireciona para uma página com os PEVs adicionados pelo usuário;
* P4. Se existir algum PEV, o usuário seleciona qual destes pretende modificar;
* P5. Após a modificação o usuário confirma.

### 4.2 Fluxo alternativo
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Editar PEV”;
* P3. O sistema redireciona para uma página com os PEVs adicionados pelo usuário;
* P4. Se não existir nenhum, o usuário pode selecionar a opção de voltar;		
* P5. O sistema redireciona para a tela do “Tô de Olho” novamente.

# UC13 - Apagar PEV
## 1. Breve Descrição
Esse caso de uso tem como objetivo deletar um PEV adicionado pelo usuário.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa se cadastrado;
* O usuário precisa ter indicado ao menos um PEV;

### 3.2 Pós-condições
* Pev deletada.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Apagar PEVs”;
* P3. O sistema redireciona para uma página com os PEVs adicionados pelo usuário;
* P4. Se existir algum, o usuário seleciona qual PEV pretende apagar;
* P5. O sistema mostra uma mensagem se o usuário deseja realmente apagar o PEV;
* P6. Após a confirmação o sistema retira-o do mapa;
* P7. O sistema volta para a tela do “Tô de Olho”.

### 4.2 Fluxo alternativo
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Apagar PEVs”;
* P3. O sistema redireciona para uma página com os PEV adicionados pelo usuário;
* P4. Se não existir nenhum PEV, o usuário pode selecionar a opção voltar;	
* P5. O sistema volta para a tela do “Tô de Olho”.

# UC14 - Eu vi / não vi PEV
## 1. Breve Descrição
Confirmar o funcionamento de um PEV marcado no mapa (eu vi), marcar como o PEV não se encontra em operação (eu não vi).
## 2. Atores
Usuários cadastrados.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O sistema tem que ter acesso à localização do aparelho celular;

### 3.2 Pós-condições
* Pev marcada com eu vi/eu não vi.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O caso de uso começa quando o usuário selecionar um ponto de PEV no mapa;
* P2. Abre-se uma janela com o PEV selecionado;
* P3. No canto inferior pode-se selecionar um dos ícones e avaliar o PEV.
* P4. O ícone selecionado ganha evidência.

### 4.2 Fluxo alternativo
Não se aplica.

# UC15 - Denunciar irregularidade
## 1. Breve Descrição
Denuncias irregularidades decorrentes do mau uso da aplicação feito por outros usuários.
## 2. Atores
Usuários cadastrados.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa ser cadastrado

### 3.2 Pós-condições
* Denúncia do usuário.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário seleciona um ponto de PEV ou incidente no mapa;
* P2. Identifica comportamento irregular;
* P3. Seleciona a opção denunciar irregularidade.
* P4. O sistema volta para a tela do “Tô de Olho”.

### 4.2 Fluxo alternativo
Não se aplica.

# UC16 - Verificar cadastro de usuários
## 1. Breve Descrição
Verificar usuários em caso de denuncia de irregularidade.
## 2. Atores
Administrador.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O usuário precisa de permissões de administrador.

### 3.2 Pós-condições
* Denúncias do usuário denunciado verificadas.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O caso de se inicia ao receber uma denuncia de irregularidade;
* P2. O administrador seleciona a irregularidade;
* P3. Avalia se esta foi decorrente de falta de disciplina e pode tomar uma decisão.

### 4.2 Fluxo alternativo
Não se aplica.

# UC17 - Excluir Cadastros    
## 1. Breve Descrição     
Esse caso de uso tem o objetivo de excluir cadastros de usuários indisciplinados.     
## 2. Atores    
Administrador.     
## 3. Condições      
### 3.1 Pré-condições e Condições    
* O usuário precisa de permissões de administrador. 

### 3.2 Pós-condições
* Usuário excluído.

## 4. Fluxo de eventos         

### 4.1 Fluxo principal         
* P1. Incluir “Verificar cadastro de usuários”;      
* P2. Caso avalie correto, o administrador poderá deletar o cadastro do usuário.         

### 4.2 Fluxo alternativo        
* Não se aplica.     