# 💻 Exemplos Práticos de Testes

## Índice
1. [Python - pytest](#python---pytest)
2. [JavaScript - Jest](#javascript---jest)
3. [Java - JUnit](#java---junit)
4. [Testes de API](#testes-de-api)
5. [Testes E2E com Selenium](#testes-e2e-com-selenium)

---

## Python - pytest

### Instalação
```bash
pip install pytest
```

### Exemplo 1: Testes Básicos

**Arquivo: calculadora.py**
```python
class Calculadora:
    def somar(self, a, b):
        return a + b
    
    def subtrair(self, a, b):
        return a - b
    
    def multiplicar(self, a, b):
        return a * b
    
    def dividir(self, a, b):
        if b == 0:
            raise ValueError("Divisão por zero não permitida")
        return a / b
```

**Arquivo: test_calculadora.py**
```python
import pytest
from calculadora import Calculadora

class TestCalculadora:
    def setup_method(self):
        """Executado antes de cada teste"""
        self.calc = Calculadora()
    
    def test_somar_numeros_positivos(self):
        resultado = self.calc.somar(2, 3)
        assert resultado == 5
    
    def test_somar_numeros_negativos(self):
        resultado = self.calc.somar(-2, -3)
        assert resultado == -5
    
    def test_subtrair(self):
        resultado = self.calc.subtrair(10, 3)
        assert resultado == 7
    
    def test_multiplicar(self):
        resultado = self.calc.multiplicar(4, 5)
        assert resultado == 20
    
    def test_dividir(self):
        resultado = self.calc.dividir(10, 2)
        assert resultado == 5.0
    
    def test_dividir_por_zero(self):
        with pytest.raises(ValueError, match="Divisão por zero não permitida"):
            self.calc.dividir(10, 0)
    
    @pytest.mark.parametrize("a,b,esperado", [
        (2, 3, 5),
        (-1, 1, 0),
        (0, 0, 0),
        (100, 200, 300)
    ])
    def test_somar_multiplos_casos(self, a, b, esperado):
        resultado = self.calc.somar(a, b)
        assert resultado == esperado
```

**Executar testes:**
```bash
pytest test_calculadora.py -v
```

### Exemplo 2: Testes com Mock

**Arquivo: servico_usuario.py**
```python
import requests

class ServicoUsuario:
    def __init__(self, api_url):
        self.api_url = api_url
    
    def obter_usuario(self, user_id):
        response = requests.get(f"{self.api_url}/users/{user_id}")
        if response.status_code == 200:
            return response.json()
        return None
    
    def usuario_ativo(self, user_id):
        usuario = self.obter_usuario(user_id)
        return usuario and usuario.get('status') == 'ativo'
```

**Arquivo: test_servico_usuario.py**
```python
import pytest
from unittest.mock import Mock, patch
from servico_usuario import ServicoUsuario

class TestServicoUsuario:
    def setup_method(self):
        self.servico = ServicoUsuario("https://api.exemplo.com")
    
    @patch('servico_usuario.requests.get')
    def test_obter_usuario_sucesso(self, mock_get):
        # Configurar mock
        mock_response = Mock()
        mock_response.status_code = 200
        mock_response.json.return_value = {
            'id': 1,
            'nome': 'João',
            'status': 'ativo'
        }
        mock_get.return_value = mock_response
        
        # Executar
        usuario = self.servico.obter_usuario(1)
        
        # Verificar
        assert usuario['nome'] == 'João'
        assert usuario['status'] == 'ativo'
        mock_get.assert_called_once_with("https://api.exemplo.com/users/1")
    
    @patch('servico_usuario.requests.get')
    def test_usuario_ativo(self, mock_get):
        mock_response = Mock()
        mock_response.status_code = 200
        mock_response.json.return_value = {'id': 1, 'status': 'ativo'}
        mock_get.return_value = mock_response
        
        resultado = self.servico.usuario_ativo(1)
        assert resultado is True
    
    @patch('servico_usuario.requests.get')
    def test_usuario_inativo(self, mock_get):
        mock_response = Mock()
        mock_response.status_code = 200
        mock_response.json.return_value = {'id': 1, 'status': 'inativo'}
        mock_get.return_value = mock_response
        
        resultado = self.servico.usuario_ativo(1)
        assert resultado is False
```

---

## JavaScript - Jest

### Instalação
```bash
npm install --save-dev jest
```

### Exemplo 1: Testes de Funções

**Arquivo: utils.js**
```javascript
function validarEmail(email) {
    const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return regex.test(email);
}

function formatarMoeda(valor) {
    return new Intl.NumberFormat('pt-BR', {
        style: 'currency',
        currency: 'BRL'
    }).format(valor);
}

function calcularDesconto(preco, percentualDesconto) {
    if (percentualDesconto < 0 || percentualDesconto > 100) {
        throw new Error('Desconto deve estar entre 0 e 100');
    }
    return preco - (preco * percentualDesconto / 100);
}

module.exports = { validarEmail, formatarMoeda, calcularDesconto };
```

**Arquivo: utils.test.js**
```javascript
const { validarEmail, formatarMoeda, calcularDesconto } = require('./utils');

describe('Funções Utilitárias', () => {
    describe('validarEmail', () => {
        test('deve validar email correto', () => {
            expect(validarEmail('teste@exemplo.com')).toBe(true);
        });
        
        test('deve rejeitar email sem @', () => {
            expect(validarEmail('testeexemplo.com')).toBe(false);
        });
        
        test('deve rejeitar email sem domínio', () => {
            expect(validarEmail('teste@')).toBe(false);
        });
        
        test.each([
            ['usuario@dominio.com', true],
            ['usuario.nome@dominio.com.br', true],
            ['usuario@', false],
            ['@dominio.com', false],
            ['usuario dominio.com', false]
        ])('validarEmail(%s) deve retornar %s', (email, esperado) => {
            expect(validarEmail(email)).toBe(esperado);
        });
    });
    
    describe('formatarMoeda', () => {
        test('deve formatar valor corretamente', () => {
            expect(formatarMoeda(1234.56)).toBe('R$ 1.234,56');
        });
        
        test('deve formatar zero', () => {
            expect(formatarMoeda(0)).toBe('R$ 0,00');
        });
    });
    
    describe('calcularDesconto', () => {
        test('deve calcular desconto de 10%', () => {
            expect(calcularDesconto(100, 10)).toBe(90);
        });
        
        test('deve calcular desconto de 50%', () => {
            expect(calcularDesconto(200, 50)).toBe(100);
        });
        
        test('deve lançar erro para desconto negativo', () => {
            expect(() => calcularDesconto(100, -10)).toThrow('Desconto deve estar entre 0 e 100');
        });
        
        test('deve lançar erro para desconto maior que 100', () => {
            expect(() => calcularDesconto(100, 150)).toThrow();
        });
    });
});
```

### Exemplo 2: Testes de Componente React

**Arquivo: Botao.jsx**
```javascript
import React from 'react';

function Botao({ texto, onClick, disabled = false }) {
    return (
        <button 
            onClick={onClick} 
            disabled={disabled}
            className={disabled ? 'btn-disabled' : 'btn-active'}
        >
            {texto}
        </button>
    );
}

export default Botao;
```

**Arquivo: Botao.test.jsx**
```javascript
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';
import Botao from './Botao';

describe('Componente Botão', () => {
    test('deve renderizar com o texto correto', () => {
        render(<Botao texto="Clique aqui" />);
        expect(screen.getByText('Clique aqui')).toBeInTheDocument();
    });
    
    test('deve chamar onClick quando clicado', () => {
        const handleClick = jest.fn();
        render(<Botao texto="Clique" onClick={handleClick} />);
        
        const botao = screen.getByText('Clique');
        fireEvent.click(botao);
        
        expect(handleClick).toHaveBeenCalledTimes(1);
    });
    
    test('não deve chamar onClick quando desabilitado', () => {
        const handleClick = jest.fn();
        render(<Botao texto="Clique" onClick={handleClick} disabled={true} />);
        
        const botao = screen.getByText('Clique');
        fireEvent.click(botao);
        
        expect(handleClick).not.toHaveBeenCalled();
    });
    
    test('deve aplicar classe correta quando desabilitado', () => {
        render(<Botao texto="Clique" disabled={true} />);
        const botao = screen.getByText('Clique');
        expect(botao).toHaveClass('btn-disabled');
    });
});
```

**Executar testes:**
```bash
npm test
```

---

## Java - JUnit

### Exemplo 1: Testes Básicos

**Arquivo: Calculadora.java**
```java
public class Calculadora {
    public int somar(int a, int b) {
        return a + b;
    }
    
    public int subtrair(int a, int b) {
        return a - b;
    }
    
    public int multiplicar(int a, int b) {
        return a * b;
    }
    
    public double dividir(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("Divisão por zero não permitida");
        }
        return (double) a / b;
    }
}
```

**Arquivo: CalculadoraTest.java**
```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {
    private Calculadora calculadora;
    
    @BeforeEach
    void setUp() {
        calculadora = new Calculadora();
    }
    
    @Test
    @DisplayName("Deve somar dois números positivos")
    void testSomarPositivos() {
        int resultado = calculadora.somar(2, 3);
        assertEquals(5, resultado);
    }
    
    @Test
    @DisplayName("Deve somar números negativos")
    void testSomarNegativos() {
        int resultado = calculadora.somar(-2, -3);
        assertEquals(-5, resultado);
    }
    
    @Test
    @DisplayName("Deve subtrair corretamente")
    void testSubtrair() {
        int resultado = calculadora.subtrair(10, 3);
        assertEquals(7, resultado);
    }
    
    @Test
    @DisplayName("Deve multiplicar corretamente")
    void testMultiplicar() {
        int resultado = calculadora.multiplicar(4, 5);
        assertEquals(20, resultado);
    }
    
    @Test
    @DisplayName("Deve dividir corretamente")
    void testDividir() {
        double resultado = calculadora.dividir(10, 2);
        assertEquals(5.0, resultado, 0.001);
    }
    
    @Test
    @DisplayName("Deve lançar exceção ao dividir por zero")
    void testDividirPorZero() {
        Exception exception = assertThrows(
            IllegalArgumentException.class,
            () -> calculadora.dividir(10, 0)
        );
        assertEquals("Divisão por zero não permitida", exception.getMessage());
    }
    
    @ParameterizedTest
    @CsvSource({
        "2, 3, 5",
        "10, 20, 30",
        "-5, 5, 0",
        "0, 0, 0"
    })
    @DisplayName("Deve somar múltiplos casos")
    void testSomarMultiplosCasos(int a, int b, int esperado) {
        int resultado = calculadora.somar(a, b);
        assertEquals(esperado, resultado);
    }
}
```

---

## Testes de API

### Exemplo com Python (requests)

**Arquivo: test_api.py**
```python
import pytest
import requests

BASE_URL = "https://jsonplaceholder.typicode.com"

class TestAPI:
    def test_obter_todos_usuarios(self):
        response = requests.get(f"{BASE_URL}/users")
        
        assert response.status_code == 200
        assert isinstance(response.json(), list)
        assert len(response.json()) > 0
    
    def test_obter_usuario_especifico(self):
        response = requests.get(f"{BASE_URL}/users/1")
        
        assert response.status_code == 200
        usuario = response.json()
        assert usuario['id'] == 1
        assert 'name' in usuario
        assert 'email' in usuario
    
    def test_criar_post(self):
        novo_post = {
            'title': 'Teste',
            'body': 'Conteúdo do teste',
            'userId': 1
        }
        response = requests.post(f"{BASE_URL}/posts", json=novo_post)
        
        assert response.status_code == 201
        post_criado = response.json()
        assert post_criado['title'] == 'Teste'
        assert 'id' in post_criado
    
    def test_atualizar_usuario(self):
        dados_atualizados = {
            'name': 'Nome Atualizado',
            'email': 'novo@email.com'
        }
        response = requests.put(f"{BASE_URL}/users/1", json=dados_atualizados)
        
        assert response.status_code == 200
        usuario = response.json()
        assert usuario['name'] == 'Nome Atualizado'
    
    def test_deletar_post(self):
        response = requests.delete(f"{BASE_URL}/posts/1")
        assert response.status_code == 200
    
    def test_usuario_nao_encontrado(self):
        response = requests.get(f"{BASE_URL}/users/9999")
        assert response.status_code == 404
```

### Exemplo com Postman/Newman

**Arquivo: collection.json** (exemplo simplificado)
```json
{
  "info": {
    "name": "API Tests",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Obter Usuários",
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status code é 200', function () {",
              "    pm.response.to.have.status(200);",
              "});",
              "",
              "pm.test('Resposta é um array', function () {",
              "    const jsonData = pm.response.json();",
              "    pm.expect(jsonData).to.be.an('array');",
              "});",
              "",
              "pm.test('Primeiro usuário tem propriedades esperadas', function () {",
              "    const jsonData = pm.response.json();",
              "    pm.expect(jsonData[0]).to.have.property('id');",
              "    pm.expect(jsonData[0]).to.have.property('name');",
              "    pm.expect(jsonData[0]).to.have.property('email');",
              "});"
            ]
          }
        }
      ],
      "request": {
        "method": "GET",
        "url": "https://jsonplaceholder.typicode.com/users"
      }
    }
  ]
}
```

---

## Testes E2E com Selenium

### Exemplo com Python

**Instalação:**
```bash
pip install selenium
```

**Arquivo: test_login_e2e.py**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import pytest

class TestLogin:
    @pytest.fixture
    def driver(self):
        driver = webdriver.Chrome()
        driver.implicitly_wait(10)
        yield driver
        driver.quit()
    
    def test_login_sucesso(self, driver):
        # Navegar para a página
        driver.get("https://exemplo.com/login")
        
        # Preencher formulário
        campo_email = driver.find_element(By.ID, "email")
        campo_senha = driver.find_element(By.ID, "senha")
        botao_entrar = driver.find_element(By.ID, "btn-entrar")
        
        campo_email.send_keys("usuario@exemplo.com")
        campo_senha.send_keys("senha123")
        botao_entrar.click()
        
        # Verificar redirecionamento
        WebDriverWait(driver, 10).until(
            EC.url_contains("/dashboard")
        )
        
        assert "/dashboard" in driver.current_url
        
        # Verificar elemento na página
        mensagem_boas_vindas = driver.find_element(By.CLASS_NAME, "welcome-message")
        assert "Bem-vindo" in mensagem_boas_vindas.text
    
    def test_login_credenciais_invalidas(self, driver):
        driver.get("https://exemplo.com/login")
        
        campo_email = driver.find_element(By.ID, "email")
        campo_senha = driver.find_element(By.ID, "senha")
        botao_entrar = driver.find_element(By.ID, "btn-entrar")
        
        campo_email.send_keys("invalido@exemplo.com")
        campo_senha.send_keys("senhaerrada")
        botao_entrar.click()
        
        # Verificar mensagem de erro
        mensagem_erro = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.CLASS_NAME, "error-message"))
        )
        assert "Credenciais inválidas" in mensagem_erro.text
    
    def test_validacao_campos_vazios(self, driver):
        driver.get("https://exemplo.com/login")
        
        botao_entrar = driver.find_element(By.ID, "btn-entrar")
        botao_entrar.click()
        
        # Verificar validação HTML5
        campo_email = driver.find_element(By.ID, "email")
        validacao = campo_email.get_attribute("validationMessage")
        assert len(validacao) > 0
```

### Exemplo com Cypress (JavaScript)

**Instalação:**
```bash
npm install --save-dev cypress
```

**Arquivo: cypress/e2e/login.cy.js**
```javascript
describe('Testes de Login', () => {
    beforeEach(() => {
        cy.visit('/login');
    });
    
    it('deve fazer login com credenciais válidas', () => {
        cy.get('#email').type('usuario@exemplo.com');
        cy.get('#senha').type('senha123');
        cy.get('#btn-entrar').click();
        
        cy.url().should('include', '/dashboard');
        cy.get('.welcome-message').should('contain', 'Bem-vindo');
    });
    
    it('deve exibir erro com credenciais inválidas', () => {
        cy.get('#email').type('invalido@exemplo.com');
        cy.get('#senha').type('senhaerrada');
        cy.get('#btn-entrar').click();
        
        cy.get('.error-message').should('be.visible');
        cy.get('.error-message').should('contain', 'Credenciais inválidas');
    });
    
    it('deve validar campos obrigatórios', () => {
        cy.get('#btn-entrar').click();
        
        cy.get('#email:invalid').should('exist');
    });
    
    it('deve navegar para página de recuperação de senha', () => {
        cy.get('#link-esqueci-senha').click();
        cy.url().should('include', '/recuperar-senha');
    });
});
```

---

## Dicas de Execução

### Pytest
```bash
# Executar todos os testes
pytest

# Executar com verbosidade
pytest -v

# Executar arquivo específico
pytest test_calculadora.py

# Executar teste específico
pytest test_calculadora.py::TestCalculadora::test_somar

# Executar com cobertura
pytest --cov=. --cov-report=html
```

### Jest
```bash
# Executar todos os testes
npm test

# Executar em modo watch
npm test -- --watch

# Executar com cobertura
npm test -- --coverage

# Executar arquivo específico
npm test utils.test.js
```

### JUnit (Maven)
```bash
# Executar todos os testes
mvn test

# Executar classe específica
mvn test -Dtest=CalculadoraTest

# Executar teste específico
mvn test -Dtest=CalculadoraTest#testSomarPositivos
```

---

**Pratique esses exemplos e adapte-os para seus próprios projetos!** 🚀

