# Base de Conhecimento — Artigos de Referência

> Gerado em 31/05/2026 | Atualizado em 12/06/2026 | 10 artigos PDF analisados (artigos 2, 3, 4, 5 e 8 com conteúdo completo; artigo8 corrigido — paper anterior era placeholder incorreto; artigo3 corrigido em 12/06/2026 — era incorretamente tratado como duplicata do artigo4)

---

## 1. VISÃO GERAL DO CORPUS

**Tema central:** Percepção visual para navegação autônoma de robôs e veículos — com foco em **visão estéreo**, **estimativa de profundidade**, **detecção de obstáculos** e **desvio de colisão** em tempo real em plataformas embarcadas.

**Período temporal:** 2021–2026 (concentração em 2025–2026)

**Venues representados:**
- IEEE Transactions on Intelligent Transportation Systems (TITS) — 2022
- IEEE ICRA 2023 (International Conference on Robotics and Automation)
- IEEE ICCIA 2022 (Control, Instrumentation and Automation)
- IEEE ISCAIE 2021 (Computer Applications & Industrial Electronics)
- IEEE SoutheastCon 2025
- IEEE IoTaIS 2025
- ECMR 2025 (European Conference on Mobile Robots)
- MDPI Sensors 2026
- MDPI Vehicles 2026

**Linha de evolução:** dos métodos clássicos de estéreo (SGM, Block Matching) → redes profundas leves (MobileNet SSD, YOLO) → Transformers e modelos de fundação (FoundationStereo) → deployment embarcado em tempo real (Jetson).

---

## 2. TABELA RESUMO DOS ARTIGOS

| Arquivo | Título | Autores | Ano | Venue | Problema | Abordagem | Resultado Principal |
|---------|--------|---------|-----|-------|----------|-----------|---------------------|
| artigo1.pdf | An Intelligent Autonomous Robot with Recognition, Depth-Aware Perception, and Manipulation | Eayrs et al. | 2025 | IEEE IoTaIS | Robô de serviço indoor: detectar, localizar e manipular objetos | TurtleBot3 + OpenMANIPULATOR-X + RealSense D435i + ROS + MobileNet SSD + Mask R-CNN + K-means | Navegação SLAM autônoma + pick-and-place com estimativa de profundidade e orientação |
| artigo2.pdf | Integrating Deep Planning-Based Object Detection with 3D-Depth Camera for Collision Avoidance in Indoor Robotics Navigation | Acquaah, Nenebi, Tucker, AlHmoud, Gokaraju | 2025 | IEEE SoutheastCon | Desvio de colisão em robótica indoor dinâmica com obstáculos estáticos e dinâmicos | YOLOv5 + Intel RealSense D435 + mapeamento de ação baseado em regras + filtragem mediana de profundidade + ROS | 88% de taxa de sucesso em 25 testes; limiares de 0.6–0.8 m atingem 95% de sucesso; robot Jetson NX + Arduino Mega |
| artigo3.pdf | Lightweight Stereo Vision for Obstacle Detection and Range Estimation in Micro-Mobility Vehicles | Ruan, Weng, Yuan, Jin, Zhou | 2026 | MDPI Sensors | Detecção de obstáculos e estimativa de distância em micro-mobilidade (parques, ambientes fechados de baixa velocidade) com restrições de custo, energia e computo embarcado | HAGVNet (stereo matching leve com HAGV + ConvNeXtV2 2D cost aggregation) + YOLO11n (front-end de detecção) + fusão de profundidade por mediana no ROI reduzido; Jetson Orin Nano Super com TensorRT FP16 | SceneFlow EPE 0.73 px (20.08 G FLOPs); KITTI 2015 D1-all 2.18%; 46.3 FPS no Jetson Orin Nano Super (TensorRT FP16); ranging field error médio 3.52% (máx. 8.6%) em 2–10 m |
| artigo4.pdf | Mobile Robot Environment Perception: Adaptable Real-Time Neural Network Architecture for RGB-D Ground Segmentation | Ziegler, Franke, Reitelshöfer | 2025 | ECMR 2025 (IEEE) | Segmentação de solo em ambientes não estruturados com dados RGB-D escassos e custo de anotação alto | Arquitetura custom com fusão mid-level (DeepLabV3+ encoder RGB + U-Net encoder profundidade) + atenção de canal + pipeline automático Grounding DINO + SAM | IoU 0.971 (Dataset 1 indoor) e 0.905 (Dataset 2 outdoor); redução de 98.3% no tempo de inferência vs. pipeline de anotação; 10.6 ms por frame (94.3 FPS) no NVIDIA A6000 |
| artigo5.pdf | Occupancy Grid Generation With Dynamic Obstacle Segmentation in Stereo Images | Shepel, Adeshkin, Belkin, Yudin | 2022 | IEEE Transactions on Intelligent Transportation Systems (TITS), Vol. 23, No. 9 | Geração de mapa de ocupação de alta qualidade para UGVs a partir de câmera estéreo, com distinção de obstáculos dinâmicos/estáticos | FCN-ResNet-M-OC (backbone ResNet34 modificado + módulo Object Contextual Representation) + rSGM para nuvem de pontos + fusão de info semântica + filtro Bayesiano discreto para mapa acumulado + INS | +12–19% de precisão na detecção de obstáculos com labels semânticos (média +17%); 10–15 FPS a 1920×1080 no Jetson Xavier; 14 ms no servidor Tesla V100; dataset OpenTaganrog disponibilizado publicamente |
| artigo6.pdf | Optimized Robot Mapping and Obstacle Avoidance using Stereo Vision | Son et al. | 2021 | IEEE ISCAIE | Mapeamento de ambiente desconhecido e desvio de obstáculos com visão estéreo | SGM + ROI (Region of Interest) para otimização + mapa 2D de ocupância | 0.2143 s por frame; mapa de ocupância 2D funcional |
| artigo7.pdf | Real-Time 3D Scene Understanding for Road Safety: Depth Estimation and Object Detection for Autonomous Vehicle Awareness | Simeonov et al. | 2026 | MDPI Vehicles | Percepção de profundidade em tempo real para veículos autônomos e monitoramento viário | FoundationStereo (Transformer) + YOLO11 + TensorRT no Jetson AGX Orin | 26.28 FPS a 256×256 no Jetson; KITTI 2015: EPE 0.901 px, AbsRel 0.075, D1 3.483%, RMSE 20.387m (resolução 448×160 px) |
| artigo8.pdf | A Real-Time Collision Warning System for Autonomous Vehicles Based on YOLOv8n and SGBM Stereo Vision | Tsai, Hsieh | 2025 | MDPI Electronics | Sistema de aviso de colisão em tempo real para veículos autônomos em plataforma embarcada com câmera estéreo | YOLOv8n (fine-tuned KITTI) + SGBM (disparidade estéreo) + fusão por disparidade mediana na bounding box + limiar dinâmico de distância de segurança | 112 FPS (sistema completo, seção 3.4) / 124 FPS (Jetson AGX Orin 32 GB, Tabela 7 seção 3.6); mAP@0.7 98.3%/89.1%/88.4% (Easy/Moderate/Hard KITTI); MAE 0.45 m (0–30 m), 1.21 m (30–60 m); mAP médio 86.95% em generalização cross-dataset |
| artigo9.pdf | Reinforcement Learning based Sequential Controller for Mobile Robots with Obstacle Avoidance | Mashhouri et al. | 2022 | IEEE ICCIA | Controle adaptativo de robô móvel com desvio de obstáculos usando controladores sequenciais com parâmetros otimizados por RL | YOLOv4 + câmera de profundidade Intel RealSense D435i + controladores PID/PD com parâmetros otimizados por RL + controle sequencial (Sequential Composition Control) + ROS | Erro translacional máx. 0.005 m; erro rotacional máx. 0.6°; desvio de obstáculos com <1% de erro de distância |
| artigo10.pdf | StereoVoxelNet: Real-Time Obstacle Detection Based on Occupancy Voxels from a Stereo Camera Using Deep Neural Networks | Li et al. | 2023 | IEEE ICRA | Detecção de obstáculos em tempo real com baixo custo computacional usando câmera estéreo | Rede deep end-to-end para voxels de ocupância com octrees (coarse-to-fine) | Detecta em 32 m; melhor IoU e CD com apenas 2% do custo computacional do estado da arte; rodando em Jetson TX2 |

