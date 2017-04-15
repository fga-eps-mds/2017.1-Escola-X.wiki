### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 14/04/2017 | 0.1 | Elaboração Inicial | Naiara Andrade |

## Sumário

1. [Processos de Qualidade]()    
  1.1. [Qualidade dos artefatos]()    
  1.2. [Qualidade do software]()  
2. [Custo da Qualidade]()    
  2.1. [Release 1]()    
  2.2. [Release 2]()    
3. [Benchmarking]()    
4. [GQM]()     
5. [Ferramentas]()
6. [Monitoramento e Controle]()    
  6.1. [Periodicidade]()    
  6.2. [Responsáveis]()


# 1. Processos de Qualidade

<p align = "justify"> O ciclo PDCA será utilizado durante todo o projeto e tem por objetivo da melhoria contínua  das etapas dos processos, visando a qualidade dos resultados obtidos. Resultados que serão periodicamente comparados as <i>baselines</i> dos artefatos e as métricas estipuladas de um software de qualidade.</p>

## 1.1. Qualidade dos artefatos

~~ img
Confeccionar artefatos>Revisar artefatos> ? Corrigir artefatos OU >Propor melhorias

## 1.2. Qualidade do software

Coletar dados>Interpretar dados de medição>Analisar resultados das medições> ? >Revisar código OU Refatorar código OU Propor melhorias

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

# 3. Benchmarking


# 4. GQM

| Analisar | dsadsa  | 
| :---: | :---: | 
| Analisar | 0.1 | 
| Com o propósito de | 0.2 |
| Com respeito a | 0.2 |
| Sob o ponto de vista de | 0.2 |
| No contexto de | 0.2 | 

# 5. Ferramentas

## 5.1 CodeClimate

<p align = "justify"> O CodeClimate é a ferramenta utilizada para análise estática de código e coleta de métricas. O CodeClimate conta com o suporte de várias engines (plugins), que, basicamente, são ferramentas desacopladas desenvolvidas pelo próprio time do CodeClimate e por usuários externos. Esses plugins podem ser facilmente acoplados e desacoplados da aplicação do projeto por meio do arquivo de configuração <b>.codeclimate.yml</b>.</p>

<p align = "justify"> As engines do CodeClimate utilizadas no projeto são <b>Rubocop</b> e <b>Reek</b>.
  1. A engine <b>Rubocop</b> faz análise de atributos como complexidade ciclomática, tamanho de métodos, tamanho de módulos e tamanho de classes;
    * Complexidade Ciclomática
    * Tamanho de Métodos
    * Tamanho de Módulos
    * Tamanho de Classes

2. A engine <b>Reek</b>


# 6. Monitoramento e Controle

## 6.1. Periodicidade

## 6.2. Responsáveis


