# Detecção e análise de pluma de fumaça (REVAP): YOLO + SAM + ERA5

Projeto final de **Modelagem Computacional** (Profa. Raquel Lobosco), Unifesp, Instituto de Ciência e Tecnologia (São José dos Campos).

**Autores:** Felipe Marinho de Figueiredo (RA 185607) e Lívia Costa da Silva (RA 177090).

## O que o projeto faz

A partir de um vídeo de morador (G1 Vale do Paraíba / TV Vanguarda) de uma pluma de fumaça da REVAP, ao amanhecer de 03/04/2026, o fluxo:

1. extrai quadros a cada 0,5 s e divide o vídeo em blocos de tempo (treino, validação e teste);
2. **detecta** a pluma com YOLO11n;
3. **segmenta** a pluma com SAM, usando a caixa do YOLO como entrada, e mede atributos em pixels (área, largura, altura, centroide, orientação);
4. estima o **deslocamento aparente** da pluma, descontando o movimento da câmera (ORB + RANSAC no terreno);
5. compara o sentido do deslocamento com o **vento do ERA5** (Copernicus) no local e horário;
6. testa se uma **super-resolução** (bicubic 2×) muda a detecção ou as máscaras.

```mermaid
flowchart LR
    V[Vídeo recortado<br/>677 quadros] --> Q[Quadros a cada 0,5 s<br/>46 quadros]
    Q --> D[Divisão em blocos de tempo<br/>24 treino / 6 val / 6 teste]
    D --> Y[YOLO11n<br/>caixa da pluma]
    Y --> S[SAM<br/>máscara + atributos]
    S --> M[ORB + RANSAC<br/>desconta a câmera]
    M --> C[Comparação com<br/>vento ERA5]
```

## Resultados principais

| Etapa | Resultado |
| --- | --- |
| YOLO, validação (6 quadros, época 60 do `results.csv`) | precisão 0,991; recall 1,000; mAP50 1,000; mAP50-95 0,880 |
| YOLO, teste (6 quadros, `best.pt`) | precisão 0,980; recall 1,000; mAP50 1,000; mAP50-95 0,875 (reproduzido em 06/12/2026; log em `runs/pluma_v1/avaliacao_teste.txt`) |
| Detecção nos 677 quadros do recorte (limiar 0,1) | 673 detectados; 4 sem detecção |
| Falsos positivos (350 quadros de céu sem pluma, limiar 0,1) | 0 detecções; maior confiança 0,0 (negativo fácil: só céu; log em `saidas/teste_ceu_sem_pluma.txt`) |
| Revisão visual das 46 máscaras do SAM | 45 aceitas; 1 reprovada (quadro 195, poste na frente) |
| Vento ERA5 (célula −23,25; −45,75, 09:00 UTC) | 1,29 m/s vindo de 13,9°; componente lateral +1,28 m/s (câmera a 100°) |
| Deslocamento compensado × vento | 37 pares; 19 com deslocamento ≥ 10 px; 10 concordam em sentido (52,6%): **inconclusivo** |
| Super-resolução bicubic 2× (6 quadros de teste) | IoU médio entre máscaras 0,9953: **sem ganho** |

O efeito esperado do vento (menos de 1 px por intervalo de 0,5 s) é menor que o ruído da medida (10 a 30 px), então os dados **não confirmam nem refutam** o vento do ERA5.

## Estrutura do repositório

A estrutura espelha a pasta `projeto_pluma` do Google Drive usada no Colab, para o notebook rodar sem ajustar caminhos.

```
.
├── Pipeline_Pluma_YOLO_SAM_ERA5_corrigido.ipynb   notebook executado (Colab, GPU T4)
├── requirements.txt
├── dataset/
│   ├── data.yaml                 configuração do dataset (classe única: pluma)
│   └── labels/{train,val,test}/  anotações no formato YOLO (36 quadros)
├── era5/era5_real.nc             vento ERA5 (u e v a 10 m), 06:00 a 10:00 UTC de 03/04/2026
├── metadados/
│   ├── revap_g1_01.json                    metadados da sequência e SHA-256 do vídeo
│   └── revap_g1_01_divisao_blocos.csv      conjunto de cada quadro
├── runs/pluma_v1/                treino do YOLO: pesos, curvas, matriz de confusão
│   ├── args.yaml, results.csv, results.png, confusion_matrix*.png, Box*_curve.png
│   ├── avaliacao_teste.txt       log da avaliação no conjunto de teste
│   └── weights/best.pt
├── saidas/                       tabelas geradas pelo notebook
│   ├── revap_g1_01_atributos.csv                atributos e revisão (colunas validada, nota_revisao)
│   ├── revap_g1_01_deslocamento_compensado.csv
│   └── revap_g1_01_super_resolucao.csv
└── experimentos/
    └── pluma_v1_20261205_233448.json            registro do experimento (sementes, versões, parâmetros)
```

