# TCC-Tese

Repositório voltado à tese de TCC de Gleydson Candido Mussel, dividida entre TCC 1 e TCC 2.

**Tema:** Sistema de Collision Avoidance com câmera estéreo ZED, YOLO 8 e ROS 1 Noetic.

---

## Agentes Disponíveis

Este repositório conta com três agentes especializados configurados no Claude Code (`.claude/agents/`). Para invocar qualquer um deles, use `@nome` no chat.

### @jorge — Especialista em Artigos de Referência

Domina o conteúdo dos 10 artigos científicos presentes em `Artigos_Referencia/`, cobrindo os temas de visão estéreo, estimativa de profundidade, detecção de obstáculos e Collision Avoidance embarcado.

**Quando usar:**
- Discutir, comparar ou analisar artigos do corpus
- Consultar métricas, métodos e resultados de trabalhos específicos
- Suporte à revisão sistemática e fundamentação teórica
- Verificar relações entre artigos ou identificar lacunas bibliográficas

---

### @pericles — Especialista nas Anotações do Projeto

Domina o conteúdo das anotações de trabalho em `Anotacoes_Trabalho/`, incluindo decisões tomadas, prazos, estado atual do desenvolvimento e próximos passos.

**Quando usar:**
- Consultar decisões de projeto já registradas (ex: hardware escolhido, descarte do Jetson)
- Verificar prazos e marcos do TCC1 e TCC2
- Revisar o que já foi implementado e o que ainda está pendente
- Organizar próximos passos e acompanhar progresso

---

### @kleber — Redator do Documento LaTeX

Responsável por escrever e manter o documento de proposta do TCC em `src/plano_de_atividades/projeto.tex`, seguindo o template SBC e os exemplos de referência em `TCCs_de_Referencia/`.

**Quando usar:**
- Redigir ou revisar qualquer seção do documento (resumo, introdução, objetivos, metodologia, cronograma)
- Incorporar novos dados ao texto (PICOC, decisões técnicas, ajustes de escopo)
- Corrigir e formatar o LaTeX
- Compilar o PDF: `cd src/plano_de_atividades && make`

---

## Estrutura do Repositório

```
.
├── Artigos_Referencia/       # PDFs dos artigos científicos de referência
├── Anotacoes_Trabalho/       # Anotações, decisões e progresso do projeto
├── TCCs_de_Referencia/       # Exemplos de TCCs para referência de estrutura
├── src/
│   └── plano_de_atividades/  # Documento LaTeX da proposta do TCC
│       ├── projeto.tex
│       ├── referencias.bib
│       └── output/projeto.pdf
└── .claude/
    └── agents/               # Definições dos agentes Jorge, Péricles e Kleber
```
