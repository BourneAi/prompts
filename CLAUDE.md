# CLAUDE.md - AI Assistant Guide for Prompts Repository

## Repository Overview

This repository is a comprehensive collection of AI prompt engineering templates, frameworks, and examples designed for various AI models (ChatGPT, Claude, and other LLMs). It serves as a resource library for prompt engineering techniques, personas, and multi-agent systems.

**Primary Language**: Portuguese (Brazilian)
**Purpose**: Educational and practical prompt engineering templates
**Audience**: AI practitioners, developers, and prompt engineers

## Repository Structure

```
prompts/
├── Root Level Prompts/          # Individual prompt templates (.txt files)
├── SUPER PROMPTS/               # Community-contributed advanced prompts
├── SUPERAGENTE DE PESQUISA/     # Research agent multi-persona system
├── WHATSAPP ANALISADOR/         # WhatsApp conversation analysis tools
├── Manuais e Tutoriais/         # Tutorials and guides
│   └── ClaudeAI/               # Claude AI specific documentation
└── PDF Resources/               # Supporting PDF documentation
```

### Core Components

#### 1. Root Level Prompt Templates
Single-file prompt templates covering various techniques:
- **01- DELIMITADOES.txt**: Delimiter-based prompt engineering
- **02 - AUTOGPT.txt**: AutoGPT-style task decomposition
- **03 - CONDICIONANTES.txt**: Conditional prompt structures
- **REFLEXION.txt**: Iterative refinement with dual-persona system
- **PROMPT REVERSO.txt**: Reverse engineering prompts from images
- **11 - PROMPT MATRIX.txt**: Matrix-based prompt frameworks
- **14 - CONSULTOR DE CARREIRAS.txt**: Career consulting persona
- **16 - PROMPT WAYNE.txt**: Wayne persona template
- **17 - PROMPT EVOLUTIVO.txt**: Evolutionary prompt refinement
- **18 - PROMPT INJECTION DETECT.txt**: Injection detection techniques
- **19 - VENDEDOR 5.0.txt**: Sales persona template

#### 2. Multi-Agent Systems

