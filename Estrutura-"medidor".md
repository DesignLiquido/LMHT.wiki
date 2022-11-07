Renderiza uma escala de medição na página LMHT. É possível configurar os seus valores padrão, seja eles o alcance ou o que é considerado um valor baixo na estrutura
Pode ser utilizada para vários ambientes ou estilos de página, devido a sua configuração livre e independente de outras estruturas para ser utilizada

# Exemplos
````xml
<etiqueta para="medidor-altura"> Peso - Pessoa 1</etiqueta>
<medidor valor="70" minimo="0" maximo="500">70 kg </medidor>

````

# Atributos
* `ideal`: Estabelece um valor ideal a ser considerado pela estrutura
* `formulario`: Especifica qual formulário se atribui a estrutura `<medidor>`
* `minimo`: Estabelece um valor mínimo de alcance da estrutura. O Valor padrão é 0
* `maximo`: Estabelece um valor máximo de alcance da estrutura
* `baixo`: Estabelece o valor a ser considerado como valor baixo
* `alto`:  Estabelece o valor a ser considerado como valor alto
* `valor`: Especifica o valor atual da estrutura

# Estruturas relacionadas
* [`<etiqueta>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22etiqueta%22)
* [`<corpo>`]()
* [`<envelope-tabela>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22envelope-texto%22)
* [`<parágrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22), [`<paragrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22)

# Tradução para HTML
`<medidor>` é traduzida em HTML como [`<meter>`](https://dev.w3.org/html5/spec-LC/the-button-element.html#the-meter-element)