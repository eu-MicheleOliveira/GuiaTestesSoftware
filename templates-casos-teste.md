# 📋 Templates de Casos de Teste

## Índice
1. [Template Básico](#template-básico)
2. [Template Detalhado](#template-detalhado)
3. [Template BDD (Gherkin)](#template-bdd-gherkin)
4. [Template de Teste de API](#template-de-teste-de-api)
5. [Template de Teste E2E](#template-de-teste-e2e)
6. [Exemplos Práticos](#exemplos-práticos)

---

## Template Básico

```
ID DO TESTE: TC001
TÍTULO: [Descrição curta do que está sendo testado]
PRIORIDADE: [Alta/Média/Baixa]
TIPO: [Funcional/Não-funcional]

PRÉ-CONDIÇÕES:
- [Lista de condições que devem existir antes do teste]

PASSOS:
1. [Ação 1]
2. [Ação 2]
3. [Ação 3]

RESULTADO ESPERADO:
- [O que deve acontecer]

STATUS: [Passou/Falhou/Bloqueado/Não Executado]
```

---

## Template Detalhado

```
═══════════════════════════════════════════════════════════
                    CASO DE TESTE
═══════════════════════════════════════════════════════════

ID DO TESTE: TC-[MÓDULO]-[NÚMERO]
Exemplo: TC-LOGIN-001

TÍTULO: [Título descritivo do teste]

DESCRIÇÃO:
[Explicação detalhada do objetivo do teste]

MÓDULO/FEATURE: [Nome do módulo ou funcionalidade]

PRIORIDADE: [Alta/Média/Baixa]
SEVERIDADE: [Crítica/Alta/Média/Baixa]
TIPO: [Funcional/Integração/Sistema/Aceitação/Performance/Segurança/Usabilidade]

CRIADO POR: [Nome do criador]
DATA DE CRIAÇÃO: [DD/MM/AAAA]
ÚLTIMA ATUALIZAÇÃO: [DD/MM/AAAA]

═══════════════════════════════════════════════════════════

PRÉ-CONDIÇÕES:
1. [Condição 1]
2. [Condição 2]
3. [Condição 3]

DADOS DE TESTE:
- [Dado 1]: [Valor]
- [Dado 2]: [Valor]

AMBIENTE:
- Sistema Operacional: [Windows/Linux/Mac]
- Navegador: [Chrome/Firefox/Safari/Edge] - Versão
- Dispositivo: [Desktop/Mobile/Tablet]
- URL Base: [URL do ambiente de teste]

═══════════════════════════════════════════════════════════

PASSOS PARA EXECUÇÃO:
┌────────────────────────────────────────────────────────┐
│ Passo │ Ação                      │ Resultado Esperado │
├────────────────────────────────────────────────────────┤
│   1   │ [Ação detalhada]          │ [Resultado]        │
│   2   │ [Ação detalhada]          │ [Resultado]        │
│   3   │ [Ação detalhada]          │ [Resultado]        │
└────────────────────────────────────────────────────────┘

RESULTADO ESPERADO FINAL:
[Descrição do resultado esperado após todos os passos]

═══════════════════════════════════════════════════════════

RESULTADO DA EXECUÇÃO:
Status: [✓ Passou / ✗ Falhou / ⊘ Bloqueado / ○ Não Executado]

Executado por: [Nome]
Data de Execução: [DD/MM/AAAA]
Tempo de Execução: [XX minutos]

OBSERVAÇÕES:
[Notas sobre a execução, comportamentos observados, etc.]

DEFEITOS ENCONTRADOS:
- Bug ID: [ID do bug]
  Descrição: [Breve descrição do defeito]

EVIDÊNCIAS:
- Screenshot 1: [caminho/arquivo]
- Log: [caminho/arquivo]
- Vídeo: [caminho/arquivo]

═══════════════════════════════════════════════════════════
```

---

## Template BDD (Gherkin)

### Formato Padrão

```gherkin
Feature: [Nome da Funcionalidade]
  Como [tipo de usuário]
  Eu quero [realizar alguma ação]
  Para que [obter algum benefício]

  Background:
    Given [contexto comum a todos os cenários]
    And [contexto adicional]

  Scenario: [Título do cenário de teste]
    Given [contexto/pré-condição]
    And [contexto adicional]
    When [ação]
    And [ação adicional]
    Then [resultado esperado]
    And [resultado adicional]

  Scenario Outline: [Título do cenário com múltiplos exemplos]
    Given [contexto com <variável>]
    When [ação com <variável>]
    Then [resultado com <variável>]

    Examples:
      | variável1 | variável2 | resultado |
      | valor1    | valor2    | esperado1 |
      | valor3    | valor4    | esperado2 |
```

### Palavras-chave em Português

```gherkin
Funcionalidade: [Nome da Funcionalidade]
  Como [tipo de usuário]
  Eu quero [realizar alguma ação]
  Para que [obter algum benefício]

  Contexto:
    Dado [contexto]
    E [contexto adicional]

  Cenário: [Título do cenário]
    Dado [pré-condição]
    Quando [ação]
    Então [resultado]

  Esquema do Cenário: [Título]
    Dado <variável>
    Quando <ação>
    Então <resultado>

    Exemplos:
      | variável | resultado |
      | valor1   | esperado1 |
```

---

## Template de Teste de API

```
═══════════════════════════════════════════════════════════
                    TESTE DE API
═══════════════════════════════════════════════════════════

ID DO TESTE: API-[ENDPOINT]-[MÉTODO]-[NÚMERO]
Exemplo: API-USERS-GET-001

TÍTULO: [Título descritivo do teste]

ENDPOINT: [URL do endpoint]
MÉTODO HTTP: [GET/POST/PUT/DELETE/PATCH]

═══════════════════════════════════════════════════════════

PRÉ-CONDIÇÕES:
- Servidor API está disponível
- Autenticação configurada (se necessário)
- [Outras pré-condições]

AUTENTICAÇÃO:
Tipo: [Bearer Token/Basic Auth/API Key/OAuth]
Token/Credenciais: [Informações de autenticação]

HEADERS:
Content-Type: application/json
Authorization: Bearer [token]
[Outros headers]

BODY (para POST/PUT/PATCH):
```json
{
  "campo1": "valor1",
  "campo2": "valor2"
}
```

QUERY PARAMETERS:
- param1: valor1
- param2: valor2

═══════════════════════════════════════════════════════════

RESULTADO ESPERADO:

Status Code: [200/201/204/400/401/404/500]

Response Headers:
- Content-Type: application/json
- [Outros headers esperados]

Response Body:
```json
{
  "campo1": "valor_esperado",
  "campo2": "valor_esperado"
}
```

VALIDAÇÕES:
✓ Status code correto
✓ Response time < [X] ms
✓ Schema da resposta está correto
✓ Valores dos campos estão corretos
✓ Headers contêm informações esperadas

═══════════════════════════════════════════════════════════

RESULTADO DA EXECUÇÃO:
Status: [✓ Passou / ✗ Falhou]
Response Time: [XXX ms]
Data: [DD/MM/AAAA]

RESPOSTA RECEBIDA:
[Cole a resposta real aqui]

OBSERVAÇÕES:
[Notas sobre a execução]

═══════════════════════════════════════════════════════════
```

---

## Template de Teste E2E

```
═══════════════════════════════════════════════════════════
                    TESTE END-TO-END
═══════════════════════════════════════════════════════════

ID DO TESTE: E2E-[FLUXO]-[NÚMERO]
Exemplo: E2E-CHECKOUT-001

TÍTULO: [Título do fluxo testado]

DESCRIÇÃO:
[Descrição completa do fluxo de usuário]

JORNADA DO USUÁRIO:
[Descrição da jornada/história do usuário]

═══════════════════════════════════════════════════════════

PRÉ-CONDIÇÕES:
- Aplicação está acessível
- Banco de dados de teste está configurado
- Dados de teste estão disponíveis
- [Outras pré-condições]

DADOS DE TESTE:
Usuário: [email/username]
Senha: [senha]
[Outros dados necessários]

AMBIENTE:
- URL: [URL do ambiente]
- Navegador: [Nome e versão]
- Resolução: [1920x1080]
- Sistema Operacional: [OS]

═══════════════════════════════════════════════════════════

FLUXO DE TESTE:

┌─ PÁGINA: [Nome da primeira página] ──────────────────────┐
│                                                           │
│ 1. [Ação do usuário]                                     │
│    └─ Resultado: [O que acontece]                        │
│    └─ Validação: [O que validar]                         │
│                                                           │
│ 2. [Ação do usuário]                                     │
│    └─ Resultado: [O que acontece]                        │
│    └─ Validação: [O que validar]                         │
│                                                           │
└───────────────────────────────────────────────────────────┘

┌─ TRANSIÇÃO ───────────────────────────────────────────────┐
│ Navega para: [Nome da próxima página]                    │
└───────────────────────────────────────────────────────────┘

┌─ PÁGINA: [Nome da segunda página] ────────────────────────┐
│                                                           │
│ 3. [Ação do usuário]                                     │
│    └─ Resultado: [O que acontece]                        │
│    └─ Validação: [O que validar]                         │
│                                                           │
└───────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════

CRITÉRIOS DE ACEITAÇÃO:
✓ [Critério 1]
✓ [Critério 2]
✓ [Critério 3]

PONTOS DE VALIDAÇÃO:
- [Elemento 1] está visível
- [Campo 2] contém [valor esperado]
- URL é [URL esperada]
- [Mensagem] é exibida
- [Dado] foi salvo no banco

═══════════════════════════════════════════════════════════

RESULTADO DA EXECUÇÃO:
Status: [✓ Passou / ✗ Falhou]
Tempo Total: [XX minutos]
Executado por: [Nome]
Data: [DD/MM/AAAA]

SCREENSHOTS/EVIDÊNCIAS:
1. [screenshot-passo1.png]
2. [screenshot-passo2.png]
3. [screenshot-resultado-final.png]

OBSERVAÇÕES:
[Notas sobre a execução, comportamentos observados]

DEFEITOS:
- [ID do bug]: [Descrição]

═══════════════════════════════════════════════════════════
```

---

## Exemplos Práticos

### Exemplo 1: Teste de Login (Template Básico)

```
ID DO TESTE: TC-LOGIN-001
TÍTULO: Login com credenciais válidas
PRIORIDADE: Alta
TIPO: Funcional

PRÉ-CONDIÇÕES:
- Aplicação está acessível
- Usuário tem conta cadastrada (usuario@teste.com / senha123)

PASSOS:
1. Acessar a página de login
2. Inserir email: usuario@teste.com
3. Inserir senha: senha123
4. Clicar no botão "Entrar"

RESULTADO ESPERADO:
- Usuário é redirecionado para a página inicial (dashboard)
- Mensagem de boas-vindas é exibida
- Menu de usuário mostra o nome do usuário logado

STATUS: Passou
```

### Exemplo 2: Teste de API (Template de API)

```
ID DO TESTE: API-USERS-POST-001
TÍTULO: Criar novo usuário com dados válidos

ENDPOINT: https://api.exemplo.com/v1/users
MÉTODO HTTP: POST

HEADERS:
Content-Type: application/json
Authorization: Bearer eyJhbGc...

BODY:
{
  "name": "João Silva",
  "email": "joao.silva@exemplo.com",
  "role": "user"
}

RESULTADO ESPERADO:
Status Code: 201 Created

Response Body:
{
  "id": 123,
  "name": "João Silva",
  "email": "joao.silva@exemplo.com",
  "role": "user",
  "created_at": "2025-11-13T10:30:00Z"
}

VALIDAÇÕES:
✓ Status code é 201
✓ Response time < 500ms
✓ Campo 'id' é retornado
✓ Email está correto
✓ Campo 'created_at' está presente
```

### Exemplo 3: BDD - Carrinho de Compras

```gherkin
Funcionalidade: Adicionar produto ao carrinho
  Como um cliente
  Eu quero adicionar produtos ao carrinho
  Para que eu possa comprá-los posteriormente

  Contexto:
    Dado que estou na página inicial
    E estou logado como "cliente@exemplo.com"

  Cenário: Adicionar produto com sucesso
    Dado que estou visualizando o produto "Notebook"
    E o produto está em estoque
    Quando eu clico no botão "Adicionar ao Carrinho"
    Então o produto deve ser adicionado ao carrinho
    E o contador do carrinho deve mostrar "1"
    E uma mensagem de sucesso deve ser exibida

  Cenário: Adicionar múltiplas unidades
    Dado que estou visualizando o produto "Mouse"
    Quando eu seleciono quantidade "3"
    E clico no botão "Adicionar ao Carrinho"
    Então o carrinho deve conter "3" unidades de "Mouse"
    E o valor total deve ser calculado corretamente

  Esquema do Cenário: Validar quantidade máxima
    Dado que estou visualizando o produto "<produto>"
    Quando eu tento adicionar "<quantidade>" unidades
    Então devo ver a mensagem "<mensagem>"

    Exemplos:
      | produto    | quantidade | mensagem                        |
      | Teclado    | 5          | Produto adicionado com sucesso  |
      | Teclado    | 100        | Quantidade máxima excedida      |
      | Mouse      | 0          | Quantidade deve ser maior que 0 |
```

### Exemplo 4: Teste E2E - Processo de Compra

```
ID: E2E-CHECKOUT-001
TÍTULO: Fluxo completo de compra com cartão de crédito

┌─ PÁGINA: Catálogo de Produtos ────────────────────────────┐
│ 1. Procurar por "Notebook"                                │
│    └─ Validar que resultados são exibidos                │
│                                                            │
│ 2. Clicar no primeiro produto                             │
│    └─ Validar redirecionamento para página do produto    │
└────────────────────────────────────────────────────────────┘

┌─ PÁGINA: Detalhes do Produto ─────────────────────────────┐
│ 3. Verificar informações do produto                       │
│    └─ Validar nome, preço e disponibilidade              │
│                                                            │
│ 4. Clicar em "Adicionar ao Carrinho"                     │
│    └─ Validar contador do carrinho incrementa            │
│                                                            │
│ 5. Clicar no ícone do carrinho                           │
│    └─ Validar redirecionamento para carrinho             │
└────────────────────────────────────────────────────────────┘

┌─ PÁGINA: Carrinho ────────────────────────────────────────┐
│ 6. Verificar produto no carrinho                          │
│    └─ Validar nome, quantidade e preço                   │
│                                                            │
│ 7. Clicar em "Finalizar Compra"                          │
│    └─ Validar redirecionamento para checkout             │
└────────────────────────────────────────────────────────────┘

┌─ PÁGINA: Checkout ────────────────────────────────────────┐
│ 8. Preencher dados de entrega                            │
│    └─ CEP, endereço, cidade, estado                      │
│                                                            │
│ 9. Selecionar método de pagamento "Cartão de Crédito"    │
│                                                            │
│ 10. Preencher dados do cartão                            │
│     └─ Número, nome, validade, CVV                       │
│                                                            │
│ 11. Clicar em "Confirmar Pedido"                         │
│     └─ Validar processamento e redirecionamento          │
└────────────────────────────────────────────────────────────┘

┌─ PÁGINA: Confirmação ─────────────────────────────────────┐
│ 12. Verificar mensagem de sucesso                         │
│     └─ "Pedido realizado com sucesso!"                    │
│                                                            │
│ 13. Verificar número do pedido                            │
│     └─ Validar formato e existência                       │
│                                                            │
│ 14. Verificar email de confirmação                        │
│     └─ Validar recebimento de email                       │
└────────────────────────────────────────────────────────────┘

CRITÉRIOS DE ACEITAÇÃO:
✓ Fluxo completo executado sem erros
✓ Pedido criado no sistema
✓ Pagamento processado
✓ Email enviado
✓ Estoque atualizado
```

---

## Dicas para Usar os Templates

### 1. Adapte ao Seu Contexto
Estes templates são pontos de partida. Adapte-os às necessidades da sua equipe e projeto.

### 2. Seja Consistente
Use o mesmo formato em toda a equipe para facilitar a comunicação e revisão.

### 3. Seja Específico
Quanto mais detalhes, melhor. Evite ambiguidades.

### 4. Mantenha Atualizado
Revise e atualize os casos de teste quando o sistema mudar.

### 5. Use Ferramentas
Considere usar ferramentas de gestão de testes como:
- TestRail
- Zephyr
- qTest
- Azure Test Plans
- Jira com Xray

---

**Bons testes! 🎯**

