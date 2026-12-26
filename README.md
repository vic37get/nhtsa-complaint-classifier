# Classificação de Reclamações de Veículos da NHTSA

Pipeline completa de processamento e modelagem de dados a partir de reclamações de veículos registradas na NHTSA entre 2014 e 2024. O objetivo é predizer o tipo de componente do veículo relatado em cada reclamação, usando técnicas de processamento de linguagem natural e machine learning.

O modelo treinado está publicado no Hugging Face: [vic35get/nhtsa_complaints_classifier](https://huggingface.co/vic35get/nhtsa_complaints_classifier). O dataset também está disponível: [vic35get/nhtsa_complaints_dataset](https://huggingface.co/datasets/vic35get/nhtsa_complaints_dataset).

## Metodologia

![Fluxograma da pipeline](/data/img/fluxogram.png)

1. Aquisição e pré-processamento: coleta das reclamações da NHTSA, limpeza textual, correções e tokenização.
2. Engenharia de features: transformação dos textos em representações numéricas com embeddings.
3. Treinamento: implementação e avaliação de modelos de classificação baseados em BERT.
4. Avaliação: teste de diferentes hiperparâmetros para otimizar o desempenho.
5. Deploy: API para consumo do modelo, conteinerizada com Docker para portabilidade e integração com aplicações externas.

## Autor

Victor Ribeiro da Silva. Contato pelo [LinkedIn](https://www.linkedin.com/in/victor-ribeiro-silvaa) e pelo [Hugging Face](https://huggingface.co/vic35get).
