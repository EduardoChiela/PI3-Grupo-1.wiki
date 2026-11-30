# PI3 Grupo 3: Classificação de nódulos de pulmão

Este repositório é o trabalho do Projeto Integrador III. O objetivo é treinar e avaliar um modelo que olha um nódulo de pulmão em tomografia computadorizada e diz se ele parece benigno ou maligno.

Os dados vêm da base pública LIDC-IDRI, que já traz os nódulos marcados por radiologistas. O trabalho não inclui achar o nódulo na imagem, apenas classificá-lo depois de localizado.

**Aviso:** é um trabalho de pesquisa acadêmica. Nada aqui serve para decisão clínica.

## Por onde começar

| Página | O que tem lá |
| --- | --- |
| [Contexto do Projeto Integrador III](Contexto-do-Projeto-Integrador-III) | O problema, a lacuna, a pergunta de pesquisa e a comparação entre o escopo planejado e o escopo entregue. |
| [Requisitos Projeto Integrador III](Requisitos-Projeto-Integrador-III) | Os 26 requisitos levantados e a conferência de cada um. |
| [Definição do Problema](Definição-do-Problema) | Juntada com a página de Contexto. |

## O que está no repositório

| Pasta | O que tem |
| --- | --- |
| mineracao/ | O código: preparação dos dados, treino da CNN, treino da ResNet18, avaliação e testes. |
| mineracao/resultados/ | Os resultados de cada experimento (logs, CSV, JSON e figuras), versionados de propósito para dar para conferir. |
| docs/ | A documentação das decisões: critérios de seleção dos nódulos, comparação entre os modelos e a discussão dos resultados. |

## Resultado principal até agora

Medido no conjunto de teste, que tem 111 nódulos de 69 pacientes que não aparecem no treino nem na validação. O limiar da CNN rasa é o oficial do grupo (0,4305), escolhido por Youden na validação e congelado antes de o teste ser aberto.

| | CNN rasa | ResNet18 | EfficientNet-B0 | Só o diâmetro |
| --- | --- | --- | --- | --- |
| AUC | 0,961 | 0,929 | 0,855 | 0,946 |
| Intervalo de 95% | 0,927 a 0,986 | 0,875 a 0,973 | 0,783 a 0,917 | — |
| Sensibilidade (classe maligna) | 94,3% | 90,6% | 88,7% | — |
| Especificidade (classe benigna) | 86,2% | 81,0% | 62,1% | — |

**O resultado central do semestre é negativo, e está medido.** Um modelo de referência que usa apenas o diâmetro do nódulo, sem treino nenhum, chega a AUC 0,946. A CNN rasa fica 0,0146 acima dele, e essa diferença não é estatisticamente significativa (intervalo de 95% de -0,0215 a 0,0508, p = 0,427, DeLong agrupado por paciente). Nestes 111 nódulos, a imagem não acrescentou informação além do tamanho do nódulo.

Entre a CNN rasa e a ResNet18 também não há diferença significativa (0,032, intervalo de 95% de -0,073 a 0,010, p = 0,133). A EfficientNet-B0 fica abaixo das duas, e aí a diferença é significativa (p = 0,002 contra a CNN e p = 0,032 contra a ResNet).

### Pontos de operação clínicos

A ordem muda conforme o critério, e o piso do diâmetro não fica para trás.

| Ponto de operação (teste) | CNN rasa | ResNet18 | Só o diâmetro |
| --- | --- | --- | --- |
| Sensibilidade com especificidade ≥ 0,90 | 0,811 | 0,774 | **0,849** (limiar 11,56 mm) |
| Especificidade com sensibilidade ≥ 0,85 | 0,879 | **0,897** | 0,845 (limiar 10,75 mm) |

As curvas se cruzam: nenhum dos três domina os outros em todos os pontos de operação, apesar de a CNN ter a AUC maior. O ponto adotado pelo grupo continua sendo o de Youden da validação (0,4305), que opera com sensibilidade 0,943 e especificidade 0,862.

### Desempenho por faixa de tamanho

| Faixa | Nódulos | Pacientes | Malignos | Benignos |
| --- | --- | --- | --- | --- |
| Abaixo de 6 mm | 5 | 5 | 0 | 5 |
| De 6 a 20 mm | 81 | 54 | 28 | 53 |
| Acima de 20 mm | 25 | 21 | 25 | 0 |

Não existe nenhum nódulo maligno abaixo de 6 mm no teste, e acima de 20 mm todos os 25 são malignos. Nas duas faixas extremas a AUC é indefinida, então a pergunta do documento de instruções sobre o desempenho em nódulos pequenos não pode ser respondida nesta amostra. Isso é limitação declarada, e não omissão.

Na faixa de 6 a 20 mm, que é onde a decisão é de fato difícil, a CNN rasa chega a AUC 0,927 contra 0,889 do diâmetro.

### Estabilidade e teste de vazamento

A validação cruzada em cinco dobras agrupadas por paciente dá AUC média de 0,937 para a CNN rasa e 0,892 para a ResNet18. Com cinco sementes diferentes no split original, a CNN rasa fica em 0,890. Com os rótulos embaralhados, a AUC média cai para 0,533, o que indica que não há vazamento entre treino e teste.

### Análise de erro

Os erros foram abertos caso a caso. No limiar oficial, a CNN rasa erra 11 dos 111 nódulos do teste: 3 falsos negativos e 8 falsos positivos, todos na faixa de 6 a 20 mm. Os 3 falsos negativos têm malignidade mediana 3,5, que é a nota mais baixa ainda classificada como maligna pelo critério do grupo. Entre os nódulos com mediana acima de 3,5, o modelo não perdeu nenhum.

Os números, como foram calculados e as ressalvas estão em docs/resultados_comparacao.md.

## Outras páginas

O texto sobre arquiteturas de software e MLOps que estava nesta página é de outra disciplina e foi movido, sem alteração, para [Anotações MLOps](Anotações-MLOps).
