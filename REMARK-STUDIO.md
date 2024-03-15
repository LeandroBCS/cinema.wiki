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
| RF05| O sistema deve ter um chat para os usuários conversem uns com os outros | [x] Essencial [ ] Desejável [ ] Opcional |
| RF06| O sistema deve permitir que o usuário avalie os filmes com um sistema de até 5 estrelas | [x] Essencial [ ] Desejável [ ] Opcional |
| RF07| O sistema deve permitir que o usuário crie listas de filmes | [x] Essencial [ ] Desejável [ ] Opcional |
| RF08| O sistema deve ter uma barra de pesquisa para o usuário encontrar o filme desejado | [x] Essencial [ ] Desejável [ ] Opcional |
| RF09| O sistema deve listar os serviços de streaming onde os filmes podem ser encontrados | [x] Essencial [ ] Desejável [ ] Opcional |
| RF010| O sistema deve permitir que os usuários curtam e comentem nas reviews dos outros usuários | [x] Essencial [ ] Desejável [ ] Opcional |

## 1.2 Requisitos não funcionais

Na sequência, são apresentados os requisitos não funcionais que representam declarações sobre a qualidade do comportamento do software ou, até mesmo, restrições sobre como ele produz um resultado desejado.

1.2.1 _Requisitos de software_

| **Requisito** | **Descrição** |
| ----------- | ----------- |
| SGBD | MySQL, versão 8.0 ou superior. |
| Linguagem de programação | Linguagem Java. |
| Controle de acesso | O sistema deve ter o controle de acesso por usuário/subsistema. |
| Acessibilidade | O sistema deve fornecer acessibilidade para deficientes visuais, auditivos, etc. |
| Legais | O sistema deverá atender às normas legais, tais como padrões, leis, etc. |
| Éticos | O sistema não apresentará aos usuários quaisquer dados de cunho privativo. |
| Portabilidade | O sistema deverá rodar em qualquer plataforma. |
| Segurança | O sistema deve ser protegido contra acesso não autorizado |
| Confiabilidade | O sistema deve ser confiável e atender aos requisitos do usuário. |
| Escalabilidade | O sistema deve ser capaz de aumentar ou diminuir conforme necessário. |
