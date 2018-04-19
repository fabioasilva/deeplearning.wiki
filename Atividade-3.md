**3)** Usando algoritmos implementados na questão 2, aproxime as funções abaixo. Compare os resultados com as curvas exatas, para o caso dos itens b e c e apresente para cada caso a curva do erro médio de treinamento com relação ao número de épocas e a curva do erro médio com o conjunto de validação. Faça uma análise comparativa sobre a convergência de cada um dos algoritmos.

**a) ​a função lógica XOR**

### Topologia:
input_size = 2  # entradas do XOR/sen<br>
num_hidden = 2<br>
output_size = 1<br>

### Parâmetros:
learning_rate = 5<br>
activation_fn = 'sigmoid'<br>
num_epoch = 300<br>
batch_size = 1<br>
momentum = 0<br>

**Conjunto de treinamento:** 4<br>
[0, 0] [0]<br>
[0, 1] [1]<br>
[1, 0] [1]<br>
[1, 1] [0]<br>

**Erro quadratico medio:** [0.19285203847152582, 0.18615887446016188, 0.17986266305361132, 0.1738805099205925, 
0.1673821564973113, 0.1599436821760804, 0.15153402418837542, 0.14268073400354966, 0.1344839949062848, <br>
:<br>
0.00017323404958778397, 0.00017257810594117494, 0.0001719270969564582, 0.0001712809667677506, 0.000170639660355999, 0.00017000312353288743, 0.00016937130292510075, 0.00016874414595895239]<br>

**Conjunto de validaçao:**<br>
[0, 0] [0] [0.020354921207515846]<br>
[0, 1] [1] [0.985900106982222]<br>
[1, 0] [1] [0.9830747442553875]<br>
[1, 1] [0] [0.02093429469392185]<br>

**b) f(x) = sen(pi.x) / pi.x, 0 <= x <= 4**

