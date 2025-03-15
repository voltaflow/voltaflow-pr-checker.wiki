# Voltaflow Log Interpreter: Troubleshooting Guide

This document provides solutions to common issues you might encounter when using the Voltaflow Log Interpreter GitHub Action.

## API-Related Issues

### Issue: Authentication Failed

**Symptoms:**
- Workflow fails with "401 Unauthorized" or "Authentication failed" error
- Action completes with error about invalid API key

**Possible Causes:**
1. Invalid Deepseek API key
2. Expired API key
3. API key not properly configured as a secret

**Solutions:**
1. Verify your API key in the Deepseek dashboard
2. Generate a new API key if necessary
3. Check that the secret is named `DEEPSEEK_API_KEY` in your repository settings
4. Ensure the secret is properly referenced in your workflow file:
   ```yaml
   with:
     deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
   ```

### Issue: Rate Limits Exceeded

**Symptoms:**
- Workflow fails with "429 Too Many Requests" error
- Action logs mention rate limiting

**Possible Causes:**
1. Running too many workflows in a short period
2. Using a free or low-tier Deepseek account with limited requests

**Solutions:**
1. Implement a cooldown period between workflow runs
2. Only trigger the action on specific events rather than every PR update
3. Upgrade your Deepseek account to a higher tier with increased rate limits
4. Implement retries with exponential backoff:
   ```yaml
   - name: Interpret logs with retries
     uses: your-username/voltaflow-pr-check@v1
     with:
       github_token: ${{ secrets.GITHUB_TOKEN }}
       deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
       log_content: ${{ steps.read_logs.outputs.logs }}
     id: interpret_logs
     continue-on-error: true
   
   - name: Retry on failure
     if: steps.interpret_logs.outcome == 'failure'
     run: sleep 60  # Wait 1 minute before retry
   
   - name: Second attempt
     if: steps.interpret_logs.outcome == 'failure'
     uses: your-username/voltaflow-pr-check@v1
     with:
       github_token: ${{ secrets.GITHUB_TOKEN }}
       deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
       log_content: ${{ steps.read_logs.outputs.logs }}
   ```

### Issue: Context Length Exceeded

**Symptoms:**
- Workflow fails with error about "maximum context length" or "too many tokens"
- Large log files cause the action to fail

**Possible Causes:**
1. Log files are too large for the Deepseek API's context window
2. Verbose logs with redundant information

**Solutions:**
1. Filter logs to only include relevant sections:
   ```yaml
   - name: Filter logs
     run: |
       grep -E 'ERROR|WARN|FAIL|exception|traceback' full_logs.txt > filtered_logs.txt
   ```
2. Truncate logs to the most recent entries:
   ```yaml
   - name: Truncate logs
     run: |
       tail -n 1000 full_logs.txt > truncated_logs.txt
   ```
3. Split logs into sections and analyze separately:
   ```yaml
   - name: Split logs
     run: |
       csplit -f "section" -n 1 full_logs.txt "/^=== New Section ===/+1" {*}
   ```

## GitHub Action Issues

### Issue: No PR Comment Created

**Symptoms:**
- Action runs without errors but no comment appears on the PR
- Logs show successful API call but no GitHub comment

**Possible Causes:**
1. Missing or invalid GitHub token
2. Running the action outside of a PR context
3. Insufficient permissions for the GitHub token

**Solutions:**
1. Verify the GitHub token is correctly passed:
   ```yaml
   with:
     github_token: ${{ secrets.GITHUB_TOKEN }}
   ```
2. Check that the action is running in a PR context:
   ```yaml
   on:
     pull_request:
       types: [opened, synchronize]
   ```
3. Ensure the token has proper permissions:
   ```yaml
   permissions:
     pull-requests: write
   ```
4. For debugging, add a step to check the PR context:
   ```yaml
   - name: Debug PR context
     run: |
       echo "PR number: ${{ github.event.pull_request.number }}"
       echo "Has PR context: ${{ github.event.pull_request != '' }}"
   ```

### Issue: Action Fails with Node.js Errors

**Symptoms:**
- Action fails with Node.js runtime errors
- Logs show syntax errors or module not found errors

**Possible Causes:**
1. Using an outdated Node.js version
2. Missing dependencies
3. Code compatibility issues

**Solutions:**
1. Update the action.yml to specify a newer Node.js version:
   ```yaml
   runs:
     using: "node18"
     main: "index.js"
   ```
2. Rebuild the action with all dependencies included:
   ```bash
   npm ci
   npm run build  # If you're using a build process
   ```
3. Check for ES module compatibility issues:
   ```bash
   node --experimental-modules index.js
   ```

## Log Content Issues

### Issue: Poor Quality Interpretation

**Symptoms:**
- Interpretation is vague or unhelpful
- AI misses obvious errors in the logs
- Generic responses that don't address specifics

**Possible Causes:**
1. Insufficient or unclear log content
2. Logs contain mixed information
3. Logs contain non-standard formats

