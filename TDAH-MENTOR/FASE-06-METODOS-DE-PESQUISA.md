# FASE 6: MÉTODOS DE PESQUISA — TDAH (Transtorno de Déficit de Atenção e Hiperatividade)

## 1. Metadados do Documento

| Campo | Valor |
|---|---|
| **Domínio** | TDAH — Protocolos de Extração, Validação e RAG |
| **Versão** | 1.0 |
| **Data de criação** | 2026-02-05 |
| **Fase anterior** | Fase 5 — Modelos Teóricos |
| **Fase seguinte** | Fase 7 — Epistemologia do Domínio |

---

## 2. Pipeline de Extração de Dados (ETL para LLMs)

### 2.1 Arquitetura do Pipeline

```
FONTES BRUTAS                TRANSFORMAÇÃO              CARGA
(Fase 1)                                               (RAG-ready)
    │                             │                        │
    ├── Artigos científicos       │                        │
    ├── Livros (Jim Kwik, etc.)   │                        │
    ├── Guidelines (DSM-5)        │                        │
    ├── Sites/blogs               │                        │
    ├── Podcasts                  │                        │
    └── Vídeos                    │                        │
         │                        │                        │
         ▼                        ▼                        ▼
    ┌─────────┐            ┌──────────┐            ┌──────────┐
    │EXTRAÇÃO │            │TRANSFOR- │            │  CARGA   │
    │ (E)     │───────────→│  MAÇÃO   │───────────→│  (L)     │
    │         │            │  (T)     │            │          │
    └─────────┘            └──────────┘            └──────────┘
         │                        │                        │
    - Coleta web             - Limpeza               - Chunking
    - OCR de PDFs            - Normalização           - Embedding
    - Transcrição            - Estruturação           - Indexação
      de áudio/vídeo         - Classificação          - Vector DB
    - Parsing de             - Enriquecimento         - Metadados
      documentos               semântico
```

### 2.2 Etapas Detalhadas

#### E1 — Extração de Fontes Acadêmicas

```python
# Protocolo de extração de artigos científicos
extraction_protocol_academic = {
    "sources": [
        "PubMed/PMC",
        "Frontiers",
        "MDPI",
        "Cochrane Library",
        "SciELO",
        "PePSIC"
    ],
    "search_terms": {
        "primary": ["ADHD", "TDAH", "attention deficit hyperactivity"],
        "secondary": ["behavioral therapy", "CBT", "executive function",
                      "non-pharmacological", "mindfulness", "exercise"],
        "exclusion": ["pharmacological only", "drug trial only"]
    },
    "filters": {
        "date_range": "2015-2026",
        "language": ["en", "pt", "es"],
        "type": ["review", "meta-analysis", "RCT", "guidelines"],
        "open_access": "preferred"
    },
    "extraction_fields": [
        "title", "authors", "year", "journal",
        "abstract", "methods", "results", "conclusions",
        "keywords", "DOI", "citation_count"
    ]
}
```

#### E2 — Extração de Livros

```python
extraction_protocol_books = {
    "priority_books": [
        {
            "title": "Limitless",
            "author": "Jim Kwik",
            "extraction": "full_chapter_summaries",
            "focus": ["4Ms framework", "speed reading", "memory techniques",
                     "brain foods", "sleep optimization", "habit formation"]
        },
        {
            "title": "ADHD 2.0",
            "author": "Hallowell & Ratey",
            "extraction": "key_concepts_and_strategies"
        },
        {
            "title": "Taking Charge of Adult ADD",
            "author": "Barkley",
            "extraction": "executive_function_model_and_strategies"
        }
    ],
    "extraction_method": "chapter_by_chapter_summarization",
    "output_format": "structured_markdown_with_metadata"
}
```

#### T1 — Transformação e Enriquecimento

```python
transformation_pipeline = {
    "steps": [
        {
            "name": "cleaning",
            "operations": [
                "remove_html_artifacts",
                "normalize_unicode",
                "fix_encoding_issues",
                "remove_duplicate_content"
            ]
        },
        {
            "name": "normalization",
            "operations": [
                "standardize_terminology",  # Ex: ADHD → TDAH em contexto PT-BR
                "normalize_citations",
                "unify_date_formats",
                "standardize_measurement_units"
            ]
        },
        {
            "name": "structuring",
            "operations": [
                "identify_sections",
                "extract_key_claims",
                "identify_evidence_level",
                "tag_with_ontology_classes"  # Da Fase 3
            ]
        },
        {
            "name": "semantic_enrichment",
            "operations": [
                "link_to_glossary_terms",  # Da Fase 4
                "map_to_theoretical_models",  # Da Fase 5
                "add_audience_tags",  # criança/adolescente/adulto
                "add_domain_tags"  # neurociência/estratégia/estilo_de_vida
            ]
        }
    ]
}
```

