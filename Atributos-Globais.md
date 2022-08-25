Os atributos abaixo listados podem ser usados com qualquer estrutura de corpo de LMHT:

* `arrastável` (ou `arrastavel`): especifica se um elemento é arrastável ou não.
* `atalho`: especifica um atalho de teclado que pode ser usado para ativar ou focar em um elemento.
* `classe`: especifica a classe de um elemento. Vários elementos podem ser agrupados numa mesma classe.
* `conteúdo-editável` (ou `conteúdo-editavel`, `conteudo-editável`, ou ainda `conteudo-editavel`): especifica se o conteúdo dentro do elemento é editável ou não.
* `direção-texto` (ou `direcão-texto`, `direçao-texto`, ou ainda `direcao-texto`): especifica a direção do texto para todo o conteúdo dentro de um elemento.
* `abreviação`:  é utilizada como forma de abreviar uma parte específica do texto (ou criar um acrônimo), seja dentro de uma outra estrutura ou não. 
* `escondido`: se definido, esconde o elemento.
* `parágrafo`: renderiza um texto na página no formato parágrafo.
* `estilo`: especifica um estilo CSS especificamente para o elemento e seu conteúdo.
* `idioma`: especifica o idioma do conteúdo do elemento.
* `índice-tab` (ou `indice-tab`): especifica o número do elemento na ordem de tabulação. Em outras palavras, ao usar <kbd>Tab</kbd>, ou <kbd>Shift</kbd> + <kbd>Tab</kbd>, o usuário da página pode ir de um campo para o outro sem o uso de _mouse_. Essa ordem de elementos é definida por este atributo.
* `título` (ou `título`): especifica um título para o elemento.
* `traduzir`: especifica se conteúdo do elemento pode ser traduzido ou não para outros idiomas, através de recursos de tradução implementados no navegador.
* `formulário`: Renderiza um formulário na tela. É obrigatório a inserção do atributo `<entrada>` e suas devidas propriedades.
* `verificar-grafia`: especifica se conteúdo do elemento deve ter sua grafia verificada pelo navegador ou não. 
* `sublinhado`: Renderiza um texto já estilizado diferentemente em relação a um texto normal ou sublinhado dentro do documento LMHT.
* `riscado`: Renderizada um texto traçado, tornando evidente que o conteúdo includo dentro deste atributo não está correto, acurado ou relevante.
* `marca`: Renderiza um texto realçado ou estilizado na forma de marcado com um marcador de texto padrão
* `lista-simples`: Renderiza uma lista sem ordem classificativa ou numerada. Sendo assim, cada item é representado como um `.`
* `objeto`: Funciona como forma de atalho para um conteúdo externo. Só se aplica a conteúdos dentro do diretório do documento LMHT.