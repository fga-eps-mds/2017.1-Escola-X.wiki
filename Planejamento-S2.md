# Planejamento da Sprint

[Resumo](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#sprint-02)    
[Reunião](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#reuni%C3%A3o)    
[Papéis](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#pap%C3%A9is)    
[Backlog](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#backlog)    
[Pareamento](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#pareamento)    
[Presença](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S2#presen%C3%A7a)    

## Sprint 02


## Reunião

<p align = "justify"><b>Data</b>: 06/05
<p align = "justify"><b>Local</b>: Casa da Naiara
<p align = "justify"><b>Horário</b>: 14h00 às 18h00
<p align = "justify"><b>Descrição</b>: </p>

## Papéis

## Backlog

| **ID** | **História** | **Pontuação** | **Responsáveis** |
| ------ | ------------ | ------------- | ---------------- |
| US05   | Eu como diretor desejo registrar suspensões para suspender os alunos. | 5 | Victor e Vinicius |
| US06   | Eu como sistema desejo registrar a hora entrada/saída dos alunos para poder informar os pais. |13 | Leonardo e Felipe |
| US07   | Eu como diretor desejo manter disciplinas para gerenciar as disciplinas que são ofertadas por turma. | 8 | Matheus Batista e Naiara |
| US08   | Eu como funcionário da escola desejo consultar alunos por nome ou matrícula para visualizar seus dados. | 5 | Matheus Figueiredo e Igor  |
| US09   | Eu como aluno desejo visualizar os meus dados de faltas para me manter informado sobre a minha frequência acadêmica. | 8 | Lucas e André |
| US10   | Eu como funcionário da escola desejo visualizar os dados das faltas de um aluno para me manter informado sobre a frequência acadêmica do mesmo. | 13 | Lucas e André |
| US11   | Eu como diretor desejo manter turmas para organizar os alunos devidamente em suas turmas. | 8 | Guilheme e Emanoel Nukdown |

**Critérios de Aceitação das Histórias de Usuário**

**ID** | **Critérios de Aceitação**
------------|------------
**US05** | <ul><li>Somente o diretor poderá registrar suspensões.</li><li>A suspensão deve conter, impreterivelmente: um título, o motivo, a quantidade de dias que o aluno ficará suspenso, o nome do aluno a ser suspenso e a matrícula do aluno a ser suspenso.</li><li>O aluno (e seu respectivo responsável) deve ser capaz de visualizar suas suspensões, tendo que ser mostrado, para cada suspensão: o nome do autor (diretor, no caso) da suspensão, a data de registro e os atributos citados no tópico anterior.</li><li>Somente o diretor poderá editar e excluir suspensões.</li><li>As alterações e exclusões de suspensões devem ser atualizadas no perfil de cada aluno.</li><li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.
**US06** | <ul><li>Somente o diretor poderá registrar um(a) professor(a).</li><li>Para o registro do(a) professor(a), deverão ser cadastrados o nome do(a) professor(a),cpf,a data de admissão do(a) professor(a) na escola, o registro do(a) professor(a) na secretaria de educação, o login e a senha do(a) professor(a).</li><li>O cpf tem que ser validado, baseado nas leis nacionais brasileiras.</li><li>Para o registro completo do professor, nenhum campo poderá ser deixado em branco.</li><li>Somente o diretor poderá também editar e excluir os professores.</li><li>Quando um professor for cadastrado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) Professor(a) ‘nome do(a) professor(a)’ foi cadastrado com sucesso”. </li><li>Quando um professor for editado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) professor(a) ‘nome do(a) professor(a)’ teve seus dados atualizados com sucesso”.</li><li>Quando o diretor resolver excluir um professor, deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Quando o diretor escolher que quer excluir um professor, e essa ação ser realizada com sucesso, deverá ser mostrada uma mensagem de sucesso. Ex: “Professor(a) excluído com sucesso” </li></ul>
**US07** | <ul><li>Somente o diretor poderá registrar um(a) secretário(a).</li><li>Para o registro do(a) secretário(a), deverão ser cadastrados o nome do secretário,cpf, o login e a senha do(a) secretário(a).</li><li>Para o registro completo do secretário, nenhum campo poderá ser deixado em branco.</li><li>O diretor poderá também editar e excluir os(as) secretários(as).</li><li>Quando um professor for cadastrado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) Secretário(a) ‘nome do(a) professor(a)’ foi cadastrado com sucesso”. </li><li>Quando um secretário for editado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) secretário(a) ‘nome do(a) secretário(a)’ teve seus dados atualizados com sucesso”.</li><li>Quando o diretor resolver excluir um secretário, deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Quando o diretor escolher que quer excluir um secretário, e essa ação ser realizada com sucesso, deverá ser mostrada uma mensagem de sucesso. Ex: “Secretário(a) excluído com sucesso” </li></ul>
**US08** | <ul><li>Apenas funcionários podem buscar (e visualizar) alunos por matrícula e nome</li><li>Deve haver uma seção/barra/página de busca para que os alunos possam ser pesquisados</li><li>Deve haver duas opções de busca: uma por nome e outra por matrícula.</li><li>Na busca por nome, quando uma <i>string</i> de busca (um nome qualquer) for inserida, deve ser retornada uma lista com todos os nomes de alunos no banco de dados que contêm aquela <i>string</i>. Por exemplo: o nome "José Almeida Júnior" contém a <i>string</i> "Almeida"; neste caso, quando a <i>string</i> "Almeida" for inserida no campo de busca, o aluno "José Almeida Júnior" deve ser retornado. Além disso, a busca não deve ser <i>case sensitive</i>; isto é, a busca não deve diferir letras minúsculas de maiúsculas.</li><li>Na busca por matrícula, a matrícula inserida deve ser exatamente igual à matricula a ser procurada; portanto, a lista retornada pela busca terá apenas um ou nenhum aluno encontrado, já que as matrícula são únicas.</li><li>Se nenhum aluno for encontrado em qualquer um dos dois tipos de busca, a mensagem "Nenhum aluno encontrado" deve ser retornada ao usuário.</li><li>Todos os alunos presentes na lista derivada de uma busca devem ser clicáveis; isto é, quando um clique é realizado em cima de seu nome, a aplicação deve ser redirecionada para o perfil do respectivo aluno.</li><li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.
**US09** | <ul><li>O aluno (e seu respectivo responsável) deve ter acesso a uma página particular com as informações de suas presenças na escola.</li><li>Para todo dia letivo do ano, deve-se manter o registro de presença ou falta por parte do aluno.</li><li>Na página de presenças, deverá ser mostrada a porcentagem de presença em aulas por parte do aluno (considerando apenas as aulas que aconteceram até aquele momento), para que o mesmo possa estar ciente dos 75% de presença que são obrigatórios.</li><li>A computação da (falta de) presença será feita automaticamente pelo próprio sistema, quando a carteirinha for passada pelo leitor no colégio; portanto, um funcionário não deve ser capaz de criar presenças.</li><li>As informações das presenças não podem ser editáveis.</li><li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.
**US10** | <ul><li>O funcionário do colégio deve ter acesso à página invidual de presença de qualquer aluno.</li><li>Excluindo o primeiro critério da estória acima (US09), todos os outros critérios da estória acima (US09) se aplicam a esta estória.
**US11** | <ul><li>Apenas um diretor poderá criar turmas.</li><li>Na criação de uma turma, deverão ser preenchidos: seu nome e seu turno. Além desses atributos, deve ser possível adicionar alunos à turma; para isso, deve haver um campo em que a matrícula do aluno será inserida e um botão ao lado chamado "Inserir Aluno". Caso o aluno exista e não esteja em nenhuma outra turma, a operação deve ser completada e a mensagem "Aluno inserido com sucesso" deve ser retornada para o usuário; caso o aluno exista e já esteja em outra turma, a operação não deve ser completada e a mensagem "O aluno já está em outra turma" deve ser retornada para o usuário; caso o aluno com a dada matrícula não exista, a operação não deve ser concluída e a mensagem "Aluno inexistente" deve ser retornada para o usuário.</li><li>Apenas um diretor poderá editar turmas.</li><li>Na edição de uma turma, podem ser alterados os seguintes atributos: nome da turma e turno da turma. Além disso, alunos podem ser inseridos, seguindo as condições do critério acima, e removidos da turma, também seguindo as condições do critério acima.</li><li>Quando um aluno estiver inserido em uma turma, a mesma deve aparecer como um atributo do perfil do aluno.</li><li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.

**Total**: XX pontos


## Pareamento

<p align = "justify"> O pareamento é baseado no quadro de conhecimentos. </p>


<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/pareamentos1.png">


## Presença

Aluno | Presente 
:-----: | :--------:
André Filho | :x: 
Emanoel França | :white_check_mark: 
Filipe Barcelos | :white_check_mark: 
Guilherme Araújo | :white_check_mark: 
Igor Sousa | :white_check_mark: 
Leonardo Oliveira | :white_check_mark: 
Lucas Mattioli | :white_check_mark:
Matheus Batista | :white_check_mark: 
Matheus Pimenta | :x: 
Naiara Andrade | :white_check_mark: 
Victor Hugo Mota | :white_check_mark:
Vinicius Carvalho | :white_check_mark: 
