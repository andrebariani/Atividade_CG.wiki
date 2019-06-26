Nesta secção vamos apresentar como os requisitos do trabalho foram cumpridos
## Visualização de pelo menos dois objetos diferentes
A cena apresentada possui 8 objetos distintos, um carro (DeLorean), um golfinho, uma palmeira, uma lanterna com temática japonesa, uma esfera que representa um sol, uma pista com uma montanha, um oceano e uma linha.
## Iteração do usuário movendo pelo menos um dos objetos
O usuário pode apertar as teclas 'a' ou 's' para subir ou descer a lanterna na cena e as teclas 'z' ou 'x' para rotacionar a lanterna em volta do carro.
## Construção das matrizes na CPU para envio a GPU
Todas as matrizes dos objetos são criadas e manipuladas antes de serem adicionadas na cena. A cena por sua vez, possui a sua matriz manipulada antes de ser exibida também. A cena é processada no browser ao ser enviada para a função animate, que realiza todas as animações e renderizações das cenas no browser e o envia as matrizes e objetos para a GPU.
## Matriz de Transformação do modelo (uma diferente para cada modelo)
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

## Matriz de Visualização (uma para toda a a cena)
O objeto `scene` possui uma matriz que define uma base final à qual as matrizes de todos os outros objetos são convertidas. O código abaixo aplica uma matriz de visualização para a cena inteira:
```
        scene.applyMatrix(
            new THREE.Matrix4()
        );
```
## Duas posições distintas de câmeras
Temos no projeto um total de 5 câmeras. O usuário pode trocar entre as câmeras com as teclas 1, 2, 3, 4 e 5. As câmeras 1, 2, 3 e 4 são câmeras de projeção em perspectiva e ficam em posições diferentes. A câmera 5 é uma câmera de projeção ortogonal.
O usuário pode clicar o botão direito ou esquerdo e arrastar o mouse para mudar o ângulo e a posição de qualquer uma das câmeras disponíveis.

## Implementação de uma curva
Foi implementado uma curva de Bézier como um objeto. A curva contém um ponto de início, um ponto final e dois pontos de controle definidos pelos pontos: (-5, 0, 0), (5, 0, 0), (-2, 5, 0) e (6, 5, 0) respectivamente. A criação da curva de Bézier está no arquivo [curve.js](https://github.com/andrebariani/Atividade_CG/blob/master/js/scenes/curve.js) e é descrita como:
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
## Shader com iluminação e tonalização phong
Foi criado um vertex shader e um fragment shader com iluminação e tonalização phong, os códigos se encontram no arquivo [index.html](https://github.com/andrebariani/Atividade_CG/blob/master/index.html). O vertex shader é descrito como:
``` 
        varying vec3 normalInterp;
        varying vec3 vertPos;

        void main(){
            vec4 vertPos4 = modelViewMatrix * vec4(position, 1.0);
            vertPos = vec3(vertPos4) / vertPos4.w;
            normalInterp = vec3(normalMatrix * normal);
            gl_Position = projectionMatrix * vertPos4;
        }
``` 
O fragment shader é descrito como:
``` 
        precision mediump float;
        varying vec3 normalInterp;  // Surface normal
        varying vec3 vertPos;       // Vertex position
        uniform int mode;   // Rendering mode
        uniform float Ka;   // Ambient reflection coefficient
        uniform float Kd;   // Diffuse reflection coefficient
        uniform float Ks;   // Specular reflection coefficient
        uniform float shininessVal; // Shininess
        // Material color
        uniform vec3 ambientColor;
        uniform vec3 diffuseColor;
        uniform vec3 specularColor;
        uniform vec3 lightPos; // Light position
        
        void main() {
          vec3 N = normalize(normalInterp);
          vec3 L = normalize(lightPos - vertPos);
        
          // Lambert's cosine law
          float lambertian = max(dot(N, L), 0.0);
          float specular = 0.0;
          if(lambertian > 0.0) {
            vec3 R = reflect(-L, N);      // Reflected light vector
            vec3 V = normalize(-vertPos); // Vector to viewer
            // Compute the specular term
            float specAngle = max(dot(R, V), 0.0);
            specular = pow(specAngle, shininessVal);
          }
          gl_FragColor = vec4(Ka * ambientColor +
                              Kd * lambertian * diffuseColor +
                              Ks * specular * specularColor, 1.0);
        
          // only ambient
          if(mode == 2) gl_FragColor = vec4(Ka * ambientColor, 1.0);
          // only diffuse
          if(mode == 3) gl_FragColor = vec4(Kd * lambertian * diffuseColor, 1.0);
          // only specular
          if(mode == 4) gl_FragColor = vec4(Ks * specular * specularColor, 1.0);
```
Com os shaders criados, aplicamos ambos em uma outra variável chamada `shaderMaterial`:
``` 
        var shaderMaterial = new THREE.ShaderMaterial({
            uniforms: {
                mode: new THREE.Uniform(1),
                Ka: new THREE.Uniform(0.5),
                Kd: new THREE.Uniform(0.5),
                Ks: new THREE.Uniform(0.5),
                shininessVal: new THREE.Uniform(1),
                ambientColor: new THREE.Uniform(new THREE.Color(0xffdd00)),
                diffuseColor: new THREE.Uniform(new THREE.Color(0xe8c900)),
                specularColor: new THREE.Uniform(new THREE.Color(0xff8400)),
                lightPos: new THREE.Uniform(lampWorldPosition),
            },
            vertexShader: document.getElementById('vertexShader').textContent,
            fragmentShader: document.getElementById('fragmentShader').textContent,
        });
```
Após a criação da variável, criamos aplicamos o shader na esfera e a adicionamos na cena.