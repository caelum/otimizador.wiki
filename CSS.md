* Minificador de CSS 
   * Interface genérica 
   * 1a implementação com YUI Compressor
* Concatenador de arquivos na mesma pasta (extensão .css)
   * Concatenar na ordem em que aparecem
   * Suportar subpastas (ex. pacote.css/lib/yuifonts.css)
   * TODO como configurar ordem diferente?
* LESS
   * Um arquivo less em um pacote CSS é convertido antes de concatenar
   * Suportar pacotes less (concatena primeiro, converte para CSS depois)
* Suportar SASS etc futuramente