
# 1 Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso


![aula 01 drawio](https://github.com/sansao01/controle-chaves-2024-1-/assets/163914363/bf76cdad-1345-4bfe-90a7-d0ddbfc0f415)
## 2.1 Atores de Casos de Uso
|Ator|Descrição|
|-----|--------|
|Usuário|É o perfil comum de acesso ao sistema:aluno e tercerizados.|
|Servidor|Docentes e Técnico Adiministrativos.
|Vigilante|Perfil responsável por gerenciar posse das chaves.|
## 2.2 Descrições de Casos de Uso
|caso de uso|Descrição|
|-----------|---------|
|solicitar autorização da posse das chaves|Pedir posse da chave ||
|Consultar posse da chave|Com quem estar a chave|
|Cadastra posse da chave|Registrar quem pegou a chave|
|Retira posse da chave |Cadastra a devolução da posse da chave |
|Transferir posse da chave|Passa a posse da chave para outra pessoa|
|Autorizar posse da chave|Solicitar pedido,e pegar posse da chave|
|Manter chave|Criar,Manter,Deletar posse da chave|
# 3.Visão logica
## 3.1 Classes
![Chaves drawio](https://github.com/user-attachments/assets/25bcb418-1e71-432e-bf3b-78786118df09)

# 3.2 Colaboração entre Class
O objetivo deste tópico é apresentado as principais colaborações entre as class para executar suas funções dentro do sistema
# 3.2.1 Cartão CRC

![trabalho2](https://github.com/user-attachments/assets/af2296ac-9126-4a67-a68f-bc81ab3331b0)
## 3.2.2 Lógico das Responsabilidades
**Class**:Posse
**Responsabilidade**: cadastrar()-Cadastra a posse de uma Chave para um Usúario.
- Verificar se o usuário(matricula) existe.
- Criar objeto usuário com a matrícula repassada
- Verificar se a Chave(codigo) existe.
- Criar objeto Chave.
- Verificar se a chave está disponivel.
- Verificar se o Usuário tem autorização.
- Validar o Usuário com senha.
- Add data  de entrega da chave.
- Mudar a chave para indisponivel.

**Responsabilidade**: Devolver()-Retira a posse de uma Chave do um Usúario.
- Verificar se a chave existe.
- Cadastra  a data  da devolução da chave.
- Mudar chave para disponivel.
**Responsabilidade**: Presquisar()-pesquisar posse da chave.
- Se uma chave for imformada,Verificar se a cahve existe.
- Exibir os dados do Usuário que estar com a chave.
- Caso contrario, se um Usuário for informado, Verificar se a cahve existe
- Exibir os dados da chave que está de posse do Usuário.

**Responsabilidade**: emAberto()-Listar todas as posse da chave não devolvida .
- filtra aas posse que não tem data de devolução registradada.
- Exibir os dados do Usuário que estar com a chave.
- Retorna  as posse que estão em aberto.

**Responsabilidade**: notificacao()-Gerar notificação para todos os usuários que não devolveu a chave.
- Exibir uma mensagem para o Usuário, para devolver as chaves.
- Mostra mensagem de devolução.
- Add data  de entrega da chave.

**Responsabilidade**: Trasferir()-Trasferir a posse para outro usuário.
- Mudar a posse para outro usuário.
- Exibir os dados do Usuário que estar com a chave.
- Mudar a chave para indisponivel.


