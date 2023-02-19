Agrupa um conteúdo especifico dentro de uma tabela `<tabela>`, seguindo os mesmos modelos da estrutura padrão `<lmht>`, assim sendo utilizado de princípío similar a estrutura `<corpo>`, porém aplicado a estrutura `<tabela>` e não em `<lmht>`.

É importante a estrutura `<corpo-tabela>` armazenar uma ou mais estruturas `<linha>`.

Além disso, deverá ser usado no seguinte contexto: inserida dentro da estrutura`<tabela>`, ao lado da estrutura `<grupo-colunas>`. 

# Exemplo

```xml
<tabela>
  <corpo-tabela>
    <linha>
      <celula> Item 1 </celula>
      <celula> Item 2 </celula>
    </linha>
  </corpo-tabela>
</tabela>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT

# Estruturas relacionadas

* `<tabela>`
* `<linha>`
* `<celula>` ou `<célula>`

# Tradução para HTML

`<corpo-tabela>` é traduzida em HTML como [`<tbody>`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-tbody-element)