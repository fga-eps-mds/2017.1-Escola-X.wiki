## Histórico de Revisão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 30/03/2017 | 0.1 | Criação do Documento | Filipe Barcelos |
| 30/03/2017 | 0.2 | Criação das seções 1, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2, 2.1, 2.2 | Filipe Barcelos, Guilherme Willer, Matheus Batista, André de Sousa, Emanoel Belchior, Vinícius Oliveira, Igor Araújo |
| 06/04/2017 | 0.3 | Parágrafos justificados | Emanoel Belchior |

# Sumário

1. [UC01 - Manter Aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#uc-01--manter-aluno)  
 1.1. [TC 01 - Cadastrar aluno com sucesso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-01---cadastrar-aluno-com-sucesso)  
 1.2. [TC 02 - Falha ao cadastrar aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-02---falha-ao-cadastrar-aluno)  
 1.3. [TC 03 - Alterar cadastro do aluno com sucesso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-03---alterar-cadastro-do-aluno-com-sucesso)  
 1.4. [TC 04 -Falha na alteração de cadastro do aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04--falha-na-altera%C3%A7%C3%A3o-de-cadastro-do-aluno)  
 1.5. [TC 05 -Deletar cadastro do aluno com sucesso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-05--deletar-cadastro-do-aluno-com-sucesso)  
 1.6. [TC 06 - Falha ao deletar cadastro do aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-06---falha-ao-deletar-cadastro-do-aluno)  
2. [UC 02 - Login do Aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#uc-02---login-do-aluno)  
 2.1. [TC 01 - Realizar login do aluno com sucesso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-01---realizar-login-do-aluno-com-sucesso)  
 2.2. [TC 02 - Falha ao realizar login do aluno](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-02---falha-ao-realizar-login-do-aluno)  

# UC 01- Manter Aluno

## TC 01 - Cadastrar aluno com sucesso

1. Descrição:

<p aling="justify">Esse caso de teste verificará se o aluno foi cadastrado corretamente.</p>

2. Pré-Condições:

<p aling="justify">O diretor deve estar logado no sistema, selecionar a opção de cadastrar aluno e preencher todos os campos requeridos de forma válida.</p>

3. Pós-Condições:

<p aling="justify">O diretor, professores, responsáveis do aluno e o próprio aluno poderão visualizar as informações do aluno, porém, apenas o diretor poderá fazer alterações e deletar o cadastro.</p>

4. Dados Necessários:

<p aling="justify">Matrícula, nome, sexo, endereço e telefone.</p>

## TC 02 - Falha ao cadastrar aluno
1. Descrição:

<p aling="justify">Esse caso de teste verificará se não foi possível realizar o cadastro do aluno.</p>

2. Pré-Condições:

<p aling="justify">O diretor deve estar logado no sistema, selecionar a opção de cadastrar aluno e confirmar o cadastro do estudante com algum campo não preenchido ou preenchido de maneira inválida.</p>

3. Pós-Condições:

<p aling="justify">O sistema indica o(s) campo(s) inválido(s) mantendo o diretor na página de cadastro do estudante.</p>

4. Dados Necessários:

<p aling="justify">Matrícula, nome, sexo, endereço e telefone.</p>

## TC 03 - Alterar cadastro do aluno com sucesso

1. Descrição:

<p aling="justify">Esse caso de teste verificará se foi possível alterar o cadastro do aluno selecionado.</p>

2. Pré-Condições:

<p aling="justify">O diretor deve estar logado no sistema, pesquisar o aluno desejado, selecionar a opção de alterar o cadastro e alterar os campos desejados de forma válida.</p>

3. Pós-Condições:

<p aling="justify">O cadastro do estudante é alterado com sucesso e o diretor é redirecionado para a página do aluno.</p>

4. Dados Necessários:

<p aling="justify">Nome.</p>

## TC 04 -Falha na alteração de cadastro do aluno

1. Descrição:

<p aling="justify">Esse caso de teste verificará se não foi possível alterar o cadastro do aluno selecionado.</p>

2. Pré-Condições:

<p aling="justify">O diretor deve estar logado no sistema, pesquisar o aluno desejado, selecionar a opção de alterar o cadastro e alterar os campos desejados de forma inválida.</p>

3. Pós-Condições:

<p aling="justify">O sistema informa que o cadastro do estudante não foi alterado, indica o(s) campo(s) inválido(s) e mantém o diretor na página de alteração de cadastro.</p>

4. Dados Necessários:

<p aling="justify">Nome.</p>

## TC 05 -Deletar cadastro do aluno com sucesso

1. Descrição:

<p aling="justify">Esse caso de teste verificará se foi possível excluir o cadastro do aluno selecionado.</p>

2. Pré-Condições:

<p aling="justify">O diretor deve estar logado no sistema, pesquisar o aluno desejado, selecionar a opção de deletar o cadastro e confirmar a exclusão.</p>

3. Pós-Condições:

<p aling="justify">O sistema informa que o cadastro do estudante foi deletado com sucesso e redireciona o professor para a página inicial.</p>

4. Dados Necessários:

<p aling="justify">Nome.</p>

## TC 06 - Falha ao deletar cadastro do aluno

1. Descrição:

<p aling="justify">Esse caso de teste verificará se não foi possível excluir o cadastro do aluno selecionado.</p>

2. Pré-Condições:

<p aling="justify">O diretor estar logado no sistema, pesquisar o aluno desejado, selecionar a opção de deletar o cadastro e ocorrer uma falha durante o processo de exclusão.</p>

3. Pós-Condições:

<p aling="justify">O sistema informa que não foi possível deletar o cadastro do estudante e mantém o diretor na página do aluno.</p>

4. Dados Necessários:

<p aling="justify">Nome.</p>

# UC 02 - Login do Aluno

## TC 01 - Realizar login do aluno com sucesso

1. Descrição:

<p aling="justify">Esse caso de teste verificará se o login do aluno foi efetuado corretamente.</p>

2. Pré-Condições:

<p aling="justify">O aluno deve acessar o site e preencher os campos de verificação de usuário corretamente.</p>

3. Pós-Condições:

<p aling="justify">O login é efetuado e o estudante é redirecionado para a página de acompanhamento pessoal.</p>

4. Dados Necessários:

<p aling="justify">Matrícula e senha.</p>

## TC 02 - Falha ao realizar login do aluno

1. Descrição:

<p aling="justify">Esse caso de teste verificará se não foi possível efetuar o login do aluno corretamente.</p>

2. Pré-Condições:

<p aling="justify">O aluno deve acessar o site e preencher os campos de verificação de usuário incorretamente.</p>

3. Pós-Condições:

<p aling="justify">O sistema indica o(s) campo(s) inválido(s) e mantém o aluno na página inicial.</p>

4. Dados Necessários:

<p aling="justify">Matrícula e senha.</p>