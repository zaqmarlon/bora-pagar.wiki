### **Contexto**

Permitir o cadastro de novos usuários na plataforma.

### **Atores**

Usuário deslogado.

### **Prioridade:** Alta.

### **Pré-condições**

O usuário está deslogado na plataforma e não possui um cadastro.

### **Pós-condições**

Usuário apto para acessar a aplicação.

### **Fluxo principal:**

1. Usuário acessa a tela de cadastro de perfil;
1. Sistema informa que apenas email institucional será aceito;
1. Sistema disponibiliza botão Sign-In do Google;
1. Usuário realiza login com email institucional;
1. Sistema solicita:
   1. Nickname;
   1. Curso;
   1. Tipo de perfil (privado ou público);
   1. Aceitação dos termos de responsabilidade/compromisso e política de privacidade;
1. Usuário preenche todos os campos para o cadastro
1. Usuário envia a requisição de cadastro para o sistema
1. Sistema recebe as informações de cadastro
1. Sistema valida os dados recebidos do usuário
1. Sistema retorna confirmação do cadastro
1. Usuário cadastrado com sucesso

### **Fluxo alternativo:**

- (1) Sistema não consegue obter informações necessárias para os campos de cadastro
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 1
- (4) O usuário não escolhe um email institucional
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 2
- (5) O usuário não preenche todos os campos ou os preenche incorretamente
    - Sistema mostra quais campos estão faltando ou incorretos
    - O fluxo retorna ao passo 5
- (10) O sistema não consegue cadastrar o usuário
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 2

### **Restrições:**

1. Todos os campos de aceitação de termos no cadastro devem ser preenchidos somente pelo usuário (LGPD)
1. Todos os campos no formulário de cadastro precisam ser validados pelo sistema
1. O usuário deve aceitar o termo de responsabilidade/compromisso e a política de privacidade para poder se cadastrar