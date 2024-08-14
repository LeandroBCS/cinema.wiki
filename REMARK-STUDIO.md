# **INTRODUÇÃO**

> O objetivo desta especificação é definir com clareza e precisão as funcionalidades e restrições que terá o sistema a ser desenvolvido, o _**REMARK STUDIO**_, e é direcionado ao público e espectadores que admiram _a sétima arte_, o _cinema_. Este documento será utilizado e verificado por todas as pessoas envolvidas na elaboração deste sistema, por isso está sujeito a modificações durante sua elaboração até a obtenção de sua aprovação. Assim que isso acontecer, o documento servirá de base para a equipe de desenvolvimento construir o sistema.

> O sistema a ser construído tem como principal objetivo gerar entretenimento e conforto ao usuário, de forma simples e direta. Desta forma, o sistema visa permitir o cadastro de reviews e avaliações de obras cinematográficas, os registros de usuários, personalização de perfil, classificação e criação de listas de filmes, bem como a interação dos usuários dentro do sistema.

## 1.1 Requisitos funcionais

Na sequência, são apresentadas as funções do produto (requisitos funcionais), bem como a classificação de suas prioridades em relação aos subsistemas do _**REMARK STUDIO.**_

###  1.1.1. *Lista de funções do sistema de avaliação de filmes*

| **Código** | **Requisito** | **Prioridade** |
| ----------- | ----------- | ----------- |
| RF01| O sistema deve permitir o cadastro de usuários. | [x] Essencial [ ] Desejável [ ] Opcional |
| RF02| O sistema deve permitir criação de perfis, com o nome de usuário e os seus 4 filmes favoritos.| [x] Essencial [ ] Desejável [ ] Opcional |
| RF03| O sistema deve permitir o registro de avaliações e reviews de filmes | [x] Essencial [ ] Desejável [ ] Opcional |
| RF04| O sistema deve permitir que o administrador cadastre filmes | [x] Essencial [ ] Desejável [ ] Opcional |
| RF05| O sistema deve ter um chat para os usuários conversem uns com os outros | [ ] Essencial [x] Desejável [ ] Opcional |
| RF06| O sistema deve permitir que o usuário avalie os filmes com um sistema de até 5 estrelas | [ ] Essencial [x] Desejável [ ] Opcional |
| RF07| O sistema deve permitir que o usuário crie listas de interesses de filmes | [ ] Essencial [x] Desejável [ ] Opcional |
| RF08| O sistema deve ter uma barra de pesquisa para o usuário encontrar o filme desejado com base no nome do filme | [x] Essencial [ ] Desejável [ ] Opcional |
| RF09| O sistema deve listar os serviços de streaming onde os filmes podem ser encontrados | [ ] Essencial [x] Desejável [ ] Opcional |
| RF10| O sistema deve permitir que os usuários curtam e comentem nas reviews dos outros usuários | [ ] Essencial [ ] Desejável [x] Opcional |

## 1.2 Requisitos não funcionais

Na sequência, são apresentados os requisitos não funcionais que representam declarações sobre a qualidade do comportamento do software ou, até mesmo, restrições sobre como ele produz um resultado desejado.

1.2.1 _Requisitos de software_

| **Requisito** | **Descrição** |
| ----------- | ----------- |
| SGBD | MySQL, versão 8.0 ou superior. | 
| Linguagem de programação | Linguagem PHP. |
| Linguagem de marcação | Linguagem CSS. |

| **Requisito** | **Descrição** | **Prioridade**|
| ----------- | ----------- | ----------- |
| RNF01 | O sistema deve ter o controle de acesso por usuário/subsistema. |  [x] Essencial [ ] Desejável [ ] Opcional |
| RNF02 | O sistema deve fornecer acessibilidade para deficientes visuais, auditivos, etc. | [ ] Essencial [x] Desejável [ ] Opcional |
| RNF03 | O sistema deverá atender às normas legais, tais como padrões, leis, etc. |  [x] Essencial [ ] Desejável [ ] Opcional |
| RNF04 | O sistema não apresentará aos usuários quaisquer dados de cunho privativo. |  [x] Essencial [ ] Desejável [ ] Opcional |
| RNF05 | O sistema deverá rodar em qualquer plataforma. |  [ ] Essencial [x] Desejável [ ] Opcional |
| RNF06 | O sistema deve ser protegido contra acesso não autorizado | [x] Essencial [ ] Desejável [ ] Opcional |
| RNF07 | O sistema deve ser confiável e atender aos requisitos do usuário. |  [x] Essencial [ ] Desejável [ ] Opcional |
| RNF08 | O sistema deve ser capaz de aumentar ou diminuir o tamanho das telas conforme necessário. |  [x] Essencial [ ] Desejável [ ] Opcional |

## 1.3 Requisitos de negócio

Na sequência, são apresentadas os requisitos de negócio responsáveis por descrever as declarações que definem ou restringem aspectos de negócio e que deverão ser implementadas pelo sistema proposto.


| **Código** | **Requisito** | **Prioridade** |
| ----------- | ----------- | ----------- |
| RN01| O usuário terá a opção de realizar uma assinatura anual, onde ficará isento de anúncios e limites de avaliações diárias, e suas avalições irão aparecer com destaque na aba principal. | [x] Essencial [ ] Desejável [ ] Opcional |
| RN02|O usuário terá a opção de realizar uma assinatura mensal, onde  apenas ficará isento de anúncios. | [x] Essencial [ ] Desejável [ ] Opcional |
| RN03| O sistema deve ter parcerias com serviços de streaming em que listará onde os filmes poderão ser encontrados.  | [ ] Essencial [x] Desejável [ ] Opcional |
| RN04| O sistema deve ter anúncios na versão gratuita para mantê-lo | [x] Essencial [ ] Desejável [ ] Opcional |
| RN05| O sistema deve ter uma loja online para compras de produtos da marca **REMARK STUDIO**.| [ ] Essencial [x] Desejável [ ] Opcional |
| RN06| Quando chegar ao final do ano o sistema deverá automaticamente, mandar uma retrospectiva das atividades do usuário no sistema. | [x] Essencial [ ] Desejável [ ] Opcional |
| RN07| Os usuários mais ativos ganharam brindes mensalmente. | [ ] Essencial [x] Desejável [ ] Opcional |
| RN08| Ao final do ano, o usuário que mais avaliar em nosso sistema, irá ganhar uma edição de colecionador de seu filme favorito.  | [x] Essencial [ ] Desejável [ ] Opcional |
| RN09| O sistema terá uma transmissão ao vivo anual do **OSCAR**, porém paga. | [x] Essencial [ ] Desejável [ ] Opcional |
| RN10| O evento terá parcerias com eventos de filmes. | [ ] Essencial [x] Desejável [ ] Opcional |
