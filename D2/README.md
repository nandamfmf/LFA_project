# Problema D-2 — Extração de $X_i$ em Tupla de Racionais (Máquina de Turing)

Implementação em **JFLAP 7.1** de uma Máquina de Turing determinística de fita única, estruturada com *Building Blocks*, que resolve o problema **D-2**: dado uma tupla de números racionais e um índice $i$, extrair o $i$-ésimo elemento $X_i$.

---

## Especificação do Problema

* **Função:** $f : \mathbb{Q}^* \times \mathbb{N} \to \mathbb{Q}$, definida por $f((X_1, \dots, X_m), i) = X_i$.
* **Domínio:** parcial — definida apenas para $1 \le i \le m$. A máquina rejeita entradas com $i = 0$ ou $i > m$.
* **Codificação de entrada:**
  $$X_1\#X_2\#\dots\#X_m\#1^{i+1}$$
  * Cada racional $X_j$ segue o formato `±p/q`, com $p \in \{1\}^*$ e $q \in \{1\}^+$ (em unário; o zero é representado como `+/1`).
  * Frações não irredutíveis são preservadas exatamente como fornecidas.
  * O índice $i$ é representado em unário como $1^{i+1}$.
* **Codificação de saída:** apenas $X_i$ permanece na fita (sem símbolos residuais à esquerda ou à direita), com o cabeçote posicionado sobre o sinal (`+` ou `-`).
* **Alfabeto:** $\{1, +, -, /, \#\}$ e símbolo branco `□`. Não são utilizados símbolos auxiliares.

---

## Estrutura de Arquivos

```text
D2/
├── principal.jff         # Máquina principal (integra os blocos e estados de controle)
├── ir_fim.jff            # Bloco: posiciona o cabeçote no último símbolo da cadeia
├── ir_inicio.jff         # Bloco: posiciona o cabeçote no primeiro símbolo da cadeia
├── apagar_elemento.jff   # Bloco: remove um elemento racional completo (±p/q#)
├── apagar_direita.jff    # Bloco: remove o trecho contíguo restante à direita
└── README.md
```

### Estados auxiliares na `principal.jff`

* `q1` — remove o segundo `1` do contador (garante $i \ge 1$).
* `q6` — percorre o numerador e o denominador de $X_i$ preservando-os até o `#`.
* `q8` — recua sobre os espaços em branco deixados à direita até reencontrar o último `1` de $X_i$.
* `q10` — estado comum vazio marcado como `Final`, posicionado após a última instância de `ir_inicio` (no JFLAP 7.1, marcar um *Building Block* diretamente como `Final` encerra a simulação antes de executá-lo, o que deixaria o cabeçote sobre o último `1` em vez do sinal).

### Funcionamento em alto nível

```text
ir_fim (inicial): apaga dois 1s do final do contador (rejeita se i = 0)
enquanto restar '1' no final:
    apaga esse '1' e chama ir_inicio
    apaga o primeiro racional com apagar_elemento (rejeita se i > m)
    chama ir_fim
ao ler '#' no final:
    chama ir_inicio (cabeçote no sinal de X_i)
    percorre X_i (q6) até '#' e apaga o separador
    chama apagar_direita para limpar o restante da fita
    recua pelos brancos (q8) até o último '1' de X_i
    chama ir_inicio e aceita em q10 (cabeçote no sinal de X_i)
```

---

## Como Executar e Testar no JFLAP 7.1

1. Abra o **JFLAP 7.1** e carregue `principal.jff` (**File → Open...**).
2. **Testes em lote:** acesse **Input → Multiple Run**, cole as entradas da seção abaixo (uma por linha, sem espaços) e execute.
3. **Verificação de fita e cabeçote:** acesse **Input → Step...** para validar que, nas entradas aceitas, não há símbolos residuais na fita e o cabeçote termina exatamente sobre `+` ou `-`.
