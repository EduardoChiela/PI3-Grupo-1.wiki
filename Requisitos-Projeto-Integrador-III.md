<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Requisitos do Sistema</h1><h2>1. Requisitos Funcionais</h2><h3>RF01 — Cadastro e Login</h3><p>O sistema deverá permitir o cadastro e autenticação dos usuários. Os usuários previstos são médicos e especialistas da área da saúde.</p><h3>RF02 — Triagem</h3><p>O sistema deverá realizar uma triagem inicial para verificar possíveis situações de emergência relacionadas ao paciente e aos exames enviados.</p><h3>RF03 — Envio de Exames</h3><p>O sistema deverá permitir o envio de exames de tomografia computadorizada (TC) para posterior processamento e análise pelo modelo de inteligência artificial.</p><h3>RF04 — Relatórios</h3><p>O sistema deverá disponibilizar relatórios contendo informações relevantes do paciente, seus documentos e exames analisados.</p><h3>RF05 — Análise dos Exames</h3><p>O modelo de inteligência artificial deverá analisar os exames do paciente com o objetivo de identificar possíveis alterações, cistos, nódulos ou tumores nas imagens de tomografia computadorizada.</p><p>O resultado deverá apresentar também uma porcentagem de confiabilidade associada à predição realizada pelo modelo.</p><h3>RF06 — Chat com Inteligência Artificial</h3><p>O sistema deverá disponibilizar um mecanismo de interação com inteligência artificial que permita ao médico consultar informações sobre possíveis cistos, nódulos ou tumores identificados pelo modelo.</p><h3>RF07 — Resultado da Análise</h3><p>O sistema deverá apresentar ao médico as possíveis alterações identificadas pelo modelo, juntamente com uma justificativa dos principais fatores considerados na análise.</p><h3>RF08 — Classificação dos Resultados</h3><p>O sistema deverá classificar os resultados da análise de acordo com as categorias definidas pelo projeto, incluindo a possibilidade de classificação entre resultados benignos ou malignos e, quando aplicável, indicar o estágio da doença.</p><h3>RF09 — Armazenamento das Análises</h3><p>O sistema deverá armazenar os resultados das análises realizadas pelo modelo de inteligência artificial, permitindo que o médico consulte essas informações posteriormente.</p><h3>RF10 — Histórico de Exames</h3><p>O sistema deverá disponibilizar um histórico dos exames realizados pelos pacientes, permitindo ao médico:</p><ul><li><p>Consultar exames anteriores;</p></li><li><p>Filtrar exames por período ou data;</p></li><li><p>Pesquisar pacientes pelo nome;</p></li><li><p>Acessar os resultados das análises anteriores.</p></li></ul><h3>RF11 — Consulta Detalhada do Exame</h3><p>O sistema deverá permitir a visualização detalhada de um exame, incluindo:</p><ul><li><p>Data do exame;</p></li><li><p>Imagens do exame;</p></li><li><p>Resultado da análise;</p></li><li><p>Porcentagem de confiabilidade;</p></li><li><p>Anotações realizadas pelo médico;</p></li><li><p>Informações relacionadas à análise do modelo.</p></li></ul><hr><h1>2. Requisitos Não Funcionais</h1><h3>RNF01 — Usabilidade</h3><p>O sistema deverá possuir uma interface intuitiva, permitindo que profissionais com formação na área da saúde possam navegar e utilizar suas funcionalidades sem dificuldades significativas.</p><h3>RNF02 — Portabilidade</h3><p>O sistema deverá ser compatível com os principais navegadores utilizados atualmente, incluindo:</p><ul><li><p>Google Chrome;</p></li><li><p>Mozilla Firefox;</p></li><li><p>Microsoft Edge;</p></li><li><p>Opera;</p></li><li><p>Brave.</p></li></ul><h3>RNF03 — Segurança</h3><p>Os dados dos pacientes deverão ser tratados como dados sensíveis, seguindo as normas aplicáveis de proteção de dados.</p><p>O acesso às informações deverá ser restrito aos usuários devidamente autenticados e autorizados pelo sistema.</p><h3>RNF04 — Disponibilidade</h3><p>O sistema deverá permanecer disponível 24 horas por dia, permitindo o acesso contínuo às suas funcionalidades, considerando eventuais períodos programados de manutenção.</p><h3>RNF05 — Desempenho</h3><p>O sistema deverá apresentar tempo médio de resposta de até 30 minutos para o processamento completo de uma análise, considerando as características e o tamanho do exame submetido.</p><h3>RNF06 — Confiabilidade</h3><p>O sistema deverá apresentar uma taxa de erro igual ou inferior a 10%, considerando as métricas definidas para avaliação do modelo e do sistema.</p><h3>RNF07 — Escalabilidade</h3><p>O sistema deverá possuir arquitetura capaz de ser expandida e aplicada em diferentes hospitais e ambientes de saúde, permitindo a inclusão de novos usuários, unidades e volumes de exames.</p><h3>RNF08 — Manutenibilidade</h3><p>O sistema deverá possuir documentação adequada, arquitetura organizada e código-fonte limpo e estruturado, possibilitando que futuras manutenções, correções e evoluções sejam realizadas de maneira ágil e segura.</p><hr><h1>3. Requisitos de Domínio</h1><h3>RD01 — Normas Legais e Regulatórias</h3><p>O sistema deverá permitir a validação do número de registro profissional (CRM) e da especialidade do médico, conforme as regras e regulamentações aplicáveis.</p><h3>RD02 — Gestão do Prontuário e Histórico</h3><p>O sistema deverá manter o histórico clínico e os exames do paciente organizados cronologicamente, permitindo o acompanhamento da evolução e dos resultados dos exames.</p><h3>RD03 — Validade Clínica</h3><p>Os modelos desenvolvidos no projeto não deverão ser utilizados para tomada de decisões clínicas reais.</p><p>A utilização clínica de um sistema dessa natureza dependerá de processos de validação, regulamentação e aprovação dos órgãos competentes, incluindo a Agência Nacional de Vigilância Sanitária (Anvisa), quando aplicável, além de validação prospectiva adequada.</p><h3>RD04 — Formato dos Dados Médicos</h3><p>As imagens de tomografia computadorizada de pulmão deverão ser recebidas e processadas preferencialmente no padrão DICOM (Digital Imaging and Communications in Medicine), formato utilizado para armazenamento e comunicação de imagens médicas.</p><h3>RD05 — Normas Regulatórias de Saúde Pública</h3><p>Quando aplicável e conforme as regulamentações vigentes, o sistema deverá possibilitar a emissão ou integração com mecanismos de notificação às autoridades de saúde para casos classificados como doenças de notificação compulsória.</p><h3>RD06 — Código de Ética Médica e Sigilo</h3><p>Os dados de identificação dos pacientes deverão ser protegidos. Quando registros clínicos forem exportados para pesquisas acadêmicas ou científicas, as informações que possam identificar diretamente o paciente deverão ser ocultadas ou anonimizadas, conforme a legislação aplicável.</p><h3>RD07 — Desempenho Clínico e Calibração</h3><p>O algoritmo deverá ser avaliado e calibrado utilizando métricas de desempenho clínico adequadas ao objetivo do projeto.</p><p>Como referência de desempenho, poderá ser estabelecida uma sensibilidade superior a 90% para a detecção de nódulos acima de 4 mm, acompanhada de uma taxa aceitável de falsos positivos por exame.</p><p>Os valores definitivos deverão ser definidos com base em validação técnica e clínica, características do conjunto de dados e finalidade pretendida do sistema.</p><hr></body></html><!--EndFragment-->
</body>
</html>