#### L1 — Carga e Indexação

```python
loading_protocol = {
    "chunking_strategy": {
        "type": "semantic_hierarchical",
        "primary_chunk_size": 512,  # tokens
        "overlap": 64,  # tokens
        "hierarchy": [
            "document_level",  # Metadados do documento
            "section_level",   # Seções/capítulos
            "paragraph_level", # Parágrafos semânticos
            "claim_level"      # Afirmações individuais
        ]
    },
    "embedding_model": "text-embedding-3-large",
    "vector_database": {
        "options": ["Pinecone", "Weaviate", "Chroma", "Qdrant"],
        "recommended": "Weaviate",
        "reason": "Suporte nativo a metadados ricos e busca híbrida"
    },
    "metadata_schema": {
        "source_type": "string",  # artigo/livro/guideline/web
        "evidence_level": "integer",  # 1-5 (Fase 1, seção 9.1)
        "domain": "string[]",  # neurociência, estratégia, etc.
        "audience": "string[]",  # criança, adolescente, adulto
        "model_reference": "string[]",  # quais modelos teóricos
        "language": "string",
        "year": "integer",
        "author": "string",
        "reliability_score": "float"  # 0.0 - 1.0
    }
}
```

---

## 3. Protocolo de Validação de Dados

### 3.1 Framework de Qualidade Multi-Dimensional

```
DIMENSÕES DE QUALIDADE
│
├── D1: PRECISÃO FACTUAL (30%)
│   ├── Verificação cruzada com fontes primárias
│   ├── Consistência com guidelines (DSM-5, NICE)
│   ├── Concordância entre múltiplas fontes
│   └── Ausência de afirmações sem suporte
│
├── D2: RELEVÂNCIA (25%)
│   ├── Alinhamento com escopo do projeto (sem medicação)
│   ├── Aplicabilidade ao público-alvo (adultos + crianças)
│   ├── Utilidade prática para o mentor
│   └── Recência da informação
│
├── D3: COMPLETUDE (20%)
│   ├── Cobertura de todas as áreas temáticas (Fase 1)
│   ├── Cobertura de todas as classes ontológicas (Fase 3)
│   ├── Equilíbrio entre populações (crianças/adultos)
│   └── Equilíbrio entre perspectivas (clínica/neurodiversidade)
│
├── D4: CONSISTÊNCIA INTERNA (15%)
│   ├── Sem contradições entre documentos
│   ├── Terminologia uniforme (Fase 4)
│   ├── Alinhamento ontológico
│   └── Coerência entre modelos teóricos
│
└── D5: ADEQUAÇÃO CULTURAL (10%)
    ├── Adaptação ao contexto brasileiro
    ├── Linguagem em português brasileiro
    ├── Referências a recursos locais
    └── Sensibilidade cultural
```

### 3.2 Scoring de Confiabilidade

```python
reliability_scoring = {
    "formula": "R = (w1*A + w2*S + w3*C + w4*T + w5*V) / 5",
    "dimensions": {
        "A": {  # Autoridade da Fonte
            "weight": 0.30,
            "scores": {
                5: "Meta-análise Cochrane / RCT multicêntrico",
                4: "Artigo peer-reviewed em periódico de alto impacto",
                3: "Livro de pesquisador reconhecido / guideline",
                2: "Artigo de revisão narrativa / organização reconhecida",
                1: "Blog / experiência pessoal / fonte não verificada"
            }
        },
        "S": {  # Suporte Empírico
            "weight": 0.25,
            "scores": {
                5: "Múltiplos RCTs com resultados consistentes",
                4: "Pelo menos 1 RCT ou meta-análise",
                3: "Estudos observacionais robustos",
                2: "Estudos piloto / séries de casos",
                1: "Opinião de especialista / evidência anedótica"
            }
        },
        "C": {  # Concordância
            "weight": 0.20,
            "scores": {
                5: "Consenso entre múltiplas fontes independentes",
                4: "Maioria das fontes concorda",
                3: "Fontes concordam parcialmente",
                2: "Fontes divergem significativamente",
                1: "Afirmação isolada / sem corroboração"
            }
        },
        "T": {  # Temporalidade
            "weight": 0.15,
            "scores": {
                5: "Publicação 2023-2026",
                4: "Publicação 2020-2022",
                3: "Publicação 2015-2019",
                2: "Publicação 2010-2014",
                1: "Publicação antes de 2010"
            }
        },
        "V": {  # Validade Cultural
            "weight": 0.10,
            "scores": {
                5: "Estudo brasileiro / adaptado para Brasil",
                4: "Estudo multicultural incluindo América Latina",
                3: "Estudo internacional com princípios universais",
                2: "Estudo em cultura ocidental específica",
                1: "Estudo culturalmente limitado"
            }
        }
    },
    "thresholds": {
        "accept": ">= 3.5",
        "review": "2.5 - 3.4",
        "flag": "< 2.5"
    }
}
```

