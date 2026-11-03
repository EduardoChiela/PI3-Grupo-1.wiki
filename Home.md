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

Medido no conjunto de teste, que tem 111 nódulos de pacientes que não aparecem no treino:

| | CNN rasa | ResNet18 |
| --- | --- | --- |
| AUC | 0,961 | 0,929 |
| Sensibilidade (classe maligna) | 94,3% | |
| Especificidade (classe benigna) | 86,2% | |

A diferença entre os dois modelos não é estatisticamente significativa (diferença de 0,032, intervalo de confiança de 95% de -0,073 a 0,010, p = 0,133). Um modelo de referência que usa apenas o diâmetro do nódulo chega a AUC 0,946, o que coloca os dois em perspectiva.

Os números, como foram calculados e as ressalvas estão em docs/resultados_comparacao.md.

## Outras páginas

O texto sobre arquiteturas de software e MLOps que estava nesta página é de outra disciplina e foi movido, sem alteração, para [Anotações MLOps](Anotações-MLOps).
