
***
Este trabalho tem como seu objetivo aplicar os conhecimentos adquiridos nas aulas para criar uma cena simples, contendo objetos, interação com o usuário, câmeras, iluminação, etc. Este trabalho é feito com a temática de [Vaporwave](https://pt.wikipedia.org/wiki/Vaporwave) em mente, utilizando objetos e cores que remetem ao movimento artístico. O trabalho foi feito na linguagem de JavaScript e utilizamos a biblioteca [three.js](https://threejs.org/) para realizar toda a criação e manutenção da cena. 
## Cena
A cena é composta por um carro (DeLorean), um golfinho, uma lanterna e uma palmeira, 4 câmeras com projeção em perspectiva, uma câmera com projeção ortogonal, uma fonte de iluminação de ponto que se localiza dentro da lanterna e que muda a sua cor de acordo com uma paleta de cores.
### Controle para movimentação na cena e interação
É possível mudar qual câmera está sendo usada como a câmera principal. Para acessar as câmeras basta apertas as teclas '1', '2', '3', '4' ou '5'. As câmeras de 1 à 4 são de projeção com perspectiva e a câmera 5 possui projeção ortogonal.
É possível mudar a posição da câmera na cena clicando com o botão esquerdo no mouse e arrastando o mesmo. Com esse movimento é possível rotacionar o ângulo em que a câmera está visualizando a cena.
Também é possível realizar outro tipo de movimento de câmera segurando o botão direito do mouse e arrastando. Com este movimento, a posição em que a câmera vê os objetos da cena é alterado.
É possível utilizar as teclas 'a', 's', 'z' e 'x' para mudar a posição da lampada, sendo que 'a' e 'z' mudam a sua altura e 'z' e 'x' a rotacionam no eixo Y ao redor do carro.