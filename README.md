---
title: Luật Lao Động AI - Genius RAG
emoji: ⚖️
colorFrom: blue
colorTo: indigo
sdk: streamlit
sdk_version: "1.35.0"
app_file: app.py
pinned: false
---

# ⚖️ Luật Lao Động AI — Genius RAG

Trợ lý hỏi–đáp **Luật Lao Động Việt Nam** dựa trên kiến trúc **RAG (Retrieval-Augmented Generation)** end-to-end. Người dùng đặt câu hỏi bằng tiếng Việt tự nhiên (thử việc, hợp đồng, làm thêm giờ, nghỉ phép, sa thải, kỷ luật...) và nhận về câu trả lời **có trích dẫn nguồn minh bạch**, được truy xuất trực tiếp từ văn bản pháp luật gốc.

> Mục tiêu: giúp người lao động — đặc biệt là người trẻ mới đi làm — hiểu đúng quyền lợi của mình mà không bị "ảo giác" (hallucination) như khi hỏi chatbot thông thường.

---

## ✨ Tính năng chính

- **Hybrid Retrieval** — kết hợp *semantic search* (dense, cosine similarity trên ChromaDB) và *lexical search* (BM25) rồi hợp nhất bằng **Reciprocal Rank Fusion (RRF)**.
- **Reranking** — chấm lại độ liên quan bằng cross-encoder / MMR / RRF để đẩy điều luật đúng lên đầu.
- **Vectorless Fallback** — khi hybrid search không đủ tự tin (điểm cosine gốc < ngưỡng), pipeline tự động chuyển sang truy xuất theo cấu trúc tài liệu kiểu **PageIndex**.
- **Generation có Citation** — sắp xếp lại context để tránh *lost-in-the-middle*, ép LLM trích dẫn nguồn `[Nguồn, Năm]` và từ chối trả lời khi thiếu bằng chứng.
- **Giao diện Streamlit** — chat trực quan, hiển thị nguồn tham khảo, kèm tab **so sánh 4 phương pháp retrieval** trên cùng một câu hỏi.
- **Bộ đánh giá A/B** — golden dataset 20 câu hỏi luật lao động + pipeline benchmark (offline proxy hoặc RAGAS chính thức).

---

## 🏗️ Kiến trúc pipeline

```
Văn bản luật (PDF) ─┐
                    ├─▶ Convert Markdown ─▶ Chunking + Embedding ─▶ ChromaDB Index
Bài viết/tin tức ───┘        (MarkItDown)     (bge-m3, 1024-dim)

                    ┌─▶ Semantic Search (dense)  ─┐
   Câu hỏi  ───────▶│                             ├─▶ Merge (RRF) ─▶ Rerank ─┐
                    └─▶ Lexical Search (BM25)   ──┘                          │
                                                                             ▼
                          score cosine < threshold ? ──yes──▶ PageIndex Fallback
                                                                             │
                                                                             ▼
                        Reorder context ─▶ LLM (có citation) ─▶ Câu trả lời + Nguồn
```

Pipeline được chia thành các module độc lập trong `src/` (thu thập → chuẩn hoá → index → truy xuất → sinh câu trả lời), cho phép test và thay thế từng phần dễ dàng.

---

## 📁 Cấu trúc thư mục

```
.
├── app.py                          # Streamlit chatbot (giao diện chính)
├── requirements.txt
├── .env.example                    # mẫu khai báo API key
├── data/
│   ├── landing/                    # dữ liệu thô: PDF luật + JSON tin tức
│   └── standardized/               # dữ liệu đã convert sang Markdown
├── chroma_db/                      # vector store đã index (sinh ra khi chạy)
├── src/
│   ├── task1_collect_legal_docs.py # tải văn bản luật gốc (chinhphu.vn)
│   ├── task2_crawl_news.py         # crawl bài viết/giải thích luật
│   ├── task3_convert_markdown.py   # PDF/JSON → Markdown (MarkItDown)
│   ├── task4_chunking_indexing.py  # chunking + embedding + index ChromaDB
│   ├── task5_semantic_search.py    # dense retrieval (cosine)
│   ├── task6_lexical_search.py     # sparse retrieval (BM25)
│   ├── task7_reranking.py          # cross-encoder / MMR / RRF
│   ├── task8_pageindex_vectorless.py # vectorless fallback
│   ├── task9_retrieval_pipeline.py # pipeline truy xuất hoàn chỉnh + fallback
│   ├── task10_generation.py        # sinh câu trả lời có citation
│   └── supervisor.py               # điều phối song song các worker (nâng cao)
├── evaluation/
│   ├── golden_dataset.json         # 20 cặp Q&A luật lao động
│   ├── eval_pipeline.py            # benchmark A/B (offline proxy hoặc RAGAS)
│   └── results.md                  # báo cáo kết quả đánh giá
└── tests/
    └── test_individual.py          # unit test cho từng module pipeline
```

