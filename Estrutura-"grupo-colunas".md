Agrupa um ou mais colunas de uma tabela para a formatação

Caso a estrutura `<grupo-colunas>` armazena nenhuma estrutura `<coluna>`, deverá ser armazenado uma estrutura `<envelope-texto>`, com o seu valor acima de zero

Ela deverá ser inserida dentro da estrutura `<tabela>` e atrás das estruturas `<corpo-tabela>` e `<linha>`
# Exemplo

````xml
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
* [`<coluna>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22coluna%22)
* `<linha>`
* [`<célula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22) ou [`<celula>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22c%C3%A9lula%22)

# Atributos
* `span`: Especifica a quantidade de colunas inseridas

# Tradução para HTML
`<grupo-colunas>` é traduzida em HTML como [`<colgroup>`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-colgroup-element)