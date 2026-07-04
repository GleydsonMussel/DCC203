# Prompt para próxima sessão — @kleber

## Contexto

Você é o agente Kleber, responsável pelo documento LaTeX do TCC de Gleydson Candido Mussel (Ciência da Computação Integral, UFJF). O documento está em `src/plano_de_atividades/projeto.tex`. Para compilar: `cd src/plano_de_atividades && make`. O PDF gerado fica em `output/projeto.pdf`.

**Estado atual: 5 páginas — 4 de conteúdo + 1 de referências. Estamos no limite máximo permitido pelo template SBC. Qualquer adição deve ser compensada com cortes.**

**Build:** LaTeX Workshop (VS Code) usa `pdflatex + bibtex` via `.vscode/settings.json` (corrigido em 10/06 — `latexmk` não estava instalado). Ctrl+S compila automaticamente. Para compilar no terminal: `cd src/plano_de_atividades && make`.

---

## Estado atual do documento

### Preâmbulo relevante
```latex
\usepackage{caption}
\captionsetup[table]{font=normal,labelfont=normal}
\renewcommand{\tablename}{Tabela}
```

### Seções e estado

**Abstract (inglês) e Resumo (português):** reescritos com estrutura acadêmica completa — contexto → lacuna → proposta → método → contribuição. Ambos agora em tempo futuro ("will detect" / "deverá detectar", etc.) — adequado para proposta. Ambos incluem a lacuna bibliográfica (ausência de análise sistemática de CPU/GPU/memória na literatura). "bounding-box" qualificado como "2D bounding-box" em ambos. Argumento de LiDAR corrigido: menciona apenas custo, sem consumo energético. Abstract e Resumo estão estruturalmente equivalentes.

**Introdução:** 4 parágrafos. Citações a revisar (ver pendências).

**Justificativa:** 2 parágrafos. Apresenta câmera StereoLabs ZED (alcance, acurácia, USB 3.0, compatibilidade Jetson) e a lacuna de avaliação de custo computacional. Nomenclatura "StereoLabs ZED" aplicada consistentemente.

**Objetivos:** Objetivo Geral + 6 Objetivos Específicos em lista. Nomenclatura "StereoLabs ZED" aplicada consistentemente.

**Metodologia:** 4 parágrafos (após reestruturação de 10/06).
- §1: Revisão bibliográfica sistemática com critérios de exclusão (LiDAR/Radar, anterior a 2020, somente simulação). Triagem em duas fases. Bases: IEEE Xplore e Scopus.
- §2a (antes parte de §2): Ambiente de desenvolvimento (ThinkPad E14, Ubuntu 20.04, ROS 1 Noetic, Python ≤ 3.8). Especificações da StereoLabs ZED integradas aqui: sensor estéreo passivo, alcance, acurácia, USB 3.0, SDK com nó ROS nativo. Coleta de bags ROS indoor e outdoor. Nota USB vs GMSL2 integrada com construção direta (sem "Nota-se que"). **Placeholder ainda não preenchido: "GPU NVIDIA GTX MODELO".**
- §2b (antes parte de §2): Pipeline técnico completo — StereoLabs ZED → YOLOv8 → duas estratégias de estimativa de profundidade (BB 2D com mediana e máscara de segmentação com percentis) → BB 3D → Free Space → visualização integrada.
- §3 (estado de implementação, adicionado em 10/06): Distingue o que é POC do TCC1 (BB 2D com mediana funcional), o que será refinado antes do TCC2 (BB 2D com percentil, segmentação), e o que será desenvolvido no TCC2 (BB 3D, Free Space, avaliação computacional).
- §4 (antigo §3): Avaliação de custo computacional (CPU, GPU, memória) para recomendar hardware embarcado mínimo.

**Cronograma:** tabela com `\resizebox{\linewidth}{!}`, caption abaixo em "Tabela 1." (fonte normal, sem negrito), mar–dez 2026.

| Atividade | Mês(es) |
|-----------|---------|
| Revisão Bibliográfica Sistemática | mar–abr |
| Coleta de Dados Indoor | abr–mai |
| Proof of Concept (POC) da Pipeline Base (BB 2D com mediana) | abr–mai |
| Módulo de Visualização Integrada Inicial | abr–mai |
| Redação e Entrega TCC1 | jun |
| Revisão e Refinamento da POC | jun |
| Estimativa de Profundidade por Segmentação Completa | jul |
| Estimativa de Profundidade por BB 2D com Percentil | jul |
| Coleta de Dados Outdoor | jul |
| Módulo para Calibração da Câmera ZED | ago |
| Módulo para BB 3D | ago |
| Módulo Free Space e Visualização Integrada | set |
| Integração Final e Testes de Robustez | set |
| Avaliação de Custo Computacional | out |
| Redação e Entrega TCC2 | out–dez |

