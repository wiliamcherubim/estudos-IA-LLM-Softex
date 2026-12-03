CASO TENHA MAIS DÚVIDAS APÓS LER ESSE ARQUIVO, ENTRE EM CONTATO PELO CHAT DO HBR!!

# Guia de Avaliação por Pares — Projeto P2 (LLM & RAG)

Este guia foi preparado para facilitar a revisão deste repositório tanto para colegas que desejam **auditar as evidências já geradas** quanto para quem deseja **executar os experimentos localmente**.

- **Vídeo Demonstrativo (Não listado):** [Assistir no YouTube](https://youtu.be/s87KqSb-d5U)
- **Domínio do Assistente:** Processo Seletivo HBR 02/2025 — Centro Integrado de Inteligência Artificial (CIIA)
- **Tags de Evolução:** `p2-basico`, `p2-intermediario`, `p2-avancado`

---

## Opção 1: Avaliação Rápida por Evidências (Sem precisar rodar código)

Caso você não tenha uma chave de API configurada ou prefira auditar os resultados diretamente pelo navegador no GitHub, todas as entregas exigidas pelo enunciado já estão versionadas na pasta `P2/`:

1. **Relatório Técnico Consolidado:** Consulte o arquivo `P2/RELATORIO_EXECUCAO.md` para ver a metodologia, os critérios da escala de avaliação (0 a 3), as tabelas comparativas (Sem RAG vs. Com RAG) e a análise crítica do uso de IDE Agêntica.
2. **Logs e Métricas Reais:** Inspecione os arquivos JSON gerados nas execuções para conferir entradas, respostas, latência (`time.perf_counter()`), consumo de tokens (`usage_metadata`) e notas atribuídas:
   - `P2/resultados_basico.json` (comparação `temperature=0.0` vs `0.9`)
   - `P2/logs_intermediario.json` (validação de entrada e simulação de falhas `C09` e `C10`)
   - `P2/resultados_avancado_rag.json` (pipeline RAG com embeddings e 3 repetições por caso)
3. **Base de Conhecimento (Corpus):** Verifique os 4 documentos fragmentados por seção em `P2/corpus/`.
4. **Demonstração em Vídeo:** Assista ao funcionamento completo e à análise dos resultados em [https://youtu.be](https://youtu.be).

---

## Opção 2: Reproduzindo os Testes Localmente (Passo a Passo)

Por boas práticas de segurança, o arquivo `.env` com a chave pessoal da API não é enviado ao GitHub. Para rodar o projeto na sua máquina, utilize o modelo `.env.example` com uma chave gratuita do Google AI Studio:

### Passo 1: Clonar o repositório

No terminal, clone o projeto e entre na pasta raiz:

```bash
git clone https://github.com
cd estudos-IA-LLM-Softex
```

### Passo 2: Criar e ativar o ambiente virtual (Recomendado)

```bash
python3 -m venv .venv
source .venv/bin/activate  # No Windows use: .venv\Scripts\activate
pip install -r requirements.txt
```

### Passo 3: Configurar sua chave de API (`.env`)

1. Gere uma chave gratuita em [Google AI Studio](https://google.com).
2. Crie o arquivo `.env` a partir do modelo `.env.example`:
   ```bash
   cp P2/.env.example .env
   ```
   _(Se o `.env.example` estiver na raiz, use `cp .env.example .env`)._
3. Abra o arquivo `.env` no VS Code e substitua o texto placeholder pela sua chave `GEMINI_API_KEY`.

### Passo 4: Executar os scripts em ordem de evolução

Rode cada nível a partir da raiz do repositório:

```bash
# 1. Nível Básico (Sem RAG - temperatura 0.0 vs 0.9)
python P2/experimento_basico.py

# 2. Nível Intermediário (Validação de entrada e tratamento de erros)
python P2/fluxo_intermediario.py

# 3. Nível Avançado (Pipeline RAG com gemini-embedding-001)
python P2/experimento_rag_avancado.py
```

> **Observação sobre cota gratuita (Rate Limit):** O script avançado já inclui pausas (`time.sleep(4.5)`) para respeitar o limite de 15 requisições por minuto (RPM) do plano gratuito da API do Gemini sem gerar erro `429 RESOURCE_EXHAUSTED`.
