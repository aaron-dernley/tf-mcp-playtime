# tf-mcp demo

## Pre-requisites
- Git installed
- Docker running

## Instructions
- git clone git@github.com:aaron-dernley/tf-mcp-playtime.git

- brew tap hashicorp/tap
- brew install hashicorp/tap/terraform
- to confirm installation - terraform -version

- configure AWS credentials

- docker pull hashicorp/terraform-mcp-server
- to confirm pull - docker images | grep terraform-mcp-server

- npm install -g @anthropic-ai/claude-code
- to confirm installation - claude --version
- claude doctor
