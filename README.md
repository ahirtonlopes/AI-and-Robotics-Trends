# AI & Robotics Trends

Material aberto da disciplina **Artificial Intelligence & Robotics Trends**, do MBA em Cyber Security da FIAP (turma 11SEGR).

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange?style=flat-square&logo=scikit-learn)
![Colab](https://img.shields.io/badge/Google-Colab-yellow?style=flat-square&logo=googlecolab)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Sobre

A disciplina percorre IA, Machine Learning e Deep Learning com olhar de segurança e termina nos sistemas agênticos e autônomos: quanto mais autonomia damos a uma IA, mais o controle precisa estar fora do modelo. São 4 aulas de 4 horas.

| Aula | Tema |
|---|---|
| 1 | IA, Machine Learning e segurança (Demos 1 e 2, já disponível) |
| 2 | Aprendizado supervisionado e não supervisionado, métricas que importam, regressão logística, árvores e K-Means (Demos 3 a 5, já disponível) |
| 3 | Deep Learning e o modelo como superfície de ataque: CNNs, atenção e Transformers, IA generativa de imagem e exemplos adversariais (Demos 6 a 9, já disponível) |
| 4 | Segurança de sistemas agênticos e autônomos, SOC agêntico e Robotics Trends (Demos 10 a 13, já disponível) |

## Estrutura

```
Datasets/    bases usadas pelas demos
Notebooks/   demos práticas, prontas para rodar no Google Colab
Slides/      decks das aulas
```

> Os decks publicados aqui omitem as figuras de terceiros (gráficos e fotos de artigos, empresas e fornecedores, tiras, memes e recortes de notícias), que foram substituídas por versões em texto ou retiradas. Por isso a numeração e o número de slides diferem da versão apresentada em aula. A fonte de cada conteúdo continua citada no rodapé do slide.

| Aula | Deck |
|---|---|
| 1 | [IA, ML e segurança](Slides/Aula1_IA_ML_e_Seguranca.pptx) |
| 2 | [Aprendizado supervisionado e métricas](Slides/Aula2_Aprendizado_Supervisionado_e_Metricas.pptx) |
| 3 | [Deep Learning e o modelo como superfície de ataque](Slides/Aula3_Deep_Learning_e_Ataques.pptx) |
| 4 | [Agentes de segurança, SOC agêntico e robótica](Slides/Aula4_Agentes_e_Robotica.pptx) |

## Demos

| Demo | Tema | Conceitos | Colab |
|---|---|---|---|
| [Demo 1](Notebooks/Demo1_URL_Phishing_Classifier.ipynb) | Detectando URLs maliciosas (Kaggle URL Dataset) | Classificação supervisionada, TF-IDF, regressão logística, acurácia x recall, matriz de confusão, pesos de classe, n-gramas de caracteres | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo1_URL_Phishing_Classifier.ipynb) |
| [Demo 2](Notebooks/Demo2_URL_Phishing_PhiUSIIL.ipynb) | O modelo funciona fora do laboratório? (PhiUSIIL) | Rótulo invertido, teste entre bases (dataset shift), viés de coleta, limiar de decisão, ataque adversarial de evasão | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo2_URL_Phishing_PhiUSIIL.ipynb) |
| [Demo 3](Notebooks/Demo3_Fraud_Detection.ipynb) | Fraude em pagamentos: o que um resultado de 100% esconde | Regressão logística, árvore de decisão, baseline trivial, matriz de confusão, vazamento de dados, limiar de decisão | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo3_Fraud_Detection.ipynb) |
| [Demo 4](Notebooks/Demo4_Attack_Detection.ipynb) | Detecção de ataques de rede (UNSW-NB15) em duas camadas | Árvore de decisão com GridSearch por recall, regras interpretáveis, Random Forest, XGBoost, LightGBM, bootstrap do recall | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo4_Attack_Detection.ipynb) |
| [Demo 5](Notebooks/Demo5_Agrupamento_KDD99.ipynb) | Agrupando tráfego de rede sem rótulo (KDD Cup 99) | K-Means, cotovelo e silhouette, PCA, pureza dos grupos, heurística de grupos pequenos, Isolation Forest | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo5_Agrupamento_KDD99.ipynb) |
| [Demo 6](Notebooks/Demo6_CNN_reCAPTCHA.ipynb) | Avaliação defensiva de CAPTCHA: uma CNN pequena resolve o desafio de imagens do reCAPTCHA v2? | CNN multirrótulo (sigmoide), augmentation, F1 por classe, AUC, simulação de desafios 3x3 e seus limites | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo6_CNN_reCAPTCHA.ipynb) |
| [Demo 7](Notebooks/Demo7_Atencao_Transformers.ipynb) | Atenção e Transformers do zero, com SMS Spam | Q, K e V, multi-head, bloco Transformer treinado de verdade, comparação com Naive Bayes e regressão logística, atenção x influência, NER e Q&A prontos | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo7_Atencao_Transformers.ipynb) |
| [Demo 8](Notebooks/Demo8_Stable_Diffusion.ipynb) | Geração de imagens com Stable Diffusion | Modelos de difusão (diffusers), semente, guidance, número de passos, reprodutibilidade, viés e proveniência | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo8_Stable_Diffusion.ipynb) |
| [Demo 9](Notebooks/Demo9_Ataque_Adversarial_FGSM.ipynb) | Ataque adversarial a uma CNN (FGSM) | Exemplos adversariais, FGSM, queda de acurácia por epsilon, treino adversarial, limites éticos | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo9_Ataque_Adversarial_FGSM.ipynb) |
| [Demo 10](Notebooks/Demo10_Agente_Triagem_SOC.ipynb) | Agente de triagem de alertas de SOC (dados sintéticos) | Laço do agente (LLM + ferramentas), limite de passos, humano na aprovação, baseline sem IA, precision e recall, estabilidade entre execuções | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo10_Agente_Triagem_SOC.ipynb) |
| [Demo 11](Notebooks/Demo11_Agente_Corrige_Vulnerabilidade.ipynb) | Agente que acha e corrige vulnerabilidades, com validador | Teste funcional x teste de exploit, validador fora do alcance do agente, revisão do diff, segundo exploit, limites do validador | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo11_Agente_Corrige_Vulnerabilidade.ipynb) |
| [Demo 12](Notebooks/Demo12_LLM_Regras_Deteccao.ipynb) | O LLM escreve regras de detecção e os dados medem | Detecção como código, motor de regras seguro (JSON), feedback de falsos positivos e negativos, teste em dados novos, prevalência e precision | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo12_LLM_Regras_Deteccao.ipynb) |
| [Demo 13](Notebooks/Demo13_Replay_Logs_Reais.ipynb) | Replay de logs reais (Sysmon): a regra do LLM contra telemetria de verdade (opcional) | Dados reais de laboratório, gabarito construído e declarado, divisão no tempo, armadilha de substring, abreviações do PowerShell, revisão humana | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo13_Replay_Logs_Reais.ipynb) |

