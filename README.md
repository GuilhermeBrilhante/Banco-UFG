# 🏦 Banco UFG

Sistema bancário simulado desenvolvido em **C** como projeto acadêmico da **Universidade Federal de Goiás (UFG)**. O programa oferece uma experiência interativa via terminal com funcionalidades completas de gerenciamento financeiro.

---

## 📋 Sobre o Projeto

O **Banco UFG** é uma aplicação de console que simula operações bancárias básicas. O usuário cria uma conta com nome, usuário e senha, e após a autenticação, tem acesso a um menu principal com diversas funcionalidades financeiras.

O projeto foi desenvolvido com foco no aprendizado de conceitos fundamentais da linguagem C, como manipulação de strings, estruturas de controle, funções, recursão e uso de bibliotecas padrão.

---

## 🚀 Funcionalidades

### 🔐 Autenticação
- Criação de usuário com nome completo, nome de usuário e senha
- Login com validação de credenciais usando `strcmp`
- Número de conta gerado aleatoriamente

### 💰 Depósito
- Depósito com validação de número da conta
- Limite máximo de R$ 1.000,00 por depósito
- Geração de código de verificação aleatório
- Impressão de comprovante de depósito

### 💸 Saque
- Saque com validação de saldo disponível
- Verificação de valores positivos
- Impressão de comprovante de saque com código de verificação

### 📈 Investimentos
O módulo de investimentos oferece três modalidades:

1. **Investimento com Prazo** — Calcula o rendimento com base em período, montante inicial, aporte mensal, taxa de juros e inflação. Exibe o valor nominal e o valor real ajustado pela inflação.

2. **Investimento Sonhador** — Calcula quantos meses são necessários para atingir um valor desejado com base em aportes mensais e taxa de juros, com opção de cálculo de inflação.

3. **Investimento Genérico** — Projeção de longo prazo (até 100 anos) do saldo atual considerando uma taxa fixa de 8% ao ano.

### 💱 Conversor de Moedas
Casa de câmbio com suporte para **compra** e **venda** de 7 moedas:

| Moeda | Código | Cotação (R$) |
|-------|--------|-------------|
| Dólar Americano | USD | 5,03 |
| Euro | EUR | 5,28 |
| Iene Japonês | JPY | 0,33 |
| Libra Esterlina | GBP | 6,06 |
| Franco Suíço | CHF | 5,58 |
| Dólar Australiano | AUD | 3,16 |
| Dólar Canadense | CAD | 3,63 |

---

## 🛠️ Tecnologias e Bibliotecas

- **Linguagem:** C
- **Bibliotecas utilizadas:**
  - `stdio.h` — Entrada e saída padrão
  - `string.h` — Manipulação e comparação de strings
  - `stdlib.h` — Funções utilitárias (rand, exit, system)
  - `time.h` — Geração de sementes para números aleatórios

---

## 📦 Como Compilar e Executar

### Pré-requisitos
- Compilador GCC instalado
- Sistema operacional Linux/macOS (utiliza comandos `clear` e `sleep`)

### Compilação
```bash
gcc main.c -o banco -lm
```

### Execução
```bash
./banco
```

---

## 📁 Estrutura do Projeto

```
Banco-UFG/
├── main.c          # Código-fonte principal
└── README.md       # Documentação do projeto
```

---

## 🎓 Contexto Acadêmico

Este projeto foi desenvolvido como parte dos estudos em **Ciência da Computação** na **Universidade Federal de Goiás (UFG)**, abordando conceitos de:

- Programação estruturada em C
- Manipulação de strings com `fgets` e `strcmp`
- Uso de recursão (função `play`)
- Estruturas de repetição e controle (`do-while`, `switch-case`)
- Funções com retorno e passagem de parâmetros
- Cálculos financeiros (juros compostos, inflação)
- Geração de números aleatórios

---

## 📄 Licença

Este projeto é de uso acadêmico e educacional.

---

> Desenvolvido com 💙 na UFG — Goiânia, Brasil
