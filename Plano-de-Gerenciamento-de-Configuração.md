**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
26/03/2017 | 1.0      | Iniciação | Lucas Mattioli
29/03/2017 | 1.1      | Code Climate | Lucas Mattioli
17/04/2017 | 1.2      | Deploy | Lucas Mattioli
17/04/2017 | 1.3      | Instalação do Vagrant | Victor Hugo

## Sumário
1. [Introdução](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#1-introdu%C3%A7%C3%A3o)
2. [Virtualização de Ambiente](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#2-virtualiza%C3%A7%C3%A3o-de-ambiente)    
    2.1. [Instalação do Vagrant](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#21-instala%C3%A7%C3%A3o-do-vagrant)  
3. [Versionamento](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#3-versionamento)    
    3.1. [Política de Branches e Integração Contínua](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#31-pol%C3%ADtica-de-branches-e-integra%C3%A7%C3%A3o-cont%C3%ADnua)    
    3.2. [Commits](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#32-commits)    
4. [Análise Estática de Código](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#4-an%C3%A1lise-est%C3%A1tica-de-c%C3%B3digo)
5. [Deployment Automático](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#5-deployment-autom%C3%A1tico)
   
# 1. Introdução

<p align = "justify"> Este plano tem como objetivo especificar como o gerenciamento de configuração e mudança de <i>software</i> no projeto <b>Escola X</b> acontecerá. Basicamente, serão especificados os métodos de virtualização/padronização de ambiente, a metodologia de versionamento e o método de integração contínua.</p>

# 2. Virtualização de Ambiente

<p align = "justify"> Com o objetivo de padronizar o ambiente de todos os desenvolvedores do projeto, a prática de virtualização de ambiente será utilizada. Para tal feito, as duas ferramentas utilizadas serão: <b>Vagrant 1.9.3</b> e  <b>VirtualBox 5.1.18</b>, este que servirá como <i>container</i> virtual para o <b>Vagrant</b>.</p>

<p align = "justify"> A configuração da virtualização é feita pelo arquivo <b>Vagrantfile</b> na raiz do projeto. Quando o repositório do projeto for clonado, o simples comando `vagrant up` criará uma <i>box</i> (ambiente virtual) contendo a distro <b>Ubuntu 14.04</b>; dentro dessa <i>box</i> serão instaladas, com o auxílio de <i>scripts</i>, as tecnologias necessárias para desenvolvimento: <b>Ruby 2.3.1</b> e <b>Rails 5.0.1</b>.</p>

## 2.1 Instalação do Vagrant

<p align = "justify"> Agora serão mostrados os comandos necessários para a instalação do Vagrant:</p>

<p align = "justify"> <b>Observação: os comandos abaixo desde baixar o repositório até a instalação desta ferramenta, foram voltados para usuários que utilizam o sistema operacional Linux.</b></p>

<p align = "justify"> 1. O primeiro passo para a instalação do vagrant é baixar o repositório deste projeto, basta clicar nesse link: <a href="https://github.com/fga-gpp-mds/2017.1-Escola-X">Projeto Escola-X</a>.</p> 

<p align = "justify"> 2. Após entrar no repositório deste projeto, é necessário clonar o repositório. A imagem a seguir mostrará onde fica localizado o link para clonar o repositório.</p>

![Clone Repositório](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/repositorioOficial.png)

<p align = "justify"> Clicando como mostrado na imagem acima, basta clicar e irá aparecer um link ".git", basta copiar esse link, abrir o terminal e da o comando "git clone" na pasta em que desejar armazenar este projeto.</p>

<p align = "justify"> 3. Agora é necessário baixar o software "VirtualBox" que será utilizado junto com o vagrant. Este software pode ser baixado gratuitamente no seguinte link: <a href="https://www.virtualbox.org/wiki/Linux_Downloads">VirtualBox</a>. Selecione a sua versão de distribuição linux e baixe.</p>

<p align = "justify"> 4. Para baixar o vagrant é necessário que seja realizado o download em seu site oficial. Clicando no seguinte link, é mais rápido para encontrar as versões disponíveis deste software: <a href="https://www.vagrantup.com/downloads.html">.</a>

<p align = "justify"> 5. Após realizar os passos anteriores e com o projeto devidamente clonado, entre na pasta do projeto com o comando "cd nomeDaPasta/2017.1-Escola-X".</p>

<p align = "justify"> 6. O próximo passo, ainda no terminal, é da o comando "vagrant up". Esse comando irá ligar a box baseada no arquivo "VagrantFile" que está na raiz do repositório. A imagem a seguir irá mostrar o que deve acontecer quando dado o comando "vagrant up" pela primeira vez.</p>

![Vagrant Up](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/vagrantUp.png)

<p align = "justify"> Após realizadas todas as etapas de instalação do vagrant, o terminal deve mostrar o seguinte relatório :</p>

![Vagrant Final](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.1-Escola-X/images/vagrantFinal.png)

<p align = "justify"> Com isso, já é possível utilizar o ambiente padronizado para este projeto, com o ruby na versão 2.3.1 e com o framework rails na versão 5.0.1.</p>

<p align = "justify"> Os seguintes comandos são elementares para se utilizar os recursos do vagrant juntamente com a virtualbox. Todos devem ser utilizados no terminal na pasta do projeto.</p>

* <p align = "justify"> vagrant up - liga uma box (Utilizar toda vez que começar a programar no projeto);</p>

* <p align = "justify"> vagrant ssh - se conecta a maquina virtual;</p>

* <p align = "justify"> exit - sai da máquina virtual;</p>

* <p align = "justify"> vagrant halt - desliga a maquina virtual (Utilizar toda vez que parar de programar no projeto).</p>

# 3. Versionamento

<p align = "justify"> A ferramenta <b>Git</b> será utilizada para versionamento do código, aliada ao <b>GitHub</b>, que servirá como repositório remoto.</p> 

## 3.1. Política de Branches e Integração Contínua

<p align = "justify"> A política de <i>branches</i> utilizada será a <i><b>master-slave</b></i>, contando com o auxílio da ferramenta de integração contínua <b>Travis CI</b>. Na estratégia <i><b>master-slave</b></i>, uma <i>branch</i> é escolhida como mestre (<b>development</b> no nosso caso) e as outras são ditas escravas dessa <i>branch</i>.</p>

<p align = "justify"> Quando alguma modificação de código precisar ser feita, o desenvolvedor criará uma <i>branch</i> <b>X</b> (escrava) a partir da <i>branch</i> mestre; após a modificação ser feita, o desenvolvedor realiza um <i>commit</i> na <i>branch</i> <b>X</b> e a ferramenta <b>Travis CI</b> executará todos os testes da aplicação considerando essa nova modificação feita. Se todos os testes passarem, a <i>branch</i> <b>X</b> é automaticamente fundida pelo <b>Travis CI</b> com a <i>branch</i> mestre. Caso existam conflitos na fusão de <i>branches</i>, o desenvolvedor deve resolver o conflito para que, então, a fusão possa ser feita.</p>

<p align = "justify"> De tempos em tempos, a <i>branch</i> <b>development</b> será fundida pelos responsáveis pelo repositório com a <i>branch</i> <b>master</b>, após revisões das alterações feitas. No caso, os únicos que têm acesso à <i>branch</i> <b>master</b> são os ditos responsáveis. Em caso de complicações na aplicação, a <i>branch</i> <b>master</b> será utilizada como a válvula de escape, já que, teoricamente, ela só receberá modificações fortemente revisadas.</p>

## 3.2. Commits

<p align = "justify"> Os <i>commits</i> devem ser feitos utilizando a língua inglesa, com o objetivo principal de internacionalização do código. Devem, também, conter mensagens sucintas e claras do que a modificação feita faz. As modificações feitas devem seguir a folha de estilo adotada pelo projeto.</p>

# 4. Análise Estática de Código

<p align = "justify"> A ferramenta <b>Code Climate</b> será utilizada para realizar a análise estática de código. O <b>Code Climate</b> mantém uma nota, que varia de 0.0 até 4.0, que representa a qualidade do código do projeto. Essa nota é baseada em atributos do código, como: complexidade, duplicação, segurança e estilo. Além disso, uma lista de pendências a serem melhoradas é mantida pela ferramenta, a qual é atualizada a cada <i>commit</i> feito. Com base nessa nota e na lista de pendências, a equipe tomará medidas para resolver tais situações. Para verificar a nota do código do projeto, basta checar a <i>badge</i> na descrição do repositório.</p>

# 5. Deployment Automático

<p align = "justify"> Toda alteração feita na <i>master</i> (via <i>pull requests</i>) é colocada automaticamente em um servidor de homologação, com o auxílio da plataforma <b>Heroku</b>. Com as revisões dos <i>pull requests</i> feitas pela equipe de GPP e o auxílio da ferramenta de integração contínua <b>Travis CI</b>, as <i>builds</i> colocadas em homologação estarão, muito provavelmente, estáveis. <a href="http://murmuring-mountain-86195.herokuapp.com/">Link</a> para o servidor de homologação. </p>