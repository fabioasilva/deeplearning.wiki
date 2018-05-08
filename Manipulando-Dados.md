# Definição do problema

Nessa atividade, será utilizado como base de dados informações dos passageiros do Titanic para identificar quais passageiros sobreviveram. No Titanic, uma das razões que causou o naufrágio foi que não havia botes salva-vidas suficientes para os passageiros e a tripulação. Dentre os passageiros, alguns grupos de pessoas tinham maior probabilidade de sobreviver do que outros, como mulheres, crianças e a classe alta. Dessa forma, o problema consiste em utilizar rede neural para identificar quais pessoas poderiam sobreviver. A base de dados é dividida em treino e teste, considere a base de teste titanic3.xls. Para leitura do arquivo em Python, utilize a função do Pandas para leitura de arquivos. **O treino deverá ser realizado por validação cruzada e por holdout e os resultados devem ser comparados.**

### # Passo 1 - Leitura do dataset
dataset = read_csv('titanic3.csv') # Problemas com a biblioteca para leitura de xls<br>
print(dataset.shape)<br>
**> (1309, 14)<br>**
# Entendendo o dataset

Para iniciar, deve-se analisar os atributos de entrada do dataset, seus tipos e o atributo alvo (label/rótulo). Isso pode ser feito através do Pandas, biblioteca de Python específica para análise e preprocessamento de dados.

print(dataset.describe())<br><br>
![](https://github.com/fabioasilva/deeplearning/blob/master/describe.png)

# Identificando problemas

Mesmo com uma base de dados previamente definida, muitas vezes existem problemas que não foram tratados nela, sendo necessário analisar manualmente. Dentre os problemas, para bases de texto, três são bastante comuns:

### #     Instâncias com informações faltando (NaN) para determinados atributos
dataset = dataset.dropna(axis=0, subset=['embarked']) # drop<br>
print(dataset.shape)<br>
**> (1307, 14)<br>**
<br>
dataset = dataset.fillna(dataset.mean()['age':'age']) # fill<br>
dataset = dataset.fillna(dataset.mean()['fare':'fare']) # fill<br>

### #     Dados discrepantes e outliers
dataset.boxplot()<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/boxplot.png)<br>
P = percentile(dataset['fare'], [99])<br>
dataset = dataset[(dataset['fare'] <= P[0])]<br>
print(dataset.shape)<br>
**> (1297, 14)<br>**
<br>

### #     Dados desbalanceados
print(dataset.groupby('survived').count())<br>
survived<br>
0            807<br>
1            490<br>

### # Passo 2 - Separar atributos e classes com redução da dimensão - name ticket	cabin	boat	body	home.dest
x = DataFrame(dataset, columns='pclass	sex	age	sibsp	parch	fare	embarked'.split('	'))<br>
y = DataFrame(dataset['survived'])<br>

# Ajustes em atributos não numéricos
x['sex'] = x['sex'].apply(lambda x: x.replace('female', '1').replace('male', '0')).astype('int')<br>
x['embarked'] = x['embarked'].apply(lambda x: x.replace('C', '0').replace('Q', '0.5').replace('S', '1')).astype('float')<br>

# Correlação dos atributos

Uma vez que o dataset foi analisado e possíveis erros foram corrigidos, é importante também verificar a correlação dos atributos. A correlação é uma métrica estatística que mede a associação entre os atributos. Caso existam atributos altamente correlacionados, pode-se excluir alguns deles, permanecendo apenas um dos atributos correlacionados.

Dessa forma, nessa etapa, calcule a correlação entre os atributos. Considere utilizar algumas formas de visualização para melhor interpretação dos resultados.

print(x.corr())<br><br>
![](https://github.com/fabioasilva/deeplearning/blob/master/corr.png)<br><br>
scatter_matrix(x)<br>
plt.show()<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/correlacao.png)

# Implementando a Rede Neural

