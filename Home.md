# Uniclare Client Wiki

Welcome to the official wiki for the Uniclare Client (Unofficial) project.
This wiki provides a complete guide to the Unofficial Uniclare Client — a project designed to reveal full end‑semester marks, detailed result breakdowns, hidden fields, and to offer a more transparent academic dashboard than the official Uniclare or Student Uni Portal. The project includes a frontend, a FastAPI backend, and an MCP server, all aimed at delivering a richer and more open student‑centric experience.

This documentation will help you understand how the system works, how to run it, and how to extend it.

---

## Documentation

Use the links below to explore each part of the system:


- [Getting Started](#)  
  Detailed guide for the client usage.

- [API Documentation](https://github.com/viraj-sh/uniclare-client/wiki/API-Documentation)  
  Details for all API endpoints, authentication flow, data models, and usage notes.

- [Frontend Documentation](https://github.com/viraj-sh/uniclare-client/wiki/Frontend-Documentation)  
  Structure of the static frontend, how it communicates with the API, and steps for customization.

- [MCP Documentation](https://github.com/viraj-sh/uniclare-client/wiki/MCP-Documentation)  
  Information about the MCP server, the `/mcp` endpoint, supported tools, and usage with LLM/MCP clients.

---

## Project Overview

The repository includes three main components:

- **API:** FastAPI-based backend for authentication, profile, result, timetable, notification, and related features.  
- **Frontend:** Lightweight static interface designed to interact with the API.  
- **MCP Server:** Provides the Model Context Protocol endpoint for programmatic integrations.

Each component is open-source and can be used individually or together as part of the full client.

---

# Running the Client

The client can be run using:

* Prebuilt release
* Docker image
* Local development environment

> For detailed setup instructions, refer to the [Getting Started](https://github.com/viraj-sh/uniclare-client/wiki/Getting-Started) page.

> If you prefer quick instructions, see the project [Installation & Usage](https://github.com/viraj-sh/uniclare-client?tab=readme-ov-file#installation--usage) section in [README](https://github.com/viraj-sh/uniclare-client?tab=readme-ov-file#unofficial-uniclare-client).
