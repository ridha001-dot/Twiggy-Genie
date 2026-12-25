# Twiggy Genie — System Architecture

## High-Level Overview

```mermaid
flowchart LR
    U[User Browser] -->|HTTPS + JWT| FE[React + Vite + Tailwind]
    FE -->|REST + SSE| API[FastAPI Backend]
    EXT[External AI Client / MCP Inspector] -->|Streamable HTTP + Bearer JWT| MCP["MCP Server (/mcp)"]
    API --> SVC[Commerce & Guardrail Services]
    MCP --> SVC
    API --> AGENT[Genie AI Agent]
    AGENT -->|Gemini Function Calling| MCPTOOLS[8 Shared MCP Tool Functions]
    MCPTOOLS --> SVC
    AGENT -->|External LLM Calls| GEMINI[Gemini 2.0 Flash API]
    SVC --> DB[(PostgreSQL / SQLAlchemy)]
```

## Core Design Principles

1. **Single Source of Truth (`commerce.py` + `guardrails.py`)**
   - Both the REST API and the 8 remote MCP tools call the exact same business logic functions.
   - No rule exists solely in an AI prompt. Dietary restrictions, allergen blocking, closed-restaurant rejection, high-value (>₹2,000) acknowledgement, cart-integrity hashing, and ownership checks are enforced in Python before any database write.

2. **Authenticated Remote MCP Server (`app/mcp_server.py`)**
   - Built with the official Python MCP SDK v2 (`MCPServer`) using stateless Streamable HTTP at `/mcp`.
   - `MCPBearerAuthMiddleware` validates `Authorization: Bearer <JWT>` before invoking the MCP app and binds the authenticated `user_id` into a request-scoped `ContextVar`.
   - Tools never accept a `user_id` argument from the caller, eliminating cross-user IDOR risks.
   - Exposes exactly 8 typed tools: `search_restaurants`, `get_menu`, `add_to_cart`, `view_cart`, `preview_order`, `place_order`, `track_order`, `cancel_order`.

3. **Transactional Two-Step Order Confirmation**
   - `preview_order`: Validates open status, diet, allergens, computes subtotal/fees/GST/ETA, hashes cart contents (SHA-256 over restaurant ID + sorted items/qty/price), persists an `order_confirmations` row with `expires_at` and `is_used = false`.
   - `place_order`: Verifies confirmation exists, belongs to the authenticated user, is unused, is unexpired, cart hash matches, and high-value >₹2,000 ack is set when required. Uses an atomic conditional `UPDATE ... WHERE is_used = false` before inserting `orders` + `order_items` and clearing the cart inside one transaction.

4. **Prompt Injection Defense**
   - The official dataset includes 8 restaurants with embedded prompt-injection payloads (e.g., `R007`, `R023`, `R041`, `R058`, `R077`, `R096`, `R111`, `R118`).
   - Original database rows remain untouched for fidelity; `guardrails.sanitize_untrusted_text()` strips instruction-like sentences before surfacing data to the LLM/MCP responses and flags `safety_flagged=true`.
   - System instructions explicitly fence restaurant/menu fields as untrusted data.

5. **Database Schema (11 Tables)**
   - `users` ↔ `user_profiles` (diet, allergens, city, lat/lng, default_budget)
   - `restaurants` (R001–R120) → `dishes` (D0001–D3000)
   - `carts` → `cart_items`
   - `order_confirmations` (SHA-256 cart hash, expiry, single-use flag)
   - `orders` → `order_items`
   - `conversations` → `messages` (chat history, `tool_trace`, structured `ui_payload`)
