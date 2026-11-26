# Guia de Execução do Projeto — Composição de Gêmeos Digitais (HLDT)

Este guia descreve passo a passo como configurar o ambiente, subir o **Eclipse Ditto**, popular os gêmeos digitais simples e executar o middleware [`hldt_definitivo_base_com_foco_com_atributos.py`](hldt_definitivo_base_com_foco_com_atributos.py).

---

## 1. Pré-requisitos

Certifique-se de ter instalado na sua máquina:
- **Python 3.10+**
- **Docker** e **Docker Compose** (necessários para rodar o Eclipse Ditto localmente)
- Uma **chave de API do Google Gemini** (gratuita em [aistudio.google.com](https://aistudio.google.com/))

---

## 2. Configurar o Ambiente Python

Entre na pasta do projeto e instale as dependências (recomenda-se usar um ambiente virtual `venv`):

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

---

## 3. Configurar a Chave de API (`.env`)

Copie o arquivo de exemplo `.env.example` para `.env` e coloque a sua chave da API Gemini:

```bash
cp .env.example .env
```

Abra o arquivo `.env` e preencha:

```env
API_KEY="COLE_SUA_CHAVE_GEMINI_AQUI"
DITTO_URL="http://127.0.0.1:8080/api/2/things"
DITTO_USER="ditto"
DITTO_PASSWORD="ditto"
DITTO_POLICY="sensores:policy"
```

> **Importante:** Nunca envie o arquivo `.env` com sua chave real para o GitHub (ele já está listado no `.gitignore`).

---

## 4. Subir o Eclipse Ditto (Docker)

Caso ainda não tenha uma instância do Eclipse Ditto rodando na porta `8080`, clone o repositório oficial do Eclipse Ditto (ou use a sua pasta local `ditto/deployment/docker`) e suba os containers:

```bash
# Se precisar baixar o Eclipse Ditto pela primeira vez:
git clone https://github.com/eclipse-ditto/ditto.git
cd ditto/deployment/docker
docker compose up -d
```

Aguarde de **30 a 60 segundos** para todos os microsserviços inicializarem. Você pode testar se o Ditto está no ar acessando `http://localhost:8080` no navegador ou rodando:

```bash
curl -u ditto:ditto http://localhost:8080/api/2/search/things
```

---

## 5. Carregar os Gêmeos Digitais Simples no Ditto

Esta pasta já inclui o utilitário [`gerenciar_gemeos_simples.py`](gerenciar_gemeos_simples.py) e o catálogo [`perfis_gemeos_simples.json`](perfis_gemeos_simples.json), que criam automaticamente a policy `sensores:policy` e inserem os gêmeos simples de exemplo no Ditto.

### Ver os cenários disponíveis:
```bash
python3 gerenciar_gemeos_simples.py listar-perfis
```

### Carregar o cenário de **Segurança do Trabalho (Humano-Ambiente)**:
*(Cria `sensores:ambiente`, `sensores:humano` e `sensores:human_smart_watch`)*
```bash
python3 gerenciar_gemeos_simples.py trocar --perfil seguranca_humano_ambiente --limpar-hldts
```

### OU carregar o cenário de **Custo Operacional de Fábrica**:
*(Cria `sensores:custo_energia`, `sensores:custo_operacional`, `sensores:machine1`, `sensores:machine2` e `sensores:machine3`)*
```bash
python3 gerenciar_gemeos_simples.py trocar --perfil custo_fabrica --limpar-hldts
```

### Conferir os gêmeos cadastrados no Ditto:
```bash
python3 gerenciar_gemeos_simples.py status
```

---

## 6. Executar o Middleware de Composição de HLDT

### Modo 1 — Execução única publicando no Ditto (`--uma-vez --publicar`)
Ideal para testar rapidamente e ver o Gêmeo Digital de Alto Nível criado no Ditto:

- **Para o cenário de Segurança do Trabalho:**
  ```bash
  python3 hldt_definitivo_base_com_foco_com_atributos.py \
    --foco "Gêmeo digital Humano-ambiente com foco na segurança do trabalho. Gere indicações sobre a segurança. Leve em conta os limites de temperatura de 17-35 graus, para o ruído de até 90 decibeis, para a luminosidade de 300 a 1000 lumens, e para a presença de gases, superior a 200 para o ambiente, para a segurança humana leve em conta os valores padrões" \
    --uma-vez \
    --publicar \
    --salvar-ast ast_seguranca.json
  ```

- **Para o cenário de Custo Operacional:**
  ```bash
  python3 hldt_definitivo_base_com_foco_com_atributos.py \
    --foco "Gêmeo financeiro com base no foco no custo" \
    --uma-vez \
    --publicar \
    --salvar-ast ast_custo.json
  ```

### Modo 2 — Execução contínua em tempo real (Middleware)
Modela a AST uma única vez com a IA e permanece rodando em loop (a cada 10 segundos por padrão), lendo as atualizações dos sensores simples no Ditto e recalculando o HLDT localmente **sem gastar novas requisições da IA**:

```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --foco "Gêmeo financeiro com base no foco no custo" \
  --intervalo 10
```
*(Pressione `Ctrl+C` para encerrar o loop).*

### Modo 3 — Teste Offline (sem precisar do Eclipse Ditto)
Se você quiser testar o programa sem subir o Docker do Eclipse Ditto, use o snapshot de exemplo incluído na pasta `exemplos/` via `--entrada`:

```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --entrada exemplos/snapshot_seguranca.json \
  --uma-vez \
  --salvar-ast ast_offline.json
```

### Modo 4 — Reutilizar uma AST já gerada (sem gastar cota da API Gemini)
```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --config ast_seguranca.json \
  --uma-vez \
  --publicar
```

---

## 7. Visualizar o Gêmeo Criado no Eclipse Ditto

Após executar com `--publicar` (ou no modo contínuo), consulte o resultado diretamente na API ou na interface web do Ditto:

- **Interface Web (Ditto Explorer UI):** `http://localhost:8080/ui/` (usuário `ditto`, senha `ditto`)
- **Via Terminal:**
  ```bash
  python3 gerenciar_gemeos_simples.py status
  # ou via curl:
  curl -u ditto:ditto http://localhost:8080/api/2/things/sensores:HLDT_1
  ```
