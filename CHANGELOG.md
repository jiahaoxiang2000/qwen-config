# Changelog

## 2025-11-21 - Transform Claude Conf to Qwen Code Configuration

- Converted claude-conf project to work with Qwen Code using .qwen/ directory structure
- Migrated specialized academic agents from .claude/agents/ to .qwen/agents/
- Migrated research commands from .claude/commands/ to .qwen/commands/
- Integrated Qwen-specific authentication and model settings
- Updated documentation to reflect Qwen Code instead of Claude Code
- Transform all command files from legacy markdown to new TOML format
- Update all agent files to include proper YAML frontmatter with name, description, and color
- Reconfigure settings.json to exclude Task tool and disable subagent functionality
- Convert all agents to new format with required metadata

## 2025-09-08 - Add Specialized Academic Agents and Remove Deprecated Commands

- Added academic-search.md agent for comprehensive multi-platform paper discovery across IACR, Google Scholar, Crossref, and CryptoBib
- Added academic-writing.md agent for transforming content to meet rigorous academic publication standards
- Added paper-research.md agent for systematic literature review with quality verification
- Added weekly-report-writing.md agent for professional progress documentation with academic language
- Removed deprecated crypto-research.md command from commands/ directory
- Restructured agents/ directory to focus on specialized academic and writing tasks

## 2025-08-13 - Add Specialized Agent Documentation

- Added blog-writing.md agent for enhancing and completing blog content with improved readability and formatting
- Added commit-push.md agent for standardized git commit message generation and changelog management
- Both agents include comprehensive descriptions, tool configurations, and usage guidelines

## 2025-08-13 - MCP Server Configuration and Command Documentation

- Added MCP server configuration for enhanced Qwen Code functionality
- Added commit and push command documentation
- Improved permissions structure and configuration formatting
- Added weekly report writing assistant and academic paper research assistant documentation
