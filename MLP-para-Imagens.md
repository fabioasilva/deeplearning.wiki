

Em um problema real de Redes Neurais, normalmente uma instância pode possuir inúmeras entradas, resultando em uma arquitetura de rede extensa com muitos neurônios e de múltiplas camadas.

Um exemplo comum de aplicação nesse escopo é um classificador de imagens, em que cada entrada representa um neurônio da camada de entrada. Sabendo disso, esse notebook tem como objetivo implementar uma Rede Neural Multicamada (MLP) para o dataset MNIST. O MNIST é um dataset de dígitos escritos a mão, conforme Figura 1.
![](https://github.com/fabioasilva/deeplearning/blob/master/mninst.png)
A MLP deve ser implementada de forma a utilizar uma arquitetura simples e ainda, assim, obter uma performance elevada. Ao final, três modelos de rede devem ser implementados e comparados. Os detalhes de implementação devem ser justificados a cada questão e será dividido em 5 etapas:

# 1- Leitura, visualização e Préprocessamento do dataset
def one_hot(true_labels):<br>
    """<br>
    Função que implementa o one-hot encoding<br>
    Entrada: true_labels - array original com os labels<br>
    Retorna: labels - conversão one-hot<br>
    """<br>
    return np_utils.to_categorical(true_labels)<br>
<br>
## Leitura do dataset
(x_train, y_train), (x_test, y_test) = mnist.load_data()
## Visualizar instâncias
plt.imshow(x_train[5], cmap=plt.get_cmap('gray'))<br>
plt.title(y_train[5])<br>
plt.show()<br>
![](https://github.com/fabioasilva/deeplearning/blob/master/numero_2.png)
## Print - informações das instâncias
img_rows, img_cols = x_train.shape[1], x_train.shape[2]  # dimensões da imagem<br>
<br>
x_train = x_train.reshape(x_train.shape[0], img_rows * img_cols)<br>
x_test = x_test.reshape(x_test.shape[0], img_rows * img_cols)<br>
<br>
print('Instâncias de treinamento:', x_train.shape[0])<br>
print('Instâncias de teste:', x_test.shape[0])<br><br>
**> Instâncias de treinamento: 60000**<br>
**> Instâncias de teste: 10000**<br>

## Normalizar
x_train = x_train / 255.0<br>
x_test =  x_test / 255.0<br>
<br>

# 2- Conversão do array de predições Y

y_train = one_hot(y_train)<br>
y_test = one_hot(y_test)<br>
<br>
num_classes = y_train.shape[1]<br>
print('classes:', num_classes)<br>
<br>
**> classes: 10**<br>

# 3- Definição da topologia da rede (camadas e neurônios)

model = Sequential()<br>
model.add(Dense(100, activation='relu', input_shape=(img_rows * img_cols,)))<br>
model.add(Dropout(0.2))<br>
model.add(Dense(100, activation='relu'))<br>
model.add(Dropout(0.2))<br>
model.add(Dense(num_classes, activation='softmax'))<br>

# 4- Definir otimizador, função custo e modo do treinamento (batch, mini-batch, estocástico)

batch_size = 1000<br>
epochs = 10<br>
<br>
model.compile(loss='categorical_crossentropy',<br>
              optimizer=RMSprop(),<br>
              metrics=['accuracy'])<br>
<br>
history = model.fit(x_train, y_train,<br>
                    batch_size=batch_size,<br>
                    epochs=epochs,<br>
                    validation_data=(x_test, y_test))<br>
<br>
score = model.evaluate(x_test, y_test)<br>
<br>

# 5- Treinamento e avaliação de resultados

<br>
model.summary()<br>
<br>
print('Test loss:', score[0])<br>
print('Test accuracy:', score[1])<br>

## Arquitetura 1
![](https://github.com/fabioasilva/deeplearning/blob/master/arquitetura_1.png)
## Arquitetura 2
![](https://github.com/fabioasilva/deeplearning/blob/master/arquitetura_2.png)
## Arquitetura 3
![](https://github.com/fabioasilva/deeplearning/blob/master/arquitetura_3.png)