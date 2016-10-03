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
* O aplicativo deve ter acesso à internet e à localização do dispositivo;   

### 3.2 Pós-condições
* Mostrar incidentes de resíduos sólidos próximos no mapa.
   
## 4. Fluxo de eventos        
### 4.1 Fluxo principal        
* P1. O caso de uso se inicia quando o usuário seleciona o ícone da função "Tô de Olho" no menu principal;     
* P2. O sistema abre o mapa com a localização atual do usuário; 
* P3. O usuário visualiza os incidentes presentes na sua região.
       
### 4.2 Fluxo alternativo       
* P1. Se não for possível o acesso à rede ou à localização do dispositivo, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para o menu principal. 

# UC02 - Visualizar Tô Contribuindo    
## 1. Breve Descrição      
Este caso de uso tem como objetivo mostrar aos usuários projetos socioambientais e artigos relacionados já publicados.    
## 2. Atores   
Usuário cadastrado e usuário visitante.    
## 3. Condições     
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;   
### 3.2 Pós-condições
* Mostrar artigos e projetos socioambientais.

## 4. Fluxo de eventos    
   
### 4.1 Fluxo principal       
* P1. O caso de uso se inicia quando o usuário seleciona o ícone da função "Tô Contribuindo" no menu principal;    
* P2. O sistema abre uma lista de projetos socioambientais e artigos publicados;    
* P3. O usuário pode visualizar os artigos. 
      
### 4.2 Fluxo alternativo       
* P1. Se não for possível o acesso à rede, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para o menu principal.   

# UC03 - Visualizar PEVs     
## 1. Breve Descrição     
Esse caso de uso tem como objetivo mostrar ao usuário os pontos de entrega voluntária disponíveis na região.    
## 2. Atores    
Usuário cadastrado e usuário visitante.     
## 3. Condições    
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet e à localização do dispositivo;    
### 3.2 Pós-condições
* Mostrar pontos de entrega volutária de resíduos próximos no mapa.

## 4. Fluxo de eventos      
  
### 4.1 Fluxo principal        
* P1. O caso de uso se inicia quando o usuário seleciona o ícone da função "PEVs" no menu principal;    
* P2. O sistema abre o mapa na localização atual do usuário;    
* P3. O usuário visualiza as PEVs presentes na sua região. 
      
### 4.2 Fluxo alternativo       
* P1. Se não for possível o acesso à rede ou à localização do dispositivo, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para o menu principal. 

# UC04 - Criar cadastro    
## 1. Breve Descrição    
Esse caso de uso tem como objetivo transformar um visitante em usuário cadastrado, através da efetivação de um cadastro com nome, e-mail, senha, estado, gênero e perfil profissional.    
## 2. Atores    
Usuário visitante.     
## 3. Condições     
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;        
* O usuário precisa de um e-mail válido;    
* O usuário precisa de uma senha com no mínimo 6 caracteres.
     
## 4. Fluxo de eventos       

### 4.1 Fluxo principal  
* P1. O caso de uso começa quando o usuário abre o aplicativo e clica na opção "Criar uma conta".      
* P2. O usuário é redirecionado para uma tela de formulário;    
* P3. O usuário preenche todos os campos;    
* P4. O usuário clica na opção "Cadastrar";
* P5. O sistema retorna uma mensagem com o status do cadastro;   
* P6. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.2 Fluxo alternativo        
* P1. O usuário é notificado caso deixe algum campo vazio ou inválido.

### 4.3 Fluxo alternativo        
* P1. O usuário pode cancelar o cadastro a qualquer momento clicando na seta para voltar;
* P2. O usuário é redirecionado para a tela de login.

### 4.4 Fluxo alternativo        
* P1. O usuário pode limpar os campos a qualquer momento e redigitar ou selecionar outra opção.   

### 4.5 Fluxo alternativo        
* P1. O usuário abre o aplicativo e na tela de login, clica no ícone do Facebook;
* P2. Abre-se uma janela do Facebook para o usuário logar usando sua conta da rede social;
* P3. Em caso de sucesso no login, o usuário é redirecionado para a tela de cadastro com alguns de seus dados preenchidos;
* P4. O usuário preenche os campos restantes;
* P5. O sistema retorna uma mensagem com o status do cadastro;   
* P6. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.7 Fluxo alternativo        
* P1. O usuário abre o aplicativo e na tela de login, clica no ícone do Google;
* P2. Abre-se uma janela do Google para o usuário logar usando sua conta;
* P3. Em caso de sucesso no login, o usuário é redirecionado para a tela de cadastro com alguns de seus dados preenchidos;
* P4. O usuário preenche os campos restantes;
* P5. O sistema retorna uma mensagem com o status do cadastro;   
* P6. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.8 Fluxo alternativo 
* P1. Em caso de erro no login, o usuário é redirecionado para a tela de login do aplicativo.