Uma vez que a base de dados foi analisada e possíveis problemas foram corrigidos, pode-se implementar a rede neural. Para esse problema, é necessário uma arquitetura multicamada MLP de no máximo 6 camadas escondidas, recomendando-se a implementação das camadas de forma gradual. Da mesma forma, cada camada deverá conter no máximo 30 neurônios. Além disso, recomenda-se a utilização de técnicas de regularização como Dropout, normalização do batch e normalização L2.

Utilize o otimizador de sua escolha para o treinamento por batch, aumente a quantidade de epochs e batch também gradativamente, não é necessário uma quantidade muito alta para resolução do problema. Ao final, mostre a curva de treinamento e a matriz de confusão obtida para o problema.

# Holdout<br>
X_train, X_test, y_train, y_test = train_test_split(x, y, test_size=0.2)<br>
<br>
X = tf.placeholder(tf.float32, shape=[None,7], name = 'X')<br>
Y = tf.placeholder(tf.float32, shape=[None,1], name = 'Y')<br>
<br>
w1 = tf.Variable(tf.random_uniform([7,7], -1, 1), name="w1")<br>
w2 = tf.Variable(tf.random_uniform([7,1], -1, 1), name="w2")<br>
<br>
b1 = tf.Variable(tf.zeros([7]), name="b1")<br>
b2 = tf.Variable(tf.zeros([1]), name="b2")<br>
<br>
hidden = tf.sigmoid(tf.add(tf.matmul(X, w1),b1)) #camada escondida<br>
y_pred = tf.sigmoid(tf.add(tf.matmul(hidden,w2),b2)) #camada de saída<br>
<br>
loss = tf.reduce_mean(tf.squared_difference(y_pred, Y))<br>
<br>
optimizer = tf.train.AdamOptimizer(0.1).minimize(loss)<br>

![](https://github.com/fabioasilva/deeplearning/blob/master/holdout.png)
![](https://github.com/fabioasilva/deeplearning/blob/master/holdout_loss.png)

# Validação Cruzada
kf = KFold(n_splits=3)<br>
<br>
accu_list = []<br>
for k, (train_index, test_index) in enumerate(kf.split(X=x)):<br>
    X_train, X_test = x.values[train_index], x.values[test_index]<br>
    y_train, y_test = y.values[train_index], y.values[test_index]<br>
<br>
    for epoch in range(80):<br>
        sess.run(optimizer, feed_dict={X: X_train, Y: y_train})<br>
        train_loss = sess.run(loss, feed_dict={X: X_train, Y: y_train})<br>
        test_loss = sess.run(loss, feed_dict={X: X_test, Y: y_test})<br>
        train_losses.append(train_loss)<br>
        test_losses.append(test_loss)

![](https://github.com/fabioasilva/deeplearning/blob/master/validacao_cruzada.png)
### Split 1
![](https://github.com/fabioasilva/deeplearning/blob/master/vc1_loss.png)
### Split 2
![](https://github.com/fabioasilva/deeplearning/blob/master/vc2_loss.png)
### Split 3
![](https://github.com/fabioasilva/deeplearning/blob/master/vc3_loss.png)

# Regularização L2

## Holdout<br>
loss = tf.reduce_mean(tf.squared_difference(y_pred, Y))<br>
<br>
**regularizers = tf.nn.l2_loss(w1) + tf.nn.l2_loss(w2)**<br>
**loss = tf.reduce_mean(loss + 0.01 * regularizers)**<br>
<br>
optimizer = tf.train.AdamOptimizer(0.1).minimize(loss)<br>

![](https://github.com/fabioasilva/deeplearning/blob/master/holdout_L2.png)
![](https://github.com/fabioasilva/deeplearning/blob/master/holdout_loss_L2.png)

## Validação Cruzada

![](https://github.com/fabioasilva/deeplearning/blob/master/validacao_cruzada_L2.png)
### Split 1
![](https://github.com/fabioasilva/deeplearning/blob/master/vc1_loss_L2.png)
### Split 2
![](https://github.com/fabioasilva/deeplearning/blob/master/vc2_loss_L2.png)
### Split 3
![](https://github.com/fabioasilva/deeplearning/blob/master/vc3_loss_L2.png)