---

## 3. TEMAS E CONCEITOS CENTRAIS

### 3.1 Temas Recorrentes

1. **Visão Estéreo para Estimativa de Profundidade** — presente em todos os artigos exceto o artigo de RL (artigo9). Principal alternativa ao LiDAR: mais barata, mais rica em informação, porém mais ruidosa.

2. **Detecção de Objetos em Tempo Real** — YOLO (v4, v5, v10, v11) é o detector mais citado. Mask R-CNN para segmentação de instâncias. MobileNet SSD para recursos limitados.

3. **Mapeamento de Ocupância (Occupancy Maps/Grids)** — artigos 5, 6, 10 — representação 2D ou 3D do espaço livre/ocupado para planejamento de trajetória.

4. **Deployment Embarcado em Tempo Real** — Jetson TX2, Jetson Xavier, Jetson Orin — uso de TensorRT/FP16 para aceleração de inferência.

5. **Fusão de Sensores (Sensor Fusion)** — combinação de câmera RGB + câmera de profundidade (RealSense) ou câmera estéreo + LiDAR.

6. **SLAM (Simultaneous Localization and Mapping)** — artigos 1, 6 — navegação em ambiente desconhecido com localização simultânea.

7. **ROS (Robot Operating System)** — artigos 1, 2, 9 — framework padrão para integração de componentes robóticos.

8. **Segmentação Semântica** — artigos 4, 5, 7 — classificação pixel-a-pixel para distinção entre obstáculos dinâmicos/estáticos e terreno transitável.

### 3.2 Conceitos Técnicos Importantes

| Conceito | Definição | Artigos |
|----------|-----------|---------|
| **Stereo Matching** | Correspondência de pixels entre par de imagens estéreo para calcular disparidade | 3, 5, 6, 7, 10 |
| **Disparity Map** | Mapa de deslocamento horizontal entre imagens estéreo; inversamente proporcional à profundidade | 3, 5, 6, 7 |
| **Occupancy Grid** | Grade 2D/3D onde cada célula indica probabilidade de ocupação | 5, 6, 10 |
| **Voxel** | Elemento volumétrico (3D pixel); usado em StereoVoxelNet para representação compacta | 10 |
| **HAGV (Hierarchical Attention-Guided Volume)** | Volume de custo com prior geométrico de escala grossa modulando escala fina; presente no HAGVNet (artigo3) | 3 |
| **Mask R-CNN** | Rede para detecção + segmentação de instâncias; gera máscara pixel-a-pixel | 1 |
| **K-means clustering** | Algoritmo de agrupamento usado para estimar centroide de objeto para grasping | 1 |
| **FoundationStereo** | Modelo fundação (zero-shot) Transformer para estéreo com generalização entre domínios | 7 |
| **SAM (Segment Anything Model)** | Modelo de segmentação universal; usado para anotação automática de dados | 4 |
| **Sequential Composition Control** | Múltiplos controladores com regiões de atração, ativados sequencialmente | 9 |
| **SGBM (Semi-Global Block Matching)** | Algoritmo clássico de stereo matching por minimização de função de energia ao longo de múltiplos caminhos 1D; sem aprendizado, robusto a domain shift | 6, 8 |
| **YOLOv8n** | Variante nano do YOLOv8: detector anchor-free, cabeça desacoplada, módulo C2f; 3.2 M params, 8.7 GFLOPs, 176.8 FPS no COCO (mAP 37.3) | 8 |
| **Median Disparity Fusion** | Uso da mediana das disparidades dentro da bounding box / ROI reduzido para calcular profundidade robusta a outliers de oclusão | 3, 8 |
| **TensorRT / FP16** | Framework de otimização NVIDIA para inferência embarcada com precisão reduzida | 3, 7 |
| **ROI (Region of Interest)** | Sub-região da imagem processada para reduzir custo computacional | 1, 3, 6 |
| **EPE (End-Point Error)** | Erro médio absoluto de disparidade em pixels; métrica padrão para stereo matching | 3, 7 |
| **D1-all / D1-bg / D1-fg** | % de pixels com erro > 3px ou > 5%; métrica padrão KITTI para stereo | 3, 7 |
| **IoU (Intersection over Union)** | Métrica de qualidade de segmentação: sobreposição entre predição e ground truth | 4, 5, 10 |
| **ConvNeXtV2-style 2D cost aggregation** | Bloco de agregação de custo com DWConv 7×7 + LayerNorm + GELU + GRN; melhora expressividade espacial/canal com baixo custo; substituição dos blocos MobileNet em stereo leve | 3 |
| **BiFPN (Bidirectional Feature Pyramid Network)** | Rede de pirâmide de características bidirecional; usada no HAGVNet para fusão multi-escala | 3 |

---

## 4. ESTADO DA ARTE

### O que já foi resolvido

- Detecção de objetos em tempo real com alta precisão (YOLO, Mask R-CNN)
- Estimativa de profundidade com câmeras estéreo em hardware embarcado
- Navegação SLAM em ambientes estruturados internos
- Mapa de ocupância 2D a partir de câmera estéreo, com e sem semântica
- Matching estéreo leve para tempo real (HAGVNet — artigo3: 46.3 FPS no Jetson Orin Nano Super; StereoVoxelNet — artigo10: Jetson TX2)
- Segmentação semântica em tempo real em Full HD no Jetson Xavier (FCN-ResNet-M-OC: 10–15 FPS, artigo5)
- Geração automática de datasets de segmentação com Grounding DINO + SAM (reduz anotação manual em ~50–76%, artigo4)
- Desvio de colisão reativo com câmera de profundidade + YOLO + ROS (88% de sucesso em laboratório, artigo2)
- Sistema de aviso de colisão embarcado com YOLO + SGBM em 112 FPS no Jetson AGX Orin: mAP@0.7 98.3% (Easy KITTI), MAE 0.45 m a 0–30 m, generalização cross-dataset confirmada (artigo8)
- Benefício quantificado de semântica em mapas de ocupância: +12–19% precisão (artigo5)

