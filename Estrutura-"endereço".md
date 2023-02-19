Declara as informações de contato vindas do autor ou proprietário do artigo ou da página.

A estrutura não deverá declarar um endereço arbitrário (caixa postal), a menos que esse endereço de fato contenha informações relevantes de contato - a estrutura `<parágrafo>` ou `<paragrafo>` é a mais recomendada para a declaração de caixas postais.

Também é recomendado a utilização de somente e exclusivamente de conteúdos citados acima, de modo com que a organização e sistematização da página seja de fácil acesso 

# Exemplo

```xml
<endereco>
    Conteúdo escrito por <ligacao href="mailto:central@pedroartigos.com">Pedro Alves</ligacao>
    Visite a nossa sede em: <quebra-linha />
    Rua 25 de Março, 1616 <quebra-linha />
    São Paulo, SP <quebra-linha />
    Brasil
</endereco>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) de LMHT

# Estruturas relacionadas

* [`<ligacao>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22liga%C3%A7%C3%A3o%22),[`<ligação>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22liga%C3%A7%C3%A3o%22);
* [`<paragrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22),[`<parágrafo>`](https://github.com/DesignLiquido/LMHT/wiki/Estrutura-%22paragrafo%22);
* `<quebra-linha>`;

# Tradução para HTML

`<endereço>` ou `<endereco>` é traduzida em HTML como [`<address>`](https://dev.w3.org/html5/spec-LC/sections.html#the-address-element)