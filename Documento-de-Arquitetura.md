#### HISTÓRICO DE REVISÃO

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 21/03/2017 | 0.1 | Criação do documento de acordo com o template do modelo RUP. | André de Sousa |
| 22/03/2017 | 0.2 | secção 1 | André de Sousa |
| 23/03/2017 | 0.3 | início da secção 2e secção 3 | André de Sousa, Filipe Coelho, Emanoel Belchior, Guilherme willer, Igor Araujo, Vinicius Oliveira, Matheus Batista |
| 23/03/2017 | 0.4 | seções 2, 3, 4, 5, 11 | André de Sousa, Filipe Coelho, Emanoel Belchior, Guilherme willer, Igor Araujo, Vinicius Oliveira, Matheus Batista |
| 24/03/2017 | 0.5 | reestruturação documento, revisão e alteração das seções 4, 5, 8 | André de Sousa, Filipe Coelho, Guilherme willer, Igor Araujo, Matheus Batista |
| 27/03/2017 | 0.6 | reestruturação e correções na seção 1.5 | André de Sousa |
|   |   |   |   |

# Sumário
1. [Introdução](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#1introdu%C3%A7%C3%A3o)   
  1.1. [Propósito](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#1introdu%C3%A7%C3%A3o)     
  1.2. [Escopo](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#12-escopo)    
  1.3. [Definições, acrônimos e abreviações](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)     
  1.4. [Referências](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#14-refer%C3%AAncias)    
  1.5. [Visão geral](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#15-vis%C3%A3o-geral)       
2. [Representação da Arquitetura](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#2-representa%C3%A7%C3%A3o-da-arquitetura)    
3. [Metas e Restrições da Arquitetura](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)       
4. [Visão dos Casos de Uso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#4-vis%C3%A3o-dos-casos-de-uso)     
  4.1. [Atores de Caso de Uso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#41-atores-de-casos-de-uso)   
  4.2. [Descrições de Casos de Uso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#42-descri%C3%A7%C3%B5es-de-casos-de-uso)       
5. [Visão Lógica](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#5-vis%C3%A3o-l%C3%B3gica)     
  5.1. [Visão Geral](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#51-vis%C3%A3o-geral)  
  5.2. [Pacotes de Design Significativos do Ponto de Vista da Arquitetura
](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)  
6. [Visão de Implementação](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#6-vis%C3%A3o-de-implementa%C3%A7%C3%A3o)      
7. [Visão de Dados](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#7-vis%C3%A3o-de-dados)
8. [Tamanho e Desempenho](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#8-tamanho-e-desempenho)  
9. [Qualidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Arquitetura#9-qualidade) 

***


# 1. Introdução

## 1.1 Finalidade

Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de _Software_ e Gestão de Portfólios e Projetos de _Software_, que possui como cliente principal a diretoria da escola CEM 01 do gama.

## 1.2 Escopo

Este artefato documenta a arquitetura a ser implementada no software e abrange assuntos relacionados à metas e restrições arquiteturais, visões de casos de uso, processos, implementação, dados e lógica além de questões de desempenho, tamanho e qualidade.

## 1.3 Definições, Acrônimos e Abreviações

Alguns dos acrônimos, definições e abreviações usados neste documento são:

- CEM 01 - Centro de Ensino Médio 01 do Gama (CG).
- DF - Distrito Federal_._
- MDS - disciplina Métodos de Desenvolvimento de Software.
- GPP - disciplina Gestão de Portfólios e Projetos de Software.
- MVC - Arquitetura padrão _Model View Controller_.
- HTML - _HyperText Markup Language_, linguagem padrão para construção de páginas web.
- XML - _Extensible Markup Language_, linguagem de marcação usada para diversas finalidades de estruturação de ambientes visuais ou interfaces.
- SMS - _Short Message Service_.
- RoR - _Ruby on Rails_, _framework_ de criação de aplicações web.

## 1.4 Referências

Este documento faz referência aos seguintes links e/ou documentos:

- Comparação navegadores

- -- [http://www.laptopmag.com/articles/best-windows-browser](http://www.laptopmag.com/articles/best-windows-browser)
- -- [http://www.makeuseof.com/tag/which-browser-is-best-edge-vs-chrome-vs-opera-vs-firefox/](http://www.makeuseof.com/tag/which-browser-is-best-edge-vs-chrome-vs-opera-vs-firefox/)

- Linguagem Ruby

- -- [https://www.ruby-lang.org/pt/](https://www.ruby-lang.org/pt/)

- Bootstrap

- -- [http://getbootstrap.com/](http://getbootstrap.com/)

## 1.5 Visão Geral
Este documento descreve os detalhes sobre as características arquiteturais do software Escola X a ser desenvolvido, especificando os problemas relacionados a arquitetura da solução em software. O documento é dividido da seguinte maneira: inicialmente é apresentada a arquitetura da solução, em seguida as metas e restrições desta arquitetura são descritas, depois são apresentadas diversas visões sobre elementos da arquitetura e por fim todos os recursos referentes ao tamanho, desempenho e qualidade do software.
Durante o documento tambem serão apresentados os diagramas de casos de uso, pacotes, classes e a representação diagramada da modelagem do banco de dados.

# 2. Representação da Arquitetura

A arquitetura do projeto será do padrão MVC de implementação de interface de usuário. O padrão MVC divide uma aplicação de _software_ em três partes principais: a _Model_, a _View_ e a _Controller_.

A _Model_ é a camada que manipula os dados da aplicação, sendo responsável por ler, escrever e torná-los válidos. Já a _Controller_ é responsável por receber e manipular as requisições do usuário quanto à aplicação controlando qual _model_ e _view_ serão utilizadas. Por fim, a _View_ é a camada que interage com o usuário exibindo informações por meio de HTML ou XML.

![MVC](http://abap101.com/wp-content/uploads/2011/08/mvc.png)
 
Fonte: http://abap101.com/wp-content/uploads/2011/08/mvc.png

O MVC em RoR segue o mesmo padrão da arquitetura MVC que outras linguagens utilizam, apesar de possuir outras funcionalidades. A _model_ mantém a relação entre os objetos e o banco de dados e manipula validação associação, transação e muito mais. Esse subsistema é implementado na biblioteca _ActiveRecord_, que fornece uma interface de vinculação entre as tabelas em um banco de dados relacional e o código de programa em Ruby que manipula registros do Banco de dados. Por padrão o _ActiveRecords_ usa algumas convenções para nomenclatura para descobrir como o mapeamento entre os modelos e tabelas do banco de dados devem ser criados, o _Rails_ pluraliza os nomes das classes para encontrar as tabelas nos respectivos bancos de dados

![RAILS MVC](https://github.com/fga-gpp-mds/2017.1-Escola-X/blob/master/resources/images/railsmvc.png)
 
fonte: [http://blog.ifuturz.com/ruby-on-rails/ruby-on-rails-mvc-learn-with-fun.html](http://blog.ifuturz.com/ruby-on-rails/ruby-on-rails-mvc-learn-with-fun.html)

 ![RAILS ACTIVE RECORD](https://github.com/fga-gpp-mds/2017.1-Escola-X/blob/master/resources/images/clip-image0045.jpg)
  fonte : [http://guides.rubyonrails.org/active\_record\_basics.html](http://guides.rubyonrails.org/active_record_basics.html)

View é a representação dos dados em formato específico, gerada a partir da controller, esse subsistema é implementado pela biblioteca _ActionView,_ que é um sistema embutido em Ruby.

A Controller é utilizada para que seja possível realizar a conexão entre a tela onde o usuário consegue interagir com o _software_ e os dados armazenados do programa, de modo que são realizadas ações relacionadas à manipulação desses dados do banco, como: listar, procurar, alterar, inserir ou deletar informações. Para realizar essas funções os controladores do rails recebem as requisições HTTP do browser direcionando para as _views_ específicas, e, assim, executando os métodos solicitados.

# 3. Metas e Restrições da Arquitetura

O sistema a ser desenvolvido será suportado por navegadores web como _Mozilla Firefox_, _Microsoft Edge_ e _Google Chrome_, sendo otimizado para este último por conta de possuir recursos, em sua maioria, superiores aos outros navegadores disponíveis no mercado, além de abranger a maior parte dos usuários de navegadores _mobile_ e _desktop_.

O projeto será implementado usando a linguagem de programação _Ruby_, versão 2.4.1, no _framework_ de desenvolvimento _Rails_ na versão 5.0.2 e terá comportamento responsivo, ou seja, o mesmo site da aplicação será otimizado para uso tanto em dispositivos móveis, quanto _desktops_, utilizando o _framework_ de desenvolvimento _front-end Bootstrap__3_.

Para que o software funcione será necessária conexão com a internet e, para os responsáveis, será necessária a recepção de sinal de telefone para notificações via _SMS_.

O _software_ por possuir uma base de dados pessoais bastante pertinente dos alunos deverá manter estes dados em segurança dentro da base de dados do sistema, assim como as credenciais de usuários se tornam necessárias para a filtragem de recursos dentro do aplicativo.

_[Esta seção descreve os requisitos de software e os objetivos que têm um impacto significativo na arquitetura, como proteção, segurança, privacidade, uso de um produto desenvolvido internamente e adquirido pronto para ser usado, portabilidade, distribuição e reutilização._

_Ela também captura as restrições especiais que podem ser aplicáveis: estratégia de design e implementação, ferramentas de desenvolvimento, estrutura das equipes, cronograma, código-fonte legado e assim por diante.]_

# 4. Visão dos Casos de Uso

 ![UseCaseDiagram](https://github.com/fga-gpp-mds/2017.1-Escola-X/blob/master/resources/images/Casos_de_usov3.jpg)

_Diagrama de casos de uso._

### 4.1 Atores de Casos de Uso

| **Ator** | **Descrição** |
| --- | --- |
| **Adm(Diretor)** | O adm irá manter os dados do corpo docente, dos alunos e poderá consultar os dados dos alunos |
| **Aluno** | O aluno irá registrar sua entrada e saída e poderá consultar seus dados |
| **Responsável** | O responsável pode consultar os dados do aluno e será notificado da sua entrada e saída |
| **Professor** | O professor pode registrar notas e consultar dados dos alunos |

## 4.2 Descrições de Casos de Uso

| **Caso de uso** | **Descrição** |
| --- | --- |
| **UC01 - Manter alunos** | Criar, alterar ou deletar um aluno. |
| **UC02 - Registrar advertência/**** suspensões** | Registrar uma nova advertência ou suspensão para um aluno. |
| **UC03 - Manter Responsáveis** | Criar, alterar ou deletar um responsável de um aluno. |
| **UC04 - Consultar aluno** | Fazer a busca pelo o histórico de um aluno. |
| **UC05 - Visualizar número de faltas** | Acessar o número de faltas de um determinado aluno. |
| **UC06 - Visualizar Boletim** | Acessar ao boletim de um determinado aluno. |
| **UC07 - Visualizar advertências/**** suspensões** | Acessar o número de advertências/suspensões de um determinado aluno. |
| **UC08 - Dar nota** | Adicionar notas dos alunos. |
| **UC09 - Registrar entrada/saída** | Registra a hora de entrada ou saída do aluno. |
| **UC10 - Notificar os Responsáveis** | Mandar SMS para os responsáveis após entrada/saída do aluno. |
| **UC11 - Manter corpo docente** | Criar, alterar ou deletar um membro do corpo docente. |

# 5. Visão Lógica

## 5.1 Visão Geral

O projeto Escola X utilizará a arquitetura MVC, que organiza o sistema em três partes distintas: Modelo, controle e visão.

A camada de modelo é o lugar onde os dados são estruturados, consultados e validados. Ela se conecta diretamente com a camada de controle pois a camada de controle que, através do _input_ da camada de visão, irá definir quais dados serão consultados para que a camada de modelo faça conexão com a base de dados, e retorne sua resposta baseando-se nos dados analisados ou alterados. Um exemplo de classe da camada de modelo é a verificação de login, pois é uma ação requisitada por um ator que passa pela camada de visão, controle e, por fim, chega na camada de modelo para ser validada ou não.

A camada de visão é a responsável por todas as interações com o usuário e também fará contato com a camada de controle para definir quais informações serão mostradas para o usuário. As principais funções da camada de visão são mostrar a _interface_ gráfica para os usuários e fazer a comunicação com a camada de controle. Um exemplo de classe é notificação de responsáveis via SMS.

A camada de controle é a camada que faz a ligação entre usuário e os dados, tendo vital importância dentro da arquitetura de nosso sistema. Os principais métodos que serão implementados estão na camada de controle. Para que essa camada execute os métodos ela recebe os comandos passados pelo usuário através da camada de visão e manipula os dados recebidos da camada de modelo.


## 5.2 Pacotes de design Significativos do Ponto de Vista da Arquitetura


# 6. Visão de Implementação

No pacote View ficarão todos os arquivos referentes a parte visual do software, que são os arquivos HTML e CSS. Em RoR a camada View é implementada na biblioteca ActionView que define modelos de apresentação para dados.
O pacote Model mantém o relacionamento entre os objetos e o banco de dados, fazendo as validações necessárias ao sistema. Em RoR a camada Model é implementada pela biblioteca ActionRecord que oferece uma interface de relacionamento entre as tabelas do banco de dados e o código do programa.
O pacote Controller é responsável por fazer a integração entre o pacote View e Model. Em RoR a camada Controller é representada pelo pacote ActionController que faz o controle de dados entre a ActionRecord e ActionView.

# 7. Visão de Dados


# 8. Tamanho e Desempenho

A escola CEM 01 do gama possui quase dois mil alunos, logo, a quantidade de dados que devemos processar é extensa, pois, todos os dias dois novos dados são inseridos em um curto período de tempo e os responsáveis são informados cada vez que esse evento ocorre, e assim a saída de dados também será extensa. Seu desempenho será determinado principalmente pelo aparelho que o sistema será usado e pelo navegador.

# 9. Qualidade

A arquitetura MVC padroniza as camadas do software, e isso nos ajuda a ter um real controle sobre os usuários, os dados e à acessibilidade do sistema. Com essa arquitetura implementada a manutenção e o desenvolvimento do software fica mais simples e organizada. Essa arquitetura também define uma camada de controle que aumenta significativamente sua confiabilidade.