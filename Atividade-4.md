**4)** Considere um problema de classificação de padrões constituído de oito padrões. A distribuição dos padrões forma um círculo centrado na origem de raio unitário e contido no círculo um losango também centrado na origem e com lados iguais a raiz de 2. Os dados das classe C1, C2, C3, C4 corresponde aos quatro setores do losango e as outras quatro classes correspondem aos setores delimitados pelo círculo e os lados do losango. Após gerar aleatoriamente dados que venham formar estas distribuições de dados, selecione um conjunto de treinamento e um conjunto de validação. Treine uma rede perceptron para classificar os padrões associados a cada uma das classes. Verifique o desempenho do classificador usando o conjunto de validação e calculando a matriz de confusão.

Dica: Considere que os oitos padrões estavam dispostos geometricamente da seguinte forma:
![](https://github.com/fabioasilva/deeplearning/blob/master/Padr%C3%A3o%20com%208%20%C3%A1reas.png)

### Topologia:
input_size = 2  # coordenadas x,y<br>
num_hidden = 6  # 1 para cada padrão de reta<br>
output_size = 8  # one-of-c-classes<br>

### Parâmetros:
learning_rate = 0.5<br>
activation_fn = 'signum'<br>
num_epoch = 100<br>
batch_size = 1<br>
momentum = 0.01<br>

**Conjunto de treinamento:** 7834<br>
[0.02041081107317755, 0.21852845642845797] 1 [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.2489273402955663, -0.15205076691174635] 4 [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[-0.29998599229059253, 0.5332745698794583] 2 [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[-0.18639008358581877, 0.3106472139396108] 2 [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[-0.9269690666059858, 0.1832745436788168] 6 [-1, -1, -1, -1, -1, 1, -1, -1]<br>
[0.17123225446267742, 0.8860237705101845] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[0.36230946609192194, 0.26330478480907327] 1 [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.6094887713950587, 0.4012101265221977] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[0.7122992166233624, 0.14722308351483004] 1 [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.8519988072719924, 0.37285039020116906] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_4treina.png)
<br>**Curiosidade:** Padrão obtido utilizando 20 camadas ocultas e 20 de saída<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/Figure_2.png)

**Erro quadratico medio:** [1.9757467449578758, 1.3346949195813123, 0.8736277763594588, 0.6367117692111309, 0.631095225938218, 0.6004595353586929, 0.5667602757212152, 0.5636967066632627, 0.48659688537145773, <br>
:<br>
0.22517232575950982, 0.19555782486596884, 0.21700280827163645, 0.26576461577738064, 0.22338524380903754, 0.2088332907837631]<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_4erro_medio.png)
### Conjunto de validação: 7807
[-0.04693801598123848, -0.8203512776088127] 3 [-1, -1, 1, -1, -1, -1, -1, -1]<br>
[0.5152078439328736, 0.7535407416455495] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[0.08119984989610884, -0.21740789953075024] 4 [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[0.4105667997088125, -0.44873175737574567] 4 [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[0.623257417015757, 0.6989719303727342] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[0.7900779348533504, 0.1796023670623197] 1 [1, -1, -1, -1, -1, -1, -1, -1]<br>
[0.8995297464642411, 0.15939002149121184] 5 [-1, -1, -1, -1, 1, -1, -1, -1]<br>
[-0.09887378673768965, 0.32049075724477794] 2 [-1, 1, -1, -1, -1, -1, -1, -1]<br>
[0.2255662100814244, -0.027111596061666354] 4 [-1, -1, -1, 1, -1, -1, -1, -1]<br>
[0.2602946808229456, 0.6901551513430304] 1 [1, -1, -1, -1, -1, -1, -1, -1]<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/dl_4validacao_momentum.png)
### Matriz de confusão:
`> [[   0    0    0    0    0    0    0    0    0]<br>`
`>  [1215   15    0    0   34    0    0    0   20]<br>`
`>  [   0 1212    5    0    0    0    0    0    9]<br>`
`>  [   0    0 1200    0    0    0    1    0   32]<br>`
`>  [  26    0   53 1177    0    0    0    0   23]<br>`
`>  [   0    0    0    0  733    0    0    0    0]<br>`
`>  [   0   18    0    0    0  625    0    0   21]<br>`
`>  [   0    0    0    0    0    0  690    0    0]<br>`
`>  [   0    0    0   21    0    0    0  671    6]]<br>`

