# Artigo 1

Baseado em câmera estéreo principalmente, faz detecção de objetos e estimativa de profundidade, estimando BB 3D e calculando se centro para um robô, com braço robótico pegar objetos.

Processamento ou ocorre em um Raspberry Pi 4, ou em um computador Host, de configurações desconhecidas. Geração do mapa é feito no hardware da câmera, 
`Intel RealSense D435i`.

Segmentação/Detecçõ é feita no Raspberry, mas não há retorno de quantos Hz o sistema roda

Usa ROS, não fala qual

Como é um Robô `indoor`, talvez não precise de uma frequência muito alta de operação mesmo

Fala que tem LiDAR, mas ele sequer é explorado, e, realmente, a câmera é o sensor principal aqui

Estima-se o tamanho do objeto, eu vou colocar profundidade padrão para cada `BB` de cada `Classe`

Estratégia para determinar coordenadas 3D da BB não é parecida com a minha

Rede usada para Detecção/Segmentação:

```console
MobileNet Single
Shot Detector (SSD) from TensorFlow’s Model Zoo, trained
on Microsoft’s COCO dataset
```

# Artigo 2

Imagem de profundaide entregue registrada igual a ZED, ou seja, já tem seus pixels perfeitamente alinhados com uma imagem RGB de uma das lentes

Estimam profundidade baseado em uma quantidade de pixels presente na região centrla da imagem, tirando a mediana de suas distâncias, já que só utilizam BB 2D

Usam ROS em um `Nvidia Jetson Xavier NX`

A câmera utilizada é `Intel RealSense Depth Camera D435`, cuspindo dados a 30 FPS

Rede usada para Detecção, não há segmentação:

```console
Yolo V5
```

Veem como pontos de melhoria:

* Fusão de Câmera com outros sensores

* Melhoria no algoritmo de estimar profundidade

* Desenvolvimento/Melhoria de algoritmos para filtragem de dados da `Depth Image`

Artigo interessante de ler talvez:

```console
S. R. Bista, B. Ward, and P. Corke, “Image-Based Indoor Topological
Navigation with Collision Avoidance for Resource-Constrained Mobile
Robots,” J. Intell. Robot. Syst., vol. 102, no. 3, p. 55, Jul. 2021, doi:
10.1007/s10846-021-01390-6.
```

# Artigo 4

Propòem um modelo de rede, uma fusão entre `U-Net`, que processa `Depth Images` e é geralmente usada em aplicações biomádicas, 
e a `DeepLabV3+`, para imagens `RGB`. 

O modelo recebe Depth Images e RGB Images para se fazer a segmentação.

Grande foco em como automatizaram e facilitaram a geração de datasets

Não usam ROS

Câmera utilizada é a `Intel RealSense D435i`

No que diz respeito à robótica móvel, propõem que uma versão mais leve dos modelos seja utilizada, atingindo até `96 FPS`, mas sem especificar o hardware,
podendo ser a mesma máquina que citaram no processo do dataset:

* `NVIDIA A6000 GPU`
* `Intel Xeon Silver 4314 com 16 Cores`
* `128 GB de RAM`

# Artigo 6

Foco em reduzir tempo para estimativa da posição de objetos a partir de ROI, na qual se realiza a segmentação

Foco em SLAM principalmente também 

Não usa modelo para detectar ou segmentar objetos, nem mesmo usa a imagem RGB para tal, estas só servem para gerar o mapa de profundidade.
A presença ou não de um objeto é entendida meramente varrendo o mapa de profundidade gerado para a ROI, checando os dados dos pixels presentes nela.
Não há sequer classificação, daí a possibilidade de não se utilizar GPU

Tempo de processamento bons e custo detalhado de cada módulo exibidos, sendo o mais custoso o de mapeamento em si, e o segundo mais custoso, 
o cáluclo do mapa de disparidade para a ROI. Robot Mapping engloba a estimativa de posição de cada pixel, transformação para 3D, e cálculo da estima
tiva de posição para o robô, já que o objetivo aqui é SLAM sobretudo 

Utilizou-se duas câmeras para se ter visão Estereo, tanto que uma das melhorias citadas é comprar uma câmera que já cuspa o `Depth Map`

Não se utilizou GPU, já que a máquina de referência foi:

* `Intel Core i5-6200U CPU @ 2.30GHz`
* `12GB RAM`
* `Matlab R2019b`

Não consegui entender como ele deixou embarcado já que aparentemente ele estava usando um notebook para rodar o algoritmo principal no Matlab, 
enquanto o Arduino era pra justamente controlar o Robô e executar os comandos de atuação vindos da navegação

Realiza um mapeamento que não é focado em saber o que tem no espaço, mas sim se tem algo no espaço, e onde está, construindo um mapa mesmo, como é o propósito do SLAM
