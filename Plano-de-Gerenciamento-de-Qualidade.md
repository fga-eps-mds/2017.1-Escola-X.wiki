### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 06/04/2017 | 0.1 | Elaboração Inicial | Naiara Andrade |
| 06/04/2017 | 0.2 | Elaboração Inicial | Lucas Mattioli |

## Sumário

1. [Introdução]()    
2. [Ferramentas e Técnicas]()     
  2.1. [Custo da Qualidade]()    
  2.2. [Benchmarking]()    
  2.3. [GQM]()    
   

# 1. Introdução

<p align = "justify"> O gerenciamento da qualidade do projeto inclui os processos e as atividades da organização executora que determinam as políticas de qualidade, os objetivos e as responsabilidades, de modo que o projeto satisfaça às necessidades para as quais foi empreendido. O gerenciamento da qualidade do projeto trabalha para garantir que os requisitos do projeto, incluindo os requisitos do produto, sejam cumpridos e validados (<a href="">PMBOK</a>, pág 227). </p>

<p align = "justify"> O projeto atual é o desenvolvimento de um software, e para este trabalho foram escolhidas ferramentas e técnicas que alcance a qualidade buscada pela equipe e o sucesso do projeto. Para o monitoramento e controle da qualidade do software serão realizados testes que serão comparados com as baselines das métricas definidas para o projeto. </p>

<p align = "justify"> O conceito da melhora contínua, ou ciclo PDCA (planejar-fazer-verificar-agir) </p>

# 2. Ferramentas e Técnicas

## 2.1. Custo de Qualidade (CDQ)

<p align = "justify"> O custo da qualidade inclui todos os custos incorridos durante a vida do produto através de investimentos na prevenção do não-cumprimento dos requisitos, na avaliação do produto ou serviço quanto ao cumprimento dos requisitos, e ao não-cumprimento dos requisitos (retrabalho) (<a href="">PMBOK</a>, pág 235). </p>

## 2.2. Benchmarking 

<p align = "justify"> Benchmarking envolve a comparação de práticas de projetos reais ou planejados com as de projetos comparáveis para identificar as melhores práticas, gerar idéias para melhorias e fornecer uma base para medir o desempenho (<a href="">PMBOK</a>, pág 239). </p>

## 2.3. GQM

Qualidade de software é definida segundo (PFLEEGER, 1998) como:

"[...] conformidade a requisitos funcionais e de desempenho explicitamente declarados, a padrões de desenvolvimento claramente  documentados e as características implícitas que são esperadas de todo software profissionalmente desenvolvido."

Pfleeger apresenta algumas considerações a respeito de qualidade como qualidade é algo que se reconhece, mas não se se define, qualidade é atingir objetivos e está relacionada à características do produto


<p align = "justify"> GQM representa uma abordagem sistemática, orientada para metas, que vem sendo empregado para elaboração de planos de avaliação de qualidade de software. É aplicada para definir os objetivos, baseados em um alto nível de associação de metas, e refinando-as para valores mensuráveis, que são as métricas, Em resumo cada meta ou objetivo definid, são refinadas questões, sendo que as métricas fornecem a informação para responder a essas questões. 

<p align = "justify"> A abordagem GQM é norteada às metas para a <b>avaliação</b> de produtos e processos de software, que segue a definição <i>top-down</i> de um programa de avaliação que no decorrer vai se aperfeiçoando. A <b>análise</b> e a <b>interpretação</b> dos dados que seguem uma visão <i>bottom-up</i>. Os resultados são formulados ao finalizar a avaliação, após o relacionamento e comparação dos dados.

* <p align = "justify"> <b>Objetivo</b>: Sua definição envolve o objeto, o propósito, o foco de qualidade, o ponto de vista e o ambiente.

* <p align = "justify"> <b>Questão</b>: A questão anuncia a necessidade de se obter informações em uma linguagem natural, podendo-se formular uma ou mais questões para cada categoria de questões; quanto à resposta, deve estar de acordo com o objetivo.    

* <p align = "justify"> <b>Métrica</b>: Sua função é especificar os dados ou as informações que se deseja obter durante as avaliações, em termos quantitativos e avaliáveis, podendo-se, utilizar uma ou mais métricas para cada questão. 




# Métricas de Qualidade

<p align = "justify"> Uma métrica da qualidade especificamente descreve um atributo de projeto ou produto e como o processo de controle da qualidade o medirá. A medição é um valor real. A tolerância define as variações aceitáveis na métrica. (PMBOK, pág. 242) 



Lista de verificação da qualidade 
Uma lista de verificação é uma ferramenta estruturada, geralmente específica do componente, usada para verificar se um conjunto de etapas necessárias foi executado. Com base nos requisitos do projeto e nas práticas, as listas de verificação podem ser simples ou complexas. ? (cobertura) ?

# 4. Monitoramento e Controle


<p align = "justify"> O CodeClimate é a ferramenta utilizada para análise estática de código e coleta de métricas. O CodeClimate conta com o suporte de várias engines (plugins), que, basicamente, são ferramentas desacopladas desenvolvidas pelo próprio time do CodeClimate e por usuários externos. Esses plugins podem ser facilmente acoplados e desacoplados da aplicação do projeto por meio do arquivo de configuração <b>.codeclimate.yml</b>.</p>

<p align = "justify"> As engines do CodeClimate utilizadas no projeto são <b>Rubocop</b> e <b>Reek</b>.
  1. A engine <b>Rubocop</b> faz análise de atributos como complexidade ciclomática, tamanho de métodos, tamanho de módulos e tamanho de classes;
    * Complexidade Ciclomática
    * Tamanho de Métodos
    * Tamanho de Módulos
    * Tamanho de Classes

2. A engine <b>Reek</b>


# 5. Planos e Gerenciamento
# 6. Referências Bibliográficas

* PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013

* SARAIVA, A. V. UTILIZAÇÃO DA ABORDAGEM GOAL-QUESTION-METRICS (GQM) NA ELABORAÇÃO E EXECUÇÃO DE PLANOS DE AVALIAÇÃO DE USABILIDADE DE SOFTWARE : UM ESTUDO EMPÍRICO SOBRE UM SOFTWARE AGROPECUÁRIO. 2006