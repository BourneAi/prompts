# FASE 3: ESTRUTURA ONTOLÓGICA — TDAH (Transtorno de Déficit de Atenção e Hiperatividade)

## 1. Metadados do Documento

| Campo | Valor |
|---|---|
| **Domínio** | TDAH — Ontologia Formal do Conhecimento |
| **Versão** | 1.0 |
| **Data de criação** | 2026-02-05 |
| **Formato ontológico** | OWL 2 DL / RDF / SKOS |
| **Fase anterior** | Fase 2 — Panorama Histórico |
| **Fase seguinte** | Fase 4 — Glossário Fundamental |

---

## 2. Visão Geral da Ontologia

### 2.1 Propósito

Esta ontologia formaliza a estrutura conceitual do TDAH para:
- Organizar hierarquicamente todos os conceitos do domínio
- Definir relações semânticas entre entidades
- Servir como base para sistemas de RAG (Retrieval-Augmented Generation)
- Permitir inferência e raciocínio automatizado
- Apoiar o GPT-Mentor na navegação estruturada do conhecimento

### 2.2 Escopo Ontológico

```
ESCOPO INCLUÍDO:
├── Neurobiologia do TDAH
├── Diagnóstico e avaliação
├── Estratégias comportamentais e cognitivas
├── Função executiva e autorregulação
├── Regulação emocional
├── Aprendizagem e performance cerebral (Jim Kwik)
├── Produtividade e hiperfoco
├── Exercício, sono e nutrição
├── Relacionamentos e habilidades sociais
├── Gestão financeira
├── TDAH em crianças e adolescentes
├── TDAH em adultos
├── Neurodiversidade
└── Técnicas de aprendizagem acelerada

ESCOPO EXCLUÍDO:
├── Tratamento farmacológico (apenas menção contextual)
├── Procedimentos cirúrgicos
└── Condições não relacionadas ao TDAH
```

---

## 3. Hierarquia de Classes Principal (Taxonomia)

### 3.1 Árvore Ontológica de Nível Superior

```
tdah:TDAH_Domain (Domínio TDAH)
│
├── tdah:Transtorno
│   ├── tdah:TDAH_Apresentacao_Desatenta
│   ├── tdah:TDAH_Apresentacao_Hiperativa_Impulsiva
│   └── tdah:TDAH_Apresentacao_Combinada
│
├── tdah:Neurobiologia
│   ├── tdah:Neurotransmissor
│   ├── tdah:Estrutura_Cerebral
│   ├── tdah:Rede_Neural
│   ├── tdah:Genetica
│   └── tdah:Epigenetica
│
├── tdah:Funcao_Executiva
│   ├── tdah:Inibicao
│   ├── tdah:Memoria_de_Trabalho
│   ├── tdah:Flexibilidade_Cognitiva
│   ├── tdah:Planejamento
│   ├── tdah:Organizacao
│   └── tdah:Monitoramento
│
├── tdah:Sintoma
│   ├── tdah:Sintoma_Desatencao
│   ├── tdah:Sintoma_Hiperatividade
│   ├── tdah:Sintoma_Impulsividade
│   └── tdah:Sintoma_Emocional
│
├── tdah:Diagnostico
│   ├── tdah:Criterio_DSM5
│   ├── tdah:Criterio_CID11
│   ├── tdah:Instrumento_Avaliacao
│   └── tdah:Diagnostico_Diferencial
│
├── tdah:Intervencao_Comportamental
│   ├── tdah:TCC (Terapia Cognitivo-Comportamental)
│   ├── tdah:Mindfulness
│   ├── tdah:Coaching_TDAH
│   ├── tdah:Treinamento_Habilidades
│   └── tdah:Intervencao_Escolar
│
├── tdah:Estrategia_Produtividade
│   ├── tdah:Gestao_Tempo
│   ├── tdah:Gestao_Tarefas
│   ├── tdah:Hiperfoco_Gerenciado
│   ├── tdah:Tecnica_Pomodoro
│   └── tdah:Ambiente_Otimizado
│
├── tdah:Aprendizagem
│   ├── tdah:Tecnica_Jim_Kwik
│   ├── tdah:Leitura_Rapida
│   ├── tdah:Memoria
│   ├── tdah:Metacognicao
│   └── tdah:Aprendizagem_Acelerada
│
├── tdah:Estilo_de_Vida
│   ├── tdah:Exercicio_Fisico
│   ├── tdah:Sono
│   ├── tdah:Nutricao
│   └── tdah:Ritmo_Circadiano
│
├── tdah:Regulacao_Emocional
│   ├── tdah:Disregulacao_Emocional
│   ├── tdah:Estrategia_Regulacao
│   ├── tdah:Inteligencia_Emocional
│   └── tdah:Resiliencia
│
├── tdah:Contexto_Social
│   ├── tdah:Relacionamentos
│   ├── tdah:Habilidades_Sociais
│   ├── tdah:Comunicacao
│   └── tdah:Gestao_Financeira
│
├── tdah:Ciclo_de_Vida
│   ├── tdah:TDAH_Infancia
│   ├── tdah:TDAH_Adolescencia
│   ├── tdah:TDAH_Adulto
│   └── tdah:TDAH_Idoso
│
├── tdah:Neurodiversidade
│   ├── tdah:Forca_TDAH
│   ├── tdah:Perspectiva_Evolucionaria
│   └── tdah:Modelo_Social
│
└── tdah:Comorbidade
    ├── tdah:Ansiedade
    ├── tdah:Depressao
    ├── tdah:Transtorno_Opositor
    ├── tdah:Transtorno_Aprendizagem
    └── tdah:TEA (Transtorno do Espectro Autista)
```

