# Processo – Garantia de Qualidade por Testes | SQLutions

## Introdução

Este documento detalha o papel e as responsabilidades operacionais de **Garantia de Qualidade por Testes** dentro da equipe SQLutions. Define como a equipe executa, valida e escreve testes para garantir que o código implementado atende aos padrões de qualidade antes de ser entregue.

---

## 1. Dimensão: Processo

### 1.1 Fluxo de Trabalho

#### Descrição da Rotina

O projeto possui duas camadas de testes complementares que validam diferentes aspectos do código:

| Camada | O que valida | Velocidade | Onde fica |
|---|---|---|---|
| **Unitário** | Lógica isolada: fórmulas, regras, algoritmos | Muito rápido (ms) | `*/tests_unit/` |
| **CObertura** | Endpoints HTTP + banco de dados | Mais lento (segundos) | `*/tests/test_*.py` |

**A regra de ouro:** se um teste unitário falha junto com um de integração, o problema está na lógica. Se só o de integração falha, o problema está na infraestrutura (query, serialização, rota).

#### Fluxo de Execução

1. **Durante desenvolvimento**: Developer roda testes unitários frequentemente (`pytest api/tests_unit/ -v`) para feedback imediato
2. **Antes de commitar**: Developer roda suite completa (`pytest`) e valida cobertura
3. **No code review**: Reviewer verifica se testes cobrem casos de borda e se cobertura está acima da meta
4. **Em produção**: CI/CD roda testes automaticamente para detectar regressões

---

### 1.2 Tecnologias Empregadas

#### Inventário de Ferramentas

| Ferramenta | Propósito |
|---|---|
| **pytest** | Runner principal de testes; executa, agrupa e relata resultados |
| **pytest-django** | Plugin que fornece `TestCase` e `Client` para testes com Django |
| **pytest-cov** | Análise de cobertura de código; relatórios terminal e HTML |
| **unittest.mock.MagicMock** | Cria objetos falsos para testes unitários (sem banco) |
| **Django TestCase** | Testes de integração com banco de dados isolado |
| **Django Client** | Simula requisições HTTP para validar endpoints |

#### Propósito de Uso

- **pytest + pytest-django**: Centraliza execução com sintaxe única para unitários e integração
- **pytest-cov**: Mede quais linhas foram executadas; identifica lacunas de cobertura
- **unittest.mock**: Torna testes unitários rápidos e independentes de banco
- **Django TestCase + Client**: Valida que rota, query, serialização e view funcionam juntas

#### Por que foram escolhidas

- pytest é o padrão de mercado Python com maior comunidade
- Separação unitário + integração permite feedback rápido durante desenvolvimento
- Relatórios de cobertura visíveis para toda a equipe
- Mock reduz dependências e acelera testes

---

### 1.3 Entrega e Implementação

#### Descrição do Fechamento

Uma entrega é considerada **validada e pronta** quando:

1. **Todos os testes passam**
   ```bash
   pytest
   ```

2. **Cobertura de código está acima da meta**
   ```bash
   pytest --cov=api --cov-report=html
   ```

3. **Novo código tem testes que o protegem**

- Cada novo endpoint tem testes **de cobertura** (`api/tests/test_*.py`)

  **Exemplo de cobertura:** `api/tests/test_novo.py`
  
  ```python
  from django.test import TestCase, Client

  class NovoEndpointViewTest(TestCase):
      def test_sucesso_com_dados(self):
          response = self.client.get(f'/api/rota/{id}/')
          self.assertEqual(response.status_code, 200)

      def test_not_found(self):
          response = self.client.get('/api/rota/INVALIDO/')
          self.assertEqual(response.status_code, 404)
  ```

- Cada nova função com lógica tem teste unitário (`api/tests_unit/test_unit_*.py`)

  **Exemplo de unitário:** `api/tests_unit/test_unit_valida_email.py`
  
  ```python
  from api.validators import validar_email, normalizar_email

  def test_validar_email_caminho_feliz():
      assert validar_email("usuario@dominio.com") is True

  def test_validar_email_rejeita_sem_arroba():
      assert validar_email("usuariodominio.com") is False

  def test_validar_email_rejeita_string_vazia():
      assert validar_email("") is False

  def test_normalizar_email_remove_espacos_e_minusculas():
      assert normalizar_email("  ANA@Email.COM  ") == "ana@email.com"

  def test_normalizar_email_recebe_none():
      # caso de borda: entrada None não deve explodir
      assert normalizar_email(None) is None
  ```

