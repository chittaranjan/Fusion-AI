## Day 2: Reranking & Relevance Scoring

### 📚 Core Concepts

#### The Reranking Problem

**Critical Insight from Research:** "First-stage retrieval (embedding similarity) is fast but imprecise. Reranking with cross-encoders improves relevance by 20-40%."

**Two-Stage Retrieval:**
1. **Stage 1 (Fast)**: Embedding similarity retrieves top-100 candidates
2. **Stage 2 (Accurate)**: Reranker scores top-100 → returns top-K

#### Why Reranking Works

**Bi-Encoder (Embeddings):**
- Encodes query and documents **independently**
- Fast: Pre-computed document embeddings
- **Limitation**: Can't model query-document interaction

**Cross-Encoder (Reranker):**
- Encodes query + document **together**
- Slow: Must process each pair
- **Advantage**: Captures fine-grained relevance

#### Three Reranking Approaches

**1. Cross-Encoder Reranking**
- Model: BERT-based (e.g., `cross-encoder/ms-marco-MiniLM-L-6-v2`)
- Input: `[CLS] query [SEP] document [SEP]`
- Output: Relevance score (0-1)

**2. Cohere Rerank API**
- Managed reranking service
- Multi-lingual support
- Production-ready

**3. Reciprocal Rank Fusion (RRF)**
- Rank-based fusion (no reranking model)
- Combines multiple retrieval strategies
- Fast, no additional model

### 🎯 Why It Matters

**Oracle Fusion AI Scale:**
- Top-100 candidates retrieved in <10ms (HNSW)
- Rerank top-100 in 50-200ms (cross-encoder)
- **Total latency: <250ms** (acceptable for enterprise)

**Impact from Research:**
- Embedding-only: 72% relevance@5
- + Reranking: 89% relevance@5 (+17 points)
- **Best ROI improvement after query expansion**

### 🏢 Enterprise Use Case

**Fusion AI Contract Search (Legal Team):**
```
Query: "force majeure clause in 2025 supplier agreements"

Stage 1: Embedding Retrieval (top-100 in 8ms)
  Candidate 1: "Force majeure provisions..." (semantic: 0.78)
  Candidate 2: "2025 supplier agreement template..." (semantic: 0.76)
  Candidate 3: "Contract clauses for risk mitigation..." (semantic: 0.74)
  ... (many false positives)

Stage 2: Cross-Encoder Reranking (top-100 → top-5 in 120ms)
  Reranked 1: "Force majeure clause in supplier agreements..." (rerank: 0.94)
  Reranked 2: "2025 supplier contract: force majeure section..." (rerank: 0.91)
  Reranked 3: "Force majeure provisions updated 2025..." (rerank: 0.87)
  
Result: Precision improved from 60% to 95%
```

### 🔧 Hands-On Exercise

**Implement cross-encoder reranking with fusion scoring:**

