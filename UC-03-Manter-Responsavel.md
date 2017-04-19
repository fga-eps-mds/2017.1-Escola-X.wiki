## Sumário

1. [UC03 - Manter Responsavel](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#1-uc03---manter-responsavel)          
  1.1. [Breve Descrição](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#11-breve-descri%C3%A7%C3%A3o)  
  1.2. [Ator principal](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#12-ator-principal)   
2. [Fluxo de Eventos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#2-fluxo-de-eventos)  
  2.1. [Fluxo Básico](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#21-fluxo-b%C3%A1sico)  
  2.2. [Fluxos Alternativos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#22-fluxos-alternativos)  
  2.3. [Fluxo de Exceção](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#23-fluxo-de-exce%C3%A7%C3%A3o)  
3. [Condições Prévias](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#3-condi%C3%A7%C3%B5es-pr%C3%A9vias)  
  3.1. [Logar](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#31-logar)  
4. [Condições Posteriores](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#4-condi%C3%A7%C3%B5es-posteriores)  
5. [Regras de Negócio](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#5-regras-de-neg%C3%B3cio)  
  5.1. [Criar responsável](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/UC-03-Manter-Responsavel#51-criar-respons%C3%A1vel)

[Voltar](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso)

# 1. UC03 - Manter Responsavel

## 1.1 Breve Descrição

Esta funcionalidade define as operações de CRUD relacionadas ao objeto da classe _Parent_ (Responsavel). CRUD é a sigla em inglês para as quatro operações básicas para a manipulação de entidades no sistema que seriam: criar, atualizar, deletar e listar (_Create Read Update Delete_).

## 1.2 Ator principal

Diretor.

# 2. Fluxo de Eventos

## 2.1 Fluxo Básico

Esse fluxo se inicia quando o diretor pretende cadastrar um novo responsável no sistema.

1-O diretor seleciona a opção &quot;cadastrar responsável&quot;.

2-Na página de cadastro de responsável são requeridos os campos: cpf, nome, sexo, endereço(opcional), telefone, data de nascimento.

3-O diretor preenche os campos.

4-O sistema valida os campos.

5-O cadastro é finalizado.

## 2.2 Fluxos Alternativos

#### Esse Fluxo é iniciado quando o diretor pretende alterar o cadastro de um responsável.

1- O diretor pesquisa o responsável.

2-Na página do responsável o diretor seleciona &quot;alterar cadastro&quot; e é redirecionado para a página de cadastro do responsável.

3-O diretor altera as informações nos campos desejados.

4-O sistema valida as alterações.

5-O cadastro é atualizado com sucesso.

#### Esse Fluxo se inicia quando o diretor pretende excluir o cadastro de um responsável.

1- O diretor pesquisa o responsável.

2- Na página do responsável o diretor seleciona a opção &quot;excluir cadastro&quot;.

3- O diretor confirma a exclusão.

4- O cadastro do responsável é excluído com sucesso.

## 2.3 Fluxo de Exceção

#### Validação de CPF.

No passo 3 do fluxo básico o diretor preenche o campo de CPF de maneira inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### Validação de Nome.

No passo 3 do fluxo básico o diretor preenche o campo de nome de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### Validação de Telefone.

No passo 3 do fluxo básico o diretor preenche o campo de telefone de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### Validação de Endereço.

No passo 3 do fluxo básico o diretor preenche o campo de endereço de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### Validação do Sexo.

No passo 3 do fluxo básico o diretor preenche o campo de sexo de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### Validação da Data de Nascimento.

No passo 3 do fluxo básico o diretor preenche o campo de data de nascimento de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.


# 3. Condições Prévias

## 3.1 Logar

 Estar logado no sistema como Diretor.

# 4. Condições Posteriores

Ao final do caso de uso:

1. Um responsável será criado no sistema.

2. Os dados de um responsável existente será alterado.

3. Um responsável existe será deletado.

# 5. Regras de Negócio

## 5.1 Criar Responsável

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Senha | String de até 20 caracteres | Sim |    |
| Nome do responsável | String de 5 até 64 caracteres | Sim |   |
| Endereço do responsável | String de 5 até 64 caracteres | Não |   |
| Telefone do responsável | String de 10 até 11 caracteres | Sim | 61999999999 |
| Data de Nascimento do responsável | String de até 10 caracteres | Sim | dd/mm/yyyy |
| Sexo do responsável | String de até 1 caractere | Sim | M ou F |
| CPF do responsável | Inteiro de até 11 caracteres | Sim | 77788899920 |