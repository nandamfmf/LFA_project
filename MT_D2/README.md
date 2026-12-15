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

> **Observação:** o JFLAP 7.1 (`<type>turingbb</type>`) incorpora uma cópia de cada sub-autômato dentro de `principal.jff`. Os arquivos `.jff` individuais são mantidos na mesma pasta em sincronia com as versões embutidas.

---

## Arquitetura e Blocos de Construção

| Bloco | Finalidade | Pré-condição | Pós-condição |
| :--- | :--- | :--- | :--- |
| `ir_fim` | Avança à direita até o primeiro `□` e recua uma célula (`L`). | Cadeia contígua $w \in \{1,+,-,/,\#\}^+$; cabeçote em $w$ (ou no `□` logo à direita de $w$). | Fita inalterada ($w$); cabeçote no símbolo mais à direita de $w$. |
| `ir_inicio` | Recua à esquerda até o primeiro `□` e avança uma célula (`R`). | Cadeia contígua $w \in \{1,+,-,/,\#\}^+$; cabeçote em $w$ (ou no `□` logo à esquerda de $w$). | Fita inalterada ($w$); cabeçote no símbolo mais à esquerda de $w$. |
| `apagar_elemento` | Apaga um racional completo (`±p/q#`) e avança (`R`). | `±p/q#w`, com $p \in \{1\}^*$, $q \in \{1\}^+$ e $w \in \{1,+,-,/,\#\}^*$; cabeçote no sinal (`+` ou `-`). | `±p/q#` substituído por $\square^{\vert{}p\vert{}+\vert{}q\vert{}+3}\,w$; cabeçote no 1º símbolo de $w$ (ou em `□`, se $w$ for vazia). |
| `apagar_direita` | Apaga o símbolo atual e os contíguos à direita até `□`, recuando (`L`). | `□r`, com $r \in \{1,+,-,/,\#\}^*$ (podendo ser vazia); cabeçote no 1º símbolo de $r$ (ou no `□` seguinte, se $r$ for vazia). | $r$ substituído por $\square^{\vert{}r\vert{}}$; cabeçote no `□` imediatamente à esquerda do primeiro `□` após $r$. |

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

> Se precisar alterar qualquer bloco individual, atualize também as instâncias embutidas correspondentes em `principal.jff` (2 de `ir_fim`, 3 de `ir_inicio`, 1 de `apagar_elemento` e 1 de `apagar_direita`) e execute os testes novamente.

---

## Complexidade de Passos

Para uma entrada válida $X_1\#\dots\#X_m\#1^{i+1}$ ($1 \le i \le m$), sejam $L_j = |X_j|$, $\ell_j = L_j + 1$, $S = \sum_{j=1}^{m} \ell_j = S_{\text{esq}} + \ell_i + S_{\text{dir}}$ e $n = S + i + 1$. Contando cada transição (incluindo ligações entre blocos e laços auxiliares), com `q1 → ir_fim` usando movimento `S` (some `+1` se alterada para `L`):

$$T = \sum_{j=1}^{i-1} (2j + 1)\ell_j + (2i + 2)(\ell_i + S_{\text{dir}}) + i^2 + 3i + 8$$

* **Classe assintótica:** $T(n) \in O(n^2)$.
* **Melhor caso ($i = 1$):** $T = 4n + 4 \in \Theta(n)$.
* **Pior caso (ex.: $m = i$ elementos mínimos `+/1#`, com $\ell_j = 4$ e $n = 5m + 1$):** $T = 5m^2 + 11m + 12 \in \Theta(n^2)$.
* **Exemplos:** `+/1#11` executa **28 passos**; `+1/11#-11/1#+/1#111` executa **96 passos**.
