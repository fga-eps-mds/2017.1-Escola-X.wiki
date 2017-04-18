### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| --- | --- | --- | --- |
| 25/03/2017 | 0.1 | Criação do documento com template | André de Sousa |
| 27/03/2017 | 0.2 | Feita seção 1 | André de Sousa |
| 28/03/2017 | 0.3 | Feitas seções 3, 5, 9 e 10 | Guilherme Willer |
| 29/03/2017 | 0.4 | Feitas seções 2.2, 3  e 6 | Matheus Batista |
| 29/03/2017 | 0.5 | Feita seções 2.3 e 2.4 | Emanoel Belchior |
| 30/03/2017 | 0.6 | Correções em todas as seções | André de Sousa |
| 30/03/2017 | 0.7 | Seção 6 | André de Sousa, Guilherme Willer |
| 30/03/2017 | 1.0 | Liberação baseline | André de Sousa |
| 06/04/2017 | 1.1 | Parágrafos justificados | Emanoel Belchior |
| 18/04/2017 | 1.2 | Revisão | André de Sousa |

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#1-introdu%C3%A7%C3%A3o)  
  1.1. [Finalidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#11-finalidade)  
  1.2. [Escopo](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#12-escopo)  
  1.3. [Definições, Acrônimos e Abreviações](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)  
  1.4. [Referências](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#14-refer%C3%AAncias)  
  1.5. [Visão Geral](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#15-vis%C3%A3o-geral)  
2. [Usabilidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#2-usabilidade)  
  2.1. [Entrada dos alunos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#21-entrada-dos-alunos)  
  2.2. [Facilidade de uso](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#22-facilidade-de-uso)  
  2.3. [Relevância de usabilidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#22-facilidade-de-uso)  
  2.4. [Eficácia](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#24-efic%C3%A1cia)  
3. [Confiabilidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#3-confiabilidade)  
  3.1. [Garantia de funcionamento em tempo integral](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#31-garantia-de-funcionamento-em-tempo-integral)  
  3.2. [Garantia de armazenamento de dados](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#32-garantia-de-armazenamento-de-dados)  
  3.3. [Garantia de segurança no armazenamento de dados](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#33-garantia-de-seguran%C3%A7a-no-armazenamento-de-dados)  
  3.4. [Garantia de segurança nos dados informados](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#34-garantia-de-seguran%C3%A7a-nos-dados-informados)  
4. [Suportabilidade](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#4-suportabilidade)  
  4.1. [Suportabilidade para Chrome](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#4-suportabilidade)  
5. [Restrições de Design](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#5-restri%C3%A7%C3%B5es-de-design)  
  5.1. [Interface Responsiva](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#51-interface-responsiva)  
6. [Componentes Comprados](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#6-componentes-comprados)  
7. [Interfaces](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#7-interfaces)  
  7.1. [Interfaces de Usuário](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#71-interfaces-de-usu%C3%A1rio)  
  7.2. [Interfaces de Hardware](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#72-interfaces-de-hardware)  
  7.3. [Interfaces de Software](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#73-interfaces-de-software)  
8. [Observações Legais, Direitos Autorais](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Especifica%C3%A7%C3%A3o-Suplementar#8-observa%C3%A7%C3%B5es-legais-direitos-autorais)  

***

# 1. Introdução

## 1.1 Finalidade

<p align="justify">Este artefato possui como finalidade a documentação das especificações suplementares e requisitos não funcionais relacionados ao projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de <i>Software</i> e Gestão de Portfólios e Projetos de <i>Software</i> no primeiro semestre do ano de 2017, que possui principal cliente a coordenação da escola CEM 01 do Gama.</p>

## 1.2 Escopo

<p align="justify">Este artefato documenta os requisitos não funcionais a serem implementados na solução em <i>software</i>, abrangendo assim assuntos relacionados às funcionalidades não utilizáveis como desempenho e qualidade.</p>

## 1.3 Definições, Acrônimos e Abreviações

<p align="justify">Alguns dos acrônimos, definições e abreviações usados neste documento são:</p>

- CEM 01 - Centro de Ensino Médio 01 do Gama (CG).
- DF - Distrito Federal.
- MDS - disciplina Métodos de Desenvolvimento de Software.
- GPP - disciplina Gestão de Portfólios e Projetos de Software.
- MVC - Arquitetura padrão <i>Model View Controller</i>.
- HTML - <i>HyperText Markup Language</i>, linguagem padrão para construção de páginas web.
- SMS - <i>Short Message Service</i>.
- RoR - <i>Ruby on Rails, framework</i> de criação de aplicações web.
- UX - <i>User Experience</i>, refere-se à experiência do usuário ao usar a aplicação, como por exemplo uma interface amigável e conforto visual.

## 1.4 Referências

<p align="justify">Este documento faz referência aos seguintes links e/ou documentos:</p>

- Documento de visão;
- Licenças GNU - http://www.gnu.org/licenses

## 1.5 Visão Geral

<p align="justify">O documento está organizado da seguinte maneira: na seção 2 serão listados os requisitos de usabilidade da aplicação; na seção 3 estão descritos os requisitos de confiabilidade; na seção 4 os requisitos de desempenho da solução; na seção 5 está especificado os requisitos de suportabilidade; na seção 6 as restrições de design; nas seções 7 e 8 estão listados os requisitos de sistema de ajuda e suporte e de componentes comprados para que o software funcione corretamente; a seção 9 define as interfaces do sistema; na seção 10 estão as observações legais perante ao software e na seção 11, que é a última, os padrões aplicáveis ao software.</p>

# 2. Usabilidade

## 2.1 Entrada dos alunos

<p align="justify">Os alunos deverão receber da direção uma carteirinha com um código de barras impresso para realizarem o <i>check-in</i> e <i>check-out</i> na escola. Para validar sua entrada ou saída o aluno deverá colocar sua carteirinha em frente ao leitor instalado na escola.</p>

## 2.2 Facilidade de uso

<p align="justify">O sistema será simples e intuitivo de forma que possa ser utilizado sem nenhum tipo de treinamento prévio. Com interfaces trabalhadas para oferecer responsividade e uma melhor UX.</p>

## 2.3 Relevância de usabilidade

<p align="justify">O sistema contém apenas soluções relevantes e funções efetivamente utilizadas e/ou consideradas úteis para os usuários.</p>

## 2.4 Eficácia

<p align="justify">As interações dos usuários com o software são minimamente reduzidas e intuitivas visando a diminuição do tempo gasto realizando as operações desejadas.</p>

# 3. Confiabilidade

## 3.1 Garantia de funcionamento em tempo integral

<p align="justify">A aplicação deve funcionar 24 horas por dia, 7 dias na semana. Enquanto o dispositivo utilizando da aplicação estiver conectado à internet.</p>

## 3.2 Garantia de armazenamento de dados

<p align="justify">A aplicação deve manter todos os dados referentes ao corpo docente, responsáveis e alunos de modo que não seja necessário o recadastramento.</p>

## 3.3 Garantia de segurança no armazenamento de dados

<p align="justify">O sistema deve manter todas as informações cadastradas de modo que não possam ser acessados por usuários não autorizados para fins maliciosos.</p>

## 3.4 Garantia de segurança nos dados informados

<p align="justify">Não deve haver erros nos dados informadas ao usuário.</p>

# 4. Suportabilidade

## 4.1 Suportabilidade para Chrome

<p align="justify">A aplicação deverá funcionar plenamente no navegador Google Chrome versão 57.0.2987.110 ou superiores.</p>

# 5. Restrições de Design

## 5.1 Interface Responsiva

<p align="justify">A interface do sistema deverá se adequar a qualquer tamanho de tela para otimizar a utilização e proporcionar uma UX melhor ao usuário.</p>

# 6. Componentes Comprados

- Leitor Fixo Honeywell Solaris MS7820 Laser (Metrologic) - USB

# 7. Interfaces

## 7.1 Interfaces de Usuário

- Tela de login
- Tela de perfil: Alunos
- Tela de perfil: Professores
- Tela de perfil: Direção
- Tela de cadastro
- Tela de alteração
- Tela de consulta: Alunos

## 7.2 Interfaces de Hardware

- Smartphones.
- Tablets.
- Notebooks.
- Computadores de mesa, ou Desktops.

## 7.3 Interfaces de Software

- Todos os sistemas operacionais que possuem suporte a navegadores e acesso a internet.
- Navegadores de internet, sendo recomendado o Google Chrome versão 57.0.2987.110 ou superiores.

# 8. Observações Legais, Direitos Autorais

<p align="justify">Este programa é um software livre; você pode redistribuí-lo e/ou modificá-lo sob os termos da Licença Pública Geral GNU como publicada pela Fundação do Software Livre (FSF); na versão 3 da Licença, ou (a seu critério) qualquer versão posterior.</p>
<p align="justify">Este programa é distribuído na esperança de que possa ser útil, mas SEM NENHUMA GARANTIA; sem uma garantia implícita de ADEQUAÇÃO a qualquer MERCADO ou APLICAÇÃO EM PARTICULAR. Veja a Licença Pública Geral GNU para mais detalhes.</p>
<p align="justify">Você deve ter recebido uma cópia da Licença Pública Geral GNU junto com este programa. Se não, veja <a href="http://www.gnu.org/licenses">http://www.gnu.org/licenses</a>.</p>