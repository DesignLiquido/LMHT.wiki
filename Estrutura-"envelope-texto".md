É utilizada da mesma finalidade que a estrutura `<divisão>`, porém sua estilização é por padrão _inline_, ao invés de _block_ como no caso da estrutura `<divisão>`.

É utilizado para a marcação de um texto ou de uma parte específica de um documento, e também para uma estilização mais rápida e eficaz utilizando a estrutura `<script>` e/ou `<estilo>`.

# Exemplo

```xml
<paragrafo> Meu carro é da cor <envelope-texto estilo="color:blue">azul</envelope-texto>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT

# Estruturas relacionadas

* `<script>`
* [`<estilo>`](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais)
* [`<paragrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22), [`<parágrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22)

# Tradução para HTML

`<envelope-texto>` é traduzido em HTML como [`<span>`](https://dev.w3.org/html5/spec-LC/text-level-semantics.html#the-span-element)