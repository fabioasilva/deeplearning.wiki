1) A representação de uma determinada mensagem digital ternária, isto é formada por três bits,
forma um cubo cujos vértices correspondem a mesma representação digital. Supondo que ao
transmitirmos esta mensagem a mesma possa ser contaminada por ruído formado em torno de
cada vértice uma nuvem esférica de valores aleatórios com raio máximo é 0.1. Formule este
problema como um problema de classificação de padrões e treine uma rede de Perceptron de
Rosenblatt (Perceptron de camada única) para atuar como classificador/decodificador. Para
solução do problema defina antes um conjunto de treinamento e um conjunto de validação.

Dica: O problema pode ser formulado como um problema de classificação de 8 padrões
diferentes, sendo que cada padrão representa um vértice do cubo.

Padrão 1: x = {0,0,0} com vetor resposta d = {1.0​, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0}
Padrão 2: x = {0,0,1} com vetor resposta d = {-1.0, 1.0​, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0}
Padrão 3: x = {0,1,0} com vetor resposta d = {-1.0, -1.0, 1.0​, -1.0, -1.0, -1.0, -1.0, -1.0}
Padrão 4: x = {0,1,1} com vetor resposta d = {-1.0, -1.0, -1.0, 1.0​, -1.0, -1.0, -1.0, -1.0}
Padrão 5: x = {1,0,0} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, 1.0​, -1.0, -1.0, -1.0}
Padrão 6: x = {1,0,1} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, 1.0​, -1.0, -1.0}
Padrão 7: x = {1,1,0} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, -1.0, 1.0​, -1.0}
Padrão 8: x = {1,1,1} com vetor resposta d = {-1.0, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0, 1.0​}
