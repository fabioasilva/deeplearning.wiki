<b>1)</b> A representação de uma determinada mensagem digital ternária, isto é formada por três bits, forma um cubo cujos vértices correspondem a mesma representação digital. Supondo que ao transmitirmos esta mensagem a mesma possa ser contaminada por ruído formado em torno de cada vértice uma nuvem esférica de valores aleatórios com raio máximo é 0.1. Formule este problema como um problema de classificação de padrões e treine uma rede de Perceptron de Rosenblatt (Perceptron de camada única) para atuar como classificador/decodificador. Para solução do problema defina antes um conjunto de treinamento e um conjunto de validação.

Dica: O problema pode ser formulado como um problema de classificação de 8 padrões diferentes, sendo que cada padrão representa um vértice do cubo.

Padrão 1: x = {0,0,0} com vetor resposta d = {1.0​, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0}<br>
Padrão 2: x = {0,0,1} com vetor resposta d = {-1.0, 1.0​, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0}<br>
Padrão 3: x = {0,1,0} com vetor resposta d = {-1.0, -1.0, 1.0​, -1.0, -1.0, -1.0, -1.0, -1.0}<br>
Padrão 4: x = {0,1,1} com vetor resposta d = {-1.0, -1.0, -1.0, 1.0​, -1.0, -1.0, -1.0, -1.0}<br>
Padrão 5: x = {1,0,0} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, 1.0​, -1.0, -1.0, -1.0}<br>
Padrão 6: x = {1,0,1} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, 1.0​, -1.0, -1.0}<br>
Padrão 7: x = {1,1,0} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, -1.0, 1.0​, -1.0}<br>
Padrão 8: x = {1,1,1} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0, 1.0​}<br>

**2)** Implemente uma rede perceptron de múltiplas camadas treinando-a com os seguintes algoritmos:

**a) algoritmo da retropropagação em modo estocástico usando a regra delta;**

### Topologia:
input_size = 3  # vertices do cubo<br>
num_hidden = 0  # não temos neurônios na camada oculta - Perceptron de Rosenblatt (Perceptron de camada única)<br>
output_size = 8  # oito neurônios na camada de saída, um para cada um dos oito padrões<br>

### Parâmetros:
learning_rate = 0.5<br>
activation_fn = 'signum'<br>
num_epoch = 15<br>
batch_size = 1<br>
momentum = 0.0<br>

### Conjunto de treinamento: 80
[-0.08507569767372145, 0.0916290227954493, -0.09216469532823032] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.03846119393198981, -0.09115570244452634, 0.034138146421702785] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[-0.026202164353545297, 0.024823158299123915, -0.0005261138709183432] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.06236496382266077, 0.047499981870958254, 0.991454304172059] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[-0.06690175804279105, 0.05642744344825026, 1.0056267849012048] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0.02926940157977085, -0.045829161816807226, 0.9901299242662494] [-1, 1, -1, -1, -1, -1, -1, -1]<br>

**Erro quadratico medio:** [7.25, 3.75, 3.5, **3.75**, 2.75, 1.25, 0.25, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_1.png)
### Conjunto de validaçao:
[0, 0, 0] [1, -1, -1, -1, -1, -1, -1, -1] [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0, 0, 1] [-1, 1, -1, -1, -1, -1, -1, -1] [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0, 1, 0] [-1, -1, 1, -1, -1, -1, -1, -1] [-1, -1, 1, -1, -1, -1, -1, -1]<br>
[0, 1, 1] [-1, -1, -1, 1, -1, -1, -1, -1] [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[1, 0, 0] [-1, -1, -1, -1, 1, -1, -1, -1] [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[1, 0, 1] [-1, -1, -1, -1, -1, 1, -1, -1] [-1, -1, -1, -1, -1, 1, -1, -1]<br>
[1, 1, 0] [-1, -1, -1, -1, -1, -1, 1, -1] [-1, -1, -1, -1, -1, -1, 1, -1]<br>
[1, 1, 1] [-1, -1, -1, -1, -1, -1, -1, 1] [-1, -1, -1, -1, -1, -1, -1, 1]<br>
