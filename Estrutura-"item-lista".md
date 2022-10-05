Representa um item de uma lista, seja ela uma `<lista-simples>`, `<lista-numerada>` ou `<menu>`. 

# Exemplo
````xml
<lista-simples>
  <item-lista> Item 1 </item-lista>
  <item-lista> Item 2 </item-lista>
  <item-lista> Item 3 </item-lista>
<lista-simples>
````

# Glossário
* valor ordinal: Indicador único da posição da estrutura seguindo uma classificação seja crescente, decrescente ou alfabética

# Atributos
* `valor`(somente se estiver dentro da estrutura `<lista-numerada>`): Especifica o valor inicial para o valor ordinal. Caso esse atributo não seja nulo, deverá ser incluído um valor em número para atribuir o valor ordinal do atributo.

# Estruturas relacionadas
* `<lista-simples>`
* `<lista-numerada>`
* `<menu>`

# Tradução para HMTL
`<item-lista>` é traduzido para HTML como [`<li>`](https://dev.w3.org/html5/spec-LC/grouping-content.html#the-li-element)