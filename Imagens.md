* Otimizador de imagens
   * Interface genérica
   * Implementação simples chama o ws do smushit
   * Implementação local com pngcrush, advpng, optipng, pngout, jpegtran
* Sprites
   * Pasta com imagens
   * Configurações
      * Tipo de saída (png, png8, jpeg)
      * Espaçamento
      * Orientação (vertical/horizontal)
      * Seletor CSS
* Imagens soltas
   * Otimizar imagens soltas
   * Converter tipos (src deve ser PNG sempre, nunca JPG)
   * Converter tamanhos
* Opção: gerar mixin less que depois pode importar dentro do pacote CSS e customizar
   * Receber params para deslocar o posicionamento
* No futuro, suportar sprites dentro de sprites, com orientações diferentes