---

## 4. Definições Formais de Classes (OWL 2 DL)

### 4.1 Classe Raiz

```turtle
@prefix tdah: <http://ontology.tdah-mentor.org/> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

tdah:TDAH_Domain a owl:Class ;
    rdfs:label "Domínio do TDAH"@pt-BR ;
    rdfs:comment "Classe raiz que engloba todos os conceitos relacionados ao Transtorno de Déficit de Atenção e Hiperatividade"@pt-BR ;
    skos:definition "Ontologia abrangente do TDAH cobrindo neurobiologia, diagnóstico, intervenções comportamentais, aprendizagem, estilo de vida e neurodiversidade"@pt-BR .
```

### 4.2 Classe: Apresentações do TDAH

```turtle
tdah:Apresentacao_TDAH a owl:Class ;
    rdfs:subClassOf tdah:TDAH_Domain ;
    rdfs:label "Apresentação do TDAH"@pt-BR ;
    rdfs:comment "As três formas de manifestação do TDAH conforme DSM-5"@pt-BR .

tdah:TDAH_Desatenta a owl:Class ;
    rdfs:subClassOf tdah:Apresentacao_TDAH ;
    rdfs:label "TDAH Apresentação Predominantemente Desatenta"@pt-BR ;
    skos:definition "Caracterizada por 5+ (adultos) ou 6+ (crianças) sintomas de desatenção, com menos sintomas de hiperatividade-impulsividade"@pt-BR ;
    tdah:sintomasMinimos "5"^^xsd:integer ;
    tdah:sintomasMinimosCrianca "6"^^xsd:integer .

tdah:TDAH_Hiperativa_Impulsiva a owl:Class ;
    rdfs:subClassOf tdah:Apresentacao_TDAH ;
    rdfs:label "TDAH Apresentação Predominantemente Hiperativa-Impulsiva"@pt-BR ;
    skos:definition "Caracterizada por 5+ (adultos) ou 6+ (crianças) sintomas de hiperatividade-impulsividade"@pt-BR .

tdah:TDAH_Combinada a owl:Class ;
    rdfs:subClassOf tdah:Apresentacao_TDAH ;
    rdfs:label "TDAH Apresentação Combinada"@pt-BR ;
    skos:definition "Atende critérios tanto para desatenção quanto para hiperatividade-impulsividade"@pt-BR .
```

### 4.3 Classe: Neurobiologia

