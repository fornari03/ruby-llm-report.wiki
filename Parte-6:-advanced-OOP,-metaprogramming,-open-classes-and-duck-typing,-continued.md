Este exercício é a continuação da ideia do exercício anterior, focando em metaprogramação e classes abertas em Ruby.

[Código da Parte 6 no repositório](https://github.com/fornari03/ruby-llm-report/blob/main/src/ex6.rb)

## a) Método `in`

O exercício pede a implementação de um método `in` para converter valores monetários entre diferentes moedas

- Adicionei um hash de conversão de moedas `Currencies` na classe `Numeric` (atributo da classe), funcionando como um "Enum" de moedas
- O método `method_missing` foi sobrescrito para capturar chamadas de métodos que correspondem a moedas, permitindo a conversão direta (ex: `5.dollars`)
- O método `in` foi implementado para converter o valor atual para a moeda desejada. O método lida com singular e plural de moedas, usando o `gsub` para remover o 's' final
- Em ambos os métodos, se a moeda não for reconhecida, chamamos `super` para manter o comportamento padrão


Para esse exercício, usei LLM para entender o que era `method_missing` e como ele poderia ser usado para capturar chamadas de métodos dinâmicos. A LLM gerou o código e eu a utilizei como tutor para me explicar o seu funcionamento.

### Implementação Alternativa

Pedi por outras soluções, até porque não fui capaz de pensar em uma solução alternativa. A LLM sugeriu o uso de `define_method` para criar métodos dinamicamente para cada moeda, mas isso não era tão flexível quanto a solução com `method_missing`, que lida com qualquer moeda definida no hash. Consegui entender o poder do `method_missing` e por que ele é útil para esse tipo de problema.


## b) Método `palindrome?` para Strings

Aqui, deveria ser implementado o método `palindrome?` da questão 1 para a classe `String`.

- Apenas adicionei o método `palindrome?` implementado à classe `String`

A LLM me disse que minha implementação estava correta e quando pedia por possíveis melhorias de implementação, o código era basicamente o mesmo, mudando nomes de variáveis.


## c) Método `palindrome?` para Enumerables

O exercício pede a implementação do método `palindrome?` para qualquer objeto que inclua o módulo `Enumerable`.

- Adicionei o método `palindrome?` ao módulo `Enumerable`, convertendo o objeto em um array e verificando se é igual ao seu reverso

A LLM não ajudou aqui também.