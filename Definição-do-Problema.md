1. CONTEXTO
Qual o problema clínico/técnico?
O câncer de pulmão é a principal causa de morte por câncer, e o desfecho depende fortemente da detecção precoce.
Quem é afetado e como?
Pacientes com falsos positivos levam a ansiedade, procedimentos invasivos e custo; falsos negativos atrasam o tratamento de um câncer real) e radiologistas, que enfrentam variabilidade entre avaliadores e alta carga de exames.



2. O QUE JÁ EXISTE
Que abordagens já foram tentadas?
(cite 2-3 artigos ou abstracts)
LCDctCNN (arXiv:2304.04814) — propõe uma CNN própria para diagnóstico de câncer em CT e a compara com InceptionV3, Xception e ResNet-50; a CNN proposta venceu, com 92% de acurácia, AUC de 98,21% e recall de 91,72%

Multi-objective DL (PMC12000487) — detecta, classifica (benigno/maligno) e localiza o tumor num único modelo, superando YOLOv9/v10, com mAP de 96,26%, precisão de 98,11% e recall de 98,83%, sobretudo em tumores pequenos.


3. O GAP
O que ainda não foi resolvido satisfatoriamente?
Os trabalhos de classificação já atingem alta acurácia interna, mas três lacunas se repetem e nenhuma é resolvida de forma satisfatória: Primeiro, ausência de validação externa, os modelos treinam e testam no próprio dataset; nenhum mostra que a classificação se mantém em imagens de outro hospital ou equipamento.
O tratamento inadequado de falsos negativos e desbalanceamento, os artigos reportam acurácia, que esconde o pior erro em oncologia (classificar um maligno como benigno) quando as classes são desbalanceadas; faltam métricas por classe e análise de matriz de confusão.


4. NOSSA PERGUNTA DE PESQUISA
Formulação SMART
Um modelo de deep learning para classificação de nódulos pulmonares em imagens de CT (maligno/benigno/normal) consegue manter recall da classe maligna ≥ 90% ao ser avaliado em um dataset externo (diferente do de treino), reportando métricas por classe e mapas de explicabilidade (Grad-CAM), dentro do prazo do projeto?
É específica (classificação de nódulo em CT, 3 classes); mensurável (recall da classe maligna ≥ 90%, avaliação externa, Grad-CAM); atingível (usa arquiteturas já validadas por transfer learning, como as do LCDctCNN e do comparativo); relevante (ataca falso negativo, o erro clínico mais grave e generalização); e temporal (dentro do semestre/prazo do projeto).


5. MÉTRICA DE SUCESSO
Como vamos saber se conseguimos?
A métrica principal é o recall (sensibilidade) da classe maligna, priorizado sobre acurácia justamente porque falso negativo é o erro crítico.

