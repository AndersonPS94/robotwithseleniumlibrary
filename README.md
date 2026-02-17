# 🤖 Robot Framework + SeleniumLibrary (BDD)

Projeto de automação de testes Web utilizando **Robot Framework**,
**SeleniumLibrary** e o padrão **BDD**, desenvolvido durante o curso da
Alura.

------------------------------------------------------------------------

## 📌 Sobre o projeto

Este repositório contém testes automatizados para aplicações Web
utilizando o **Robot Framework**, com foco em:

-   Estruturação de testes no padrão BDD (Behavior Driven Development)
-   Organização do código com boas práticas
-   Reutilização de keywords
-   Testes automatizados de interface Web
-   Separação entre testes, recursos e dados
-   Execução automatizada e geração de relatórios

O objetivo principal foi aplicar conceitos de automação de testes
modernos, simulando um cenário real de QA.

------------------------------------------------------------------------

## 🚀 Tecnologias e ferramentas utilizadas

-   Robot Framework\
-   Selenium\
-   Python\
-   BDD (Behavior Driven Development)\
-   Automação de testes Web

------------------------------------------------------------------------

## 📂 Estrutura do projeto

Exemplo de estrutura utilizada:

    robotwithseleniumlibrary/
    │
    ├── tests/
    │   ├── login.robot
    │   ├── cadastro.robot
    │
    ├── resources/
    │   ├── keywords.robot
    │   ├── variables.robot
    │
    ├── data/
    │   ├── dados_teste.yaml
    │
    └── README.md

### 🔹 Organização

-   **Tests:** Casos de teste escritos em BDD\
-   **Resources:** Keywords reutilizáveis\
-   **Data:** Dados de teste externos\
-   **Variáveis:** Centralização de configurações

------------------------------------------------------------------------

## 🧠 Conceitos aplicados

### ✔️ BDD (Behavior Driven Development)

Os testes foram escritos com foco no comportamento do usuário:

Exemplo:

    Dado que o usuário acessa a página de login
    Quando ele informa credenciais válidas
    Então deve acessar o sistema com sucesso

Esse modelo facilita a comunicação entre: - QA - Desenvolvedores -
Product Owners

------------------------------------------------------------------------

### ✔️ Keyword Driven

Os testes utilizam keywords customizadas para: - Reduzir duplicação -
Melhorar legibilidade - Aumentar manutenibilidade

------------------------------------------------------------------------

### ✔️ Page Object (adaptado para Robot)

Estrutura inspirada no Page Object Model: - Separação de locators -
Reutilização de componentes - Escalabilidade dos testes

------------------------------------------------------------------------

## ⚙️ Como executar o projeto

### 🔹 1. Pré-requisitos

-   Python 3.x instalado
-   Pip instalado

------------------------------------------------------------------------

### 🔹 2. Instalar dependências

``` bash
pip install robotframework
pip install robotframework-seleniumlibrary
```

Ou:

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

### 🔹 3. Executar os testes

``` bash
robot tests/
```

Ou executar um teste específico:

``` bash
robot tests/login.robot
```

------------------------------------------------------------------------

### 🔹 4. Executar em outro navegador

``` bash
robot --variable BROWSER:Chrome tests/
```

------------------------------------------------------------------------

## 📊 Relatórios gerados

Após a execução, são criados:

-   `report.html`
-   `log.html`

Esses arquivos permitem: - Analisar falhas - Validar evidências -
Visualizar resultados detalhados

------------------------------------------------------------------------

## 🎓 Certificação

Curso concluído na Alura com certificado.

------------------------------------------------------------------------

## 👨‍💻 Autor

**Anderson Santos**\
QA Automation \| Android Developer

-   GitHub: https://github.com/AndersonPS94
