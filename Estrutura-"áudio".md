Implementa um arquivo de formato áudio dentro do documento LMHT. Pode usar opções variadas de extensões de arquivos de áudio (MP3, OGG, WAV, ...). 

Usos Potenciais são:
* Programas de Web-rádio;
* Sites de conteúdo educativo;

# **Exemplo**
````
<áudio controles>
<fonte src="audio.ogg" tipo="audio/ogg">
<fonte src="music.mp3" tipo="audio/mp3">
</áudio>
````
# **Atributos**
* autoreproduzir: Especifica que será reproduzido o áudio assim que a página carregar.
* controles: Especifica as opções de controle de áudio (pausa, reproduzir, volume, ...) assim que o arquivo carregar.
* loop: Especifica que toda vez que a duração do áudio estiver ao fim, voltará ao começo. 
* mutado: Especifica que o volume do arquivo de áudio especificado estará mutado.
* precarregar: Especifica se, e caso sim, como o desenvolvedor fará o carregamento do arquivo quando a página iniciar.
* src: Especifica o diretório ou fonte do documento de áudio.

# **Tradução para HTML**
`<áudio>` é traduzido para HTML como `<audio>`