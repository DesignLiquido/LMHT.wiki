Esta estrutura renderiza um texto para as seguintes estruturas:

* `<campo tipo="button" />`
* `<campo tipo="checkbox" />`
* `<campo tipo="color" />`
* `<campo tipo="date" />`
* `<campo tipo="datetime-local" />`
* `<campo tipo="email" />`
* `<campo tipo="file" />`
* `<campo tipo="hidden" />`
* `<campo tipo="image" />`
* `<campo tipo="month" />`
* `<campo tipo="number" />`
* `<campo tipo="password" />`
* `<campo tipo="radio" />` 
* `<campo tipo="range" />`
* `<campo tipo="reset" />`
* `<campo tipo="search" />`
* `<campo tipo="submit" />`
* `<campo tipo="tel" />`
* `<campo tipo="text" />`
* `<campo tipo="time" />`
* `<campo tipo="url" />`
* `<campo tipo="week" />`
* `<medidor>`
* `<progresso>`
* `<seleção>`
* `<área-texto>`

# Exemplo

```xml
<formulário>
    <etiqueta para="entrada1">Entrada 1</etiqueta>
    <campo tipo="radio" id="entrada1" />
    <etiqueta para="entrada2">Entrada 2</etiqueta>
    <campo tipo="radio" id="entrada2" />
    <etiqueta para="entrada3">Entrada 3</etiqueta>
    <campo tipo="texto" id="entrada3" />
</formulário>
```

# Atributos

* `para`: especifica o id do campo ao qual a estrutura `<etiqueta>` deverá ser vinculada.
* `formulário` (ou `formulario`): especifica a qual formulário a estrutura `<etiqueta>` pertence.

# Tradução para HTML

`<etiqueta>` é traduzida como [`<label>`](https://dev.w3.org/html5/spec-LC/forms.html#the-label-element).