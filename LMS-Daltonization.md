Nessa página, explicarei **em detalhes** como funciona o algoritmo _LMS Daltonization_ com exemplos.

## O que é sRGB?

O **sRGB (standard Red Green Blue)** é um padrão de representação de cores que define como os valores digitais de vermelho, verde e azul devem ser interpretados para produzir cores em uma tela ou em uma imagem.

Ele foi desenvolvido pela HP e pela Microsoft em 1996 para padronizar a representação de cores entre monitores, impressoras e sistemas operacionais.

Hoje, o padrão sRGB está tão perto quanto se pode chegar de um verdadeiro espaço de cor universal. O sRGB foi desenvolvido para integrar o espaço de cor de um monitor de computador típico.

Porém, não aplicaremos os filtros de cor diretamente nesse espaço de cores.

### Por que o sRGB não é adequado para cálculos?
O espaço sRGB aplica uma função de transferência **não linear** aos valores de RGB linear. Isso significa que os valores numéricos armazenados não são **diretamente proporcionais** à intensidade luminosa dos canais.

Consequentemente, operações matemáticas sobre os valores sRGB codificados, como multiplicações matriciais para converter RGB em LMS, não produzem, em geral, os mesmos resultados que essas operações realizadas sobre os valores lineares.

O problema é que cálculos que pressupõem linearidade física precisam ser realizados sobre valores linearizados, e não diretamente sobre os valores codificados.