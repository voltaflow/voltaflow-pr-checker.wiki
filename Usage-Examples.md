# Voltaflow Log Interpreter: Usage Examples

This document provides practical examples of how to use the Voltaflow Log Interpreter in different scenarios.

## Basic Usage

### For Regular Test Logs

The most common use case is to interpret test logs:

```yaml
name: Run and Analyze Tests

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  test-and-analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Run tests
      - name: Run tests
        run: npm test > test_logs.txt 2>&1
        continue-on-error: true
      
      # Read logs into a variable
      - name: Read logs
        id: read_logs
        run: |
          LOG_CONTENT=$(cat test_logs.txt)
          echo "logs<<EOF" >> $GITHUB_OUTPUT
          echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      # Interpret logs
      - name: Interpret test logs
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.read_logs.outputs.logs }}
```

## Advanced Examples

### Interpreting Build Logs

Analyze build failures to understand compilation issues:

```yaml
name: Build and Analyze

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  build-and-analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Attempt to build the project
      - name: Build
        run: |
          npm ci
          npm run build > build_logs.txt 2>&1
        continue-on-error: true
      
      # Check if build failed
      - name: Check build status
        id: check_build
        run: |
          if [ ! -f "dist/main.js" ]; then
            echo "build_failed=true" >> $GITHUB_OUTPUT
            LOG_CONTENT=$(cat build_logs.txt)
            echo "logs<<EOF" >> $GITHUB_OUTPUT
            echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
            echo "EOF" >> $GITHUB_OUTPUT
          else
            echo "build_failed=false" >> $GITHUB_OUTPUT
          fi
      
      # Only interpret logs if the build failed
      - name: Interpret build logs
        if: steps.check_build.outputs.build_failed == 'true'
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.check_build.outputs.logs }}
```

### Analyzing Deployment Logs

Interpret errors during deployment processes:

```yaml
name: Deploy and Analyze

on:
  push:
    branches: [main]

jobs:
  deploy-and-analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Attempt deployment
      - name: Deploy to staging
        id: deploy
        run: |
          ./deploy.sh > deploy_logs.txt 2>&1
          echo "exit_code=$?" >> $GITHUB_OUTPUT
        continue-on-error: true
      
      # Read deployment logs
      - name: Read logs
        id: read_logs
        run: |
          LOG_CONTENT=$(cat deploy_logs.txt)
          echo "logs<<EOF" >> $GITHUB_OUTPUT
          echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      # Interpret logs if deployment failed
      - name: Interpret deployment logs
        if: steps.deploy.outputs.exit_code != '0'
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.read_logs.outputs.logs }}
```

### Analyzing Security Scan Results

Interpret the output of security scanning tools:

```yaml
name: Security Scan

on:
  schedule:
    - cron: '0 0 * * *'  # Run daily at midnight

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Run security scan
      - name: Run OWASP ZAP scan
        run: |
          docker run --rm -v $(pwd):/zap/wrk owasp/zap2docker-stable zap-baseline.py \
            -t https://your-staging-app.com -g gen.conf -r scan-report.txt || true
      
      # Read scan results
      - name: Read scan results
        id: read_scan
        run: |
          SCAN_CONTENT=$(cat scan-report.txt)
          echo "scan_results<<EOF" >> $GITHUB_OUTPUT
          echo "$SCAN_CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      # Create an issue with interpreted results
      - name: Interpret scan results
        id: interpret
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.read_scan.outputs.scan_results }}
      
      # Create GitHub issue with the results
      - name: Create GitHub issue
        uses: actions/github-script@v6
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: 'Security Scan Results - ${{ github.sha.substring(0, 8) }}',
              body: ${{ steps.interpret.outputs.interpretation }}
            })
```

## Special Use Cases

### Analyzing Docker Build Failures

Troubleshoot Docker build issues:

```yaml
name: Docker Build

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  docker-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Attempt to build Docker image
      - name: Build Docker image
        run: |
          docker build -t myapp . > docker_build.log 2>&1
        continue-on-error: true
      
      # Check if Docker image was created
      - name: Check Docker image
        id: check_docker
        run: |
          if ! docker image inspect myapp > /dev/null 2>&1; then
            echo "build_failed=true" >> $GITHUB_OUTPUT
            LOG_CONTENT=$(cat docker_build.log)
            echo "logs<<EOF" >> $GITHUB_OUTPUT
            echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
            echo "EOF" >> $GITHUB_OUTPUT
          else
            echo "build_failed=false" >> $GITHUB_OUTPUT
          fi
      
      # Interpret Docker build logs if build failed
      - name: Interpret Docker build logs
        if: steps.check_docker.outputs.build_failed == 'true'
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.check_docker.outputs.logs }}
```

### Interpreting Database Migration Logs

Analyze database migration issues:

```yaml
name: Database Migration

on:
  workflow_dispatch:
  pull_request:
    paths:
      - 'db/migrations/**'

jobs:
  run-migrations:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Set up database
      - name: Set up test database
        run: docker-compose up -d db
      
      # Run migrations
      - name: Run migrations
        id: migrate
        run: |
          npm run migrate > migration.log 2>&1
          echo "exit_code=$?" >> $GITHUB_OUTPUT
        continue-on-error: true
      
      # Read migration logs
      - name: Read migration logs
        id: read_logs
        run: |
          LOG_CONTENT=$(cat migration.log)
          echo "logs<<EOF" >> $GITHUB_OUTPUT
          echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      # Interpret migration logs if failed
      - name: Interpret migration logs
        if: steps.migrate.outputs.exit_code != '0'
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.read_logs.outputs.logs }}
```

## Tips for Effective Usage

### Reducing Log Noise

To get better interpretations, consider filtering logs to the essential information:

```yaml
- name: Filter logs
  run: |
    grep -E 'ERROR|WARN|FAIL|exception|traceback' test_logs.txt > filtered_logs.txt || true
```

### Combining Multiple Log Sources

Sometimes you need to analyze related logs together:

```yaml
- name: Combine logs
  run: |
    echo "=== APPLICATION LOGS ===" > combined_logs.txt
    cat app.log >> combined_logs.txt
    echo -e "\n\n=== DATABASE LOGS ===" >> combined_logs.txt
    cat db.log >> combined_logs.txt
```

### Using Conditional Logic for Different Environments

Customize the interpretation based on the environment:

```yaml
- name: Interpret logs
  uses: your-username/voltaflow-pr-check@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
    log_content: |
      Environment: ${{ env.ENVIRONMENT }}
      
      ${{ steps.read_logs.outputs.logs }}
```

## Integrating with Other Developer Tools

### Slack Notifications

Send the interpretation to Slack:

```yaml
- name: Interpret logs
  id: interpret
  uses: your-username/voltaflow-pr-check@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
    log_content: ${{ steps.read_logs.outputs.logs }}

- name: Send to Slack
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": "Test failures interpreted:",
        "blocks": [
          {
            "type": "section",
            "text": {
              "type": "mrkdwn",
              "text": ${{ toJSON(steps.interpret.outputs.interpretation) }}
            }
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### JIRA Integration

Create a JIRA issue with the interpretation:

```yaml
- name: Interpret logs
  id: interpret
  uses: your-username/voltaflow-pr-check@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
    log_content: ${{ steps.read_logs.outputs.logs }}

- name: Create JIRA issue
  uses: atlassian/gajira-create@v3
  with:
    project: PROJ
    issuetype: Bug
    summary: "Build failure in PR #${{ github.event.pull_request.number }}"
    description: ${{ steps.interpret.outputs.interpretation }}
    fields: '{"customfield_10016": "high"}'
