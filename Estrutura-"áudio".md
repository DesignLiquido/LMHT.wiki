Implementa um controle de áudio tendo como base um arquivo de formato áudio dentro do documento LMHT. Pode usar opções variadas de extensões de arquivos de áudio, como MP3, OGG, WAV, etc. 

Usos potenciais são:

* Programas de web-rádio;
* Sites de conteúdo educativo.

# Formas aceitas

* `<áudio>`
* `<audio>`

# Exemplo

```xml
<áudio controles>
    <fonte src="audio.ogg" tipo="audio/ogg">
    <fonte src="music.mp3" tipo="audio/mp3">
</áudio>
```

# Atributos

* `controles`: especifica as opções de controle de áudio (pausa, reproduzir, volume, etc) assim que o arquivo carregar.
* `início-automático` (ou `inicio-automatico`): especifica que será reproduzido o áudio assim que a página carregar.
* `mudo`: especifica que o volume do arquivo de áudio especificado estará mudo.
* `repetir`: especifica que toda vez que a duração do áudio estiver ao fim, voltará ao começo. 
* `pré-carregar` (ou `pre-carregar`): especifica se, e caso sim, como o navegador fará o carregamento do arquivo quando a página iniciar.
* `origem`: especifica o diretório ou caminho de origem do documento de áudio.

# Tradução para HTML

`<áudio>` é traduzido para HTML como [`<audio>`](https://dev.w3.org/html5/spec-LC/the-iframe-element.html#the-audio-element). 