### 4.9 Fluxo alternativo 
* P1. Se não for possível o acesso à rede, o sistema adverte o usuário;
* P2. O usuário é redirecionado para a tela de login.

# UC05 - Fazer login    
## 1. Breve Descrição    
Nesse caso de uso o usuário que já possuir um cadastro poderá acessar as funcionalidades exclusivas de usuários cadastrados.    
## 2. Atores    
Usuários cadastrados.    
## 3. Condições      
### 3.1 Pré-condições e Condições    
* O aplicativo precisa ter acesso à internet;        
* O usuário deve possuir um cadastro.

### 3.2 Pós-condições
* Acesso as funcionalidades do aplicativo.

## 4. Fluxo de eventos        

### 4.1 Fluxo principal  
* P1. O caso de uso começa quando o usuário abre o aplicativo e é levado para a tela de login.        
* P2. O usuário preenche os campos de e-mail e senha;  
* P3. O usuário clica na opção "Entrar"; 
* P4. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.2 Fluxo alternativo        
* P1. O usuário pode limpar os campos a qualquer momento e redigitar. 

### 4.3 Fluxo alternativo        
* P1. O usuário é notificado caso deixe algum campo sem preencher ou caso o preenchimento seja inválido.

### 4.4 Fluxo alternativo        
* P1. O usuário clica na opção "Esqueceu sua senha?";
* P2. Um e-mail para redefinição de senha é enviado. 

### 4.5 Fluxo alternativo        
* P1. O usuário abre o aplicativo e na tela de login, clica no ícone do Facebook;
* P2. Abre-se uma janela do Facebook para o usuário logar usando sua conta da rede social;
* P3. O sistema retorna uma mensagem com o status do cadastro;   
* P4. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.6 Fluxo alternativo        
* P1. O usuário abre o aplicativo e na tela de login, clica no ícone do Google;
* P2. Abre-se uma janela do Facebook para o usuário logar usando sua conta da rede social;
* P3. O sistema retorna uma mensagem com o status do cadastro;   
* P4. Em caso de sucesso, o usuário é redirecionado para a tela principal logado em sua conta.

### 4.7 Fluxo alternativo 
* P1. Em caso de erro no login com as redes sociais, o usuário é redirecionado para a tela de login do aplicativo.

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
* O sistema orecisa ter acesso à localização do aparelho celular.

### 3.2 Pós-condições
* Ter incidente registrado no mapa.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clica na opção “Tô de Olho” no menu principal;
* P2. Dentro da opção o usuário seleciona “Marcar novo incidente”;
* P3. O sistema redireciona o usuário para um formulário sobre o incidente;
* P4. O usuário preenche as informações;
* P5. O usuário seleciona o campo para adicionar uma imagem do incidente;
* P6. O sistema abre a câmera do celular para a captura de uma fotografia;
* P7. O sistema acessa à localização do aparelho e associa ao incidente;
* P8. O usuário confirma as informações; 
* P9. O sistema adiciona o incidente no mapa.

### 4.2 Fluxo alternativo        
* P1. O usuário pode limpar os campos a qualquer momento e redigitar. 

### 4.3 Fluxo alternativo        
* P1. O usuário é notificado caso deixe algum campo sem preencher ou caso o preenchimento seja inválido.

### 4.4 Fluxo alternativo       
* P1. O usuário pode cancelar o processo a qualquer momento clicando para voltar;   

### 4.5 Fluxo alternativo        
* P1. O usuário pode selecionar uma imagem da galeria em vez de usar a câmera.

### 4.6 Fluxo alternativo       
* P1. Se não for possível o acesso à rede ou à localização do dispositivo, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para a tela principal.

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
* P4. O usuário seleciona um incidente para modificar;
* P5. O usuário modifica os campos;
* P6. Após a modificação, o usuário confirma.
* P7. O usuário é redirecionado para lista de incidentes adicionados.

### 4.3 Fluxo alternativo       
* P1. O usuário pode cancelar o processo a qualquer momento clicando para voltar; 

### 4.4 Fluxo alternativo       
* P1. Se não for possível o acesso à rede, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para a tela principal.

