# Guitar Alchemist (GA)

**GA** is a .NET 10 / C# 14 music theory application combining domain-driven design, AI agents, probabilistic grammars, and interactive learning.

## What GA Does

- **Music Theory Engine** -- scales, chords, voicings, progressions, intervals, modes, temperaments
- **AI Chatbot** -- conversational music theory assistant with 9 specialized agents
- **Probabilistic Grammars** -- constrained music generation via grammar rules
- **Interactive Tutorials** -- guided learning experiences for guitar theory
- **ML Integration** -- GPU-accelerated analysis, personalization, analytics
- **MCP Server** -- exposed as tools for Claude Code and the ecosystem

## Ecosystem

| Repo | Role | Language |
|------|------|----------|
| **[Demerzel](https://github.com/GuitarAlchemist/Demerzel)** | Governance framework | YAML/Markdown |
| **[ix](https://github.com/GuitarAlchemist/ix)** | ML/math algorithms | Rust |
| **[tars](https://github.com/GuitarAlchemist/tars)** | Cognition engine | F# |
| **[ga](https://github.com/GuitarAlchemist/ga)** (this repo) | Music theory app | C# (.NET 10) |

Demerzel governs all repos. ix provides ML algorithms. tars provides reasoning. ga is the domain application.

## Quick Links

- [[Architecture]] -- Project structure, tech stack, agents
- [[Governance]] -- Demerzel constitutional hierarchy
- [[Getting-Started]] -- Build, test, run
