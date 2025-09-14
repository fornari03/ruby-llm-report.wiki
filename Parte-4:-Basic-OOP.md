Este exercício abordou a orientação a objetos com herança e sobrescrita de métodos em Ruby.

[Código da Parte 4 no repositório](https://github.com/fornari03/ruby-llm-report/blob/main/src/ex4.rb)

O objetivo era duas classes, uma filha da outra, com métodos descritos na questão.

- Abordei a questão em duas etapas:
  - Primeiro implementei a classe `Dessert` com os atributos e métodos necessários
  - Depois implementei a classe `JellyBean`, que herda de `Dessert` e sobrescreve o método `delicious?`
- Usei a LLM para relembrar como fazer herança em Ruby, além de como definir getters e setters da forma clássica
- Abordei soluções clássicas, sem me preocupar muito em otimizações em Ruby

### Implementação Alternativa

Por ser uma implementação simples, não há muitas alternativas. A LLM sugeriu uma possível variação com `attr_accessor` para definir os getters e setters automaticamente, como mostrado abaixo:

```ruby
class Dessert
    attr_accessor :name, :calories

    def initialize(name, calories)
        @name = name
        @calories = calories
    end

    [...]
end