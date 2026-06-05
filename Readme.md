# PRD: Caching Layer Learning Project
## Build & Benchmark Cache Implementations from Scratch

---

## **1. Overview**

Build multiple caching layer implementations from scratch (no Redis, Memcached, or caching libraries) to understand:
- Cache eviction policies (LRU, LFU, FIFO)
- Invalidation strategies (TTL, write-through, write-back, lazy)
- Multi-level caching (local → distributed)
- Consistency models (strong, eventual, weak)
- Performance trade-offs under load

Each implementation tested against the same benchmark workload (1000 RPS, various access patterns).

---

## **2. Objectives**

1. **Deep understanding** of cache mechanics (not library API usage)
2. **Compare eviction policies** empirically (which is fastest? most memory-efficient?)
3. **Understand invalidation trade-offs** (freshness vs performance)
4. **Learn consistency models** (when do you need strong consistency vs eventual?)
5. **Practical tooling** for profiling cache hit/miss rates and latency

---

## **3. Scope**

### **In Scope**
- 5 cache implementations from scratch
- Single-server (in-process) variants
- Distributed cache architecture (custom)
- Benchmark workloads (hot data, cold data, temporal access patterns)
- Metrics dashboard (hit rate, latency, memory usage)
- Comparison & analysis

### **Out of Scope**
- Using Redis, Memcached, or third-party cache libraries
- Distributed consensus (Raft, Paxos)
- Replication across cache nodes
- Cache warming strategies
- Machine learning for cache prediction

---

## **4. Functional Requirements**

### **4.1 Cache Interface (Standardized)**

All implementations follow same API:

```
PUT /cache/{key}
Body: {
  "value": "data",
  "ttl_seconds": 3600,
  "policy": "lru" | "lfu" | "fifo"
}
Response: { "status": "cached" }

GET /cache/{key}
Response: { 
  "hit": true|false,
  "value": "data",
  "age_seconds": 10
}

DELETE /cache/{key}
Response: { "status": "deleted" }

GET /cache/stats
Response: {
  "hits": 50000,
  "misses": 10000,
  "hit_rate": 0.833,
  "memory_mb": 128,
  "evictions": 500,
  "avg_latency_us": 45
}
```

### **4.2 Cache Implementations**

#### **Implementation 1: LRU Cache (Least Recently Used)**

**Algorithm:**
- Track access order (most recent → least recent)
- On eviction: remove least recently used item
- On hit: move to "most recent"

**Key data structures:**
- HashMap: O(1) lookup
- Doubly-linked list: O(1) reorder on access
- Both point to same item

**Metrics:**
- Hit rate vs memory size
- Latency by operation type
- Eviction rate over time

**Code outline:**
```
class LRUCache:
    __init__(max_size):
        data = HashMap()           # key → value
        access_order = DoublyLinkedList()  # track order
        lock = Mutex()
    
    get(key):
        lock.acquire()
        if key in data:
            move_to_end(access_order[key])  # Mark as recent
            return data[key]
        return None
    
    set(key, value, ttl):
        lock.acquire()
        if len(data) >= max_size:
            evict_oldest()
        data[key] = value
        access_order.add(key)
    
    evict_oldest():
        oldest = access_order.get_first()
        delete data[oldest]
        delete access_order[oldest]
```

---

#### **Implementation 2: LFU Cache (Least Frequently Used)**

**Algorithm:**
- Track access frequency (how many times accessed)
- On eviction: remove least frequently used item
- Tiebreaker: if same frequency, evict least recently used

**Key data structures:**
- HashMap: O(1) lookup
- Frequency map: key → access count
- Per-frequency queue: all keys with frequency N

**Metrics:**
- Hit rate vs access pattern (skewed vs uniform)
- Memory efficiency
- Latency vs LRU

**Code outline:**
```
class LFUCache:
    __init__(max_size):
        data = HashMap()           # key → value
        freq_map = HashMap()       # key → frequency
        freq_lists = HashMap()     # frequency → list of keys
        min_freq = 1
    
    get(key):
        if key not in data:
            return None
        increment_frequency(key)
        return data[key]
    
    set(key, value, ttl):
        if len(data) >= max_size and key not in data:
            evict_least_frequent()
        data[key] = value
        freq_map[key] = 1
    
    increment_frequency(key):
        old_freq = freq_map[key]
        new_freq = old_freq + 1
        freq_map[key] = new_freq
        move_between_freq_lists(key, old_freq, new_freq)
```

---

#### **Implementation 3: FIFO Cache (First In First Out)**

**Algorithm:**
- Track insertion order only (not access)
- On eviction: remove oldest inserted item
- Simplest, fastest

**Key data structures:**
- HashMap: O(1) lookup
- Queue: insertion order

**Metrics:**
- Fastest insertion/eviction (least overhead)
- Hit rate with temporal locality
- When FIFO beats LRU