### Desafios em Aberto

- **Ambientes não estruturados** (campos, obras): obstáculos não detectáveis por diferença de altura (artigo4)
- **Iluminação adversa** (noturno, reflexos, superfícies transparentes): degradação de abordagens apenas RGB (artigo4: 48.8% de frames outdoor requerem correção manual com pipeline de anotação)
- **Calibração contínua / online** e adaptação de domínio sem re-treinamento
- **Robustez em baixa textura** e regiões ocluídas
- **Peso estimativo** — artigo 1 menciona que estimativa de peso não é possível no setup atual
- **Custo computacional** de modelos Transformer em Full HD (artigo 7: latência ~260–367ms)
- **Condições adversas de visão** (neblina densa, luz solar direta, oclusão >60%): artigo8 documenta falhas sistemáticas de YOLOv8n + SGBM nesses cenários — SGBM produz mapas de disparidade instáveis em cenas homogêneas, e YOLOv8n perde detecções em baixo contraste
- **Integração cooperativa** (V2X, edge computing) para mapas HD compartilhados
- **Dependência de INS/odometria** para mapa de ocupância acumulado (artigo5: filtro Bayesiano requer posição e orientação do sensor)
- **Trade-off recall vs. precisão semântica**: uso de semântica reduz falsos positivos mas também remove alguns verdadeiros positivos ausentes no ground truth LiDAR (artigo5)
- **Limiar de parada sensível a trajetória**: desvio de colisão com câmera de profundidade falha em curvas com limiar configurado para retas (artigo2: 50% falha a 0.4m em curvas)

### Abordagens Mais Promissoras

- **Híbrido CNN leve + SGBM clássico** (artigo 8 — YOLOv8n + SGBM): melhor trade-off acurácia/custo/generalização para veículos embarcados sem GPU de alto desempenho; supera Transformer RT-DETR em throughput (124 FPS vs. 48 FPS) com apenas –1.3% mAP
- **Modelos leves com HAGV/atenção hierárquica** (artigo 3 — HAGVNet): melhor trade-off acurácia/custo; 46.3 FPS no Jetson Orin Nano Super com 20.08 G FLOPs; EPE 0.73 SceneFlow
- **Modelos de fundação zero-shot** (FoundationStereo, artigo 7): generalização sem fine-tuning
- **Voxels de ocupância end-to-end** (StereoVoxelNet, artigo 10): 2% do custo com melhor IoU
- **Fusão mid-level RGB-D + atenção de canal** (artigo 4 — Ziegler et al.): mais robusto que fusão tardia/precoce; ganho expressivo em condições adversas (+0.071 IoU vs. DeepLabV3+ em outdoor baixa luz)
- **Grade de ocupância com semântica** (artigo 5): +17% de precisão média vs. nuvem de pontos raw; viável em Jetson Xavier com TensorRT FP16

---

## 5. LACUNAS E OPORTUNIDADES DE PESQUISA

### Limitações Identificadas pelos Autores

| Artigo | Limitação |
|--------|-----------|
| artigo1.pdf | Câmera fixa (sem ajuste de ângulo); sem estimativa de peso; alcance de segmentação: 10–50cm |
| artigo2.pdf | Validação em ambiente de laboratório controlado (mat Quanser); apenas outros robôs como obstáculos; sem testes com humanos ou objetos de formas variadas; limiar de parada de 0.4 m falha em 50% dos casos em trajetórias curvas; RealSense D435 imprecisa em ambientes externos com IR |
| artigo3.pdf | Ranging field testado apenas em parque (ambiente controlado); erro aumenta com a distância (6.38% a 10 m); objetos ocos (ex: moto sem ocupante) geram erro maior por cavidades no ROI; modelo avaliado apenas com YOLO11n como front-end; robustez em condições adversas (iluminação forte, oclusão severa) não avaliada sistematicamente; temporal cues e calibração online não implementados |
| artigo4.pdf | Dataset pequeno (480 imagens); focado apenas em segmentação binária de solo (transitável/não-transitável); pipeline de anotação automática exige 48.8% de correção manual no dataset outdoor; SAM+Grounding DINO inviável para tempo real (1.57 FPS); validação apenas em Intel RealSense D435i (câmera RGB-D, não estéreo puro) |
| artigo5.pdf | Taxa de recall menor que a abordagem sem semântica (falsos positivos do LiDAR descartados pela semântica criam discrepância com ground truth LiDAR); INS obrigatório para mapa acumulado (dependência de odometria); calibração entre todos os sensores necessária; não avaliado sem INS |
| artigo6.pdf | Tempo de processamento de 0.2143s ainda lento para aplicações rápidas |
| artigo7.pdf | Full-HD ainda pesado para embarcado; baseline curto limita alcance |
| artigo8.pdf | Falha em condições adversas (neblina densa, ofuscamento solar, oclusão >60%); limiar de segurança estático (não adapta a velocidade ou condições de tráfego); validação de profundidade limitada a 0–60 m; não avaliado em pedestres ou ciclistas (apenas veículos) |
| artigo9.pdf | Apenas obstáculos estáticos avaliados no método de controle; câmera RealSense D435i com alcance útil de 0.3–3 m; dataset de treinamento YOLO próprio (3.000 fotos por classe, 4 classes apenas) |
| artigo10.pdf | Dataset primário é DrivingStereo (outdoor); dataset indoor próprio usado apenas para fine-tuning, não como avaliação principal; generalização entre domínios não avaliada sistematicamente |

### Trabalhos Futuros Sugeridos

- Estimativa de peso de objetos para manipulação (artigo 1)
- Adaptação online a novos domínios sem retreinamento (artigos 4, 7)
- C++ otimizado no Jetson para eliminar gargalos de I/O (artigo 7)
- Temporal cues e calibração online para estabilidade de longo prazo (artigos 3, 4)
- Fusão com LiDAR ou radar para robustez em condições adversas (artigo 8: trabalho futuro explícito)
- Limiar de distância de segurança dinâmico adaptativo à velocidade e ao contexto de tráfego (artigo 8)
- Multi-object tracking (ByteTrack) para manter trajetórias sob oclusão severa (artigo 8)
- Multi-vehicle point cloud stitching com V2X (artigo 7)
- Extensão para ambientes outdoor/externos mais diversificados, como campos e obras (artigos 4, 10)

### Possíveis Contribuições Originais para TCC/Tese

1. **Sistema integrado de percepção + controle**: combinar HAGVNet/StereoVoxelNet com controlador RL (artigos 3+9) para navegação autônoma reativa
2. **Mapa de ocupância semântico em tempo real embarcado**: unir artigos 5 e 10 em pipeline leve no Jetson
3. **Fusão de segmentação semântica com voxels de ocupância** para robôs de serviço indoor (artigos 1, 4, 10)
4. **Estimativa de profundidade adaptativa** com FoundationStereo em hardware limitado com técnicas de artigo 3 (HAGVNet como alternativa leve)
5. **Benchmark comparativo** de detectores (YOLO v4/v5/v8n/v11) + estimadores de profundidade (SGBM, HAGVNet, FoundationStereo) em plataforma Jetson para navegação autônoma e aviso de colisão
6. **Sistema de aviso de colisão all-weather**: estender YOLOv8n + SGBM (artigo 8) com fusão LiDAR/radar para superar limitações em neblina e oclusão, validando em datasets ACDC e BDD100K