# 4. Resumo dos Requisitos

Categoria | Código | Requisito
-- | -- | --
Funcional | RF01 | Cadastro e Login
Funcional | RF02 | Triagem
Funcional | RF03 | Envio de Exames
Funcional | RF04 | Relatórios
Funcional | RF05 | Análise dos Exames
Funcional | RF06 | Chat com IA
Funcional | RF07 | Resultado da Análise
Funcional | RF08 | Classificação dos Resultados
Funcional | RF09 | Armazenamento das Análises
Funcional | RF10 | Histórico de Exames
Funcional | RF11 | Consulta Detalhada do Exame
Não Funcional | RNF01 | Usabilidade
Não Funcional | RNF02 | Portabilidade
Não Funcional | RNF03 | Segurança
Não Funcional | RNF04 | Disponibilidade
Não Funcional | RNF05 | Desempenho
Não Funcional | RNF06 | Confiabilidade
Não Funcional | RNF07 | Escalabilidade
Não Funcional | RNF08 | Manutenibilidade
Domínio | RD01 | Normas Legais e Regulatórias
Domínio | RD02 | Gestão do Prontuário e Histórico
Domínio | RD03 | Validade Clínica
Domínio | RD04 | Formato dos Dados Médicos
Domínio | RD05 | Normas Regulatórias de Saúde Pública
Domínio | RD06 | Código de Ética Médica e Sigilo
Domínio | RD07 | Desempenho Clínico e Calibração


# 5. Rastreabilidade: o que foi atendido no PI3

Esta lista de requisitos foi escrita no começo do projeto, pensando no produto completo (um sistema web que um médico usaria no dia a dia). O que o grupo construiu neste semestre foi o núcleo técnico desse sistema: o modelo que olha um nódulo de pulmão em tomografia e diz se ele parece benigno ou maligno. A tabela abaixo mostra, requisito por requisito, o que saiu do papel e o que não saiu.

