# Composição Automática de Gêmeos Digitais de Alto Nível (HLDTs) com IA e AST no Eclipse Ditto

Este repositório apresenta a implementação de um middleware inteligente para **modelagem e composição automática de Gêmeos Digitais de Alto Nível (*High-Level Digital Twins* — HLDTs)** a partir de **Gêmeos Digitais Simples (SDTs)** gerenciados na plataforma **Eclipse Ditto**.

O núcleo do projeto está concentrado no script [`hldt_definitivo_base_com_foco_com_atributos.py`](hldt_definitivo_base_com_foco_com_atributos.py), que combina um Modelo de Linguagem de Grande Porte (LLM — Google Gemini) para a **etapa cognitiva de modelagem** com um **motor local determinístico baseado em Árvore de Sintaxe Abstrata (AST)** para a **etapa operacional de cálculo e sincronização em tempo real**.

---

## 1. Motivação e Problema

Em ambientes ciberfísicos e de IoT (como chão de fábrica, monitoramento ocupacional ou edifícios inteligentes), é comum possuir múltiplos gêmeos digitais simples representando dispositivos ou sensores isolados (por exemplo, um sensor ambiental de uma sala e um wearable de um operador, ou várias máquinas industriais e tarifas de energia).

No entanto, decisões de alto nível raramente dependem de um único sensor isolado — elas exigem a **composição** de múltiplos gêmeos simples em um **Gêmeo Digital de Alto Nível (HLDT)** capaz de gerar métricas derivadas, indicadores compostos ou alertas situacionais.

Criar essas composições manualmente é custoso e pouco flexível. Por outro lado, usar um LLM diretamente a cada segundo para calcular leituras de sensores é inviável por questões de latência, custo computacional, limite de requisições e risco de imprecisão matemática.

### A Solução Proposta
Separar o ciclo de vida do Gêmeo Digital em **duas fases distintas**:
1. **Fase Cognitiva (Modelagem Única com IA):** O LLM recebe o estado atual e os metadados semânticos dos gêmeos simples + um **foco (objetivo)** definido pelo usuário, e projeta uma **Árvore de Sintaxe Abstrata (AST)** em JSON descrevendo exatamente quais sensores devem ser combinados e por meio de quais operações.
2. **Fase Operacional (Execução Local Determinística):** A partir da AST gerada, o programa entra em operação contínua **sem novas chamadas à IA**. A cada ciclo, ele coleta os dados atualizados dos gêmeos simples no Eclipse Ditto, executa a árvore de expressões localmente em Python e publica/atualiza o novo Gêmeo Digital de Alto Nível no Ditto.

---

## 2. Arquitetura e Processo de Composição

O diagrama abaixo ilustra o fluxo completo executado pelo [`hldt_definitivo_base_com_foco_com_atributos.py`](hldt_definitivo_base_com_foco_com_atributos.py):

```mermaid
flowchart LR
    subgraph Ditto["Eclipse Ditto (API REST v2)"]
        SDT["Gêmeos Simples (SDTs)\n• properties (leituras atuais)\n• attributes (descrições semânticas)"]
        HLDT["Novo Gêmeo Composto (HLDT_N)\n• properties (valores calculados)\n• attributes (metadados + AST)"]
    end

    SDT -->|"1. Coleta e Filtro\n(remove HLDTs antigos)"| EXT["Extração de Valores\ne Atributos Semânticos"]
    FOCO["Foco do Usuário\n(--foco)"] --> IA["2. Modelagem Cognitiva\n(Google Gemini API)"]
    EXT --> IA
    IA -->|"3. Retorna Contrato JSON"| AST["Árvore de Sintaxe\nAbstrata (AST)"]
    AST --> MOTOR["4. Motor AST Local\n(18 Funções Determinísticas)"]
    SDT -.->|"Leituras contínuas\n(sem IA)" .-> MOTOR
    MOTOR -->|"5. PUT /api/2/things"| HLDT
```

### Etapas Detalhadas do Processo

1. **Coleta e Filtragem de Gêmeos Simples (`fetch_data_from_ditto` e `filter_simple_twins`):**
   - O programa consulta a API REST v2 do Eclipse Ditto (`/api/2/things`).
   - Filtra automaticamente apenas os **gêmeos digitais simples**, descartando gêmeos compostos/complexos já existentes (`HLDT_*`).
   - Determina automaticamente o próximo identificador livre (ex.: `sensores:HLDT_1`, `sensores:HLDT_2`, ...).

2. **Extração de Telemetria e Metadados Semânticos (`extrair_valores_limpos` e `extrair_atributos_limpos`):**
   - Lê as propriedades escalares atuais de cada gêmeo simples em `features.environment.properties` (convertendo booleanos como `true`/`false` em `1.0`/`0.0` e descartando timestamps/nulos).
   - Lê também o bloco `attributes` de cada Thing, fornecendo à IA o significado semântico de cada variável (ex.: unidades, papel do sensor, contexto).

3. **Modelagem Orientada a Foco com IA (`analyze_with_cloud_ai`):**
   - Monta um prompt estruturado contendo:
     - O **Foco** fornecido pelo usuário (ex.: segurança do trabalho humano-ambiente ou custo operacional de fábrica);
     - A lista de gêmeos simples com seus valores e metadados;
     - O catálogo estrito das **18 funções permitidas** para construção da AST.
   - O modelo retorna um JSON estruturado (`hldt_config`) com a lista ordenada de `propriedades_virtuais`, onde cada propriedade possui `nome`, `categoria`, `descricao_semantica` e sua `expressao` em árvore (podendo referenciar tanto sensores físicos quanto propriedades virtuais calculadas anteriormente).

