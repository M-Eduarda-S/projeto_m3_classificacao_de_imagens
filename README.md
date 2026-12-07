# Projeto M3 - Classificação de Imagens

## Descrição
Este repositório contém a implementação do **Projeto M3 – Classificação de Imagens**, desenvolvido para a disciplina de Processamento de Imagens.

O trabalho foi desenvolvido em `Python` utilizando o `Google Colab` e aborda a classificação de imagens por meio de **Redes Neurais Convolucionais (CNN)**, com o dataset **[Fashion-MNIST](https://keras.io/api/datasets/fashion_mnist/)**. Também foram realizados experimentos com técnicas de pré-processamento e ampliação das imagens (*upscaling*), avaliando seus efeitos na classificação.

## Disciplina:
Processamento de Imagens 

## Acadêmicas:
- Beatriz Pimentel Bagesteiro Alves
- Maria Eduarda Santos
- Yasmin Tarnovski Faccin

## Conteúdo
- Pré-processamento das imagens:
  - Testes com filtros de suavização e realce;
  - Aplicação de operações de brilho e contraste;
  - Comparação dos resultados e seleção das técnicas utilizadas nos experimentos seguintes.
- Redes Neurais Convolucionais (CNN):
  - Implementação e treinamento de modelos CNN;
  - Testes com diferentes configurações e parâmetros;
  - Avaliação e comparação dos resultados.
- Upscaling das imagens:
  - Ampliação das imagens originais (28x28 pixels (original));
  - Aplicação de pré-processamento nas imagens ampliadas (56x56 e 84x84 pixels);
  - Avaliação dos resultados da classificação em diferentes resoluções.
- Avaliação dos resultados:
  - Comparação das acurácias;
  - Análise das matrizes de confusão e métricas por classe.

## Tecnologias utilizadas
- Python
- Google Colab
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- scikit-image
 
## Arquivo

O arquivo `.ipynb` está disponível neste repositório. Como o notebook possui um tamanho grande, ele pode não ser exibido diretamente pelo GitHub.

Para visualizar e executar o trabalho, é necessário **baixar o arquivo `.ipynb` e abri-lo no Google Colab**.

- `projeto_m3_classificacao_de_imagens.ipynb` - Notebook com as implementações, testes, comparações e resultados das duas partes do trabalho.

## Dataset utilizado

O trabalho utiliza o **[Fashion-MNIST](https://keras.io/api/datasets/fashion_mnist/)**, disponibilizado pelo Keras, composto por **70.000 imagens** em tons de cinza, com resolução de **28x28 pixels** e distribuídas em **10 classes** de roupas e calçados.

- 60.000 imagens de treinamento (6.000 por classe);
- 10.000 imagens de teste (1.000 por classe).

Do conjunto de treinamento, **20%** foram separados para validação, resultando em 48.000 imagens para treinamento e 12.000 para validação.
