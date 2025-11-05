# Virtual Personal Assistant

## Project Introduction

Our project aims at solving high demand for intelligent virtual assistants, combining with customizable UI, Live2D, MCP and LLM flexibility. To achieve the goal, our project has flexible UI with Live2D, model switching, status monitoring and speech I/O.  

## Badges

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20-blue.svg)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-blue.svg)](https://nextjs.org/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

## Features

* **Architecture**: Microservice-based architecture for modularity and scalability.
* **Frontend**:
  * Model selection and backend status monitoring.
  * Text/voice I/O with Live2D avatars for enhanced user interaction.
* **Backend**:
  * API Gateway for routing requests.
  * MCP Servers for handling tool calls (e.g., time, calendar, maps, RWTH service(Mensa, GYM) ).
* **LLM Integration**:
  * Supports both local and remote LLMs through Ollama (e.g.Qwen, gemma).
  * Available LLM demonstration and dynamic model switching.
* **CI/CD Pipeline**: Automated unit testing integrated with GitLab CI/CD.
* **Cross-Platform**: Compatible with Windows, macOS, and Linux.

## Project Structure

The project is organized with a clear and maintainable structure:

```markdown
📦 Virtual Personal Assistant
├── 📁 docs   
├── 📁 frontend
│   ├── 📁 Electron
│   │   ├── 📁 Live2D
│   │   │   ├── 📁 Framework
│   │   │   ├── 📁 public
│   │   │   └── 📁 src
│   │   ├── 📁 js
│   │   │   ├── index.js
│   │   │   ├── popup.js
│   │   │   ├── preload.js
│   │   │   ├── render-old.js
│   │   │   ├── renderer.js
│   │   │   ├── 📁 markdown
│   │   │   │   ├── marked.min.js
│   │   │   │   └── purify.min.js
│   │   ├── 📁 _test_
│   │   │   ├── index.test.js
│   │   │   ├── preload.test.js
│   │   │   └── renderer.test.js
│   │   ├── 📁 assets
│   │   │   ├── icon.ico
│   │   │   ├── icon.icns
│   │   │   └── icon.png
│   │   ├── index.html
│   │   └── package.json
├── 📁 backend
│   ├── 📁 MCPServer
│   │   ├── 📁 time-and-direction
│   │   │   ├── requirements.txt
│   │   │   └── main.py
│   │   ├── 📁 RWTH
│   │   │   ├── requirements.txt
│   │   │   ├── main.py
│   │   │   ├── gym.py
│   │   │   └── mensa.py
│   │   ├── 📁 research
│   │   │   └── main.py
│   ├── 📁 api-gateway
│   │   ├── api_gateway.py
│   │   └── 📁 client
│   │       └── vpa_client.py
├── 📁 tests
│   ├── test_api_gateway.py
│   ├── test_mcp_client.py
│   ├── test_MCPServer_research.py
│   ├── test_MCPServer_RWTH.py
│   └── test_MCPServer_time-and-direction.py
├── 📁 google-config
├── requirements.in
├── run.py
├── gitlab-ci.yml
└── README.md
```

### Prerequisites

* Python `3.10+`
* Node.JS `20`
* Electron `25`
* uv `0.7.17`
* remote server deployed LLMs
* API keys for Deepseek
* Other dependencies listed in `requirements.txt` and `package.json`
  
### Installation

1. **Clone the repository:**

    ```bash
    git clone git@git.rwth-aachen.de:i5/teaching/bllma-lab/ss2025/virtual-personal-assistant.git
    ```

2. **Using the `uv` tool ([Link](https://docs.astral.sh/uv/getting-started/installation/)):**
    - `cd Backend`
    - for the folders `api-gateway`, `MCPServer/research`, `MCPServer/RWTH`,`MCPServer/time-and-direction`, do the following:

3. **Install dependencies (thanks to `uv` this can be skipped):**

   ```bash
    cd <Folder>
    uv sync
    # Running the project will also install it to a .venv:
    uv run <filename.py>
   ```

4. **Electron SetUp**

   ```bash
   "node": "23.4.0",
   "npm": "11.3.0"
   ```

   > Linux/MacOS
   `curl https://get.volta.sh | bash`  

   > Windows
   `winget install Volta.Volta`

   After this step, restart VSCode, then open a new terminal, test these commands:

   ```bash
   volta --version
   node -v
   npm -v
   ```

   Success if you see version instead of error.

   ```bash
   cd FrontEnd\Electron
   npm install
   npm run start
   ```

## Usage

### start HPC server

1. login into the HPC account and go to terminal
2. `cd /hpcwork/yw701564/`
3. `./startOllama.sh`
4. In the same location, start a new terminal with `./ngrok http 11434` to get ngrok URL

### start application

1. start HPC server and obtain ngrok URL (for example`https://207f-134-61-46-206.ngrok-free.app/`)
2. start the API Gateway, MCP Server, Electron Frontend with `run.py` script:
   `uv run run.py`
   after starting, URL for remote HPC server or local ollama can be entered into the terminal:

   ```bash
   Enter the ngrok URL without '/' at the end :https://207f-134-61-46-206.ngrok-free.app
   ```

   or

   ```bash
   Enter the ngrok URL without '/' at the end : http://localhost:11434
   ```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them with clear, descriptive commit messages.
4. Push your branch to your fork.
5. Submit a merge request/pull request to the `main` branch of the original repository.

## Acknowledgements

* This application uses the awesome Electron framework.

* It utilizes the power of OpenAI, Ollama and open-source LLMs for natural language processing.

* It integrates Live2D for interactive avatars.

## Team Contributions

* **Nguyen, Toan**
  * **Group Coordinator & Backend development Lead**
  * Designed the project’s microservice architecture and decoupled the code-base to fit this architecture.
  * Developed the backend components
    - API gateway
    - MCP Client, LLM Client, and Agentic workflow for tool calls
    - Prompt-engineering and text processing to support agentic workflow
    - Backbone design and implementation of MCP Server tools logic
  * Set up build & deployment: Dockerize Backend and Live2D + Electron app bundling
  * Midterm and Final Presentation and Demo
* **Krümpelmann, Finnegan**
  * **Frontend Development Lead**
  * Designed and implemented the frontend interface and core functionalities.
  * Integrated interactive Live2D characters and enhanced user interaction.
    - Implementation of emotion changes and its integration into the agentic workflow
  * Developed ASR (Automatic Speech Recognition) and TTS (Text-to-
Speech) features to improve usability. 
  * Integrate all the frontend features together to get a better visual effect.  
  * Midterm and Final Presentation
* **Zhou, Dengyang**
  * **LLM Deployment & Integration**
  * Deployed large language models (LLMs) on remote servers and implemented communication between the server and the local application.
  * Contributed to the application’s connection logic and ensured robust end-to-end communication.
  * Implemented the MCP server RWTH with the functions: query the
mensa menu based on date, type or ingredient, and query the occupation of GYM.  
  * Midterm and final presentation
  * Main author of repo READMEs and technical report

## Demonstration Video

* A demonstration video of the application can be found in this GitHub directory (vpa-demo.mp4).