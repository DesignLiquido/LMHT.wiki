A estrutura `<botão>` (ou `<botao>`) renderiza um botão de forma retangular como padrão. Dentro de um elemento `<botão>` você pode colocar texto (por exemplo, `<itálico>`, `<negrito>`, `<quebra-linha>`, `<imagem>`, etc.), o que não é possível de fazer criando um botão com a estrutura `<campo>`.

Usos potenciais são:

* Formulários;
* Ligações para outras páginas;
* Lógicas especiais dentro de uma página.

# Formas aceitas

* `<botão>`
* `<botao>`

# Exemplo

```xml
<botão />
```

# Atributos

* `ação-formulário`: especifica para onde enviar os dados do formulário quando o formulário é enviado. Apenas para `tipo="submit"`.
* `alvo-formulário`: especifica onde exibir a resposta após enviar o formulário. Apenas para `tipo="submit"`.
* `autofoco`: especifica que um botão deve obter foco automaticamente quando a página for carregada.
* `codificação-formulário` (ou `codificacao-formulario`): Especifica como os dados de formulário devem ser codificados antes de enviá-los para um servidor. Apenas para `tipo="submit"`.
* `desabilitado`: especifica que um botão deve ser desabilitado.
* `formulário` (ou `formulario`): especifica a qual formulário o botão pertence.
* `método-formulário` (ou `metodo-formulario`): especifica como enviar os dados do formulário (qual método HTTP usar). Apenas para `tipo="submit"`.
* `não-validar-formulário` (ou `nao-validar-formulario`): especifica que os dados do formulário não devem ser validados no envio. Apenas para `tipo="submit"`.
* `nome`: especifica um nome para o botão.
* `tipo`: especifica o tipo de botão.
* `valor`: Especifica um valor inicial para o botão.

# Tradução para HTML

`<botão>` é traduzida como [`<button>`](https://dev.w3.org/html5/spec-LC/the-button-element.html#the-button-element). 