As Demos 1 e 2 são sequenciais: a Demo 2 começa recriando o modelo da Demo 1. A numeração das demos é contínua ao longo das aulas. As Demos 10 a 12 usam dados 100% sintéticos; a Demo 13 usa logs reais de laboratório e é opcional. As Demos 3 e 4 são independentes das anteriores.

## Como rodar

As Demos 10 a 13 chamam o modelo Gemini e precisam de uma chave gratuita do Google AI Studio (https://aistudio.google.com/apikey), guardada em **Secrets** do Colab com o nome `GEMINI_API_KEY`. A camada gratuita limita as chamadas por minuto, então a Demo 10 leva alguns minutos. Nunca cole a chave no notebook nem a publique.

Cada notebook abre direto no Google Colab (botão acima). Os notebooks baixam as bases sozinhos: a Kaggle URL Dataset, a base de pagamentos e o UNSW-NB15 vêm da pasta `Datasets/` deste repositório, a KDD Cup 99 (Demo 5) é baixada pelo scikit-learn (`fetch_kddcup99`), e a PhiUSIIL vem do UCI. Não é preciso subir arquivo na mão.

As Demos 6 a 9 são mais pesadas: a Demo 6 baixa cerca de 620 MB de imagens, a Demo 7 treina modelos pequenos (alguns minutos em CPU), a Demo 8 precisa de GPU (no Colab, T4) e a Demo 9 treina uma CNN no CIFAR-10 e demora em CPU (use GPU).

Para rodar localmente:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
# Demo 4 também usa:
pip install xgboost lightgbm dtreeviz graphviz
# Demo 5 usa apenas scikit-learn (baixa a base sozinho)
# Demos 6 e 9: pip install tensorflow datasets
# Demo 7: pip install tensorflow torch transformers scipy
# Demo 8: pip install diffusers transformers accelerate torch pillow
# Demos 10 a 13: pip install google-genai pandas
jupyter notebook
```

## Datasets

| Arquivo | Usado em | Origem |
|---|---|---|
| `url_data.csv` | Demo 1 e 2 | Kaggle, `antonyj453/urldataset` |
| `payment_fraud.csv` | Demo 3 | Kaggle, `pwnpen/payment` (licença não informada na origem) |
| `UNSW_NB15_training-set.csv`, `UNSW_NB15_testing-set.csv` | Demo 4 | UNSW-NB15, Moustafa, N. e Slay, J. (2015), UNSW Canberra. Uso acadêmico com citação do artigo *UNSW-NB15: a comprehensive data set for network intrusion detection systems*, MilCIS 2015 |
| (baixada pelo scikit-learn) | Demo 5 | KDD Cup 99, subconjunto SA (10%), `fetch_kddcup99`. Base de 1999 com problemas conhecidos (registros repetidos, Tavallaee et al., 2009); serve para aprender a técnica |
| (baixada pelo notebook, cerca de 620 MB) | Demo 6 | recaptchav2-29k, Hugging Face (`nobodyPerfecZ/recaptchav2-29k`): imagens 100x100 do desafio de demonstração do reCAPTCHA v2 do Google, rotuladas à mão. As imagens não são redistribuídas aqui; uso educacional. A tabela de contagens do cartão da base não bate com os dados, e o notebook avisa |
| (baixada pelo notebook) | Demo 7 | SMS Spam Collection, UCI. Almeida, Gómez Hidalgo e Yamakami (2011), ACM DocEng. Direitos dos autores; cite o artigo |
| (baixada pelo notebook) | Demo 8 | modelo `stable-diffusion-v1-5/stable-diffusion-v1-5`, Hugging Face. Consulte a licença do modelo antes de reutilizar as imagens geradas |
| (baixada pelo Keras) | Demo 9 | CIFAR-10, Krizhevsky (2009) |
| (baixada pelo notebook, 39 MB, commit fixo) | Demo 13 | Logs do Sysmon do repositório [splunk/attack_data](https://github.com/splunk/attack_data) (Apache-2.0), técnica T1059.001, coletados em laboratório com o Atomic Red Team. Sem rótulo por evento: o gabarito é construído no notebook |
| (baixada pelo notebook) | Demo 2 | PhiUSIIL Phishing URL Dataset, UCI (id 967), CC BY 4.0. Prasad, A. e Chandra, S. (2024), *Computers & Security* |

As bases pertencem aos respectivos autores. Consulte a licença e as condições de uso de cada uma antes de reutilizá-las fora do contexto da disciplina.

## Licença

Código e notebooks sob licença MIT (veja `LICENSE.md`).

---

Prof. Dr. Ahirton Lopes