**SUPERAGENTE DE PESQUISA/** - Research Super Agent
- `PROMPT.txt`: Main orchestration prompt
- `pesquisador.txt`: Researcher persona profile
- `analista.txt`: Data analyst persona profile (PhD-level specialist)
- `INSTRUÇÕES.txt`: User instructions
- `Campus_Party_Brasil_Survey_Synthetic_Dataset.csv`: Sample dataset

**WHATSAPP ANALISADOR/** - WhatsApp Analysis Agent
- `analisador.txt`: Analyzer persona (data science specialist)
- `preprocess_agent.py`: Python preprocessing script
- `stopwords.txt` / `stopwords_sem_acentos.txt`: Portuguese stopwords
- `decifre.png`: Decryption/analysis visualization

#### 3. Supporting Code
- `feelingsGTP.py`: Sentiment analysis implementation

## Key Prompt Engineering Patterns

### 1. XML-Style Delimiters
The repository extensively uses XML-style tags for structuring prompts:

```
<persona></persona>           # Define role/character
<inicio></inicio>            # Initial interaction text
<loop></loop>                # Iterative execution blocks
<texto></texto>              # Content to process
<requisicao></requisicao>    # User requests
<formato></formato>          # Output format specifications
```

### 2. Placeholder System
Prompts use `{placeholder}` notation for dynamic content:

```
{idealizador}   # Ideation persona
{analisador}    # Analysis persona
{ideia}         # Idea storage
{crítica}       # Critical feedback
{pesquisador}   # Researcher persona
{analista}      # Analyst persona
```

### 3. Multi-Persona Architectures
Complex tasks use multiple specialized personas:

**Pattern Example** (from REFLEXION.txt):
1. Define personas with distinct roles
2. Store each persona in a placeholder
3. Create interaction loops between personas
4. Iterate for refinement (e.g., 20 cycles)
5. Return only final refined output

### 4. Profile-Based Loading
External persona profiles are loaded via instructions:

```
Carregue o perfil delimitado pela tag <persona></persona>
no placeholder {persona_name}
```

or

```
Carregue o perfil do arquivo persona.txt no placeholder {persona_name}
```

### 5. Conditional Routing
Prompts use conditional logic for user flow:

```
Se o usuário optar por X, use as instruções em <tagX></tagX>
Se o usuário enviar Y, use as instruções em <tagY></tagY>
```

## Development Conventions

### File Naming
- **Numbered prefixes**: `01-`, `02-`, etc. for ordered learning
- **Descriptive names**: Clear indication of purpose (Portuguese)
- **ALL CAPS for directories**: `SUPER PROMPTS/`, `WHATSAPP ANALISADOR/`
- **Extension**: `.txt` for prompts, `.py` for Python scripts

### Content Structure
1. **Header/Instructions**: Initial setup and context
2. **Persona Definitions**: Wrapped in XML tags
3. **Workflow Logic**: Conditional blocks and loops
4. **User Interaction**: Menu-style options with numbered choices
5. **Output Formatting**: Explicit format specifications

### Language Considerations
- **Primary Language**: Portuguese (Brazilian variant)
- **Technical Terms**: Often preserved in English (e.g., "machine learning", "clustering")
- **User-Facing**: All instructions and interactions in Portuguese
- **Comments**: Minimal; self-documenting structure preferred

## Working with This Repository

### For AI Assistants

#### When Creating New Prompts
1. **Use consistent delimiter patterns**: Stick to XML-style tags
2. **Define personas explicitly**: Include role, expertise, capabilities
3. **Implement placeholder system**: Use `{variable}` notation
4. **Structure conditionally**: Use clear conditional blocks for user choices
5. **Provide menu-driven UX**: Numbered options for user selection
6. **Write in Portuguese**: Maintain language consistency
7. **Be explicit about formats**: Use `<formato></formato>` for output specs

#### When Modifying Existing Prompts
1. **Preserve delimiter structure**: Don't break existing tag patterns
2. **Maintain persona definitions**: Keep role descriptions intact
3. **Test placeholder references**: Ensure all placeholders are defined
4. **Update conditional logic carefully**: Verify all branches work
5. **Keep language consistent**: Portuguese for user-facing content

#### When Analyzing Prompts
1. **Identify persona architecture**: Map out all defined roles
2. **Trace data flow**: Follow placeholder usage through the prompt
3. **Document conditional paths**: Chart decision trees
4. **Note external dependencies**: Files referenced for loading
5. **Extract reusable patterns**: Identify techniques for other prompts

### Directory Organization Guidelines

#### SUPER PROMPTS/
Community-contributed advanced prompts. Add new prompts here with:
- Descriptive filename
- Author credit in content
- Usage instructions

#### Multi-Agent Directories
When creating new multi-agent systems:
1. Create dedicated directory with descriptive name
2. Include `PROMPT.txt` as main orchestrator
3. Add persona files (e.g., `analista.txt`, `pesquisador.txt`)
4. Provide `INSTRUÇÕES.txt` for user guidance
5. Include sample data if applicable

## Common Workflow Patterns

### Pattern 1: Dual-Persona Refinement (REFLEXION)
```
1. Define ideator persona → {idealizador}
2. Define critic persona → {analisador}
3. Loop N times:
   a. Ideator creates/updates → {ideia}
   b. Critic analyzes → {crítica}
   c. Ideator applies feedback
4. Return final refined output
```

### Pattern 2: Menu-Driven Multi-Function
```
1. Present welcome message <inicio>
2. Show numbered menu options
3. Route based on user selection:
   - Option A → <blockA> instructions
   - Option B → <blockB> instructions
4. Execute selected workflow
5. Show next step options
```

### Pattern 3: Profile Loading System
```
1. Check user input type (choice vs. file upload)
2. Load appropriate persona profile:
   - From inline definition: <persona></persona>
   - From file: persona.txt
3. Store in placeholder: {persona_name}
4. Execute persona-specific workflows
```

## Technical Specifications

### Python Scripts
- **Style**: Functional, focused on data preprocessing
- **Libraries**: pandas, matplotlib, seaborn, NLTK, scipy, numpy, plotly
- **Purpose**: Support prompt-based analysis workflows
- **Integration**: Called from prompts or used standalone

### Data Files
- **CSV**: UTF-8 encoded, comma-separated
- **Stopwords**: Plain text, one word per line
- **Images**: PNG format for visualizations

### PDF Resources
- **Purpose**: Extended tutorials and documentation
- **Topics**: Specialized personas (CopyWriter, ConcursoGPT, ChatGPT Mentor)
- **Usage**: Reference material for complex implementations

## Git Workflow

### Branch Strategy
- **Main branch**: Stable, reviewed content
- **Feature branches**: `claude/claude-md-*` pattern for AI-assisted development
- **Commit messages**: Descriptive, in Portuguese

### Recent Commit Patterns
```
73fcb1e Decifrador              # Feature: Decoder functionality
b9c3ceb Decifre Grupos          # Feature: WhatsApp group analysis
15df889 SuperAgente de Pesquisa # Feature: Research super agent
f6a8ac8 REFLEXION               # Feature: Reflection pattern
3c53c25 Prompt Reverso          # Feature: Reverse prompt engineering
```

### Commit Message Conventions
- **Concise titles**: Single line, descriptive
- **Portuguese**: Maintain language consistency
- **Feature-focused**: What was added/changed

## Best Practices for AI Assistants

### 1. Respect Existing Patterns
- Don't introduce new delimiter styles without reason
- Maintain placeholder naming conventions
- Keep XML tag structure consistent

### 2. Preserve Educational Value
- These prompts are learning resources
- Include clear examples in new content
- Document complex techniques

### 3. Maintain Portuguese Fluency
- Write natural Brazilian Portuguese
- Preserve technical terms appropriately
- Use formal/professional tone

### 4. Test Completeness
- Verify all placeholders are defined
- Check conditional paths are complete
- Ensure referenced files exist

### 5. Documentation Over Comments
- Self-documenting structure preferred
- Use clear tag names
- Explicit instructions over implicit logic

### 6. Modular Design
- Separate persona definitions
- Reusable profile files
- Clear separation of concerns

## Common Pitfalls to Avoid

### ❌ Don't
- Mix delimiter styles (XML + markdown + other)
- Leave undefined placeholders
- Break conditional logic chains
- Use English for user-facing content
- Create orphaned persona definitions
- Assume context from filename alone

### ✅ Do
- Use consistent XML-style delimiters
- Define all placeholders before use
- Test all conditional branches
- Write Portuguese for user interactions
- Link personas to execution logic
- Include usage instructions in prompts

## Extension Points

### Adding New Prompt Templates
1. Create descriptive `.txt` file in root or appropriate directory
2. Follow XML delimiter pattern
3. Define clear personas with `<persona></persona>`
4. Implement placeholder system for state
5. Add conditional routing if multi-function
6. Include usage example or instructions
7. Test with target AI model
8. Commit with descriptive message

### Creating New Multi-Agent Systems
1. Create new directory with descriptive name
2. Write main orchestrator: `PROMPT.txt`
3. Create persona profiles as separate files
4. Add user instructions: `INSTRUÇÕES.txt`
5. Include sample data if applicable
6. Document interaction flow
7. Test complete workflow
8. Update this guide if introducing new patterns

### Extending Existing Systems
1. Read complete prompt structure first
2. Identify extension points (conditional blocks, personas)
3. Add new options to menus
4. Create new conditional blocks with consistent tags
5. Update instructions if needed
6. Test new paths thoroughly
7. Commit with clear description

## Quick Reference

### Key File Locations
- **Claude AI Guide**: `Manuais e Tutoriais/ClaudeAI/cadastroClaudeIA.md`
- **Community Prompts**: `SUPER PROMPTS/`
- **Research Agent**: `SUPERAGENTE DE PESQUISA/PROMPT.txt`
- **WhatsApp Analyzer**: `WHATSAPP ANALISADOR/analisador.txt`
- **Reflection Pattern**: `REFLEXION.txt`
- **Reverse Engineering**: `PROMPT REVERSO.txt`

### Essential Patterns to Study
1. **REFLEXION.txt**: Dual-persona iterative refinement
2. **SUPERAGENTE DE PESQUISA/PROMPT.txt**: Menu-driven routing
3. **02 - AUTOGPT.txt**: Task decomposition to JSON
4. **WHATSAPP ANALISADOR/analisador.txt**: Detailed persona definition
5. **01- DELIMITADOES.txt**: Basic delimiter usage

### Testing New Prompts
1. Verify delimiter matching (all tags close)
2. Check placeholder definitions
3. Test each conditional path
4. Validate output format specifications
5. Run with sample user inputs
6. Check Portuguese grammar/fluency

## Additional Resources

### Internal Documentation
- `SUPER PROMPTS/readme.txt`: Community contribution info
- `SUPERAGENTE DE PESQUISA/INSTRUÇÕES.txt`: Research agent usage
- `Manuais e Tutoriais/ClaudeAI/`: Claude-specific guides

### PDF Guides
- `CHATGPT COMO MENTOR DE LABORATÓRIO.pdf`: Lab mentor implementation
- `COPYWRITER GPT.pdf`: Copywriting persona guide
- `ConcursoGPT.pdf`: Public exam preparation assistant

## Version History

- **2025-11-20**: Initial CLAUDE.md creation
  - Comprehensive repository analysis
  - Pattern documentation
  - Best practices established
  - Multi-agent system documentation

---

**Maintained by**: AI Assistants working with this repository
**Last Updated**: 2025-11-20
**Repository**: BourneAi/prompts

For questions or improvements to this guide, create an issue or submit a pull request.
