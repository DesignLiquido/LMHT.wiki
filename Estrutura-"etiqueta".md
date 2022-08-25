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
* `<áreatexto>`

# **Exemplo**

```
<formulário>
<entrada tipo="radio" id="entrada1">
<etiqueta for="entrada1"> Entrada 1 </etiqueta>
</entrada>
<entrada tipo="radio" id="entrada1">
<etiqueta for="entrada1"> Entrada 1 </etiqueta>
</entrada> 
<entrada tipo="texto" id="entrada2">
<etiqueta for="entrada2"> Entrada 2 </etiqueta>
</entrada>
</formulário>
```

# **Atributos**

* `for`: especifica o id no qual a estrutura `<etiqueta>` deverá ser vinculada.
* `formulário`: especifica em qual formulário a estrutura `<etiqueta>` pertence.

# **Tradução para HTML**

`<etiqueta>` é traduzida como `<label>`