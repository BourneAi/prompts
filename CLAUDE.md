# CLAUDE.md — Guia para Assistentes de IA

## Visão Geral do Projeto

Este repositório é uma coleção curada de **prompts de engenharia e agentes de IA** para uso com ChatGPT, Claude e outros modelos de linguagem. Todo o conteúdo está em **Português Brasileiro**. O foco é educacional e prático, abrangendo vendas, pesquisa de mercado, análise de dados, revisão científica e análise de sentimento.

**Responsável:** Prof. Sandeco Macedo (Instituto Federal de Goiás) — vários prompts são creditados a ele.

---

## Estrutura do Repositório

```
prompts/
├── *.txt                          # Prompts individuais (numerados por tema)
├── *.pdf                          # Manuais e materiais complementares
├── feelingsGTP.py                 # Script Python de análise de sentimento (OpenAI API)
├── SUPERAGENTE DE PESQUISA/       # Sistema de agente de pesquisa de mercado
│   ├── INSTRUÇÕES.txt             # Instruções de uso
│   ├── PROMPT.txt                 # Prompt principal do agente
│   ├── pesquisador.txt            # Persona: pesquisador PhD em marketing
│   ├── analista.txt               # Persona: analista de dados PhD
│   └── *.csv                      # Dataset sintético (Campus Party Brasil)
├── WHATSAPP ANALISADOR/           # Sistema de análise de grupos do WhatsApp
│   ├── analisador.txt             # Persona: cientista de dados
│   ├── preprocess_agent.py        # Preprocessamento de dados WhatsApp (365 linhas)
│   ├── stopwords.txt              # Stopwords em português
│   └── stopwords_sem_acentos.txt  # Stopwords sem acentos
├── Manuais e Tutoriais/
│   └── ClaudeAI/                  # Tutorial de cadastro no Claude AI
│       ├── cadastroClaudeIA.md
│       └── *.jpg                  # Screenshots do tutorial
└── SUPER PROMPTS/
    └── readme.txt                 # Notas sobre prompts do canal
```

### Prompts Principais (arquivos .txt na raiz)

| Arquivo | Finalidade |
|---------|-----------|
| `01- DELIMITADOES.txt` | Template de sumarização com tags delimitadoras |
| `02 - AUTOGPT.txt` | Decomposição de tarefas em formato JSON |
| `03 - CONDICIONANTES.txt` | Guia de instruções condicionais |
| `11 - PROMPT MATRIX.txt` | Matriz avançada de engenharia de prompt |
| `11-MATRIX GPT-3.5.txt` | Variante otimizada para GPT-3.5 |
| `14 - CONSULTOR DE CARREIRAS.txt` | Persona de consultoria de carreira |
| `16 - PROMPT WAYNE.txt` | Variante de prompt Wayne |
| `17 - PROMPT EVOLUTIVO*.txt` | Prompt iterativo com 20 ciclos de refinamento |
| `18 - PROMPT INJECTION DETECT.txt` | Detecção de prompt injection |
| `19 - VENDEDOR 5.0.txt` | Sistema de negociação avançada (BATNA/ZOPA, SWOT) |
| `PEER REVIEW GPT.txt` | Revisão por pares científica |
| `PROMPT REVERSO.txt` | Geração de prompts a partir de imagens (DALL-E 3) |
| `REFLEXION.txt` | Sistema de loop ideação + análise |
| `SCIENTIST GPT.txt` | Persona de pesquisador científico |
| `Prompt Vagas de Tabalho.txt` | Busca de vagas de emprego |

---

## Padrões e Convenções

### Estrutura de Prompts

Os prompts seguem padrões consistentes:

1. **Tags XML-like** para seções: `<persona>`, `<idealizador>`, `<analisador>`, `<texto>`, `<requisicao>`, `<formato>`, `<loop>`
2. **Placeholders** com chaves: `{placeholder}` para conteúdo dinâmico
3. **Formato de saída** definido explicitamente em tags `<formato>`, frequentemente em JSON
4. **Workflows numerados** com passos sequenciais e lógica condicional
5. **Loops iterativos** com ciclos de refinamento (ex: 20 iterações no REFLEXION)
6. **Definição de persona** detalhada com experiência, habilidades e tom de comunicação

### Código Python

- Codificação **UTF-8** declarada explicitamente
- Comentários em **Português**
- Uso de **Pandas DataFrames** para organização de dados
- **Regex** para extração e limpeza de texto
- Bibliotecas: `openai`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `nltk`, `scipy`, `plotly`, `re`

### Nomenclatura de Arquivos

- Prompts numerados sequencialmente (`01-`, `02-`, etc.)
- Nomes em **MAIÚSCULAS** para sistemas principais
- Nomes descritivos em português
- Espaços permitidos em nomes de diretórios e arquivos

---

## Sistemas Especializados

### SUPERAGENTE DE PESQUISA

Sistema multi-agente para pesquisa de mercado com dois modos:
- **Criar pesquisa nova** — gera questionários com escalas Likert, perguntas abertas/fechadas
- **Analisar dados existentes** — processa CSV com análise estatística completa

Personas: `pesquisador.txt` (PhD Marketing) + `analista.txt` (PhD Ciência de Dados)

### WHATSAPP ANALISADOR

Pipeline de análise de grupos WhatsApp:
1. `preprocess_agent.py` preprocessa exportações do WhatsApp
2. Extrai timestamps, usuários, ações (entrou/saiu/removido)
3. Identifica usuários brasileiros pelo código +55
4. Processa emojis, links, remove stopwords
5. Gera 3 CSVs: ações, mensagens, usuários ativos

### VENDEDOR 5.0

Sistema de negociação avançada com:
- Persona de 30 anos de experiência em vendas
- Análise BATNA/ZOPA
- Perfil psicológico do comprador
- Análise SWOT
- Técnicas de persuasão ética

---

## Desenvolvimento

### Requisitos

- **Python 3.x** (para os scripts .py)
- Bibliotecas: `openai`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `nltk`, `scipy`, `plotly`, `requests`
- Chave da API OpenAI (via variável de ambiente, **nunca hardcoded**)

### Git

- Commits nomeados pelo sistema/prompt adicionado (ex: "Decifrador", "REFLEXION")
- Branch principal sem nome padronizado — verificar remote
- Sem `.gitignore` configurado

### Sem Build System

Este repositório não possui sistema de build, testes automatizados, linter ou CI/CD. Os arquivos são prompts de texto e scripts Python independentes.

---

## Alertas de Segurança

- `feelingsGTP.py` contém uma chave de API OpenAI hardcoded — **nunca commitar chaves de API**. Usar variáveis de ambiente (`os.getenv("OPENAI_API_KEY")`)
- Não há arquivo `.gitignore` — risco de commitar arquivos sensíveis acidentalmente

---

## Diretrizes para Assistentes de IA

1. **Idioma**: Todo conteúdo deve ser em Português Brasileiro
2. **Novos prompts**: Seguir o padrão de tags XML-like e numeração sequencial existente
3. **Código Python**: Manter comentários em português, usar UTF-8, seguir as bibliotecas já utilizadas
4. **Segurança**: Nunca incluir chaves de API ou credenciais em código
5. **Nomes de arquivo**: Usar nomes descritivos em português; numerar sequencialmente quando aplicável
6. **Atribuição**: Citar fontes e autores quando utilizar prompts de terceiros
7. **Personas**: Ao criar novos agentes, definir persona com formação, experiência e tom de comunicação
8. **Formato de saída**: Definir explicitamente o formato esperado (JSON, tabela, texto corrido)
