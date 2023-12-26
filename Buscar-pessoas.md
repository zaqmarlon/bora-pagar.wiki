### **Contexto**

Permitir que usuários busquem amigos para realizar conexão.


### **Atores**

Usuário logado.

### **Prioridade:** Alta.

### **Pré-condições**

O usuário precisa estar autenticado na plataforma.

### **Pós-condições**

Usuário apto para enviar pedido de conexão para outras pessoas.

### **Fluxo principal**

1. Usuário acessa a tela inicial;
1. Sistema mostra campo para buscar pessoas;
1. Usuário clica no botão de buscar pessoas;
1. Sistema redireciona para tela de buscar pessoas;
1. Sistema disponibiliza campo para buscar pelo Nickname ou Nome Completo;
1. Usuário insere a busca no campo;
1. Sistema retorna todos os usuários que possuem o Nickname ou Nome Completo;
1. Sistema pagina todos os resultados;
1. Usuário consegue visualizar as pessoas resultante.


### **Fluxo alternativo**

- (6) Sistema não consegue obter resultados
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 5
- (6) Sistema não encontra pessoas de acordo com o valor inserido no campo
    - Sistema alerta o usuário sobre o problema
    - O fluxo retorna ao passo 5

### **Restrições**

Não há restrições.