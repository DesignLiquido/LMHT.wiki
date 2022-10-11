Declara uma lista propositalmente ordenada, de tal forma que caso sua ordem seja alterada, sua lógica seria afetada

A estrutura `<item-lista>` declara os itens da lista

# Exemplo
````xml
<lista-numerada>
  <item-lista> Item 1 </item-lista>
  <item-lista> Item 2 </item-lista>
<lista-numerada> 
````

# Atributos
* `tipo`: Especifica o tipo de marcador que será utilizado (1, A, a, ...)
* `inicio`: Especifica o valor inicial da lista numerada
* `invertido`: Declara que a ordem da lista será decrescente


# Estruturas relacionadas
[`<item-lista>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22item-lista%22)

# Tradução para HTML
`<lista-numerada>` é traduzida  em HTML como [`<ol>`](https://dev.w3.org/html5/spec-LC/grouping-content.html#the-ol-element)