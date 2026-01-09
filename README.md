# ReCloud

**Advanced AI orchestration platform that transforms coding assistants into autonomous workflow engines**

Welcome to ReCloud - a revolutionary three-tier architecture that elevates standard AI assistants to enterprise-grade autonomous workflow orchestration systems. Whether you're a developer seeking sophisticated tool integration, an administrator managing complex deployments, or an organization requiring advanced AI capabilities, this documentation provides comprehensive guidance for the entire ReCloud ecosystem.

## What's Inside

* **👨‍💻** [**User Guide**](getting-started.md) - Learn how to use ReCloud, configure agents, and execute complex workflows
* **👨‍💼** [**Admin Manual**](admin-overview.md) - Master system administration, deployment, and monitoring
* **🔧** [**Technical Reference**](architecture.md) - Deep dive into architecture, APIs, components, and development
* **🧪** [**Testing & Security**](testing.md) - Understand our testing strategy and security measures
* **🔍** [**Troubleshooting**](common-issues.md) - Quick solutions to common issues and error resolution

## Key Features at a Glance

✅ **Autonomous Workflows** - Transform simple prompts into complex multi-step AI orchestrations\
🔄 **Hybrid Execution** - Intelligent routing between remote AI processing and local hardware acceleration\
🎯 **IDE Integration** - Seamless integration with modern IDEs through Model Context Protocol\
⚙️ **Dynamic Configuration** - Runtime agent behavior adaptation through policy-based directives\
🛡️ **Enterprise Security** - Comprehensive authentication, validation, and access control\
📊 **Advanced Monitoring** - Real-time performance tracking and system health analytics

## System Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[Desktop Application<br/>System Orchestrator]
    end

    subgraph "Logic Layer"
        MCP[MCP Server<br/>Tool Interface]
    end

    subgraph "Service Layer"
        API[REST API Server<br/>Workflow Engine]
    end

    subgraph "External Services"
        GEMINI[Google Gemini AI]
        FS[(File System)]
        CURSOR[Cursor IDE<br/>Client]
    end

    CURSOR --> UI
    UI --> MCP
    MCP --> API
    API --> GEMINI
    MCP --> FS
    API --> FS
```

***

_Start with the_ [_Quick Start Guide_](getting-started.md) _or jump directly to your area of interest using the navigation menu._