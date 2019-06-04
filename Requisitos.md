Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
### Visualização de pelo menos dois objetos diferentes
A cena apresentada possui 4 objetos distintos, um carro (DeLorean), um golfinho, uma palmeira e uma lanterna com temática japonesa.
### Iteração do usuário movendo pelo menos um dos objetos
O usuário pode apertar as teclas 'a' ou 's' para subir ou descer a lanterna na cena e as teclas 'z' ou 'x' para rotacionar a lanterna em volta do carro.
### Construção das matrizes na CPU para envio a GPU
Todas as matrizes dos objetos são criadas e manipuladas antes de serem adicionadas na cena. A cena por sua vez, possui a sua matriz manipulada antes de ser exibida também. A cena é processada no browser ao ser enviada para a função animate, que realiza todas as animações e renderizações das cenas no browser e o envia as matrizes e objetos para a GPU.
### Matriz de Transformação do modelo (uma diferente para cada modelo)
Cada objeto possui uma matriz de transformação específica. O seguinte código mostra a criação e aplicação das matrizes de cada objeto e foi retirado do arquivo [index.html](https://github.com/andrebariani/Atividade_CG/blob/master/index.html):
        
        cameras[0].applyMatrix(new THREE.Matrix4().makeTranslation(-5, 1, 0));
        cameras[1].applyMatrix(new THREE.Matrix4().makeTranslation(0, 1, 5));
        cameras[2].applyMatrix(new THREE.Matrix4().makeTranslation(0, 1, -5));
        cameras[3].applyMatrix(new THREE.Matrix4().makeTranslation(5, 1, 0));
        cameras[4].applyMatrix(new THREE.Matrix4().makeTranslation(20, 2.5, 0));

        ...

        lamp.scene.applyMatrix(
            new THREE.Matrix4().makeTranslation(1.25, 1.25, -1.25)
        );

        ...

        dolphin.applyMatrix(
            new THREE.Matrix4().makeTranslation(0.5, 0.1, 0.32)
                .multiply(new THREE.Matrix4().makeScale(0.01, 0.01, 0.01))
                .multiply(new THREE.Matrix4().makeRotationY(Math.PI / 2))
        );

        ...

        delorean.applyMatrix(
            new THREE.Matrix4().makeTranslation(0, -1.28, -0.08)
        );

        ...

        palmTree.applyMatrix(
            new THREE.Matrix4().makeTranslation(0, 0, -1.2)
                .multiply(new THREE.Matrix4().makeScale(0.01, 0.01, 0.01))
        );

### Matriz de Visualização (uma para toda a a cena)
O objeto `scene` possui uma matriz que define uma base final à qual as matrizes de todos os outros objetos são convertidas. O código abaixo aplica uma matriz de visualização para a cena inteira:
        scene.applyMatrix(
            new THREE.Matrix4()
        );
### Duas posições distintas de câmeras
Temos no projeto um total de 5 câmeras. O usuário pode trocar entre as câmeras com as teclas 1, 2, 3, 4 e 5. As câmeras 1, 2, 3 e 4 são câmeras de projeção em perspectiva e ficam em posições diferentes. A câmera 5 é uma câmera de projeção ortogonal.
O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição de qualquer uma das câmeras disponíveis.