# OpenClaw Docker Deployment with OpenRouter

This setup allows you to run OpenClaw using Docker, configured with OpenRouter as the AI provider, and exposed on port 7860.

## Prerequisites

- Docker
- Docker Compose
- OpenRouter API Key

## Usage

1.  Set your OpenRouter API Key as an environment variable:

    ```bash
    export OPENROUTER_API_KEY=your_key_here
    ```

2.  Run the Docker container:

    ```bash
    docker-compose -f docker-compose-openrouter.yml up --build
    ```

3.  Access OpenClaw at `http://localhost:7860` (if it exposes a web UI, or connect via WebSocket to `ws://localhost:7860`).

## Configuration

-   **Port**: The gateway is exposed on port `7860`.
-   **API Key**: The `OPENROUTER_API_KEY` is passed to the container.
-   **Binding**: The gateway binds to `0.0.0.0` to be accessible outside the container.

## Notes

-   The `--allow-unconfigured` flag is used to start the gateway without a local configuration file if one doesn't exist.
-   The configuration uses the `node openclaw.mjs gateway` command directly.
