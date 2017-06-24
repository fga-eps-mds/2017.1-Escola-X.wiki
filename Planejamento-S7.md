# Planejamento da Sprint

* [Resumo]()    
   * [Reunião]()    
   * [Papéis]()    
   * [Backlog]()    
   * [Pareamento]()    
   * [Presença]()    

## Sprint 07


## Reunião

<p align = "justify"><b>Data</b>: 10/06</p>
<p align = "justify"><b>Local</b>: Reunião online</p>
<p align = "justify"><b>Horário</b>: 14:00 às 16:00 hrs</p>
<p align = "justify"><b>Descrição</b>: Por motivos de a reunião não poder ser presencial e muitos membros não poderem participar, a reunião foi online.</p>

## Papéis

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/papeisS7.jpg">


## Backlog

| **ID** | **História** | **Pontuação** | **Responsáveis** | Status|
| ------ | ------------ | :---: | ---------------- | :---: |
| **US23** | Eu como diretor desejo ter a opção de gerar um relatório em CSV para visualizar informações dos alunos.  | 3 | Naiara e Vinícius |  **Débito - S6** |        
| **US24** | Eu como sistema android de mensagens desejo enviar uma sms em tempo real assim que for adicionada uma nova notificação em geral, advertência ou suspensão para que o responsável possa estar ciente dos acontecimentos no colégio. | 13 | Victor e Figueiredo |  **Débito - S6** |                              
| **TS15** | Eu como desenvolvedor desejo integrar o sistema que utiliza o leitor de código de barras na aplicação web para realizar o controle dos alunos. | 8 |  Leonardo e Emanoel |  **Nova** |  
| **TS16** | Eu como desenvolvedor desejo implementar uma API para alimentar a aplicação android com os dados do banco web | 13 |  Batista e Igor |  **Nova** |
| **US25** | Eu como diretor desejo alterar minhas informações para manter os dados do sistema atualizados.  | 3 |  André e Filipe |  **Nova** |
| **TS17** | Eu como desenvolvedor alterar os layouts do sistema web para atender os critérios do cliente.  | 5 |  Guilherme e Mattioli |  **Nova** |
  

### Critérios de Aceitação das Histórias de Usuário

|ID   | Critérios de Aceitação |
|:---:|------------------------|
| **US23** | <ul><li>Cobertura de teste maior que 93%.</li><li>Relátorio deve conter nome do aluno.</li> <li>Matrícula do aluno.</li><li>Relátorio deve conter ano e turma do aluno.</li><li>Relátorio deve conter matérias do aluno.</li><li>Relátorio deve conter notas do aluno (1, 2 , 3 , 4 semestre e nota final).</li><li>Relátorio deve conter status (aprovado ou reprovado).</li><li>Relátorio deve conter número de faltas no período.</li><li>Relátorio deve conter número de advertências.</li><li>Relátorio deve conter número de suspensões.</li><li>Relátorio deve conter data do dia em que o relatório foi gerado.</li> </ul> |        
| **US24** | <ul><li>Cobertura de teste maior que 93%.</li><li>Mensagem deve ser enviada para o número do responsável do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>Mensagem deve conter o nome do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>Mensagem deve conter o tipo (NOTIFICAÇÃO GERAL, SUSPENSÃO OU ADVERTÊNCIA).</li><li>Em caso de suspensão deve conter a quantidade de dias de suspensão.</li><li>Em caso de advertência ou suspensão deve conter o motivo do ocorrido.</li><li>Em caso de notificação geral deve ser enviado o conteúdo da notificação (motivo de ocorrência).</li><li>Mensagem deve conter a data do dia que foi enviado.</li><li>Ao enviar a mensagem deve aparecer uma confirmação na tela do usuário avisando se foi ou não enviada.</li><li>O sistema deve receber dados do mesmo banco da aplicação web </li></ul> |
| **TS15** | <ul><li>Cobertura de testes deve permanecer maior ou igual a 93%.</li><li>Deve criar um campo para inserir o código de barras na página de criação e alteração do aluno.</li><li>Criar uma página que aguarde a entrada de dados via leitor de código de barras.</li><li>Somente o usuário com permissão de Diretor deve ter acesso a página citada no tópico anterior.</li><li>Ao passar o código de barras no leitor o nome e a foto do aluno relacionado deve ser mostrado na tela até que outro dado seja inserido.</li><li>As faltas devem sem computadas caso o aluno não passe a carteirinha no dia em questão.</li><li>Os dados devem ser salvos do banco da aplicação web.</li></ul>|  
| **TS16** | <ul><li>O sistema deve prover os dados necessários para a aplicação android.</li></ul>|
| **US25** |<ul><li>Cobertura de testes deve permanecer maior ou igual a 93%.</li><li>Deve existir uma página para visualizar os dados do diretor.</li><li>Deve existir uma página para alterar os dados do diretor.</li><li>Somente o diretor pode ter acesso a suas informações.</li><li>Somente o diretor pode alterar suas informações.</li></ul> |  
| **TS17** |<ul><li>No index de turmas devem existir filtros de turno e série.</li><li>Ao acessar o sistema o usuário deve conseguir se identificar.</li><li>Ao acessar o sistema o diretor deve redirecionado a uma página de opções.</li><li>O diretor **não** deve ser redirecionado para uma página com todos os usuários cadastrados.</li></ul> |         

**Total**: 45 pontos


## Pareamento



<p align = "justify"> </p>

## Presença  

Aluno | Presente 
:-----: | :--------:
André Filho | :white_check_mark:
Emanoel França | :white_check_mark:
Filipe Barcelos | :white_check_mark:
Guilherme Araújo | :white_check_mark:
Igor Sousa | :x:
Leonardo Oliveira | :white_check_mark:
Lucas Mattioli | :white_check_mark:
Matheus Batista | :white_check_mark:
Matheus Pimenta | :white_check_mark:
Naiara Andrade | :x:
Victor Hugo Mota | :x:
Vinicius Carvalho | :white_check_mark:
