# 1. UC01 - Manter Aluno

## 1.1 Breve Descrição

Esta funcionalidade define as operações de CRUD relacionadas ao objeto da classe _Alumn_ (Aluno). CRUD é a sigla em inglês para as quatro operações básicas para a manipulação de entidades no sistema que seriam: criar, atualizar, deletar e listar (_Create Read Update Delete_).

## 1.2 Ator principal

Diretor.

# 2. Fluxo de Eventos

## 2.1 Fluxo Básico

Esse fluxo se inicia quando o diretor pretende cadastrar um novo aluno no sistema.

1-O diretor seleciona a opção &quot;cadastrar aluno&quot;.[FA01][FA02]

2-Na página de cadastro de aluno são requeridos os campos:matricula, nome, sexo, endereço, telefone.[FE01][FE02][FE03][FE04][FE05]

3-O diretor preenche os campos.

4-O sistema valida os campos.

5-O cadastro é finalizado.

## 2.2 Fluxos Alternativos

#### [FA01] Esse Fluxo é iniciado quando o diretor pretende alterar o cadastro de um aluno.

1- O diretor pesquisa o aluno.

2-Na página do aluno o diretor seleciona &quot;alterar cadastro&quot; e é redirecionado para a página de cadastro do aluno.

3-O diretor altera as informações nos campos desejados.

4-O sistema valida as alterações.

5-O cadastro é atualizado com sucesso.

#### [FA02] Esse Fluxo se inicia quando o diretor pretende excluir o cadastro de um aluno.

1- O diretor pesquisa o aluno.

2- Na página do aluno o diretor seleciona a opção &quot;excluir cadastro&quot;.

3- O diretor confirma a exclusão.

4- O cadastro do aluno é excluído com sucesso.

## 2.3 Fluxo de Exceção

#### [FE01] Validação de Matrícula.

No passo 3 do fluxo básico o diretor preenche o campo de matrícula de maneira inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### [FE02] Validação de Nome.

No passo 3 do fluxo básico o diretor preenche o campo de nome de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### [FE03] Validação de Endereço.

No passo 3 do fluxo básico o diretor preenche o campo de endereço de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

#### [FE04] Validação de Telefone.

No passo 3 do fluxo básico o diretor preenche o campo de telefone de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3.

# 3. Condições Prévias

## 3.1 Logar

 Estar logado no sistema como Diretor.

# 4. Condições Posteriores

Ao final do caso de uso:

1. Um aluno será criado no sistema.

2. Os dados de um aluno existente será alterado.

3. Um aluno existe será deletado.

# 5. Regras de Negócio

## 5.1 Criar aluno

| Campo | Formato | Obrigatoriedade | Valor |
| --- | --- | --- | --- |
| Matrícula | Inteiro de até \*\*\* caracteres | Sim |   |
| Senha | String de até 20 caracteres | Sim |    |
| Nome do aluno | String de até 20 caracteres | Sim |   |
| Turma do aluno | String de até 1 caractere | Sim | A, B, C, etc. |
| Endereço do aluno | String de até 20 caracteres | Sim |   |
| Telefone do aluno | String de até 11 caracteres | Sim | 61999999999 |
| Data de Nascimento do aluno | String de até 10 caracteres | Sim | dd/mm/yyyy |
| Sexo do aluno | String de até 1 caractere | Sim | M ou F |
| CPF do responsável | Inteiro de até 11 caracteres | Sim | 77788899920 |
| Nome do responsável | String de até 20 caracteres | Sim |   |
| Endereço do responsável | String de até 20 caracteres | Sim |   |
| Telefone do responsável | String de até 11 caracteres | Sim | 61999999999 |
| Sexo do responsável | String de até 1 caractere | Sim | M ou F |
| RG do responsável | String de até 7 caracteres | Sim | 9999999 |