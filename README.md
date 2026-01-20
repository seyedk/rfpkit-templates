# RFP Kit Templates

This repository contains the templates, scripts, and command files for [RFP Kit](https://github.com/pacbits/rfpkit) - a structured framework for developing high-quality RFP responses using AI agents.

## What's Included

### Templates
- **Command Templates** (`templates/commands/`) - AI agent slash command definitions
- **Prompt Templates** (`templates/prompts/`) - Prompt files for GitHub Copilot and other agents
- **Section Templates** - Structured templates for RFP proposal sections
- **Strategy Templates** - Win strategy and competitive positioning templates
- **Guidelines Templates** - Proposal writing guidelines and standards

### Scripts
- **Bash Scripts** (`scripts/bash/`) - Unix/Linux/macOS automation scripts
- **PowerShell Scripts** (`scripts/powershell/`) - Windows automation scripts

## Usage

These templates are automatically fetched by the RFP Kit CLI tool. You don't need to clone this repository directly.

### Install RFP Kit CLI

```bash
pip install rfpkit-cli
```

### Initialize a New RFP Project

```bash
rfpkit init my-rfp-response --ai copilot
```

The CLI will automatically fetch the latest templates from this repository.

## Available Commands

After initialization, your AI agent will have access to these slash commands:

### Core RFP Commands
- `/rfpkit.analyze` - Analyze RFP document to extract requirements
- `/rfpkit.guidelines` - Create structured guidelines document
- `/rfpkit.strategy` - Develop win strategy with competitive positioning
- `/rfpkit.section` - Draft individual proposal sections
- `/rfpkit.tasks` - Generate task breakdown
- `/rfpkit.draft` - Assemble complete proposal

### Quality & Compliance Commands
- `/rfpkit.compliance` - Verify requirement coverage
- `/rfpkit.competitive` - Analyze competitive landscape
- `/rfpkit.pricing` - Draft cost volume with pricing strategy
- `/rfpkit.checklist` - Generate quality checklist
- `/rfpkit.clarify` - Clarify ambiguous requirements

## Supported AI Agents

RFP Kit works with 17+ AI coding assistants:

- GitHub Copilot (Recommended - Tested)
- Claude Code
- Cursor
- Windsurf
- Gemini CLI
- And many more...

See the [full list of supported agents](https://github.com/pacbits/rfpkit#-supported-ai-agents).

## Template Structure

```
templates/
├── commands/          # Slash command definitions (Markdown)
├── prompts/          # GitHub Copilot prompt files
├── section-template.md
├── strategy-template.md
├── guidelines-template.md
├── tasks-template.md
├── checklist-template.md
└── vscode-settings.json

scripts/
├── bash/             # Unix/Linux/macOS scripts
│   ├── check-prerequisites.sh
│   ├── setup-plan.sh
│   ├── create-new-feature.sh
│   ├── common.sh
│   └── update-agent-context.sh
└── powershell/       # Windows scripts
    └── [.ps1 files]
```

## Versioning

This repository follows semantic versioning. The RFP Kit CLI pins to specific template versions to ensure stability.

Current version: **v0.1.0**

## Contributing

Contributions are welcome! Please see the [Contributing Guide](https://github.com/pacbits/rfpkit/blob/main/CONTRIBUTING.md).

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Links

- **RFP Kit CLI**: https://github.com/pacbits/rfpkit (Private)
- **PyPI Package**: https://pypi.org/project/rfpkit-cli/ (Coming soon)
- **Documentation**: https://github.com/pacbits/rfpkit#readme
- **Issues**: https://github.com/pacbits/rfpkit/issues

---

*Part of the RFP Kit ecosystem - Win more proposals with AI-powered response development.*