**Code outline:**
```
class FIFOCache:
    __init__(max_size):
        data = HashMap()
        queue = Queue()
    
    get(key):
        return data.get(key)  # No reordering
    
    set(key, value, ttl):
        if len(data) >= max_size:
            oldest = queue.dequeue()
            delete data[oldest]
        data[key] = value
        queue.enqueue(key)
```

---

#### **Implementation 4: TTL-Only Cache (No Eviction Policy)**

**Algorithm:**
- No active eviction; items expire by TTL
- Lazy deletion: check expiry on access
- Memory can grow until GC

**Key data structures:**
- HashMap: key → (value, expiry_time)
- Timestamp-based cleanup

**Metrics:**
- Hit/miss rate with TTL variance
- Memory growth over time
- When lazy deletion fails (unused TTLs)

**Code outline:**
```
class TTLCache:
    __init__():
        data = HashMap()  # key → (value, expiry_timestamp)
    
    get(key):
        value, expiry = data[key]
        if current_time() > expiry:
            delete data[key]
            return None
        return value
    
    set(key, value, ttl_seconds):
        data[key] = (value, current_time() + ttl_seconds)
    
    cleanup():  # Optional background task
        expired_keys = [k for k, (v, exp) in data if current_time() > exp]
        for k in expired_keys:
            delete data[k]
```

---

#### **Implementation 5: Hybrid (LRU + TTL)**

**Algorithm:**
- Combine LRU eviction + TTL expiration
- On access: check TTL first, then move in LRU order
- On eviction: remove oldest item if at capacity

**Key data structures:**
- LRU: HashMap + doubly-linked list
- TTL: expiry timestamp per item

**Metrics:**
- Best of both worlds?
- Memory efficiency vs freshness
- Overhead vs benefit

**Code outline:**
```
class HybridCache:
    __init__(max_size):
        data = HashMap()  # key → (value, expiry)
        lru_order = DoublyLinkedList()
    
    get(key):
        if expired(key):
            delete data[key]
            return None
        move_to_end(lru_order[key])
        return data[key].value
    
    set(key, value, ttl):
        if len(data) >= max_size and key not in data:
            evict_lru()
        data[key] = (value, now + ttl)
        lru_order.add(key)
```

---

### **4.3 Invalidation Strategies**

**Strategy 1: TTL-Based (Passive)**
- Data expires after N seconds
- No explicit invalidation needed
- Trade-off: staleness

**Strategy 2: Write-Through**
- On write to DB: immediately update cache
- Cache always fresh
- Trade-off: write latency increases

**Strategy 3: Write-Behind (Write-Back)**
- On write to DB: queue update to cache (async)
- Low write latency
- Trade-off: temporary inconsistency

**Strategy 4: Invalidation Event**
- On write to DB: publish invalidation event
- Cache listens, deletes key
- Trade-off: coordination complexity

**Strategy 5: Lazy Invalidation**
- On write: mark cache entry as "dirty"
- On read: check if dirty, refetch if needed
- Trade-off: read latency on dirty hits

---

### **4.4 Access Patterns (Test Workloads)**

**Pattern 1: Hot Data**
- 80/20 rule: 80% of requests hit 20% of keys
- Tests cache hit rate efficiency

**Pattern 2: Temporal Locality**
- Recently accessed items accessed again soon
- Tests LRU vs LFU

**Pattern 3: Uniform Access**
- All keys equally likely
- Tests FIFO vs others

**Pattern 4: Zipfian Distribution**
- Power law: some keys very hot, long tail
- Realistic web workload

**Pattern 5: Temporal Windows**
- Streaming data: access current window, forget past
- Tests FIFO strength

---

## **5. Non-Functional Requirements**

### **5.1 Performance Targets**

| Implementation | Target Latency | Hit Rate | Memory Efficiency |
|---|---|---|---|
| LRU | <100µs | 70-90% (workload dependent) | Good |
| LFU | <150µs | 75-95% (better on skewed) | Good |
| FIFO | <50µs | 60-80% (depends on pattern) | Best |
| TTL-Only | <100µs | 50-70% (depends on TTL) | Poor (grows unbounded) |
| Hybrid | <120µs | 80-95% | Good |

### **5.2 Reliability**
- Thread-safe (concurrent reads/writes)
- No memory leaks under sustained load
- Consistent hit/miss counting

### **5.3 Observability**
- Hit/miss rate accuracy
- Memory tracking (actual vs reported)
- Latency percentiles (p50, p95, p99)
- Eviction event logging

---

## **6. Architecture**

### **6.1 Test Harness**

```
┌──────────────────────────────────┐
│ Benchmark Orchestrator           │
│ (load gen + collector)           │
└──────────┬───────────────────────┘
           │
    ┌──────┴──────┬────────┬────────┬────────┬────────┐
    │             │        │        │        │        │
┌───▼──┐ ┌──────▼─┐ ┌───┬─▼┐ ┌──┬─▼┐ ┌──┬──▼┐ ┌───┬─▼┐
│ LRU  │ │  LFU  │ │FIF│O │ │TTL│  │ │HYB│RID│ │Ref.│
│Cache │ │ Cache │ │ Ca│ch│e│ │  │  │ │   │  │ │Data│
└──────┘ └───────┘ └───┴──┘ └──┴──┘ └──┴───┘ └───┴──┘
  :5001    :5002     :5003    :5004   :5005   :5006
```

