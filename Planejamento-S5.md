# Planejamento da Sprint

* [Resumo]()    
   * [Reunião]()    
   * [Papéis]()    
   * [Backlog]()    
   * [Pareamento]()    
   * [Presença]()    

## Sprint 05


## Reunião

<p align = "justify"><b>Data</b>: 27/05
<p align = "justify"><b>Local</b>: Casa da Naiara - Gama
<p align = "justify"><b>Horário</b>: 14h00 às 18h00
<p align = "justify"><b>Descrição</b>: </p>

## Papéis

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/papeisS5.jpg">

## Backlog

| **ID** | **História** | **Pontuação** | **Responsáveis** | Status|
| ------ | ------------ | :---: | ---------------- | :---: |
|**US09**| Eu como professor desejo visualizar as notas dos alunos dos quais leciono. | 3 | Victor e Lucas  | **Nova** 
|**US15**| Eu como secretário desejo registrar nota à alunos para ter controle das notas dos mesmos. | 13 | Filipe e Batista   | **Débito - S3**
|**US21**| Eu como responsável desejo receber um SMS com a hora que meu(s) filho(s) entrar(em) e sair(em) da escola para maior controle da vida acadêmica e por questões de segurança. | 8 | Igor e Vinicius | **Débito - S4** 
|**US22**| Eu como responsável desejo gerar um relatório das informações acadêmicas do(s) meu(s) filho(s) para maior controle de sua vida acadêmica. | 13  | André e Naiara | **Nova**
|**TS03**| Eu como desenvolvedor desejo mostrar um feedback para que seja mais visível os erros e sucessos na realização de ações. | 1 | Igor e Vinícius  | **Nova**
|**TS09**| Eu como desenvolvedor desejo converter testes automatizados sobre a aplicação para que possa assim cumprir os critérios de aceitação de forma visual e garantir a qualidade do sistema para o usuário. | 8 | Emanoel e Figueiredo  | **Débito - S4**
|**TS10**| Eu como desenvolvedor desejo refinar as permissões do aplicativo para que as informações sejam mostradas apenas às pessoas competentes. | 3 | Guilherme e Leonardo  |**Nova**


### Critérios de Aceitação das Histórias de Usuário

|ID   | Critérios de Aceitação |
|:---:|------------------------|
|**US09**|<ul> <li>Apenas o professor daquela turma poderá visualizar as notas referentes à disciplina que leciona.</li> <li>As notas devem ser mostradas dentro de uma tabela. Essa fará a relação do aluno, que terá seu nome e matrícula, e do bimestre associado.</li> <li>Como um mesmo professor pode dar aula para diversas turmas, deverá haver um botão contendo todas as turmas que o mesmo leciona, para que ele possa escolher a turma que fará a visualização das notas.</li> <li>Mesmo dando aula para a mesma turma, um professor não poderá visualizar as notas de outro professor daquela turma.</li> <li>Os cenários dos testes de aceitação automatizado referentes à estória devem estar feitos. </li> <li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.</li> </ul>|
|**US22**| <ul> <li>Apenas os responsáveis poderão gerar os relatórios referentes ao seu(s) filho(s).</li> <li> Na página de cada filho deve haver um botão chamado <b>Gerar Relatório</b> que, ao ser clicado, deve redirecionar o responsável à uma página que terá o relatório apenas daquele filho.</li> <li>Os relatórios deverão ter a relação de todas as notas de todos os bimestres do aluno, além de suas faltas, advertências e suspensões.</li> <li>Se alguma nota/advertência/suspensão/falta for adicionado, a próxima vez que o relatório for gerado ele deverá está atualizado com as últimas informações inseridas no sistema.</li> <li>Os cenários dos testes de aceitação automatizado referentes à estória devem estar feitos. </li> <li>A cobertura de teste para a união dos arquivos/métodos/classes referentes a essa estória deve ser maior ou igual a 90%.</li> </ul> |
|**TS03**  | <ul> <li>Após todas as criações, edições, exclusões, resultados de buscas e erros um <i>Feedback</i> relacionado deve ser mostrado para o usuário.</li> <li>Caso seja necessário ajustar todas as mensagens para que as mesmas não fiquem atrás de outros elementos gráficos da tela.</li> <li>Deve ser usado o elemento <i>Flash</i> para mostrar as mensagens.</li> <li>As cores usadas devem ser: <b>Vermelho: </b>para erros e exclusões, <b>Amarelo: </b>para edições feitas e caso a busca feita não retorne nada e <b>Verde: </b> caso a criação seja bem sucedida. </li> <li>As mensagens devem ficar na tela apenas uma vez, ou seja, após o primeiro clique o <i>Feedback</i> deve desaparecer. </li> <li>Ajustar os testes unitários para que o mesmo não fique abaixo de 90% de cobertura.</li> </ul>  |
|**TS10**| <ul> <li>As permissões dos diversos tipos de usuário devem estar coerentes, ou seja, as informações que o diretor tem acesso <b>apenas</b> o diretor poderá visualizar, as informações do professor <b>apenas</b> o professor e assim para todos os tipos de usuários.</li> <li>Não deve ser possível o acesso de páginas perante a introdução de <i>URL's</i> específicas. Exemplo, se for colocado a <i>URL</i> para visualizar as informações do aluno de <b><i>ID</i></b> <b>1</b>, somente será permitido seu acesso se o usuário logado tiver as permissões necessárias.</li> <li>Se o usuário estiver logado como <i>Responsável</i> ele poderá ver somente as informações dele mesmo e de seu(s) filho(s) e de mais nenhum outro aluno/responsável.</li> <li>Se o usuário estiver logado como <i>Aluno</i> ele poderá ver somente as informações dele mesmo e de seu responsável e de mais nenhum outro aluno/responsável.</li> <li>Se necessário, após as devidas mudanças adequar os testes unitários e os testes de aceitação para que a cobertura de testes não abaixe.</li> </ul> |


**Total**:  pontos


## Pareamento

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/Pareamento4.jpg">

<p align = "justify"> </p>

## Presença  

Aluno | Presente 
:-----: | :--------:
André Filho | :white_check_mark:   
Emanoel França | :white_check_mark: 
Filipe Barcelos | :white_check_mark:  
Guilherme Araújo | :x:  
Igor Sousa | :white_check_mark: 
Leonardo Oliveira | :white_check_mark: 
Lucas Mattioli | :white_check_mark:
Matheus Batista | :white_check_mark: 
Matheus Pimenta | :white_check_mark:  
Naiara Andrade | :white_check_mark: 
Victor Hugo Mota | :white_check_mark:
Vinicius Carvalho | :white_check_mark: 
