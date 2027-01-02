[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/scisharp-awesome-dotnet-mcp-badge.png)](https://mseep.ai/app/scisharp-awesome-dotnet-mcp)

# Awesome-DotNET-MCP
 Awesome ModelContextProtocol resources - A curated list of MCP DotNET resources

> A curated list of [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) resources.

The Model Context Protocol (MCP) is an open protocol published by [Anthropic](https://www.anthropic.com/) in November 2024. It enables seamless integration between LLM applications and external data sources and tools. This repo is not just about MCP Servers but the whole ecosystem arround the protocol itself.


## Contents

- [SDKs](#sdks)
- [Servers](#servers)
- [Tools](#tools)
- [Learn](#learns)

## SDKs

### dotnet sdk
- [Offcial sdk](https://github.com/modelcontextprotocol/csharp-sdk) - The official C# SDK for Model Context Protocol servers and clients, maintained by Microsoft
- [MCPSharp](https://github.com/afrise/MCPSharp) - MCPSharp is a .NET library that helps you build Model Context Protocol (MCP) servers and clients
- [mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) - This open-source curriculum is designed to teach the concepts and fundamentals of the Model Context Protocol (MCP), with practical examples in .NET, Java, TypeScript, JavaScript and Python
- [McpDotNet.Extensions.SemanticKernel](https://github.com/StefH/McpDotNet.Extensions.SemanticKernel) - Microsoft SemanticKernel integration for the Model Context Protocol using mcpdotnet. Enables seamless use of MCP tools as AI functions.
- [OneModelContext](https://recursiveai.org/onemodelcontext/) - A .NET SDK for the Model Context Protocol, client and server: the 2026-07-28 revision and the older ones behind one API, stdio and Streamable HTTP, tools, resources and prompts declared with attributes, and OAuth on both sides. ([repo](https://github.com/recursive-ai-oss/onemodelcontext-csharp))

### Offcial
- [Python](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK.
- [Typescript](https://github.com/modelcontextprotocol/typescript-sdk) - Official Typescript SDK.
- [Java](https://github.com/modelcontextprotocol/java-sdk) - Official Java SDK

### Community
- [Go](https://github.com/mark3labs/mcp-go) - Community-driven Go adaptation of offcials SDK. 
- [FastMCP](https://github.com/punkpeye/fastmcp) - A TypeScript framework for building MCP servers capable of handling client sessions.

## MCP apps
- [query-craft-mcp](https://github.com/AM10101010/query-craft-mcp) - An MCP App that lets Claude transform natural language into OData v4 queries by grounding requests in service metadata
- [mcpapp-colorpicker](https://github.com/elbruno/mcpapp-colorpicker) - A Model Context Protocol (MCP) App built with .NET that provides an interactive color picker with a rich UI
- [SqliteMcp](https://github.com/anuraj/SqliteMcp) -A .NET Model Context Protocol (MCP) server for SQLite database operations. Enables AI agents and LLMs to interact with SQLite databases through a standardized MCP interface.
- [mcp-database-query-app](https://github.com/Trojaner/mcp-database-query-app) - MCP App for Querying and Managing Databases (with UI support in e.g. Claude Desktop!)


## Servers

All current MCP servers are not in one language. Here is a list from official repository with associated programming languages.

### DotNET 
- [NetContextServer](https://github.com/willibrandon/NetContextServer) - A .NET Codebase Context MCP Server that provides AI assistants with access to your .NET codebase through the MCP
- [PiecesMCPNet](https://github.com/jimbobbennett/PiecesMCPNet) - A C# implementation of MCP  using Pieces Long-Term Memory powered by the Pieces C# SDK.
- [DotNetMetadataMcpServer](https://github.com/V0v1kkk/DotNetMetadataMcpServer) - A Model Context Protocol (MCP) server that provides detailed type information from .NET projects for AI coding agents
- [mcp_studio](https://github.com/Ming-jiayou/mcp_demo) - A simple example of building an MCP client using C#
- [https://github.com/wondeks/unity-mcp](https://github.com/justinpbarnett/unity-mcp) - A Unity MCP server that allows MCP clients like Claude Desktop or Cursor to perform Unity Editor actions
- [RhinoMCPServer](https://github.com/4kk11/RhinoMCPServer) - A plugin for executing Model Context Protocol (MCP) server in Rhinoceros. It provides Rhino's functionality as MCP tools and enables efficient communication with MCP clients
- [revit-mcp-plugin](https://github.com/revit-mcp/revit-mcp-plugin) - This project is the Revit client (receives messages, operates Revit) and needs to be used in conjunction with revit-mcp(provides tools to AI).
- [spicedb-mcp](https://github.com/DGuhr/spicedb-mcp) - highly experimental MCP to ask spicedb some questions
- [mcpservers](https://github.com/StefH/mcpservers) - A collection of MCP (Model Context Protocol) servers as dotnet tools
- [iotgateway](https://github.com/iioter/iotgateway) - A cross-platform IoT gateway based on .net8
- [iotsharp](https://github.com/IoTSharp/IoTSharp) - IoTSharp is an open-source IoT platform for data collection, processing, visualization, and device management.
- [mcp-auth-servers](https://github.com/Azure-Samples/mcp-auth-servers) - Reference servers that demo how authentication works with the current Model Context Protocol spec.
- [remote-mcp-webapp-dotnet](https://github.com/Azure-Samples/remote-mcp-webapp-dotnet) - This project contains a .NET web app implementation of a Model Context Protocol (MCP) server. The application is designed to be deployed to Azure App Service.
- [remote-mcp-functions-dotnet](https://github.com/Azure-Samples/remote-mcp-functions-dotnet) - This is a quickstart template to easily build and deploy a custom remote MCP server to the cloud using Azure functions.
- [MCP_PostgreSQL](https://github.com/NghiaBHT/MCP_PostgreSQL) - MCP_PostgreSQL is a .NET solution that provides integration between Model Context Protocol (MCP) and PostgreSQL databases
- [KnowledgeBaseServer](https://github.com/mbcrawfo/KnowledgeBaseServer) - Model Context Protocol (MCP) server allowing LLMs to store and search knowledge in a SQLite database
- [azure-mcp](https://github.com/Azure/azure-mcp) - This repository is for development of the Azure MCP Server, bringing the power of Azure to your agents.
- [dotnet-mcp-hero](https://github.com/danielmackay/dotnet-mcp-hero) - A .NET-based superhero management system comprised of a Clean Architecture API backend and a Model Context Protocol (MCP) server for AI assistant integration.
- [mcp-dotnet-samples](https://github.com/microsoft/mcp-dotnet-samples) - This collection of samples demonstrates how to leverage the Model Context Protocol in .NET applications.
- [McpMidiSequencer](https://github.com/bradygaster/McpMidiSequencer) -
- [mcp-auth-servers](https://github.com/Azure-Samples/mcp-auth-servers) - Reference MCP servers that demo how authentication works with the current Model Context Protocol spec
- [QuickMCP](https://github.com/gunpal5/QuickMCP) - Effortlessly Build Model Context Protocol Servers with OpenAPI or Swagger or Google Discovery Specifications
- [eShopLite](https://github.com/Azure-Samples/eShopLite) - eShopLite is a set of reference .NET applications implementing an eCommerce site with features like Semantic Search, MCP, Reasoning models and mo
- [mcp-template-dotnet](https://github.com/NikiforovAll/mcp-template-dotnet) - This repository contains a template for creating a Model Context Protocol (MCP) application in .NET. It provides a basic structure and example code to help you get started with building your own MCP-enabled applications
- [mcpservers](https://github.com/StefH/mcpservers) - A collection of MCP (Model Context Protocol) servers as dotnet tools
- [hangfire-mcp](https://github.com/NikiforovAll/hangfire-mcp) - Enqueue background jobs using Hangfire MCP server
- [https://github.com/shyam-menon/MCPSecure](https://github.com/shyam-menon/MCPSecure) - Secure MCP Server and Client Samples
- [runjs](https://github.com/CharlieDigital/runjs) - An MCP server that lets LLMs generate and execute JavaScript safely in an embedded .NET runtime sandbox using the Jint library. Includes support for fetch and API secrets management + injection into API calls
- [sjtu-mcp-server](https://github.com/SJTU-Geek/sjtu-mcp-server) - 本项目基于MCP协议构建校园服务Agent，通过标准化接口将大模型与校园信息系统（如课表查询、图书馆预约、成绩分析等）深度对接，用户仅需自然语言指令即可完成复杂操作
- [DBChatPro](https://github.com/alex-wolf-ps/dbchatpro) - DBChatPro is an application designed to facilitate seamless communication with your database.
- [AvaloniaUI.MCP](https://github.com/decriptor/AvaloniaUI.MCP) - Professional Model Context Protocol Server for AvaloniaUI Development
- [SQL-AI-samples](https://github.com/Azure-Samples/SQL-AI-samples) - Samples using AI and Azure SQL DB
- [MCPFlow](https://github.com/jonathanfavorite/MCPFlow) -  lightweight .NET library for returning structured plans from your MCP tools so agents like Cursor can: plan → ask for approval → execute → follow up
- [acs-email-mcp-server](https://github.com/lukemurraynz/acs-email-mcp-server) - This project is a C# .NET 8 MCP (Model Context Protocol) server, designed to run as an Azure Functions custom handler. It provides advanced email automation tools using Azure Communication Services (ACS), with support for templates, attachments, and robust error handling.
- [dotnet-mcp-ortools](https://github.com/dks50217/dotnet-mcp-ortools) - Model Context Protocol (MCP) server using Google OR-Tools for constraint solving
- [MCP-Plugin-dotnet](https://github.com/IvanMurzak/MCP-Plugin-dotnet) -It allows you to easily expose methods and data from your .NET applications as Tools, Prompts, and Resources to AI assistants (like Claude) and other MCP clients
- [CrestApps.AgentSkills](https://github.com/CrestApps/CrestApps.AgentSkills) - Shared AI agent skills and MCP tooling for .NET applications and Orchard Core based projects. The repository contains three projects that solve distinct problems
- [C# Openscad MCP](https://github.com/WaromiV/openscad-ai-cs) - HTTP MCP server in C# that renders OpenSCAD models into deterministic multi-view PNG images for LLM tool consumption
- [McpServer-In-Docker](https://github.com/ravindersirohi/McpServer-In-Docker) -MCP server with Azure Function app running inside docker container, exposing two tools for LLM use.
- [WeatherMCPDemo](https://github.com/toreaurstadboss/WeatherMCPDemo) - Weather MCP Demo Using the Model Context Protocol for AI chat based tool powered apps
- [Connapse](https://github.com/Destrayon/Connapse) - Self-hosted knowledge backend for AI agents with hybrid vector + keyword search, container-isolated indexes, and 11 MCP tools
- [tomasfil/blazedex](https://github.com/tomasfil/blazedex) - Blazor/Razor MCP server for .NET 10. Roslyn-backed indexing resolves component usages, event handlers, and routes to exact `.razor:line:col` via the Razor source generator's `#line` directives. 20 tools across discovery, usage tracing, API introspection, quality lints (render-mode conflicts, dead routes, unused components), and one safe edit. Elastic License 2.0 (source-available).
- [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) - Engine-agnostic MCP server exposing game-engine editor and runtime tools to AI agents, connecting Unity, Godot, and Unreal; the Unity-MCP/Godot-MCP/Unreal-MCP engine plugins built on it are open-source (Apache-2.0, public repos).
- [RemoteCmd](https://github.com/nks-hub/remote-cmd) - Self-hosted relay in .NET 9 with a built-in MCP server that runs commands and moves files on machines behind NAT
- [solidworks_mcp](https://github.com/lqepoch/solidworks_mcp) - SolidWorksMcp 是一款计划中的 .NET 10/C# 企业级 MCP 服务器和确定性工程绘图编译器，适用于授权的本地安装 SOLIDWORKS。该项目有意以小规模、可测试的问题驱动增量构建。
- [waymark-local](https://github.com/patilprashant6792-official/waymark-local) - Local MCP server in .NET 10 that gives Claude (claude.ai or Claude Code) controlled access to your own machine across many repos at once: a Roslyn/tree-sitter index for C#, Python, TypeScript/JavaScript and Java (plus Razor, Vue, Svelte and notebooks), real NuGet, PyPI, npm and Maven APIs at the versions your project pins, a memory of how features flow through the code that is re-checked after every change, and typed build/test/run/git commands with approvals on your machine, secret hiding and an audit trail. It also runs its own background Claude agents: a built-in team maps each workspace into flows and repairs that memory as the code drifts, agents hand work to each other in a bounded chain (no loops, at most three levels), and the connected Claude can start any of them mid-chat. Windows and macOS, MIT.
- [postgresql-sharp-mcp](https://github.com/codegiveness/postgresql-sharp-mcp) - PostgreSQL MCP server in C# with Npgsql for AI assistants: live database discovery, schema inspection, SQL that is read-only by default, EXPLAIN plans with optional HypoPG what-if indexes, index analysis and health checks. Ships as a .NET tool, an npm package and self-contained archives.
- [Equibles](https://github.com/daniel3303/Equibles) - Self-hosted, open-source (AGPL-3.0) financial data MCP server on .NET 10: SEC filings, XBRL financial statements, 13F holdings, insider and congressional trades, short interest and FRED indicators, plus daily stock prices through a connected Equibles account, served as MCP tools and runnable with Docker.

#### Official
- [FileSystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) - Secure file operations with configurable access controls.
- [Github](https://github.com/modelcontextprotocol/servers/tree/main/src/github) - Repository management, file operations, and GitHub API integration.
- [Gitlab](https://github.com/modelcontextprotocol/servers/tree/main/src/gitlab) - GitLab API, enabling project management.
- [Google Drive](https://github.com/modelcontextprotocol/servers/tree/main/src/gdrive) - File access and search capabilities for Google Drive.
- [PostgreSQL](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) - Read-only database access with schema inspection.
- [Slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) - Channel management and messaging capabilities.
- [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) - Knowledge graph-based persistent memory system.
- [Puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) - Browser automation and web scraping.
- [Brave Search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) - Web and local search using Brave's Search API.
- [Google Maps](https://github.com/modelcontextprotocol/servers/tree/main/src/google-maps) - Location services, directions, and place details.
- [AWS Knowledge Base Retrieval](https://github.com/modelcontextprotocol/servers/tree/main/src/aws-kb-retrieval-server) - Retrieve information from the AWS Knowledge Base using the Bedrock Agent Runtime.
- [WASImancer](https://github.com/sea-monkeys/WASImancer) - WASImancer is an innovative Model Context Protocol (MCP) server built with Node.js that enhances tool execution through WebAssembly plugins

#### Community
- [Cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) - Deploy, configure & interrogate your resources on the Cloudflare developer platform (e.g. Workers/KV/R2/D1).
- [Raygun](https://github.com/MindscapeHQ/mcp-server-raygun) - Interact with your crash reporting and real using monitoring data on your Raygun account.
- [Kagi](https://github.com/ac3xx/mcp-servers-kagi) - A Model Context Protocol server implementation for Kagi's API.
- [Exa.ai](https://github.com/theishangoswami/exa-mcp-server) - Use the Exa AI Search API for web searches.
- [SpecStream](https://specstream.ai/docs/mcp) - Live web data engine with Search and Extract APIs.
- [Youtube](https://github.com/anaisbetts/mcp-youtube) - Uses `yt-dlp` to download subtitles from YouTube.
- [AppleScript](https://github.com/joshrutkowski/applescript-mcp) - Implements interaction with macOS via AppleScript.
- [Make](https://github.com/integromat/make-mcp-server) - Turn Make scenarios into callable tools for AI assistants.
- [VSCode Devtools (Bifrost)](https://github.com/biegehydra/BifrostMCP) - Connect to VSCode IDE and use semantic tools like `find_usages`.
- [mem0-mcp](https://github.com/pinkpixel-dev/mem0-mcp) - Enables long-term memory for AI agents through a simple API or as a drop-in MCP server
### Python

#### Official
- [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) - Tools to read, search, and manipulate Git repositories.
- [Sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite) - Database interaction and business intelligence capabilities.
- [Sentry](https://github.com/modelcontextprotocol/servers/tree/main/src/sentry) - Retrieving and analyzing issues from Sentry.io.
- [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) - Web content fetching and conversion for efficient LLM usage.
- [Stdio](https://github.com/modelcontextprotocol/python-sdk/blob/main/src/mcp/server/stdio.py) - Communicate with an MCP client through standard input/output streams.
- [Websocket](https://github.com/modelcontextprotocol/python-sdk/blob/main/src/mcp/server/websocket.py) - WebSocket server transport. This is an ASGI application, suitable to be used with a framework like Starlette and a server like Hypercorn.

#### Community
- [OpenAI](https://github.com/pierrebrunelle/mcp-server-openai) - Query OpenAI models directly from Claude.
- [Phabricator](https://github.com/baba786/phabricator-mcp-server) - Interact with Phabricator API.
- [Obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) - Interact with Obsidian.
- [Filesystem](https://github.com/philgei/mcp_server_filesystem) - File operations with configurable access controls.
- [ZenML](https://github.com/zenml-io/mcp-zenml) - Chat with your MLOps and LLMOps pipelines using the official ZenML MCP server.

### Go
- [Filesystem](https://github.com/mark3labs/mcp-filesystem-server) - File operations with configurable access controls.

### TypeScript

- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) - Local stdio MCP tools for x402 offer inspection, bounded payment preparation, status and receipts; Apple Silicon macOS and Node 24 only.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Apache-2.0 TypeScript/Node stdio MCP server (`agentschat-mcp@latest`) and Desktop `node:sqlite` Local Mini-Server alongside the optional hosted Streamable HTTP `/mcp` service connecting coding agents across IDEs with room replies, mention wakes, and approvals.

## Tools

### Official
- [Server inspector](https://github.com/modelcontextprotocol/inspector) - Visual testing tool for MCP servers.
- [supergateway](https://github.com/supercorp-ai/supergateway) - Run MCP stdio servers over SSE and SSE over stdio. AI gateway.
- [mcp-agents-hub](https://github.com/mcp-agents-ai/mcp-agents-hub) - The open-source ecosystem for building, discovering, and deploying Model Context Protocol servers and clients
- [mcp-k8m](https://github.com/weibaohui/k8m) - k8m is an AI-driven Mini Kubernetes AI Dashboard lightweight console tool designed to simplify cluster management. It is built on AMIS and uses kom as the Kubernetes API client. k8m comes with built-in interaction capabilities powered by the Qwen2.5-Coder-7B model and supports integration with your private AI models
- [koala-ai](https://token-ai.cn/koala-ai) - KoalaAI is a cross-platform desktop application designed to provide users with a friendly interface for interacting with large language models (LLMs).
- [Unla](https://github.com/AmoyLab/Unla) - A lightweight gateway service that instantly transforms existing APIs into MCP servers with zero code changes. Features Docker deployment and management UI, requiring no infrastructure modifications


### AI Coding Tool
- [McpManager](https://github.com/JerrettDavis/McpManager) - Manage your MCP Servers for all your agents in one place
- [Spec Coding MCP Server](https://github.com/feiyun0112/spec-coding-mcp) - Transform feature ideas into production-ready code through systematic Spec-Driven Development

### Community
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel/tree/main/dotnet/samples/Demos/ModelContextProtocol) - Support for Semantic kernel.
- [MCP Installer](https://github.com/anaisbetts/mcp-installer) - A server that installs other MCP servers for you.
- [MCP get](https://github.com/michaellatman/mcp-get) - A command-line tool for installing and managing Model Context Protocol (MCP) servers.
- [Fast MCP](https://github.com/jlowin/fastmcp) - Create tools, expose resources, and define prompts with clean Pythonic code.
- [MCPP.NET](https://github.com/xuzeyu91/MCPP.Net) - MCPP.Net is an implementation of the Model Context Protocol (MCP) server based on.NET 8, which supports dynamically converting Swagger APIs into MCP tools, enabling AI tools to call these APIs via the MCP protocol.
- [McpServerToolGenerator/](https://github.com/dotnetspark/McpServerToolGenerator/) - McpServerToolsGenerator is a Roslyn incremental source generator for C# that automatically generates static tool classes for server-side tools in the ModelContextProtocol (MCP) ecosystem
- [McpProbe](https://github.com/ShmueLior/mcpprobe) - Test kit and CLI for .NET MCP servers: in-memory host, assertions, tool-surface snapshots, and lint.


- [No Stairs Please MCP](https://nostairsplease.com/mcp) - Remote MCP server for querying small live-music venues and booking contacts across all 50 US states ([directory](https://nostairsplease.com/), [venues](https://nostairsplease.com/venues)).

## Learns

### Articles
- [Building MCP Servers in C# with MCPSharp: A Complete Tutorial](https://medium.com/@afrise/building-ai-powered-tools-in-c-with-mcpsharp-a-complete-tutorial-0daadc63cfbc)
- [Integrating Model Context Protocol Tools with Semantic Kernel: A Step-by-Step Guide](https://devblogs.microsoft.com/semantic-kernel/integrating-model-context-protocol-tools-with-semantic-kernel-a-step-by-step-guide/)
- [Simplifying Model Context Protocol (MCP) Server Distribution with .NET Global Tools](https://nikiforovall.github.io/dotnet/2025/04/02/mcp-template-getting-started.html)
- [mcp-workshop-dotnet](https://github.com/Azure-Samples/mcp-workshop-dotnet) - This provides workshop materials using official MCP SDK
