A estrutura `<tempo>`  representa o tempo tanto no formato de 24 horas quanto uma data precisa no calendário Gregoriano (com informações opcionais de tempo e fuso horário).

Esta estrutura é destinada a apresentar datas e horas no dispositivo em um formato legível. Isto pode ser útil aos agentes do usuário para, por exemplo, oferecer qualquer programação de eventos.

# Exemplo

```xml
<paragrafo> O show dessa noite começa às <tempo> 20:00 </tempo>. </paragrafo>
```

# Atributos

Suporta todos os [atributos globais](https://github.com/DesignLiquido/LMHT/wiki/Atributos-Globais) do HTML.

# Tradução para HTML

`<tempo>` é traduzido em HTML como [`<time>`](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/time).