---

## 🚀 Cài đặt & Chạy

### 1. Cài dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Khai báo API key

```bash
cp .env.example .env
```

Sau đó điền API key vào `.env` (tối thiểu cần một trong các key LLM):

| Biến | Bắt buộc | Dùng cho |
|------|:--------:|----------|
| `OPENROUTER_API_KEY` | ✅ (khuyên dùng) | Sinh câu trả lời (có model miễn phí `:free`) |
| `OPENAI_API_KEY` | tùy chọn | Fallback khi OpenRouter bị rate limit |
| `GEMINI_API_KEY` | tùy chọn | Fallback thứ hai |
| `PAGEINDEX_API_KEY` | tùy chọn | Vectorless retrieval (Task 8) |
| `JINA_API_KEY` | tùy chọn | Cross-encoder reranking qua Jina API |

### 3. Build index (lần đầu)

```bash
python -m src.task3_convert_markdown   # chuẩn hoá tài liệu sang Markdown
python -m src.task4_chunking_indexing  # chunk + embed + index vào ChromaDB
```

### 4. Chạy chatbot

```bash
streamlit run app.py
```

Mở trình duyệt tại địa chỉ Streamlit hiển thị (mặc định `http://localhost:8501`).

---

## 📊 Đánh giá (Evaluation)

Bộ đánh giá so sánh hai cấu hình retrieval (BM25 vs PageIndex) trên golden dataset.

```bash
# Chế độ offline proxy (deterministic, không cần LLM judge)
python -m evaluation.eval_pipeline --mode offline --top-k 5

# Chế độ RAGAS chính thức (cần cài thêm dependency đánh giá + API key)
python -m evaluation.eval_pipeline --mode ragas --limit 5 --top-k 5
```

Kết quả được ghi ra `evaluation/results.md` với bảng điểm 4 chỉ số (Faithfulness, Answer Relevance, Context Recall, Context Precision), phân tích worst performers và đề xuất cải tiến.

---

## 🧪 Kiểm thử

```bash
pytest tests/ -v
```

Mỗi module trong pipeline có bộ test riêng (format kết quả, sắp xếp, fallback logic...).

---

## 📚 Nguồn dữ liệu

Dữ liệu mẫu trong repo được thu thập từ nguồn công khai chính thống của Việt Nam:

- **Văn bản luật** (`data/landing/legal/`): Bộ luật Lao động 2019, các Nghị định & Thông tư hướng dẫn — tải từ `chinhphu.vn`.
- **Bài viết giải thích** (`data/landing/news/`): các bài phân tích/giải đáp luật lao động từ `baochinhphu.vn`, `xaydungchinhsach.chinhphu.vn`.

> ⚠️ Đây là dự án tham khảo mang tính giáo dục. Câu trả lời của trợ lý **không thay thế tư vấn pháp lý chuyên nghiệp** — hãy đọc kỹ nội dung trích dẫn và tham khảo chuyên gia khi cần.

---

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|-----------|-----------|
| Chunking | LangChain Text Splitters |
| Embedding | `BAAI/bge-m3` (sentence-transformers) |
| Vector store | ChromaDB |
| Lexical search | `rank-bm25` |
| Reranking | Jina Reranker / MMR / RRF |
| Vectorless RAG | PageIndex |
| Document conversion | Microsoft MarkItDown |
| LLM | OpenRouter / OpenAI / Gemini (tương thích OpenAI API) |
| Giao diện | Streamlit |
| Đánh giá | RAGAS (tùy chọn) |

---

## 📖 Tài liệu tham khảo kỹ thuật

- [Crawl4AI](https://github.com/unclecode/crawl4ai) — thư viện crawl web
- [MarkItDown](https://github.com/microsoft/markitdown) — chuyển đổi tài liệu của Microsoft
- [LangChain Text Splitters](https://python.langchain.com/docs/how_to/#text-splitters) — chiến lược chunking
- [ChromaDB](https://www.trychroma.com/) — vector database
- [rank-bm25](https://github.com/dorianbrown/rank_bm25) — cài đặt BM25
- [PageIndex](https://github.com/VectifyAI/PageIndex) — vectorless RAG
- [Jina Reranker](https://jina.ai/reranker/) — cross-encoder reranking
- Liu et al. (2023), *Lost in the Middle: How Language Models Use Long Contexts*
