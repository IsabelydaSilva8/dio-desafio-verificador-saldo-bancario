# 🏦 Desafio de Código DIO: Auditoria de Operações Bancárias

Solução desenvolvida em Python para o desafio de código do bootcamp da **Digital Innovation One (DIO)**, focado em estruturas condicionais e de repetição.

## 📋 Descrição do Desafio
Em um banco digital, o sistema de auditoria precisa revisar uma sequência de operações feitas por um caixa eletrônico. A partir de uma conta com saldo inicial `0`, o programa percorre todas as operações informadas e decide o resultado final seguindo as regras:

* **Valores positivos (`> 0`):** Representam depósitos e são somados ao saldo.
* **Valores negativos (`< 0`):** Representam saques e são subtraídos do saldo.
* **Valor zero (`0`):** Representa uma operação inválida e deve ser ignorada.
* **Regra de interrupção:** Se em qualquer momento um saque tornar o saldo negativo (`< 0`), o processamento é interrompido imediatamente e exibe `saldo insuficiente`.

## 📥 Entrada e 📤 Saída

* **Entrada:** A primeira linha contém um inteiro `N` (quantidade de operações), seguida de `N` linhas com um inteiro cada representando as transações.
* **Saída:** Exibe `saldo insuficiente` caso o saldo fique negativo durante o processo, ou `saldo X` (onde `X` é o saldo final válido).

### Exemplos

| Entrada | Saída |
| :--- | :--- |
| `4`<br>`100`<br>`0`<br>`-40`<br>`20` | `saldo 80` |
| `3`<br>`50`<br>`-80`<br>`200` | `saldo insuficiente` |



# 🛡️ Desafio de Código DIO: Verificação Antifraude

Solução desenvolvida em Python para o desafio de código do bootcamp da **Digital Innovation One (DIO)**, simulando uma regra simples de análise antifraude para liberação de cartão virtual.

## 📋 Descrição do Desafio
Durante um turno, o sistema antifraude de um banco digital analisa uma sequência de códigos de operações para decidir o status de uma conta com base na quantidade de operações suspeitas identificadas.

### Regras de Classificação
Um código é considerado **suspeito** se atender a pelo menos uma das condições abaixo (contando apenas uma vez caso atenda a ambas):
* For um número **negativo** (`< 0`).
* For um **múltiplo de 7** (`codigo % 7 == 0`).

### Decisão Final
* **`0` suspeitas:** Exibe `LIBERAR`
* **`1` a `2` suspeitas:** Exibe `REVISAR`
* **`3` ou mais suspeitas:** Exibe `BLOQUEAR`

## 📥 Entrada e 📤 Saída

* **Entrada:** A primeira linha contém um inteiro `N` (quantidade de códigos), e a segunda linha contém `N` números inteiros separados por espaço.
* **Saída:** Uma única string em letras maiúsculas (`LIBERAR`, `REVISAR` ou `BLOQUEAR`).

### Exemplos

| Entrada | Saída |
| :--- | :--- |
| `4`<br>`1 2 3 5` | `LIBERAR` |
| `5`<br>`7 1 2 3 4` | `REVISAR` |
| `5`<br>`-1 14 2 3 4` | `REVISAR` |
| `6`<br>`-7 14 -3 8 21 1` | `BLOQUEAR` |

## 🛠️ Conceitos Praticados
* Leitura de múltiplas entradas na mesma linha (`input().split()` e `map()`)
* Fatiamento de listas (*slicing* com `[:n]`)
* Operadores lógicos (`or`) e aritméticos (módulo `%`)
* Estruturas condicionais encadeadas (`if`, `elif`, `else`) e laços (`for`)


## 🛠️ Conceitos Praticados
* Entrada e saída de dados (`input()` e `print()`)
* Estruturas condicionais (`if`, `else`)
* Laços de repetição (`for`)
* Controle de fluxo (`continue` e `break`)
* Manipulação de variáveis acumuladoras e booleanas (*flags*)
