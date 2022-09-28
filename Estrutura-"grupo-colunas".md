É normalmente utilizada para a a aplicação de estilos para colunas inteiras, ao invés de repetir os estilos para cada célula ou linha

Caso a estrutura `<grupo-colunas>` armazena nenhuma estrutura `<coluna>`, e dentro da `<grupo-colunas>` armazena a estrutura `<tabela>`, então a estrutura `<coluna>` representa uma ou mais colunas no grupo de colunas representado pela estrutura `<grupo-colunas>`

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
* `<coluna>`
* [`<envelope-texto>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22envelope-texto%22)
* `<coluna>`
* `<linha>`
* [`<célula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22) ou [`<celula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22)

# Atributos
* `span`: Especifica a quantidade de colunas inseridas

# Tradução para HTML
`<coluna>` é traduzida em HTML como [`<col>`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-col-element)