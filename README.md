# Micro RAG on SciFact

Проект для сравнения retrieval- и RAG-подходов на датасете **SciFact**:
- `BM25` retrieval
- `Dense` retrieval (sentence-transformers)
- `Hybrid` retrieval (fusion BM25 + Dense)
- генерация ответов с контекстом (RAG) и без контекста (closed-book)
- анализ качества и латентности

## Структура

- `notebooks/` — основной пайплайн в Jupyter Notebook.
- `data/` — сырые и подготовленные данные SciFact (локально, без коммита).
- `runs/` — артефакты экспериментов (метрики, предсказания, графики, отчеты).

## Пайплайн ноутбуков

1. `01_download_scifact.ipynb` — загрузка корпуса и запросов.
2. `02_prepare_data.ipynb` — подготовка таблиц и qrels.
3. `03_bm25_retrieval.ipynb` + `04_bm25_metrics.ipynb` — BM25 и оценка.
4. `05_dense_retrieval.ipynb` + `06_dense_metrics.ipynb` — Dense и оценка.
5. `07_hybrid_retrieval.ipynb` + `08_hybrid_metrics.ipynb` — Hybrid и оценка.
6. `09_summary_metrics.ipynb` — сводное сравнение retrieval-метрик.
7. `10_rag_generation.ipynb` — RAG-генерация (top1/top3/top5).
8. `11_closed_book_baseline.ipynb` — генерация без контекста.
9. `12_rag_vs_closed_book_analysis.ipynb` + `13_manual_error_analysis.ipynb` — анализ результатов.

## Текущие retrieval-метрики

По файлам в `runs/*/metrics.json`:

| Method | Recall@1 | Recall@3 | Recall@5 | Recall@10 | MRR@10 | Queries |
|---|---:|---:|---:|---:|---:|---:|
| BM25 | 0.1217 | 0.1605 | 0.1722 | 0.1921 | 0.1441 | 1109 |
| Dense | 0.5212 | 0.6961 | 0.7583 | 0.7971 | 0.6209 | 1109 |
| Hybrid | 0.5482 | 0.7133 | 0.7656 | 0.8314 | 0.6432 | 1109 |

## Установка

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Запуск

```bash
jupyter lab
```

Открывайте ноутбуки в порядке из раздела "Пайплайн ноутбуков".

## Важно

- В ноутбуках `10_rag_generation.ipynb` и `11_closed_book_baseline.ipynb` используется локальный endpoint:
  - `http://localhost:5001/api/v1/generate`
- Перед запуском generation-части убедитесь, что сервер LLM поднят и доступен.
