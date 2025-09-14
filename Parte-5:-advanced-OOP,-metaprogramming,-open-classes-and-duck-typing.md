Este exercício avançou em POO e introduziu metaprogramação, open classes e duck typing.

[Código da Parte 5 no repositório](https://github.com/fornari03/ruby-llm-report/blob/main/src/ex5.rb)

O objetivo deste exercício é criar um método `attr_accessor_with_history` que funcione de maneira semelhante ao `attr_accessor`, mas que também mantenha um histórico dos valores atribuídos a um atributo.

- Este método deve ser definido na classe `Class`, permitindo que qualquer classe use `attr_accessor_with_history` para definir atributos com histórico
- Primeiro, transformamos o nome do atributo em uma string e criamos os getters para o atributo e seu histórico
- Em seguida, usei `class_eval` que encontrei na internet para definir dinamicamente o método setter do atributo
- No setter, verificamos se o histórico já foi inicializado; se não, inicializamos com um array contendo `nil`; depois, adicionamos o novo valor ao histórico e atribuímos o valor ao atributo
- Uma classe de teste `Foo` foi criada para demonstrar o uso do `attr_accessor_with_history`

Para esse exercício, usei bastante LLM para ajudar na implementação, especialmente para entender como usar `class_eval` e interpolação de strings para definir métodos dinamicamente.

### Implementação Alternativa

A LLM sugeriu uma abordagem alternativa usando `define_method`:

```ruby
class Class
    def attr_accessor_with_history(attr_name)
        attr_name = attr_name.to_s
        attr_reader attr_name
        attr_reader attr_name + "_history"
        define_method("#{attr_name}=") do |value|
            @#{attr_name}_history ||= [nil]
            @#{attr_name}_history << value
            instance_variable_set("@#{attr_name}", value)
        end
    end
end
```

**Vantagens**: mais idiomático e seguro, evitando problemas de injeção de código

**Desvantagens**: poderia ser considerado menos intuitivo para quem não está familiarizado com `define_method`, mas eu particularmente preferi essa abordagem