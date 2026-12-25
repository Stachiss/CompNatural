# Computação Natural

Repositório de trabalhos acadêmicos desenvolvidos durante a
disciplina de Computação Natural do curso de Ciência da Computação
da Universidade Estadual do Centro-Oeste (UNICENTRO).

## Objetivo

Explorar técnicas de inteligência computacional, algoritmos
evolutivos e redes neurais artificiais por meio de experimentos
práticos utilizando Python.

Os trabalhos foram desenvolvidos a partir de materiais e códigos
disponibilizados pelo professor da disciplina, com adaptações
realizadas durante as atividades acadêmicas.

## Trabalhos desenvolvidos

### Evolução Diferencial

Aplicação do algoritmo de Evolução Diferencial (Differential
Evolution) ao problema de despacho econômico de energia elétrica,
buscando minimizar os custos de geração respeitando as restrições
de potência e demanda.

Foram estudados dois cenários:

- Sistema com 13 geradores.
- Sistema com 40 geradores.

### Perceptron Multicamadas (MLP)

Estudo de redes neurais artificiais do tipo Multilayer Perceptron
para classificação de imagens utilizando o conjunto de dados
CIFAR-100.

### Redes Neurais Convolucionais (CNN)

Estudo de redes neurais convolucionais para classificação de
imagens do conjunto CIFAR-100, explorando técnicas como:

- Convolução.
- Max Pooling.
- Batch Normalization.
- Dropout.
- Funções de ativação.

### Redes Generativas Adversariais (GAN)

Implementação de uma rede generativa adversarial para geração
de imagens de dígitos manuscritos utilizando o conjunto de dados
MNIST.

A arquitetura é composta por duas redes neurais:

- **Gerador:** responsável pela geração de imagens a partir de
  vetores de ruído aleatório.
- **Discriminador:** responsável por distinguir imagens reais
  de imagens produzidas pelo gerador.

#### Resultados

Foram salvas versões do gerador após 5.000, 10.000 e 20.000
passos de treinamento. Para a comparação visual, foram
utilizados os mesmos vetores de ruído em cada etapa.

![Evolução do treinamento da GAN](gan/resultados/comparacao_gan.png)

Os [modelos treinados](gan/modelos/) estão disponíveis para
reprodução dos resultados sem a necessidade de realizar
um novo treinamento.

## Tecnologias utilizadas

- Python
- NumPy
- SciPy
- TensorFlow
- Keras
- Matplotlib

## Ambientes de desenvolvimento

- Google Colab
- Visual Studio Code
- Jupyter Notebook
