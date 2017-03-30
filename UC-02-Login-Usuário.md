# 1. UC02 - Login Usuário

## 1.1 Breve Descrição  Esta funcionalidade define a validação de login de todos os usuários com acesso ao sistema.  

## 1.2 Ator principal
Diretor, aluno, responsável ou professor.

# 2. Fluxo de Eventos

## 2.1 Fluxo Básico
1. O usuário digita seu nome e digita seu login e senha e então aperta o botão de login. 
2. O sistema valida essas informações no banco de dados. 
3. O sistema redireciona o usuário à página inicial pós login. 
4. Fim de caso de uso. 

## 2.2 Fluxos Alternativos 

### 2.2.1 &lt; Falha no login&gt;  
1. O usuário digita seu nome e digita seu login e senha e então aperta o botão de login. 
2. O sistema não valida essas informações no banco de dados. 
3. O sistema redireciona o usuário à página inicial de login com uma mensagem de erro. 
4. Fim de caso de uso.  

# 3. Condições prévias 

## 3.1 Não estar logado  
O usuário não pode estar logado em uma sessão no sistema. 

# 4. Condições Posteriores  Após o login o usuário deverá ser redirecionado para a página de gerenciamento de alunos.  

# 5. Regras de Negócio 

## 5.1 Login de usuário 
| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Login | String de até 20 caracteres | Sim |   |
| Senha | String de até 20 caracteres | Sim | A senha deve ser igual a senha já registrada à o usuário |