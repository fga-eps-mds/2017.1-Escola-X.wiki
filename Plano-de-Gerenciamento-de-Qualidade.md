### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 06/04/2017 | 0.1 | Elaboração Inicial | Naiara Andrade |
| 06/04/2017 | 0.2 | Tópico 2 | Lucas Mattioli |
| 14/04/2017 | 0.3 | Tópicos 2,3,4 | Naiara Andrade |
| 14/04/2017 | 1.0 | Finalização do documento | Naiara Andrade |    
| 15/04/2017 | 1.1 | Revisão do plano de qualidade | Leonardo Arthur |
| 19/04/2017 | 2.0 | Tópico 2.5 e finalização do documento | Naiara Andrade |

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#1-introdu%C3%A7%C3%A3o)    
2. [Ferramentas e Técnicas](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#2-ferramentas-e-t%C3%A9cnicas)     
  2.1. [Ciclo PDCA](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#21-ciclo-pdca)    
  2.2. [Custo da Qualidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#22-custo-da-qualidade-cdq)    
  2.3. [Benchmarking](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#23-benchmarking)    
  2.4. [GQM](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#24-gqm)        
  2.5. [ISO 9126](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#25-iso-9126) 
3. [Métricas de Qualidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#3-m%C3%A9tricas-de-qualidade)
4. [Monitoramento e Controle](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#4-monitoramento-e-controle)
5. [Referência Bibliográfica](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas)
   

# 1. Introdução

<p align = "justify"> O gerenciamento da qualidade do projeto inclui os processos e as atividades da organização executora que determinam as políticas de qualidade, os objetivos e as responsabilidades, de modo que o projeto satisfaça às necessidades para as quais foi empreendido. O gerenciamento da qualidade do projeto trabalha para garantir que os requisitos do projeto, incluindo os requisitos do produto, sejam cumpridos e validados (<a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas">PMBOK</a>, pág 227). </p>

<p align = "justify"> O projeto atual é o desenvolvimento de um software, e para este trabalho foram escolhidas ferramentas e técnicas que alcancem a qualidade buscada pela equipe e o sucesso do projeto. Para o monitoramento e controle da qualidade do software serão realizados testes que serão comparados com as <i>baselines</i> das métricas definidas para o projeto. </p>
 
# 2. Ferramentas e Técnicas

## 2.1. Ciclo PDCA

<p align = "justify"> O conceito da melhora contínua, ou ciclo <b>PDCA</b> (planejar-fazer-verificar-agir), será utilizado durante todo o projeto e tem por objetivo a melhoria contínua das etapas de um processo. O intuito é ajudar a entender não só como um problema surge, mas também como deve ser solucionado, focando na causa e não nas consequências. Uma vez identificada a oportunidade de melhoria, é hora de agir para promover a mudança necessária e, então, atingir os resultados desejados com mais qualidade e eficiência.

<p align = "justify">  Esse método de análise e mudança de processos parte do pressuposto de que o planejamento não é uma fase estanque — ou seja, não acontece uma única vez —, tampouco é absoluta. Por isso, no decorrer do projeto pode ser preciso mudar o planejamento. E o Ciclo PDCA ajuda a fazer exatamente esse controle, que é contínuo, contribuindo para que cada processo se desenvolva da melhor maneira possível. </p>

O ciclo PDCA é assim chamado devido ao nome em inglês de cada uma das etapas que o compõem:

* **P**: do verbo “Plan”, ou planejar.
* **D**: do verbo “Do”, fazer ou executar.
* **C**: do verbo “Check”, checar, analisar ou verificar.
* **A**: do verbo “Action”, agir de forma a corrigir eventuais erros ou falhas

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/pdca.png">

<p align = "justify"> Por mais que a teoria determine quatro fases para o Ciclo PDCA, isso não significa que elas aconteçam linearmente. Essa divisão serve de ilustração para entender como o processo de melhoria contínua acontece. </p>

**Planejar**

<p align = "justify"> Na fase de planejamento são estabelecidos os <b>objetivos e as metas</b> do ciclo, os indicadores que mostrarão o quão próximo os valores reais estão do planejado. Os indicadores são um meio claro pelo qual é possível avaliar o andamento dos resultados. Trata-se de uma medida, quantitativa ou qualitativa, capaz de captar informações relevantes sobre a evolução do projeto observado. </p>

**Fazer**

<p align = "justify"> Nessa fase, após identificar os problemas e traçar as metas que devem ser alcançadas, o <b>plano de ação</b> é colocado em prática segundo o que foi planejado. Se não for possível executar o planejado, será preciso voltar à fase anterior e verificar os motivos de o planejamento ter falhado. Caso seja executado conforme o previsto, deve-se partir para a próxima fase, encarando a análise dos resultados.  </p>

**Checar**

<p align = "justify"> A fase de checagem começa juntamente com a fase de <b>implementação do plano de ação</b>,
 afinal, quanto mais cedo os resultados forem acompanhados, mais rapidamente saberá se o planejamento deu mesmo certo e se os resultados serão atingidos. Nessa fase é preciso fazer um monitoramento e comparar o previsto com o realizado, identificando <i>gaps</i> que podem ser sanados em um próximo ciclo, assim como oportunidades de melhoria que podem ser adotadas futuramente. </p>

**Agir**

<p align = "justify"> Em caso de todas as metas terem sido atingidas, esta é a fase em que se adota o plano aplicado como padrão. Caso algo não tenha saído como planejado, é hora de agir corretivamente sobre os pontos que impossibilitaram o alcance de todas as metas estipuladas. </p>

## 2.2. Custo da Qualidade (CDQ)

<p align = "justify"> O custo da qualidade inclui todos os custos incorridos durante a vida do produto através de investimentos na prevenção do não-cumprimento dos requisitos, na avaliação do produto ou serviço quanto ao cumprimento dos requisitos, e ao não-cumprimento dos requisitos (retrabalho) (<a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas">PMBOK</a>, pág 235). </p>

## 2.3. Benchmarking 

<p align = "justify"> Benchmarking envolve a comparação de práticas de projetos reais ou planejados com as de projetos comparáveis para identificar as melhores práticas, gerar idéias para melhorias e fornecer uma base para medir o desempenho (<a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas">PMBOK</a>, pág 239). </p>

## 2.4. GQM

<p align = "justify"> GQM (Goal-Question-Metric) representa uma abordagem sistemática, orientada para metas, que vem sendo empregado para elaboração de planos de avaliação de qualidade de software. É aplicada para definir os objetivos, baseados em um alto nível de associação de metas, e refinando-as para valores mensuráveis, que são as métricas. Em resumo cada meta ou objetivo definido, são refinadas questões, sendo que as métricas fornecem a informação para responder a essas questões.    

<br>

<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/gqm1.png" width="460">

<br>

<p align = "justify"> A abordagem GQM é norteada às metas para a <b>avaliação</b> de produtos e processos de software, que segue a definição <i>top-down</i> de um programa de avaliação que no decorrer vai se aperfeiçoando. A <b>análise</b> e a <b>interpretação</b> dos dados que seguem uma visão <i>bottom-up</i>. Os resultados são formulados ao finalizar a avaliação, após o relacionamento e comparação dos dados.

* <p align = "justify"> <b>Objetivo</b>: Sua definição envolve o objeto, o propósito, o foco de qualidade, o ponto de vista e o ambiente.

* <p align = "justify"> <b>Questão</b>: A questão anuncia a necessidade de se obter informações em uma linguagem natural, podendo-se formular uma ou mais questões para cada categoria de questões; quanto à resposta, deve estar de acordo com o objetivo.    

* <p align = "justify"> <b>Métrica</b>: Sua função é especificar os dados ou as informações que se deseja obter durante as avaliações, em termos quantitativos e avaliáveis, podendo-se, utilizar uma ou mais métricas para cada questão. 

## 2.5 ISO 9126

<p align = "justify"> A norma NBR ISO/IEC 9126 representa a atual padronização mundial para a qualidade de produtos de software baseadas no níveis de características e subcaracterísticas. As características de qualidade do produto de software definidas na ISO 9126 podem ser usadas para especificar requisitos funcionais e não-funcionais do cliente e do usuário. Este descreve um modelo de qualidade do produto de software, composto de duas partes: <i>qualidade interna e qualidade externa</i> e <i>qualidade em uso</i>. </p>

<p align = "justify"> A primeira parte do modelo especifica seis características para qualidade interna e externa, as quais são por sua vez subdivididas em subcaracterísticas. Estas subcaracterísticas são manifestadas externamente, quando o software é utilizado como parte de um sistema computacional, e são resultantes de atributos internos do software. As características definidas são aplicáveis a todo tipo de software. As características e subcaracterísticas fornecem terminologia consistente para tratar de qualidade do produto de software. </p>


<img src="https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/iso9126.png">


<p align = "justify"> <b>Funcionalidade</b> - Capacidade do produto de software de prover funções que atendam às necessidades explícitas e implícitas, quando o software estiver sendo utilizado sob condições especificadas.
<p align = "justify"> <b>Confiabilidade</b> - Capacidade do produto de software de manter um nível de desempenho especificado, quando usado em condições especificadas.
<p align = "justify"> <b>Usabilidade</b> - Capacidade do produto de software de ser compreendido, aprendido, operado e atraente ao usuário, quando usado sob condições especificadas.
<p align = "justify"> <b>Eficiência</b> - Capacidade do produto de software de apresentar desempenho apropriado, relativo à quantidade de recursos usados, sob condições especificadas
<p align = "justify"> <b>Portabilidade</b> - Capacidade do produto de software de ser transferido de um ambiente para outro.
<p align = "justify"> <b>Manutenibilidade</b> - Capacidade do produto de software de ser modificado. As modificações podem incluir correções, melhorias ou adaptações do software devido a mudanças no ambiente e nos seus requisitos ou especificações funcionais.

* <p align = "justify"> <b>Analisabilidade</b> - Capacidade do produto de software de permitir o diagnóstico de deficiências ou causas de falhas no software, ou a identificação de partes a serem modificadas.
* <p align = "justify">  <b> Modificabilidade </b> - Capacidade do produto de software de permitir que uma modificação especificada seja implementada. (NOTA: Implementação inclui modificações no código, projeto e documentação.)
* <p align = "justify">  <b> Estabilidade</b> - Capacidade do produto de software de evitar efeitos inesperados decorrentes de modificações no software.
* <p align = "justify">  <b> Testabilidade</b> - Capacidade do produto de software de permitir que o software, quando modificado, seja validado.

# 3. Métricas de Qualidade

<p align = "justify"> Uma métrica da qualidade especificamente descreve um atributo de projeto ou produto e como o processo de controle da qualidade o medirá. A medição é um valor real. A tolerância define as variações aceitáveis na métrica (<a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas">PMBOK</a>, pág. 242).

# 4. Monitoramento e Controle

<p align = "justify"> Controlar a qualidade é o processo de monitoramento e registro dos resultados da execução das atividades de qualidade para avaliar o desempenho e recomendar as mudanças necessárias. Os principais benefícios deste processo incluem: </p>

* <p align = "justify"> <b>1.</b> identificar as causas da baixa qualidade do processo ou do produto e recomendar e/ou tomar medidas para eliminá-las;</p>
* <p align = "justify"> <b>2.</b> validar a conformidade das entregas e do trabalho do projeto com os requisitos necessários à aceitação final especificados pelas principais partes interessadas. </p>

(<a href="https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade#5-refer%C3%AAncias-bibliogr%C3%A1ficas">PMBOK</a>, pág. 248)

# 5. Referências Bibliográficas

* PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013

* SARAIVA, A. V. UTILIZAÇÃO DA ABORDAGEM GOAL-QUESTION-METRICS (GQM) NA ELABORAÇÃO E EXECUÇÃO DE PLANOS DE AVALIAÇÃO DE USABILIDADE DE SOFTWARE : UM ESTUDO EMPÍRICO SOBRE UM SOFTWARE AGROPECUÁRIO. 2006 . Disponível em <[https://www.unimep.br/phpg/bibdig/pdfs/2006/UMDUFNGFPULJ.pdf](https://www.unimep.br/phpg/bibdig/pdfs/2006/UMDUFNGFPULJ.pdf)>. Acesso em 19/04/2017.

* BUILDER, Project. Ciclo PDCA: uma ferramenta imprescindível ao gerente de projetos!.
 Disponível em <[http://www.projectbuilder.com.br/blog-home/entry/pratica/ciclo-pdca-uma-ferramenta-imprescindivel-ao-gerente-de-projetos](http://www.projectbuilder.com.br/blog-home/entry/pratica/ciclo-pdca-uma-ferramenta-imprescindivel-ao-gerente-de-projetos)>. Acesso em 14/04/2017.

* VENKI. Entenda o que ciclo PDCA e como aplicá-lo na gestão de melhoria e qualidade na sua empresa.
 Disponível em <[http://www.venki.com.br/blog/o-que-e-ciclo-pdca/](http://www.venki.com.br/blog/o-que-e-ciclo-pdca/)>. Acesso em 14/04/2017

* Disponível em <[http://luizcamargo.com.br/arquivos/NBR%20ISO_IEC%209126-1.pdf](http://luizcamargo.com.br/arquivos/NBR%20ISO_IEC%209126-1.pdf)>. Acesso em 19/04/2017