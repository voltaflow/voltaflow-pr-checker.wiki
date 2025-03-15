# Voltaflow Log Interpreter: Setup Guide

This guide provides detailed instructions for setting up the Voltaflow Log Interpreter in your GitHub repository.

## Prerequisites

Before you begin, you'll need:

1. A GitHub repository with a CI/CD workflow that generates logs
2. A Deepseek account with API access
3. Permission to add GitHub Actions and secrets to your repository

## Step 1: Obtain a Deepseek API Key

1. Create or log in to your Deepseek account at [https://platform.deepseek.com](https://platform.deepseek.com)
2. Navigate to the API section of your account
3. Create a new API key (or use an existing one)
4. Copy the API key to a secure location

![Deepseek API Key Generation](./images/deepseek-api-key.png)

> **Security Note**: Your Deepseek API key provides access to paid services. Never commit this key directly to your repository or share it publicly.

## Step 2: Add the API Key as a Repository Secret

1. Go to your GitHub repository
2. Click on "Settings" > "Secrets and variables" > "Actions"
3. Click "New repository secret"
4. Name the secret `DEEPSEEK_API_KEY`
5. Paste your Deepseek API key as the value
6. Click "Add secret"

![GitHub Secret Configuration](./images/github-secret-config.png)

## Step 3: Configure Your Workflow

Create or modify a GitHub workflow file (`.github/workflows/your-workflow.yml`) to include the Voltaflow Log Interpreter:

```yaml
name: Run Tests and Analyze Logs

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  test-and-analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Step that generates logs
      - name: Run tests
        run: |
          # Your test command here
          npm test > test_logs.txt 2>&1
        continue-on-error: true
      
      # Prepare logs for the action
      - name: Read logs
        id: read_logs
        run: |
          LOG_CONTENT=$(cat test_logs.txt)
          echo "logs<<EOF" >> $GITHUB_OUTPUT
          echo "$LOG_CONTENT" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      # Use the Voltaflow Log Interpreter
      - name: Interpret logs
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ steps.read_logs.outputs.logs }}
```

## Step 4: Customize the Configuration (Optional)

The Voltaflow Log Interpreter can be customized to fit your specific needs:

### Capture Different Types of Logs

You can modify the workflow to capture different types of logs:

```yaml
# Capture build logs
- name: Build project
  run: |
    npm build > build_logs.txt 2>&1
  continue-on-error: true

# Analyze build logs
- name: Interpret build logs
  uses: your-username/voltaflow-pr-check@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
    log_content: ${{ cat build_logs.txt }}
```

### Handle Large Logs with Artifacts

For extensive logs, you can use GitHub artifacts:

```yaml
jobs:
  run-tests:
    # Run tests and save logs as artifact
    steps:
      - name: Run tests
        run: npm test > test_logs.txt 2>&1
        continue-on-error: true
      
      - name: Upload logs
        uses: actions/upload-artifact@v3
        with:
          name: test-logs
          path: test_logs.txt
  
  analyze-logs:
    needs: run-tests
    steps:
      - name: Download logs
        uses: actions/download-artifact@v3
        with:
          name: test-logs
      
      # Use the Voltaflow Log Interpreter
      - name: Interpret logs
        uses: your-username/voltaflow-pr-check@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ cat test_logs.txt }}
```

## Step 5: Verify the Setup

After configuring the workflow:

1. Create a new PR or push to an existing one
2. Go to the "Actions" tab in your repository
3. Monitor the workflow execution
4. Check the PR for a comment with the log interpretation

![Example PR Comment](./images/example-pr-comment.png)

## Common Configuration Issues

### Issue: API Key Invalid

**Symptom**: Workflow fails with an "Authentication failed" error.

**Solution**: 
- Verify the API key is correct
- Check that the secret is named correctly (`DEEPSEEK_API_KEY`)
- Ensure the secret is available to the workflow

### Issue: Log Format Problems

**Symptom**: AI interpretation is not helpful or seems confused.

**Solution**:
- Review the format of your logs
- Consider preprocessing logs to remove sensitive or irrelevant information
- Try reducing log verbosity if they exceed the context limit

### Issue: No Comment on PR

**Symptom**: Workflow runs but no comment appears on the PR.

**Solution**:
- Check the workflow permissions
- Verify that `github_token` is correctly passed to the action
- Confirm the workflow is triggered by a PR event

## Next Steps

Now that you've set up the Voltaflow Log Interpreter, explore these resources:

- [Usage Examples](./Usage-Examples.md) - See how to use the action in various scenarios
- [API Integration](./API-Integration.md) - Learn about the Deepseek API integration
- [Troubleshooting](./Troubleshooting.md) - Solutions to common issues
