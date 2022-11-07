Declara um contêiner para um recurso externo, seja ele uma página da Web, uma imagem ou uma aplicação em formato Plugin

Obs: Há estruturas que fazem o mesmo para os exemplos acima. Veja em "Estruturas Relacionadas"

# Exemplo
````html
<objeto dado="video.mp4" altura="500" largura="600"> </objeto>

<objeto dado="foto.png" altura="300" largura="200"> </objeto>

<objeto dado="site.html" altura="500" largura="200"> </objeto>
````

# Atributos
* `altura`: Especifica a altura do objeto
* `dado`: Especifica o link do recurso que será utilizado pelo objeto
* `devecorresponder`: Especifica se o tipo do atributo e o conteúdo atual deverão corresponder ao conteúdo renderizado na página
* `formulario`: Especifica qual formulário essa estutura se relaciona
* `largura`: Especifica a largura para o objeto
* `nome`: Especifica um nome para o objeto
* `tipo`: Especifica o tipo de dada especifificado no atributo `dado`

# Estruturas relacionadas
* [`<audio>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22%C3%A1udio%22)
* [`<imagem>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22imagem%22)
* [`<subpagina>`]()
* [`<video>`]()

# Tradução para HTML
`<objeto>` é traduzido em HTML como [`<object>`](https://dev.w3.org/html5/spec-LC/the-iframe-element.html#the-object-element)