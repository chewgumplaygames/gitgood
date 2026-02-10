# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a test repository demonstrating custom Claude Code agents with a two-tier architecture for handling coding questions.

## Custom Agents

Two specialized agents are available in `.claude/agents/`:

### coding-gatekeeper (Yellow)
- **Purpose**: First-level filter for conceptual/theoretical questions
- **Use when**: User asks about definitions, comparisons, best practices, or conceptual explanations that don't require code
- **Cannot provide**: Code examples, implementations, or syntax demonstrations
- **Escalates to**: code-architect-elite when code is needed

### code-architect-elite (Cyan)
- **Purpose**: Provides functional, production-ready code implementations
- **Use when**: User needs actual code examples, implementations, or working solutions
- **Principles**: Minimal perfection - only essential code, no placeholders, functional reality
- **Always verifies**: Target programming language before providing code

## Agent Workflow

1. User asks a coding question
2. If conceptual/theoretical → use coding-gatekeeper
3. If requires code examples → use code-architect-elite directly
4. coding-gatekeeper will explicitly state when escalation is needed

## Repository Structure

- `index.html` - Empty placeholder file
- `.claude/agents/` - Custom agent definitions
- `.claude/agent-memory/` - Persistent agent memory (auto-generated)