# UC08 - Apagar incidente
## 1. Breve Descrição
Esse caso de uso tem como objetivo deletar um incidente adicionado pelo usuário.
## 2. Atores
Usuário cadastrado.
## 3. Condições
### 3.1 Pré-condições e Condições    
* O aplicativo deve ter acesso à internet;
* O usuário precisa ser cadastrado;
* O usuário precisa ter indicado ao menos um incidente;

### 3.2 Pós-condições
* Incidente deletado.

## 4. Fluxo de eventos

### 4.1 Fluxo principal
* P1. O usuário clina na opção “Tô de olho” no menu principal;
* P2. Clica em "Meus Incidentes";
* P3. Dentro da opção, o usuário seleciona “Apagar incidente”;
* P4. O usuário seleciona os incidentes que pretende apagar na lista de incidentes;
* P5. O usuário clica na opção "Apagar";
* P5. O sistema pede uma confirmação;
* P6. Após a confirmado, o sistema retira o incidente do mapa;
* P7. O sistema volta para a lista de incidentes adicionados.

### 4.2 Fluxo alternativo
* P4. A qualquer momento o usuário pode desistir da ação e selecionar a opção voltar;	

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
* P3. No canto inferior pode-se selecionar um dos ícones, "eu vi" ou "não vi", e avaliar o incidente.
* P4. O ícone selecionado ganha evidência.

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
* P2. Dentro da opção o usuário seleciona “Marcar nova PEV";
* P3. O sistema redireciona o usuário para um formulário sobre a PEV;
* P4. O usuário preenche as informações;
* P5. O usuário seleciona o campo para adicionar uma imagem da PEV;
* P6. O sistema abre a câmera do celular para a captura de uma fotografia;
* P7. O sistema acessa à localização do aparelho e associa à PEV;
* P8. O usuário confirma as informações; 
* P9. O sistema adiciona a PEV no mapa.
   
### 4.2 Fluxo alternativo        
* P1. O usuário pode limpar os campos a qualquer momento e redigitar. 

### 4.3 Fluxo alternativo        
* P1. O usuário é notificado caso deixe algum campo sem preencher ou caso o preenchimento seja inválido.

### 4.4 Fluxo alternativo       
* P1. O usuário pode cancelar o processo a qualquer momento clicando para voltar;   

### 4.5 Fluxo alternativo        
* P1. O usuário pode selecionar uma imagem da galeria em vez de usar a câmera.

### 4.6 Fluxo alternativo       
* P1. Se não for possível o acesso à rede ou à localização do dispositivo, o sistema adverte o usuário;    
* P2. O usuário é redirecionado para a tela principal.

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
* P1. O usuário clina na opção “PEVs” no menu principal;
* P2. Dentro da opção, o usuário seleciona “Editar PEVs”;
* P3. O sistema redireciona para uma página com as PEVs adicionadas pelo usuário;
* P4. O usuário seleciona uma PEV para modificar;
* P5. O usuário modifica os campos;
* P6. Após a modificação, o usuário confirma.
* P7. O usuário é redirecionado para lista de PEVs adicionadas.

### 4.2 Fluxo alternativo       
* P1. O usuário pode cancelar o processo a qualquer momento clicando para voltar; 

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
* P1. O usuário clina na opção “PEVs” no menu principal;
* P2. Clica em "Meus PEVs";
* P3. Dentro da opção, o usuário seleciona “Apagar PEVs”;
* P4. O usuário seleciona as PEVS que pretende apagar na lista;
* P5. O usuário clica na opção "Apagar";
* P5. O sistema pede uma confirmação;
* P6. Após a confirmado, o sistema retira a PEV do mapa;
* P7. O sistema volta para a lista de PEVs adicionadas.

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
* P3. No canto inferior pode-se selecionar um dos ícones e avaliar a PEV.
* P4. O ícone selecionado ganha evidência.

### 4.1 Fluxo principal
* P1. O caso de uso se aplica para incidentes no mapa ao serem selecionados;
* P2. Abre-se uma janela com o incidente selecionado;
* P3. No canto inferior pode-se selecionar um dos ícones e avaliar o incidente.
* P4. O ícone selecionado ganha evidência.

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
* P4. O sistema volta para a tela anterior.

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
* P3. O administrador acessa o perfil do denunciado.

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
* P1. Verificar o cadastro de usuários denunciados;      
* P2. Caso avalie correto, o administrador poderá deletar o cadastro do usuário.         
* Não se aplica.     