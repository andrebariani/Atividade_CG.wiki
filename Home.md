
Este trabalho tem como objetivo aplicar os conhecimentos adquiridos nas aulas para criar uma cena simples, contendo objetos, interação com o usuário, câmeras, iluminação, etc. Este trabalho é feito com a temática de [Vaporwave](https://pt.wikipedia.org/wiki/Vaporwave) em mente, utilizando objetos e cores que remetem ao movimento artístico. O trabalho foi feito na linguagem de JavaScript e utilizamos a biblioteca [three.js](https://threejs.org/) para realizar toda a criação e manutenção da cena. 
## Cena
A cena é composta por um carro (DeLorean), um golfinho, uma lanterna, uma palmeira e uma esfera que representa um sol, 4 câmeras com projeção em perspectiva, uma câmera com projeção ortogonal, uma pista, um oceano, uma linha que foi formada a partir de uma curva de Bézier, uma fonte de iluminação de ponto que se localiza dentro da lanterna e que muda a sua cor de acordo com uma paleta de cores. Há também rochas que são adicionadas à cena durante um mini-game.
## Controle para movimentação na cena e interação

### Lista de Controles

* `Barra de espaço`: Iniciar jogo e música.
* `A, D`: Movimentação do carro.
* `1, 2, 3, 4, 5`: Acesso as câmeras.
* `i, k`: Altura da lâmpada.
* `j, l`: Rotação no eixo Y da lâmpada.

É possível mudar qual câmera está sendo usada como a câmera principal. Para acessar as câmeras basta apertas as teclas '1', '2', '3', '4' ou '5'. As câmeras de 1 à 4 são de projeção com perspectiva e a câmera 5 possui projeção ortogonal.

É possível mudar a posição da câmera na cena clicando com o botão esquerdo no mouse e arrastando o mesmo. Com esse movimento é possível rotacionar o ângulo em que a câmera está visualizando a cena.
Também é possível realizar outro tipo de movimento de câmera segurando o botão direito do mouse e arrastando. Com este movimento, a posição em que a câmera vê os objetos da cena é alterado.

É possível utilizar as teclas 'i', 'k', 'j' e 'l' para mudar a posição da lampada, sendo que 'i' e 'k' mudam a sua altura e 'j' e 'l' a rotacionam no eixo Y ao redor da esfera. 

No menu de exibição (localizado na parte da esquerda da tela) é possível pressionar o botão play para tocar uma música do gênero Vaporwave.

Há também um mini-game que pode ser iniciado pressionando a barra de espaço. O mini-game consiste em desviar das rochas movimentando o carro para os lados (A/D).