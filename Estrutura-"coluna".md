Especifica as propriedades para cada coluna que utiliza a estrutura `<grupo-colunas>`

É normalmente utilizada para a a aplicação de estilos para colunas inteiras, ao invés de repetir os estilos para cada célula ou linha

Caso a estrutura `<coluna>` armazena a estrutura `<grupo-colunas>`, e dentro da `<grupo-colunas>` armazena a estrutura `<tabela>`, então a estrutura `<coluna>` representa uma ou mais colunas no grupo de colunas representado pela estrutura `<grupo-colunas>`

No caso da inserção da estrutura `<envelope-texto>`, seu valor deverá ser acima de zero

# Exemplo

````
<tabela>
  <grupo-colunas>
    <coluna span="2" estilo="background-color:blue">
    <coluna estilo="background-color:white">
  </grupo-colunas>
  <linha>
    <celula>1234567 </celula>
    <celula>ABCDEF </celula>
  </linha>
</tabela>
````
# Estruturas relacionadas
* `<tabela>`
* `<grupo-colunas>`
* `<envelope-texto>`
* `<coluna>`
* `<linha>`
* [`<célula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22) ou [`<celula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22)

# Atributo
* `span`: Especifica a quantidade de colunas inseridas
* `estilo`: Declara (em CSS) as propriedades de estilização com base nas colunas a serem aplicadas

# Tradução para HTML
`<coluna>` é traduzida em HTML como [`<col>`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-col-element)