4. **Testes são compreensíveis e bem nomeados**

- Nome descreve a condição E o resultado esperado
- Exemplo: `test_pedido_atrasado_e_adicionado_a_lista` (não apenas `test_pedido`)
4. **Testes são compreensíveis e bem nomeados**
   - Nome descreve a condição E o resultado esperado
   - Exemplo: `test_pedido_atrasado_e_adicionado_a_lista` (não apenas `test_pedido`)

#### Critérios de Aceite da Entrega

- [ ] `pytest` passa 100% (zero falhas, zero erros)
- [ ] Cobertura está acima da meta para camadas modificadas
- [ ] Novo código tem testes descritivos que o protegem
- [ ] Nomes de testes são descritivos (lê-se como frase)
- [ ] Não há lógica condicional (`if`) dentro dos testes (botar um exemplo de certo e errado)

---

### 1.4 Procedimentos de Teste e Validação

#### Descrição da Checagem

Antes de considerar uma tarefa concluída, aplicam-se as seguintes validações:

##### A. Validação Funcional

**Todos os testes**
```bash
pytest
```

**Apenas unitários (desenvolvimento)**
```bash
pytest api/tests_unit/ -v
```

**Um arquivo específico**
```bash
pytest api/tests_unit/test_unit_alertas.py -v
```

**Filtrar por palavra-chave**
```bash
pytest -k "alertas" -v
```

**Ver output e logs**
```bash
pytest -s
```

##### B. Análise de Cobertura

**Resumo no terminal**
```bash
pytest --cov=api --cov-report=term-missing
```

**Relatório HTML interativo (recomendado)**
```bash
pytest --cov=api --cov-report=html
# Abrir: htmlcov/index.html
```

**O que procurar:**
- Linhas marcadas como "Missing" contêm lógica de negócio?
  - Se sim → gap real, escrever teste
  - Se não (logs, debug) → aceitável

##### C. Checklist Code Review

Antes de aceitar um PR, validar:

- [ ] **Nomenclatura**: teste descreve condição + resultado esperado (ex: `test_pedido_atrasado_e_adicionado_a_lista`)
- [ ] **Assertion clara**: um assert principal que valida o comportamento
- [ ] **Sem banco em unitários**: usa `MagicMock`, não `TestCase` do Django
- [ ] **Casos de borda**: `None`, lista vazia, zero, limite exato
- [ ] **Testes quebram se lógica removida**: validam algo real
- [ ] **Datas injetadas**: `hoje=HOJE`, não `date.today()` hardcoded
- [ ] **Cobertura acima da meta**: porcentual esperado para o módulo atingido

**Como diferenciar os dois tipos de teste:**

| Tipo | Onde fica | Pergunta que responde | Escrito quando |
|---|---|---|---|
| **Teste unitário** | `api/tests_unit/test_*.py` | "O que **o card** pede pra fazer?" | Junto da implementação, guiado pelos critérios de aceite e asfunções lógicas que façam sentido |
| **Teste de cobertura** | `api/tests/test_*.py` | "O que **o Sonar** reclama que você não cobriu?" | Depois, ao olhar o relatório de cobertura e tapar os buracos |

Em outras palavras:

- **Teste unitário** → o que o card pede pra fazer. É o contrato da regra de negócio: testa a função isolada, no caminho feliz e nas bordas (`None`, valores inválidos, string vazia).
- **Teste de cobertura** → o que o Sonar reclama que você não cobriu. É a rede de segurança do endpoint: garante que cada linha do fluxo HTTP (200, 400, 404, 409, etc.) foi exercitada e que não sobra linha descoberta no relatório.

---

## 2. Frontend: Testes com Vitest + React

### 2.1 Visão Geral

O frontend segue o mesmo padrão de duas camadas de testes:

| Camada | O que valida | Velocidade | Onde fica |
|---|---|---|---|
| **Unitário** | Lógica pura: hooks, funções utilitárias, componentes isolados | Muito rápido (ms) | `src/**/__tests__/unit/` ou `src/**/*.test.ts` |
| **Cobertura** | Componentes + chamadas API + estado | Mais lento (segundos) | `src/**/__tests__/coverage/` |

#### Equivalência Backend ↔ Frontend

