https://github.com/TecProgGrupo3-12015/TEM-DF/blob/master/style_sheet_ruby.md
https://github.com/bbatsov/rails-style-guide#shared-instance-variables
USAR COMO EXEMPLOS

**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
03/04/2017 | 1.0      | Inicio da Folha de Estilo | Victor

## Sumário
1. Marcadores

## 1. Objetivo

Este documento tem como objetivo deixar explicito como o software Escola-X deve ser programado. Aqui será mostrado como uma variável deve ser declarada, comentários, definição dos métodos,marcadores, 

## 2. Como Deve Ser Feito

A linguagem utilizada neste projeto é o Ruby com o framework Rails. Como uma boa prática de programação todos os métodos, marcadores, variáveis , classes, constantes, **(continuar colocando exemplos)** , devem seguir o idioma padrão da linguagem, neste caso o inglês. 

## 3. Marcadores

No inicio de toda classe deve conter o nome e a descrição da classe. Segue o modelo abaixo como exemplo : 
```ruby
# File name: comments_controller.rb
# Class name: CommentsController
# Description: Controller used to communicate with the view highways/show
```

## 4. Indentação e Espaçamento

O nível de recuo deve ser de apenas dois espaços em vez do TAB. Esse é o padrão da linguagem Ruby. Cada linha deve possuir no máximo 80 caracteres e toda vez que se finalizar um método deve se pular apenas uma linha de um método para outro.

```ruby
#Exemplo Ruim
def enterprise_group_ranking

  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end
def payment_group_ranking

  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end

#Exemplo Bom
def enterprise_group_ranking
  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end

def payment_group_ranking
  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end
```
* Apenas uma estrutura por linha

```ruby
#Exemplo Ruim
puts 'testcase'; # O Ruby não precisa de ponto e virgula.

puts 'test'; puts 'case' # Duas expressões na mesma linha.

#Exemplo Bom
puts 'testcase'

puts 'test'
puts 'case'
```

* As classes não podem ser definidas em apenas uma linha.

```ruby
#Exemplo Ruim
PersonClass = Class.new(Person)

#Exemplo Bom
class Person < ActiveRecord::Base
    
end
```

* Os métodos não podem ser definidos em apenas uma linha.

```ruby
#Exemplo Ruim
def refresh!; something; something_else; end

#Exemplo Bom
def refresh!
  sactionType = SanctionType.find_by_description(self.description)
end
```

* Usar espaços após:
  * Vírgulas
  * Dois pontos
  * Operadores
  * Os espaços também são usados antes dos operadores.
  * Não pode ter espaço entre o "!"

  Nenhum espaço é usado depois!

OBS: Em caso de strings simples ou para mostrar apenas mensagens deve usar o espaçamento.

```ruby
#Exemplo Ruim
array = [ element1, element2, element3 ]

puts "(I'm a string)"
puts "[I'm a string]"
puts "{I'm a string}"

range1 = ( 1 .. 10 )

exponent_variable = 2 ** 5

false_boolean = ! true

#Exemplo Bom
array = [element1,element2,element3]

puts "( I'm a word )"
puts "[ I'm a string ]"
puts "{ I'm a string }"

range1 = (1..10)

exponent_variable = 2**5

false_boolean = !true
```
* O simbolo de comparação deve possuir espaços antes e depois da estrutura.
* O ```when``` não pode estar no mesmo nível de indentação da estrutura ```case```.

```ruby
#Exemplo Ruim
case
when variable.action == ''
  puts 'Case 1'
when variable.action == 'variable_action'
  puts 'Case 2'
when variable.action == 'wrong_variable_action'
  puts 'Case 3'
else
  variable.action
end

#Exemplo Bom
case
  when variable.action == ''
    puts 'Case 1'
  when variable.action == 'variable_action'
    puts 'Case 2'
  when variable.action == 'wrong_variable.action'
    puts 'Case 3'
else
  variable.action
end
```

* Para chamada de métodos, caso a quantidade de parâmetros ultrapasse os 80 caracteres, pule uma linha e os deixe indentados.

```ruby
#Exemplo Ruim
def a_simple_method ( argument_one, argument_two, argument_three, argument_four,argument_five, argument_six, argument_seven)
  
end

#Exemplo Bom
def a_simple_method ( argument_one,
                      argument_two,
                      argument_three,
                      argument_four,
                      argument_five,
                      argument_six,
                      argument_seven )
  
end
```

# 5. Sintaxe

* Como uma boa prática de programação, todas as variáveis devem ser inicializadas.

```ruby
#Exemplo Ruim
user_name
user_age

#Exemplo Bom
user_name = ""
user_age = 0 
```

*