# Tradução Automática — D2L 9.5

Este repositório implementa a seção **9.5** do _Dive into Deep Learning_ (D2L), criando um modelo Seq2Seq simples com GRU para traduzir frases de **inglês → francês** usando o dataset Tatoeba (`fra.txt`).

> **Nota:** Este projeto foi desenvolvido e testado no **Google Colab**, que fornece GPU gratuita para acelerar o treinamento.

---

## Como rodar no Google Colab

1. Faça upload do arquivo `.ipynb` para o seu Google Drive.
2. Abra o notebook no Google Colab.
3. Certifique-se de ativar o uso de GPU:
    - Menu superior → `Runtime` → `Change runtime type` → `T4 GPU`.
4. Execute célula por célula.

---

## 9.5.7 — Exercícios

Os exercícios a seguir foram extraídos do capítulo **9.5.7** do D2L:

**Pergunta 1:**  
_Tente valores diferentes do argumento `num_examples` na função `load_data_nmt`.  
Como isso afeta os tamanhos do vocabulário do idioma de origem e do idioma de destino?_

**Pergunta 2:**  
_O texto em alguns idiomas, como chinês e japonês, não tem indicadores de limite de palavras (por exemplo, espaço).  
A tokenização em nível de palavra ainda é uma boa ideia para esses casos? Por que ou por que não?_

---

## Respostas

### (1) Como o tamanho do vocabulário varia com `num_examples`?

Resultados obtidos durante a execução:

| num_examples | src_vocab | tgt_vocab |
| ------------ | --------: | --------: |
| 200          |        69 |        67 |
| 600          |       184 |       201 |
| 2_000        |       454 |       584 |
| 10_000       |     1_505 |     2_250 |
| ALL          |    10_012 |    17_829 |

**Observações:**

-   O tamanho dos vocabulários cresce à medida que mais exemplos (`num_examples`) são usados, mas a taxa de crescimento diminui com muitos dados.
-   O francês apresenta vocabulário maior que o inglês, refletindo diferenças morfológicas, como flexões verbais e plurais.
-   Para a análise, usamos `min_freq=2`.
    Já no treinamento, usamos `min_freq=1` para reduzir a quantidade de tokens `<unk>` e melhorar a qualidade das traduções.

---

### (2) Word-level é adequado para chinês/japonês? Justifique com referências.

**Resposta:**  
Não. Em idiomas como chinês e japonês não há separação explícita entre palavras, então a tokenização word-level depende de segmentadores externos.  
Isso traz problemas como:

-   **Alto número de OOV (Out-Of-Vocabulary):** muitas combinações de caracteres não estarão no vocabulário.
-   **Ambiguidade e inconsistência:** diferentes segmentadores podem dividir frases de formas diferentes.
-   **Dificuldade em generalizar:** o modelo não lida bem com palavras raras ou novas.

Por isso, o ideal é usar **subwords**, como:

-   **BPE (Byte Pair Encoding)** ou **WordPiece**, que dividem palavras em unidades menores, controlando o tamanho do vocabulário e permitindo melhor generalização.

**Referências:**

-   **D2L 9.5:** discute a motivação para métodos além do word-level e os desafios com palavras raras.  
    [Capítulo 9.5 — Machine Translation and Dataset](https://pt.d2l.ai/chapter_recurrent-modern/machine-translation-and-dataset.html)
-   **Sennrich et al., 2016:** _Neural Machine Translation of Rare Words with Subword Units_  
    [https://arxiv.org/abs/1508.07909](https://arxiv.org/abs/1508.07909)
-   **Kudo, 2018:** _Subword Regularization / SentencePiece_  
    [https://arxiv.org/abs/1804.10959](https://arxiv.org/abs/1804.10959)

---

## Conclusões

-   O modelo Seq2Seq (GRU) foi capaz de aprender traduções simples no par EN→FR.
-   O vocabulário cresce rapidamente no início e depois estabiliza, com francês sempre maior que inglês.
-   Com `min_freq=1` e mais dados, reduzimos `<unk>` e melhoramos a qualidade das traduções.
-   Limitações: modelo não possui **atenção**, o que dificulta traduções longas e alinhamento correto.

---

## Notas finais

-   O notebook inclui todas as etapas solicitadas: download, pré-processamento, tokenização, criação dos vocabulários, DataLoader, definição do modelo, treinamento e análises.
-   A tabela acima foi gerada diretamente a partir da execução do notebook no **Google Colab**.