---

## 6. RELAÇÕES ENTRE OS ARTIGOS

### Artigos Complementares

| Par | Relação |
|-----|---------|
| artigo1.pdf + artigo9.pdf | Ambos usam ROS + câmera de profundidade para desvio de obstáculos; artigo 9 adiciona controle RL adaptativo (Sequential Composition Control) que poderia ser integrado ao robô do artigo 1 |
| artigo8.pdf + artigo6.pdf | Ambos usam SGBM para estimativa de profundidade estéreo; artigo 6 usa SGM clássico com ROI para mapeamento 2D de ambiente desconhecido, artigo 8 usa SGBM otimizado para ranging de veículos em cena viária com aviso de colisão; ponto em comum: robustez a domain shift sem aprendizado |
| artigo8.pdf + artigo7.pdf | Ambos abordam percepção de profundidade em tempo real para veículos autônomos no Jetson AGX Orin; artigo 7 usa FoundationStereo (Transformer zero-shot, 26 FPS a 256×256), artigo 8 usa SGBM clássico (124 FPS a 1024×512) — comparação direta custo computacional vs. generalização |
| artigo8.pdf + artigo2.pdf | Ambos fazem fusão de detecção YOLO + profundidade para desvio/aviso de colisão; artigo 2 usa RealSense D435 (RGB-D) indoor + regras, artigo 8 usa câmera estéreo + SGBM outdoor em cenário viário; diferença fundamental: câmera RGB-D vs. câmera estéreo pura |
| artigo3.pdf (HAGVNet) + artigo7.pdf | Ambos fazem stereo matching leve em Jetson; artigo 3 usa CNN leve (HAGVNet, 20.08 G FLOPs, 46.3 FPS Jetson Orin Nano Super), artigo 7 usa Transformer (FoundationStereo, 26 FPS Jetson AGX Orin) — comparação natural custo vs. generalização zero-shot |
| artigo3.pdf (HAGVNet) + artigo8.pdf | Ambos usam YOLO11n/YOLOv8n + estimativa de profundidade por mediana no ROI para ranging embarcado; artigo 3 usa HAGVNet (deep stereo) em micro-mobilidade (parque), artigo 8 usa SGBM (stereo clássico) em ADAS viário — mesma estratégia de fusão, contextos distintos |
| artigo5.pdf + artigo10.pdf | Ambos geram representação de ocupância; artigo 5 usa grade 2D acumulada com labels semânticos e filtro Bayesiano discreto, artigo 10 usa voxels 3D end-to-end |
| artigo4.pdf + artigo5.pdf | Ambos fazem segmentação semântica com dados estéreo/RGB-D; artigo 4 foca em solo binário (ground/non-ground) com fusão mid-level, artigo 5 foca em obstáculos dinâmicos/estáticos com múltiplas classes de semântica |
| artigo2.pdf + artigo6.pdf | Ambos trabalham desvio de colisão com câmera de profundidade em robôs indoor; artigo 2 usa YOLO + RealSense + regras; artigo 6 usa SGM clássico + mapa 2D |
| artigo2.pdf + artigo1.pdf | Ambos usam RealSense D435/D435i + ROS + YOLO para desvio indoor; artigo 2 foca em desvio reativo por regras, artigo 1 foca em pick-and-place com SLAM |
| artigo4.pdf + artigo5.pdf (fusão RGB-D) | Fusão RGB-D para percepção de ambiente: artigo 4 combina encoders especializados no nível de features (fusão mid-level), artigo 5 projeta nuvem de pontos com labels semânticos para grade 2D — abordagens complementares para espaço transitável vs. espaço ocupado |

### Abordagens Concorrentes

| Abordagem A | Abordagem B | Diferença |
|-------------|-------------|-----------|
| HAGVNet (artigo 3): CNN leve, 20.08 GFLOPs, 3.78 M params, 46.3 FPS Jetson Orin Nano Super | FoundationStereo (artigo 7): Transformer zero-shot, 26 FPS Jetson AGX Orin | Custo vs generalização zero-shot |
| StereoVoxelNet (artigo 10): voxel end-to-end | Occupancy Grid (artigo 5): nuvem de pontos com segmentação | Representação compacta vs semântica rica |
| SGM/SGBM clássico (artigos 6, 8): sem aprendizado | Deep stereo (artigos 4, 7, 10): aprendizado profundo | Determinístico/interpretável/robusto a domain shift vs. preciso/custoso/sensível a distribuição de treino |
| YOLOv8n + SGBM (artigo 8): 124 FPS Jetson, 4.5 MB | RT-DETR-R18 + SGBM: 48 FPS Jetson, 21 MB | Eficiência embarcada vs. maior acurácia Transformer |

### Cadeia de Influências Técnicas

```
SLAM visual → Navegação autônoma (artigos 1, 6)
     ↓
Câmera estéreo → Estimativa de profundidade → Mapa de ocupância
(artigos 4, 7, 8)      (artigos 5, 10)
     ↓
Detecção de objetos (YOLO, Mask R-CNN) → Aviso/Desvio de colisão
(artigos 1, 2, 8, 9)
     ↓
Controle do robô (PID/PD + RL) → Trajetória segura
(artigo 9)
```

---

## 7. METODOLOGIAS UTILIZADAS

### Arquiteturas de Redes

| Rede | Tarefa | Artigos |
|------|--------|---------|
| MobileNet SSD | Detecção de objetos (tempo real, embarcado) | artigo1.pdf |
| Mask R-CNN | Segmentação de instâncias | artigo1.pdf |
| YOLOv4 | Detecção de objetos + câmera de profundidade Intel RealSense D435i | artigo9.pdf |
| YOLOv8n | Detector anchor-free leve (3.2 M params, 8.7 GFLOPs, 176.8 FPS COCO); fine-tuned em KITTI para detecção de veículos | artigo8.pdf |
| YOLOv5 | Detecção de objetos + estimativa de distância por bounding box + RealSense | artigo2.pdf |
| YOLO11n | Detecção leve (frontend para ranging) | artigo3.pdf (HAGVNet pipeline), artigo7.pdf |
| HAGVNet | Stereo matching leve: MobileNetV2 backbone + BiFPN + HAGV (coarse-scale prior) + ConvNeXtV2-style 2D cost aggregation; 20.08 G FLOPs, 3.78 M params | artigo3.pdf |
| FCN-ResNet-M-OC | Segmentação semântica em tempo real (ResNet34 backbone + módulo OCR) | artigo5.pdf |
| rSGM | Stereo matching semi-global randomizado; usado para gerar nuvem de pontos | artigo5.pdf |
| FoundationStereo | Stereo matching Transformer zero-shot | artigo7.pdf |
| StereoVoxelNet | Detecção de ocupância por voxels de estéreo end-to-end | artigo10.pdf |
| Arquitetura custom RGB-D (DeepLabV3+ encoder + U-Net encoder + atenção de canal + residual) | Segmentação binária de solo com fusão mid-level; 10.6 ms / 94.3 FPS | artigo4.pdf |
| Grounding DINO + SAM (pipeline de anotação) | Geração automática de máscaras de segmentação; NÃO tempo real (1.57 FPS) | artigo4.pdf |