As situações usadas são:

* **Atendido**: foi feito e tem evidência no repositório.
* **Atendido em parte**: foi feito só um pedaço, e a tabela explica qual.
* **Não atendido**: estava planejado para este semestre e não foi feito.
* **Fora do escopo do PI3**: depende da aplicação web, que não foi construída neste semestre.

## 5.1 Requisitos Funcionais

| Código | Situação | Observação |
| --- | --- | --- |
| RF01 Cadastro e Login | Fora do escopo do PI3 | Não existe aplicação com usuários. |
| RF02 Triagem | Fora do escopo do PI3 | Depende do cadastro de paciente e do fluxo de atendimento. |
| RF03 Envio de Exames | Atendido em parte | Os exames entram no modelo, mas por script, a partir da base LIDC-IDRI. Não existe tela para o médico enviar um exame. |
| RF04 Relatórios | Fora do escopo do PI3 | Não há prontuário nem dados de paciente no sistema. |
| RF05 Análise dos Exames | Atendido em parte | O modelo devolve a probabilidade de malignidade de cada nódulo, que é a porcentagem de confiabilidade pedida aqui. O que ele não faz é achar o nódulo na imagem: ele recebe o recorte do nódulo já localizado. A parte de detecção não foi construída. |
| RF06 Chat com IA | Fora do escopo do PI3 | Não foi iniciado. |
| RF07 Resultado da Análise | Não atendido | A justificativa dos fatores considerados era o Grad-CAM (mapas que mostram em que pedaço da imagem o modelo olhou). Estava previsto e não foi feito. Hoje o modelo entrega um número, sem mostrar por quê. |
| RF08 Classificação dos Resultados | Atendido em parte | A classificação benigno ou maligno foi feita e medida. A indicação do estágio da doença não foi feita, e não é possível com o que temos: o estágio depende de informação que não está no recorte de um nódulo (tamanho do tumor no corpo todo, linfonodos, metástase), e o nosso modelo só responde benigno ou maligno. |
| RF09 Armazenamento das Análises | Atendido em parte | Todo resultado de análise fica gravado e versionado no repositório (arquivos CSV, JSON, logs e figuras em mineracao/resultados/). Não existe banco de dados nem consulta por paciente. |
| RF10 Histórico de Exames | Fora do escopo do PI3 | Depende do banco e da interface. |
| RF11 Consulta Detalhada do Exame | Fora do escopo do PI3 | Depende da interface. |

## 5.2 Requisitos Não Funcionais

| Código | Situação | Observação |
| --- | --- | --- |
| RNF01 Usabilidade | Fora do escopo do PI3 | Não há interface para avaliar. |
| RNF02 Portabilidade | Fora do escopo do PI3 | Não há interface para testar nos navegadores. |
| RNF03 Segurança | Atendido em parte | Não houve risco a correr: a base LIDC-IDRI é pública e já vem anonimizada, e o repositório só guarda identificadores do tipo LIDC-IDRI-0003. O controle de acesso por usuário autenticado não existe porque não existem usuários. |
| RNF04 Disponibilidade | Fora do escopo do PI3 | Não há serviço no ar. |
| RNF05 Desempenho | Não atendido | Não medimos o tempo de ponta a ponta partindo do arquivo DICOM, então não podemos afirmar que fica dentro dos 30 minutos. A classificação em si, com o recorte já pronto, leva segundos. |
| RNF06 Confiabilidade | Atendido em parte | Ver a nota 5.5, logo abaixo da tabela de domínio. |
| RNF07 Escalabilidade | Fora do escopo do PI3 | Não há arquitetura de serviço. |
| RNF08 Manutenibilidade | Atendido | Código no repositório dividido por módulo, documentação em docs/, revisão obrigatória por pull request (arquivo CODEOWNERS), sementes fixas e hash SHA-256 do arquivo de dados registrado para quem quiser repetir os testes. |

## 5.3 Requisitos de Domínio

| Código | Situação | Observação |
| --- | --- | --- |
| RD01 Normas Legais e Regulatórias | Fora do escopo do PI3 | Validação de CRM depende do cadastro. |
| RD02 Gestão do Prontuário e Histórico | Fora do escopo do PI3 | Depende do banco. |
| RD03 Validade Clínica | Atendido | Está escrito em todos os documentos do projeto que os modelos são de pesquisa e não servem para decisão clínica. Nada foi usado com paciente real. |
| RD04 Formato dos Dados Médicos | Atendido | As imagens vêm de exames DICOM da base LIDC-IDRI, lidos com a biblioteca pylidc. |
| RD05 Normas Regulatórias de Saúde Pública | Fora do escopo do PI3 | Depende de integração com serviço externo. |
| RD06 Código de Ética Médica e Sigilo | Atendido | A base é pública e anonimizada na origem. O projeto não gera exportação com dado de paciente. |
| RD07 Desempenho Clínico e Calibração | Atendido na parte da sensibilidade | A referência pedida era sensibilidade acima de 90% para nódulos maiores que 4 mm. No conjunto de teste o modelo acertou 94,3% dos nódulos malignos (50 de 53), e o menor nódulo do teste tem 4,83 mm (o menor de toda a base usada tem 4,52 mm), ou seja, todos entram na faixa do requisito. Há uma ressalva importante sobre nódulos pequenos, na nota 5.4 abaixo. A parte dos falsos positivos não pode ser julgada porque o requisito não diz qual é a taxa aceitável. |

