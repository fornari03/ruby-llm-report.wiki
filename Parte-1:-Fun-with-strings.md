Nesta primeira parte, os desafios envolviam manipulação de texto, um ponto forte das LLMs. Usei a ferramenta principalmente no que diz respeito a expressões regulares. Já havia usado LLM em outras situações para Regex e o resultado sempre foi extremamente satisfatório.

[Código da Parte 1 no repositório](https://www.google.com/search?q=https://github.com/fornari03/ruby-llm-report/blob/main/src/ex1.rb)

## a) Verificador de Palíndromo

A ideia foi limpar a string de tudo o que não importa para a verificação e depois simplesmente comparar a string "limpa" com sua versão invertida.

- `.downcase`: converte tudo para minúsculas

- `gsub(/[^a-z0-9]/, '')`: **sugestão da LLM**, substitui caracteres que não sejam letras ou números pela string vazia 

- `letters == letters.reverse`: compara a string com sua inversa, se forem iguais, é palíndromo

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

- `.scan(/\b[a-z0-9]+\b/)`: pedi ao LLM a "melhor forma de extrair todas as palavras de uma string em Ruby" e ela sugeriu o método `scan` com uma expressão regular. Aqui, usamos `/\b[a-z0-9]+\b/`, que captura apenas sequências de letras minúsculas e dígitos (`[a-z0-9]+`), delimitadas por fronteiras de palavra (`\b`). O resultado é um array contendo todas as palavras normalizadas (em minúsculas).

- `Hash.new(0)` + `each`: em vez de usar o método `.tally` (desconhecia até o momento), optei por criar manualmente um hash com valor padrão `0` e iterar sobre as palavras. A cada ocorrência, incrementava o contador correspondente.

### Implementações Alternativas

Perguntei ao LLM: "Existe alguma forma mais direta pra fazer isso em Ruby?"

Alternativa com `.tally` (Ruby 2.7+):

```ruby
def count_words_tally(string)
  words = string.downcase.scan(/\b[a-z0-9]+\b/)
  words.tally
end