| Backend (pytest) | Frontend (vitest) |
|---|---|
| `pytest api/tests_unit/` | `vitest run src/**/__tests__/unit/ --reporter=verbose` |
| `pytest api/tests/` | `vitest run src/**/__tests__/integration/` |
| `pytest --cov` | `vitest run --coverage` |
| `TestCase` + `Client` | `render()` + `fireEvent` (Testing Library) |
| `MagicMock` | `vi.mock()` (Vitest) |

### 2.2 Tecnologias Empregadas (Frontend)

#### Inventário de Ferramentas

| Ferramenta | Propósito |
|---|---|
| **vitest** | Runner de testes (equivalente pytest para JS/TS) |
| **@testing-library/react** | Utilitários para testar componentes React |
| **@testing-library/user-event** | Simula interações do usuário (cliques, digitação) |
| **vi.mock()** | Mock de módulos e funções (equivalente unittest.mock) |
| **@vitest/ui** | Dashboard visual dos testes (opcional) |

#### Propósito de Uso

- **vitest**: Runner rápido, sintaxe familiar (similar a Jest), integra com Vite
- **@testing-library/react**: Renderiza componentes; busca por texto/rol, não por className
- **@testing-library/user-event**: Simula cliques, digitação, form submission realistas
- **vi.mock()**: Isola componentes; mock de APIs sem fazer requisições reais

---

## 2.3 Estrutura de Testes Frontend

### Organização de Pastas

```
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   └── Button.test.tsx          # Teste unitário
│   └── Modal/
│       ├── Modal.tsx
│       └── Modal.test.tsx
├── hooks/
│   ├── useApi.ts
│   └── useApi.test.ts               # Teste unitário
├── __tests__/
│   ├── unit/
│   │   └── utils.test.ts            # Funções puras
│   └── integration/
│       └── ProductPage.test.tsx      # Componente completo
└── utils/
    └── helpers.ts
```

### Configuração vitest.config.ts

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
      ],
    },
  },
});
```

### Setup de Testes (src/test/setup.ts)

```typescript
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';

// Limpa DOM após cada teste
afterEach(() => {
  cleanup();
});
```

---

## 2.4 Exemplos de Testes

### Teste Unitário: Função Pura

**Arquivo:** `src/utils/helpers.test.ts`

```typescript
import { describe, it, expect } from 'vitest';
import { calcularDesconto, formataValor } from './helpers';

describe('calcularDesconto', () => {
  it('aplica desconto corretamente com percentual', () => {
    const resultado = calcularDesconto(100, 10);
    expect(resultado).toBe(90);
  });

  it('retorna valor original se desconto for zero', () => {
    const resultado = calcularDesconto(100, 0);
    expect(resultado).toBe(100);
  });

  it('lida com desconto de 100%', () => {
    const resultado = calcularDesconto(100, 100);
    expect(resultado).toBe(0);
  });

  it('lança erro se valor for negativo', () => {
    expect(() => calcularDesconto(-10, 5)).toThrow('Valor não pode ser negativo');
  });
});

describe('formataValor', () => {
  it('formata valor em BRL corretamente', () => {
    const resultado = formataValor(1500.50, 'BRL');
    expect(resultado).toBe('R$ 1.500,50');
  });

  it('retorna "N/A" se valor for null', () => {
    const resultado = formataValor(null, 'BRL');
    expect(resultado).toBe('N/A');
  });
});
```

### Teste Unitário: Hook React

**Arquivo:** `src/hooks/useCounter.test.ts`

```typescript
import { describe, it, expect } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('inicializa com valor padrão', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });

  it('incrementa contador', () => {
    const { result } = renderHook(() => useCounter());
    act(() => result.current.increment());
    expect(result.current.count).toBe(1);
  });

  it('decrementa contador', () => {
    const { result } = renderHook(() => useCounter(5));
    act(() => result.current.decrement());
    expect(result.current.count).toBe(4);
  });

  it('reseta contador para valor inicial', () => {
    const { result } = renderHook(() => useCounter(10));
    act(() => result.current.increment());
    act(() => result.current.increment());
    act(() => result.current.reset());
    expect(result.current.count).toBe(10);
  });
});
```

### Teste Unitário: Componente Isolado

**Arquivo:** `src/components/Button/Button.test.tsx`

```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button', () => {
  it('renderiza com rótulo correto', () => {
    render(<Button>Clique aqui</Button>);
    expect(screen.getByRole('button', { name: /clique aqui/i })).toBeInTheDocument();
  });

  it('chama callback ao clicar', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Enviar</Button>);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledOnce();
  });

  it('fica desabilitado quando prop disabled é true', () => {
    render(<Button disabled>Desabilitado</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('aplica classe customizada', () => {
    render(<Button className="primary">Customizado</Button>);
    expect(screen.getByRole('button')).toHaveClass('primary');
  });

  it('não chama callback se estiver desabilitado', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick} disabled>Desabilitado</Button>);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).not.toHaveBeenCalled();
  });
});
```

### Teste de Integração: Componente com Estado

**Arquivo:** `src/components/Counter/Counter.test.tsx`

```typescript
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Counter } from './Counter';

