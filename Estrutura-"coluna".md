Especifica as propriedades de cada coluna da estrutura `<grupo-colunas>`, seja seus atributos específicos ou a sua estilização.

Caso esteja inserida dentro da estrutura `<grupo-colunas>`, e a mesma contenha a estrutura `<tabela>`, então a estrutura `<coluna>` representa uma ou mais colunas da estrutura `<grupo-colunas>`

Caso a estrutura `<coluna>` esteja armazenando uma estrutura `<envelope-texto>`, o valor dela não poderá ser _nulo_

# Exemplo

```xml
<grupo-colunas>
    <coluna span="2" estilo="background-color:blue">
    <coluna estilo="background-color:white">
</grupo-colunas>
```

# Atributo

* `span`: Especifica o número de colunas que a estrutura deverá abranger.

# Estruturas relacionadas

* [`<grupo-colunas>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22grupo-colunas%22)
* `<tabela>`
* [`<envelope-texto>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22envelope-texto%22)

# Tradução para HTML

`<coluna>` é traduzida em HTML como [`col`](https://dev.w3.org/html5/spec-LC/tabular-data.html#the-col-element)