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

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/pareamentos1.jpeg">


## Backlog


 <p align = "justify"> As histórias técnicas planejadas para esta sprint estão listadas a seguir, de acordo com seus respectivos épicos:

* EP01 -

| **ID** | **História** | **Pontuação** | **Responsáveis** |
| ------ | ------------ | ------------- | ---------------- |
| US01   | Eu como corpo docente/diretor desejo registrar notificações para informar um dos responsáveis e os próprios alunos. | X | André e Lucas |
| US02   | Eu como diretor desejo manter os professores para melhor administração dos alunos. | 6 | Victor e Vinicius |
| US03   | Eu como diretor desejo manter secretários para melhor administração dos alunos e responsáveis. | 8 | Matheus Figueiredo e Igor |
| US04   | Eu como professor/diretor desejo realizar advertências para advertir os alunos. | 13 | Guilherme e Emanuel  |
| TS01   | Eu como desenvolvedor desejo refatorar o banco de dados para que seja possível o melhor entendimento sobre o mesmo,além de realizar a migração do banco de dados sqlite 3 para o postgresql. | 55 | Matheus Batista e Naiara |
| TS02   | Eu como desenvolvedor quero configurar e implantar o leitor de código de barras no meu sistema. | 34 | Leonardo e Felipe |

**Critérios de Aceitação das Histórias de Usuário**