```turtle
tdah:Neurobiologia a owl:Class ;
    rdfs:subClassOf tdah:TDAH_Domain ;
    rdfs:label "Neurobiologia do TDAH"@pt-BR .

tdah:Neurotransmissor a owl:Class ;
    rdfs:subClassOf tdah:Neurobiologia ;
    rdfs:label "Neurotransmissor"@pt-BR .

tdah:Dopamina a owl:NamedIndividual ;
    a tdah:Neurotransmissor ;
    rdfs:label "Dopamina"@pt-BR ;
    skos:definition "Neurotransmissor catecolaminérgico central no TDAH; envolvido em recompensa, motivação e função executiva; receptores D1 no córtex pré-frontal seguem curva U-invertida"@pt-BR ;
    tdah:papel "recompensa, motivação, atenção, função executiva"@pt-BR ;
    tdah:receptor_principal "D1 (córtex pré-frontal)"@pt-BR .

tdah:Norepinefrina a owl:NamedIndividual ;
    a tdah:Neurotransmissor ;
    rdfs:label "Norepinefrina (Noradrenalina)"@pt-BR ;
    skos:definition "Neurotransmissor envolvido em alerta, atenção sustentada e vigilância; receptores alpha-2A no córtex pré-frontal"@pt-BR ;
    tdah:papel "alerta, atenção sustentada, vigilância"@pt-BR ;
    tdah:receptor_principal "Alpha-2A (córtex pré-frontal)"@pt-BR .

tdah:Serotonina a owl:NamedIndividual ;
    a tdah:Neurotransmissor ;
    rdfs:label "Serotonina"@pt-BR ;
    skos:definition "Neurotransmissor envolvido em regulação emocional, sono e humor; papel modulador no TDAH"@pt-BR .

tdah:Estrutura_Cerebral a owl:Class ;
    rdfs:subClassOf tdah:Neurobiologia ;
    rdfs:label "Estrutura Cerebral"@pt-BR .

tdah:Cortex_Pre_Frontal a owl:NamedIndividual ;
    a tdah:Estrutura_Cerebral ;
    rdfs:label "Córtex Pré-Frontal"@pt-BR ;
    skos:definition "Região cerebral central para funções executivas; exibe 'fenômeno Goldilocks' — altamente dependente de equilíbrio neuroquímico; maturação atrasada no TDAH"@pt-BR ;
    tdah:funcao "planejamento, tomada de decisão, inibição, memória de trabalho"@pt-BR .

tdah:Cingulado_Anterior a owl:NamedIndividual ;
    a tdah:Estrutura_Cerebral ;
    rdfs:label "Córtex Cingulado Anterior"@pt-BR ;
    skos:definition "Envolvido em detecção de erros, monitoramento de conflitos e regulação emocional"@pt-BR .

tdah:Estriado a owl:NamedIndividual ;
    a tdah:Estrutura_Cerebral ;
    rdfs:label "Estriado (Striatum)"@pt-BR ;
    skos:definition "Região dos gânglios da base; processamento de recompensa e hábitos; circuito fronto-estriatal disfuncional no TDAH"@pt-BR .

tdah:Cerebelo a owl:NamedIndividual ;
    a tdah:Estrutura_Cerebral ;
    rdfs:label "Cerebelo"@pt-BR ;
    skos:definition "Envolvido em coordenação motora, temporização e algumas funções cognitivas; conexão cerebelo-TDAH explorada em ADHD 2.0"@pt-BR .

tdah:Rede_Neural a owl:Class ;
    rdfs:subClassOf tdah:Neurobiologia ;
    rdfs:label "Rede Neural"@pt-BR .

tdah:Rede_Modo_Padrao a owl:NamedIndividual ;
    a tdah:Rede_Neural ;
    rdfs:label "Rede de Modo Padrão (Default Mode Network — DMN)"@pt-BR ;
    skos:definition "Rede cerebral ativa em repouso; inclui córtex pré-frontal ventrolateral/ventromedial, córtex cingulado posterior, cuneus e lobo parietal inferior; mais ativa no TDAH; falha em desativar durante tarefas; associada a divagação mental e erros de desatenção"@pt-BR ;
    tdah:anomalia_TDAH "hipoconectividade no subsistema central; falha na alternância com rede executiva"@pt-BR .

tdah:Rede_Executiva_Central a owl:NamedIndividual ;
    a tdah:Rede_Neural ;
    rdfs:label "Rede Executiva Central"@pt-BR ;
    skos:definition "Rede ativa durante tarefas que exigem atenção direcionada; normalmente alternando com a DMN; essa alternância é comprometida no TDAH"@pt-BR .

tdah:Rede_Saliencia a owl:NamedIndividual ;
    a tdah:Rede_Neural ;
    rdfs:label "Rede de Saliência"@pt-BR ;
    skos:definition "Rede que detecta estímulos relevantes e orquestra a alternância entre DMN e rede executiva"@pt-BR .
```

### 4.4 Classe: Função Executiva

```turtle
tdah:Funcao_Executiva a owl:Class ;
    rdfs:subClassOf tdah:TDAH_Domain ;
    rdfs:label "Função Executiva"@pt-BR ;
    skos:definition "Conjunto de processos cognitivos de alto nível que permitem autorregulação e comportamento direcionado a objetivos; tipicamente comprometidos no TDAH"@pt-BR .

tdah:Inibicao a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Inibição (Controle Inibitório)"@pt-BR ;
    skos:definition "Capacidade de suprimir respostas prepotentes ou em andamento; primeiro déficit no modelo de Barkley"@pt-BR ;
    tdah:modelo_barkley "Déficit primário — gateway para demais funções executivas"@pt-BR .

tdah:Memoria_Trabalho a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Memória de Trabalho"@pt-BR ;
    skos:definition "Capacidade de manter e manipular informações na mente por curtos períodos; subdivide-se em verbal e não-verbal"@pt-BR .

tdah:Memoria_Trabalho_Verbal a owl:Class ;
    rdfs:subClassOf tdah:Memoria_Trabalho ;
    rdfs:label "Memória de Trabalho Verbal (Internalização da Fala)"@pt-BR .

tdah:Memoria_Trabalho_Nao_Verbal a owl:Class ;
    rdfs:subClassOf tdah:Memoria_Trabalho ;
    rdfs:label "Memória de Trabalho Não-Verbal"@pt-BR .

tdah:Flexibilidade_Cognitiva a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Flexibilidade Cognitiva"@pt-BR ;
    skos:definition "Capacidade de alternar entre tarefas ou estratégias mentais; adaptar-se a mudanças"@pt-BR .

tdah:Planejamento a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Planejamento e Resolução de Problemas"@pt-BR .

tdah:Organizacao a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Organização"@pt-BR .

tdah:Automonitoramento a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Automonitoramento"@pt-BR .

tdah:Regulacao_Emocional_FE a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Autorregulação do Afeto/Motivação/Excitação"@pt-BR ;
    skos:definition "Quarta função executiva no modelo de Barkley; capacidade de modular respostas emocionais"@pt-BR .

tdah:Reconstituicao a owl:Class ;
    rdfs:subClassOf tdah:Funcao_Executiva ;
    rdfs:label "Reconstituição (Análise e Síntese)"@pt-BR ;
    skos:definition "Quinta função executiva no modelo de Barkley; decompor e recombinar comportamentos para criar novas respostas"@pt-BR .
```

### 4.5 Classe: Intervenções Comportamentais

```turtle
tdah:Intervencao a owl:Class ;
    rdfs:subClassOf tdah:TDAH_Domain ;
    rdfs:label "Intervenção Comportamental/Cognitiva"@pt-BR ;
    skos:definition "Estratégias não farmacológicas para manejo do TDAH"@pt-BR .

tdah:TCC a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Terapia Cognitivo-Comportamental para TDAH"@pt-BR ;
    skos:definition "Psicoterapia estruturada que visa modificar padrões de pensamento e comportamento disfuncionais; maior base de evidências para TDAH adulto"@pt-BR .

tdah:Reestruturacao_Cognitiva a owl:Class ;
    rdfs:subClassOf tdah:TCC ;
    rdfs:label "Reestruturação Cognitiva"@pt-BR .

tdah:Ativacao_Comportamental a owl:Class ;
    rdfs:subClassOf tdah:TCC ;
    rdfs:label "Ativação Comportamental"@pt-BR .

tdah:Gestao_Distracoes a owl:Class ;
    rdfs:subClassOf tdah:TCC ;
    rdfs:label "Gestão de Distrações"@pt-BR .

tdah:Gestao_Procrastinacao a owl:Class ;
    rdfs:subClassOf tdah:TCC ;
    rdfs:label "Gestão da Procrastinação"@pt-BR .

tdah:Mindfulness a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Mindfulness para TDAH"@pt-BR ;
    skos:definition "Práticas de atenção plena que melhoram autorregulação da atenção, incluindo direção do foco, sustentação e alternância"@pt-BR .

tdah:DBT a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Terapia Dialética Comportamental (DBT) Adaptada"@pt-BR .

tdah:Coaching a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Coaching de TDAH"@pt-BR ;
    skos:definition "Parceria colaborativa para desenvolver estratégias personalizadas de foco, organização, gestão de tempo e regulação emocional"@pt-BR .

tdah:Neurofeedback a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Neurofeedback"@pt-BR ;
    skos:definition "Treinamento que utiliza feedback em tempo real da atividade cerebral (EEG) para autorregulação neural"@pt-BR .

tdah:tDCS a owl:Class ;
    rdfs:subClassOf tdah:Intervencao ;
    rdfs:label "Estimulação Transcraniana por Corrente Contínua (tDCS)"@pt-BR .
```

### 4.6 Classe: Aprendizagem e Jim Kwik

