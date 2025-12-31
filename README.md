# AiMarketResearch Crew

Welcome to the AiMarketResearch Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

### Configuration & Setup

1. **Environment Setup**
    Copy the example environment file:
    ```bash
    cp .env.example .env
    ```

2. **Choose your LLM Provider**

    **Option A: Ollama (Local - Recommended)**
    1. Download and install [Ollama](https://ollama.com).
    2. Pull the required model:
       ```bash
       ollama pull qwen2.5-coder:7b
       ```
    3. Your `.env` comes pre-configured for this!

    **Option B: Gemini / OpenAI**
    1. Get your API key.
    2. Add it to `.env` and comment out the Ollama settings.

3. **Get a Search Tool Key**
    1. Sign up at [serper.dev](https://serper.dev) (Free tier available).
    2. Add your key to `SERPER_API_KEY` in `.env`.

### Customizing Agents
- Modify `src/agents.yaml` to define your agents
- Modify `src/tasks.yaml` to define your tasks
- Modify `src/ai_market_research/crew.py` to add your own logic, tools and specific args
- Modify `src/ai_market_research/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the ai-market-research Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The ai-market-research Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the AiMarketResearch Crew or crewAI.
- Visit the [CrewAI documentation](https://docs.crewai.com)
- Reach out through the [CrewAI GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join the CrewAI Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with the CrewAI docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
