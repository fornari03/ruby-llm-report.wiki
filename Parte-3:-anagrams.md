Este exercício abordou o agrupamento de anagramas em uma lista de palavras. A LLM foi útil para sugerir o uso de métodos da linguagem para simplificar o código.

[Código da Parte 3 no repositório](https://github.com/fornari03/ruby-llm-report/blob/main/src/ex3.rb)

O objetivo era agrupar palavras que são anagramas umas das outras.

- Utiliza um `Hash` pra mapear palavras ordenadas (ignorando maiúsculas/minúsculas) pra listas de anagramas
- Para cada palavra, ordena as letras e usa como chave no hash.
- Ao final, retorna apenas os valores do hash, que são os grupos de anagramas.

Não precisei de muita ajuda da LLM, mas ela sugeriu o uso de `downcase.chars.sort` para normalizar as palavras.

### Implementação Alternativa

```ruby
def combine_anagrams(words)
    words.group_by { |word| word.downcase.chars.sort.join }.values
end
```

**Vantagens**: mais concisa e aproveita o método `group_by` do Ruby

**Desvantagens**: menos clara pra quem não tá familizado com `group_by` no Ruby, que é meu caso