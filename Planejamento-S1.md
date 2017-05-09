# Planejamento da Sprint

[Resumo](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#sprint-01)    
[Reunião](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#reuni%C3%A3o)    
[Papéis](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#pap%C3%A9is)    
[Backlog](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#backlog)    
[Pareamento](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#pareamento)    
[Presença](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Planejamento-S1#presen%C3%A7a)    

## Sprint 01

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/s1.jpg" >


## Reunião

<p align = "justify"><b>Data</b>: 21/04
<p align = "justify"><b>Local</b>: Casa da Naiara
<p align = "justify"><b>Horário</b>: 14h00 às 22h00
<p align = "justify"><b>Descrição</b>: </p>

## Papéis

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/papeisS1.jpg">


## Backlog


 <p align = "justify"> As histórias técnicas planejadas para esta sprint estão listadas a seguir, de acordo com seus respectivos épicos:

* EP01 -

| **ID** | **História** | **Pontuação** | **Responsáveis** |
| ------ | ------------ | ------------- | ---------------- |
| **US016**   | Eu como funcionário da escola desejo registrar notificações para informar os responsáveis e os próprios alunos. | 13 | André e Lucas |
| **US04**   | Eu como diretor desejo manter os professores para melhor administração dos alunos. | 5 | Victor e Vinicius |
| **US05**   | Eu como diretor desejo manter secretários para melhor administração dos alunos e responsáveis. | 8 | Figueiredo e Igor |
| **US011**   | Eu como professor/diretor desejo registrar advertências para advertir os alunos. | 8 | Guilherme e Emanuel  |
| **TS01**   | Eu como desenvolvedor desejo refatorar o banco de dados para que seja possível o melhor entendimento sobre o mesmo. | 8 | Batista e Naiara |
| **TS06** | Eu como desenvolvedor quero realizar a migração do banco de dados sqlite 3 para o postgresql. | 1 | Batista e Naiara |
| **TS05** | Eu como desenvolvedor quero configurar o leitor de código de barras no meu sistema. | 21 | Leonardo e Felipe |

**Critérios de Aceitação das Histórias de Usuário**

**ID** | **Critérios de Aceitação**
------------|------------
**US016** | <ul><li>Somente o diretor e o corpo docente poderá registrar uma notificação.</li><li>Quando clicado neste campo de notificação, na próxima página deverá ser mostrado os campos que especifiquem o tipo da notificação (advertência,suspensão ou eventos escolares).</li><li>Somente o diretor poderá registrar uma suspensão.</li><li>Nenhuma notificação poderá ser registrada com os campos de nome do aluno,matrícula e o responsável pela notificação em branco.</li><li>O diretor poderá editar advertências e suspensões, além de poder excluir-las.</li><li>As alterações de alteração e exclusão de advertências e suspensões devem ser atualizadas no perfil de cada estudante.</li><li>Toda notificação do tipo de eventos escolares deve ser enviada para todos os alunos e seus responsáveis.</li><li>Quando clicado para ver a notificação, deverá aparecer o nome do responsável pela notificação, a data e o motivo da notificação.</li></ul>
**US04** | <ul><li>Somente o diretor poderá registrar um(a) professor(a).</li><li>Para o registro do(a) professor(a), deverão ser cadastrados o nome do(a) professor(a),cpf,a data de admissão do(a) professor(a) na escola, o registro do(a) professor(a) na secretaria de educação, o login e a senha do(a) professor(a).</li><li>O cpf tem que ser validado, baseado nas leis nacionais brasileiras.</li><li>Para o registro completo do professor, nenhum campo poderá ser deixado em branco.</li><li>Somente o diretor poderá também editar e excluir os professores.</li><li>Quando um professor for cadastrado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) Professor(a) ‘nome do(a) professor(a)’ foi cadastrado com sucesso”. </li><li>Quando um professor for editado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) professor(a) ‘nome do(a) professor(a)’ teve seus dados atualizados com sucesso”.</li><li>Quando o diretor resolver excluir um professor, deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Quando o diretor escolher que quer excluir um professor, e essa ação ser realizada com sucesso, deverá ser mostrada uma mensagem de sucesso. Ex: “Professor(a) excluído com sucesso” </li></ul>
**US05** | <ul><li>Somente o diretor poderá registrar um(a) secretário(a).</li><li>Para o registro do(a) secretário(a), deverão ser cadastrados o nome do secretário,cpf, o login e a senha do(a) secretário(a).</li><li>Para o registro completo do secretário, nenhum campo poderá ser deixado em branco.</li><li>O diretor poderá também editar e excluir os(as) secretários(as).</li><li>Quando um professor for cadastrado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) Secretário(a) ‘nome do(a) professor(a)’ foi cadastrado com sucesso”. </li><li>Quando um secretário for editado com sucesso, deverá aparecer uma mensagem de sucesso. Ex: “O(A) secretário(a) ‘nome do(a) secretário(a)’ teve seus dados atualizados com sucesso”.</li><li>Quando o diretor resolver excluir um secretário, deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Quando o diretor escolher que quer excluir um secretário, e essa ação ser realizada com sucesso, deverá ser mostrada uma mensagem de sucesso. Ex: “Secretário(a) excluído com sucesso” </li></ul>
**US011** | <ul><li>Somente o diretor e os professores poderão realizar uma advertência.</li><li>Toda advertência deve ser registrada com o nome do aluno, matrícula do mesmo e o motivo desta advertência.</li><li>Toda advertência realizada deve ser salva no perfil do aluno, para que o mesmo e seus responsáveis possam visualizar essas notificações.</li><li>Uma advertência para ser registrada com sucesso, deve possuir todos os campos preenchidos</li> Quando uma advertência for registrada com sucesso, deverá mostrar uma mensagem alertando o responsável que realizou a ação de notificar sobre o sucesso desta notificação.</li><li>Quando uma advertência não for realizada com sucesso, deverá ser mostrados os campos que impossibilitaram a realização da mesma.</li><li>Quando clicado para ver a advertência, deverá aparecer o nome do responsável pela notificação, a data e o motivo da advertência.</li><li>Quando o aluno possuir 3 advertências, o diretor deve ser informado para que o mesmo seja suspenso.</li></ul>
**TS01** | <ul><li>Criar um banco de dados relacional que permita um melhor entendimento para todos os membros do grupo.</li></ul>
**TS05** | <ul><li>Configurar o leitor de código de barras do CEM 01 do Gama para que seja possível realizar o processo de entrada e saída dos alunos.</li><ul>

**Total**: 64 pontos


## Pareamento

<p align = "justify"> O pareamento é baseado no quadro de conhecimentos. </p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/pareamentos1.png">


## Presença

Aluno | Presente 
:-----: | :--------:
André Filho | :white_check_mark: 
Emanoel França | :white_check_mark: 
Filipe Barcelos | :white_check_mark: 
Guilherme Araújo | :white_check_mark: 
Igor Sousa | :white_check_mark: 
Leonardo Oliveira | :white_check_mark: 
Lucas Mattioli | :white_check_mark:
Matheus Batista | :white_check_mark: 
Matheus Pimenta | :white_check_mark:
Naiara Andrade | :white_check_mark: 
Victor Hugo Mota | :white_check_mark:
Vinicius Carvalho | :white_check_mark: 
