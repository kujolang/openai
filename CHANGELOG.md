# Changelog

## 0.2.0 - 2026-12-22

- Preserve Responses tool history, typed content, structured output and indexed embeddings.
- Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

- Scope ambient credentials to the OpenAI origin, enforce HTTPS and response bounds, and disable redirects.
- Preserve Responses tool history, typed content, structured output, terminal stream metadata, and token accounting.
- Implement numeric embedding hooks for the published SDK capability. Require Kujo 1.6.0 and pin the AI SDK source.

## 0.1.2

- Standardized README, examples, and documentation layout.

## 0.1.0

- Initial Responses API client and AI SDK driver.
