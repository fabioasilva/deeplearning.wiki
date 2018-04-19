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
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_3.png)

**Conjunto de validaçao:**<br>
[0, 0] [0] [0.020354921207515846]<br>
[0, 1] [1] [0.985900106982222]<br>
[1, 0] [1] [0.9830747442553875]<br>
[1, 1] [0] [0.02093429469392185]<br>

**b) f(x) = sen(pi.x) / pi.x, 0 <= x <= 4**

### Topologia:
input_size = 2  # entradas do XOR/sen<br>
num_hidden = 6<br>
output_size = 1<br>

### Parâmetros:
learning_rate = 0.5<br>
activation_fn = 'tanh'<br>
num_epoch = 150<br>
batch_size = 1<br>
momentum = 0<br>

**Conjunto de treinamento:** 1000<br>
[3.231587488106705] [-0.06550658924403334]<br>
[0.9285388519894284] [0.07631600170246143]<br>
[0.31842030152331446] [0.8413665010249415]<br>
[2.2488277493297515] [0.09971801898229174]<br>
[1.9076492899545805] [-0.04773443292841543]<br>
[2.6088191218343812] [0.11495223809516886]<br>
[2.572038210900771] [0.12060200537544855]<br>
[2.560516480124487] [0.12207480605286242]<br>
[1.974344799167823] [-0.01298022186428385]<br>
[2.122235435370394] [0.0561922730349754]<br>

**Erro quadratico medio:** [0.2236995319051822, 0.01357939632185055, 0.009160452131236204, 0.007080260016618813, <br>
0.006033505359921264, 0.005410842002261859, 0.004908410702679345, 0.004488116730145821, 0.004137645931274854, <br>
:<br>
0.00027113279816948883, 0.00026968674593253454, 0.0002682650861462052, 0.00026686694622810026, 0.000265491494854346, <br>
0.00026413793986017407, 0.0002628055262359517, 0.00026149353421661]<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_3b.png)

**Aproximação da função:**<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_3sen.png)