Each cache implementation:
- Runs on separate port
- Exposes `/cache/{key}`, `/cache/stats` endpoints
- Receives same workload simultaneously
- Reports metrics to dashboard

### **6.2 Benchmark Workflow**

```
1. Start all 6 cache implementations (Docker containers)
2. Load generator sends requests to all simultaneously
3. Each cache records:
   - Request timestamp
   - Hit/miss
   - Latency
   - Current memory
4. Dashboard collects metrics every 1 second
5. After 5-10 minutes, stop and analyze
6. Export results (CSV, graphs)
```

### **6.3 Dashboard**

**Same as concurrency benchmark:**
- Live graphs: hit rate, latency, memory, evictions
- Comparison table: LRU vs LFU vs FIFO vs TTL vs Hybrid
- Access pattern selector (hot, temporal, uniform, zipfian)
- Export metrics

---

## **7. Success Metrics**

1. **All implementations handle 1000 RPS without crashing**
2. **Hit rate matches expected (70-95% depending on workload)**
3. **Latency <200µs per operation**
4. **Memory tracked accurately**
5. **Clear winner for each access pattern** (e.g., LFU wins on skewed, FIFO wins on temporal)

---

## **8. Deliverables**

### **Phase 1: Core Implementations (Week 1-2)**
- [ ] LRU cache (with mutex/lock)
- [ ] LFU cache
- [ ] FIFO cache
- [ ] TTL-only cache
- [ ] Hybrid cache
- [ ] HTTP server wrapper for each

### **Phase 2: Benchmarking (Week 2-3)**
- [ ] Load generator (concurrent requests, access pattern control)
- [ ] Metrics collection (per-cache, aggregated)
- [ ] Docker Compose setup

### **Phase 3: UI & Analysis (Week 3-4)**
- [ ] Dashboard (same as concurrency project)
- [ ] 5 access pattern workloads
- [ ] Comparative analysis (write-up: when to use which cache)
- [ ] Results export (CSV, graphs)

### **Final Deliverable**
```
caching-benchmark/
├── README.md (setup, results, analysis)
├── docker-compose.yml
├── load-gen/ (benchmark tool)
├── implementations/
│   ├── lru/
│   ├── lfu/
│   ├── fifo/
│   ├── ttl/
│   └── hybrid/
├── dashboard/ (HTML + JS)
└── results/ (benchmarks, writeup)
```

---

## **9. Key Questions to Answer**

1. **LRU vs LFU:** When does LFU's extra overhead pay off?
2. **TTL staleness:** How much does short TTL hurt hit rate?
3. **Hybrid cost:** Does LRU+TTL overhead reduce benefit?
4. **Memory leaks:** Any implementation leak under sustained load?
5. **Invalidation latency:** TTL vs write-through vs event-driven — actual latency?
6. **Contention:** How much does lock contention matter at 1000 RPS?
7. **Access patterns:** Which cache algorithm is best for each pattern?

---

## **10. Tech Stack**

| Component | Tech |
|-----------|------|
| Cache Implementations | Python (threading.Lock) or Go (sync.Mutex) |
| HTTP Server | Built-in (http module) |
| Load Generator | Python (asyncio) or Go |
| Dashboard | HTML5 + Chart.js |
| Orchestration | Docker Compose |
| Metrics | In-memory counters (atomic operations) |

---

## **11. Risks & Mitigation**

| Risk | Mitigation |
|------|-----------|
| Lock contention at 1000 RPS | Use lock-free data structures (CAS) or fine-grained locks |
| TTL cleanup overhead | Lazy deletion only (clean on access) |
| Memory measurements inaccurate | Use process RSS + object counting |
| Load generator is bottleneck | Multiple load gen instances or Go-based generator |
| Hash collision impact | Python/Go dicts handle internally, measure impact |

---

## **12. Timeline**

| Phase | Duration | Deliverable |
|-------|----------|-----------|
| Implementations | 1 week | LRU, LFU, FIFO, TTL, Hybrid working |
| Benchmarking setup | 1 week | Load gen + metrics + Docker |
| Dashboard | 1 week | Live comparison UI |
| Analysis | 1 week | Write-up: when to use which cache |

**Total:** ~4 weeks part-time

---

## **13. Success Criteria**

- ✅ All 5 implementations stable under 1000 RPS
- ✅ Hit rates match theoretical expectations
- ✅ Clear performance ranking per access pattern
- ✅ Dashboard shows real-time comparison
- ✅ Documented trade-offs (when to use LRU vs LFU vs FIFO)

---

**END PRD**