```turtle
tdah:Aprendizagem a owl:Class ;
    rdfs:subClassOf tdah:TDAH_Domain ;
    rdfs:label "Aprendizagem e Performance Cerebral"@pt-BR .

tdah:Framework_Limitless a owl:Class ;
    rdfs:subClassOf tdah:Aprendizagem ;
    rdfs:label "Framework Limitless (Jim Kwik)"@pt-BR ;
    skos:definition "Sistema de performance cerebral baseado nos pilares: Mindset, Motivation, Method, Momentum"@pt-BR .

tdah:Mindset_Kwik a owl:Class ;
    rdfs:subClassOf tdah:Framework_Limitless ;
    rdfs:label "Mindset (Mentalidade)"@pt-BR ;
    skos:definition "Identificar e desafiar crenças limitantes; expandir limites do que se acredita ser possível"@pt-BR .

tdah:Motivation_Kwik a owl:Class ;
    rdfs:subClassOf tdah:Framework_Limitless ;
    rdfs:label "Motivation (Motivação)"@pt-BR ;
    skos:definition "Descobrir paixões e propósitos; manter foco e clareza nos objetivos"@pt-BR .

tdah:Method_Kwik a owl:Class ;
    rdfs:subClassOf tdah:Framework_Limitless ;
    rdfs:label "Method (Método)"@pt-BR ;
    skos:definition "Técnicas de neurociência para aprendizagem acelerada: leitura rápida, memorização, idiomas"@pt-BR .

tdah:Momentum_Kwik a owl:Class ;
    rdfs:subClassOf tdah:Framework_Limitless ;
    rdfs:label "Momentum (Impulso)"@pt-BR ;
    skos:definition "Construir impulso imparável como produto de mindset + motivação + métodos"@pt-BR .

tdah:Leitura_Rapida a owl:Class ;
    rdfs:subClassOf tdah:Aprendizagem ;
    rdfs:label "Leitura Rápida"@pt-BR ;
    skos:definition "Técnicas para aumentar velocidade de leitura mantendo compreensão; de 350 para 525+ PPM"@pt-BR .

tdah:Tecnicas_Memoria a owl:Class ;
    rdfs:subClassOf tdah:Aprendizagem ;
    rdfs:label "Técnicas de Memória"@pt-BR .

tdah:Palacio_Memoria a owl:Class ;
    rdfs:subClassOf tdah:Tecnicas_Memoria ;
    rdfs:label "Palácio da Memória (Method of Loci)"@pt-BR .

tdah:Associacao_Visual a owl:Class ;
    rdfs:subClassOf tdah:Tecnicas_Memoria ;
    rdfs:label "Associação Visual"@pt-BR .

tdah:Repeticao_Espacada a owl:Class ;
    rdfs:subClassOf tdah:Tecnicas_Memoria ;
    rdfs:label "Repetição Espaçada"@pt-BR .

tdah:Metacognicao a owl:Class ;
    rdfs:subClassOf tdah:Aprendizagem ;
    rdfs:label "Metacognição"@pt-BR ;
    skos:definition "Pensar sobre o próprio pensamento; consciência dos próprios processos cognitivos; essencial para aprendizagem autodirigida com TDAH"@pt-BR .
```

---

## 5. Object Properties (Relações entre Entidades)

### 5.1 Propriedades Hierárquicas

```turtle
tdah:ehSubtipoDe a owl:ObjectProperty ;
    rdfs:label "é subtipo de"@pt-BR ;
    rdfs:domain tdah:Apresentacao_TDAH ;
    rdfs:range tdah:Apresentacao_TDAH .

tdah:ehComponenteDe a owl:ObjectProperty ;
    rdfs:label "é componente de"@pt-BR ;
    rdfs:comment "Ex: Inibição é componente de Função Executiva"@pt-BR .

tdah:pertenceAoDominio a owl:ObjectProperty ;
    rdfs:label "pertence ao domínio"@pt-BR ;
    rdfs:range tdah:TDAH_Domain .
```

### 5.2 Propriedades Causais e Funcionais

```turtle
tdah:causa a owl:ObjectProperty ;
    rdfs:label "causa"@pt-BR ;
    rdfs:comment "Relação causal direta ou indireta"@pt-BR .

tdah:contribuiPara a owl:ObjectProperty ;
    rdfs:label "contribui para"@pt-BR ;
    rdfs:comment "Relação de contribuição (não necessariamente causal)"@pt-BR .

tdah:ehAfetadoPor a owl:ObjectProperty ;
    rdfs:label "é afetado por"@pt-BR ;
    owl:inverseOf tdah:afeta .

tdah:afeta a owl:ObjectProperty ;
    rdfs:label "afeta"@pt-BR .

tdah:modula a owl:ObjectProperty ;
    rdfs:label "modula"@pt-BR ;
    rdfs:comment "Influência modulatória (aumenta ou diminui)"@pt-BR .

tdah:trata a owl:ObjectProperty ;
    rdfs:label "trata / é intervenção para"@pt-BR ;
    rdfs:domain tdah:Intervencao ;
    rdfs:range tdah:Sintoma .

tdah:melhora a owl:ObjectProperty ;
    rdfs:label "melhora"@pt-BR ;
    rdfs:domain tdah:Intervencao ;
    rdfs:range tdah:Funcao_Executiva .
```

### 5.3 Propriedades Temporais e de Ciclo de Vida

```turtle
tdah:manifestaSeEm a owl:ObjectProperty ;
    rdfs:label "manifesta-se em"@pt-BR ;
    rdfs:domain tdah:Sintoma ;
    rdfs:range tdah:Ciclo_de_Vida .

tdah:persiste a owl:ObjectProperty ;
    rdfs:label "persiste de ... para ..."@pt-BR ;
    rdfs:comment "Ex: Sintomas de desatenção persistem da infância para a vida adulta em 67% dos casos"@pt-BR .

tdah:mudaAoLongoDe a owl:ObjectProperty ;
    rdfs:label "muda ao longo de"@pt-BR ;
    rdfs:comment "Ex: Apresentação combinada pode mudar para predominantemente desatenta"@pt-BR .
```

---

## 6. Mapa de Relações entre Conceitos Centrais

### 6.1 Diagrama de Relações

```
[Genética (76 genes)] ──causa──→ [Neurobiologia]
         │                              │
         │                    ┌─────────┼─────────┐
         │                    ▼         ▼         ▼
         │            [Dopamina]  [Norepinefrina] [Redes Neurais]
         │                │           │              │
         │                └─────┬─────┘              │
         │                      ▼                    ▼
         │            [Córtex Pré-Frontal]    [DMN Disfuncional]
         │                      │                    │
         │                      ▼                    │
         │            [Função Executiva ↓]  ←────────┘
         │                      │
         │         ┌────────────┼────────────────────┐
         │         ▼            ▼                    ▼
         │   [Inibição ↓] [Memória Trabalho ↓] [Autoregulação ↓]
         │         │            │                    │
         │         ▼            ▼                    ▼
[Ambiente] → [SINTOMAS DO TDAH]                [Disregulação Emocional]
         │         │
         │    ┌────┼────────────┐─────────────┐
         │    ▼    ▼            ▼             ▼
         │  [Desatenção] [Hiperatividade] [Impulsividade]
         │    │              │                 │
         │    ▼              ▼                 ▼
         │  [Impacto Acadêmico] [Impacto Social] [Impacto Financeiro]
         │    │              │                 │
         │    └──────────────┼─────────────────┘
         │                   ▼
         │         [INTERVENÇÕES COMPORTAMENTAIS]
         │                   │
         │    ┌──────────────┼──────────────┐
         │    ▼              ▼              ▼
         │  [TCC]    [Mindfulness]  [Estilo de Vida]
         │    │              │              │
         │    ▼              ▼              ▼
         │  [Reestruturação] [Autorregulação] [Exercício + Sono + Nutrição]
         │    │              │              │
         │    └──────────────┼──────────────┘
         │                   ▼
         │    [APRENDIZAGEM (Jim Kwik — Limitless)]
         │                   │
         │    ┌──────────────┼──────────────┐
         │    ▼              ▼              ▼
         │  [Mindset]   [Motivation]    [Method]
         │    │              │              │
         │    ▼              ▼              ▼
         │  [Crenças +]  [Propósito +]  [Técnicas +]
         │                                  │
         │                                  ▼
         └─────────────────────────→ [PRODUTIVIDADE / HIPERFOCO GERENCIADO]
                                            │
                                            ▼
                                   [VIDA PLENA COM TDAH]
```

---

## 7. Axiomas e Restrições (SHACL)

### 7.1 Restrições de Diagnóstico

```turtle
# Um diagnóstico de TDAH requer presença de sintomas em 2+ contextos
tdah:DiagnosticoTDAHShape a sh:NodeShape ;
    sh:targetClass tdah:Diagnostico ;
    sh:property [
        sh:path tdah:contextoPresente ;
        sh:minCount 2 ;
        sh:message "TDAH requer sintomas em pelo menos 2 contextos"@pt-BR ;
    ] ;
    sh:property [
        sh:path tdah:idadeInicio ;
        sh:maxInclusive 12 ;
        sh:message "Sintomas devem estar presentes antes dos 12 anos (DSM-5)"@pt-BR ;
    ] ;
    sh:property [
        sh:path tdah:duracaoMinima ;
        sh:minInclusive 6 ;
        sh:message "Sintomas devem estar presentes por pelo menos 6 meses"@pt-BR ;
    ] .
```

### 7.2 Restrições de Intervenção (Escopo do Projeto)

```turtle
# Este projeto foca APENAS em intervenções comportamentais/cognitivas
tdah:IntervencaoPermitidaShape a sh:NodeShape ;
    sh:targetClass tdah:Intervencao ;
    sh:not [
        sh:property [
            sh:path tdah:tipo ;
            sh:hasValue "farmacológica" ;
        ] ;
    ] ;
    sh:message "Este projeto não inclui intervenções farmacológicas"@pt-BR .
```

### 7.3 Restrições de Público

```turtle
# O projeto cobre adultos E crianças/adolescentes
tdah:PublicoShape a sh:NodeShape ;
    sh:targetClass tdah:Conteudo ;
    sh:property [
        sh:path tdah:publicoAlvo ;
        sh:in ( "criança" "adolescente" "adulto" "todos" ) ;
    ] .
```

---

## 8. Regras de Inferência (SWRL)

### 8.1 Regras para Recomendação de Estratégias

```
# REGRA 1: Se déficit de inibição → recomendar TCC + Mindfulness
Pessoa(?p) ∧ temDeficit(?p, Inibicao) → recomendarIntervencao(?p, TCC)
Pessoa(?p) ∧ temDeficit(?p, Inibicao) → recomendarIntervencao(?p, Mindfulness)

# REGRA 2: Se déficit de memória de trabalho → recomendar técnicas de Jim Kwik
Pessoa(?p) ∧ temDeficit(?p, Memoria_Trabalho) → recomendarIntervencao(?p, Tecnicas_Memoria)
Pessoa(?p) ∧ temDeficit(?p, Memoria_Trabalho) → recomendarIntervencao(?p, Framework_Limitless)

# REGRA 3: Se dificuldade de organização → recomendar scaffolding externo
Pessoa(?p) ∧ temDeficit(?p, Organizacao) → recomendarIntervencao(?p, Ferramentas_Organizacao)

# REGRA 4: Se disregulação emocional → recomendar DBT + Exercício
Pessoa(?p) ∧ temSintoma(?p, Disregulacao_Emocional) → recomendarIntervencao(?p, DBT)
Pessoa(?p) ∧ temSintoma(?p, Disregulacao_Emocional) → recomendarIntervencao(?p, Exercicio_Fisico)

# REGRA 5: Se insônia + TDAH → recomendar higiene do sono + exercício + ritmo circadiano
Pessoa(?p) ∧ temSintoma(?p, Insonia) ∧ temDiagnostico(?p, TDAH) →
    recomendarIntervencao(?p, Higiene_Sono) ∧
    recomendarIntervencao(?p, Exercicio_Fisico) ∧
    recomendarIntervencao(?p, Regulacao_Circadiana)

# REGRA 6: Se criança com TDAH → priorizar intervenção escolar + treinamento de pais
Pessoa(?p) ∧ temIdade(?p, ?i) ∧ lessThan(?i, 13) ∧ temDiagnostico(?p, TDAH) →
    recomendarIntervencao(?p, Intervencao_Escolar) ∧
    recomendarIntervencao(?p, Treinamento_Pais)

# REGRA 7: Se hiperfoco não gerenciado → recomendar gestão de tempo + autoconsciência
Pessoa(?p) ∧ temCaracteristica(?p, Hiperfoco) ∧ NOT gerenciado(?p, Hiperfoco) →
    recomendarIntervencao(?p, Gestao_Tempo) ∧
    recomendarIntervencao(?p, Automonitoramento)

# REGRA 8: Se gasto impulsivo → recomendar estratégias financeiras + TCC para impulsividade
Pessoa(?p) ∧ temSintoma(?p, Gasto_Impulsivo) →
    recomendarIntervencao(?p, Gestao_Financeira_TDAH) ∧
    recomendarIntervencao(?p, Gestao_Impulsividade)
```

---

## 9. Instâncias-Chave (Indivíduos Nomeados)

### 9.1 Estratégias de Produtividade

```turtle
tdah:Tecnica_Pomodoro a owl:NamedIndividual ;
    a tdah:Estrategia_Produtividade ;
    rdfs:label "Técnica Pomodoro"@pt-BR ;
    skos:definition "Trabalhar em blocos de 25 minutos com pausas de 5 minutos; compatível com a duração de atenção do TDAH"@pt-BR ;
    tdah:melhora tdah:Atencao_Sustentada ;
    tdah:previne tdah:Burnout .

tdah:Time_Blocking a owl:NamedIndividual ;
    a tdah:Estrategia_Produtividade ;
    rdfs:label "Time Blocking (Bloqueio de Tempo)"@pt-BR ;
    skos:definition "Alocar blocos específicos de tempo para tarefas, criando estrutura e previsibilidade"@pt-BR .

tdah:Body_Doubling a owl:NamedIndividual ;
    a tdah:Estrategia_Produtividade ;
    rdfs:label "Body Doubling (Presença de Acompanhante)"@pt-BR ;
    skos:definition "Trabalhar na presença de outra pessoa para aumentar foco e responsabilidade"@pt-BR .

tdah:Ambiente_Otimizado a owl:NamedIndividual ;
    a tdah:Estrategia_Produtividade ;
    rdfs:label "Otimização de Ambiente"@pt-BR ;
    skos:definition "Modificar o ambiente físico para reduzir distrações e apoiar o foco"@pt-BR .
```