## 5.4 Nota sobre o RD07 (o que os 94,3% não mostram)

O número sozinho dá a impressão de que o modelo acerta 94,3% dos nódulos malignos em qualquer tamanho, inclusive nos pequenos. Não é isso que os dados permitem dizer.

Contando os 111 nódulos do conjunto de teste por faixa de tamanho:

| Faixa | Nódulos | Malignos |
|---|---|---|
| Abaixo de 6 mm | 5 | **nenhum** |
| De 6 a 20 mm | 81 | 28 |
| Acima de 20 mm | 25 | 25 |

Todos os 53 nódulos malignos do teste têm 6 mm ou mais. Abaixo de 6 mm existem só 5 nódulos, e os cinco são benignos. Ou seja, **não dá para calcular sensibilidade em nódulos pequenos**, porque não há nenhum caso maligno nessa faixa para acertar ou errar.

A causa não é o modelo, é o critério de seleção do próprio grupo: exigir que o nódulo tenha sido marcado por pelo menos três radiologistas e excluir os de malignidade mediana 3 remove justamente os casos pequenos e os duvidosos. Nódulo pequeno costuma ser o caso em que os radiologistas mais discordam.

Então o RD07 continua atendido no que ele pede literalmente, que é sensibilidade acima de 90% em nódulos maiores que 4 mm. Mas se alguém ler esse número esperando saber como o modelo se comporta em nódulo pequeno, a resposta é que este trabalho não responde isso. Nódulo pequeno é o caso mais difícil e o mais importante para diagnóstico precoce, então essa é uma limitação real e está registrada aqui de propósito.

## 5.5 Nota sobre o RNF06 (taxa de erro de no máximo 10%)

Este requisito foi o único que mostrou um problema de escrita quando a gente tentou verificar. Ele diz "taxa de erro igual ou inferior a 10%", mas não diz erro de quê. Dependendo da leitura, o mesmo modelo passa ou não passa:

* Se for o erro geral, o modelo errou 11 dos 111 nódulos do conjunto de teste, ou seja 9,9%. **Passa**, mas por pouco.
* Se for o erro por classe, que é a leitura que importa em saúde, dá 5,7% de erro nos nódulos malignos (**passa**) e 13,8% nos benignos (**não passa**).

O grupo entende que a segunda leitura é a correta, porque uma média geral esconde justamente o tipo de erro que se quer controlar. Então declaramos o RNF06 como atendido em parte: o modelo cumpre a meta na classe maligna e não cumpre na classe benigna. Na prática isso quer dizer que o modelo marca como suspeito um número de nódulos benignos maior do que o requisito permitia, o que levaria a exames de acompanhamento desnecessários.

# 6. O que aprendemos sobre a nossa própria lista de requisitos

Levantar os requisitos e depois tentar conferir um por um mostrou três coisas que valem registrar:

1. **A lista foi escrita para o produto inteiro, não para o semestre.** Dos 26 requisitos, 14 dependem de uma aplicação web que nunca entrou no planejamento das sprints. Eles não estão errados, só não eram para agora. Se a gente tivesse separado desde o início o que é desta etapa e o que é de etapa futura, o acompanhamento teria sido mais honesto.
2. **Requisito sem número não dá para verificar.** O RNF06 e o RD07 falam de "taxa de erro" e de "taxa aceitável de falsos positivos" sem dizer qual número e sobre qual métrica. Na hora de conferir, a gente teve que escolher a interpretação, e isso é sinal de que o requisito estava mal escrito, não de que o modelo estava bom ou ruim.
3. **Um requisito pode ser impossível e ninguém percebe na hora.** O RF08 pede o estágio da doença. Isso não sai de um recorte de nódulo, por mais que o modelo melhore. Era uma expectativa nossa sobre o que a IA faz, não um requisito viável.

Para a continuação do trabalho, a sugestão do grupo é reescrever a lista em duas partes, uma com o que é do modelo e outra com o que é da aplicação, e colocar número e métrica em todo requisito que fale de desempenho.