### Datasets e Benchmarks

| Dataset | Uso | Artigos |
|---------|-----|---------|
| **KITTI 2012/2015** | Benchmark stereo matching e detecção | artigo3.pdf (HAGVNet), artigo7.pdf, artigo8.pdf |
| **SceneFlow** | Pré-treinamento stereo matching | artigo3.pdf (HAGVNet), artigo7.pdf |
| **Semantic KITTI** | Segmentação semântica outdoor + avaliação de grade de ocupância | artigo5.pdf |
| **KITTI-360** | Segmentação 360° outdoor (track 0010, 2688 frames) | artigo5.pdf |
| **Mapillary Vistas** | Segmentação semântica urbana (25k imagens, 66 classes); usado como dado de treinamento principal | artigo5.pdf |
| **OpenTaganrog** | Dataset customizado urbano criado pelos autores; >98k imagens 1924×1084, LiDAR Velodyne VLP32C + câmera estéreo + INS; MIT License | artigo5.pdf |
| **BDD100K** | Detecção de objetos em condução autônoma — dataset de generalização cross-domain | artigo8.pdf |
| **Cityscapes** | Segmentação semântica urbana — usado como benchmark de generalização | artigo8.pdf |
| **ACDC** | Dataset de condições adversas (neblina, noturno, chuva, neve) — benchmark de generalização cross-weather | artigo8.pdf |
| **MS COCO** | Detecção de objetos (90 classes) | artigo1.pdf, artigo3.pdf (treino YOLO11n), artigo8.pdf (pré-treino YOLOv8n) |
| **VIDVIP** | Detecção de objetos em viagens (sidewalk) | artigo3.pdf (treino YOLO11n) |
| **Dataset Quanser (indoor lab)** | Validação de desvio de colisão (25 testes, mat de self-driving car) | artigo2.pdf |
| **Dataset indoor próprio (2 conjuntos)** | Dataset 1: 269 imagens lab indoor; Dataset 2: +211 imagens outdoor baixa luz (total 480) | artigo4.pdf |
| **Dataset de ranging em parque (campo)** | Testes de campo com 6 categorias de obstáculos × 5 distâncias (2–10 m); ground truth por laser rangefinder ±3 mm | artigo3.pdf |
| **DrivingStereo** | Dataset primário outdoor para treinamento e avaliação principal de detecção de obstáculos por voxels | artigo10.pdf |
| **Dataset indoor próprio (robótica)** | Fine-tuning indoor robótico (1.36h) | artigo10.pdf |

### Métricas de Avaliação

| Métrica | Significado | Artigos |
|---------|-------------|---------|
| **EPE (End-Point Error)** | Erro médio de disparidade em pixels | artigo3.pdf (HAGVNet), artigo7.pdf |
| **D1-all** | % pixels com erro > 3px ou > 5% (KITTI) | artigo3.pdf (HAGVNet), artigo7.pdf |
| **IoU / Mean IoU** | Qualidade de segmentação; média sobre todas as classes ou subconjunto | artigo4.pdf, artigo5.pdf, artigo10.pdf |
| **FPS** | Taxa de quadros por segundo | todos |
| **FLOPs** | Custo computacional em operações de ponto flutuante | artigo3.pdf (HAGVNet) |
| **AbsRel / RMSE** | Erro relativo e quadrático de profundidade | artigo7.pdf, artigo8.pdf |
| **MAE (Mean Absolute Error) de distância** | Erro médio absoluto entre distância estimada pelo sistema (SGBM) e ground truth LiDAR KITTI | artigo8.pdf |
| **mAP@0.7 IoU** | Precisão média de detecção com limiar de sobreposição de 70%; padrão mais exigente que mAP@0.5 | artigo8.pdf |
| **Erro relativo de ranging (%)** | Erro percentual de distância medida por câmera estéreo vs. ground truth | artigo3.pdf (HAGVNet — média 3.52%, máx. 8.6% em 2–10 m) |
| **Chamfer Distance (CD)** | Distância entre nuvens de pontos | artigo10.pdf |
| **Collision Avoidance Success Rate** | % de runs sem colisão = (desvios bem-sucedidos / total de runs) × 100 | artigo2.pdf |
| **Precision / Recall de grade** | Precisão e revocação de células classificadas como obstáculo, por tamanho de célula (0.2m, 0.3m, 0.4m) | artigo5.pdf |
| **Tempo de inferência (ms)** | Latência por componente do pipeline em ms | artigo2.pdf, artigo3.pdf, artigo4.pdf, artigo5.pdf, artigo7.pdf, artigo8.pdf |

### Hardware de Referência

| Plataforma | Artigos | Desempenho |
|------------|---------|------------|
| NVIDIA Jetson TX2 | artigo10.pdf | Tempo real (StereoVoxelNet) |
| NVIDIA Jetson Xavier AGX (8×2.3 GHz) | artigo5.pdf | 10–15 FPS a 1920×1080; 36 ms total (sem TensorRT) → 33 ms (com TensorRT FP16) |
| NVIDIA Jetson Orin Nano Super (8 GB) | artigo3.pdf (HAGVNet) | 46.3 FPS (HAGVNet, TensorRT FP16, 640×480); YOLO11n: 6.9 ms; pipeline completo: 30 Hz end-to-end |
| NVIDIA Jetson AGX Orin (64 GB) | artigo7.pdf | artigo7: 26.28 FPS a 256×256 |
| NVIDIA Jetson AGX Orin (32 GB) | artigo8.pdf | artigo8: 124 FPS a 1024×512, 32 W, <2.3 GB RAM — eficiência 4.8× maior que CPU desktop |
| NVIDIA Jetson Xavier NX | artigo2.pdf | Processamento de YOLOv5 + ROS + controle de navegação |
| Raspberry Pi 4 | artigo1.pdf | Processamento ROS em tempo real |
| Intel Xeon Silver 4314 (16 cores, 128 GB RAM sistema) + NVIDIA RTX A6000 (48 GB VRAM) | artigo4.pdf | artigo4: 94.3 FPS (modelo custom RGB-D, 10.6 ms) |
| NVIDIA RTX A6000 | artigo7.pdf | artigo7: 61.1 FPS a 256×256 |
| NVIDIA Tesla V100 32 GB | artigo5.pdf | Servidor: 14 ms inferência semântica; 15 FPS a 1920×1080 total |
| Intel i7-9700KF + RTX 3070 8GB | artigo5.pdf | Workstation: 39 ms inferência semântica; 13–14 FPS |
| Intel Xeon 6154 32×3GHz + Tesla V100 32GB | artigo5.pdf | Servidor de referência para benchmarks |
| Arduino Mega 2560 | artigo2.pdf | Controle de motores via PWM |
| Intel Core i9-10900K + NVIDIA RTX 3080 + 64 GB RAM | artigo8.pdf | Desktop de treinamento e referência; 83 FPS no pipeline completo (vs. 124 FPS no Jetson AGX Orin) |

