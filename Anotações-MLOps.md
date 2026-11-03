# Anotações MLOps

Este texto estava na página inicial (Home) deste wiki. Ele foi movido para cá
para que a Home passasse a apresentar o Projeto Integrador III, que é o
assunto deste repositório. O conteúdo abaixo está igual ao original, sem
nenhuma alteração, e trata de arquitetura de software e MLOps, que é assunto
de outra disciplina.

## Texto original

O alinhamento entre arquiteturas de software e práticas de MLOps (Machine Learning Operations) é determinante para o sucesso da implantação e manutenção de modelos de aprendizado de máquina em produção. Este trabalho explora a escolha entre a utilização de microsserviços conteinerizados e funções serverless para a entrega de inferências em tempo real e em lote. Fundamentado nos conceitos da Arquitetura Lambda e na descentralização promovida por microsserviços, o estudo analisa cenários operacionais distintos, contrapondo demandas de alta capacidade de processamento/baixa latência contínua contra cargas de trabalho dinâmicas e orientadas a eventos. São discutidos os trade-offs de cada abordagem, descrevendo aspectos de escalabilidade, custos, tempo de execução e complexidade operacional no ciclo de CI/CD de MLOps.

Para garantir que a implantação e manutenção dos modelos de Machine Learning ocorram de forma eficiente no contexto de MLOps, é necessária uma análise criteriosa da infraestrutura. Desse modo, conforme demonstrado neste trabalho, observa-se que microsserviços e arquitetura Lambda não de contrapõe mas podem ser usadas de forma complementar: Enquanto a Arquitetura Lambda define como os dados são processados (em lote ou em tempo real), os microsserviços dão a estrutura flexível para colocar cada camada para rodar separadamente. A escolha da abordagem ideal depende dos requisitos específicos de determinada aplicação, buscando um equilíbrio entre desempenho, escalabilidade, custo e complexidade.