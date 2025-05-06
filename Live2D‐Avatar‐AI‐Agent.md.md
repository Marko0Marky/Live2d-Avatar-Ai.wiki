# 🤖 Live2D Avatar AI Agent

> A conscious-like AI agent with emotion-driven animation, powered by reinforcement learning and natural language understanding.

## 🛠️ Features

- **Syntrometrie-Inspired AI Core**: Custom framework for state processing:
    - *Metronic Lattice*: Discretizes state.
    - *Syntrix Korporator*: Composes belief representations.
    - *Struktur Kaskade*: Propagates belief through layers.
- **Dynamic Agent State**: Integrates base emotional/environmental state with optional **Sentence Transformer embeddings** derived from text (monologue, user input).
- **Advanced NLP (Hugging Face Transformers)**:
    - Utilizes pre-trained models (e.g., `distilgpt2`, `DialoGPT-small`) via the `transformers` library for conversational responses.
    - Supports **fine-tuning** these models on custom data (script included).
    - Employs improved **context management** for more relevant replies.
- **Dynamic Avatar Animation**:
    - Procedural effects: Breathing, blinking, idle sway, **micro-movements**.
    - Emotion-driven expressions mapped from agent state.
    - Agent-predicted **head movements** (nods, tilts, turns) applied in real-time.
    - Particle system effects influenced by emotions.
- **Reinforcement Learning System**:
    - **Double DQN (DDQN)** with target networks for stable value learning.
    - **Prioritized Experience Replay (PER)** for efficient sample usage.
    - Supervised learning head for **head movement prediction** trained alongside RL.
    - Basic **intrinsic rewards** (consistency, stability) included.
    - **Asynchronous training** via `concurrent.futures` for smooth GUI performance.
- **Interactive GUI & State Management**:
    - PyQt5-based interface with OpenGL rendering.
    - HUD overlay displaying key emotions and RL metrics.
    - Detailed AI State Panel showing internal metrics, mood, and environment controls.
    - Live chat interface for user interaction.
    - Functionality to **save and load** the complete agent state (networks, optimizer, buffer) via GUI buttons or command-line arguments.
- **Richer Emotions:** Variable decay rates allow different emotions to persist differently.

## 📦 Explore

- 🚀 [GitHub Repo](https://github.com/Marko0Marky/Live2d-Avatar-Ai)
- 📄 [Architecture Diagrams](Architecture-Diagrams.md)
- 📘 [Syntrometrie Framework PDF](https://github.com/Marko0Marky/Live2d-Avatar-Ai/blob/main/research/Syntrometry.pdf)