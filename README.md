# Edison dos Santos
**Location:** Barcelona, Spain 🇪🇸 | **Nationality:** Portuguese (EU) 🇵🇹

*Focus: Low-level optimization & on-device inference. Reverse Engineering.*

---

### 🛠️ Key Contributions
* **Sherpa-ONNX (10.3k ⭐):** Integrated Meta's Omnilingual v2 (1,600+ languages). [PR #3138](https://github.com/k2-fsa/sherpa-onnx/pull/3138).
* **Quantization**: Pioneered first 4-bit (MatMulNBits) quantization pipeline for Sherpa-ONNX, cutting edge-device model sizes 30%, while preserving accuracy (1.77% CER).
* **Security:** 100% Full Clearance at Talent Arena CTF Classification Phase, Barcelona 2026 (Reverse Engineering).

### 📊 Verified Performance. [Technical Report (10 pages).](https://github.com/Edison2ST/GhostAssistantONNXFiles/blob/main/Technical%20Report.pdf)
* **LLM Optimization:** 10.89 tokens/sec (Qwen3-1.7B) on MediaTek Dimensity 6300. 
* **Benchmark:** 2x faster than Google LiteRT/TFLite (5.38 t/s) on identical hardware. Compared against their Qwen2.5-1.5B-Instruct model.
* **ASR:** 0.5x RTF for Omnilingual 300M (1.77% CER).
* **Logic:** Global Rank #427 on Codewars (Top 0.1%) at age 17.

### 🔧 Tech Stack
* **Languages:** Python, C, C++, Rust, Assembly (RE).
* **Systems:** mmap, 16KB tensor alignment, DSP, ONNX Runtime.
* **Tools:** Ghidra, gdb, z3, CMake.