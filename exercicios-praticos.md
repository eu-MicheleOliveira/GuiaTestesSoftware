# 🏋️ Exercícios Práticos de Testes de Software

## Índice
1. [Exercícios Conceituais](#exercícios-conceituais)
2. [Exercícios de Criação de Casos de Teste](#exercícios-de-criação-de-casos-de-teste)
3. [Exercícios de Código](#exercícios-de-código)
4. [Projetos Práticos](#projetos-práticos)
5. [Desafios](#desafios)

---

## 📝 Exercícios Conceituais

### Exercício 1: Identificar Tipos de Teste

Para cada cenário, identifique o tipo de teste mais apropriado:

1. **Cenário**: Verificar se a função `calcularDesconto()` retorna o valor correto
   - Resposta: ______________

2. **Cenário**: Verificar se o sistema aguenta 10.000 usuários simultâneos
   - Resposta: ______________

3. **Cenário**: Verificar se o módulo de pagamento se comunica corretamente com o banco de dados
   - Resposta: ______________

4. **Cenário**: Cliente testa se o relatório final atende aos requisitos
   - Resposta: ______________

5. **Cenário**: Verificar se o sistema funciona no Chrome, Firefox e Safari
   - Resposta: ______________

<details>
<summary>Ver Respostas</summary>

1. Teste de Unidade
2. Teste de Performance/Carga
3. Teste de Integração
4. Teste de Aceitação
5. Teste de Compatibilidade
</details>

---

### Exercício 2: Caixa Branca vs Caixa Preta

Classifique cada técnica como Caixa Branca ou Caixa Preta:

1. Testar todos os caminhos de um if/else: ______________
2. Testar valores limites de entrada: ______________
3. Verificar cobertura de código: ______________
4. Testar particionamento de equivalência: ______________
5. Analisar complexidade ciclomática: ______________

<details>
<summary>Ver Respostas</summary>

1. Caixa Branca
2. Caixa Preta
3. Caixa Branca
4. Caixa Preta
5. Caixa Branca
</details>

---

### Exercício 3: Verdadeiro ou Falso

1. Testes de unidade devem acessar banco de dados real: ( )
2. É impossível testar 100% de um sistema: ( )
3. Testes automatizados eliminam a necessidade de testes manuais: ( )
4. Quanto mais tarde um bug é encontrado, mais caro é corrigi-lo: ( )
5. Teste de regressão verifica se mudanças quebraram funcionalidades existentes: ( )
6. TDD significa escrever testes depois do código: ( )
7. Cobertura de código de 100% garante ausência de bugs: ( )
8. Testes E2E devem ser a maioria dos testes em um projeto: ( )

<details>
<summary>Ver Respostas</summary>

1. Falso (devem usar mocks/stubs)
2. Verdadeiro
3. Falso (ambos são complementares)
4. Verdadeiro
5. Verdadeiro
6. Falso (testes são escritos ANTES do código)
7. Falso (pode ter bugs lógicos mesmo com 100% de cobertura)
8. Falso (devem seguir a pirâmide de testes - mais unidade, menos E2E)
</details>

---

## 📋 Exercícios de Criação de Casos de Teste

### Exercício 4: Formulário de Cadastro

**Sistema**: Formulário de cadastro com os seguintes campos:
- Nome (obrigatório, 2-50 caracteres)
- Email (obrigatório, formato válido)
- Senha (obrigatória, mínimo 8 caracteres, deve conter letra e número)
- Confirmar Senha (deve ser igual à senha)
- Data de Nascimento (obrigatório, idade mínima 18 anos)
- Termos de Uso (checkbox obrigatório)

**Tarefa**: Crie pelo menos 10 casos de teste (positivos e negativos)

**Template**:
```
Caso de Teste 1:
- Título: 
- Entrada: 
- Resultado Esperado: 

Caso de Teste 2:
...
```

<details>
<summary>Ver Exemplo de Resposta</summary>

```
CT1: Cadastro com dados válidos
- Nome: João Silva
- Email: joao@exemplo.com
- Senha: Senha123
- Confirmar Senha: Senha123
- Data: 01/01/1990
- Termos: Marcado
- Esperado: Cadastro realizado com sucesso

CT2: Nome muito curto
- Nome: J
- Esperado: Erro "Nome deve ter entre 2 e 50 caracteres"

CT3: Email inválido
- Email: emailinvalido
- Esperado: Erro "Email inválido"

CT4: Senha sem número
- Senha: SenhaForte
- Esperado: Erro "Senha deve conter pelo menos um número"

CT5: Senhas não conferem
- Senha: Senha123
- Confirmar: Senha456
- Esperado: Erro "Senhas não conferem"

CT6: Menor de 18 anos
- Data: 01/01/2010
- Esperado: Erro "Deve ter 18 anos ou mais"

CT7: Termos não aceitos
- Termos: Desmarcado
- Esperado: Erro "Você deve aceitar os termos"

CT8: Campo obrigatório vazio
- Nome: (vazio)
- Esperado: Erro "Campo obrigatório"

CT9: Nome no limite superior (50 caracteres)
- Nome: (50 caracteres)
- Esperado: Aceito

CT10: Senha no limite inferior (8 caracteres)
- Senha: Senh123a
- Esperado: Aceito
```
</details>

---

### Exercício 5: Calculadora

**Sistema**: Calculadora com operações básicas (+, -, *, /)

**Tarefa**: Crie casos de teste considerando:
- Números positivos e negativos
- Zero
- Números decimais
- Divisão por zero
- Valores muito grandes

<details>
<summary>Ver Exemplo de Resposta</summary>

```
CT1: Soma de positivos: 5 + 3 = 8
CT2: Soma de negativos: -5 + (-3) = -8
CT3: Subtração: 10 - 3 = 7
CT4: Subtração com negativo: 5 - (-3) = 8
CT5: Multiplicação: 4 * 5 = 20
CT6: Multiplicação por zero: 5 * 0 = 0
CT7: Divisão: 10 / 2 = 5
CT8: Divisão por zero: 10 / 0 = Erro "Divisão por zero"
CT9: Divisão com decimais: 10 / 3 = 3.333...
CT10: Números muito grandes: 999999999 + 1 = ?
```
</details>

---

### Exercício 6: Sistema de Login

**Sistema**: Página de login

**Tarefa**: 
1. Liste todos os cenários de teste possíveis
2. Crie casos de teste para cada cenário
3. Identifique casos positivos e negativos
4. Priorize os casos de teste

<details>
<summary>Ver Exemplo de Resposta</summary>

**Cenários Identificados**:
1. Login bem-sucedido
2. Email incorreto
3. Senha incorreta
4. Campos vazios
5. Usuário bloqueado
6. Sessão expirada
7. Link "Esqueci senha"
8. Tentativas múltiplas de login
9. Caso-sensitivity da senha
10. SQL Injection

**Priorização (Alta, Média, Baixa)**:
- Alta: 1, 2, 3, 4
- Média: 5, 6, 7, 8
- Baixa: 9, 10
</details>

---

## 💻 Exercícios de Código

### Exercício 7: Validador de Email (Python)

**Tarefa**: Implemente a função e seus testes

```python
def validar_email(email):
    """
    Valida se um email é válido
    Deve conter @ e pelo menos um ponto após o @
    Não pode começar ou terminar com @
    """
    # Sua implementação aqui
    pass

# Seus testes aqui
def test_validar_email():
    # Casos de teste positivos
    assert validar_email("usuario@exemplo.com") == True
    # ... adicione mais testes
    
    # Casos de teste negativos
    assert validar_email("emailinvalido") == False
    # ... adicione mais testes
```

<details>
<summary>Ver Solução</summary>

```python
import re

def validar_email(email):
    if not email or not isinstance(email, str):
        return False
    
    # Regex simples para validação
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))

# Testes
def test_validar_email():
    # Positivos
    assert validar_email("usuario@exemplo.com") == True
    assert validar_email("nome.sobrenome@empresa.com.br") == True
    assert validar_email("user123@test.co") == True
    
    # Negativos
    assert validar_email("emailinvalido") == False
    assert validar_email("@exemplo.com") == False
    assert validar_email("usuario@") == False
    assert validar_email("usuario@exemplo") == False
    assert validar_email("") == False
    assert validar_email(None) == False
    assert validar_email(123) == False
    
    print("Todos os testes passaram! ✓")

test_validar_email()
```
</details>

---

### Exercício 8: Sistema de Carrinho de Compras (JavaScript)

**Tarefa**: Implemente a classe Carrinho e teste-a

```javascript
class Carrinho {
    constructor() {
        this.itens = [];
    }
    
    adicionarItem(produto, quantidade, preco) {
        // Implementar
    }
    
    removerItem(produto) {
        // Implementar
    }
    
    calcularTotal() {
        // Implementar
    }
    
    limpar() {
        // Implementar
    }
}

// Seus testes aqui
describe('Carrinho de Compras', () => {
    // Implementar testes
});
```

<details>
<summary>Ver Solução</summary>

```javascript
class Carrinho {
    constructor() {
        this.itens = [];
    }
    
    adicionarItem(produto, quantidade, preco) {
        if (quantidade <= 0) {
            throw new Error('Quantidade deve ser maior que zero');
        }
        if (preco < 0) {
            throw new Error('Preço não pode ser negativo');
        }
        
        const itemExistente = this.itens.find(i => i.produto === produto);
        if (itemExistente) {
            itemExistente.quantidade += quantidade;
        } else {
            this.itens.push({ produto, quantidade, preco });
        }
    }
    
    removerItem(produto) {
        const index = this.itens.findIndex(i => i.produto === produto);
        if (index !== -1) {
            this.itens.splice(index, 1);
        }
    }
    
    calcularTotal() {
        return this.itens.reduce((total, item) => {
            return total + (item.quantidade * item.preco);
        }, 0);
    }
    
    limpar() {
        this.itens = [];
    }
    
    obterQuantidadeItens() {
        return this.itens.reduce((total, item) => total + item.quantidade, 0);
    }
}

// Testes com Jest
describe('Carrinho de Compras', () => {
    let carrinho;
    
    beforeEach(() => {
        carrinho = new Carrinho();
    });
    
    test('deve iniciar vazio', () => {
        expect(carrinho.itens).toHaveLength(0);
        expect(carrinho.calcularTotal()).toBe(0);
    });
    
    test('deve adicionar item', () => {
        carrinho.adicionarItem('Notebook', 1, 2000);
        expect(carrinho.itens).toHaveLength(1);
        expect(carrinho.obterQuantidadeItens()).toBe(1);
    });
    
    test('deve adicionar quantidade ao item existente', () => {
        carrinho.adicionarItem('Mouse', 1, 50);
        carrinho.adicionarItem('Mouse', 2, 50);
        expect(carrinho.itens).toHaveLength(1);
        expect(carrinho.obterQuantidadeItens()).toBe(3);
    });
    
    test('deve calcular total corretamente', () => {
        carrinho.adicionarItem('Teclado', 2, 150);
        carrinho.adicionarItem('Mouse', 1, 80);
        expect(carrinho.calcularTotal()).toBe(380);
    });
    
    test('deve remover item', () => {
        carrinho.adicionarItem('Produto', 1, 100);
        carrinho.removerItem('Produto');
        expect(carrinho.itens).toHaveLength(0);
    });
    
    test('deve limpar carrinho', () => {
        carrinho.adicionarItem('Produto1', 1, 100);
        carrinho.adicionarItem('Produto2', 1, 200);
        carrinho.limpar();
        expect(carrinho.itens).toHaveLength(0);
    });
    
    test('deve lançar erro para quantidade inválida', () => {
        expect(() => {
            carrinho.adicionarItem('Produto', 0, 100);
        }).toThrow('Quantidade deve ser maior que zero');
    });
    
    test('deve lançar erro para preço negativo', () => {
        expect(() => {
            carrinho.adicionarItem('Produto', 1, -50);
        }).toThrow('Preço não pode ser negativo');
    });
});
```
</details>

---

### Exercício 9: Validador de Senha (Java)

**Tarefa**: Crie uma classe que valida senhas segundo as regras:
- Mínimo 8 caracteres
- Pelo menos uma letra maiúscula
- Pelo menos uma letra minúscula
- Pelo menos um número
- Pelo menos um caractere especial (!@#$%^&*)

<details>
<summary>Ver Solução</summary>

```java
public class ValidadorSenha {
    
    public static boolean validar(String senha) {
        if (senha == null || senha.length() < 8) {
            return false;
        }
        
        boolean temMaiuscula = false;
        boolean temMinuscula = false;
        boolean temNumero = false;
        boolean temEspecial = false;
        
        String caracteresEspeciais = "!@#$%^&*";
        
        for (char c : senha.toCharArray()) {
            if (Character.isUpperCase(c)) temMaiuscula = true;
            else if (Character.isLowerCase(c)) temMinuscula = true;
            else if (Character.isDigit(c)) temNumero = true;
            else if (caracteresEspeciais.indexOf(c) != -1) temEspecial = true;
        }
        
        return temMaiuscula && temMinuscula && temNumero && temEspecial;
    }
}

// Testes com JUnit
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class ValidadorSenhaTest {
    
    @Test
    void devAceitarSenhaValida() {
        assertTrue(ValidadorSenha.validar("Senha123!"));
    }
    
    @Test
    void deveRejeitarSenhaCurta() {
        assertFalse(ValidadorSenha.validar("Sen1!"));
    }
    
    @Test
    void deveRejeitarSenhaSemMaiuscula() {
        assertFalse(ValidadorSenha.validar("senha123!"));
    }
    
    @Test
    void deveRejeitarSenhaSemMinuscula() {
        assertFalse(ValidadorSenha.validar("SENHA123!"));
    }
    
    @Test
    void deveRejeitarSenhaSemNumero() {
        assertFalse(ValidadorSenha.validar("SenhaForte!"));
    }
    
    @Test
    void deveRejeitarSenhaSemEspecial() {
        assertFalse(ValidadorSenha.validar("Senha1234"));
    }
    
    @Test
    void deveRejeitarSenhaNull() {
        assertFalse(ValidadorSenha.validar(null));
    }
    
    @Test
    void deveAceitarSenhaComTodosRequisitos() {
        assertTrue(ValidadorSenha.validar("MinhaSenh@123"));
    }
}
```
</details>

---

## 🚀 Projetos Práticos

### Projeto 1: API de Lista de Tarefas

**Objetivo**: Criar testes para uma API REST de To-Do List

**Endpoints**:
- `GET /tasks` - Listar todas as tarefas
- `GET /tasks/:id` - Obter uma tarefa
- `POST /tasks` - Criar tarefa
- `PUT /tasks/:id` - Atualizar tarefa
- `DELETE /tasks/:id` - Deletar tarefa

**Tarefa**:
1. Documente todos os casos de teste
2. Implemente testes automatizados
3. Teste validações
4. Teste códigos de status HTTP
5. Teste formato de resposta

**Estrutura de uma Tarefa**:
```json
{
  "id": 1,
  "title": "Título da tarefa",
  "description": "Descrição",
  "completed": false,
  "createdAt": "2025-11-13T10:00:00Z"
}
```

---

### Projeto 2: Aplicação Web de Login

**Objetivo**: Criar testes E2E para sistema de login

**Funcionalidades**:
- Login
- Logout
- Recuperação de senha
- Validações de formulário
- Mensagens de erro

**Tarefa**:
1. Usar Selenium ou Cypress
2. Implementar Page Object Model
3. Criar pelo menos 15 cenários de teste
4. Gerar relatório de testes

---

### Projeto 3: Testes de Performance

**Objetivo**: Testar performance de uma aplicação web

**Tarefa**:
1. Usar JMeter ou K6
2. Criar cenários de:
   - 100 usuários simultâneos
   - 500 usuários simultâneos
   - 1000 usuários simultâneos
3. Medir:
   - Tempo de resposta
   - Taxa de erro
   - Throughput
4. Gerar relatórios
5. Identificar gargalos

---

### Projeto 4: Teste Mobile

**Objetivo**: Testar aplicativo mobile (iOS ou Android)

**Funcionalidades a testar**:
- Login
- Navegação
- Formulários
- Gestos (swipe, pinch)
- Notificações

**Ferramentas sugeridas**:
- Appium
- Espresso (Android)
- XCUITest (iOS)

---

## 🎯 Desafios

### Desafio 1: Bug Hunt

**Sistema**: [Buggy Web App](https://buggy.justtestit.org/)

**Tarefa**:
1. Explore a aplicação
2. Encontre o máximo de bugs possível
3. Documente cada bug encontrado
4. Classifique por severidade
5. Sugira correções

---

### Desafio 2: Automação do Zero

**Tarefa**:
Escolha um site público (ex: https://www.saucedemo.com) e:
1. Crie um framework de automação do zero
2. Implemente Page Object Model
3. Crie pelo menos 20 casos de teste
4. Configure CI/CD
5. Gere relatórios
6. Documente tudo

---

### Desafio 3: API Testing Challenge

**API**: [JSONPlaceholder](https://jsonplaceholder.typicode.com/)

**Tarefa**:
1. Crie testes para todos os endpoints
2. Use pelo menos 3 ferramentas diferentes
3. Implemente contract testing
4. Configure pipeline CI/CD
5. Documente a cobertura

---

### Desafio 4: Test Strategy Document

**Tarefa**:
Escolha um projeto (real ou fictício) e crie:
1. Documento completo de estratégia de testes
2. Identifique riscos
3. Defina escopo
4. Escolha ferramentas
5. Estime esforço e cronograma
6. Defina métricas de sucesso

---

### Desafio 5: Code Review de Testes

**Código com Problemas**:

```python
def test_stuff():
    # Teste 1
    result = calculate(5, 3)
    print(result)
    
    # Teste 2
    user = User()
    user.name = "John"
    save_to_database(user)
    time.sleep(2)
    u = get_from_database(1)
    print(u.name)
    
    # Teste 3
    try:
        divide(10, 0)
        print("OK")
    except:
        pass
```

**Tarefa**:
1. Identifique todos os problemas
2. Reescreva os testes corretamente
3. Justifique cada mudança

<details>
<summary>Ver Problemas Identificados</summary>

**Problemas**:
1. Um único teste para múltiplos cenários
2. Uso de `print` em vez de assertions
3. Nomes não descritivos (`test_stuff`)
4. Teste acessa banco de dados real
5. `time.sleep` é code smell
6. Exception sendo ignorada
7. Sem isolamento entre testes
8. Sem arrange-act-assert
9. Sem documentação

**Solução**:
```python
import pytest
from unittest.mock import Mock

def test_calculate_should_return_sum():
    """Testa se calculate retorna a soma correta."""
    # Arrange
    a = 5
    b = 3
    
    # Act
    result = calculate(a, b)
    
    # Assert
    assert result == 8

def test_save_user_to_database():
    """Testa se usuário é salvo corretamente."""
    # Arrange
    mock_db = Mock()
    user = User(name="John")
    
    # Act
    save_to_database(user, db=mock_db)
    
    # Assert
    mock_db.save.assert_called_once_with(user)

def test_divide_by_zero_should_raise_exception():
    """Testa se divisão por zero lança exceção."""
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)
```
</details>

---

## 📊 Auto-Avaliação

Após completar os exercícios, avalie seu progresso:

### Nível Iniciante
- [ ] Entendo os conceitos básicos de teste
- [ ] Consigo identificar diferentes tipos de teste
- [ ] Sei criar casos de teste simples
- [ ] Entendo a diferença entre caixa branca e preta

### Nível Básico
- [ ] Consigo escrever testes de unidade
- [ ] Entendo e uso assertions
- [ ] Sei organizar testes (arrange-act-assert)
- [ ] Consigo usar frameworks de teste

### Nível Intermediário
- [ ] Sei usar mocks e stubs
- [ ] Consigo testar APIs
- [ ] Entendo e implemento Page Object Model
- [ ] Sei configurar CI/CD básico

### Nível Avançado
- [ ] Consigo criar estratégias de teste completas
- [ ] Sei fazer testes de performance
- [ ] Domino múltiplas ferramentas
- [ ] Sei mentorar outros em testes

---

## 🎓 Próximos Passos

1. **Complete os exercícios** na sequência
2. **Pratique regularmente** - dedique tempo diário
3. **Revise e refatore** seus testes
4. **Compartilhe** suas soluções e peça feedback
5. **Contribua** com projetos open source
6. **Participe** de comunidades de teste
7. **Continue aprendendo** com os recursos do guia

---

## 💡 Dicas para os Exercícios

1. **Não copie e cole** as soluções imediatamente
2. **Tente resolver** sozinho primeiro
3. **Use as soluções** como referência e aprendizado
4. **Adapte** os exercícios ao seu contexto
5. **Compartilhe** suas soluções com outros
6. **Faça code review** das suas próprias soluções depois de um tempo

---

**Boa sorte com os exercícios! 🚀**

> "Practice makes perfect, but perfect practice makes permanent." - Unknown

