<div align="center">

# 🔍 WebScraping: Casa dos Dados

**Robô em Python + Selenium que recebe uma lista de CNPJs e devolve um CSV com os dados cadastrais de cada empresa.**

[![CI](https://github.com/betolara1/WebScraping-Casa-dos-Dados/actions/workflows/ci.yml/badge.svg)](https://github.com/betolara1/WebScraping-Casa-dos-Dados/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium_4-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Montar uma lista de clientes pelo CNPJ significava abrir o portal [Casa dos Dados](https://casadosdados.com.br), buscar empresa por empresa e copiar nome, e-mail, telefone e endereço para uma planilha. Para centenas de CNPJs, isso tomava horas.

O script faz o trabalho sozinho: lê os CNPJs de `dados.csv`, abre cada página no Chrome com **Selenium**, extrai os campos e grava tudo em `clientes.csv`, pronto para importar num CRM.

---

## ✨ Funcionalidades

- Entrada em CSV (*slug* do portal: razão social + CNPJ).
- Navegador gerenciado pelo **WebDriver Manager**, sem baixar o ChromeDriver à mão.
- Extrai **razão social, nome fantasia, e-mail, telefone e endereço completo** (rua, número, complemento, bairro e cidade).
- Saída em `clientes.csv`, acrescentando a cada execução.
- Uma empresa com erro não para o lote.

---

## 🏗️ Como funciona

```mermaid
graph LR
    IN[dados.csv<br/>lista de CNPJs] --> S[main.py]
    S -->|Selenium + Chrome| W[casadosdados.com.br/solucao/cnpj/...]
    W -->|XPath| S
    S --> OUT[clientes.csv]
```

---

## 🛠️ Tecnologias

| | |
|---|---|
| Linguagem | Python 3 |
| Automação | Selenium 4 · WebDriver Manager |
| Testes / CI | Pytest · flake8 · GitHub Actions |
| Infra | Docker (ambiente de testes) |

---

## 🚀 Como executar

**Pré-requisitos:** Python 3.8+ e Google Chrome.

```bash
git clone https://github.com/betolara1/WebScraping-Casa-dos-Dados.git
cd WebScraping-Casa-dos-Dados
pip install -r requirements.txt
python main.py
```

**Entrada (`dados.csv`):** um *slug* por linha, no formato `RAZAO-SOCIAL-CNPJ`, como aparece na URL do portal.

---

## 🧪 Testes e CI

10 testes com **Pytest** sobre o formato do arquivo de entrada, a montagem da URL, a limpeza dos dados e a geração do CSV de saída (com arquivos temporários). O **GitHub Actions** roda flake8 e os testes a cada push.

```bash
pytest tests/ -v
# ou: docker build -t scraper . && docker run --rm scraper pytest tests/ -v
```

---

## 🗺️ O que eu faria diferente hoje

- [ ] Abrir o navegador **uma vez** (em modo *headless*) e reaproveitar para todos os CNPJs
- [ ] **Esperas explícitas** (`WebDriverWait`) e seletores mais estáveis que XPath absoluto
- [ ] Gravar com o módulo `csv` (cabeçalho e uma linha por empresa) e registrar os erros em vez de ignorá-los
- [ ] Receber o CNPJ puro, montar o *slug* automaticamente e respeitar um intervalo entre as consultas

> ⚖️ Uso educacional. Respeite os termos de uso do portal e a LGPD ao tratar os dados coletados.

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