**Solutions:**
1. Provide more context with your logs:
   ```yaml
   - name: Interpret logs
     uses: your-username/voltaflow-pr-check@v1
     with:
       log_content: |
         Application: MyApp
         Environment: Production
         Version: 1.2.3
         
         ${{ steps.read_logs.outputs.logs }}
   ```
2. Format logs for better readability:
   ```yaml
   - name: Format logs
     run: |
       sed -E 's/^([0-9]{4}-[0-9]{2}-[0-9]{2})/\n\1/g' logs.txt > formatted_logs.txt
   ```
3. Remove ANSI color codes and control characters:
   ```yaml
   - name: Clean logs
     run: |
       sed -r "s/\x1B\[([0-9]{1,3}(;[0-9]{1,2})?)?[mGK]//g" logs.txt > clean_logs.txt
   ```

### Issue: Sensitive Information in Logs

**Symptoms:**
- PR comments contain sensitive data like tokens, passwords, or personal information
- Security alerts from GitHub about exposed secrets

**Possible Causes:**
1. Logs contain sensitive information
2. No preprocessing to remove sensitive data

**Solutions:**
1. Filter sensitive data before passing to the action:
   ```yaml
   - name: Sanitize logs
     run: |
       sed -i 's/password=\w*/password=REDACTED/g' logs.txt
       sed -i 's/token=\w*/token=REDACTED/g' logs.txt
       sed -i 's/apiKey=\w*/apiKey=REDACTED/g' logs.txt
   ```
2. Use an environment variable filter tool:
   ```yaml
   - name: Install filter tool
     run: npm install -g @microsoft/env-filter
   
   - name: Filter sensitive data
     run: env-filter logs.txt > filtered_logs.txt
   ```
3. Implement a regex-based approach:
   ```yaml
   - name: Filter with regex
     run: |
       cat logs.txt | \
       grep -v -E "(password|secret|key|token)=[^\s]+" > filtered_logs.txt
   ```

## Environment-Specific Issues

### Issue: Action Works in One Environment but Fails in Another

**Symptoms:**
- Action works in your test repository but fails in production
- Different behavior on different operating systems

**Possible Causes:**
1. Environment-specific paths or configurations
2. Different Node.js versions
3. Different log formats

**Solutions:**
1. Specify the runner environment explicitly:
   ```yaml
   runs-on: ubuntu-latest  # Or windows-latest, macos-latest
   ```
2. Set up identical testing environments:
   ```yaml
   - name: Set up Node.js
     uses: actions/setup-node@v3
     with:
       node-version: '18'
   ```
3. Normalize paths across environments:
   ```yaml
   - name: Normalize paths
     run: |
       # Convert Windows paths to UNIX style if needed
       if [[ "$OSTYPE" == "msys" || "$OSTYPE" == "win32" ]]; then
         sed -i 's/\\/\//g' logs.txt  # Replace backslashes with forward slashes
       fi
   ```

## Testing and Debugging

### Issue: Difficult to Debug Integration

**Symptoms:**
- Unclear why the action is failing
- Limited information in GitHub Actions logs

**Solutions:**
1. Enable debug logging:
   ```yaml
   - name: Enable debug
     run: echo "::debug::Debugging enabled"
   ```
2. Test components individually:
   ```yaml
   - name: Test log reading
     run: |
       echo "Testing log file contents:"
       cat test_logs.txt
   
   - name: Test Deepseek API directly
     run: |
       curl -s -X POST https://api.deepseek.com/v1/chat/completions \
         -H "Content-Type: application/json" \
         -H "Authorization: Bearer ${{ secrets.DEEPSEEK_API_KEY }}" \
         -d '{
           "model": "deepseek-chat",
           "messages": [{"role": "user", "content": "Hello"}]
         }'
   ```
3. Add intermediary output checks:
   ```yaml
   - name: Check variable content
     run: |
       echo "LOG_CONTENT length: $(wc -c < logs.txt)"
       echo "First 100 characters: $(head -c 100 logs.txt)"
       echo "Last 100 characters: $(tail -c 100 logs.txt)"
   ```

## Advanced Troubleshooting

If you're still encountering issues after trying the solutions above, consider these advanced troubleshooting steps:

1. **Enable more verbose logging** in your action by modifying the code:
   ```javascript
   console.log('Debug info:', { apiResponse, logContent });
   ```

2. **Create a minimal reproduction** of the issue using a simplified workflow and log file

3. **Check GitHub status** for any ongoing service disruptions: [GitHub Status](https://www.githubstatus.com/)

4. **Examine Action runs history** for patterns or timing-related issues

5. **Review GitHub's rate limits** which might affect API calls or commenting frequency

6. **Set up local testing** with Docker to simulate the GitHub Actions environment more closely

## Getting Help

If you continue to experience issues:

1. **Open an issue** in the action's GitHub repository with:
   - A clear description of the problem
   - Steps to reproduce
   - Relevant logs (sanitized of sensitive information)
   - Environment details

2. **Check existing issues** for similar problems and solutions

3. **Consider contributing** a fix if you identify the problem
