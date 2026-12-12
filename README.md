AI Security Engineer Trainee – Technical Assessment
Candidate: Kunwar Kantikeya Gautam

Email: gautamkunwarkantikeya@gmail.com | GitHub: Kunwar9415 | LinkedIn: kunwar-kantikeya-gautam-819b35369
|---|
Section 1: Problem Statement 1 – Data Engineering, APIs & Databases
1. API Data Retrieval and Storage (Books REST API to SQLite)
Technical Assumptions
The remote REST endpoint returns either a direct array of book dictionaries or a JSON object under a root books key with fields title, author, and publication_year.
SQLite persistence is handled via standard library sqlite3 using parameter substitution (?) to mitigate SQL injection vulnerabilities.
Idempotency is enforced at the database layer with a composite UNIQUE(title, author) constraint, preventing duplicate entries across repeated ingestion runs.
Transient network failures and non-200 HTTP response codes are caught using requests.raise_for_status().
Python Implementation
import sqlite3
import requests
from typing import List, Dict, Any

API_URL = "https://api.example.com/v1/books"
DB_PATH = "books_catalog.db"

def fetch_books(api_url: str, timeout: int = 10) -> List[Dict[str, Any]]:
    response = requests.get(api_url, timeout=timeout)
    response.raise_for_status()
    payload = response.json()
    if isinstance(payload, dict) and "books" in payload:
        return payload["books"]
    if isinstance(payload, list):
        return payload
    raise ValueError("Unexpected API response format.")

def init_db(conn: sqlite3.Connection) -> None:
    conn.execute("""
        CREATE TABLE IF NOT EXISTS books (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            author TEXT NOT NULL,
            publication_year INTEGER,
            UNIQUE(title, author)
        )
    """)
    conn.commit()

def store_books(conn: sqlite3.Connection, books: List[Dict[str, Any]]) -> int:
    cursor = conn.cursor()
    inserted = 0
    for book in books:
        title = str(book.get("title", "")).strip()
        author = str(book.get("author", "")).strip()
        year = book.get("publication_year")
        if not title or not author:
            continue
        cursor.execute(
            """
            INSERT OR IGNORE INTO books (title, author, publication_year)
            VALUES (?, ?, ?)
            """,
            (title, author, int(year) if year is not None else None),
        )
        inserted += cursor.rowcount
    conn.commit()
    return inserted

def display_books(conn: sqlite3.Connection) -> None:
    cursor = conn.cursor()
    cursor.execute("SELECT id, title, author, publication_year FROM books ORDER BY publication_year DESC")
    rows = cursor.fetchall()
    print(f"{'ID':<4} | {'Title':<35} | {'Author':<25} | {'Year':<6}")
    print("-" * 78)
    for row in rows:
        print(f"{row[0]:<4} | {row[1][:35]:<35} | {row[2][:25]:<25} | {str(row[3] or 'N/A'):<6}")

def main() -> None:
    books = fetch_books(API_URL)
    with sqlite3.connect(DB_PATH) as conn:
        init_db(conn)
        count = store_books(conn, books)
        print(f"Inserted {count} new book records.\n")
        display_books(conn)

if __name__ == "__main__":
    main()
2. Data Processing and Visualization (Student Test Scores API & Bar Chart)
Technical Assumptions
The API payload yields individual score records under student_name (or name) and numeric score attributes on a 0–100 scale.
Any malformed, non-numeric, or null entries are systematically sanitized before computing descriptive statistics.
Visualization is generated headless via matplotlib.pyplot, adding a statistical cohort baseline and saving directly to disk as student_scores_chart.png.
Python Implementation
import requests
import matplotlib.pyplot as plt
from typing import List, Tuple

SCORES_API_URL = "https://api.example.com/v1/student-scores"
OUTPUT_IMAGE = "student_scores_chart.png"

def fetch_and_clean_scores(api_url: str) -> List[Tuple[str, float]]:
    response = requests.get(api_url, timeout=10)
    response.raise_for_status()
    records = response.json()
    if isinstance(records, dict) and "data" in records:
        records = records["data"]

    cleaned = []
    for item in records:
        name = item.get("student_name") or item.get("name")
        score = item.get("score")
        if name is not None and isinstance(score, (int, float)):
            cleaned.append((str(name).strip(), float(score)))
    if not cleaned:
        raise ValueError("No valid student score records found.")
    return cleaned