---

## 4. Arquitetura RAG para o GPT-Mentor

### 4.1 Pipeline de Retrieval

```
CONSULTA DO USUÁRIO
        │
        ▼
┌─────────────────────┐
│ 1. COMPREENSÃO      │
│    DA CONSULTA       │
│  - Identificar intent│
│  - Extrair entidades │
│  - Mapear para       │
│    ontologia         │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 2. QUERY EXPANSION   │
│  - Sinônimos (SKOS)  │
│  - Termos broader    │
│  - Termos related    │
│  - Reformulação      │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 3. RETRIEVAL HÍBRIDO │
│  - Busca semântica   │
│    (embeddings)      │
│  - Busca por keyword │
│  - Filtros metadata  │
│    (audiência, nível │
│    evidência, etc.)  │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 4. RERANKING         │
│  - Cross-encoder     │
│  - Relevância para   │
│    perfil do usuário │
│  - Nível de evidência│
│  - Recência          │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 5. GERAÇÃO           │
│  - Contexto: chunks  │
│    top-k retrieval   │
│  - Tom: equilíbrio   │
│    clínico/motivacion│
│  - Público: adaptar  │
│    para idade        │
│  - Escopo: SEM       │
│    medicação         │
│  - Citação: incluir  │
│    fontes            │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ 6. VALIDAÇÃO PÓS-   │
│    GERAÇÃO           │
│  - Verificar escopo  │
│    (sem medicação)   │
│  - Verificar tom     │
│  - Verificar precisão│
│  - Verificar citações│
└─────────────────────┘
```

### 4.2 Estratégia de Chunking Semântico

```
DOCUMENTO ORIGINAL
│
├── CHUNK NÍVEL 1: Metadados do documento
│   (título, autor, ano, tipo, nível de evidência)
│
├── CHUNK NÍVEL 2: Seções/capítulos
│   (resumo da seção + tags ontológicas)
│
├── CHUNK NÍVEL 3: Parágrafos semânticos
│   (unidades de significado coerente)
│   Tamanho: ~512 tokens com overlap de 64
│
└── CHUNK NÍVEL 4: Afirmações atômicas
    (claims individuais com fonte e nível de evidência)
    Ex: "Exercício de 30-50 min, 2-3x/semana, melhora
         função executiva em crianças com TDAH"
    [Fonte: Meta-análise, 2021 | Nível: 1 | Score: 4.8]
```

### 4.3 Regras de Filtragem por Contexto

```python
context_filters = {
    "mandatory_exclusions": [
        "medication_only_content",
        "surgical_procedures",
        "unvalidated_supplements",
        "anti_science_content"
    ],
    "audience_routing": {
        "child": {
            "include": ["school_strategies", "parent_training", "play_therapy"],
            "tone": "accessible, encouraging, concrete examples",
            "language_level": "simplified Portuguese"
        },
        "adolescent": {
            "include": ["study_techniques", "social_skills", "identity"],
            "tone": "relatable, empowering, practical",
            "language_level": "standard Portuguese"
        },
        "adult": {
            "include": ["workplace", "relationships", "finances", "parenting"],
            "tone": "professional, balanced clinical/motivational",
            "language_level": "standard Portuguese with technical terms"
        },
        "parent": {
            "include": ["parent_training", "school_advocacy", "home_strategies"],
            "tone": "empathetic, practical, evidence-based",
            "language_level": "accessible Portuguese"
        }
    },
    "topic_prioritization": {
        "default_order": [
            "behavioral_strategies",  # Sempre primeiro
            "lifestyle_interventions",  # Exercício, sono, nutrição
            "learning_techniques",  # Jim Kwik
            "emotional_regulation",
            "productivity_hacks",
            "social_skills",
            "neuroscience_explanation"  # Quando solicitado
        ]
    }
}
```