```python
import os
from typing import List, Dict
from sentence_transformers import SentenceTransformer, CrossEncoder
import numpy as np

class AdvancedReranker:
    """
    Two-stage retrieval with reranking.
    Supports: Cross-Encoder, RRF fusion scoring.
    """
    
    def __init__(self, 
                 embedding_model: str = "all-MiniLM-L6-v2",
                 rerank_model: str = "cross-encoder/ms-marco-MiniLM-L-6-v2"):
        # Stage 1: Bi-encoder for fast retrieval
        self.embedding_model = SentenceTransformer(embedding_model)
        
        # Stage 2: Cross-encoder for reranking
        print(f"Loading reranker: {rerank_model}...")
        self.cross_encoder = CrossEncoder(rerank_model)
        print("✓ Reranker loaded")
    
    def retrieve_candidates(self,
                           query: str,
                           documents: List[Dict],
                           top_k: int = 100) -> List[Dict]:
        """
        Stage 1: Fast retrieval with bi-encoder.
        Returns top-K candidates.
        """
        # Embed query
        query_emb = self.embedding_model.encode([query])[0]
        
        # Compute similarities
        results = []
        for doc in documents:
            doc_emb = doc['embedding']
            similarity = np.dot(query_emb, doc_emb) / (
                np.linalg.norm(query_emb) * np.linalg.norm(doc_emb)
            )
            results.append({
                **doc,
                'retrieval_score': float(similarity)
            })
        
        # Sort and return top-K
        results.sort(key=lambda x: x['retrieval_score'], reverse=True)
        return results[:top_k]
    
    def rerank_with_cross_encoder(self,
                                  query: str,
                                  candidates: List[Dict],
                                  top_k: int = 5) -> List[Dict]:
        """
        Stage 2: Rerank with cross-encoder.
        Much more accurate but slower.
        """
        if not candidates:
            return []
        
        # Prepare query-document pairs
        pairs = [[query, cand['text']] for cand in candidates]
        
        # Score with cross-encoder (batch inference)
        scores = self.cross_encoder.predict(pairs)
        
        # Add scores to candidates
        for cand, score in zip(candidates, scores):
            cand['rerank_score'] = float(score)
        
        # Sort by rerank score
        candidates.sort(key=lambda x: x['rerank_score'], reverse=True)
        return candidates[:top_k]
    
    def fusion_scoring(self,
                      semantic_scores: List[float],
                      keyword_scores: List[float],
                      semantic_weight: float = 0.7) -> List[float]:
        """
        Fusion scoring: Combine semantic + keyword scores.
        
        Args:
            semantic_scores: Embedding similarity scores
            keyword_scores: BM25 or keyword match scores
            semantic_weight: Weight for semantic (0-1)
        """
        fused = []
        for sem, kw in zip(semantic_scores, keyword_scores):
            fused_score = semantic_weight * sem + (1 - semantic_weight) * kw
            fused.append(fused_score)
        return fused
    
    def reciprocal_rank_fusion(self, 
                               rankings: List[List[str]], 
                               k: int = 60) -> Dict[str, float]:
        """
        Combine multiple rankings using RRF.
        
        RRF formula: score(doc) = Σ 1/(k + rank(doc))
        """
        from collections import defaultdict
        scores = defaultdict(float)
        
        for ranking in rankings:
            for rank, doc_id in enumerate(ranking):
                scores[doc_id] += 1 / (k + rank + 1)
        
        return scores
    
    def two_stage_search(self,
                        query: str,
                        documents: List[Dict],
                        retrieval_top_k: int = 100,
                        final_top_k: int = 5,
                        use_reranking: bool = True) -> Dict:
        """
        Complete two-stage retrieval pipeline.
        
        Args:
            query: User query
            documents: Document corpus
            retrieval_top_k: Candidates from stage 1
            final_top_k: Results after stage 2
            use_reranking: Whether to apply reranking
        
        Returns: Dict with results and timing
        """
        import time
        
        # Stage 1: Retrieve candidates
        start = time.time()
        candidates = self.retrieve_candidates(query, documents, retrieval_top_k)
        retrieval_time = time.time() - start
        
        print(f"Stage 1 (Retrieval): Retrieved {len(candidates)} candidates in {retrieval_time*1000:.1f}ms")
        
        # Stage 2: Rerank (optional)
        if use_reranking and candidates:
            start = time.time()
            results = self.rerank_with_cross_encoder(query, candidates, final_top_k)
            rerank_time = time.time() - start
            print(f"Stage 2 (Rerank): Reranked to {len(results)} results in {rerank_time*1000:.1f}ms")
        else:
            results = candidates[:final_top_k]
            rerank_time = 0
            print(f"Stage 2 (Rerank): Skipped")
        
        return {
            'results': results,
            'timing': {
                'retrieval_ms': retrieval_time * 1000,
                'rerank_ms': rerank_time * 1000,
                'total_ms': (retrieval_time + rerank_time) * 1000
            },
            'method': 'cross_encoder' if use_reranking else 'none'
        }


# Demo Usage
if __name__ == "__main__":
    # Initialize reranker
    reranker = AdvancedReranker()
    
    # Sample documents (legal contracts)
    documents = [
        {
            "id": "doc1",
            "text": "Force majeure clause: Neither party shall be liable for failure to perform due to acts of God, war, strikes, or government action. This clause applies to all 2025 supplier agreements.",
            "metadata": {"type": "contract", "year": 2025}
        },
        {
            "id": "doc2",
            "text": "The 2025 supplier agreement template includes standard clauses for payment terms, delivery schedules, and quality requirements.",
            "metadata": {"type": "template", "year": 2025}
        },
        {
            "id": "doc3",
            "text": "Risk mitigation strategies in contracts include indemnification, limitation of liability, and force majeure provisions.",
            "metadata": {"type": "guide", "year": 2024}
        },
        {
            "id": "doc4",
            "text": "Force majeure provisions in supplier contracts protect against unforeseeable circumstances. Updated for 2025 regulatory requirements.",
            "metadata": {"type": "contract", "year": 2025}
        },
        {
            "id": "doc5",
            "text": "Contract templates are reviewed annually. The 2025 update includes revised force majeure language.",
            "metadata": {"type": "process", "year": 2025}
        },
        {
            "id": "doc6",
            "text": "Supplier agreements must comply with corporate procurement policies. Standard terms include payment net 30.",
            "metadata": {"type": "policy", "year": 2025}
        },
    ]
    
    # Embed documents
    embedding_model = SentenceTransformer("all-MiniLM-L6-v2")
    for doc in documents:
        doc['embedding'] = embedding_model.encode([doc['text']])[0]
    
    # Query
    query = "force majeure clause in 2025 supplier agreements"
    
    print("=" * 70)
    print("TWO-STAGE RETRIEVAL WITH RERANKING")
    print("=" * 70)
    print(f"\nQuery: {query}\n")
    
    # Test 1: Without reranking
    print("\n1. WITHOUT RERANKING (baseline)")
    print("-" * 70)
    result_baseline = reranker.two_stage_search(
        query=query,
        documents=documents,
        retrieval_top_k=6,
        final_top_k=3,
        use_reranking=False
    )
    
    print("\nTop 3 Results:")
    for i, doc in enumerate(result_baseline['results']):
        print(f"\n  {i+1}. [Retrieval Score: {doc['retrieval_score']:.3f}]")
        print(f"     {doc['text'][:100]}...")
    
    # Test 2: With cross-encoder reranking
    print("\n\n2. WITH CROSS-ENCODER RERANKING")
    print("-" * 70)
    result_reranked = reranker.two_stage_search(
        query=query,
        documents=documents,
        retrieval_top_k=6,
        final_top_k=3,
        use_reranking=True
    )
    
    print("\nTop 3 Results:")
    for i, doc in enumerate(result_reranked['results']):
        print(f"\n  {i+1}. [Rerank Score: {doc['rerank_score']:.3f}]")
        print(f"     {doc['text'][:100]}...")
    
    # Timing comparison
    print("\n\n3. PERFORMANCE COMPARISON")
    print("-" * 70)
    print(f"Without Reranking: {result_baseline['timing']['total_ms']:.1f}ms")
    print(f"With Reranking:    {result_reranked['timing']['total_ms']:.1f}ms")
    print(f"Overhead:          +{result_reranked['timing']['rerank_ms']:.1f}ms")
    print(f"\nTradeoff: +{result_reranked['timing']['rerank_ms']:.0f}ms latency for ~20-40% accuracy gain")
```

