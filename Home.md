# Uniclare Client Wiki

This wiki provides a complete guide to the Unofficial Uniclare Client — a project designed to reveal full end‑semester marks, detailed result breakdowns, hidden fields, and to offer a more transparent academic dashboard than the official Uniclare or Student Uni Portal. The project includes a frontend, a FastAPI backend, and an MCP server, all aimed at delivering a richer and more open student‑centric experience.

This documentation will help you understand how the system works, how to run it, and how to extend it.

---

## Documentation

Use the links below to explore each part of the system:

- [API Documentation](https://github.com/viraj-sh/uniclare-client/wiki/API-Documentation)  
  Details for all API endpoints, authentication flow, data models, and usage notes.

- [Frontend Documentation](https://github.com/viraj-sh/uniclare-client/wiki/Frontend-Documentation)  
  Structure of the static frontend, how it communicates with the API, and steps for customization.

- [MCP Documentation](https://github.com/viraj-sh/uniclare-client/wiki/MCP-Documentation)  
  Information about the MCP server, the `/mcp` endpoint, supported tools, and usage with LLM/MCP clients.

---

## Project Overview

The repository includes three main components:

- **API:** FastAPI-based backend for authentication, semesters, subjects, documents, attendance, and related features.  
- **Frontend:** Lightweight static interface designed to interact with the API.  
- **MCP Server:** Provides the Model Context Protocol endpoint for programmatic integrations.

Each component is open-source and can be used individually or together as part of the full client.

---

# Running the Client

You can run the Uniclare Client in multiple ways:

* **Prebuilt Releases** — Download and run directly.
* **One‑Click Render Deployment** — Instantly deploy to the cloud.
* **Run from Source** — Clone the repo and start development mode.
* **Build from Source** — Full build workflow for contributors.
* **Docker** — Containerized execution on any platform.

> For detailed setup instructions, refer to the [Getting Started](https://github.com/viraj-sh/uniclare-client?tab=readme-ov-file#installation--usage) page.

> If you prefer quick instructions, see the project [README](https://github.com/viraj-sh/uniclare-client?tab=readme-ov-file#installation--usage).

---

# Disclaimer

This is an unofficial project created solely for educational and personal use. It is not affiliated with Uniclare, the Student Portal, or any college. Use responsibly. The author is not liable for misuse, data issues, or any policy violations.