---

## 8. GUIA DE USO — QUANDO E COMO CITAR CADA ARTIGO

### artigo1.pdf — Eayrs et al. (2025) — Robô Autônomo Integrado
**Quando usar:** Para justificar integração de detecção + manipulação + navegação SLAM em um único sistema; para citar uso de Mask R-CNN para segmentação + K-means para grasping; para descrever arquitetura de robô de serviço.
**Suporta argumentos sobre:** Sistemas integrados de robótica, pipeline completo (percepção → decisão → ação), limitações de estimativa de peso.
**DOI:** 10.1109/IoTaIS67227.2025.11282134

### artigo2.pdf — Acquaah et al. (2025) — YOLOv5 + Intel RealSense D435 para Desvio de Colisão
**Quando usar:** Para justificar o uso de YOLOv5 combinado com câmera de profundidade para desvio de colisão; para citar mapeamento de ação baseado em regras (rule-based) em robôs indoor; para descrever pipeline completo de integração ROS + YOLO + câmera de profundidade; para discutir sensibilidade de limiares de parada em ambientes com curvas vs. trajetos retos.
**Suporta argumentos sobre:** Desvio de colisão reativo, integração ROS + câmera de profundidade, fusão de detecção YOLO com mapa de profundidade por bounding box, limitações de câmeras RGB-D (RealSense D435) em condições externas, sistemas escaláveis multi-robô.
**Detalhes experimentais:** 25 testes em laboratório NC A&T (mat Quanser); 88% taxa de sucesso geral; 50% falha com limiar 0.4 m em curvas; 95% de sucesso com 0.6–0.8 m; hardware: Jetson Xavier NX + Arduino Mega 2560 + servomotores + 2 baterias 12V.
**Métricas reportadas:** Collision Avoidance Success Rate = (Avoidances / Total Runs) × 100; sem métricas de FPS ou EPE reportadas explicitamente.
**DOI:** 10.1109/SOUTHEASTCON56624.2025.10971634

### artigo3.pdf — Ruan et al. (2026) — HAGVNet: Stereo Matching Leve para Micro-Mobilidade (MDPI Sensors)
**Quando usar:** Para justificar uso de stereo matching leve em plataformas embarcadas de micro-mobilidade (veículos elétricos de baixa velocidade em parques); para citar HAGVNet como alternativa de baixo custo computacional (20.08 G FLOPs) a modelos deep stereo mais pesados; para fundamentar pipeline YOLO11n + stereo depth + fusão por mediana no ROI para ranging embarcado; para comparar HAGVNet com métodos concorrentes em SceneFlow e KITTI; para discutir deployment com TensorRT FP16 no Jetson Orin Nano Super.
**Suporta argumentos sobre:** Stereo matching leve para plataformas de baixo custo/energia, prior geométrico hierárquico (HAGV) para estabilidade em regiões de baixa textura e oclusão, ranging embarcado em tempo real para desvio de obstáculos, ConvNeXtV2-style como bloco de agregação eficiente.
**Detalhes experimentais:** Pré-treinamento SceneFlow (batch 12, AdamW, OneCycleLR 1×10⁻⁴, 90 epochs); fine-tuning KITTI 2012+2015 (500 epochs, batch 2, lr 2×10⁻⁵); augmentação: color jitter, random erasing, scaling, cropping; câmera estéreo 640×480 @ 60 FPS, baseline 7.5 cm, FOV ~89.5°; GPU de treino: NVIDIA RTX 4090; software: PyTorch 2.6.0, CUDA 12.6, cuDNN 9.5, TensorRT 10.3.0 (FP16); YOLO11n treinado em COCO + VIDVIP.
**Métricas reportadas:**
- SceneFlow EPE: HAGVNet **0.73 px** (20.08 G FLOPs, 3.78 M params) vs. StereoNet 1.10 (85.93 G) vs. HITNet 0.55 (50.23 G) vs. IINet 0.54 (90.16 G)
- KITTI 2012: 3-noc **1.87%**, 3-all **2.27%**, 4-noc **1.32%**, 4-all **1.62%**
- KITTI 2015 D1-all: HAGVNet **2.18%** vs. AANet 2.55% vs. MobileStereoNet-2D 2.83% vs. StereoNet 4.83%
- Jetson Orin Nano Super: PyTorch 101.6 ms → TensorRT FP16 **21.6 ms (46.3 FPS)**; comparativo: CoEx 63.7 ms (15.7 FPS), MobileStereoNet-2D 165.1 ms (6.1 FPS)
- YOLO11n latência TensorRT: 6.9 ms; pipeline completo end-to-end: 30 Hz a 640×480
- Field ranging (parque, 6 categorias × 5 distâncias 2–10 m): erro médio 3.52%; por distância: 1.42% (2m), 2.53% (4m), 2.72% (6m), 4.57% (8m), 6.38% (10m)
**DOI:** 10.3390/s26061988

### artigo4.pdf — Ziegler, Franke, Reitelshöfer (2025) — RGB-D Ground Segmentation (ECMR)
**Quando usar:** Para fundamentar fusão de dados RGB-D em redes neurais com encoders especializados por modalidade; para justificar uso de SAM + Grounding DINO como pipeline de anotação automática; para citar resultados de segmentação de solo em ambientes não estruturados (indoor e outdoor com baixa luz); para discutir a arquitetura de fusão mid-level com mecanismo de atenção de canal como alternativa superior à fusão tardia ou precoce; para contrastar o trade-off entre pipeline de anotação (acurácia alta, 1.57 FPS) e modelo de inferência leve (94.3 FPS, 10.6 ms); para argumentar sobre AMS em intralogística, campos ou obras.
**Suporta argumentos sobre:** Desafios de dados escassos em robótica de baixa série, fusão mid-level superior à fusão tardia/precoce em condições adversas (ganho de +0.071 IoU sobre DeepLabV3+ em outdoor de baixa luz), AMS em ambientes não estruturados (campos, obras, intralogística), automação de anotação com modelos de fundação (Grounding DINO + SAM).
**Detalhes experimentais:** 490 exemplos verificados por humanos; 269 imagens indoor (Dataset 1) + 211 imagens outdoor baixa luz (Dataset 2 — total 480 imagens de treinamento); câmera Intel RealSense D435i; hardware de referência: NVIDIA A6000 + Intel Xeon Silver 4314 (16 cores, 128 GB RAM), Ubuntu 22.04, CUDA 12.4, cuDNN 9.1.0; loss: logit-BCE; lr: 0.001; split: 35% teste; pipeline de anotação: Grounding DINO (138 ms) + SAM (485 ms) + Mask-Gen (13 ms) = 636 ms total (1.57 FPS).
**Métricas reportadas:**
- IoU Dataset 1 (indoor): Dataset Pipeline 0.917, U-Net 0.903, DeepLabV3+ 0.968, Custom Model **0.971**
- IoU Dataset 2 (outdoor): Dataset Pipeline 0.783, U-Net 0.745, DeepLabV3+ 0.834, Custom Model **0.905**
- Tempo de inferência: U-Net 4.2 ms (238.1 FPS), DeepLabV3+ 8.3 ms (120.5 FPS), Custom Model **10.6 ms (94.3 FPS)**
- Redução de 98.3% no tempo de inferência vs. pipeline de anotação (636 ms → 10.6 ms)
**DOI:** 10.1109/ECMR65884.2025.11163160

