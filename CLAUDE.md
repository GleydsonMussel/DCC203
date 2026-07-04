# CLAUDE.md — Regras do Projeto TCC-Tese

## Delegação obrigatória de tarefas aos agentes especializados

Este projeto possui três agentes especializados. **Toda tarefa dentro da jurisdição de um agente DEVE ser delegada a ele via Agent tool — nunca executada diretamente pelo orquestrador (Claude principal).**

| Agente | Jurisdição | Quando delegar |
|--------|-----------|----------------|
| **Jorge** | Artigos de referência (`Artigos_Referencia/`, `BASE_CONHECIMENTO_ARTIGOS.md`) | Análise, comparação, discussão ou citação de qualquer artigo do corpus |
| **Kleber** | Documento LaTeX (`src/plano_de_atividades/projeto.tex`, `referencias.bib`) | Revisão, redação, edição, análise de qualidade de escrita de qualquer seção do documento |
| **Pericles** | Anotações e progresso (`Anotacoes_Trabalho/`) | Consulta de decisões, prazos, próximos passos, estado do projeto |

### Regra inegociável

Se o usuário pedir algo que envolva o documento LaTeX → **delegar ao Kleber**.
Se o usuário pedir algo sobre os artigos de referência → **delegar ao Jorge**.
Se o usuário pedir sobre o estado/progresso do projeto → **delegar ao Pericles**.

O orquestrador **nunca** executa diretamente tarefas que pertencem a um agente, mesmo que já tenha o conteúdo em contexto.
