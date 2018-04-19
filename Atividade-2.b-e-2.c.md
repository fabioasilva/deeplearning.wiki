**2)** Implemente uma rede perceptron de múltiplas camadas treinando-a com os seguintes algoritmos:

**b) algoritmo da retropropagação em modo por lote usando a regra delta;<br>
c) algoritmo da retropropagação usando a regra delta com termo do momento;**

### Topologia:
input_size = 3  # vertices do cubo<br>
num_hidden = 0  # não temos neurônios na camada oculta - Perceptron de Rosenblatt (Perceptron de camada única)<br>
output_size = 8  # oito neurônios na camada de saída, um para cada um dos oito padrões<br>

### Parâmetros:
learning_rate = 0.5<br>
activation_fn = 'signum'<br>
num_epoch = 15<br>
batch_size = 10<br>
momentum = 0.01<br>

### Conjunto de treinamento: 80
[0.08798375281603794, -0.0657064048051377, 0.09919985025649332] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[-0.0598531879033974, 0.046638539010256205, -0.07393752423501812] [1, -1, -1, -1, -1, -1, -1, -1<br>]
[-0.07158312017290439, 0.037399061183820526, -0.06191325561243732] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[-0.039617098252240156, -0.07821471574576797, 0.9556054278776607] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0.04110115926078226, 0.03424572520550193, 0.9032532581920235] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0.07097855293280228, 0.054964763564307906, 0.9035322925994442] [-1, 1, -1, -1, -1, -1, -1, -1]<br>

**Erro quadratico medio (estocástico):** [7.25, 3.75, 3.5, **3.75**, 2.75, 1.25, 0.25, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]<br>
**Erro quadratico medio (c/momentum):** [6.75, 3.75, 3.5, 3.25, 3.0, 1.75, 0.75, 0.75, 0.5, 0.5, 0.5, 0.25, 0.0, 0.0, 0.0]
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_2c.png)
### Conjunto de validaçao:
[0, 0, 0] [1, -1, -1, -1, -1, -1, -1, -1] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0, 0, 1] [-1, 1, -1, -1, -1, -1, -1, -1] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0, 1, 0] [-1, -1, 1, -1, -1, -1, -1, -1] [-1, -1, 1, -1, -1, -1, -1, -1]<br>
[0, 1, 1] [-1, -1, -1, 1, -1, -1, -1, -1] [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[1, 0, 0] [-1, -1, -1, -1, 1, -1, -1, -1] [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[1, 0, 1] [-1, -1, -1, -1, -1, 1, -1, -1] [-1, -1, -1, -1, -1, 1, -1, -1]<br>
[1, 1, 0] [-1, -1, -1, -1, -1, -1, 1, -1] [-1, -1, -1, -1, -1, -1, 1, -1]<br>
[1, 1, 1] [-1, -1, -1, -1, -1, -1, -1, 1] [-1, -1, -1, -1, -1, -1, -1, 1]<br>
