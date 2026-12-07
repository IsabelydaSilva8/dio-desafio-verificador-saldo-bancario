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

## 🛠️ Conceitos Praticados
* Entrada e saída de dados (`input()` e `print()`)
* Estruturas condicionais (`if`, `else`)
* Laços de repetição (`for`)
* Controle de fluxo (`continue` e `break`)
* Manipulação de variáveis acumuladoras e booleanas (*flags*)