## Como reproduzir

1. Copie esta pasta para `Meu Drive/projeto_pluma/` (o notebook usa `/content/drive/MyDrive/projeto_pluma`).
2. **Obtenha o vídeo**, que não está neste repositório (direitos da emissora). A fonte está em `metadados/revap_g1_01.json`. O trecho analisado vai dos quadros 350 a 1026 do original (22,6 s, 677 quadros, 29,97 fps) e deve ser salvo como `videos/pluma_recorte.mp4`.
3. Abra o notebook no Google Colab com **GPU (T4)** e execute as células em ordem.

O **treino do YOLO foi feito fora do notebook**, por uma colega do grupo. O notebook usa os pesos prontos em `runs/pluma_v1/weights/best.pt` (yolo11n com pesos pré-treinados no COCO, 60 épocas, entrada de 640 px, lote 16, semente 42, aumentos de dados padrão do ultralytics, listados em `args.yaml`).

Ambiente da última execução (do arquivo em `experimentos/`): Python 3.13, NumPy 2.4.6, pandas 2.2.3, OpenCV 4.14.0, ultralytics 8.4.227, torch 2.14.1.

## O que não está no repositório

- O vídeo original, o recorte, os quadros extraídos, as sobreposições (overlays) e o vídeo com a pluma marcada: são imagens da TV Vanguarda/G1 (vídeo de morador, creditado na tela) e foram deixadas de fora de propósito. O notebook gera os quadros, as máscaras e o vídeo a partir do recorte.
- As imagens do dataset (só as anotações `.txt`). O `data.yaml` aqui usa caminho relativo; o original apontava para a pasta do Drive.

## Limitações

- **Uma única sequência**, de uma câmera, de um dia: validação e teste têm 6 quadros cada, então as métricas do YOLO são ruidosas e otimistas. Os quadros de validação e teste têm todos pluma; os falsos positivos só foram checados em um vídeo de céu limpo, sem nuvens nem outras fumaças.
- **Câmera na mão**: o deslocamento do centroide mistura o movimento da fumaça e o da câmera; a compensação (ORB + RANSAC) é pouco confiável com zoom forte.
- **Pixels, não metros**: sem calibração, todos os atributos são aparentes.
- **ERA5**: vento a 10 m em grade de cerca de 28 km; a data (03/04/2026) vem da apresentação do vídeo e a hora (05h45 a 06h15 em Brasília) é estimada, com ±1 h. O azimute da câmera (100°) tem incerteza de ±20°.
- **Máscaras**: a revisão foi visual, sem máscaras de referência desenhadas à mão. Nos quadros 150, 165, 615 e 630 a pluma toca a borda da imagem, e nos quadros de zoom (75 a 105 e 570 a 645) os pixels não são comparáveis aos dos demais.
- Se o sentido do deslocamento coincidir com o vento, isso indica uma associação possível, não prova causalidade.

## Dados e créditos

- Vídeo: morador (Júlio Penido), exibido pela TV Vanguarda e publicado pelo [G1 Vale do Paraíba](https://g1.globo.com/sp/vale-do-paraiba-regiao/videos-link-vanguarda/video/fumaca-lancada-pela-revap-e-registrada-por-moradores-em-sao-jose-dos-campos-13519011.ghtml).
- Vento: [ERA5 hourly data on single levels from 1940 to present](https://doi.org/10.24381/cds.adbb2d47), Copernicus Climate Data Store.
- Modelos: [Ultralytics](https://github.com/ultralytics/ultralytics) (YOLO11 e SAM).
