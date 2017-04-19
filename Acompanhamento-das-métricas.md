**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
19/04/2017 | 1.0      | Relatório de acompanhamento de métricas | Lucas Mattioli, Matheus Figueiredo e Naiara Andrade

## Sumário
 
1. [Métricas de código](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Acompanhamento-das-m%C3%A9tricas#1-m%C3%A9tricas-de-c%C3%B3digo)    
   1.1. [Tamanho de classe](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Acompanhamento-das-m%C3%A9tricas#11-tamanho-de-classe)    
   1.2. [ABC Metric](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Acompanhamento-das-m%C3%A9tricas#12-abc-metric)    
   1.3. [Complexidade ciclomática](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Acompanhamento-das-m%C3%A9tricas#13-complexidade-ciclom%C3%A1tica)    
   1.4. [Cobertura de teste](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Acompanhamento-das-m%C3%A9tricas#14-cobertura-de-teste)    

# 1. Métricas de código
As _issues_ de código podem ser checadas no CodeClimate do projeto (que pode ser acessado via <i>badge</i> no README). As imagens mostradas abaixo foram tiradas do _output_ dado pela ferramenta Rubocop (uma das _engines_ da CodeClimate) quando rodada localmente.
## 1.1. Tamanho de classe

<p align="justify"> Como definido no <a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#43-m%C3%A9tricas">relatório de qualidade</a>, para a métrica tamanho de classe o número máximo de linhas por classe recomendado é 100. E com base nesse valor, na coleta de métricas, o Rubocop inspecionou 79 arquivos e nenhum deles passou desse limite. O que significa que está bom os tamanhos das classes. </p>

## 1.2. ABC Metric

<p align="justify"> Como definido no <a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#43-m%C3%A9tricas">relatório de qualidade</a> o valor máximo da ABC Metric é 15.0. E um método só é considerado bom caso não ultrapasse esse valor. O Rubocop inspecionou 79 arquivos e foram encontrados 3 ofensas nas controllers em 2 arquivos como mostra a imagem. </p>
<p align="justify"> Como ação para a próxima release irá diminuir o acoplamento criando classes mais coesas. </b>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/abc_size.png">


## 1.3. Complexidade ciclomática

<p align="justify"> Como definido no <a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Relat%C3%B3rio-de-Qualidade#43-m%C3%A9tricas">relatório de qualidade</a> os limites da complexidade ciclomática para se alcançar o <b>excelente</b> os valores encontrados devem estar entre 0 e 3. E ao inspecionar 79 arquivos foram encontrados 3 arquivos com valores acima de 3. Dois arquivos com a complexidade ciclimática 7 e um 9, regular e ruim respectivamente.</p>
<p align="justify"> Como ação para a release serão pensados lógicas menores e mais simples.</b>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/cyclomatic_complexity.png">

## 1.4. Cobertura de teste

<p align="justify">A cobertura de teste mínima planejada para a <i>Release 1</i> é de 30%, e o projeto até então tem cobertura de aproximadamente 75%. </p>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/coveralls1.png">
