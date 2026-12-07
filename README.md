# Robot Framework E-commerce Tests: Swag Labs

🇺🇸 [English](#english) · 🇧🇷 [Português](#português)

---

## English

Web UI test automation for the [Swag Labs](https://www.saucedemo.com) demo store, built with Robot Framework and SeleniumLibrary during my postgraduate program in Test Automation.

Scenarios are written in BDD style (Given / When / Then, in Portuguese), with locators kept in page files and reusable steps in resource files.

### Tech stack

| Area | Tools |
|---|---|
| Test framework | Robot Framework |
| Browser automation | SeleniumLibrary (Selenium WebDriver) |
| Test style | BDD (Gherkin-style keywords) |
| Design | Page Objects + reusable resource keywords |
| Evidence | Screenshot after each test, Robot HTML reports |

### Test coverage

**Login** (`testes/login.robot`)

| # | Scenario |
|---|---|
| 01 | Login with valid credentials |
| 02 | Login with invalid credentials (error message) |
| 03 | Login with empty username (error message) |
| 04 | Login with empty password (error message) |

**Shopping cart** (`testes/carrinho.robot`)

| # | Scenario |
|---|---|
| 01 | Add a product to the cart |
| 02 | Remove a product from the cart |
| 03 | Complete a purchase (cart, checkout, personal data, confirmation message) |

### Project structure

```
fixtures/index/     # Test data (username, password)
pages/              # Page Objects: locators for login and products
resource/
├── login/          # Login steps and suite setup/teardown
└── carrinho/       # Add, remove and checkout steps
testes/
├── login.robot     # Login test suite
├── carrinho.robot  # Shopping cart test suite
├── results_login/  # Execution results
└── results_carrinho/
```

### Running locally

Requirements: Python 3, Chrome and a matching ChromeDriver.

```bash
pip install robotframework robotframework-seleniumlibrary
robot -d testes/results_login testes/login.robot
robot -d testes/results_carrinho testes/carrinho.robot
```

### Reports

Robot Framework generates `report.html` and `log.html` for each run. Sample reports are included in the repository:

![Login report](<Report - Login.png .png>)
![Shopping cart report](<Report - Carrinho de Compras.png>)

---

## Português

Automação de testes de interface da loja de demonstração [Swag Labs](https://www.saucedemo.com), feita com Robot Framework e SeleniumLibrary durante minha pós-graduação em Automação de Testes.

Os cenários são escritos no estilo BDD (Dado / Quando / Então), com os localizadores nos arquivos de páginas e os passos reutilizáveis nos arquivos de resource.

### Tecnologias

| Área | Ferramentas |
|---|---|
| Framework de testes | Robot Framework |
| Automação do navegador | SeleniumLibrary (Selenium WebDriver) |
| Estilo dos testes | BDD (keywords no formato Gherkin) |
| Organização | Page Objects + keywords reutilizáveis em resources |
| Evidências | Screenshot ao final de cada teste e relatórios HTML do Robot |

### Cobertura

**Login** (`testes/login.robot`)

| # | Cenário |
|---|---|
| 01 | Login com credenciais válidas |
| 02 | Login com credenciais inválidas (mensagem de erro) |
| 03 | Login com username em branco (mensagem de erro) |
| 04 | Login com password em branco (mensagem de erro) |

**Carrinho de compras** (`testes/carrinho.robot`)

| # | Cenário |
|---|---|
| 01 | Adicionar um produto ao carrinho |
| 02 | Remover um produto do carrinho |
| 03 | Finalizar uma compra (carrinho, checkout, dados pessoais, mensagem de confirmação) |

### Estrutura

```
fixtures/index/     # Massa de dados (usuário e senha)
pages/              # Page Objects: localizadores de login e produtos
resource/
├── login/          # Passos de login e setup/teardown da suíte
└── carrinho/       # Passos de adicionar, remover e finalizar compra
testes/
├── login.robot     # Suíte de login
├── carrinho.robot  # Suíte do carrinho
├── results_login/  # Resultados das execuções
└── results_carrinho/
```

### Como executar

Requisitos: Python 3, Chrome e o ChromeDriver compatível.

```bash
pip install robotframework robotframework-seleniumlibrary
robot -d testes/results_login testes/login.robot
robot -d testes/results_carrinho testes/carrinho.robot
```

### Relatórios

O Robot Framework gera `report.html` e `log.html` a cada execução. Os prints dos relatórios estão no próprio repositório (imagens acima).
