Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
### Visualização de pelo menos dois objetos diferentes
A cena apresentada possui 3 objetos distintos, um carro (DeLorean), um golfinho e uma palmeira.
### Iteração do usuário movendo pelo menos um dos objetos
O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição da câmera, respectivamente. (falta colocar a interação do usuário que realmente muda o golfinho de lugar)
### Construção das matrizes na CPU para envio a GPU
### Matriz de Transformação do modelo (uma diferente para cada modelo)
Cada objeto possui uma matriz de transformação específica. O seguinte código mostra a criação e aplicação das matrizes de cada objeto e foi retirado do arquivo [index.html](https://github.com/andrebariani/Atividade_CG/blob/master/index.html) das linhas 71 à 84:
        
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
O seguinte código foi extraído do arquivo [index.html](https://github.com/andrebariani/Atividade_CG/blob/master/index.html) das linhas 65 à 69 e mostra a criação da matriz de visualização e a sua aplicação:

        let scene = new THREE.Scene();
        var scene_matrix = new THREE.Matrix4().makeTranslation(0, 0.5, 0);
        scene.applyMatrix(scene_matrix);
        scene.add(directionalLight);
        scene.add(directionalLightHelper);

### Duas posições distintas de câmeras
