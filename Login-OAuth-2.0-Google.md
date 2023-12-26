### **Contexto**

Permitir que o usuário logue sem precisar informar senha ao sistema Bora Pagar.

### **Atores**

Usuário deslogado.

### **Prioridade:** Alta.

### **Pré-condições**

O usuário está deslogado.

### **Pós-condições**

Usuário logado e apto para usar a aplicação.

### **Fluxo principal**

1. Usuário acessa a aplicação;
1. Sistema informa que apenas email institucional é permitido;
1. Sistema mostra o botão de login com o google;
1. Usuário realiza login com email institucional e já cadastrado;
1. Sistema confirma autenticação;
1. Sistema redireciona para tela inicial da aplicação;
1. Usuário logado com sucesso.

### **Fluxo alternativo**

- (4) Email não é institucional
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 2
- (4) Email ainda não é cadastrado
    - Sistema redireciona para tela de cadastro de perfil
    - Fluxo é transferido
- (5) Sistema não consegue confirmar autenticação
    - Sistema alerta o usuário sobre o problema
    - O fluxo volta para o passo 2

### **Restrições**

Apenas email institucional é usado para realizar o login/cadastro.