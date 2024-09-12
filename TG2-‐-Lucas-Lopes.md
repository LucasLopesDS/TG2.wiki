![UML](https://github.com/user-attachments/assets/31adcbe0-ea52-4457-bb2c-e8fc03257e8a)

# O diagrama de classes UML representa um sistema de gestão de projetos e tarefas, com as seguintes principais classes:

### Projeto: 
Armazena informações como nome, data de início, prazo e status. Possui métodos para criar projetos, atribuir tarefas e gerar relatórios.
### Tarefa:
Contém a descrição, prazo, prioridade e status. Os métodos permitem marcar como concluída e atualizar o status.
### Usuário: 
Representa os usuários com atributos como nome, e-mail e senha, além de métodos para login e logout.
## Classes Derivadas:
### Gerente de Projeto:
Pode criar projetos e atribuir tarefas.
### Funcionário: 
Visualiza e atualiza tarefas.
### Administrador: 
Gerencia usuários e permissões.
## Relacionamentos:
Projeto é composto de Tarefas e pode gerar Relatórios.
Gerentes gerenciam tarefas, enquanto Funcionários executam.
O modelo destaca a herança entre Usuário e suas subclasses, organizando as responsabilidades de acordo com cada papel no sistema.