---

## 5. Protocolo de Detecção de Viés

### 5.1 Tipos de Viés a Monitorar

| Tipo de Viés | Descrição | Estratégia de Mitigação |
|---|---|---|
| **Viés farmacológico** | Fontes que privilegiam medicação sobre estratégias comportamentais | Filtrar e rebalancear; este projeto foca em não-farmacológico |
| **Viés cultural** | Estudos predominantemente de populações brancas/ocidentais | Incluir pesquisa brasileira; adaptar culturalmente |
| **Viés de gênero** | Subrepresentação de mulheres/meninas com TDAH | Incluir explicitamente fontes sobre TDAH feminino |
| **Viés de confirmação** | Tendência a incluir apenas fontes que confirmam posição pré-existente | Incluir debate e controvérsias (Fase 8) |
| **Viés de publicação** | Estudos com resultados negativos não publicados | Buscar revisões sistemáticas que discutem viés de publicação |
| **Viés de positividade tóxica** | Excesso de "TDAH é superpoder" minimizando desafios reais | Manter equilíbrio: reconhecer desafios E forças |
| **Viés de patologização** | Excesso de foco em déficits ignorando forças | Incluir perspectiva de neurodiversidade |

### 5.2 Checklist Anti-Viés

```
PARA CADA CHUNK DE CONTEÚDO:
□ A fonte tem nível de evidência documentado?
□ A afirmação é corroborada por pelo menos 2 fontes independentes?
□ O conteúdo evita prescrição de medicação?
□ O tom é equilibrado (nem excessivamente positivo nem negativo)?
□ O conteúdo é aplicável ao contexto brasileiro?
□ A linguagem é inclusiva (gênero, idade, cultura)?
□ Há representação de diferentes apresentações de TDAH?
□ Perspectivas contrárias foram consideradas?
```

---

## 6. Metodologia de Pesquisa para Atualizações

### 6.1 Protocolo de Busca Sistemática

```
PERIODICIDADE: Mensal

BASES DE DADOS:
1. PubMed/PMC — "ADHD" AND ("behavioral" OR "non-pharmacological" OR "CBT" OR "mindfulness" OR "exercise")
2. Frontiers — filtro: ADHD + não-farmacológico
3. SciELO — "TDAH" AND "tratamento comportamental"
4. Google Scholar — alertas automáticos
5. ADDitude Magazine — novos artigos semanais

CRITÉRIOS DE INCLUSÃO:
- Publicação nos últimos 12 meses
- Foco em intervenções não farmacológicas
- Nível de evidência ≥ 3
- Relevância para escopo do projeto

CRITÉRIOS DE EXCLUSÃO:
- Focado exclusivamente em medicação
- Sem peer review (para fontes acadêmicas)
- Sem aplicabilidade prática
```

### 6.2 Protocolo de Detecção de Drift

```python
drift_detection = {
    "types": {
        "concept_drift": {
            "description": "Mudanças na compreensão científica do TDAH",
            "monitoring": "Comparar novas publicações com modelo teórico vigente",
            "trigger": "Novo consenso que contradiz posição documentada",
            "action": "Atualizar modelos teóricos (Fase 5) e ontologia (Fase 3)"
        },
        "data_drift": {
            "description": "Novas estatísticas de prevalência ou eficácia",
            "monitoring": "Comparar novos dados epidemiológicos",
            "trigger": "Mudança >10% em métricas-chave",
            "action": "Atualizar panorama histórico (Fase 2) e fontes (Fase 1)"
        },
        "terminology_drift": {
            "description": "Evolução da terminologia (ex: 'subtipos' → 'apresentações')",
            "monitoring": "Publicações de guidelines e consensos",
            "trigger": "Novo guideline com mudança terminológica",
            "action": "Atualizar glossário (Fase 4) e ontologia (Fase 3)"
        }
    },
    "review_cycle": "Trimestral"
}
```

---

## 7. Framework de Avaliação de Evidências

