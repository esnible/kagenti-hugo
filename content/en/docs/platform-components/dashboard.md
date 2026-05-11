---
title: Kagenti Dashboard
description: >
  The unified operational interface across all platform pillars. Import agents and tools, run interactive tests, monitor deployments, and manage platform state from a single web-based interface.
weight: 6
---

![Dashboard screenshot](../dashboard.jpg)

# Agentic Workloads

## Agent Catalog

The Agent Catalog provides a list of running agents.  Agent Cards and health can be inspected, and dashboard users can chat with agents.

The catalog also provides a UI to deploy new agents.

## Tool Catalog

The Tool Catalog provides a list of running MCP tools.  The offered tools can be viewed, and the MCP Inspector can be used to query tools.

The catalog also provides a UI to deploy new tools.

## Skills

@@@ TODO

# Gateway and Routing

## MCP Gateway

The MCP Gateway provides a unified entry point for all Model Context Protocol (MCP) tools deployed in the platform. It handles tool discovery, routing, and protocol translation.

## AI Gateway

The AI Gateway manages LLM provider connections, API key rotation, request routing, and provides a unified interface for accessing multiple AI model providers.

## Gateway Policies

Define and manage policies that control traffic flow, rate limiting, authentication, and authorization for the MCP and AI gateways.

# Operations

## Observability

Access various dashboards to monitor the health, performance, traces, and network traffic of your deployed agents and tools.

## Administration

This section provides access to administrative functions, including identity and access management via the Keycloak console.
