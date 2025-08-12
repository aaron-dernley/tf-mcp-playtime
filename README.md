# tf-mcp demo

## Pre-requisites
- **Git** installed
- **Docker** running

## Instructions

### 1. Clone the repository
~~~bash
git clone git@github.com:aaron-dernley/tf-mcp-playtime.git
cd tf-mcp-playtime
~~~

### 2. Install Terraform
~~~bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform -version
~~~

### 3. Configure AWS credentials
~~~bash
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_DEFAULT_REGION=eu-west-1
~~~

### 4. Pull the Terraform MCP server Docker image
~~~bash
docker pull hashicorp/terraform-mcp-server
docker images | grep terraform-mcp-server
~~~

### 5. Install Claude Code CLI
~~~bash
npm install -g @anthropic-ai/claude-code
claude --version
~~~

### 6. Run diagnostics
~~~bash
claude doctor
~~~

### 7. Run Claude
~~~bash
claude
~~~
