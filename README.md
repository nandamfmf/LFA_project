# Máquinas de Turing Modulares no JFLAP

Implementação modular de Máquinas de Turing (MT) no software **JFLAP 7.1** para o cálculo de funções matemáticas, utilizando **Building Blocks** (blocos de construção reutilizáveis) para a disciplina **Linguagens Formais e Autômatos** (DIMAp/UFRN).

## Funções Escolhidas

| Código | Categoria | Função | Lei de Formação | Diretório |
| :--- | :--- | :--- | :--- | :--- |
| **F1** | Fácil | Sucessor ímpar do dobro | `f(n) = 2n + 1` | [`F1/`](./F1) |
| **F3** | Fácil | Resto da divisão por 3 | `f(n) = n mod 3` | [`F3/`](./F3) |
| **M1** | Média | Multiplicação | `f(m, n) = m · n` | [`M1/`](./M1) |
| **M3** | Média | Quadrado de um inteiro | `f(z) = z²` | [`M3/`](./M3) |
| **D1** | Difícil | Busca mínima numa tupla de inteiros | `f(X) = min(X)` | [`D1/`](./D1) |
| **D2** | Difícil | i-ésima projeção numa tupla de racionais | `f(X, i) = Xᵢ` | [`D2/`](./D2) |

## Estrutura do Repositório

```text
.
├── F1/          # principal.jff e blocos auxiliares
├── F3/          # principal.jff e blocos auxiliares
├── M1/          # principal.jff e blocos auxiliares
├── M3/          # principal.jff e blocos auxiliares (reutiliza blocos da M1)
├── D1/          # principal.jff e blocos auxiliares
├── D2/          # principal.jff e blocos auxiliares
└── README.md
```

## Como Executar

1. Abra o **JFLAP 7.1** (`java -jar JFLAP7.1.jar`).
2. Vá em **File → Open** e selecione o arquivo `principal.jff` dentro da pasta da função desejada.
3. Execute em **Input → Step** (passo a passo) ou **Input → Multiple Run** (testes em lote).

## Integrantes

- André Ferreira Lima
- Gabriel Santa Rosa Cortez
- Lucas Gabriel da Silva Lopes
- Maria Fernanda Magalhaes
- Nalanda Eduarda Alves da Silva