def visualize_scores(records: List[Tuple[str, float]], output_path: str) -> float:
    names = [r[0] for r in records]
    scores = [r[1] for r in records]
    avg_score = sum(scores) / len(scores)

    plt.figure(figsize=(10, 5.5))
    bars = plt.bar(names, scores, color="#2563EB", edgecolor="#1E3A8A", width=0.55)
    plt.axhline(avg_score, color="#DC2626", linestyle="--", linewidth=1.5, label=f"Average Score: {avg_score:.2f}")

    for bar, score in zip(bars, scores):
        plt.text(
            bar.get_x() + bar.get_width() / 2,
            bar.get_height() + 1.0,
            f"{score:.1f}",
            ha="center",
            va="bottom",
            fontsize=9,
        )

    plt.title("Student Test Scores vs. Cohort Average", fontsize=13, fontweight="bold")
    plt.xlabel("Student", fontsize=11)
    plt.ylabel("Test Score", fontsize=11)
    plt.ylim(0, max(105, max(scores) + 10))
    plt.xticks(rotation=30, ha="right")
    plt.legend()
    plt.tight_layout()
    plt.savefig(output_path, dpi=150)
    plt.close()
    return avg_score

def main() -> None:
    records = fetch_and_clean_scores(SCORES_API_URL)
    average = visualize_scores(records, OUTPUT_IMAGE)
    print(f"Processed {len(records)} students. Average Score: {average:.2f}")
    print(f"Bar chart saved to {OUTPUT_IMAGE}")

if __name__ == "__main__":
    main()
3. CSV Data Import to a Database (Users CSV to SQLite)
Technical Assumptions
Input files use standard UTF-8 encoding with a required header containing name and email columns.
Ingestion performs canonicalization on email fields (case-folding and basic format verification) to maintain database hygiene.
Ingestion operates in an atomic transaction utilizing ON CONFLICT(email) DO UPDATE (upsert semantics) to handle existing users without aborting batch processing.
Python Implementation
import csv
import sqlite3
from pathlib import Path

CSV_PATH = Path("users.csv")
DB_PATH = Path("users_directory.db")

