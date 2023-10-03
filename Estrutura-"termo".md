A estrutura `<termo>` identifica um termo contido em uma lista de definição. Pode ser utilizada somente como um elemento filho da estrutura `<lista-definições>`. 

Geralmente, um termo é seguido por um elemento `<lista-definições/definição>`. 

Múltiplos `<termo>` na mesma linha indicam vários termos sendo definidos pelo próximo elemento `<lista-definições/definição>`.

# Exemplo

```xml
<lista-definicoes>
  <termo> LMHT </termo>
  <lista-definicoes/definicao>
    LMHT nada mais é do que HTML em português, usando um arquivo de transformação XSL para mudar nomes de tags e atributos.
  </lista-definicoes/definicao>

  <!-- Outros termos e definições -->
</lista-definicoes>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<termo>` é traduzido como [`<dt>`](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/dt).