# Developer Agent - Technical Development Document

## Overview

This document outlines the technical implementation plan for the next phase of the `ai-dev-agent` project: the **Developer Agent**. The Developer Agent will be responsible for reading tasks (GitHub issues), understanding the context of the project files, and generating or modifying code accordingly with the help of a language model (Claude preferred).

The key challenge is managing **project context** efficiently to avoid high API costs while maintaining relevant context for accurate code generation.

## Goals

- Allow the Developer Agent to perform tasks described in GitHub issues
- Provide relevant project context to the LLM in a scalable and cost-efficient way
- Support file read/write operations and code generation via diffs or patches
- Integrate Claude API for better long-context reasoning

## Architecture

CLI Command → Task Selector → Context Builder → Claude API Request → Code Generator Agent → File Writer / Patcher

## Components

### Task Selector

- Fetch tasks from GitHub
- Manual (`--issue-id`) or auto mode
- Parse title, body, labels

### Context Builder

- Walk directory
- Filter non-code files
- Chunk files
- Summarize with LLM (optional)
- Embed and retrieve relevant code

### Claude API Integration

- Use Claude Sonnet or Opus
- Prompt with task + summaries + code
- Get patch or code changes

### Code Generation & Diffing

- Prefer patch output
- Backup original files

### File Writer / Patcher

- Apply changes
- Support dry-run and --commit

## CLI Commands

- `aiagent dev --issue-id 42`
- `aiagent dev --auto`

## Cost Optimization

- Use Claude Sonnet when possible
- Cache summaries and embeddings
- Limit token use with chunking and filtering

## References

- https://docs.anthropic.com
- https://pkg.go.dev/path/filepath
- https://github.com/sourcegraph/go-diff
- https://platform.openai.com/docs/guides/embeddings

## Maintainer Notes

Use this doc as a basis for the next sprint. Break down tasks for CLI, context management, Claude integration, and patching logic.
