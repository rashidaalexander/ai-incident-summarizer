# AI Incident Summarizer

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Status: alpha](https://img.shields.io/badge/status-alpha-blueviolet.svg)

> **Note**: This project is under active development. Contributions are welcome!

## Overview

AI Incident Summarizer helps security teams quickly make sense of chaotic log data by leveraging large language models. It automatically extracts key events, stitches them into a narrative timeline, and suggests actions to accelerate incident response.

## Features

- **Multi-source log ingestion**: parse logs from SIEMs, EDRs, firewalls, cloud providers and more.
- **Key event extraction**: use AI to detect important events such as logins, privilege escalations and anomalies.
- **Narrative summarization**: generate a human-readable timeline of the incident, preserving context.
- **Actionable recommendations**: produce next-step suggestions and potential remediation paths.
- **Integration ready**: export summaries via JSON, PDF or API to integrate with ticketing or SOAR platforms.

## Installation

### Using Python

```sh
# Clone the repository
git clone https://github.com/rashidaalexander/ai-incident-summarizer.git
cd ai-incident-summarizer

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows use `venv\\Scripts\\activate`

# Install dependencies
pip install -r requirements.txt
```

### Using Docker

```sh
docker pull ghcr.io/rashidaalexander/ai-incident-summarizer:latest
docker run -it --rm -v $(pwd)/logs:/logs ghcr.io/rashidaalexander/ai-incident-summarizer:latest /logs/sample.log
```

### Cross-platform Binaries

Packages for Windows, macOS and Linux will be provided in future releases. Stay tuned!

## Usage

From the CLI:

```sh
# Summarize a log file
python main.py summarize --input /path/to/incident.log --output summary.md

# Generate a JSON summary
python main.py summarize --input /path/to/logs --output summary.json --format json
```

## Try it online

You can experiment with AI Incident Summarizer directly in your browser via our web interface: [Try it online](https://example.com/ai-incident-summarizer). Upload your log file and receive an instant narrative summary.

## Contributing

We welcome contributions! Please fork this repository and submit a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

This project is licensed under the MIT License.

## Contact

- Email: alexanderent1@outlook.fr
- LinkedIn: [Rashida Alexander](https://linkedin.com/in/rashida-alexander-16127719b)
