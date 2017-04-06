**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
03/04/2017 | 1.0      | Inicio da Folha de Estilo | Victor Hugo
03/04/2017 | 1.1      | Finalizando a Folha de Estilo | Lucas Mattioli
04/04/2017 | 1.2      | Sumário e Referências | Victor Hugo

## Sumário
1. [Objetivo](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#1-objetivo)
2. [Como Deve Ser Feito](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#2-como-deve-ser-feito)
3. [Marcadores](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#3-marcadores)
4. [Indentação e Espaçamento](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#4-indenta%C3%A7%C3%A3o-e-espa%C3%A7amento)
5. [Sintaxe](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#5-sintaxe)
6. [Nomenclatura](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#6-nomenclatura)
7. [Comentários](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#7-coment%C3%A1rios)
8. [Classes e Métodos](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#8-classes-e-m%C3%B3dulos)
9. [Exceções](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#9-exce%C3%A7%C3%B5es)
10. [Coleções](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#10-cole%C3%A7%C3%B5es)
11. [Referências](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Folha-de-Estilo#11-refer%C3%AAncias)

## 1. Objetivo

<p align="justify"> Este documento tem como objetivo deixar explicito como o software Escola-X deve ser programado. Aqui será mostrado como uma variável deve ser declarada, comentários, definição dos métodos,marcadores, 

## 2. Como Deve Ser Feito

<p align="justify"> A linguagem utilizada neste projeto é o Ruby com o framework Rails. Como uma boa prática de programação todos os métodos, marcadores, variáveis , classes, constantes, exceções, coleções, nomenclatura, sintaxe e os comentários devem seguir o idioma padrão da linguagem, neste caso o inglês. 

## 3. Marcadores

No inicio de toda classe deve conter o nome e a descrição da classe. Segue o modelo abaixo como exemplo : 
```ruby
# File name: comments_controller.rb
# Class name: CommentsController
# Description: Controller used to communicate with the view highways/show
```

## 4. Indentação e Espaçamento

<p align="justify"> O nível de recuo deve ser de apenas dois espaços em vez do TAB. Esse é o padrão da linguagem Ruby. Cada linha deve possuir no máximo 80 caracteres e toda vez que se finalizar um método deve se pular apenas uma linha de um método para outro.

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

## 5. Sintaxe

* Como uma boa prática de programação, todas as variáveis devem ser inicializadas.

```ruby
#Exemplo Ruim
user_name
user_age

#Exemplo Bom
user_name = ""
user_age = 0 
```

* Apenas construtores e constantes podem utilizar o :: . Invocações de métodos não podem ser chamados com o :: 
```ruby
#Exemplo Ruim
PersonClass::person_class_method

#right
PersonClass.person_class_method
EnterpriseModule::EnterpriseSomeClass::SOME_CONST
```

* Os parâmetros de encerramento (end) tem que ser definidos ao final de cada instrução.
```ruby
#Exemplo Ruim
def last_sanction
  sanctions = [ "section1","section2","section3" ]

  for sanction in sanctions
    puts sanction
  end
end

#Exemplo Bom
def last_sanction
  sanctions = ["section1", "section2", "section3" ]

  sanctions.each do |sanction|
    puts sanction
  end
end
```

* A estrutura de condição if/else devem ser feitas na mesma linha, e utilizando o parêntese.
```ruby
#Exemplo Ruim
if 5 > 4
  puts "It's true"
end

#Exemplo Bom
if ( 5 > 4 )
  puts "It's true"
end
```
 
* Os operadores && e || não devem ser utilizados. Nesse caso os operadores devem ser escritas como "and" e "or".
```ruby
#Exemplo Ruim
if ( 5 > 4 && 6 > 5 )
  puts "It's true"
end

if ( 5 > 4 || 6 > 5 )
  puts "It's true"
end

#Exemplo Bom
if ( 5 > 4 and 6 > 5 )
  puts "It's true"
end

if ( 5 > 4 or 6 > 5 )
  puts "It's true"
end
``` 

* <p align="justify"> Parênteses em torno de parâmetros de métodos que fazem parte de um DSL interno do Ruby on Rails, como Rake, Rails ou RSpec, métodos que têm um status de palavra-chave em Ruby, como attr_reader ou puts e métodos de acesso de atributo, devem ser omitidos. Em quaisquer outros métodos, os parênteses devem ser usados em torno de parâmetros.

```ruby
#Exemplo Ruim
class Payment
  attr_reader( :name, :date )
  # content starts here
end

#Exemplo Bom
class Payment
  attr_reader :value, :date
  # content starts here
end
```

## 6. Nomenclatura

* Todas as variáveis do projeto devem ser em inglês.
* Os nomes das classes devem seguir o CamelCase.
* O snake_case devem ser utilizados como:
  * simbolos
  * métodos
  * variáveis
  * nomes de arquivos
  * nomes de diretórios

```ruby
#Exemplo Ruim
def LastPayment
  puts paymentVariable
end

#Exemplo Bom
def last_payment
  puts payment_variable
end
```

```ruby
#Exemplo Ruim
sanctioType.rb
#Exemplo Bom
sanction_type.rb
```

```ruby
#Exemplo Ruim
App/allModels/sanction_type.rb

#Exemplo Bom
app/all_models/sanction_type.rb
```

```ruby
#Exemplo Ruim
class User_controller < ActiveRecord::Base
  #class content
end

#Exemplo Bom
class UserController < ActiveRecord::Base
  # class content
end
```
* ```SCREAMING_SNAKE_CASE``` é usado para constantes e variáveis globais.

```ruby
#Exemplo Ruim
constant_sanction = "I'm a constant"

#Exemplo Bom
CONSTANT_SANCTION = "I'm a constant"
```


## 7. Comentários

* Use comentários de bloco em vez de comentários de linha.

```ruby
#Exemplo Ruim
=begin
comment line
another comment line
=end

#Exemplo Bom
# Aaaaa.
# Comment line.
# Another comment line.
```

* Os comentários devem ser escritos em inglês, assim como o código.
* Comentários maiores que uma palavras devem ser capitalizados e devem terminar com um ponto final. Um espaço deve ser utilizado após um ponto final.

```ruby
#Exemplo Ruim

# i'm a long comment, you should've notice that my lenght is being
# greater quickly

#Exemplo Bom

# I'm a long comment, you should've notice that my lenght is being
# Greater quickly.
```

## 8. Classes e Módulos

* <p align="justify"> Classes devem seguir uma estrutura consistente. Caso as propriedades a seguir existam, a sua ordem deve ser a seguinte: _includes_, classes internas, constantes, macros, métodos de classe públicos, inicializações, métodos de instância públicos, métodos _protected_ e métodos _private_.

```ruby
class Payment
  # extends/includes
  extend SomeModule
  include AnotherModule

  # inner classes
  CustomErrorKlass = Class.new(StandardError)

  # constants are next
  SOME_CONSTANT = 20

  # afterwards we have attribute macros
  attr_reader :name

  # followed by other macros (if any)
  validates :name

  # public class methods are next in line
  def self.some_method
  # content starts here
end

  # initialization goes between class methods and other instance methods
  def initialize
    # content starts here
  end

  # followed by other public instance methods
  def some_method
    # content starts here
  end

  # protected and private methods are grouped near the end
  protected

  def some_protected_method
     # content starts here
  end

  private

  def some_private_method
     # content starts here
  end

end
```

* Classes de multi-linhas não devem ser aninhadas. Em vez disso, cada classe deve ter seu próprio arquivo.

```ruby
#Exemplo Ruim
# foo.rb
class User
  class Payment
    # 30 methods inside
end

class State
  # 20 methods inside
    end
  # 30 methods inside
end

#Exemplo Bom
# foo.rb
class User
  # 30 methods inside
end

# foo/bar.rb
class User
    class Payment
        # 30 methods inside
    end
end

# foo/car.rb
class User
  class State
    # 20 methods inside
  end
end
```

* <p align="justify"> Módulos devem ser preferidos em vez de classes, caso estas tenham apenas métodos. Uma classe deve ser criada apenas se sua existência fizer sentido.

```ruby
#Exemplo Ruim
class UserClass
  def self.some_method
    # content starts here
  end

  def self.some_other_method
    # content starts here
  end
end

#Exemplo Bom
module SomeModule
  module_function

  def some_method
    # content starts here
  end

  def some_other_method
    # content starts here
  end
end
```

* As funções attrs devem ser usadas para definir _accessors_ e _mutators_ triviais.

```ruby
#Exemplo Ruim
class OneClass
  def initialize(value, date)
    @date = date
    @date = date
  end

  def value
    @value
  end

  def date
    @date
  end

end

#Exemplo Bom
class OneClass
  attr_reader :value, :date

  def initialize(value, date)
    @value = value
    @date = date
  end

end
```

* `attr_reader` e `attr_accessor` devem ser usados em vez de `attr`.

```ruby
#Exemplo Ruim
attr :value, true
attr :one, :two, :three

#Exemplo Bom
attr_accessor :value
attr_reader :one, :two, :three
```

* Variáveis de classe @@ não devem ser utilizadas.

* Camadas de visibilidades (_public_, _private_, _protected_) devem ser usadas de maneira concisa.

* A visibilidade de um método deve ser identada no mesmo level do método que ela aplica a. Uma linha em branco deve ser usada acima e abaixo da visibilidade.

```ruby
class Payment
  def public_method
    # content starts here
  end

  private

  def another_private_method
    # content starts here
    end

end
```

* `self.method` deve ser utilizado para definir métodos de classe.

```ruby
class User
  self.user_self_method
    # content starts here
  end

end
```

## 9. Exceções

* <p align="justify"> Exceções devem ser sinalizadas com o método `fail`. Tal método deve ser apenas utilizado em uma exceção com significado definido. 

```ruby
#Exemplo Ruim
fail PaymentException.new('message')
# Note that there is no way to do `fail SomeException.new('message'), backtrace`.

#Exemplo Bom
fail PaymentException, 'message'
# Consistent with `fail SomeException, 'message', ba´cktrace`.
```

## 10. Coleções

* Notações de criação de _array_ e _hash_ devem ser utilizadas na sua forma literal.

```ruby
#Exemplo Ruim
array = %w(here have an array)

#Exemplo Bom
array = [ 'here',  'have',  'an', 'array' ]
```

* Vírgula depois do último item de um container não deve ser utilizada. 

```ruby
#Exemplo Ruim
array = [ 'here',  'have',  'an', 'array
', ]

#Exemplo Bom
array = [ 'here',  'have',  'an', 'array' ]
```

* Símbolos devem ser utilizados como chaves de uma hash em vez de uma string, a não ser que exista um bom motivo para tal.

```ruby
#Exemplo Ruim
hash = { 'key1' => 1, 'key2' => 2, 'key3' => 3 }

#Exemplo Bom
hash = { key1: 1, key2: 2, key3: 3 }
```

## 11. Referências

* Disponível em <[https://github.com/bbatsov/ruby-style-guide](https://github.com/bbatsov/ruby-style-guide)>. Acesso em

* Disponível em <[https://github.com/TecProgGrupo3-12015/TEM-DF/blob/master/style_sheet_ruby.md](https://github.com/TecProgGrupo3-12015/TEM-DF/blob/master/style_sheet_ruby.md)>. Acesso em 

* Disponível em <[https://github.com/bbatsov/rails-style-guide#shared-instance-variables](https://github.com/bbatsov/rails-style-guide#shared-instance-variables)>. Acesso em

* Disponível em <[https://github.com/Tecprog-Grupo6/cook.me/wiki/Styleguide](https://github.com/Tecprog-Grupo6/cook.me/wiki/Styleguide)>. Acesso em