describe('Counter Integration', () => {
  it('incrementa e decrementa valor', async () => {
    render(<Counter />);
    
    const incrementBtn = screen.getByRole('button', { name: /incrementar/i });
    const decrementBtn = screen.getByRole('button', { name: /decrementar/i });
    const display = screen.getByText(/contagem: 0/i);

    expect(display).toBeInTheDocument();

    await userEvent.click(incrementBtn);
    expect(screen.getByText(/contagem: 1/i)).toBeInTheDocument();

    await userEvent.click(incrementBtn);
    expect(screen.getByText(/contagem: 2/i)).toBeInTheDocument();

    await userEvent.click(decrementBtn);
    expect(screen.getByText(/contagem: 1/i)).toBeInTheDocument();
  });

  it('limita incremento ao máximo', async () => {
    render(<Counter max={5} />);
    
    const incrementBtn = screen.getByRole('button', { name: /incrementar/i });

    for (let i = 0; i < 10; i++) {
      await userEvent.click(incrementBtn);
    }

    expect(screen.getByText(/contagem: 5/i)).toBeInTheDocument();
  });

  it('reseta contador ao clicar em reset', async () => {
    render(<Counter />);
    
    const incrementBtn = screen.getByRole('button', { name: /incrementar/i });
    const resetBtn = screen.getByRole('button', { name: /resetar/i });

    await userEvent.click(incrementBtn);
    await userEvent.click(incrementBtn);
    expect(screen.getByText(/contagem: 2/i)).toBeInTheDocument();

    await userEvent.click(resetBtn);
    expect(screen.getByText(/contagem: 0/i)).toBeInTheDocument();
  });
});
```

### Teste com Mock de API

**Arquivo:** `src/components/ProductList/ProductList.test.tsx`

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import { ProductList } from './ProductList';

// Mock da API
vi.mock('src/services/api', () => ({
  fetchProducts: vi.fn(),
}));

import { fetchProducts } from 'src/services/api';

describe('ProductList', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('carrega e exibe lista de produtos', async () => {
    const mockProducts = [
      { id: 1, name: 'Produto A', price: 100 },
      { id: 2, name: 'Produto B', price: 200 },
    ];

    vi.mocked(fetchProducts).mockResolvedValue(mockProducts);

    render(<ProductList />);

    // Aguarda o carregamento
    await waitFor(() => {
      expect(screen.getByText('Produto A')).toBeInTheDocument();
    });

    expect(screen.getByText('Produto B')).toBeInTheDocument();
    expect(fetchProducts).toHaveBeenCalledOnce();
  });

  it('exibe mensagem de erro se API falhar', async () => {
    vi.mocked(fetchProducts).mockRejectedValue(new Error('API Error'));

    render(<ProductList />);

    await waitFor(() => {
      expect(screen.getByText(/erro ao carregar produtos/i)).toBeInTheDocument();
    });
  });

  it('exibe loading enquanto carrega', () => {
    vi.mocked(fetchProducts).mockImplementation(
      () => new Promise(() => {}) // Nunca resolve
    );

    render(<ProductList />);

    expect(screen.getByText(/carregando/i)).toBeInTheDocument();
  });
});
```

---

## 2.5 Comandos Vitest

```bash
# Rodar todos os testes
npm run test
# ou
vitest

# Modo watch (rerun ao salvar)
vitest --watch

# Apenas testes unitários
vitest run src/__tests__/unit/

# Apenas testes de integração
vitest run src/__tests__/integration/

# Um arquivo específico
vitest run src/components/Button/Button.test.tsx

# Filtrar por padrão (nome do teste)
vitest run -t "contador"
vitest run -t "carrega.*produtos"

# Cobertura
vitest run --coverage

# UI Dashboard
vitest --ui

# Parar no primeiro erro
vitest run --bail

# Modo debug
vitest --inspect-brk --inspect --single-thread
```

