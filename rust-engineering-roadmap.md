# 🦀 Rust Systems Engineering — Precision Learning Roadmap

---

# 🧭 HOW TO USE

- Follow **strict order**
- Read **only what is listed**
- Ignore everything else
- Timeline: **10–14 weeks**

---

# 🟢 PHASE 1 — RUST + MEMORY + ASYNC

## 📘 MUST READ (FULL)

### Programming Rust (2nd Edition — Blandy, Orendorff, Tindall)
- Read **FULLY (cover to cover)**

---

## 📘 SELECTIVE READING

### Rust for Rustaceans — Jon Gjengset
Read ONLY:
- Ch 1 → Type System  
- Ch 2 → Traits & Generics  
- Ch 3 → Lifetimes  
- Ch 5 → Error Handling  
- Ch 7 → Concurrency  
- Ch 8 → Async Programming  

---

### The Rustonomicon (Unsafe Rust Guide)
Read ONLY:
- Ownership & Moves  
- Data Layout  
- Send & Sync  
- Aliasing  
- Uninitialized Memory  

---

## 📄 ARTICLES

- Common Rust Lifetime Misconceptions — Pretzelhammer  
- Pinning in Rust Explained — withoutboats  
- Async Rust Explained — boats  

---

## 🎥 YOUTUBE

Jon Gjengset:
- Crust of Rust: Smart Pointers  
- Crust of Rust: Channels  
- Crust of Rust: Async/Await  

---

## 👤 FOLLOW

- Jon Gjengset  
- Tyler Neely  
- Niko Matsakis  

---

# 🟡 PHASE 2 — LINUX + NETWORKING

## 📘 SELECTIVE READING

### The Linux Programming Interface — Michael Kerrisk
Read ONLY:
- Ch 4–5 → File I/O  
- Ch 23 → Signals  
- Ch 56–61 → Sockets  

---

### Computer Networking: A Top-Down Approach — Kurose & Ross
Read ONLY:
- Ch 1 → Overview  
- Ch 2 → Application Layer  
- Ch 3 → Transport Layer (TCP/UDP)  
- Ch 4 → Network Layer (skim)  

---

## 📄 ARTICLES

- What Happens When You Type google.com  
- How TCP Works (Visual Guide)  
- Epoll Explained (man7.org)  

---

## 🎥 YOUTUBE

- TCP/IP Explained — Hussein Nasser  
- How DNS Works — ByteByteGo  

---

## 👤 FOLLOW

- Julia Evans  
- Brendan Gregg  

---

# 🔴 PHASE 3 — DISTRIBUTED SYSTEMS

## 📘 MUST READ (FULL)

### Designing Data-Intensive Applications — Martin Kleppmann
- Read **FULLY**

---

## 📘 SELECTIVE ADD-ON

### System Design Interview — Alex Xu
Read ONLY:
- Consistent hashing  
- Rate limiting  
- Messaging systems  
- Distributed logging  

---

## 📄 ARTICLES

- Eventually Consistent — Werner Vogels  
- Kafka Design Overview  
- Google Spanner Paper (skim)  

---

## 🎥 YOUTUBE

- MIT 6.824 Distributed Systems Playlist  
- ByteByteGo:
  - How Kafka Works  
  - Consistency Models  

---

## 👤 FOLLOW

- Martin Kleppmann  
- Gwen Shapira  

---

# ⚡ PHASE 4 — PERFORMANCE ENGINEERING

## 📘 SELECTIVE READING

### Systems Performance — Brendan Gregg
Read ONLY:
- Ch 2 → CPU  
- Ch 3 → Memory  
- Ch 6 → Disk  
- Ch 7 → Network  

---

### Computer Systems: A Programmer’s Perspective (CSAPP)
Read ONLY:
- Ch 2 → Bits & Data  
- Ch 3 → Machine-Level Programming  
- Ch 6 → Memory Hierarchy  

---

## 📄 ARTICLES

- Latency Numbers Every Programmer Should Know  
- What Every Programmer Should Know About Memory  

---

## 🎥 YOUTUBE

- CPU Cache Explained — Low Level Learning  
- Branch Prediction Explained — Computerphile  

---

## 👤 FOLLOW

- Brendan Gregg  
- Andrei Alexandrescu  

---

# 🔵 PHASE 5 — SPECIALIZATION (PICK ONE)

---

## OPTION A — LOW LATENCY / TRADING

### 📘
- Designing Stock Market Trading Systems (skim)  
- Algorithmic Trading — Ernie Chan (selected chapters)  

### 📄
- How Exchanges Work  
- Order Matching Engine Design  

### 👤
- Jeff Dean  

---

## OPTION B — DATA SYSTEMS / DATABASES

### 📘
- Re-read DDIA (focus on storage + indexing chapters)

### 📄
- LSM Tree Explained  
- Columnar Databases Explained  

---

## OPTION C — NETWORKING / eBPF

### 📘
- Linux Kernel Networking — Rami Rosen (skim)

### 📄
- What is eBPF? (Cilium)  
- XDP Tutorial  

### 👤
- Liz Rice  

---

## OPTION D — BLOCKCHAIN

### 📘
- Mastering Bitcoin — Andreas Antonopoulos  
  Read ONLY:
  - Transactions  
  - UTXO model  
  - SPV  

### 📄
- Ethereum Whitepaper (skim)  
- MEV Explained  

---

# 🧠 BONUS — AI + SYSTEMS

## 📄
- LLM Inference Optimization  
- Retrieval Augmented Generation (RAG)  

---

# 🎯 MINIMUM EFFECTIVE SET

If time-constrained, do ONLY:

1. Programming Rust (FULL)  
2. Designing Data-Intensive Applications (FULL)  
3. Rust for Rustaceans (SELECTIVE)  
4. Linux sockets + TCP (SELECTIVE)  
5. Systems Performance (SELECTIVE)  

---

# 🚀 OUTCOME

After this roadmap you will have:

- Systems-level Rust mastery  
- Strong distributed systems intuition  
- Performance engineering capability  
- Real alignment with top Rust roles  

---

# ⚠️ RULE

> Do not expand scope. Depth > breadth.
