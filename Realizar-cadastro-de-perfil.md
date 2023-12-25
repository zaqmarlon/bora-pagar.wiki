### **Contexto:**

Permitir o cadastro de novos usuários na plataforma.

### **Atores:**

Usuário não autenticado.

### **Prioridade:** Alta.

### **Pré-condições:**

O usuário não está autenticado na plataforma e não possui um cadastro.

### **Pós-condições:**

Usuário apto para acessar a área de participantes do festival.

### **Fluxo principal:**

1. Usuário acessa a tela de cadastro de perfil
1. Sistema mostra os campos para fazer o cadastro:
   1. Nome completo;
   1. E-mail institucional;
   1. Nickname (@);
   1. Senha;
   1. Aceita o termo de responsabilidade e compromisso.
1. Usuário preenche todos os campos para o cadastro
1. Usuário envia a requisição de cadastro para o sistema
1. Sistema recebe as informações de cadastro
1. Sistema valida os dados recebidos do usuário
1. Sistema retorna confirmação do cadastro
1. Usuário cadastrado com sucesso

### **Fluxo alternativo:**

- (2) Sistema não consegue obter informações necessárias para os campos de cadastro
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 1
- (3) O usuário não preenche todos os campos ou os preenche incorretamente
    - Sistema mostra quais campos estão faltando ou incorretos
    - O fluxo retorna ao passo 3
- (7) O sistema não consegue cadastrar o usuário
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 4

### **Restrições:**

1. Todos os campos de aceitação de termos no cadastro devem ser preenchidos somente pelo usuário (LGPD)
2. Todos os campos no formulário de cadastro precisam ser validados pelo sistema
3. O usuário deve aceitar o termo de responsabilidade/compromisso e a política de privacidade para poder se cadastrar