---

## 2.6 Padrão de Nomenclatura (Frontend)

```typescript
// Format: it('deve <condição> <resultado_esperado>')

// ✓ Bons
it('deve incrementar contador ao clicar', () => {})
it('deve lançar erro se valor for negativo', () => {})
it('deve desabilitar botão quando carregando', () => {})
it('deve resetar formulário ao clicar em limpar', () => {})

// ✗ Ruins
it('funciona', () => {})
it('teste 1', () => {})
it('button', () => {})
```

---

## 2.7 Estrutura: Novo Componente React

**Arquivo:** `src/components/Alert/Alert.tsx`
```typescript
interface AlertProps {
  message: string;
  type: 'success' | 'error' | 'warning';
  onClose?: () => void;
}

export function Alert({ message, type, onClose }: AlertProps) {
  return (
    <div className={`alert alert-${type}`}>
      <span>{message}</span>
      {onClose && <button onClick={onClose}>✕</button>}
    </div>
  );
}
```

**Teste:** `src/components/Alert/Alert.test.tsx`
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Alert } from './Alert';

describe('Alert', () => {
  it('exibe mensagem corretamente', () => {
    render(<Alert message="Operação bem-sucedida" type="success" />);
    expect(screen.getByText('Operação bem-sucedida')).toBeInTheDocument();
  });

  it('aplica classe de tipo correto', () => {
    const { container } = render(<Alert message="Erro" type="error" />);
    expect(container.firstChild).toHaveClass('alert-error');
  });

  it('chama onClose ao clicar em fechar', async () => {
    const handleClose = vi.fn();
    render(<Alert message="Alerta" type="warning" onClose={handleClose} />);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClose).toHaveBeenCalledOnce();
  });

  it('não exibe botão fechar se onClose não foi fornecido', () => {
    render(<Alert message="Alerta" type="warning" />);
    expect(screen.queryByRole('button')).not.toBeInTheDocument();
  });
});
```

---

## 3. Referência Rápida (Backend)

### 3.1 Comandos Mais Usados

```bash
# Desenvolvimento (só unitários)
pytest api/tests_unit/ etl/tests_unit/ -v

# Suite completa
pytest

# Um arquivo
pytest api/tests_unit/test_unit_alertas.py -v

# Uma classe
pytest api/tests_unit/test_unit_alertas.py::TestAdicionaPedidoAtrasado -v

# Um teste
pytest api/tests_unit/test_unit_alertas.py::TestAdicionaPedidoAtrasado::test_dias_atraso_calculado_corretamente -v

# Filtrar
pytest -k "alertas" -v
pytest -k "empenho or compra" -v
pytest -k "not integracao" -v

# Parar no primeiro erro
pytest -x

# Ver print() e logs
pytest -s

# Apenas falhas anteriores
pytest --lf

# Cobertura
pytest --cov=api --cov=etl --cov-report=html
```

### 3.2 Padrão de Nomenclatura

```python
# Format: test_<condição>_<resultado_esperado>

# ✓ Bons
test_pedido_atrasado_e_adicionado_a_lista
test_data_previsao_none_nao_causa_erro
test_lista_vazia_retorna_zero
test_status_concluido_ignorado_mesmo_atrasado

# ✗ Ruins
test_1
test_funciona
test_alertas
```

### 3.3 Estrutura: Novo Endpoint

**Integração:** `api/tests/test_novo.py`
```python
from django.test import TestCase, Client

class NovoEndpointViewTest(TestCase):
    def test_sucesso_com_dados(self):
        response = self.client.get(f'/api/rota/{id}/')
        self.assertEqual(response.status_code, 200)

    def test_not_found(self):
        response = self.client.get('/api/rota/INVALIDO/')
        self.assertEqual(response.status_code, 404)
```

**Unitário:** `api/tests_unit/test_unit_novo.py`
```python
def test_regra_caminho_feliz():
    resultado = minha_funcao(entrada)
    assert resultado == esperado

def test_caso_borda_valor_none():
    resultado = minha_funcao(None)
    assert resultado is not None
```

---