# 1. Contexto

**Qual o problema clínico/técnico?**

O câncer de pulmão é a principal causa de morte por câncer, e o desfecho depende fortemente da detecção precoce.

**Quem é afetado e como?**

- **Pacientes:** falsos positivos levam a ansiedade, procedimentos invasivos e custo; falsos negativos atrasam o tratamento de um câncer real.
- **Radiologistas:** enfrentam variabilidade entre avaliadores e alta carga de exames.

# 2. O que já existe

*Abordagens já tentadas:*

- **LCDctCNN (arXiv:2304.04814)** — propõe uma CNN própria para diagnóstico de câncer em CT e a compara com InceptionV3, Xception e ResNet-50; a CNN proposta venceu, com 92% de acurácia, AUC de 98,21% e recall de 91,72%.
- **Multi-objective DL (PMC12000487)** — detecta, classifica (benigno/maligno) e localiza o tumor num único modelo, superando YOLOv9/v10, com mAP de 96,26%, precisão de 98,11% e recall de 98,83%, sobretudo em tumores pequenos.

# 3. O gap

Os trabalhos de classificação já atingem alta acurácia interna, mas três lacunas se repetem e nenhuma é resolvida de forma satisfatória:

- **Ausência de validação externa:** os modelos treinam e testam no próprio dataset; nenhum mostra que a classificação se mantém em imagens de outro hospital ou equipamento.
- **Tratamento inadequado de falsos negativos e desbalanceamento:** os artigos reportam acurácia, que esconde o pior erro em oncologia (classificar um maligno como benigno) quando as classes são desbalanceadas.
- **Falta de métricas por classe** e análise de matriz de confusão.

# 4. Nossa pergunta de pesquisa

**Formulação SMART**

> Um modelo de deep learning para classificação de nódulos pulmonares em imagens de CT (maligno/benigno/normal) consegue manter recall da classe maligna ≥ 90% ao ser avaliado em um dataset externo (diferente do de treino), reportando métricas por classe e mapas de explicabilidade (Grad-CAM), dentro do prazo do projeto?
> 
- **Específica:** classificação de nódulo em CT, 3 classes.
- **Mensurável:** recall da classe maligna ≥ 90%, avaliação externa, Grad-CAM.
- **Atingível:** usa arquiteturas já validadas por transfer learning (como as do LCDctCNN e do comparativo).
- **Relevante:** ataca o falso negativo, o erro clínico mais grave, e a generalização.
- **Temporal:** dentro do semestre/prazo do projeto.

# 5. Métrica de sucesso

**Como vamos saber se conseguimos?**

A métrica principal é o **recall (sensibilidade) da classe maligna**, priorizado sobre acurácia justamente porque o falso negativo é o erro crítico.