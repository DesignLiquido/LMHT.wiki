Agrupa todos os itens que estão acoplados desde a abertura (`<campos>`) até a sua finalização (`</campos>`).

# Exemplo

```xml
<campos>
  <etiqueta for="nome">Nome: </etiqueta>
  <campo tipo="text" id="nome"> </campo>
  <etiqueta for="email"> Email: </etiqueta>
  <campo tipo="email" id="email"> </campo>
  <etiqueta for="data-nasc"> Data de nascimento: </etiqueta>
  <campo tipo="date" id="data-nasc"> </campo>
  <campo tipo="submit" valor="submit"> Enviar formulário </campo>
</campos>
```

# Atributos

* `desabilitado`: Declara que os elementos agrupados dentro da estrutura estarão desabilitados
* `formulário`: Especifica qual formulário a estrutura se relaciona
* `nome`: Declara o nome da estrutura

# Estruturas relacionadas

* [`<etiqueta>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22etiqueta%22)
* [`<campo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22campo%22)

# Tradução em HTML
`<campos>` é traduzido em HTML para [`<fieldset>`](https://dev.w3.org/html5/spec-LC/forms.html#the-fieldset-element).