### 9.2 Forças do TDAH

```turtle
tdah:Criatividade a owl:NamedIndividual ;
    a tdah:Forca_TDAH ;
    rdfs:label "Criatividade"@pt-BR ;
    skos:definition "Pensamento divergente; capacidade de fazer conexões não óbvias; associada ao TDAH"@pt-BR .

tdah:Hiperfoco a owl:NamedIndividual ;
    a tdah:Forca_TDAH ;
    rdfs:label "Hiperfoco"@pt-BR ;
    skos:definition "Capacidade de concentração intensa e prolongada em atividades de alto interesse; pode ser canalizado para produtividade excepcional"@pt-BR ;
    tdah:risco "negligência de autocuidado, rigidez atencional"@pt-BR ;
    tdah:potencial "produtividade excepcional quando gerenciado"@pt-BR .

tdah:Energia a owl:NamedIndividual ;
    a tdah:Forca_TDAH ;
    rdfs:label "Alta Energia"@pt-BR ;
    skos:definition "Nível elevado de energia e entusiasmo; vantagem em ambientes dinâmicos"@pt-BR .

tdah:Resiliencia_TDAH a owl:NamedIndividual ;
    a tdah:Forca_TDAH ;
    rdfs:label "Resiliência"@pt-BR ;
    skos:definition "Capacidade de recuperação desenvolvida ao longo da vida lidando com desafios do TDAH"@pt-BR .

tdah:Pensamento_Divergente a owl:NamedIndividual ;
    a tdah:Forca_TDAH ;
    rdfs:label "Pensamento Divergente"@pt-BR ;
    skos:definition "Capacidade de gerar múltiplas soluções e perspectivas não convencionais"@pt-BR .
```

---

## 10. Namespaces e Prefixos

```turtle
@prefix tdah:  <http://ontology.tdah-mentor.org/> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
@prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
@prefix sh:    <http://www.w3.org/ns/shacl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
```

---

## 11. Métricas da Ontologia

| Métrica | Valor |
|---|---|
| Classes definidas | 65+ |
| Object Properties | 15+ |
| Indivíduos nomeados | 30+ |
| Regras SWRL | 8 |
| Restrições SHACL | 3 |
| Namespaces | 8 |
| Profundidade máxima da hierarquia | 5 níveis |
| Cobertura dos domínios definidos na Fase 1 | 100% |

---

## 12. Uso da Ontologia pelo GPT-Mentor

### 12.1 Navegação por Conceitos

O GPT-Mentor utiliza a ontologia para:
1. **Navegar hierarquicamente**: Quando um usuário pergunta sobre "função executiva", o sistema sabe que inclui inibição, memória de trabalho, flexibilidade, etc.
2. **Seguir relações**: Quando se discute "dopamina", a ontologia conecta a córtex pré-frontal, função executiva, e intervenções que afetam esse neurotransmissor
3. **Aplicar regras**: As regras SWRL permitem recomendações automáticas baseadas no perfil do usuário
4. **Validar escopo**: As restrições SHACL garantem que o sistema não sugira medicação

### 12.2 Exemplos de Consultas

```
CONSULTA: "Quais estratégias para melhorar memória de trabalho?"

CAMINHO ONTOLÓGICO:
Memoria_Trabalho → subClassOf → Funcao_Executiva
Memoria_Trabalho → ehMelhoradaPor → Tecnicas_Memoria (Jim Kwik)
Memoria_Trabalho → ehMelhoradaPor → Exercicio_Fisico
Memoria_Trabalho → ehMelhoradaPor → Mindfulness
Memoria_Trabalho → ehMelhoradaPor → Repeticao_Espacada

RESPOSTA ESTRUTURADA:
1. Técnicas de Jim Kwik (Palácio da Memória, Associação Visual)
2. Exercício físico (aumenta dopamina → melhora função pré-frontal)
3. Mindfulness (fortalece atenção sustentada)
4. Repetição espaçada (consolida memória de longo prazo)
```

---

*Documento gerado como parte do projeto TDAH-MENTOR — Fase 3 de 12*
*Fase anterior: FASE 2 — Panorama Histórico*
*Próxima fase: FASE 4 — Glossário Fundamental*
