# Anotações 1

**Datas:**

**15/05** \-&gt; Versão Mínima do Sistema implementada \(Bringup \+ Pipeline Funcional Inicial\)

**28/05** \-&gt; Reunião para Alinhamento Semi\-Final da Parte 1

**08/05** \-&gt; Data Limite para Primeira Versão do Documento

**12/06** \-&gt; Entrega do documento do TCC1

**Principais Desafios:**

- Custo Computacional \*
- Segmentação de objetos
- Definição do que é background e o que não é
- Determinação de Free Space
- Estimar Coordenadas 3D dos objetos segmentados
    - Usar BB gerada também como output da segmentaćão para gerar BB 3D
- Representar tudo isso graficamente na imagem

**Desafios Opcionais:**

-  Otimizar custo computacional, pensar em contexto embarcado
-  Buscar modelos que possam ser usados em contexto comercial

**Definições:**

É um sistema de Collision Avoidance que será desenvolvido de forma não embarcada, ao final, será monitorado o consumo de recursos para cada modelo utilizado, para dar ideia do poder computacional necessário para rodar de forma satisfatória, chegando em um configuração de hardware embarcado mínima sugerida para se rodar o sistema, que é o produto\.

**Opções de Implementação:**

**Decisões:**

Após reunião com o Luiz em **16/04**, rodar **embarcado** em qualquer Jetson foi **descartada\.**

Há a necessidade de gravar bags, incluindo uma em um veículo de verdade, sendo assim, é necessário um notebook com placa de vídeo da NVIDIA e ROS instalado\. Logo, a opção de rodar no **PC** **do** **simulador** foi **descartada\.**

Sendo assim, a opção escolhida foi rodar no notebook da U&amp;M:

**Lenovo Thinkpad E14 \(GTX XXX\):**

- OS: Ubuntu 20\.04
- ROS: ROS 1 Noetic
- Embarcado: Não
- Python: V  &lt;= 3\.8\.x
- Modelo: Yolo 8
- Acessável fora da U&amp;M: Sim
- Tem poder para rodar o sistema final: Sim, no mínimo 30 FPS

**O que se tem até agora 28/05:**

- Tirando Calibration e BB Definition, demais componentes implementados
- Profundidade usando Bounding Box testada e funcionando \(mediana\)
- Profundidade usando segmentação ainda a ser testada para comparação \(mediana\)
- Começo da Revisão Sistemática em Metodologia Científica
    - Pergunta motivadora
    - PICOC
    - Critérios de Filtragens de Artigos
    - String de Busca

**Próximos Passos 28/05:**

Criar documento da entrega do TCCI

- Desenvolvimento
    - Descobrir o quão diferente é a depth\_img da RGBI que a ZED cospe
    - Segmentação: testar outra forma além da mediana para estimativa de distância, ex: Percentis
    - Rever qual melhor redimensionamento para o ImgPublisher  
    - Implementar método para definição de BB 3D, usando profundidade padrão
        - Definir profundiade padrão de BB por classe
    - Testes de degradação da imagem \(Poira, corrupção, etc\)

**Dúvidas:**

- Faz sentido chamar de Collision Avoidance se não há GNSS e o objeto não se mexe ?
    - Sim pois é um sistema que será feito sem rodar embarcado, porém, terá seu custo computacional avaliado para definir qual hardware embarcado mínimo sugerido para rodá\-lo\.

---

**Sessão 07/06/2026 — Trabalho no documento LaTeX \(TCC1\):**

Estado do documento: 5 páginas \(limite máximo SBC\), compilando sem erros novos\.

**O que foi feito:**

1\. Abstract e Resumo reescritos em tempo futuro \(proposta, não relato de trabalho concluído\)\. Estrutura: contexto → lacuna → proposta → método → contribuição\. Lacuna bibliográfica inserida: maioria dos trabalhos foca em acurácia/velocidade sem analisar CPU/GPU/memória\. Argumento de LiDAR corrigido para custo apenas \(consumo energético removido\)\. Abstract espelha estrutura do Resumo\.

2\. Menções ao sensor padronizadas: "ZED" → "StereoLabs ZED" nas ocorrências principais\. Modelos específicos \(ZED 2i, ZED X\) mantidos como estavam\.

3\. Chaves de citação renomeadas \(sessão anterior\): artigo1–artigo10 no \.bib e no \.tex\.

**Pendências abertas após esta sessão:**

- Placeholder GPU na Metodologia: "GPU NVIDIA GTX MODELO" → usuário deve informar o modelo real do ThinkPad E14\.
- \`ziegler2025\` \(artigo3\) está no \.bib mas não citado no texto — aguarda aprovação do usuário para inserção\.
- Citação \`eayrs2025\` no parágrafo 3 da Introdução possivelmente inadequada para sustentar uso de YOLO \(artigo usa MobileNet SSD e Mask R\-CNN\) — aguarda aprovação do usuário para troca por \`mashhouri2022\`, \`ruan2026\` ou \`simeonov2026\`\.

---

**Sessão 10/06/2026 — Agentes, CLAUDE\.md e revisão da Metodologia \(TCC1\):**

2 dias para a entrega \(12/06\)\.

**O que foi feito:**

1\. Três agentes especializados contextualizados com a base de conhecimento do projeto: Jorge \(LaTeX/documento\), Kleber \(desenvolvimento/código\) e Péricles \(acompanhamento/organização\)\.

2\. `CLAUDE.md` criado na raiz do repositório com regra de delegação obrigatória: toda tarefa dentro da jurisdição de um agente deve ser delegada a ele\.

3\. Revisão da seção Metodologia em `projeto.tex`:
    - §2 desmembrado em dois parágrafos \(ambiente/coleta e pipeline\)
    - Texto de especificações da ZED reposicionado e integrado antes da descrição do pipeline
    - Argumento de adequação corrigido: SDK ROS nativo da ZED como justificativa, não compatibilidade com Jetson
    - "Nota\-se que" substituído por construção direta
    - Parágrafo de estado de implementação adicionado: define o que é POC do TCC1 \(YOLOv8 \+ profundidade BB 2D com mediana \+ visualização\), o que será refinado no TCC1, e o que fica para o TCC2

4\. `.vscode/settings.json` corrigido: `latexmk` \(ausente no sistema\) substituído por `pdflatex + bibtex` — Ctrl\+S agora compila e gera o PDF corretamente\.