**ID** | **Critérios de Aceitação**
------------|------------
**US01** | <ul><li>Somente o diretor e o corpo docente poderá registrar uma notificação.</li><li>Na parte superior de cada perfil, deverá existir o campo que permita registrar uma notificação.</li><li>Quando clicado neste campo de notificação, na próxima página deverá ser mostrado os campos que especifiquem o tipo da notificação (advertência,suspensão ou eventos escolares).</li><li>Toda notificação de advertência ou suspensão deve ser registrada com o nome do aluno, matrícula do mesmo e o motivo desta notificação.</li><li>Toda notificação realizada deve ser salva no perfil do aluno, para que o mesmo e seus responsáveis possam visualizar essas notificações.</li><li>Toda notificação quando realizada com sucesso, deverá mostrar uma mensagem alertando o responsável que realizou a ação de notificar sobre o sucesso desta notificação.</li><li>Toda notificação quando não realizada com sucesso, deverá ser mostrados os campos que impossibilitaram a realização da mesma.</li><li>Somente o diretor poderá registrar uma suspensão.</li><li>Nenhuma notificação poderá ser registrada com os campos de nome do aluno,matrícula e o responsável pela notificação em branco.</li><li>O diretor poderá editar advertências e suspensões, além de poder excluir-las.</li><li>O corpo docente poderá editar somente advertências, além de poder excluir-las.</li><li>As alterações de alteração e exclusão de advertências e suspensões devem ser atualizadas no perfil de cada estudante.</li><li>Toda notificação do tipo de eventos escolares deve ser enviada para todos os alunos e seus responsáveis.</li><li>Quando clicado para ver a notificação, deverá aparecer o nome do responsável pela notificação, a data e o motivo da notificação.</li></ul>
**US02** | <ul><li>Somente o diretor poderá registrar um(a) professor(a).</li><li>Na parte superior do perfil do diretor, deverá existir o campo que permita registrar um professor.</li><li>Para o registro do(a) professor(a), deverão ser cadastrados o nome do(a) professor(a),cpf,a data de admissão do(a) professor(a) na escola, o registro do(a) professor(a) na secretaria de educação, o login e a senha do(a) professor(a).</li><li>O diretor poderá também editar e excluir os professores.</li><li>Toda vez que o diretor realizar a ação de cadastrar um(a) professor(a) no banco de dados e essa ação ser realizada com sucesso no banco de dados, deverá ser mostrado uma mensagem de sucesso no cadastro. Ex: “O(A) Professor(a) ‘nome do(a) professor(a)’ foi cadastrado com sucesso”.</li><li>Toda vez que o diretor realizar a ação de atualização dos dados do(a) professor(a) e isso ser alterado no banco de dados, deverá ser mostrada uma mensagem de sucesso. Ex: “O(A) professor(a) ‘nome do(a) professor(a)’ teve seus dados atualizados com sucesso”.</li><li>Caso o diretor resolva excluir um(a) professor(a), deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Toda vez que o diretor realizar a ação de excluir um(a) professor(a) e essa ação ser realizada com sucesso no banco de dados, deverá ser mostrada uma mensagem de sucesso. Ex: “Professor(a) excluído com sucesso”.</li></ul>
**US03** | <ul><li>Somente o diretor poderá registrar um(a) secretário(a).</li><li>Na parte superior do perfil do diretor, deverá existir o campo que permita registrar um(a) secretário(a).</li><li>Para o registro do(a) secretário(a), deverão ser cadastrados o nome do professor,cpf, o login e a senha do(a) secretário(a).</li><li>O diretor poderá também editar e excluir os(as) secretários(as).</li><li>Toda vez que o diretor realizar a ação de cadastrar um(a) secretário(a) no banco de dados e essa ação ser realizada com sucesso no banco de dados, deverá ser mostrado uma mensagem de sucesso no cadastro. Ex: “O(A) Secretário(a) ‘nome do(a) secretário(a)’ foi cadastrado com sucesso”.</li><li>Toda vez que o diretor realizar a ação de atualização dos dados do(a) secretário(a) e isso ser alterado no banco de dados, deverá ser mostrada uma mensagem de sucesso. Ex: “O(A) secretário(a) ‘nome do professor(a)’ teve seus dados atualizados com sucesso”.</li><li>Caso o diretor resolva excluir um(a) secretário(a), deverá ser perguntado se ele realmente deseja continuar a fazer isso.</li><li>Toda vez que o diretor realizar a ação de excluir um(a) secretário(a) e essa ação ser realizada com sucesso no banco de dados, deverá ser mostrada uma mensagem de sucesso. Ex: “Secretário(a) excluído com sucesso”.</li></ul>
**US04** | <ul><li>Somente o diretor e os professores poderão realizar uma advertência.</li><li>Toda advertência deve ser registrada com o nome do aluno, matrícula do mesmo e o motivo desta advertência.</li><li>Toda advertência realizada deve ser salva no perfil do aluno, para que o mesmo e seus responsáveis possam visualizar essas notificações.</li><li>Toda advertência quando realizada com sucesso, deverá mostrar uma mensagem alertando o responsável que realizou a ação de notificar sobre o sucesso desta notificação.</li><li>Toda advertência quando não realizada com sucesso, deverá ser mostrados os campos que impossibilitaram a realização da mesma.</li><li>Toda advertência realizada com sucesso deverá ser salva no perfil dos alunos.</li><li>Nenhuma advertência poderá ser registrada com os campos de nome do aluno,matrícula e o responsável pela advertência em branco.</li><li>Quando clicado para ver a advertência, deverá aparecer o nome do responsável pela notificação, a data e o motivo da advertência.</li><li>Quando o aluno possuir 3 advertências, o diretor deve ser informado para que o mesmo seja suspenso.</li></ul>
**TS01** | <ul><li>Criar um banco de dados relacional que permita um melhor entendimento para todos os membros do grupo.</li><li>O banco de dados deverá ser do tipo postgresq para que o mesmo seja hospedado junto com a aplicação no servidor heroku.</li></ul>
**TS02** | <ul><li>Configurar o leitor de código de barras do CEM 01 do Gama para que seja possível realizar o processo de entrada e saída dos alunos.</li><ul>

**Total**: XX pontos


## Pareamento

<p align = "justify"> O pareamento é baseado no quadro de conhecimentos. </p>

~ img

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/pareamentos1.png">


## Presença


<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/presencas1.png">