---

## Pendências para a próxima sessão

### Alta prioridade
1. **Placeholder de GPU:** substituir "GPU NVIDIA GTX MODELO" pelo modelo real da GPU do ThinkPad E14 — o usuário irá informar. (Aberta desde sessão anterior; mantida em aberto em 10/06.)

2. **Citação incorreta — `eayrs2025` no parágrafo 3 da Introdução:** está sendo usado para sustentar que "YOLO é referência em detecção", mas `eayrs2025` (artigo1.pdf) usa MobileNet SSD e Mask R-CNN, **não YOLO**. Deve ser substituído por `mashhouri2022` (YOLOv4), `ruan2026` (YOLO11n) ou `simeonov2026` (YOLO11). Aguarda aprovação do usuário.

3. **`ziegler2025` não citado no texto:** o artigo está no `.bib` mas não recebe nenhum `\cite{}`. É pertinente em dois pontos: (a) parágrafo de desafios em aberto na Introdução ("segmentação robusta em cenas não controladas") e (b) Metodologia §2b para justificar uso de máscara de segmentação. Aguarda aprovação do usuário. (Aberta desde sessão anterior; mantida em aberto em 10/06.)

4. **Critério de exclusão E — "sem análise em hardware real embarcado":** possivelmente incoerente com o próprio trabalho, que roda de forma não embarcada e apenas sugere configuração mínima ao final. Verificar se o critério deve ser reformulado ou removido. (P7 — identificado em 10/06, não resolvido.)

### Baixa prioridade
5. **Comparador do PICOC ("C"):** não está explicitado no texto. Pode ser adicionado ou justificada a ausência. (Aberta desde sessão anterior; mantida em aberto em 10/06.)
6. **Critérios I1–I7 e E1–E9 em prosa:** estão incorporados como texto corrido. Se o usuário quiser formato de tabela explícita, requer espaço extra.
7. **`artigo1` (`eayrs2025`) na Introdução:** confirmar se há ou não `\cite{artigo1}` no texto atual e se é intencional a ausência (aparentemente correto — identificado em 10/06, não verificado formalmente).

---

## Histórico de alterações por sessão

### Sessão 10/06/2026
- **Metodologia reestruturada:** §2 desmembrado em §2a (ambiente de desenvolvimento + especificações ZED + coleta de bags ROS) e §2b (pipeline: YOLOv8 → profundidade → BB 3D → Free Space → visualização). Sensor apresentado antes de ser operacionalizado no pipeline.
- **Parágrafo de especificações da ZED reposicionado:** integrado ao §2a; argumento de adequação corrigido ("SDK com nó ROS nativo" substitui "compatibilidade com Jetson"); "Nota-se que" removido; nota USB vs. GMSL2 integrada com construção direta.
- **Parágrafo de estado de implementação adicionado** ao final da Metodologia (antes do §4 de avaliação): distingue POC do TCC1 (BB 2D com mediana funcional), refinamentos pré-TCC2 e desenvolvimentos do TCC2.
- **`.vscode/settings.json` corrigido:** `latexmk` substituído por `pdflatex + bibtex` — Ctrl+S agora gera o PDF corretamente no LaTeX Workshop.

### Sessão 07/06/2026
- Abstract e Resumo reescritos e alinhados: tempo futuro, lacuna bibliográfica (ausência de análise sistemática de CPU/GPU/memória), "2D bounding-box", argumento de LiDAR corrigido (custo, sem consumo energético). Abstract e Resumo estruturalmente equivalentes.
- "ZED" → "StereoLabs ZED" em todo o documento (Abstract, Resumo, Justificativa, Objetivo Geral, Objetivos Específicos, Metodologia). Exceções mantidas: modelos "ZED 2i", "ZED X" e menção no Cronograma.
- Chaves de citação renomeadas (sessão anterior a 07/06): artigo1–artigo10 no .bib e no .tex.
- Progresso registrado em `Anotacoes_Trabalho/Anotaes-1.md` (entrada 07/06/2026).

---

## Arquivos relevantes

| Arquivo | Descrição |
|---------|-----------|
| `src/plano_de_atividades/projeto.tex` | Documento principal |
| `src/plano_de_atividades/referencias.bib` | Referências BibTeX |
| `BASE_CONHECIMENTO_ARTIGOS.md` | Base consolidada dos artigos — consultar via `@jorge` |
| `Artigos_Referencia/Observacoes.md` | Anotações pessoais do usuário sobre os artigos |
| `Anotacoes_Trabalho/Anotaes-1.md` | Anotações do projeto — consultar via `@pericles` |
| `TCCs_de_Referencia/` | Exemplos de TCC do mesmo orientador (padrão de escrita) |
