---
layout: default
title: AI
---

# AI

The following applications primarily focus on Artificial Intelligence.

## Utilities

[prompt2json](https://github.com/UnitVectorY-Labs/prompt2json): Unix-style CLI that sends a system instruction, required JSON Schema, and text or file inputs to Vertex AI (Gemini models) and returns schema-validated JSON for easy batch processing.

[json2mdplan](https://github.com/UnitVectorY-Labs/json2mdplan): Unix-style CLI that extracts structure-only JSON, uses Vertex AI (Gemini) structured outputs to generate a schema-validated Markdown plan, then renders Markdown locally from the original JSON without sending raw values to the model.

[goauthorllm](https://github.com/UnitVectorY-Labs/goauthorllm): A terminal UI for using an LLM to continue, review, and copy edit Markdown documents in place.

[localmodelproxy](https://github.com/UnitVectorY-Labs/localmodelproxy): Local OpenAI-compatible proxy for routing model requests across configurable backends while handling credentials and tracking token usage.

[skilldrop](https://github.com/UnitVectorY-Labs/skilldrop): A command line application for managing Git-backed skill catalogs and safely placing selected skills into agent-specific workspace paths.

## Agent Automation

[release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller): Automatically turns GitHub releases into AI-generated announcement posts by researching code changes and drafting publishable markdown.

[uvy-labs-blog](https://github.com/UnitVectorY-Labs/uvy-labs-blog): Blog for @UnitVectorY-Labs

## Containers

[hallucinateapi](https://github.com/UnitVectorY-Labs/hallucinateapi): Implements every GET and POST operation in an OpenAPI spec by using each operation’s description as the LLM instruction, validating inputs, and returning schema-constrained JSON that behaves like a normal API response.

## Third Party Containers

[docker-llama.cpp-cuda](https://github.com/UnitVectorY-Labs/docker-llama.cpp-cuda): Built from upstream llama.cpp as a CUDA-enabled llama-server container for local LLM inference with a simple, reproducible Docker workflow.

[docker-TensorFold](https://github.com/UnitVectorY-Labs/docker-TensorFold): Built from upstream TensorFold as a CUDA-enabled tensorfold-native container for local LLM inference with a simple, reproducible Docker workflow.

[docker-llama-swap](https://github.com/UnitVectorY-Labs/docker-llama-swap): Built from upstream llama-swap as a Docker image with the necessary components to manage docker images on the host.

[docker-breeze-tts](https://github.com/UnitVectorY-Labs/docker-breeze-tts): Lean CUDA/PyTorch runtime for Breeze-TTS-2 streaming inference on ARM64 and AMD64

[docker-fish-speech](https://github.com/UnitVectorY-Labs/docker-fish-speech): Lean Fish Speech S2-Pro CUDA inference runtime for GB10 ARM64 and AMD64; externally mounted weights

[docker-parakeet-tdt](https://github.com/UnitVectorY-Labs/docker-parakeet-tdt): Purpose-built NVIDIA Parakeet TDT GGUF CUDA transcription server with NeMo-Speech.cpp

[docker-step-audio-editx](https://github.com/UnitVectorY-Labs/docker-step-audio-editx): Purpose-built Step-Audio-EditX CUDA 13 voice-cloning API; native ARM64/AMD64 images, external weights

[docker-kokoro](https://github.com/UnitVectorY-Labs/docker-kokoro): Offline CUDA-only Kokoro-82M OpenAI-compatible speech serving; native ARM64/AMD64 GHCR images

[gcspdf2mdapi](https://github.com/UnitVectorY-Labs/gcspdf2mdapi): An API that converts PDFs stored in Google Cloud Storage to Markdown format using OCR or direct text extraction.

## Omarchy

[omarchy-plugin-llama-swap](https://github.com/UnitVectorY-Labs/omarchy-plugin-llama-swap): Omarchy bar plugin for monitoring and controlling Llama Swap

## Model Context Protocol (MCP) Servers

[mcp-graphql-forge](https://github.com/UnitVectorY-Labs/mcp-graphql-forge): A lightweight, configuration-driven MCP server that exposes curated GraphQL queries as modular tools, enabling intentional API interactions from your agents.

[mcp-acronym-lookup](https://github.com/UnitVectorY-Labs/mcp-acronym-lookup): A lightweight, configuration-driven MCP server that ingests a CSV of acronyms and initialisms to expose a lookup tool for their full meanings and descriptions.

[mcp-rest-forge](https://github.com/UnitVectorY-Labs/mcp-rest-forge): A lightweight, configuration-driven MCP server that exposes curated REST queries as modular tools, enabling intentional API interactions from your agents.

[mcp-tf-provider-docs](https://github.com/UnitVectorY-Labs/mcp-tf-provider-docs): A configurable MCP server that indexes and serves Terraform/Tofu provider documentation from a local Git repo to power accurate, context-aware code generation.

[mcp-vertex-search-snippets](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets): A lightweight MCP server that integrates with Vertex AI Search to retrieve configurable snippets and extractive segments for document discovery.

[mcp-filter-proxy](https://github.com/UnitVectorY-Labs/mcp-filter-proxy): An MCP server that proxies requests to a remote MCP server while supporting tool filtering and auth header injection.
