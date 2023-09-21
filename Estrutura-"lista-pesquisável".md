Especifica uma lista de opções pré-definidas para a estrutura `<entrada>`.

Geralmente é utilizada para utilizar o recurso "autocompletar" para estruturas `<entrada>`. Além disso, o usuário irá visualizar uma lista suspensa contendo opções pré-definidas assim que o usuário inserir um dado.

O atributo `id` deverá ser o mesmo valor do atributo `lista` da estrutura `<entrada>`.

# Exemplo

```yml
<etiqueta for-"navegadores"> Escolha seu navegador: </etiqueta>
<entrada lista="navegadores" nome="navegador" id="navegador">

<lista-pesquisável id="navegadores">
  <opcao valor="Chrome">
  <opcao valor="Firefox">
  <opcao valor="Safari">
  <opcao valor="Opera">
</lista-pesquisável>
```

# Atributos

`<lista-pesquisável>` ou `<lista-pesquisavel>` suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do LMHT.

# Estruturas relacionadas

* [`<opção>` (ou `<opcao>`)](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22op%C3%A7%C3%A3o%22)
* [`<etiqueta>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22etiqueta%22)
* [`<formulário>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22formul%C3%A1rio%22), [`<formulario>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22formul%C3%A1rio%22)

# Tradução em HTML
`<lista-pesquisável>` ou `<lista-pesquisavel>` é traduzida em HTML como `<datalist>`.