4. **Avaliação Determinística da AST (`construir_contexto`, `avaliar_expressao` e `executar_fusao`):**
   - O motor percorre recursivamente a árvore de cada propriedade virtual utilizando apenas as **18 funções nativas em Python**:
     - **Aritméticas:** `soma`, `subtracao`, `multiplicacao`, `divisao`
     - **Agregação:** `media`, `maximo`, `minimo`, `soma_agregada`, `ultimo_valor`
     - **Comparação:** `maior_que`, `menor_que`, `igual_a`
     - **Lógicas:** `e_logico`, `ou_logico`, `nao_logico`
     - **Decisão, Texto e Tempo:** `condicional`, `concatenar`, `tempo_atual`

5. **Publicação e Sincronização Contínua no Eclipse Ditto (`montar_payload_hldt` e `update_hldt`):**
   - Monta a Thing `sensores:HLDT_N` contendo:
     - `features.environment.properties`: os resultados calculados em tempo real;
     - `attributes.dicionario_metadados`: a documentação semântica de cada propriedade virtual gerada;
     - `attributes.hldt_config`: o contrato AST persistido para rastreabilidade e validação futura.
   - Envia um `PUT` para o Ditto e repete a coleta + recálculo local no intervalo configurado (`--intervalo`, padrão de 10 segundos).

---

## 3. Exemplo de Estrutura AST Gerada

Abaixo, um exemplo simplificado de uma propriedade virtual em formato AST gerada pela IA para compor o custo efetivo do kWh a partir de um gêmeo simples `sensores:custo_energia`:

```json
{
  "nome": "custo_kwh_total",
  "categoria": "Analitica",
  "descricao_semantica": "Valor efetivo do kWh incluindo a taxa extra da bandeira tarifária.",
  "expressao": {
    "funcao": "multiplicacao",
    "argumentos": [
      "sensores:custo_energia.valores.valor_kwh_energia",
      {
        "funcao": "soma",
        "argumentos": [
          1,
          {
            "funcao": "divisao",
            "argumentos": [
              "sensores:custo_energia.valores.bandeira",
              100
            ]
          }
        ]
      }
    ]
  }
}
```

---

## 4. Requisitos e Instalação

### Pré-requisitos
- **Python 3.10+**
- **Eclipse Ditto** em execução (por padrão em `http://127.0.0.1:8080`) com gêmeos simples cadastrados e policy configurada (`sensores:policy`).
- Uma chave de API do **Google Gemini** (Google AI Studio).

### Instalação das dependências
```bash
pip install google-genai python-dotenv requests
```

### Configuração de variáveis de ambiente (`.env`)
Crie um arquivo `.env` na mesma pasta do script (não envie sua chave real para o GitHub):

```env
API_KEY="SUA_CHAVE_API_GEMINI"
DITTO_URL="http://127.0.0.1:8080/api/2/things"
DITTO_USER="ditto"
DITTO_PASSWORD="ditto"
DITTO_POLICY="sensores:policy"
```

---

## 5. Como Executar

### 1. Execução contínua (modo middleware — padrão)
Modela o HLDT uma vez e atualiza os valores no Eclipse Ditto a cada 10 segundos:

```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --foco "Gêmeo digital Humano-ambiente com foco na segurança do trabalho. Gere indicações sobre a segurança."
```

### 2. Execução única publicando no Ditto (`--uma-vez --publicar`)
Realiza a modelagem, calcula os valores uma vez, publica o HLDT no Ditto e encerra (salvando também o JSON da AST localmente):

```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --foco "Gêmeo financeiro com base no foco no custo" \
  --uma-vez \
  --publicar \
  --salvar-ast ast_gerada.json
```

### 3. Reexecução offline ou sem nova chamada à IA (`--config`)
Permite reutilizar uma AST previamente salva para recalcular valores no Ditto ou sobre um snapshot JSON local (`--entrada`), sem consumir requisições da API do Gemini:

```bash
python3 hldt_definitivo_base_com_foco_com_atributos.py \
  --config ast_gerada.json \
  --uma-vez \
  --publicar
```

### Parâmetros Disponíveis

| Parâmetro | Descrição |
|---|---|
| `--foco TEXTO` | Objetivo que orienta a seleção de sensores e a modelagem da AST pela IA. |
| `--uma-vez` | Executa apenas um ciclo de cálculo e encerra o programa. |
| `--publicar` | Publica o HLDT no Eclipse Ditto mesmo quando usado com `--uma-vez`. |
| `--salvar-ast CAMINHO` | Salva o contrato JSON da AST gerada em arquivo local. |
| `--config CAMINHO` | Carrega uma AST JSON local já pronta (não faz chamada à IA). |
| `--entrada CAMINHO` | Lê um arquivo JSON local de Things em vez de consultar o Ditto via HTTP. |
| `--modelo NOME` | Define o modelo Gemini a ser utilizado (padrão: `gemini-2.5-flash`). |
| `--intervalo SEG` | Intervalo de atualização em segundos no modo contínuo (padrão: `10`). |

---

## 6. Tecnologias Utilizadas

- **Eclipse Ditto** — Plataforma open-source para gerenciamento de Gêmeos Digitais (Things, Policies e API REST v2).
- **Google Gemini API (`google-genai`)** — Motor cognitivo responsável pela interpretação semântica e síntese da AST.
- **Python 3** — Implementação do coletor, motor de avaliação determinística da AST e middleware de sincronização.
