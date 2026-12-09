# Threat or Tool? Creative workers' perceptions of generative AI — RTA audit trail

**[English](#english) · [Português](#português)**

---

## English

This repository is the methodological audit trail of the article:

> Barreira, R.; Santos, R.; Fernandes, A. A. *Threat or Tool? A Qualitative Study on the Perception of Creative Workers Regarding Automation and Intellectual Property.* Graduate Program in Informatics (PPGI), UNIRIO, 2026.

It documents how the **Reflexive Thematic Analysis (RTA)** (Braun & Clarke) moved from the interviews to codes, candidate themes, revised themes and the five final subthemes. **It does not redistribute the interview transcripts** (see [Ethics](#ethics)).

### Study at a glance

| | |
|---|---|
| **Research question** | How do creative professionals with optimistic and pessimistic views differ in how they perceive the ethical tensions of using generative AI in creative work? |
| **Corpus** | *creatives* subset of the public [AnthropicInterviewer](https://huggingface.co/datasets/Anthropic/AnthropicInterviewer) dataset (Handa et al., 2025): 125 interviews |
| **Method** | Reflexive Thematic Analysis, "Big Q" qualitative paradigm, six recursive phases |
| **Central theme** | Ethical perceptions of generative AI use in creative work |
| **Comparative axis** | Optimistic, pessimistic and ambivalent views of AI |

**Final subthemes**

1. S1 — AI as support for creative work
2. S2 — Authorship and authenticity at risk
3. S3 — Human control over AI
4. S4 — Limited trust in AI responses
5. S5 — Fear of replacement and professional devaluation

### Audit trail: RTA phase → file

All files are in `data/processed/`. Column names and content are in Portuguese.

| RTA phase | File | What it records |
|---|---|---|
| Comparison groups | `tabela_comparativa_otimistas_pessimistas.csv` | Number of optimistic, pessimistic and ambivalent interviews in each category of five descriptive dimensions (semicolon-separated) |
| 2. Initial coding | `livro_codigos_inicial.xlsx` | 20 initial codes, each with an operational definition, provisional code family, related ethical tension and suggested orientation (optimistic, pessimistic, ambivalent or neutral) |
| 3. Candidate themes | `matriz_codigos_temas_creatives.xlsx` | Links each code to the candidate themes T1–T7 (main or secondary role), with descriptive counts of occurrences and of distinct interviews, in total and by interview orientation |
| 4. Theme review | `matriz_fusao_rebaixamento_temas.xlsx` | Decision for each candidate theme T0–T7 (kept, merged, split or demoted) and its justification |
| 4. Refined thematic map | `mapa_analitico_refinado.xlsx` | Central theme, comparative axis and subthemes after review |
| 5. Defining and naming | `sintese_subtemas_finais.xlsx` | Final subthemes, analytical type, underlying latent belief and role in the narrative |

The counts in the code–theme matrix are **descriptive**: they help locate patterns in the corpus but do not measure the importance of a theme, which in RTA comes from interpretation.

### Classification of interviews

The authors classified each interview, in joint discussion, according to the participant's overall evaluation of generative AI, regardless of how often they used it:

- **Optimistic:** AI framed predominantly as a support that expands creative capacity and productivity, with risks seen as manageable.
- **Pessimistic:** a predominantly critical evaluation, foregrounding risks to authorship, authenticity, autonomy and professional value.
- **Ambivalent:** favourable and unfavourable evaluations coexisting without a clear predominance.

Divergent readings were resolved by consensus in these discussions. Each interview was also described along five dimensions (perception of AI, frequency of use, type of support, affective tone and primary ethical tension), summarised by group in `tabela_comparativa_otimistas_pessimistas.csv`.

| Orientation | Interviews |
|---|---|
| Optimistic | 83 (66.4%) |
| Pessimistic | 28 (22.4%) |
| Ambivalent | 14 (11.2%) |
| **Total** | **125** |

### Ethics

The AnthropicInterviewer transcripts are public and were released with participants' informed consent (Handa et al., 2025). Even so, rich qualitative interviews can enable re-identification when combined with other sources (Li, 2026). Following a risk-minimisation principle, this repository publishes **only analytical derivatives**: no transcripts, no long excerpts, and no combinations of professional or biographical details. The `.gitignore` blocks raw data files. To access the original corpus, see [`data/raw/README_source.md`](data/raw/README_source.md).

### Repository structure

```text
anthropic-interviewer-creatives-rta/
├── README.md
├── CITATION.cff
├── LICENSE.md
├── .gitignore
├── data/
│   ├── raw/
│   │   └── README_source.md      # source of the corpus (not redistributed)
│   └── processed/                # RTA audit trail (5 .xlsx + 1 .csv)
└── paper/                        # article, once its publication allows it
```

### How to cite

Use [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button).

### License

The files in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The original corpus is not redistributed here and remains subject to the terms of its source.

---

## Português

Este repositório é a trilha de auditoria metodológica do artigo:

> Barreira, R.; Santos, R.; Fernandes, A. A. *Threat or Tool? A Qualitative Study on the Perception of Creative Workers Regarding Automation and Intellectual Property.* Programa de Pós-Graduação em Informática (PPGI), UNIRIO, 2026.

Ele documenta como a **Análise Temática Reflexiva (RTA)** (Braun e Clarke) partiu das entrevistas e chegou aos códigos, aos temas candidatos, aos temas revisados e aos cinco subtemas finais. **As transcrições das entrevistas não são redistribuídas** (ver [Ética](#ética)).

### O estudo em resumo

| | |
|---|---|
| **Pergunta de pesquisa** | Como profissionais criativos com visões otimistas e pessimistas divergem na percepção das tensões éticas do uso da IA generativa no trabalho criativo? |
| **Corpus** | Recorte *creatives* da base pública [AnthropicInterviewer](https://huggingface.co/datasets/Anthropic/AnthropicInterviewer) (Handa et al., 2025): 125 entrevistas |
| **Método** | Análise Temática Reflexiva, paradigma qualitativo "Big Q", seis fases recursivas |
| **Tema central** | Percepções éticas sobre o uso da IA generativa no trabalho criativo |
| **Eixo comparativo** | Visões otimistas, pessimistas e ambivalentes sobre a IA |

**Subtemas finais**

1. S1 — IA como apoio ao trabalho criativo
2. S2 — Autoria e autenticidade em risco
3. S3 — Controle humano sobre a IA
4. S4 — Confiança limitada nas respostas da IA
5. S5 — Medo de substituição e desvalorização profissional

### Trilha de auditoria: fase da RTA → arquivo

Todos os arquivos estão em `data/processed/`.

| Fase da RTA | Arquivo | O que registra |
|---|---|---|
| Grupos de comparação | `tabela_comparativa_otimistas_pessimistas.csv` | Número de entrevistas otimistas, pessimistas e ambivalentes em cada categoria de cinco dimensões descritivas (separado por ponto e vírgula) |
| 2. Codificação inicial | `livro_codigos_inicial.xlsx` | 20 códigos iniciais, cada um com definição operacional, família provisória, tensão ética relacionada e orientação sugerida (otimista, pessimista, ambivalente ou neutra) |
| 3. Temas candidatos | `matriz_codigos_temas_creatives.xlsx` | Liga cada código aos temas candidatos T1 a T7 (papel principal ou secundário), com contagens descritivas de ocorrências e de entrevistas distintas, no total e por orientação da entrevista |
| 4. Revisão dos temas | `matriz_fusao_rebaixamento_temas.xlsx` | Decisão sobre cada tema candidato T0 a T7 (mantido, fundido, dividido ou rebaixado) e sua justificativa |
| 4. Mapa temático refinado | `mapa_analitico_refinado.xlsx` | Tema central, eixo comparativo e subtemas após a revisão |
| 5. Definição e nomeação | `sintese_subtemas_finais.xlsx` | Subtemas finais, tipo analítico, crença latente subjacente e função na narrativa |

As contagens da matriz códigos × temas são **descritivas**: ajudam a localizar padrões no corpus, mas não medem a importância de um tema, que na RTA vem da interpretação.

### Classificação das entrevistas

Os autores classificaram cada entrevista, em discussão conjunta, segundo a avaliação geral que o participante faz da IA generativa, independentemente da frequência de uso:

- **Otimista:** IA vista predominantemente como apoio que amplia a capacidade criativa e a produtividade, com riscos considerados administráveis.
- **Pessimista:** avaliação predominantemente crítica, com destaque para os riscos à autoria, à autenticidade, à autonomia e à valorização profissional.
- **Ambivalente:** avaliações favoráveis e desfavoráveis coexistem, sem orientação claramente predominante.

Leituras divergentes foram resolvidas por consenso nessas discussões. Cada entrevista também foi descrita em cinco dimensões (percepção da IA, frequência de uso, tipo de apoio, tom afetivo e tensão ética primária), resumidas por grupo em `tabela_comparativa_otimistas_pessimistas.csv`.

| Orientação | Entrevistas |
|---|---|
| Otimista | 83 (66,4%) |
| Pessimista | 28 (22,4%) |
| Ambivalente | 14 (11,2%) |
| **Total** | **125** |

### Ética

As transcrições do AnthropicInterviewer são públicas e foram liberadas com consentimento informado dos participantes (Handa et al., 2025). Ainda assim, entrevistas qualitativas ricas podem permitir a reidentificação quando combinadas com outras fontes (Li, 2026). Seguindo o princípio de minimização de risco, este repositório publica **apenas derivados analíticos**: nenhuma transcrição, nenhum excerto longo e nenhuma combinação de detalhes profissionais ou biográficos. O `.gitignore` bloqueia arquivos de dados brutos. Para acessar o corpus original, veja [`data/raw/README_source.md`](data/raw/README_source.md).

### Estrutura do repositório

```text
anthropic-interviewer-creatives-rta/
├── README.md
├── CITATION.cff
├── LICENSE.md
├── .gitignore
├── data/
│   ├── raw/
│   │   └── README_source.md      # origem do corpus (não redistribuído)
│   └── processed/                # trilha de auditoria da RTA (5 .xlsx + 1 .csv)
└── paper/                        # artigo, quando a publicação permitir
```

### Como citar

Use o [`CITATION.cff`](CITATION.cff) (botão "Cite this repository" do GitHub).

### Licença

Os arquivos deste repositório estão sob a licença [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). O corpus original não é redistribuído aqui e continua sujeito aos termos da fonte.
