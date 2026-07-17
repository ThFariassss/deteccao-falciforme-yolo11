# Detecção de Anemia Falciforme com YOLO11

**Trabalho 2 — Introdução à Visão Computacional**
Escola Politécnica — PUCRS
Autores: Gabriel Kondach, Heitor Hack, Thiago Farias

## Sobre o projeto

Continuação direta do Trabalho 1, que detectava anemia falciforme em esfregaços
sanguíneos usando técnicas clássicas de processamento de imagens (segmentação,
descritores geométricos e regras manuais com OpenCV).

No Trabalho 2 evoluímos o sistema para uma abordagem de **deep learning**: um
modelo de detecção de objetos **YOLO11** treinado em imagens anotadas, capaz de
localizar e classificar cada célula sanguínea automaticamente — sem regras
escritas à mão. O objetivo é comparar a visão computacional clássica (T1) com a
abordagem moderna baseada em redes neurais (T2).

## Dataset

- **Fonte:** Sickle Cell Detector — Roboflow Universe
- **Licença:** CC BY 4.0
- **Tarefa:** detecção de objetos (bounding boxes)
- **Imagens:** 3.142 originais (5.338 após aumentos), 640×640
- **Divisão:** treino 4.400 · validação 320 · teste 618
- **Classes (5):** `Platelets`, `RBC` (hemácia normal), `Spherocyte`, `WBC`, `sickle cell` (falciforme)

Observação: o dataset é fortemente desbalanceado — a hemácia normal (RBC) tem
cerca de 54× mais exemplos que a célula falciforme.

## Como executar

O projeto foi desenvolvido e treinado no **Google Colab** com GPU T4.

1. Abrir `deteccao_falciforme_yolo11.ipynb` no Google Colab.
2. Ativar a GPU: *Ambiente de execução → Alterar o tipo → T4 GPU*.
3. Subir o ZIP do dataset no Google Drive e ajustar os caminhos na célula de
   **Configuração**.
4. Executar os blocos em ordem.

Para executar apenas a inferência (sem re-treinar): rodar o Bloco 1 (setup) e ir
ao Bloco 4, que carrega o modelo já treinado (`best.pt`).

### Bibliotecas

- `ultralytics` (YOLO11) — instalada pela primeira célula do notebook.
  Traz junto PyTorch, OpenCV e demais dependências.

## Estrutura do pipeline

```
Imagem do esfregaço
  → Detecção com YOLO11 (localiza + classifica cada célula)
  → Caixas anotadas (classe + confiança)
  → Avaliação do experimento (métricas + matriz de confusão)
```

## Arquivos

- `deteccao_falciforme_yolo11.ipynb` — código completo (setup, treino, avaliação, demonstração)
- `README.md` — este arquivo
- `resultados/` — saídas geradas pelo treino (gráficos, matriz de confusão, `best.pt`)

## Resultados

| Métrica | Valor |
|---|---|
| mAP@50 (todas as classes) | 0,905 |
| mAP@50-95 | 0,689 |
| Precision | 0,884 |
| Recall | 0,831 |

Desempenho por classe (mAP@50):

| Classe | mAP@50 |
|---|---|
| WBC | 0,990 |
| RBC | 0,977 |
| Spherocyte | 0,970 |
| Platelets | 0,951 |
| sickle cell | 0,660 |

### Discussão

O modelo atingiu desempenho geral alto (mAP@50 = 0,90), quase perfeito nas
classes abundantes. A célula falciforme — a classe de maior interesse clínico e
a mais rara do dataset — teve o menor desempenho (mAP 0,66; ~37% das falciformes
verdadeiras não foram detectadas). A causa é o forte desbalanceamento de classes,
uma limitação característica de modelos de deep learning treinados com poucos
exemplos de uma categoria.

Comparação com o T1: as regras geométricas do T1 eram altamente sensíveis (e
super-detectavam falciformes), enquanto o modelo do T2 é mais específico, mas
perde parte das células raras. Os dois métodos erram em direções opostas.

### Melhorias futuras

- Balanceamento de classes (oversampling/aumento direcionado da classe falciforme).
- Modelo maior (YOLO11s) ou mais épocas de treino.
- Conjunto de teste dedicado a falciformes para avaliação clínica mais precisa.

## Créditos

Dataset "Sickle Cell Detector" por researchMethodology (Roboflow Universe), CC BY 4.0.
Modelo YOLO11 por Ultralytics.
