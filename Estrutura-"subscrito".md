A estrutura `<subscrito>` especifica o texto embutido que deve ser exibido como subscrito. Os subscritos normalmente são renderizados com uma linha de base reduzida usando texto menor.

`<subscrito>` deve ser usado apenas por motivos tipográficos – ou seja, para alterar a posição do texto para cumprir convenções ou padrões tipográficos, e não apenas para fins de apresentação ou aparência.

Por exemplo, usar `<subscrito>` para estilizar o nome de uma empresa que usa linhas de base alteradas em sua [marca nominativa](https://en.wikipedia.org/wiki/Wordmark) não seria apropriado; em vez disso, deve ser usado CSS.

# Exemplo

```xml
<p>
   De acordo com os cálculos de Nakamura, Johnson e Mason<subscrito>1</subscrito> isso
   resultará na aniquilação completa de ambas as partículas.
</p>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<subscrito>` é traduzido em HTML como [`<sub>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/sub).