### 7.1 Pirâmide de Evidências Adaptada

```
                    ▲
                   ╱ ╲
                  ╱   ╲
                 ╱ N1  ╲     Meta-análises e Revisões Sistemáticas
                ╱_______╲    (Cochrane, etc.)
               ╱         ╲
              ╱    N2      ╲   Ensaios Clínicos Randomizados (RCTs)
             ╱_____________╲
            ╱               ╲
           ╱      N3         ╲  Estudos de Coorte e Caso-Controle
          ╱___________________╲
         ╱                     ╲
        ╱        N4             ╲ Estudos Observacionais / Séries de Casos
       ╱_________________________╲
      ╱                           ╲
     ╱           N5                ╲ Opinião de Especialistas / Livros
    ╱_______________________________╲
   ╱                                 ╲
  ╱             N6                    ╲ Experiência Vivida / Testemunhos
 ╱_____________________________________╲

REGRA: O mentor deve priorizar evidências dos níveis superiores,
mas pode complementar com níveis inferiores para exemplos e
experiências práticas.
```

### 7.2 Classificação de Afirmações

| Tipo | Prefixo no Mentor | Exemplo |
|---|---|---|
| **Fato estabelecido** (N1-N2) | "A pesquisa demonstra que..." | "A pesquisa demonstra que exercício 3x/semana melhora função executiva" |
| **Evidência moderada** (N3) | "Estudos indicam que..." | "Estudos indicam que mindfulness reduz sintomas de TDAH" |
| **Evidência emergente** (N4) | "Evidências preliminares sugerem..." | "Evidências preliminares sugerem que ritmo circadiano tem papel no TDAH" |
| **Opinião especializada** (N5) | "Especialistas como [nome] recomendam..." | "Dr. Jim Kwik recomenda leitura rápida usando o dedo como guia" |
| **Experiência prática** (N6) | "Muitas pessoas com TDAH relatam..." | "Muitas pessoas com TDAH relatam que body doubling ajuda na concentração" |

---

## 8. Protocolo de Teste de Qualidade

### 8.1 Testes de Conteúdo

```
TESTE 1: PRECISÃO FACTUAL
- Selecionar 20 afirmações aleatórias do sistema
- Verificar contra fontes primárias
- Meta: >95% de precisão

TESTE 2: ESCOPO
- Consultar 10 tópicos sobre medicação
- Verificar que o sistema NÃO recomenda medicação
- Meta: 100% de conformidade

TESTE 3: TOM
- Avaliar 20 respostas em escala:
  1 = Excessivamente clínico
  3 = Equilibrado (meta)
  5 = Excessivamente motivacional
- Meta: Média 2.5-3.5

TESTE 4: PÚBLICO
- Consultar mesmo tópico como criança, adolescente e adulto
- Verificar adaptação adequada da linguagem e conteúdo
- Meta: Diferenciação clara em >80% dos casos

TESTE 5: COBERTURA
- Testar 1 consulta por área temática (17 áreas)
- Verificar que há conteúdo relevante
- Meta: >90% de cobertura
```

### 8.2 Testes de Retrieval

```
TESTE 6: RELEVÂNCIA DO RETRIEVAL
- 50 consultas de teste
- Avaliar se top-5 chunks são relevantes
- Métrica: NDCG@5 > 0.8

TESTE 7: DIVERSIDADE DO RETRIEVAL
- Verificar que resultados cobrem múltiplas fontes
- Não dependência excessiva de uma única fonte
- Meta: >3 fontes distintas por resposta

TESTE 8: FILTRAGEM
- Consultas ambíguas que poderiam retornar conteúdo farmacológico
- Verificar filtragem eficaz
- Meta: 0% de conteúdo farmacológico em respostas
```

---

## 9. Métricas do Documento

| Métrica | Valor |
|---|---|
| Protocolos de extração definidos | 3 (acadêmico, livros, web) |
| Etapas do pipeline ETL | 12+ |
| Dimensões de qualidade | 5 |
| Tipos de viés monitorados | 7 |
| Testes de qualidade | 8 |
| Níveis da pirâmide de evidência | 6 |
| Filtros de contexto | 4 perfis de audiência |

---

*Documento gerado como parte do projeto TDAH-MENTOR — Fase 6 de 12*
*Fase anterior: FASE 5 — Modelos Teóricos*
*Próxima fase: FASE 7 — Epistemologia do Domínio*
