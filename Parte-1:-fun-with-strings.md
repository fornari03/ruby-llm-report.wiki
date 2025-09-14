# Parte 1: fun-with-strings

Nesta primeira parte, os desafios envolviam manipulação de texto, um ponto forte das LLMs. Usei a ferramenta para refinar a lógica, principalmente no que diz respeito a expressões regulares. Já havia usado LLM em outras situações para Regex e o resultado sempre foi extremamente satisfatório.

[Código da Parte 1 no repositório](https://www.google.com/search?q=https://github.com/fornari03/ruby-llm-report/blob/main/ex1.rb)

## a) Verificador de Palíndromo

A ideia foi limpar a string de tudo o que não importa para a verificação e depois simplesmente comparar a string "limpa" com sua versão invertida.

- `string.to_s`: converte a entrada para string

- `.downcase`: converte tudo para minúsculas

- `.gsub(/\W/, '')`: **sugestão da LLM**, usar \W, uma expressão regular que significa "qualquer caractere que não seja uma letra, número ou underline"

- `processed_string == processed_string.reverse`: compara a string com sua inversa, se forem iguais, é palíndromo

### Implementações Alternativas

Perguntei à LLM como eu poderia resolver isso de uma outra forma.

Alternativa Imperativa (com loop):

```ruby
def palindrome_imperative?(string)
  processed_string = string.to_s.downcase.gsub(/\W/, '')
  len = processed_string.length
  # Compara o primeiro caractere com o último, o segundo com o penúltimo, etc.
  (0...len / 2).each do |i|
    if processed_string[i] != processed_string[len - 1 - i]
      return false
    end
  end
  true
end
```

Vantagens: nãp usa o método de inversão, podendo ser mais eficiente para strings com tamanho grande

Desvantagens: é mais verboso e menos legível na minha opinião

## b) Contador de Palavras

- .scan(/\b\w+\b/): pedi ao LLM a "melhor forma de extrair todas as palavras de uma string em Ruby" e ela me retornou o método scan com a regex \b\w+\b. \w+ captura sequências de caracteres de palavras, e \b garante que estamos pegando apenas palavras inteiras (evita substrings). O resultado é um array de palavras.

- .tally: pensei em fazer um Hash e iterar sobre o array para contar, mas a LLM sugeriu o .tally. Este método já transforma um array em um Hash de contagem de frequência.

### Implementações Alternativas

Perguntei ao LLM: "E se eu não quisesse usar o método tally?"

Alternativa:

```
def count_words_classic(string)
  words = string.to_s.downcase.scan(/\b\w+\b/)
  # each_with_object cria um objeto (um Hash com valor padrão 0)
  # e o passa para cada iteração do loop.
  words.each_with_object(Hash.new(0)) do |word, counts|
    counts[word] += 1
  end
end
```

Vantagens: funciona em versões mais antigas do Ruby e é uma técnica muito útil de se conhecer

Desvantagens: um pouco mais verboso que .tally, mas ainda assim bastante legível