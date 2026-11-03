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

# 6. Escopo planejado e escopo entregue

A pergunta de pesquisa registrada no começo do projeto prometia três coisas que não foram entregues neste semestre. Preferimos deixar isso escrito aqui do que deixar o leitor descobrir sozinho.

**Três classes (maligno, benigno e normal).** Entregamos duas: benigno e maligno. A classe "normal", ou seja, o exame sem nódulo, exigiria uma etapa anterior de detecção, que é o modelo varrer a tomografia inteira e achar onde estão os nódulos. A base LIDC-IDRI já entrega os nódulos marcados pelos radiologistas, e foi em cima dessas marcações que trabalhamos. A detecção não foi construída.

**Validação em base externa.** Não foi feita. Todos os resultados vêm da LIDC-IDRI. O que fizemos no lugar foi separar os dados por paciente, de forma que nenhum paciente aparece ao mesmo tempo no treino e no teste (isso está conferido por código, em mineracao/dataset.py), e repetir o treino em validação cruzada e com cinco sementes diferentes para saber o quanto o resultado varia. Isso mostra que o resultado não veio de sorte na divisão dos dados, mas não substitui testar em um hospital diferente, com outro aparelho e outro protocolo de exame.

**Mapas de explicabilidade (Grad-CAM).** Não foram feitos. O modelo entrega a probabilidade de malignidade e nada sobre onde ele olhou.

## 6.1 Por que ficou de fora

Os três itens caíram pelo mesmo motivo: o tempo do semestre foi para garantir que o resultado do modelo principal fosse confiável. Ao longo das sprints apareceram problemas que valia mais a pena resolver do que adicionar funcionalidade nova, como conferir se não havia vazamento de dados entre treino e teste, descobrir que o mesmo treino rodado duas vezes dava resultados um pouco diferentes, e comparar nosso modelo com uma referência simples (um modelo que usa só o diâmetro do nódulo).

## 6.2 O que foi entregue além do planejado

Em troca, foram feitas coisas que não estavam na pergunta original:

* Comparação estatística entre os dois modelos (CNN rasa e ResNet18) com intervalo de confiança calculado por paciente e testes pareados, em vez de só comparar dois números.
* Teste de vazamento com rótulos embaralhados, registrado antes de rodar, para provar que o modelo não estava aprendendo um atalho.
* Um piso de comparação: um modelo que usa apenas o diâmetro do nódulo chega a AUC 0,946. Isso mostrou que a rede mais pesada (ResNet18, AUC 0,929) não supera nem esse piso, e que a CNN rasa (AUC 0,961) supera por pouco. É um resultado incômodo e está documentado, não escondido.

## 6.3 A pergunta que de fato foi respondida

Sendo direto: a pergunta registrada no começo não foi respondida inteira. A versão dela que este semestre respondeu é mais estreita:

> Para nódulos de pulmão já localizados em tomografia na base LIDC-IDRI, uma CNN treinada do zero consegue classificar benigno ou maligno com sensibilidade acima de 90% na classe maligna, mantendo a separação por paciente, e esse resultado supera um modelo que usa apenas o diâmetro do nódulo?

A resposta é sim na sensibilidade (94,3%) e sim no piso do diâmetro, mas por uma margem pequena (0,961 contra 0,946) e com a especificidade abaixo da meta de erro que o grupo havia definido. Detecção, base externa e explicabilidade ficam como trabalho futuro.

A conferência requisito por requisito está na página [Requisitos Projeto Integrador III](Requisitos-Projeto-Integrador-III).
