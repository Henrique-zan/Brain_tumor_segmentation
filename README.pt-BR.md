# README — Segmentação de Tumores Cerebrais (BraTS 2020/2024)

🇺🇸 [Read in English](README.md) | 🇧🇷 Português

---

Este repositório contém as informações sobre os datasets e os experimentos associados ao nosso artigo do [SIBGRAPI 2026](https://sibgrapi.sbc.org.br/2026/):

- **On the Role of MRI Sequences in Cross-Dataset Generalization for Brain Tumor Segmentation**

Artigo disponível no [IEEE Xplore](https://ieeexplore.ieee.org/document/11799158) e no [arXiv](https://arxiv.org/abs/2608.29944)


## 1) Visão geral do trabalho
Este repositório organiza todos os códigos e artefatos usados para avaliar o impacto das diferentes sequências de RM (T1n, T1c, T2w, T2f/FLAIR) em cenários cross-dataset entre BraTS 2020 e BraTS 2024.  

A estrutura foi pensada para:  
- **Criar e visualizar** os splits dos datasets (train/val/test).  
- **Treinar** modelos (baseline e mixdataset) por sequência.  
- **Inferir/avaliar cross-dataset** (treina em A → testa em B e vice-versa) por sequência.  
- **Fine-tuning (ajuste fino)** do modelo cross-dataset em frações crescentes do dataset alvo (adaptação de domínio) para a sequência T2f/FLAIR.  
- **Consolidar resultados** (métricas globais e por quartil de tamanho do tumor) e mostrar exemplos visuais por sequência.

> Em resumo, o repositório guia o fluxo completo: preparação de dados → treinamento → inferência → fine-tuning → análise e tabela final de resultados.

---

## 2) Bases de dados
- **BraTS 2020**: Base do desafio BraTS edição 2020 amplamente utilizada na literatura, pode ser encontrada no link:  
https://www.med.upenn.edu/cbica/brats2020/data.html  
ou  
https://www.kaggle.com/datasets/awsaf49/brats2020-training-data

- **BraTS 2024**: Base do desafio BraTS edição 2024 amplamente utilizada na literatura, pode ser encontrada no link: 
https://www.synapse.org/Synapse:syn53708249/wiki/626323

> **Observação:** Baixe os dados brutos, mantenha a organização por paciente/sequência/máscara, e a nomenclatura original para reprodutibilidade.

> **Equivalência dos nomes das sequências:** Entre as bases existem divergências entre os nomes das sequências, para isso criamos um mapa de equivalência para melhor compreensão:
```python
SEQ_KEYS_2024 = ["t1n","t1c","t2w","t2f","seg"]
SEQ_KEYS_2020 = ["t1","t1ce","t2","flair","seg"]
```
---

## 3) Estrutura do projeto

```
.
├─ .gitignore
├─ Artigo.pdf
├─ Poster.pdf
├─ README.md                                # Inglês
├─ README.pt-BR.md                          # Português
├─ environment_conda.yaml
├─ resultados.xlsx
├─ splits.pdf
├─ experimentos/
│  ├─ Dataset_viz_allslices_dataset_creation.ipynb
│  ├─ baseline2020_*.ipynb                  # 4 notebooks (um por sequência)
│  ├─ baseline2024_*.ipynb                  # 4 notebooks
│  ├─ crossdataset_20_24_*.ipynb            # 4 notebooks
│  ├─ crossdataset_24_20_*.ipynb            # 4 notebooks
│  ├─ finetuning_20_24_T2f_FLAIR_10_fracoes.ipynb  # fine-tuning em 10 frações
│  ├─ finetuning_24_20_T2f_FLAIR_10_fracoes.ipynb  # fine-tuning em 10 frações
│  ├─ mixdataset_full_2020_2024_*.ipynb     # 4 notebooks 
│  ├─ mixdataset2020_*.ipynb                # 4 notebooks 
│  ├─ mixdataset2024_*.ipynb                # 4 notebooks 
│  └─ modelos_treinados/                    # pesos (.pt) salvos por experimento

```
**Resumo do notebook de separação / visualização e dos 30 notebooks de experimentos:**
- **Separação / viz** — 1 notebook (Separa todas as sequências e todos os experimentos).  
- **Baseline** — 8 notebooks (4 seq. Treino e teste no 2020; 4 seq. Treino e teste no 2024).  
- **Crossdataset** — 8 notebooks (4 seq. Treino no 2020 e teste no 2024; 4 seq. Treino no 2024 e teste no 2020).  
- **Mixdataset** — 12 notebooks  (4 seq. Treino misto no 2020 + 2024 e testes no 2020 + 2024 (Full) e separados no 2020 e 2024).  
- **Fine-tuning** — 2 notebooks (apenas T2f/FLAIR: 2020→2024 e 2024→2020, cada um ajustado em 10 frações de dados).

Todos os experimentos têm nomes autoexplicativos indicando cenário e sequência com a estrutura: cenário - dataset - sequência.  
Os pesos treinados ficam em `experimentos/modelos_treinados/`.

---
## 4) O que faz cada notebook
> **Observação:** Todos os notebooks estão rodados e todas as etapas estão demonstradas comprovando os resultados obtidos.
---

### 4.1) Notebook de **separação e visualização**
**Arquivo:** `Dataset_viz_allslices_dataset_creation.ipynb` 

**Parâmetros típicos para carregamento das bases:** 
```python
base_path_20 = r"C:\Users\dados\Downloads\path_brats2020"
base_path_24 = r"C:\Users\dados\Downloads\path_brats2024"

```

**Parâmetros típicos para a saída dos splits:** 
```python
VAR_CENARIO = r"D:\all_slices_dataset\split_a_ser_utilizado"
```
**Etapas:**
- **Carregamento** das bases BraTS 2020/2024.  
- **Visualização** de imagens (amostras por sequência) e verificação de shapes.  
- **Separação em splits** (70-15-15) por pacientes, gravando em pastas separadas por split e sequência.  
- **Criação de metadata** (CSV) por split e cenário.  
- **Contagem de imagens** por split e por cenário de testes.  
- **Verificação de duplicatas** de pacientes dentro de outro Split evitando testar com imagens utilizadas no treino.

---

### 4.2) Notebooks de **treino**  
**Cenários:** Baseline (2020, 2024) e Mixdataset_full  

**Parâmetros típicos:**
```python
VAR_CENARIO = r"D:\all_slices_dataset\split_a_ser_utilizado"
SEQ = "sequencia"    
MASK = "mascara"
```
**Etapas:**
- **Carregamento** dos splits das imagens (treino, validação e teste)
- **CUDA**: conexão/verificação de GPU.  
- **Resumo** dos tamanhos dos splits e shapes (imagens e máscaras).  
- **Plots** de imagem + máscara + overlay.  
- **Checagem de paths** carregados.  
- **Modelo**: definição da **Res-UNet**.  
- **Métricas & Loss**: definição das métricas de avaliação e função LOSS.  
- **Configuração de treino** (épocas, LR e early-stopping).  
- **Loop de treino**: salvamento de pesos e logs de treino.  
- **Teste unitário** + plot de um exemplo.  
- **Exemplos visuais**: 2 melhores, 4 aleatórios, 2 piores.  
- **Análise por quartil** do tamanho do tumor (métricas por quartil).  
- **Avaliação completa** do teste com cálculo das métricas relevantes.

---

### 4.3) Notebooks de **inferência**  
**Cenários:** Crossdataset (2020→2024; 2024→2020) e Mixdataset (testes 2020 e 2024)  

**Parâmetros típicos:**
```python
VAR_CENARIO = r"D:\all_slices_dataset\split_a_ser_utilizado"
SEQ = "sequencia"       
MASK = "mascara"
```
**Etapas:**
- **Carregamento** do split das imagens (apenas teste)
- **CUDA**: conexão/verificação de GPU.  
- **Resumo** do split de teste e shapes (imagens e máscaras).  
- **Plots** de imagem + máscara + overlay.    
- **Checagem de paths** carregados.  
- **Modelo**: definição da **Res-UNet**. 
- **Métricas**: definição das métricas de avaliação.    
- **Carregamento de pesos** treinados.  
- **Teste unitário** + plot de um exemplo.  
- **Exemplos visuais** (2 melhores, 4 aleatórios, 2 piores).  
- **Análise por quartil** do tamanho do tumor (métricas por quartil).  
- **Avaliação completa** do teste com cálculo das métricas relevantes.

---

### 4.4) Notebooks de **fine-tuning**
**Cenário:** Adaptação de domínio para a sequência **T2f/FLAIR**, nos dois sentidos (2020→2024 e 2024→2020).

**Arquivos:** `finetuning_20_24_T2f_FLAIR_10_fracoes.ipynb`, `finetuning_24_20_T2f_FLAIR_10_fracoes.ipynb`.

**Parâmetros típicos (sentido 2020→2024):**
```python
CROSS_2020_2024       = r"D:\all_slices_dataset\crossdataset_2020_2024"
FINETUNING_2024_TRAIN = r"D:\all_slices_dataset\finetuningdataset2024\train"
FINETUNING_2024_VAL   = r"D:\all_slices_dataset\finetuningdataset2024\val"
SEQ  = "t2f"
MASK = "seg"
FT_PCTS = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]      # 10 frações de dados (10%–100%)
```

**Etapas:**
- **Carregamento** do split de teste cross-dataset e do split de fine-tuning do dataset alvo (treino/val).  
- **CUDA**: conexão/verificação de GPU.  
- **Resumo** dos tamanhos dos splits e shapes (imagens e máscaras).  
- **Plots** de imagem + máscara + overlay.  
- **Modelo**: definição da **Res-UNet** e carregamento dos pesos baseline cross-dataset.  
- **Loop de fine-tuning** sobre frações crescentes de dados (`FT_PCTS`), salvando um checkpoint por fração.  
- **Exemplos visuais** (2 melhores, 4 aleatórios, 2 piores).  
- **Análise por quartil** do tamanho do tumor (métricas por quartil).  
- **Avaliação completa** do teste por fração com cálculo das métricas relevantes (Dice, IoU).

---
### 4.5) Variáveis-chave (paths e sequência)
Nos notebooks, as variáveis mudam conforme o experimento. As variáveis padrão são:
- **`VAR_CENARIO`**: `BASELINE_2020`, `BASELINE_2024`, `CROSS_2024_2020`, `CROSS_2020_2024`, `MIXDATASET_FULL`, `MIXDATASET_2020`, `MIXDATASET_2024` 
- **`SEQ`**: `"t1n"-"t1" | "t1c"-"t1ce" | "t2w"-"t2" | "t2f"-"flair"`  
- **`MASK`**: `"seg"`  (nome padrão para todos)

---
## 5) Tabela de referência dos notebooks

| Cenário        | Treino em | Teste em | Sequências (4)                  | Nº notebooks |
|----------------|-----------|----------|---------------------------------|--------------|
| Baseline_2020  | 2020      | 2020     | T1n, T1c, T2w, T2f              | 4            |
| Baseline_2024  | 2024      | 2024     | T1n, T1c, T2w, T2f              | 4            |
| Cross_20→24    | 2020      | 2024     | T1n, T1c, T2w, T2f              | 4            |
| Cross_24→20    | 2024      | 2020     | T1n, T1c, T2w, T2f              | 4            |
| Mix_full       | 2020+2024 | 2020+2024| T1n, T1c, T2w, T2f              | 4            |
| Mix_2020       | 2020+2024 | 2020     | T1n, T1c, T2w, T2f              | 4            |
| Mix_2024       | 2020+2024 | 2024     | T1n, T1c, T2w, T2f              | 4            |
| Finetune_20→24 | 2020 base + frações 2024 | 2024 | T2f               | 1            |
| Finetune_24→20 | 2024 base + frações 2020 | 2020 | T2f               | 1            |

> As linhas de fine-tuning cobrem apenas a sequência **T2f/FLAIR**; cada sentido é ajustado em 10 frações de dados (10%–100%).

---
## 6) Modelos treinados
Os pesos (checkpoints) são salvos em `experimentos/modelos_treinados/`, seguindo a convenção de nome usada nos notebooks com um `best` na frente.

Exemplo: `best_BASELINE2020_T1c_T1ce.pt`

Os checkpoints de fine-tuning ainda trazem a porcentagem da fração de dados como sufixo, ex.: `best_FINETUNING20_24_FLAIR_T2F_100.pt` (modelo ajustado com 100% dos dados de treino do dataset alvo).

---
## 7) Tabela de resultados e imagem ilustrativa dos splits
O arquivo `resultados.xlsx` contém uma síntese de todos os resultados das métricas globais coletados nos experimentos.

O arquivo `splits.pdf` apresenta uma ilustração explicativa dos cenários testados no projeto.

---
## 8) Artigo e Poster de apresentação da pesquisa
O arquivo `Artigo.pdf` contém as etapas de desenvolvimento e as conclusões do trabalho, apresentadas de forma acadêmica e detalhada.

O arquivo `Poster.pdf` apresenta os principais pontos do projeto de maneira resumida e de rápida compreensão.

---
## 9) Reprodutibilidade
-  Configurar o ambiente com o arquivo `.yaml`
-  Baixar as bases BraTS 2020/2024.  
-  Ajustar variáveis de Path nos notebooks.  
-  Executar `Dataset_viz_allslices_dataset_creation.ipynb` para criar splits/metadata.  
-  Rodar os notebooks de treino para gerar os pesos e já testar os cenários respectivos.  
-  Rodar os notebooks de inferência que usam os pesos dos notebooks de treino para testar os cenários.
-  Rodar os notebooks de fine-tuning (T2f/FLAIR) para adaptar o modelo cross-dataset em frações do dataset alvo.

---
## 10) Citação

Se você utilizar nosso código ou considerar nosso trabalho útil em sua pesquisa, por favor cite nosso artigo:

- H. Z. Grande, J. G. Pitol, L. B. Schuck, R. V. Serenato, R. Laroca, A. G. Hochuli, "On the Role of MRI Sequences in Cross-Dataset Generalization for Brain Tumor Segmentation," in Conference on Graphics, Patterns and Images (SIBGRAPI), pp. 1-6, 2026.

```bibtex
  @inproceedings{grande2026role,
    title = {On the Role of {MRI} Sequences in Cross-Dataset Generalization for Brain Tumor Segmentation},
    author = {Henrique Zan Grande and Jo\~{a}o G. Pitol and Lucas B. Schuck and Rafael V. Serenato and Rayson Laroca and Andre Gustavo Hochuli},
    year = {2026},
    booktitle = {Conference on Graphics, Patterns and Images (SIBGRAPI)},
    volume = {},
    number = {},
    pages = {1-6},
    doi = {10.1109/SIBGRAPI72550.2026.11799158},
    issn = {},
  }
```
---
## 11) Contato

Por favor, entre em contato com Henrique Zan Grande (henrique.zgrande@ppgia.pucpr.br) para dúvidas ou comentários.
