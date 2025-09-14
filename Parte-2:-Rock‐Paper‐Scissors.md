Este exercício introduziu o tratamento de erros e o conceito de recursão. A LLM foi útil para estruturar a lógica de forma clara e sugerir abordagens mais elegantes.

[Código da Parte 2 no repositório](https://github.com/fornari03/ruby-llm-report/blob/main/src/ex2.rb)

## a) Vencedor de um Jogo

O objetivo era determinar o vencedor de uma partida, validando a entrada e tratando casos inválidos.

- `raise ... unless`: valida jogos com somente 2 jogadores
- `.include?`: valida estratégias permitidas (R, P, S)
- Faz a comparação das estratégias com `if` e `||` para determinar o vencedor

Não pedi ajuda da LLM para essa parte, pois achei simples o suficiente para implementar diretamente.

## b) Vencedor de um Torneio

O desafio era processar um torneio aninhado até encontrar o campeão.

* **Recursão**:

  * Caso base: se a entrada já é um jogo, resolve diretamente com `rps_game_winner`.
  * Passo recursivo: se a entrada for um torneio, resolve cada metade e depois joga os vencedores um contra o outro.

### Implementações Alternativas

**Versão iterativa (loop while):**

```ruby
def rps_tournament_iterative(tournament)
  winners = tournament
  while winners.first.first.is_a?(Array)
    winners = winners.map { |game| rps_tournament_winner(game) }
  end
  rps_game_winner(winners)
end
```

**Vantagens**: evita risco de stack overflow em torneios muito grandes

**Desvantagens**: menos natural para representar a estrutura aninhada do problema
