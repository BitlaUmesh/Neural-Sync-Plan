<div align="center">
  <img src="https://via.placeholder.com/150/0d1117/00f0ff?text=Neural-Sync" alt="Neural-Sync Logo" width="100"/>
  <h1>Neural-Sync</h1>
  <p><b>Stop Resolving Strings. Start Synthesizing Intent.</b></p>
  <p>Autonomous, Zero-Trust Git merge conflict resolution natively integrated into VS Code.</p>
</div>

---

## 🛑 The Enterprise Bleed & The Fatal Flaw

Traditional Git merge tools force binary choices. They treat code purely as literal strings rather than logical abstract syntax trees (ASTs), destroying architectural intent during complex rebases and wasting millions in developer hours manually reconstructing lost logic.

Furthermore, current AI coding assistants represent a **massive security vulnerability**. Transmitting proprietary, unencrypted source code to third-party cloud servers (like Groq or OpenAI APIs) fundamentally violates enterprise IP zero-trust security policies.

## 🔒 The Privacy Pivot (Our Solution)

Neural-Sync severs all cloud dependencies. We bring the intelligence to your machine, mathematically constrained to run flawlessly on standard developer hardware (16GB RAM constraints), ensuring **zero bytes ever leave the local machine.**

### Architecture Flow

1. **The Tripwire (Frontend / VS Code)**: Native TypeScript VS Code extension running a debounced, low-overhead listener. It detects `<<<<<<< HEAD` markers in real-time.
2. **The Middleware (Backend / Localhost)**: Python FastAPI server running locally. It orchestrates intelligent context extraction, file mapping, and prompt synthesis before routing to the AI.
3. **Air-Gapped Engine (AI / On-Device)**: Local inference utilizing Qwen 2.5 Coder (7B/3B parameters) running natively via Ollama hardware acceleration. True zero-trust architecture.

## 💡 The 'Aha' Moment

Experience true semantic synthesis. Neural-Sync doesn't just accept left or right—it intelligently understands both intents. It detects functional patterns from the incoming branch and merges them with the business logic from the local branch seamlessly.

## 🚀 Enterprise Roadmap

*   **[ X ] Phase 1: Foundation (Complete)** - VS Code Tripwire, FastAPI integration, Groq proof-of-concept.
*   **[ 🔄 ] Phase 2: Privacy Pivot (Active)** - Absolute local LLM inference via Ollama. Severing all cloud dependencies to satisfy zero-trust constraints.
*   **[ ⏭️ ] Phase 3: Semantic Engine (Next)** - AST (Abstract Syntax Tree) parsing using Tree-sitter. Moving beyond raw text generation to semantic, logic-aware code synthesis.
*   **[ 🔮 ] Phase 4: Hardware Acceleration (Future)** - WebGPU acceleration for instant on-device generation and multi-file dependency context tracking.

## 👨‍💻 Team & Origin

**Engineered by Bitla Umesh Kumar**  
Born out of the **LEGION Club** at Swami Vivekananda Institute of Technology.

---
*Built for the Enterprise. Locally Hosted. Fully Autonomous.*
