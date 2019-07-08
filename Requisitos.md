Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
## Dois objetos carregados de arquivos
O projeto possui no total 6 objetos carregados a partir de arquivos, que são: as pedras, o carro, a palmeira, a lanterna, a pista onde o carro está e o golfinho. Todos eles podem ser encontrados na pasta [models](https://github.com/andrebariani/Atividade_CG/tree/master/models) e os objetos são carregados dos arquivos .js da pasta  podem ser encontrados na pasta [scenes](https://github.com/andrebariani/Atividade_CG/tree/master/js/scenes), que então são adicionados na cena através de uma exportação.

## Cinco objetos no total
A cena apresentada possui 8 objetos distintos, um carro (DeLorean), um golfinho, uma palmeira, uma lanterna com temática japonesa, uma esfera que representa um sol, uma pista com uma montanha, um oceano e uma linha.

## Dois movimentos distintos


## Uma curva de Bézier
A curva de Bézier foi emplementada como um objeto. A curva contém um ponto de início, um ponto final e dois pontos de controle definidos pelos pontos: (-5, 0, 0), (5, 0, 0), (-2, 5, 0) e (6, 5, 0) respectivamente. A criação da curva de Bézier está no arquivo [curve.js](https://github.com/andrebariani/Atividade_CG/blob/master/js/scenes/curve.js) e é descrita como:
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
## Textura em algum modelo obj

## Textura em algum objeto simples

## Shader próprio com cálculo de iluminação phong (em shader próprio)

## Duas posições distintas de câmeras
Temos no projeto um total de 5 câmeras. O usuário pode trocar entre as câmeras com as teclas 1, 2, 3, 4 e 5. As câmeras 1, 2, 3 e 4 são câmeras de projeção em perspectiva e ficam em posições diferentes. A câmera 5 é uma câmera de projeção ortogonal.

## Alguma iteração do usuário (teclado ou mouse)
O usuário pode apertar as teclas 'a' ou 's' para subir ou descer a lanterna na cena e as teclas 'z' ou 'x' para rotacionar a lanterna em volta do carro. O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição de qualquer uma das câmeras disponíveis. O usuário também pode clicar no botão de play no menu (localizado no lado esquerdo da tela do usuário) para tocar a música Rêve Lucide composta por LÜNE, que pode ser baixada [aqui](https://delalune.bandcamp.com/track/r-ve-lucide). É possível voltar a musica para um momento desejado e ajustar o volume da mesma a partir da barra ao lado do botão de play e a outra barra ao lado do ícone de som respectivamente.

## Um objeto articulado (uso movimento relativo)