### artigo5.pdf — Shepel et al. (2022) — Occupancy Grid com Segmentação Semântica (IEEE TITS)
**Quando usar:** Para justificar o benefício de labels semânticos em mapas de ocupância (+12–19% de precisão); para fundamentar o uso de FCN-ResNet-M-OC como backbone de segmentação semântica eficiente; para discutir a geração de mapas de ocupância one-shot e acumulado com filtro Bayesiano discreto; para citar datasets (Semantic KITTI, KITTI-360, Mapillary Vistas, OpenTaganrog); para discutir classificação tripartite de células (livre, desconhecido, ocupado) e marcação dinâmica de obstáculos.
**Suporta argumentos sobre:** Vantagem semântica sobre detecção puramente geométrica, UGVs autônomos, segmentação semântica em Full HD em tempo real, limitação de falsos positivos por ruído de disparidade estéreo, deployment em Jetson Xavier.
**Detalhes experimentais:** Avaliado em Semantic KITTI (tracks 00–10), KITTI-360 (track 0010, 2688 frames), Mapillary Vistas (25k imagens, 66 classes), OpenTaganrog (>98k imagens, resolução 1924×1084, dados de LiDAR Velodyne VLP32C + câmera estéreo + INS Atlans-C RTK). Código e dataset OpenTaganrog disponíveis no GitHub (MIT License). Hardware testado: Servidor Intel Xeon 6154 32×3GHz + Tesla V100 32GB; Workstation i7-9700KF 8×3.6GHz + RTX 3070 8GB; Jetson Xavier AGX 8×2.3GHz. Otimização com TensorRT (FP16): redução de 77ms para 33ms por inferência.
**Métricas reportadas:** Mean IoU (todas classes e subconjuntos de classes relevantes para UGV), FPS, Precision e Recall de células de grade para obstáculos (por tamanho de célula: 0.2m, 0.3m, 0.4m).
**Resultado chave de ocupância:** Precisão média de 67.90% com semântica vs. 50.20% sem semântica (raw point cloud), para tamanhos de célula combinados — melhoria de +17.70 pontos percentuais. Recall ligeiramente menor com semântica (66.33% vs. 79.59%) devido à exclusão de falsos positivos do LiDAR pelo critério semântico.
**DOI:** 10.1109/TITS.2021.3133799

### artigo6.pdf — Son et al. (2021) — Mapeamento com Estéreo + ROI
**Quando usar:** Para contextualizar abordagens clássicas (SGM) antes de Deep Learning; para justificar uso de ROI na otimização do tempo de processamento; para descrever Visual SLAM.
**Suporta argumentos sobre:** Limitações de sensores acústicos e laser vs visão estéreo; mapeamento de ambientes desconhecidos.
**DOI:** 10.1109/ISCAIE51753.2021.9431769

### artigo7.pdf — Simeonov et al. (2026) — FoundationStereo + YOLO11
**Quando usar:** Para justificar uso de Transformer para estimativa de profundidade; para apresentar FoundationStereo como modelo de fundação zero-shot; para discutir integração com V2X e computação em borda para mapas HD.
**Suporta argumentos sobre:** Robustez sob condições adversas (noturno, reflexos), deployment no Jetson AGX Orin, monitoramento viário.

### artigo8.pdf — Tsai & Hsieh (2025) — YOLOv8n + SGBM para Aviso de Colisão (MDPI Electronics)
**Quando usar:** Para justificar a combinação de detector leve (YOLOv8n) com algoritmo clássico de estéreo (SGBM) como alternativa eficiente a modelos deep end-to-end para percepção de veículos; para discutir o "deployment gap" e o "generalization gap" em sistemas de percepção embarcados; para citar resultados de tempo real em Jetson AGX Orin (112–124 FPS); para comparar YOLOv8n vs. YOLOv5s vs. YOLOv7-tiny em detecção de veículos; para fundamentar uso de disparidade mediana na bounding box para estimativa robusta de profundidade; para discutir limitações de sistemas baseados apenas em visão em condições adversas (neblina, ofuscamento solar, oclusão severa).
**Suporta argumentos sobre:** Trade-off entre detecção CNN leve e Transformer para veículos autônomos embarcados, vantagem de SGBM sobre deep stereo em generalização cross-domain, aviso de colisão em ADAS, pipeline de percepção 2D+3D modular, benchmarking cross-dataset (KITTI, BDD100K, Cityscapes, ACDC).
**Detalhes experimentais:** Dataset: KITTI Vision Benchmark Suite (train/val/test splits oficiais; mAP@0.7 IoU; 3 níveis de dificuldade: Easy/Moderate/Hard); SGBM tuned: blockSize=5, P1=8×3×5², P2=32×3×5², uniquenessRatio=10, speckleWindowSize=100, speckleRange=32; resolução: 1024×512; 5 repetições independentes + IC 95% para mAP; fine-tuning YOLOv8n com cosine annealing, batch 16, input 640×640, augmentação com random flip/scaling/mosaic/color jitter.
**Métricas reportadas:**
- mAP@0.7: YOLOv8n 98.3%/89.1%/88.4% (Easy/Moderate/Hard) vs. YOLOv5s 88.17%/78.70%/69.45% vs. YOLOv7-tiny 93.52%/83.94%/73.62%
- Precisão/Recall/mAP@0.5/mAP@[0.5:0.95] de YOLOv8n: 94.5% / 94.0% / 93.3% / 89.1% (threshold conf=0.25)
- Distância (SGBM vs. LiDAR KITTI): MAE 0.45 m / RMSE 0.62 m (0–30 m); MAE 1.21 m / RMSE 1.85 m (30–60 m)
- Cross-dataset mAP (Moderate): KITTI 89.1%, BDD100K 86.7%, Cityscapes 87.4%, ACDC 84.6%, média 86.95%
- Jetson AGX Orin: 124 FPS, 32 W, <2.3 GB RAM; Desktop i9-10900K: 83 FPS, 78 W
- Comparativo baseline (Moderate mAP / Depth MAE / FPS / Model MB): YOLOv8n+SGBM **89.1 / 0.62 / 124 / 4.5** vs. RT-DETR-R18+SGBM 90.4/0.59/48/21 vs. YOLOv5+SGBM 79.5/0.93/98/14.6
**DOI:** 10.3390/electronics14214275

