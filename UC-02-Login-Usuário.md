## Sumário

1. [UC02 - Login Usuário](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#1-uc02---login-usu%C3%A1rio)       
1.1. [Breve Descrição ](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#11-breve-descri%C3%A7%C3%A3o)                        
1.2. [Ator principal](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#12-ator-principal)           
2. [Fluxo de Eventos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#2-fluxo-de-eventos)        
2.1. [Fluxo Básico](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#21-fluxo-b%C3%A1sico)          
2.2. [Fluxos Alternativos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#22-fluxos-alternativos)             
2.2.1. [< Falha no login>](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#221--falha-no-login)          
3. [Condições prévias](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#3-condi%C3%A7%C3%B5es-pr%C3%A9vias)           
4. [Não estar logado](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#31-n%C3%A3o-estar-logado)         
5. [Regras de Negócio](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#5-regras-de-neg%C3%B3cio)          
5.1. [Login de usuário](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-02-Login-Usu%C3%A1rio#51-login-de-usu%C3%A1rio)        

[Voltar](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso)

# 1. UC02 - Login Usuário

## 1.1 Breve Descrição  
Esta funcionalidade define a validação de login de todos os usuários com acesso ao sistema.  

## 1.2 Ator principal
Diretor, aluno, responsável ou professor.

# 2. Fluxo de Eventos

## 2.1 Fluxo Básico
1. O usuário digita seu login e senha e então aperta o botão de login. 
2. O sistema valida essas informações no banco de dados. 
3. O sistema redireciona o usuário à página inicial pós login. 
4. Fim de caso de uso. 

## 2.2 Fluxos Alternativos 

### 2.2.1 &lt; Falha no login&gt;  
1. O usuário digita seu login e senha e então aperta o botão de login. 
2. O sistema não valida essas informações no banco de dados. 
3. O sistema redireciona o usuário à página inicial de login com uma mensagem de erro. 
4. Fim de caso de uso.  

# 3. Condições prévias 

## 3.1 Não estar logado  
O usuário não pode estar logado em uma sessão no sistema. 

# 4. Condições Posteriores  
Após o login o usuário deverá ser redirecionado para a página de gerenciamento de alunos.  

# 5. Regras de Negócio 

## 5.1 Login de usuário 
| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Login | String de até 20 caracteres | Sim |   |
| Senha | String de até 20 caracteres | Sim | A senha deve ser igual a senha já registrada à o usuário |