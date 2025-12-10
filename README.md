# Async Data Enrichment + VIP Tagging Project  
### Learning Project — Revising Performance Optimization & Async Programming

Hi! 👋  
I created this project as part of my revision journey to strengthen my fundamentals in:

- **Python performance optimization**
- **AsyncIO and concurrency**
- **Handling large datasets with Pandas**
- **Real-world API enrichment workflows**

This project is built to simulate real backend challenges:
slow membership checks, slow API calls, and optimizing both using
the right data structures + async programming.

---

## 🚀 Why I Started This Project

I recently realized I lacked deep understanding of:

- Why list lookups are slow  
- Why `np.int64` behaves differently  
- Why async code sometimes still runs sequentially  
- How real services use concurrency to speed up API calls  

To fix this, I decided to build a small but realistic mini-project where I can *apply* the concepts instead of just reading them.

This repository is my hands-on practice space.

---

## 🧠 Concepts Covered (Interview-Ready)

### ✔️ 1. Performance Bottleneck in Pandas  
- Using `x in list` → **O(n) slow**  
- Converting list → set → **O(1) lookup**  
- NumPy `int64` vs Python `int`

### ✔️ 2. AsyncIO + httpx  
- Why `await` in loop becomes sequential  
- Using `asyncio.gather()` for true concurrency  
- Fixing async code that hangs in Jupyter/Colab  
- Using `nest_asyncio` to patch event loop

### ✔️ 3. Benchmarking  
- Time taken with list membership  
- Time taken with set membership  
- Sequential vs Concurrent async calls

---

## 📂 Project Structure

