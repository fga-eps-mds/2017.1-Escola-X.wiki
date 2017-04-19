### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 14/04/2017 | 0.1 | Elaboração Inicial | Naiara Andrade |
| 15/04/2017 | 1.0 | Finalização do Documento | Naiara Andrade, Matheus Figueiredo, Victor Hugo, Lucas Mattioli, Leonardo Arthur |    
|15/04/2017 | 1.1 | Revisão do documento | Leonardo Arthur |    
|19/04/2017 | 2.0 | Tópico 4, Finalização do Documento | Naiara Andrade e Lucas Mattioli |    


## Sumário

1. [Processos de Qualidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#1-processos-de-qualidade)    
  1.1. [Qualidade dos artefatos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#11-qualidade-dos-artefatos)    
  1.2. [Qualidade do código](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#12-qualidade-do-c%C3%B3digo)  
2. [Custo da Qualidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#2-custo-da-qualidade)    
  2.1. [Release 1](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#21-release-1)    
  2.2. [Release 2](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#22-release-2)    
3. [Benchmarking](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#3-benchmarking)    
4. [GQM](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#4-gqm)     
5. [Ferramentas](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#5-ferramentas)    
  5.1. [CodeClimate](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#51-codeclimate)   
  5.2. [Travis CI](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#52-travis)   
  5.3. [Coveralls](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#53-coveralls)   
  5.4. [Cucumber](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#54-cucumber)   
6. [Monitoramento e Controle](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#6-monitoramento-e-controle)    
  6.1. [Periodicidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#61-periodicidade)    
  6.2. [Responsáveis](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#62-respons%C3%A1veis)    
7. [Referência Bibliográfica](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#7-refer%C3%AAncia-bibliogr%C3%A1fica)    


# 1. Processos de Qualidade

<p align = "justify"> O ciclo PDCA será utilizado durante todo o projeto e tem por objetivo da melhoria contínua  das etapas dos processos, visando a qualidade dos resultados obtidos. Resultados que serão periodicamente comparados as <i>baselines</i> dos artefatos e as métricas estipuladas de um software de qualidade.</p>

## 1.1. Qualidade dos artefatos

<p align = "justify"> Para o processo de qualidade dos artefatos é sequenciada as atividades a seguir, sabendo que o ciclo PDCA se encontra presente em uma ou mais atividades. </p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/processoartefato.PNG">

<p align = "justify"> <b>Confeccionar artefatos</b>: Essa atividade engloba o planejamento e a elaboração dos artefatos (Planejar e Fazer). Os planos da gerência (GPP) para condução do projeto e os artefatos do time de desenvolvimento (MDS).
<p align = "justify"> <b>Revisar artefatos</b>: Essa atividade consiste em Checar se os artefatos estão em conformidade. Caso estejam, como é mostrado na imagem o fluxo principal, o artefato é concluído. Caso contrário, é apontado os erros ou pontos de melhoria.
<p align = "justify"> <b>Corrigir artefatos</b>: Essa atividade que pode acontecer simultaneamente com <i>propor melhorias</i> e consiste na correção dos artefatos, é a ação do PDCA. Seguindo, após a correção dos artefatos o processo retorna a <i>revisão dos artefatos</i> até que atingir a qualidade esperada.
<p align = "justify"> <b>Propor melhorias</b>: Atividade que pode acontecer simultaneamente com <i>corrigir artefatos</i>, consiste em propor melhorias caso a qualidade ainda não tenha sido alcançada. Após a proposta, nesse fluxo alternativo, o processo retorna as atividades do início: confeccionar artefatos até que se tenha o artefato concluído.

## 1.2. Qualidade do código

<p align = "justify"> Para o processo de qualidade do código é sequenciada as atividades a seguir, sabendo que o ciclo PDCA se encontra presente em uma ou mais atividades. </p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/processocodigofinal.PNG">

<p align = "justify"> <b>Definir métricas</b>: Como parte do Planejar, essa atividade engloba os dados que serão coletados e as métricas que serão analisadas no código.
<p align = "justify"> <b>Coletar dados</b>: Após a confecção do código é realizado a coleta dos dados anteriormente definidos. Essa atividade faz parte do Fazer.
<p align = "justify"> <b>Interpretar dados</b>: Essa atividade consiste em interpretar os dados coletados.
<p align = "justify"> <b>Analisar resultados das medições</b>: Essa atividade consiste em analisar os dados coletados, inferindo resultados. Caso a análise das medições estejam em conformidade com o planejado e obter a qualidade o software é concluído no fluxo principal. Caso contrário, será <i>revisado o código</i>.
<p align = "justify"> <b>Revisar código</b>: Essa atividade consiste em Checar e revisar o código para saber que Ação tomar.
<p align = "justify"> <b>Refatorar código</b>: Podendo ocorrer simultaneamente com a <i>proposta de melhorias</i> após a revisão do código, a refatoração de código é uma opção para se obter a qualidade do software. O processo retorna a atividade de <i>coleta de dados</i> e segue até se concluir o fluxo principal.
<p align = "justify"> <b>Propor melhorias</b>: Podendo ocorrer simultaneamente com <i>refatorar código</i> a atividade de propor melhorias é uma proposta para que se alcance a qualidade planejada.


# 2. Custo da Qualidade

## 2.1. Release 1

<table>
  <tr>
    <th colspan="3">Custo de Conformidade</th>
  </tr>
 <tr>
    <th colspan="3">Prevenção de Custos</th>
  </tr>
 <tr>
    <th></th>
    <th>Horas Gastas</th>
    <th>Valor<br></th>
  </tr>
 <tr>
    <th>Treinamento</th>
    <td align = "center"> 30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
 <tr>
    <th>Ambiente</th>
    <td align = "center">30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
 <tr>
    <th>Equipamento</th>
    <td align = "center"> 30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
 <tr>
    <th>Documentação</th>
    <td align = "center"> 30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
 <tr>
    <th>Desenvolvimento</th>
    <td align = "center"> 30 h</td>
    <td align = "center"> 500,00 <br></td>
  </tr>
 <tr>
    <th>Valor </th>
    <td align = "center"> 300 h</td>
    <td align = "center"> 5000,00 <br></td>
  </tr>
 <tr>
    <th colspan="3"></th>
  </tr>
 <tr>
    <th colspan="3">Custos de Avaliação</th>
  </tr>
 <tr>
    <th>Testes</th>
    <td align = "center"> 30 h</td>
    <td align = "center"> 500,00 <br></td>
  </tr>
 <tr>
    <th>Inspeção</th>
    <td align = "center"> 30 h</td>
    <td align = "center"> 500,00 <br></td>
  </tr>
 <tr>
    <th>Valor </th>
    <td align = "center"> 300 h</td>
    <td align = "center"> 5000,00 <br></td>
  </tr> 
</table>

Dinheiro gasto durante o projeto <b>para evitar falhas</b>

<table>
  <tr>
    <th colspan="3">Custo da falta de Conformidade</th>
  </tr>
 <tr>
    <th colspan="3">Custos de falha interna</th>
  </tr>
 <tr>
    <th></th>
    <th>Horas Gastas</th>
    <th>Valor<br></th>
  </tr>
 <tr>
    <th>Refatoração</th>
    <td align = "center"> 30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
 <tr>
    <th>Valor</th>
    <td align = "center">30 h</th>
    <td align = "center"> 500,00 <br></th>
  </tr>
</table>

Dinheiro gasto durante e após o projeto <b>devido a falhas</b>

## 2.2. Release 2


# 3. Benchmarking

<p align = "justify"> Partindo da técnica de benchmarking para uma maior agregação do grupo, para que entenda as boas práticas realizadas por outros projetos da disciplina, seus erros cometidos e as ferramentas utilizadas. Os projetos que foram utilizados nessa técnica foram a <a href="https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki">Missão Nascente</a>, <a href="https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki">WikiLegis</a> e <a href="https://github.com/fga-gpp-mds/2016.2-Owla/wiki">Owla</a>. 

<p align = "justify"> Foram realizadas pesquisas pela equipe de GPP para saber quais serviços e ferramentas se adequariam ao projeto e que atendesse a tecnologia utilizada. Por ter sido o primeiro contato da equipe com a tecnologia também foi buscado conselhos e opiniões de professores da Universidade da Brasília, coaches e alunos que entendem do assunto. </p>

<p align = "justify"> Algumas das informações obtidas foram: </p>

* Utilização de GQM para justificar a escolha das métricas;
* A ferramenta de cobertura de teste CodeClimate;

# 4. GQM

## 4.1. Objetivos

| Analisar | código produzido  | 
| :---: | :---: |  
| Com o propósito de | melhorar |
| Com respeito a | manutenibilidade do software |
| Sob o ponto de vista da | equipe do projeto |
| No contexto | projeto Escola X | 

| Analisar | produto  | 
| :---: | :---: |  
| Com o propósito de | entender e melhorar |
| Com respeito a | confiabilidade do sistema  |
| Sob o ponto de vista da | equipe do projeto |
| No contexto | projeto Escola X | 

## 4.2. Questões

| **Foco da Qualidade** | **Fatores de Variação**  | 
| :---: | :---: |  
| Q1. O quão fácil é diagnosticar eventuais problemas e identificar as causas das falhas? <br/> Q2. Qual a capacidade de se testar sistema modificado?  <br/> Q3. O produto se mantém no nível de desempenho nas condições estabelecidas?   | - Aumentar consideravelmente a quantidade de usuários do sistema. <br/> - Aumentar consideravelmente a quantidade de usuários usando o sistema simultaneamente. <br/> - Sistema estar sempre se modificando muito rápido ao passo que haja tempo para terminar de rodar os teste. <br/> - O sistema ser escrito de um modo muito complexo e confuso. |
| **Hipóteses de Baselines** | **Impacto na Hipótese de Baselines**  |
| Q1.1. Alta coesão <br/>Q1.2. Baixo acoplamento  <br/> Q2.1. Complexidade ciclomática (0-3 MEZURO)  <br/>Q3.1 Release 1: Cobertura de teste > 30% e Release 2: Cobertura de teste > 90%   | - Cobertura de teste na Release 1 não alcançar 30% aumenta tempo gasto em testes para a Release2. <br/> - Falta de conhecimento do time de GPP em ruby on rails pode atrapalhar na coesão, acoplamento <br/> - Falta de conhecimento em teste no ruby on rails pode dificultar a realização dos testes e aumentar o tempo gasto em testes. |

| **Foco da Qualidade** | **Fatores de Variação**  | 
| :---: | :---: |  
| <br/> Q3. O produto se mantém no nível de desempenho nas condições estabelecidas?   | melhorar |
| **Hipóteses de Baselines** | **Impacto na Hipótese de Baselines**  |
| <br/>Q3.1 Release 1: Cobertura de teste > 30% e Release 2: Cobertura de teste > 90%   | melhorar |


## 4.3. Métricas

| Métrica | M1.1.1 - Tamanho de Classe  | 
| :---: | :---: |  
| **Objetivo da medição** | Garantir que a coesão do código esteja boa |
| **Fórmula** | Total de linhas da classe |
| **Escala da medição** | Ordinal |
| **Coleta** | <b>Responsável:</b> Lucas Mattioli <br/> <b>Periodicidade ou Evento:</b> <br/><i>Release 1:</i> Após a finalização dos casos de usos <br/><i>Release 2:</i> Ao final de cada sprint <br/> <b>Ferramenta:</b> Code Climate/Rubocop <br/> <b>Armazenamento:</b> Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. | 
| **Análise** | <b>Responsável:</b> Matheus Figueiredo <br/> <b>Procedimentos:</b> Verificar se o limite estipulado foi ultrapassado. Se sim, providenciar refatoração da classe | 
| **Meta** | O número máximo de linhas de uma classe recomendado pelo Rubocop é 100. Logo, uma dada classe será considerada boa em relação a essa métrica caso seu tamanho não ultrapasse 100.| 

| Métrica | M1.2.1 - ABC Metric  | 
| :---: | :---: |  
| **Objetivo da medição** | Garantir que o número de atribuições, condicionais e <i>branches</i> de métodos não sejam elevados, garantindo, então, um menor acoplamento de código ([fonte](http://www.softwarerenovation.com/ABCMetric.pdf)). A ferramenta Rubocop adaptou tal métrica para códigos Ruby. |
| **Fórmula** | <img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/abc_metric.png"  width="500"> <br/> sendo A o número de atribuições em um método, B o número de <i>branches</i> e C o número de condicionais. |
| **Escala da medição** | Racional |
| **Coleta** | <b>Responsável:</b> Lucas Mattioli <br/> <b>Periodicidade ou Evento:</b> <br/><i>Release 1:</i> Após a finalização dos casos de usos <br/><i>Release 2:</i> Ao final de cada sprint <br/> <b>Ferramenta:</b> Code Climate/Rubocop <br/> <b>Armazenamento:</b> Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. | 
| **Análise** | <b>Responsável:</b> Matheus Figueiredo <br/> <b>Procedimentos:</b> Verificar se o limite estipulado foi ultrapassado. Se sim, providenciar a redução de atribuições, condicionais ou <i>branches</i> dos métodos identificados até que o valor da métrica seja menor ou igual ao valor estipulado. | 
|**Meta** | O valor máximo da ABC <i>Metric</i> recomendado pela ferramenta Rubocop é 15.0. Logo, um método será considerado bom em relação a essa métrica caso seu valor ABC não ultrapasse 15.0. | 

| Métrica | M2.1.1 - Complexidade Ciclomática  | 
| :---: | :---: |  
| **Objetivo da medição** | Garantir que a testabilidade ([fonte](http://www.mccabe.com/pdf/mccabe-nist235r.pdf)) e a coesão ([fonte](http://thescipub.com/PDF/jcssp.2005.137.144.pdf)) do <i>software</i> estejam boas |
| **Fórmula** | M = E - N + 2P, onde M é a complexidade ciclomática, E é o número de arestas do digrafo de fluxo de controle, N é o número de nós do digrafo e P é a quantidade de componentes fortemente conectados no digrafo |
| **Escala da medição** | Nominal |
| **Coleta** | <b>Responsável:</b> Lucas Mattioli <br/> <b>Periodicidade ou Evento:</b> <br/><i>Release 1:</i> Após a finalização dos casos de usos <br/><i>Release 2:</i> Ao final de cada sprint <br/> Ferramenta: Code Climate/Rubocop <br/> <b>Armazenamento:</b> Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. | 
| **Análise** | <b>Responsável:</b> Matheus Figueiredo <br/> <b>Procedimentos:</b> Analisar os pontos do código em que a complexidade está alta e agir para que tais pontos sejam refatorados. | 
| **Meta** | Baseando-se nos [limites](http://mezuro.org/pt/kalibro_configurations/1/metric_configurations/2) da ferramenta Mezuro:<br/> Excelente - [0, 3) <br/> Bom - [3, 5) <br/> Regular - [5, 7) <br/> Ruim - [7, INF)| 

| Métrica | M3.1.1 - Cobertura de teste  | 
| :---: | :---: |  
| **Objetivo da medição** | Garantir que produto mantenha no nível de desempenho nas condições estabelecidas |
| **Fórmula** | Cobertura = Linhas testadas/Total de linhas de código |
| **Escala da medição** | Racional |
| **Coleta** | <b>Responsável:</b> Lucas Mattioli <br/> Periodicidade ou Evento: <br/><i>Release 1:</i> Após a finalização dos casos de usos <br/><i>Release 2:</i> Ao final de cada sprint <br/> <b>Ferramenta:</b> Coveralls <br/> Armazenamento: Os dados ficarão armazenados em planilha excel disponível no google drive do projeto para consultas futuras e cruzamento de dados. | 
| **Análise** | <b>Responsável:</b> Matheus Figueiredo <br/> <b>Procedimentos:</b> Fazer um histórico de porcentagem de testes das histórias e buscar entender padrões e causas de desvio da meta. | 
| **Meta** | <i>Release 01:</i> <br/> Esperado: > 30% <br/> <i>Release 02:</i> <br/> Esperado > 90% | 


# 5. Ferramentas

**Logo** |  **Ferramenta**  |                           **Propósito**                               |
:----:|:----------------:|:---------------------------------------------------------------------:|
<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/codeclimate.png"  width="50">| _CodeClimate_        | Realiza coleta de métricas                                 | 
<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/rubocop-logo.png"  width="80">| _Rubocop_        | Realiza coleta de métricas                                 | 
<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/travis.png"  width="50">| _Travis CI_           | Realiza integração contínua            | 
<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/coveralls.png"  width="90">| _Coveralls_    | Realiza cobertura de teste           | 
<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/cucumber.png"  width="50">| _Cucumber_ | Realiza testes de aceitação automatizados             | 


## 5.1. CodeClimate

<p align = "justify"> O CodeClimate é a ferramenta utilizada para análise estática de código e coleta de métricas. O CodeClimate conta com o suporte de várias engines (plugins), que, basicamente, são ferramentas desacopladas desenvolvidas pelo próprio time do CodeClimate e por usuários externos. Esses plugins podem ser facilmente acoplados e desacoplados da aplicação do projeto por meio do arquivo de configuração <b>.codeclimate.yml</b>.</p>

<p align = "justify"> A principal engine do CodeClimate utilizada no projeto é a <b>Rubocop</b>. Esta faz análise de atributos como complexidade ciclomática, tamanho de métodos, tamanho de blocos e tamanho de classes.

## 5.2. Travis CI

<p align = "justify">A ferramenta <b>Travis CI</b> é responsável por verificar se toda modificação feita em código gera uma <i>build</i> funcional. Isto é, a cada <i>commit</i>, são verificados erros de sintaxe, erros de configuração, falha nos testes etc. Caso nada disso aconteça, a <i>build</i> é dita como "aceita" e o desenvolvedor tem o indicativo de que a sua alteração está, provavelmente, correta.</p>

## 5.3. Coveralls

<p align = "justify"> Para este projeto, a ferramenta <b>Coveralls</b> será utilizada para fazer a cobertura de testes. Com o auxílio do <b>Travis CI</b>, o <b>Coveralls</b> indica, em porcentagem, a quantidade de linhas testadas para cada arquivo do projeto, além da cobertura de testes geral do projeto.</p>

## 5.4. Cucumber

<p align = "justify"><b>Cucumber</b> é uma ferramenta que permite times de desenvolvimento descrever, em texto, como o <i>software</i> deve se comportar. O texto é escrito em uma linguagem de domínio específica e serve como documentação e instruções para os testes automatizados</p>

# 6. Monitoramento e Controle

## 6.1. Periodicidade

<p align = "justify"> O monitoramento e controle até a release 1 ocorrerá uma vez em caso do fluxo principal chegar até o fim sem nenhum erro, em caso de entrar em fluxos alternativos será realizado a melhoria de código e quantos monitoramentos e controle forem necessários até a data de entrega (19/04/17).    


<p align = "justify"> Na release 2 com a utilização de métodos ágeis, o monitoramento vai ocorrer uma vez por semana, ao final de cada sprint.

## 6.2. Responsáveis

<table>
  <tr>
    <th colspan="2"><h3>Qualidade dos artefatos</h3></th>
  </tr>
  <tr>
    <th>Atividade</th>
    <th>Responsáveis<br></th>
  </tr>
  <tr>
    <td rowspan="1"> Confeccionar artefato </td>
    <td>Todos os membros</td>
  </tr>
  <tr>
    <td rowspan="2"> Revisar artefato </td>
    <td>GPP</td>
  </tr>
  <tr>
    <td>Coaches</td>
  </tr>
  <tr>
    <td rowspan="1"> Corrigir artefato </td>
    <td>Membros que elaboraram artefato</td>
  </tr>
  <tr>
    <td rowspan="3"> Propor melhorias </td>
    <td>Todos os membros</td>
  </tr>
  <tr>
    <td>Coaches</td>
  </tr>
  <tr>
    <td>Professor</td>
  </tr>
<tr>
</tr>
  <tr>
    <th colspan="2"><h3> Qualidade de código</h3></th>
  </tr>
  <tr>
    <th>Atividade</th>
    <th>Responsáveis<br></th>
  </tr>
  <tr>
    <td rowspan="2"> Coletar dados </td>
    <td>Lucas Mattioli</td>
  </tr>
  <tr>
    <td>Victor Hugo</td>
  </tr>
  <tr>
    <td rowspan="2"> Interpretar dados </td>
    <td>Matheus Figueiredo</td>
  </tr>
  <tr>
    <td>Naiara Andrade</td>
  </tr>
  <tr>
    <td rowspan="2"> Analisar resultados das medições </td>
    <td>Matheus Figueiredo</td>
  </tr>
  <tr>
    <td>Naiara Andrade</td>
  </tr>
  <tr>
    <td rowspan="3"> Revisar código </td>
    <td>Leonardo Arthur</td>
  </tr>
  <tr>
    <td>Victor Hugo</td>
  </tr>
  <tr>
    <td>Membro de MDS que não participou da elaboração do código</td>
  </tr>
  <tr>
    <td rowspan="1"> Refatorar código </td>
    <td>Membro(s) MDS/GPP que elaborou o código</td>
  </tr>
  <tr>
    <td rowspan="1"> Propor melhorias </td>
    <td>Qualquer membro da equipe</td>
  </tr>
</table>



# 7. Referência Bibliográfica

* Disponível em <[https://blog.guilhermegarnier.com/2014/11/ferramentas-para-avaliacao-de-qualidade-de-codigo-ruby/](https://blog.guilhermegarnier.com/2014/11/ferramentas-para-avaliacao-de-qualidade-de-codigo-ruby/)>. Acesso em 15/04/2017

* Disponível em <[https://docs.codeclimate.com/v1.0/docs/list-of-engines](https://docs.codeclimate.com/v1.0/docs/list-of-engines)>. Acesso em 15/04/2017

* Disponível em <[http://www.mccabe.com/pdf/mccabe-nist235r.pdf](http://www.mccabe.com/pdf/mccabe-nist235r.pdf)>. Acesso em 18/04/2017

* Disponível em <[http://thescipub.com/PDF/jcssp.2005.137.144.pdf](http://thescipub.com/PDF/jcssp.2005.137.144.pdf)>. Acesso em 18/04/2017