### 📊 Architecture Flow

```
┌─────────────────────────────────────────────────────┐
│         TWO-STAGE RETRIEVAL ARCHITECTURE            │
└─────────────────────────────────────────────────────┘

Query: "force majeure clause in 2025 supplier agreements"
    ↓
┌─────────────────────────────────────┐
│  STAGE 1: FAST RETRIEVAL            │
│  (Bi-Encoder)                       │
├─────────────────────────────────────┤
│  Embed query                        │
│  HNSW vector search                 │
│  Top-100 candidates                 │
│  Latency: ~10ms                     │
└─────────────────────────────────────┘
    ↓ (100 candidates)
┌─────────────────────────────────────┐
│  STAGE 2: PRECISE RERANKING         │
│  (Cross-Encoder)                    │
├─────────────────────────────────────┤
│  For each candidate:                │
│    Score(query, document)           │
│  Sort by rerank score               │
│  Top-5 results                      │
│  Latency: ~100-200ms                │
└─────────────────────────────────────┘
    ↓
Final Results (high precision)
```

### ⚖️ Tradeoffs

**Reranking Methods Comparison:**

| Method | Latency | Quality | Cost | Self-Hosted | Best For |
|--------|---------|---------|------|-------------|----------|
| **No Rerank** | +0ms | Baseline | Free | N/A | Latency-critical |
| **Cross-Encoder** | +50-200ms | +20-30% | Compute | ✓ | General production |
| **Cohere Rerank** | +100-300ms | +30-40% | $$$  | ✗ | Maximum quality |
| **RRF Fusion** | +10ms | +10-15% | Free | ✓ | Multiple retrievers |

