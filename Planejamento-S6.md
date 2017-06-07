# Planejamento da Sprint

* [Resumo]()    
   * [Reunião]()    
   * [Papéis]()    
   * [Backlog]()    
   * [Pareamento]()    
   * [Presença]()    

## Sprint 06


## Reunião

<p align = "justify"><b>Data</b>: 03 de junho</p>
<p align = "justify"><b>Local</b>: Casa do André - Taguatinga Norte</p>
<p align = "justify"><b>Horário</b>: 13:30 às 18h00</p>
<p align = "justify"><b>Descrição</b>: A reunião foi realizada em Taguatinga por conta da localização ser melhor para os integrantes que iriam participar da mesma.</p>

## Papéis

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/papeisS6.jpg">

## Backlog

| **ID** | **História** | **Pontuação** | **Responsáveis** | Status|
| ------ | ------------ | :---: | ---------------- | :---: |
| **US23** | Eu como diretor desejo ter a opção de gerar um relatório em excel para visualizar informações dos alunos.  | 3 | Leonardo e Vinícius |  **Nova** |        
| **US24** | Eu como sistema android de mensagens desejo enviar uma sms em tempo real assim que for adicionada uma nova notificação em geral, advertência ou suspensão para que o responsável possa estar ciente dos acontecimentos no colégio. | 13 | Emanoel e Victor |  **Nova** |         
| **TS11** | Eu como site escola x, aplicação de enviar sms e leitor do colégio desejo consumir informações do mesmo banco de dados. | 13 |  Igor e Naiara |  **Nova** |         
| **TS12** | Eu como sistema web escola x desejo ter banco de dados em produção, teste e desenvolvimento no post gre. | 5 |  Batista e Matioli |  **Nova** |        
| **TS13** | Eu como sistema desejo ter uma refatoração do layout do sistema web para que fique intuitivo para o usuário do sistema.  | 5 | André e Guilherme |  **Nova** |         
| **TS14** | Eu como sistema de mensagens desejo ter uma interface intuitiva para poder facilitar o uso do usuário.  | 5 | Figueiredo e Filipe | **Nova** |

### Critérios de Aceitação das Histórias de Usuário

|ID   | Critérios de Aceitação |
|:---:|------------------------|
| **US23** | <ul><li>cobertura de teste maior que 93%.</li><li>RELATÓRIO deve conter nome do aluno.</li> <li>matrícula do aluno.</li><li>RELATÓRIO deve conter ano e turma do aluno.</li><li>RELATÓRIO deve conter matérias do aluno.</li><li>RELATÓRIO deve conter notas do aluno (1, 2 , 3 , 4 semestre e nota final).</li><li>RELATÓRIO deve conter status (aprovado ou reprovado).</li><li>RELATÓRIO deve conter número de faltas no período.</li><li>RELATÓRIO deve conter número de advertências.</li><li>RELATÓRIO deve conter número de suspensões.</li><li>RELATÓRIO deve conter data do dia em que o relatório foi gerado.</li> </ul> |        
| **US24** | <ul><li>cobertura de teste maior que 93%.</li><li>mensagem deve ser enviada para o número do responsável do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>mensagem deve conter o nome do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>mensagem deve conter o tipo (NOTIFICAÇÃO GERAL, SUSPENSÃO OU ADVERTÊNCIA).</li><li>em caso de suspensão deve conter a quantidade de dias de suspensão.</li><li>em caso de advertência ou suspensão deve conter o motivo do ocorrido.</li><li>em caso de notificação geral deve ser enviado o conteúdo da notificação (motivo de ocorrência).</li><li>mensagem deve conter a data do dia que foi enviado.</li><li>ao enviar a mensagem deve aparecer uma confirmação na tela do usuário avisando se foi ou não enviada.</li></ul> |
| **TS11** | <ul><li>cobertura de teste maior que 93%.</li><li>toda alteração de um sistema no banco de dados deve ser refletida nos outros sistemas.</li><li>o banco de dados a ser utilizado pela aplicações deve ser o post gre.</li><li>todos os 3 sistemas devem ser capaz de retornar o mesmo resultado ao fazer a mesma busca.</li> </ul>  |        
| **TS12** | <ul><li>cobertura de teste maior que 93%.</li><li>testes devem continuar passando.</li><li>para inserir, deletar, buscar e alterar informações deve continuar funcionando após a troca do banco de dados.</li><li>todas as tabelas existentes e seeds existentes no sqlite 3 devem estar também no post gre.</li></ul> |        
| **TS13** | <ul><li>cobertura de teste maior que 93%.</li><li>botão de advertência deve ser vermelho.</li><li>botão de suspensão dever ser amarelo.</li><li>botões não podem ter cores iguais.</li><li>botões com bordas arredondadas.</li><li>alterar o formato das datas para o padrão brasileiro (ex: DD/MM/AAAA)</li><li>inserir bootstrap em botão de imagem</li><li>botão de criar matérias e disciplinas não deve ser visível para secretários.</li><li>inserir bootstrap em botão de sexo (masculino ou feminino).</li><li>corrigir rotas que não estiverem redirecionando para a página errada ou nenhuma página.</li><li>inserir imagem default para diretor (imagem de um X).</li><li>inserir bootstrap na nav bar para que a visão fique mais agradável aos olhos dos designers do grupo.</li><li>alterar ícone de matérias para um mais condizente com o nome (matérias).</li><li></li></ul> |        
| **TS14** | <ul><li>cobertura de teste maior que 90%.</li><li>botões com bordas arredondadas.</i><li>aviso de sucesso ou falha ao enviar a mensagem deve aparecer no celular que enviou contendo nome do aluno, tipo de notificação (suspensão, advertência ou avisos gerais).</li> </ul> |        

**Total**: 44 pontos


## Pareamento

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/Pareamento5.jpg">

<p align = "justify"> </p>

## Presença  

Aluno | Presente 
:-----: | :--------:
André Filho | :white_check_mark:   
Emanoel França | :x: 
Filipe Barcelos | :x:  
Guilherme Araújo | :white_check_mark:  
Igor Sousa | :x: 
Leonardo Oliveira | :white_check_mark: 
Lucas Mattioli | :white_check_mark:
Matheus Batista | :white_check_mark: 
Matheus Pimenta | :white_check_mark:  
Naiara Andrade | :x: 
Victor Hugo Mota | :white_check_mark:
Vinicius Carvalho | :x: 
