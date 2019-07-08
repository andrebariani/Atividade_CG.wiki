Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
## Dois objetos carregados de arquivos
O projeto possui no total 6 objetos carregados a partir de arquivos, que são: as pedras, o carro, a palmeira, a lanterna, a pista onde o carro está e o golfinho. Todos eles podem ser encontrados na pasta [models](https://github.com/andrebariani/Atividade_CG/tree/master/models) e os objetos são carregados dos arquivos .js da pasta  podem ser encontrados na pasta [scenes](https://github.com/andrebariani/Atividade_CG/tree/master/js/scenes), que então são adicionados na cena através de uma exportação.

## Cinco objetos no total
A cena apresentada possui 8 objetos distintos, um carro (DeLorean), um golfinho, uma palmeira, uma lanterna com temática japonesa, uma esfera que representa um sol, uma pista com uma montanha, um oceano e uma linha.

Há ainda 20 tipos diferentes de rochas que são adicionadas no decorrer do jogo.

## Dois movimentos distintos
Há dois objetos controláveis pelo usuário (lâmpada e carro) e objetos com movimento automático (rochas).

## Uma curva de Bézier
A curva de Bézier foi implementada como um objeto. A curva contém um ponto de início, um ponto final e dois pontos de controle definidos pelos pontos: (-5, 0, 0), (5, 0, 0), (-2, 5, 0) e (6, 5, 0) respectivamente. A criação da curva de Bézier está no arquivo [curve.js](https://github.com/andrebariani/Atividade_CG/blob/master/js/scenes/curve.js) e é descrita como:
``` 
var scene = new THREE.Scene();
var curve = new THREE.CubicBezierCurve3(
    new THREE.Vector3(-5, 0, 0),
    new THREE.Vector3(-2, 5, 0),
    new THREE.Vector3(6, 5, 0),
    new THREE.Vector3(5, 0, 0)
);
var points = curve.getPoints(50);
var geometry = new THREE.BufferGeometry().setFromPoints(points);
var curveObject = new THREE.Line(geometry);
scene.add(curveObject);

export { scene };
``` 
## Textura em algum modelo obj/Textura em algum objeto simples
Há 20 modelos de rochas que utilizam a mesma textura PNG (models\low_poly_rocks\GreyRockTexture.png) 

## Shader próprio com cálculo de iluminação Phong (em shader próprio)
O shader implementado leva em consideração a câmera e a posição da lâmpada e está no arquivo index.html antes do javascript.

## Duas posições distintas de câmeras
Temos no projeto um total de 5 câmeras. O usuário pode trocar entre as câmeras com as teclas 1, 2, 3, 4 e 5. As câmeras 1, 2, 3 e 4 são câmeras de projeção em perspectiva e ficam em posições diferentes. A câmera 5 é uma câmera de projeção ortogonal.

## Alguma interação do usuário (teclado ou mouse)
O usuário pode apertar as teclas 'i' ou 'k' para subir ou descer a lanterna na cena e as teclas 'j' ou 'l' para rotacionar a lanterna em volta do carro. O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição de qualquer uma das câmeras disponíveis. O usuário também pode clicar no botão de play no menu (localizado no lado esquerdo da tela do usuário) para tocar a música Rêve Lucide composta por LÜNE, que pode ser baixada [aqui](https://delalune.bandcamp.com/track/r-ve-lucide). É possível voltar a musica para um momento desejado e ajustar o volume da mesma a partir da barra ao lado do botão de play e a outra barra ao lado do ícone de som respectivamente.

Ao pressionar espaço, o usuário pode jogar um mini-game que consiste em desviar de obstáculos movimentando o carro para esquerda (A) ou direita (D).

## Um objeto articulado (uso movimento relativo)
Para girar a lâmpada em torno da esfera/golfinho utilizamos um ponto pivô. Ao inserir a lâmpada em um ponto pivô e desloca-la, podemos rotacionar o ponto para rotacionar a lâmpada em torno dele.