**When to Use Reranking:**

**Use reranking when:**
- Quality matters more than latency (<500ms total acceptable)
- Complex queries with nuance
- High false-positive rate in first-stage retrieval
- Legal, medical, financial (high-stakes domains)

**Skip reranking when:**
- Latency critical (<100ms requirement)
- First-stage retrieval already high-quality (>90% relevance)
- High QPS (reranking = expensive at scale)
- Simple keyword matching sufficient

### 🚨 Production Challenges

1. **Batch Size**: Reranking 100 candidates serially = slow
   - **Solution**: Batch cross-encoder inference (10x faster)

2. **Cold Start**: Cross-encoder model loading = 2-3 seconds
   - **Solution**: Keep model loaded in memory (GPU preferred)

3. **Cost at Scale**: Cohere Rerank = $2/1000 requests
   - **Solution**: Cache rerank results; use cross-encoder for most queries, Cohere for critical

4. **Score Calibration**: Cross-encoder scores not normalized
   - **Solution**: Apply sigmoid or threshold tuning

### 💡 Interview-Relevant Insights

**Q: "Why not just use a better embedding model instead of reranking?"**

**A:** **Fundamental tradeoff: bi-encoders can't model interaction.**

**Bi-Encoder (Embeddings):**
- Query and document encoded **separately**
- **Advantage**: Fast (pre-compute all documents)
- **Limitation**: Can't capture query-document interaction
- Example: "force majeure in 2025" → Must encode without seeing document

**Cross-Encoder (Reranker):**
- Query and document encoded **together**
- **Advantage**: Models interaction (attention between query and doc tokens)
- **Limitation**: Slow (must encode every query-doc pair at query time)
- Example: Sees "force majeure" AND "2025" together in context

**Why Reranking Wins:**
- Even E5-large (best bi-encoder) < cross-encoder-small (BERT-tiny)
- Research: Cross-encoder gains +20-40% over any bi-encoder
- **Two-stage = best of both**: Fast retrieval + accurate reranking

**Q: "How would you optimize reranking latency?"**

**A:** **Five optimization strategies:**

1. **Reduce Candidates**: Rerank top-50 instead of top-100 (latency ÷ 2)
2. **Batch Inference**: Process 50 pairs in parallel (GPU: 10x faster)
3. **Model Distillation**: Use `MiniLM-L-6` (6 layers) instead of `L-12` (2x faster)
4. **Async Reranking**: Return fast results, update with reranked results
5. **Selective Reranking**: Only rerank if first result score <0.8

**Production Setup (Oracle Fusion AI scale):**
- Stage 1: HNSW retrieval → top-50 candidates (10ms)
- Stage 2: Cross-encoder batch reranking on GPU (100ms)
- **Total: <150ms** at p99, +30% accuracy

**This is the industry standard for enterprise RAG** (Pinecone, Weaviate, LlamaIndex all recommend it).

---
