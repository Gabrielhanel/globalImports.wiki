# 🧪 Cenário de Testes de Qualidade 

Este documento descreve os testes manuais e automatizados realizados no aplicativo de compras de carros de luxo, com foco em garantir a qualidade das principais funcionalidades.

---

## 🎯 1. Objetivo dos Testes

Validar se os usuários conseguem:

- Criar uma conta
- Fazer login
- Visualizar carros disponíveis
- Visualizar detalhes de um carro
- Comprar um carro
- Acessar rotas somente quando autenticados (ex: impedir compra sem login)

---

## ⚙️ 2. Funcionalidades Testadas

- Autenticação (login e cadastro)
- Listagem de carros
- Visualização de detalhes
- Simulação de compra
- Proteção de rotas (restrição sem login)

---

## 📝 3. Cenários de Teste (Manuais)

### ✅ Cenário 1 – Cadastro com dados válidos
- **Dado que** o usuário acessa a tela de cadastro  
- **Quando** preenche nome, e-mail e senha válidos  
- **Então** o sistema deve cadastrar e redirecionar para o login com a mensagem:  
  `"Conta criada com sucesso"` e as informações do cliente

---

### ✅ Cenário 2 – Login com credenciais válidas
- **Dado que** o usuário tem conta registrada  
- **Quando** informa e-mail e senha corretos  
- **Então** o sistema deve redirecionar para a tela de listagem de carros

---

### ✅ Cenário 3 – Acesso à tela de compra com/sem login
- **Quando** tenta acessar diretamente a tela de visita (detalhes do carro)  
  **=> Deve funcionar normalmente**  
- **Quando** tenta comprar sem login  
  **=> Deve ser redirecionado ou impedido**

---

### ✅ Cenário 4 – Listagem de carros
- **Dado que** o usuário está logado  
- **Quando** acessa a tela inicial  
- **Então** deve visualizar uma lista de carros de luxo com:  
  `nome`, `descrição`, `imagem` e `preço`

---

### ✅ Cenário 5 – Compra de um carro
- **Dado que** o usuário está logado e acessa o detalhe de um carro  
- **Quando** clica em "Comprar Agora"  
- **Então** o sistema deve exibir a mensagem:  
  `"Compra realizada com sucesso"`

---

## 🤖 4. Cenários de Teste Automatizados (Cypress)

### 🔹 Teste 1 – Login com credenciais válidas
- Verifica se o usuário consegue fazer login com e-mail e senha corretos
- Espera-se redirecionamento para a tela de listagem de carros

---

### 🔹 Teste 2 – Compra de carro
- Simula o clique em "Comprar Agora"
- Verifica se a mensagem `"Compra realizada com sucesso"` aparece corretamente

---

### 🔹 Teste 3 – Proteção de rota de compra
- Acessa a rota de compra sem login
- Verifica se o usuário é redirecionado ou bloqueado

---