<p align="center"><img src="assets/gavi/cover-pt.png" alt="GaviMask" width="100%"></p>

<h1 align="center">GaviMask</h1>
<p align="center"><b>Esconde CPF, cartão, senha e chaves em textos e logs antes de serem compartilhados.</b></p>

<div align="center">

[![CI](https://github.com/gavicode/GaviMask/actions/workflows/ci.yml/badge.svg)](https://github.com/gavicode/GaviMask/actions/workflows/ci.yml)
[![Documentação](https://img.shields.io/badge/docs-GitHub%20Pages-0A66C2.svg)](https://gavicode.github.io/GaviMask/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-0-brightgreen.svg)](pyproject.toml)
[![Licença: Apache-2.0](https://img.shields.io/badge/licen%C3%A7a-Apache_2.0-green.svg)](LICENSE)

</div>

<p align="center"><a href="README.md">English</a> · <b>Português</b></p>

<p align="center"><a href="https://gavicode.github.io/GaviMask/"><b>👉 Use agora no navegador, grátis</b></a></p>

## ▶ Veja funcionando

<img src="assets/gavi/demo.gif" alt="GaviMask cobrindo CPF, cartão e senha num registro de texto" width="100%">

<sub>Dados 100% fictícios</sub>

## Em 30 segundos

| | |
|---|---|
| **A dor** | Dados pessoais vazam em logs e textos colados em chamados e conversas. |
| **O que faz** | Lê o texto, encontra dados sensíveis e cobre automaticamente. Em prints, só aponta o que achou, sem alterar a imagem. |
| **O resultado** | O texto sai com os dados encontrados cobertos: o risco de vazamento (LGPD) é cortado na origem. |
| **Para quem é** | Equipes de suporte, desenvolvimento e compliance que trocam logs e registros. |

Procura **CPF, CNPJ, cartão de crédito, e-mail, telefone, senhas, chaves de API, tokens e IPs internos** em logs, arquivos e pull requests, e **mascara** no texto o que encontrar antes que isso saia da sua equipe. Funciona como comando, como biblioteca Python ou como etapa do CI.

🌐 **Documentação:** [https://gavicode.github.io/GaviMask/](https://gavicode.github.io/GaviMask/)

---

## Para que serve

Um dos jeitos mais comuns de vazar dado é o mais inocente: alguém cola um log num chamado ou sobe um arquivo de configuração no GitHub. Junto vão o CPF de um cliente, o IP de um servidor interno ou uma chave de API.

Esta ferramenta confere o texto **antes** de você compartilhar e cobre o que precisa ser escondido.

## O que você ganha

- **Vazamento barrado antes de acontecer:** dá para rodar no CI e reprovar o pull request que tenta subir uma senha ou um CPF.
- **Quase nenhum alarme falso:** CPF e CNPJ são validados pelo dígito verificador (módulo 11) e cartões pelo algoritmo de Luhn. Um número qualquer com 11 dígitos não é tratado como CPF.
- **O relatório também não vaza:** o resultado mostra só uma prévia mascarada (ex.: `529***25`), nunca o valor completo, então o log do próprio CI continua seguro.
- **Nada para instalar além do Python:** usa só a biblioteca padrão do Python 3.10+.

---

## Como funciona

```mermaid
flowchart LR
    Entrada["Arquivos, pastas, entrada padrão\nou print de tela"] --> Tipo{"Tipo de entrada"}
    Tipo -->|"Texto, log, diff"| Scanner["DLPScanner\nregras + módulo 11 / Luhn / IPs privados"]
    Tipo -->|"Imagem (PNG/JPG)"| Imagem["Leitura da imagem\nOCR local ou API de visão"]
    Imagem --> Scanner
    Scanner --> Saida["Relatório mascarado (tabela, JSON, Markdown)\nou, só para texto, o arquivo coberto"]
```

---

## Como usar

### Instalação

```bash
pip install .
```

*(Ou rode sem instalar: `PYTHONPATH=src python -m pii_guard ...`.)*

### Conferir arquivos, pastas ou o que vier por pipe

```bash
# Conferir uma pasta e falhar o CI se houver achado de gravidade média ou maior
pii-guard scan ./logs --fail-on medium --format markdown

# Conferir a saída de um comando antes de colar num chamado
git diff | pii-guard scan - --format table

# Gerar uma cópia do arquivo com os dados sensíveis mascarados
pii-guard redact app.log -o app.sanitized.log

# Conferir as linhas adicionadas de um pull request no GitHub (e, se quiser, comentar nele)
export GITHUB_TOKEN="<seu_token_github>"
pii-guard github-pr --repo gavicode/pii-screenshot-guard --pr 1 --format markdown --comment
```

Códigos de saída: `0` nada encontrado (abaixo do `--fail-on`), `1` achado com gravidade igual ou acima do `--fail-on`, `2` caminho inexistente ou arquivo que não pôde ser lido.

### Exemplo de resultado

```text
ALERT: 2 finding(s) detected across 1 target(s).
SEVERITY | RULE_ID                   | SOURCE:LINE        | MASKED_VALUE
---------+---------------------------+--------------------+----------------------
HIGH     | BR_CPF                    | ticket.log:1       | 529***25
MEDIUM   | INTERNAL_IPV4             | ticket.log:1       | 10.***3
```

As mensagens da ferramenta são em inglês.

---

## O que é detectado

| Regra | Categoria | Gravidade | Como é conferido |
| :--- | :--- | :--- | :--- |
| `PRIVATE_KEY_BLOCK` | Segredos | `CRITICAL` | Cabeçalho de chave privada PEM |
| `AWS_ACCESS_KEY` | Segredos | `CRITICAL` | Formato de chave `AKIA` / `ASIA` com 20 caracteres |
| `GITHUB_TOKEN` | Segredos | `CRITICAL` | `ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_`, `github_pat_` |
| `DB_CONNECTION_STRING` | Segredos | `CRITICAL` | Endereço de banco com `usuario:senha@servidor` |
| `JWT_TOKEN` | Segredos | `HIGH` | Estrutura JWT em 3 partes (base64url) |
| `GENERIC_SECRET_ASSIGNMENT` | Segredos | `HIGH` | `senha=...`, `api_key=...` (ignora valores de exemplo) |
| `CREDIT_CARD` | Cartão / dado pessoal | `HIGH` | Validado pelo algoritmo de Luhn |
| `BR_CPF` | Dado pessoal (LGPD) | `HIGH` | Validado pelo dígito verificador (módulo 11) |
| `US_SSN` | Dado pessoal (GDPR) | `HIGH` | Formato de SSN, descartando blocos inválidos |
| `BR_CNPJ` | Dado de empresa (LGPD) | `MEDIUM` | Validado pelo dígito verificador (módulo 11) |
| `INTERNAL_IPV4` | Infraestrutura | `MEDIUM` | Só faixas privadas (`10/8`, `172.16/12`, `192.168/16`) |
| `EMAIL_ADDRESS` | Dado pessoal | `LOW` | Padrão de e-mail |
| `BR_PHONE` | Dado pessoal (LGPD) | `LOW` | Padrão de telefone brasileiro |

---

## Prints de tela (opcional)

O GaviMask **não cobre nem altera imagens**. Pela biblioteca Python, ele lê o texto do print, passa pelas mesmas regras e lista o que achou, para você esconder antes de enviar:

```python
from pathlib import Path
from pii_guard.vision import TesseractOCRAnalyzer, GeminiVisionAnalyzer

# Opção A: 100% local, usando o Tesseract instalado na máquina
findings = TesseractOCRAnalyzer().analyze_image(Path("screenshot.png"))

# Opção B: API de visão (lê a chave da variável de ambiente GEMINI_API_KEY)
findings = GeminiVisionAnalyzer().analyze_image(Path("screenshot.png"))
```

Se o print não pode sair da sua rede, use a opção A.

---

## Com Docker

```bash
docker build -t pii-screenshot-guard .
docker run --rm -i pii-screenshot-guard scan - < sample.log
```

## Testes

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

---

## Licença

Apache License 2.0. Veja [LICENSE](LICENSE).
