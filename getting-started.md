# Getting Started

## Quick Start Guide

Welcome to ReCloud! This guide will help you get up and running with the complete ReCloud system in just a few minutes.

## Prerequisites

Before installing ReCloud, ensure you have:

- **Node.js 18+** and **npm** installed
- **Google Gemini API key** (get one at [Google AI Studio](https://makersuite.google.com/app/apikey))
- **Cursor IDE** (recommended for MCP integration)
- **Git** for cloning repositories

## Installation

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

Create environment configuration:

```bash
cp .env.example .env
```

Edit `.env`:
```bash
GEMINI_API_KEY=your_api_key_here
PORT=3001
NODE_ENV=development
```

### 3. Start the System

```bash
# Start the complete system
npm run dev

# Or start individual components
npm run start:api    # Start API server
npm run start:app    # Start application
npm run start:tray   # Start tray application
```

## First Use

### 1. Configure API Key

1. Launch the desktop application (you should see the tray icon)
2. Right-click the tray icon and select "Settings"
3. Enter your Google Gemini API key
4. Configure agent behavior settings

### 2. Verify Installation

1. Check tray icon shows green (system healthy)
2. Open Cursor IDE
3. Try a simple command like `@recloud analyze sentiment of "I love this product!"`

### 3. Activate Tools

1. In the desktop application, click "Tools" to open the tools dashboard
2. Select the tools you want to use
3. Click "Restart Server" to apply changes

## Basic Usage

### Simple Tool Execution

```bash
# In Cursor IDE, use MCP commands
@recloud analyzeSentiment "This product is amazing!"

@recloud generateCode "Create a Python function to calculate fibonacci numbers"

@recloud generateQR "https://recloud.dev"
```

### Workflow Execution

```bash
# Complex multi-step workflows
@recloud analyzeSentiment and then generate a response email
```

## Next Steps

- **Read the [Architecture Overview](architecture.md)** to understand the system
- **Explore [Core Components](core-components.md)** for detailed functionality
- **Check [Configuration](configuration.md)** for advanced setup options
- **Review [Tools Catalog](tools-catalog.md)** for available capabilities

## Troubleshooting

### Common Issues

- **Red tray icon**: Check if API server is running on port 3001
- **"Tool not found"**: Ensure tools are activated in desktop application settings
- **API errors**: Verify your Gemini API key is valid and has quota

### Getting Help

- Check [Common Issues](common-issues.md) for solutions
- Review [FAQ](faq.md) for frequently asked questions
- Enable [Debug Mode](debug-mode.md) for detailed logging

---

*Congratulations! You're now ready to harness the power of autonomous AI workflows with ReCloud.*