def import_csv_to_sqlite(csv_file: Path, db_file: Path) -> tuple[int, int]:
    if not csv_file.exists():
        raise FileNotFoundError(f"CSV file not found: {csv_file}")

    valid_rows = []
    skipped = 0

    with csv_file.open(mode="r", encoding="utf-8-sig", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            name = (row.get("name") or "").strip()
            email = (row.get("email") or "").strip().lower()
            if not name or "@" not in email:
                skipped += 1
                continue
            valid_rows.append((name, email))

    with sqlite3.connect(db_file) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT NOT NULL UNIQUE,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        cursor = conn.cursor()
        cursor.executemany(
            """
            INSERT INTO users (name, email)
            VALUES (?, ?)
            ON CONFLICT(email) DO UPDATE SET name = excluded.name
            """,
            valid_rows,
        )
        conn.commit()
        processed = cursor.rowcount

    return processed, skipped

if __name__ == "__main__":
    upserted, skipped_count = import_csv_to_sqlite(CSV_PATH, DB_PATH)
    print(f"Successfully upserted {upserted} user records (skipped {skipped_count} invalid rows).")
4. Link to Most Complex Python Code Written
Repository: ai-powered-saas-platform
Technical Scope: Modular Generative AI SaaS platform orchestrating asynchronous multi-step LLM chains and computer vision pipelines. Includes YOLOv8 automated defect-classification workflows on visual datasets, structured Pydantic schema validation, resilient error handling across external model providers, and streaming token delivery.
5. Link to Most Complex Database Code Written
Repository: ai-powered-saas-platform
Technical Scope: Relational multi-tenant schemas featuring role-based access control (RBAC), composite indexing on high-frequency query filters, transactional subscription balance tracking, and audit log persistence designed to uphold ACID guarantees under concurrent API load.
Section 2: Problem Statement – Assignment 2 (AI/ML & LLM Systems)
1. Technical Proficiency Self-Rating
Domain
Proficiency
Technical Context & Justification
Artificial Intelligence (AI)
 A
Independently architected production-style AI systems, end-to-end RAG pipelines using LangChain and enterprise model hosts (IBM Watsonx), dynamic tool dispatching, and agentic workflows.
Machine Learning (ML)
 A
Implemented predictive and anomaly-detection models (e.g., Smart Grid Cyber-Attack Monitoring Dashboard), encompassing feature selection, data normalization, training, evaluation, and production inference loops.
Deep Learning (DL)
 B
Fine-tuned and deployed CNN and YOLOv8 object detection pipelines on specialized imaging datasets (electroluminescence inspection); confident in modifying architectures and loss functions using documentation.
Large Language Models (LLM)
 A
Architected full-lifecycle LLM integrations including system prompt hardening, context window optimization, embedding vectorization, semantic retrieval, and structured JSON generation.


Scale: A = Can code independently | B = Can code under supervision | C = Have little or no understanding
2. Architectural Components of an LLM-Based Chatbot
A production-grade LLM conversational architecture isolates ingestion, context synthesis, inference, and security guardrails into decoupled layers to maintain low response latencies and protect enterprise data surfaces:

Client & Gateway Layer: Front-end interface connecting over secure WebSockets or HTTP/2 Server-Sent Events (SSE) for token streaming. The API gateway enforces rate limiting, CORS, mTLS/JWT authentication, and request throttling.
Input Security & Sanitization Layer: AI security perimeter enforcing prompt-injection detection, boundary escape validation, jailbreak pattern filtering, and regex/NER-based Personally Identifiable Information (PII) masking before user text enters the orchestrator.
Orchestrator & Context Memory: Manages conversational state through hybrid storage (in-memory Redis sliding-window cache for active dialog turns; PostgreSQL/MongoDB for historical session logs). Directs execution across RAG chains, system prompts, or tool calling.
Knowledge Retrieval (RAG) Engine: Encodes user queries via dense embedding models, issues Approximate Nearest Neighbor queries against an indexed vector store, executes reciprocal rank fusion (RRF) reranking, and injects validated contextual excerpts into the prompt window.
Model Inference Engine: Enterprise LLM runtime (vLLM, Hugging Face TGI, or managed cloud API) executing inference with constrained decoding, custom stop-sequences, and deterministic schema enforcement.
Output Verification & Observability: Validates completions against hallucination heuristics, ensures policy and safety alignment, and exports comprehensive trace telemetry (latency, token costs, guardrail triggers) to platforms like OpenTelemetry.
3. Vector Databases: Architecture & Production Selection
Conceptual Foundation
A vector database is an indexing and retrieval engine purpose-built for high-dimensional numeric arrays (embeddings) output by deep neural models. Rather than relying on B-Tree lookups or exact inverted text indexes, vector databases employ Approximate Nearest Neighbor (ANN) search algorithms—such as Hierarchical Navigable Small World (HNSW), Inverted File with Product Quantization (IVF-PQ), or ScaNN. Queries compute similarity in metric spaces (Cosine Distance, Euclidean $L_2$, or Inner Product) within sub-second latencies across multi-million item datasets, commonly paired with boolean scalar filters.
Enterprise Selection Scenario
Use Case: Multi-Tenant Kubernetes Runtime Security & Threat Telemetry Assistant indexing 5+ million KubeArmor runtime logs, MITRE ATT&CK mappings, and CVE feeds, requiring sub-50ms vector search scoped strictly by tenant_id, cluster_id, and severity.
Chosen Technology: Qdrant
Technical Evaluation:
Payload-Aware HNSW Graph Filtering: Qdrant evaluates metadata conditions directly during HNSW graph traversal rather than pre-filtering (which partitions graphs and reduces recall) or post-filtering (which causes high latency when selectivity is low). This guarantees sub-50ms search even with restrictive tenant constraints.
Memory Optimization via Quantization: Native support for scalar (INT8) and product quantization shrinks RAM consumption by up to 75% on large security event volumes while maintaining $>97%$ retrieval recall.
Cloud-Native Systems Footprint: Engineered in Rust with native Kubernetes Operator and Helm distribution patterns, low binary memory overhead, snapshot-based backups, and high-throughput gRPC interfaces, matching AccuKnox cloud-native architectures.
Section 3: Problem Statement – Assignment 3 (Flagship Project)
Repository: AI-Powered SaaS Platform Based on Generative AI
Architectural Overview: An end-to-end full-stack Generative AI application integrating dynamic LLM inference, vision-based classification tasks, automated billing, and user quota management.
Engineering Challenges Solved
Low-Latency Streaming Orchestration: Coordinated asynchronous token streaming across multi-stage LLM chains while concurrently updating user token balance ledgers and conversational state without pipeline stalls.
Adversarial Input Hardening & Output Determinism: Prevented prompt-boundary breakouts and invalid schema formatting across unstructured user inputs by introducing strict Pydantic parsing layers, defensive system framing, and fallback validation passes.
Decoupled Full-Stack Scalability: Built a decoupled service architecture separating user authentication, billing systems, and heavy AI inference workers, ensuring compute-heavy model tasks did not block core application APIs.

