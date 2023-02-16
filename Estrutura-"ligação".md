Declara um link dinâmico, no qual é usado para referenciar ou migrar uma página para outra, seja externa ou da própria página.

O atributo mais importante desta estrutura é o `destino`, pois é através dele que deve ser referenciado o endereço que o usuário acessará após interagir com essa estrutura.

Por padrão, os links aparecerão da mesma forma a todos os navegadores da seguinte forma
* Link não acessado: sublinhado e com a cor azul
* Link já acessado: sublinhado e com a cor roxa
* Link ativo: sublinhado e com a cor vermelha

# Exemplo

````
<ligação destino="http://www.meusite.com"> Meu site </ligação>
````

# Atributos
* `download`: especifica que o link dinâmico será baixado ao momento em que o usuário clicar na estrutura
* `destino`: especifica a URL da página que a estrutura redirecionará o usuário
* `mídia`: especifica qual o tipo de mídia ou dispositivo o documento linkado será adaptado;
* `referrerpolicy`: _em breve_
* `rel`: especifica o relacionamento entre o documento atual e o documento linkado. Seus valores são:
  * alternado;
  * autor;
  * marcação;
  * externo;
  * ajuda;
  * licença;
  * próximo;
  * _nofollow_;
  * _noreferrer_;
  * _noopener;
  * anterior;
  * pesquisa;
  * tag;
* `alvo`: especifica de que forma o link será aberto;
* `tipo`: especifica o tipo de mídia inserida dentro do link;

# Tradução para HTML
`<ligação>` é traduzido em HTML para `<a>`