Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
### Visualização de pelo menos dois objetos diferentes
A cena apresentada possui 3 objetos distintos, um carro (DeLorean), um golfinho e uma palmeira.
### Iteração do usuário movendo pelo menos um dos objetos
O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição da câmera, respectivamente. (falta colocar a interação do usuário que realmente muda o golfinho de lugar)
### Construção das matrizes na CPU para envio a GPU
Welp, dont now how to say this one yet
### Matriz de Transformação do modelo (uma diferente para cada modelo)
Cada objeto possui uma matriz de transformação específica. O seguinte código mostra a criação e aplicação das matrizes de cada objeto e foi retirado do arquivo [index.html](https://github.com/andrebariani/Atividade_CG/blob/master/index.html) das linhas 71 à 84(Tem que atualizar esse código):
        
        var dolphin_matrix = new THREE.Matrix4().makeTranslation(0.5, 0.1, 0.32);
        dolphin_matrix.multiply(new THREE.Matrix4().makeScale(0.01, 0.01, 0.01));
        dolphin_matrix.multiply(new THREE.Matrix4().makeRotationY(Math.PI/2));
        dolphin.applyMatrix(dolphin_matrix);
        scene.add(dolphin);

        var delorean_matrix = new THREE.Matrix4().makeTranslation(0, -6.95, 0);       
        delorean.applyMatrix(delorean_matrix);
        scene.add(delorean);

        var palmTree_matrix = new THREE.Matrix4().makeTranslation(0, 0, -1.2);
        palmTree_matrix.multiply(new THREE.Matrix4().makeScale(0.01, 0.01, 0.01));
        palmTree.applyMatrix(palmTree_matrix);
        scene.add(palmTree);

### Matriz de Visualização (uma para toda a a cena)
Temos que ver isso .-.

### Duas posições distintas de câmeras
Temos no projeto um total de 3 câmeras. O usuário pode trocar entre as câmeras com as teclas 1, 2 e 3. As câmeras 1 e 2 são duas câmeras de projeção em perspectiva e ficam em posições diferentes, sempre espelhadas em relação a um ângulo. A câmera 3 é uma câmera de projeção ortogonal que também fica em uma posição diferente e também sempre fica espelhada em relação a um ângulo.
O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição da câmera, respectivamente.