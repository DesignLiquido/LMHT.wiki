A estrutura `<imagem>` renderiza um arquivo de imagem dentro do documento LMHT.

# Exemplos

```xml
<imagem origem="batata_cozida.png" altura="100" largura="100" />
```

# Atributos

* `altura`: especifica a altura de uma imagem.
* `largura`: especifica a largura de uma imagem.
* `mapa`: especifica uma imagem como embutida dentro do servidor do documento LMHT. 
* `origem`: especifica o caminho para a imagem.
* `carregando`: especifica se o navegador deverá carregar a imagem mais rapidamente ou mais devagar ou adiar o carregamento até que uma condição seja validada.
* `tamanhos`: Especifica quais tamanhos da imagem utilizar para os diferentes layouts de página.


# Tradução para HTML

`<imagem>` é traduzida como [`<img>`](https://dev.w3.org/html5/spec-LC/embedded-content-1.html#the-img-element).