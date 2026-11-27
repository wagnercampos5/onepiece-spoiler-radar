# One Piece Spoiler Radar 🧭

Monitoramento automatizado multi-fonte de spoilers de One Piece com **Web Scraping em Python**, síntese e tradução inteligente via **Google Gemini** (`PT-BR`, `EN` e `ES`), **API REST (FastAPI)** e **Dashboard interativo (React + Vite)** com modo claro/escuro e proteção anti-spoiler.

> 🚧 **Status do Projeto:** Em desenvolvimento ativo (Arquitetura e Back-end em construção).

---

## Arquitetura Planejada

- **Coleta (Scrapers):** Monitoramento de feeds JSON (`r/OnePiece`) e portais especializados via `httpx` e `BeautifulSoup4`.
- **Processamento IA:** Consolidação, classificação de confiabilidade e tradução simultânea (Português, Inglês e Espanhol) via SDK `google-genai`.
- **Persistência & API:** Banco relacional `SQLite` com deduplicação e rotas assíncronas em `FastAPI`.
- **Interface:** Dashboard responsivo em `React` com alternância de tema (`Dark`/`Light`), seletor de idiomas instantâneo e modo *Blur Anti-Spoiler*.

---

## Autor

Desenvolvido por **Wagner Campos** — [GitHub](https://github.com/wagnercampos5)