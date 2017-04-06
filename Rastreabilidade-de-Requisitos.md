|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|04/05/2017|1.0|Criação do Documento|Victor|
|04/05/2017|1.1|Definição do problema e necessidades|Victor|

## Sumário

## 1. Introdução

Este documento tem o objetivo de deixar explicito a dependência entre os requisitos para no contexto do projeto Escola-X. Neste documento será o identificado o problema, relaciona-lo as necessidades, os requisitos e aos casos de uso levantados para o sistema.

## 2. Abreviações

PR - Problema

NE - Necessidade

## 3. Definição do Problema

|ID|O Problema|Afeta|Cujo Impacto|Uma boa Solução seria|
|-------------|----------|-----|------------|---------------------|
|PR1|O problema de se controlar a assiduidade dos alunos no colégio CEM 01 do Gama|Afeta o corpo docente do colégio. O colégio tem a necessidade de controlar a presença dos alunos e para isso paga uma empresa terceirizada|Cujo impacto é a escola se tornar refém das imposições do serviço prestados por terceiros|Uma boa solução seria o desenvolvimento de um software que auxilie o colégio em sua dificuldade de controlar a assiduidade dos alunos de maneira gratuita|

## 4. Identificar Necessidades

|ID| Necessidade | Solução Atual| Solução Proposta |
|--|-------------|--------------|------------------|
|NE1| Controlar a entrada e saída dos alunos| Uso de um software terceirizado que auxilia saber se o aluno foi ou não para o colégio| Construir um sistema gratuito que auxilie no controle da assiduidade dos alunos|
|NE2| Controlar os dados dos alunos | O software terceirizado controla todos os dados de maneira unilateral | Fazer um software que permita o colégio possuir controle sobre todos os dados dos alunos |
|NE3| Controlar os responsáveis dos alunos, para que estes tenham um relatório sobre a situação escolar de seus dependentes | É enviado apenas uma mensagem para os pais via SMS para alertar-los sobre ida ou não para o colégio | Deixar os pais visualizarem os campos de nota, presença e notificações de seus dependentes |
|NE4| Controlar as notificações enviadas aos responsáveis | É enviado apenas uma mensagem para os pais via SMS para alertar-los sobre ida ou não para o colégio | Permitir com que o diretor possa enviar notificações para os pais, alertando os sobre advertências, suspensões, reuniões de pais e eventos escolares |
|NE5| Controlar o corpo docente | Não é permitido pelo software atual adicionar ou remover membros do corpo docente | Permitir com que o diretor possa adicionar,remover,pesquisar e alterar os dados do corpo docente|
|NE6| Controlar o controle de login | Apenas o diretor pode realizar login | Permitir com que o diretor,responsável e o aluno possam ter contato com as informações dos alunos |
|NE7| Controlar a procura dos alunos | O sistema atual não permite com que ninguém possa procurar alunos | Permitir com que o diretor,responsável e o aluno possam ver as informações do aluno correspondente. O responsável só pode ver as informações dos dependentes, e os alunos só podem ver suas informações|
|NE8| Controlar as mensagens enviadas aos responsáveis sobre a assiduidade dos alunos | O sistema atual permite que seja enviada apenas mensagens de entrada e saída dos alunos| Permitir com que seja enviada mensagem SMS alertando a entrada e saída dos alunos|

