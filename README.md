# Detecção de aroeira para a Apicultura 4.0

Código do Trabalho de Conclusão de Curso *Detecção de aroeira para a Apicultura 4.0: uma abordagem via aprendizado profundo e imageamento multiespectral* (Engenharia de Computação, Universidade de Brasília, 2026), de Nicole Ferreira Gomes, sob orientação da Profa. Dra. Renata Conciani Nunes e coorientação do Prof. Dr. Daniel Guerreiro e Silva.

O trabalho compara imagens RGB convencionais e imagens pseudo-RGB, obtidas pela fusão de bandas multiespectrais do drone DJI Mavic 3M, na detecção de indivíduos de aroeira (*Myracrodruon urundeuva*), espécie de interesse apícola do Cerrado. São avaliados os detectores YOLOv5s, YOLOv8s, YOLO11s e RT-DETR-L, com três sementes aleatórias.

## Origem do código

O pré-processamento e a fusão são adaptados do repositório [cerrado-tree-id](https://github.com/enz03/cerrado-tree-id), de Enzo Zanetti Celentano (2025), sob licença MIT. As rotinas de correção, alinhamento e fusão foram mantidas sem alteração. As adaptações deste trabalho são:

- agrupamento dos arquivos por data e número do disparo, tolerando diferença de até 1 s entre câmeras, e descarte explícito de disparos incompletos;
- registro das falhas de convergência do ECC, sem interromper o processamento;
- execução automatizada no Kaggle (instalação do ExifTool, criação de pastas, encadeamento das etapas);
- correção do download do conjunto de dados e armazenamento protegido da chave do Roboflow.

## Etapas

1. **`01_preprocessamento.ipynb`**: correção de vinhetagem e de distorção da lente, homografia do fabricante, alinhamento fino por ECC sobre mapas de bordas (gaussiano + Sobel), normalização para 8 bits e recorte de 1000 × 1000 pixels.
2. **`02_fusao.ipynb`**: geração das imagens pseudo-RGB a partir da composição vermelho-verde-NIR, com intensidade ajustada pelos sete canais do disparo.
3. **`03_treinamento.ipynb`**: treinamento e avaliação dos quatro detectores nas duas modalidades (100 épocas, 640 × 640 pixels, lote de 12, sementes 0, 1 e 2).

## Como executar

Os notebooks foram executados no Kaggle, com GPU NVIDIA Tesla T4, Ultralytics 8.4.202, PyTorch 2.11.0 e CUDA 13.0. Para reproduzir:

1. Importe os notebooks no Kaggle e ative a GPU.
2. Adicione as imagens do voo como conjunto de dados do Kaggle.
3. Cadastre a chave da API do Roboflow em "Add-ons > Secrets" com o nome `ROBOFLOW_API_KEY`.
4. Execute os notebooks na ordem.

## Dados

As imagens foram adquiridas em 6 de novembro de 2023, na região da Fercal (DF), no âmbito do projeto Apicultura Orgânica 4.0 (UnB/FAPDF).


## Como citar

GOMES, N. F. *Detecção de aroeira para a Apicultura 4.0: uma abordagem via aprendizado profundo e imageamento multiespectral*. Trabalho de Conclusão de Curso (Engenharia de Computação), Universidade de Brasília, Brasília, 2026.

## Licença

MIT. Mantém-se o aviso de copyright original de Enzo Zanetti Celentano (2025).
