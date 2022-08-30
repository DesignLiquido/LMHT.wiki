A estrutura `<área>` (ou `<area>`) define uma área dentro de uma imagem no qual o usuário pode interagir com cliques, seja para acessar outras páginas, seja para ativar eventos na página a qual pertence.

# Formas aceitas

* `<área>`
* `<area>`

# Exemplos

```xml
<imagem fonte="quadrado.png">
<mapa nome="imagem-1">
    <area forma="retangulo" coordenadas="12,12,123,123" texto="retangulo.htm">
</mapa>
```

# Atributos

* `alvo`: especifica onde abrir o endereço definido no atributo `destino`.
* `baixar`: especifica um arquivo a ser baixado quando um usuário clica na área.
* `coordenadas`: especifica as coordenadas da área.
* `destino`: especifica um destino quando um usuário clica na área.
* `forma`: especifica a forma da área.
* `legenda`: especifica um texto alternativo para a área. Obrigatório se o atributo `origem` estiver presente.
* `mídia` (ou `midia`): especifica para qual mídia/dispositivo o atributo `destino` é otimizado.
* `tipo`: especifica o tipo de mídia do atributo `destino`.

# Tradução para HTML

`<área>` é traduzida como [`<area>`](https://dev.w3.org/html5/spec-LC/the-map-element.html#the-area-element).