### artigo9.pdf — Mashhouri et al. (2022) — RL para Controle de Robô Móvel (IEEE ICCIA)
**Quando usar:** Para justificar uso de Reinforcement Learning para otimização de parâmetros de controladores PID/PD; para descrever controle sequencial com múltiplos controladores (Sequential Composition Control); para citar YOLOv4 + câmera de profundidade para detecção e estimativa de distância em ROS.
**Suporta argumentos sobre:** Controle adaptativo de robô móvel, vantagem de RL sobre auto-tuning clássico para ambientes em mudança, integração ROS + YOLO + sensor de profundidade para desvio de obstáculos.
**Detalhes experimentais:** Dataset YOLO customizado: 3.000 fotos por classe, 4 classes (humano, mesa, cadeira, vaso), resolução 416×416, 83% treino / 17% validação; câmera Intel RealSense D435i (alcance 0.3–3 m, resolução profundidade até 1280×720, RGB 1920×1080); trajetória: 3 retas + 2 rotações de 90°.
**Métricas reportadas:** Erro de detecção de distância <1% (14 mm e 2 mm para cadeira e pessoa); erro translacional máximo 0.005 m; erro rotacional máximo 0.6°.
**DOI:** 10.1109/ICCIA54998.2022.9737166

### artigo10.pdf — Li et al. (2023) — StereoVoxelNet
**Quando usar:** Para justificar representação por voxels em vez de nuvem de pontos densa; para citar resultados de detecção a 32m com 2% do custo computacional; para fundamentar uso de octrees para poda de espaço seguramente irrelevante.
**Suporta argumentos sobre:** Eficiência computacional em detecção de obstáculos, robustez de abordagem end-to-end, dataset indoor de robótica.
**Nota sobre arquivo:** O arquivo no disco possui extensão dupla — o nome real é **artigo10.pdf.pdf**. Ao acessar o arquivo, considerar este nome de arquivo correto no sistema de arquivos.
**DOI:** 10.1109/ICRA48891.2023.10160924

---

## 9. OBSERVAÇÕES IMPORTANTES

- **artigo8.pdf foi substituído**: O arquivo anterior era um placeholder errado (duplicata do artigo9). O artigo8.pdf atual é um paper completamente diferente: Tsai & Hsieh (2025), "A Real-Time Collision Warning System for Autonomous Vehicles Based on YOLOv8n and SGBM Stereo Vision", MDPI Electronics, DOI 10.3390/electronics14214275. Conteúdo lido e verificado na íntegra (20 páginas).

- **artigo9.pdf** contém o paper de Mashhouri et al. (IEEE ICCIA 2022), "Reinforcement Learning based Sequential Controller for Mobile Robots with Obstacle Avoidance" — confirmado por leitura direta. Todas as referências anteriores a "artigo8/9" como sendo Mashhouri et al. foram corrigidas para "artigo9".

- **artigo3.pdf e artigo4.pdf — CORREÇÃO (12/06/2026)**: Em análise anterior, ambos os arquivos foram incorretamente tratados como duplicatas do mesmo paper (Ziegler et al., ECMR 2025). A verificação direta dos PDFs confirma que são artigos completamente distintos:
  - **artigo3.pdf** = Ruan, Weng, Yuan, Jin, Zhou (2026), "Lightweight Stereo Vision for Obstacle Detection and Range Estimation in Micro-Mobility Vehicles", MDPI Sensors, DOI 10.3390/s26061988. Foco: HAGVNet (rede leve de stereo matching com HAGV + ConvNeXtV2) + pipeline YOLO11n + ranging embarcado no Jetson Orin Nano Super. 14 páginas, lido integralmente em 12/06/2026.
  - **artigo4.pdf** = Ziegler, Franke, Reitelshöfer (2025), "Mobile Robot Environment Perception: Adaptable Real-Time Neural Network Architecture for RGB-D Ground Segmentation", ECMR/IEEE, DOI 10.1109/ECMR65884.2025.11163160. Foco: segmentação de superfície navegável com fusão mid-level U-Net + DeepLabV3+ + atenção de canal + pipeline SAM + Grounding DINO. 7 páginas, lido integralmente.
  Todas as referências cruzadas na base foram corrigidas para refletir esta distinção.

- **artigo2.pdf completo (SoutheastCon 2025, Acquaah et al.)**: Conteúdo agora disponível na íntegra. Destaques não presentes antes: (1) hardware real descrito — Jetson Xavier NX + Arduino Mega 2560 + RealSense D435; (2) 25 testes documentados em mat Quanser de self-driving car; (3) falha de 50% com limiar 0.4m em curvas, resolvida com 0.6–0.8m; (4) pipeline de processamento YOLO com NMS, filtragem mediana na bounding box e publicação via ROS message.

- **artigo5.pdf completo (IEEE TITS 2022, Shepel et al.)**: Conteúdo agora disponível na íntegra (11 páginas). Destaques: (1) FCN-ResNet-M-OC descrito completamente com arquitetura de OCR module; (2) tabelas comparativas extensas de IoU em Mapillary e KITTI-360 contra HRNet+OCR, DeepLabV3+, SegFormer, ENet, PsPNet; (3) Algoritmo 1 de geração de grade de ocupância com semântica descrito formalmente; (4) comparação direta com grade sem semântica: +12–19% de precisão (média +17%); (5) dataset OpenTaganrog criado pelos autores, disponível publicamente (MIT License) com >98k frames de câmera estéreo + LiDAR Velodyne VLP32C + INS Atlans-C RTK; (6) benchmark em 3 plataformas: servidor V100, workstation RTX 3070 e Jetson Xavier AGX com otimização TensorRT FP16.

- **artigo3.pdf completo (MDPI Sensors 2026, Ruan et al.)**: Conteúdo lido integralmente em 12/06/2026 (14 páginas). Paper distinto do artigo4. Destaques: HAGVNet com backbone MobileNetV2 + BiFPN + HAGV (prior geométrico coarse-to-fine) + ConvNeXtV2-style 2D cost aggregation; EPE 0.73 SceneFlow, D1-all 2.18% KITTI 2015 (20.08 G FLOPs); deployment TensorRT FP16 no Jetson Orin Nano Super (46.3 FPS); pipeline completo YOLO11n + HAGVNet + depth fusion a 30 Hz; field ranging em parque com erro médio 3.52% em 2–10 m.

- **Status de completude dos PDFs:**
  - artigo2.pdf: completo (6 páginas, SoutheastCon 2025, Acquaah et al.)
  - artigo3.pdf: completo (14 páginas, MDPI Sensors 2026, Ruan et al.) — HAGVNet para micro-mobilidade; lido integralmente em 12/06/2026
  - artigo4.pdf: completo (7 páginas, ECMR 2025, Ziegler et al.) — RGB-D ground segmentation; distinto do artigo3
  - artigo5.pdf: completo (11 páginas, IEEE TITS 2022, Shepel et al.)
  - artigo8.pdf: completo (20 páginas, MDPI Electronics 2025, Tsai & Hsieh) — lido integralmente em 12/06/2026
  - artigo9.pdf: completo (5 páginas, IEEE ICCIA 2022, Mashhouri et al.) — lido integralmente em 12/06/2026
  - artigo1.pdf, artigo6.pdf, artigo10.pdf: status de completude não re-verificado
