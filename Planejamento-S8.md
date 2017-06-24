# Planejamento da Sprint

* [Resumo]()    
   * [Reunião]()    
   * [Papéis]()    
   * [Backlog]()    
   * [Pareamento]()    
   * [Presença]()    

## Sprint 08


## Reunião

<p align = "justify"><b>Data</b>: 17/06</p>
<p align = "justify"><b>Local</b>: Reunião online</p>
<p align = "justify"><b>Horário</b>: 14:00 às 16:00 hrs</p>

## Papéis

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/papeisS8.jpg">


## Backlog

| **ID** | **História** | **Pontuação** | **Responsáveis** | Status|
| ------ | ------------ | :---: | ---------------- | :---: |      
| **US24** | Eu como sistema android de mensagens desejo enviar uma sms em tempo real assim que for adicionada uma nova notificação em geral, advertência ou suspensão para que o responsável possa estar ciente dos acontecimentos no colégio. | 13 | Victor e Figueiredo |  **Débito - S6** |                              
| **TS08** | Eu como desenvolvedor desejo converter os dados dos alunos e do corpo docente para popular o banco de dados.  | 8 | André e Mattioli |  **Débito - S3** |
| **TS18** | Eu como desenvolvedor desejo alterar a forma como o login é feito para atender aos critérios do cliente | 8 | Batista e Naiara |  **Nova** |  
| **TS19** | Eu como desenvolvedor desejo refatorar os botões da aplicação para facilitar a navegabilidade. | 1 |  Emanoel e Leonardo  |  **Nova** |
| **TS20** | Eu como desenvolvedor desejo refatorar a opção de gerar um relatório em excel para visualizar informações dos alunos por turma.  | 5 | Guilherme e Vinícius |  **Nova** |
| **TS21** | Eu como desenvolvedor desejo refatorar testes automatizados sobre a aplicação para que possa assim cumprir os critérios de aceitação de forma visual e garantir a qualidade do sistema para o usuário. | 3 | Filipe e Igor |  **Nova** |

### Critérios de Aceitação das Histórias de Usuário

|ID   | Critérios de Aceitação |
|:---:|------------------------|    
| **US24** | <ul><li>Cobertura de teste maior que 93%.</li><li>Mensagem deve ser enviada para o número do responsável do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>Mensagem deve conter o nome do aluno que recebeu a notificação geral, suspensão ou advertência.</li><li>Mensagem deve conter o tipo (NOTIFICAÇÃO GERAL, SUSPENSÃO OU ADVERTÊNCIA).</li><li>Em caso de suspensão deve conter a quantidade de dias de suspensão.</li><li>Em caso de advertência ou suspensão deve conter o motivo do ocorrido.</li><li>Em caso de notificação geral deve ser enviado o conteúdo da notificação (motivo de ocorrência).</li><li>Mensagem deve conter a data do dia que foi enviado.</li><li>Ao enviar a mensagem deve aparecer uma confirmação na tela do usuário avisando se foi ou não enviada.</li><li>O sistema deve receber dados do mesmo banco da aplicação web </li></ul> |
| **TS08** | <ul><li>Os dados que estão em pdf devem ser convertidos para csv ou outra extensão que seja possível popular o banco.</li></ul>|  
| **TS18** | <ul><li>Para que o aluno acesse suas informações o login deve ser a <b>matrícula</b> e a senha a própria <b>matrícula</b>.</li><li>Para que o responsável acessar as informações dos seus respectivos filhos, o login deve ser o <b>primeiro nome</b> e o <b>último nome</b> minúsculos separados por um ponto (.) a senha 1234 e a inicial do primeiro e último nome em minúsculo.</li><li>Para que o secretário acessar as informações dos alunos, o login deve ser a <b>matrícula</b> e a senha o seu próprio <b>CPF</b>.</li><li>Para que o professor acessar as informações dos alunos, o login deve ser a <b>matrícula</b> e a senha o seu próprio <b>CPF</b>.</li><li>Apenas o diretor pode mudar a senha dos responsáveis, alunos e funcionários.</li></ul>|
| **TS19** |<ul><li>Eliminar o verbo "Dar" dos botões, alterar por exemplo "Dar advertência" para "Advertir".</li><li>Eliminar botões de "voltar".</li><li>Visualizar suspensões na página de aluno.</li></ul> |  
| **TS20** |<ul><li>Para gerar o relatório o diretor deve entrar na turma desejada e ter um botão com a opção de gerar o relatório daquela turma</li></ul> |         
| **TS21** |<ul><li>Os testes automatizados cumprir todos os critérios de aceitação que suas respectivas histórias pediram, de modo visual.</li><li>Os <i>scenarios</i> de cada história devem ser referenciados a cada feature já realizada.</li></ul> |

**Total**: 38 pontos


## Pareamento



<p align = "justify"> </p>

## Presença  

Aluno | Presente 
:-----: | :--------:
André Filho | :x: |
Emanoel França | :x: |
Filipe Barcelos | :white_check_mark: |
Guilherme Araújo | :white_check_mark: |
Igor Sousa | :x: |
Leonardo Oliveira |  :x: |
Lucas Mattioli |  :white_check_mark: |
Matheus Batista | :white_check_mark: |
Matheus Pimenta |   :x: |
Naiara Andrade |  :x: |
Victor Hugo Mota |  :x: |
Vinicius Carvalho | :x: |
