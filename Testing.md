# Voltaflow Log Interpreter: Testing Guide

This document provides comprehensive guidance on testing the Voltaflow Log Interpreter GitHub Action, both locally and in your CI/CD environment.

## Testing Locally

Testing a GitHub Action locally can be challenging, but these approaches will help you verify functionality before pushing to GitHub.

### Prerequisites for Local Testing

1. Node.js installed (version 16 or later)
2. Git repository with the action code
3. Deepseek API key
4. GitHub personal access token (for PR comment testing)

### Method 1: Direct Script Execution

The simplest way to test the core functionality is by running the action's script directly:

```bash
# Clone the repository
git clone https://github.com/your-username/voltaflow-pr-check.git
cd voltaflow-pr-check

# Install dependencies
npm install

# Set environment variables
export DEEPSEEK_API_KEY=your_api_key_here
export GITHUB_TOKEN=your_token_here

# Create a test log file
echo "Example log with ERROR: Failed to connect to database" > test_log.txt

# Run the script with input
node index.js < test_log.txt
```

This approach tests the core log interpretation functionality but doesn't test the GitHub PR integration.

### Method 2: Using act

[Act](https://github.com/nektos/act) is a tool that allows you to run GitHub Actions locally. It's helpful for testing the entire action workflow:

```bash
# Install act
brew install act  # macOS with Homebrew
# or
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash  # Linux

# Run the action with act
cd your_repository
act pull_request \
  -s DEEPSEEK_API_KEY=your_api_key_here \
  -s GITHUB_TOKEN=your_token_here \
  --job test-job-id
```

Note: Act has some limitations and may not perfectly replicate GitHub's environment.

### Method 3: Manual Integration Testing

For a more thorough test, you can set up a test repository that uses your action:

1. Create a test repository on GitHub
2. Set up a workflow that uses your action (from your local branch or fork)
3. Configure the necessary secrets
4. Create a PR to trigger the workflow
5. Verify the action's behavior

## Unit Testing

The action includes Jest tests to verify individual components and logic.

### Running Unit Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm test -- --coverage

# Run a specific test file
npm test -- tests/index.test.js
```

### Test Suite Structure

The test suite is organized as follows:

1. **Mocked tests**: Using Jest mocks to verify behavior without making actual API calls
2. **Integration tests**: Testing component interactions
3. **Real API tests**: Optional tests that call the Deepseek API (when an API key is provided)

### Test Fixtures

The `tests/fixtures` directory contains sample log files used in testing:

- `clean_log.txt` - Logs without errors
- `warning_log.txt` - Logs with warnings
- `error_log.txt` - Logs with errors

You can use these fixtures for your own testing or add new fixtures as needed.

## Testing in CI/CD

To ensure reliable operation of your action, it's important to test it in a CI/CD environment.

### Setting Up CI/CD Testing

Create a `.github/workflows/test.yml` file in your action repository:

```yaml
name: Test Action

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      - run: npm ci
      - run: npm test

  integration-test:
    runs-on: ubuntu-latest
    needs: unit-tests
    # Only run integration test on main branch or PRs from repo (not forks)
    if: github.event_name == 'push' || github.event.pull_request.head.repo.full_name == github.repository
    steps:
      - uses: actions/checkout@v4
      
      # Create a test log file
      - name: Create test log
        run: |
          echo "Starting application..." > test_log.txt
          echo "ERROR: Failed to connect to database at 127.0.0.1:5432" >> test_log.txt
          echo "Error details: Connection refused" >> test_log.txt
      
      # Use the action (this is the action testing itself)
      - name: Test the action
        uses: ./  # Uses the action in the root directory
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          deepseek_api_key: ${{ secrets.DEEPSEEK_API_KEY }}
          log_content: ${{ cat test_log.txt }}
```

This workflow runs unit tests for all PRs and pushes to main, but only runs the integration test with the Deepseek API when it's safe to do so (to protect your API key).

### Versioning and Releases

When testing is successful, you can publish a new version of your action:

1. Update the version in your action metadata and package.json
2. Create a new GitHub release with semantic versioning
3. Tag the release with both a semantic version tag (e.g., `v1.2.3`) and a major version tag (e.g., `v1`)

## Additional Testing Considerations

### Rate Limiting

When running tests that call the Deepseek API, be aware of rate limiting. To avoid issues:

- Use mocked tests for most development
- Only run real API tests when necessary
- Consider using a dedicated API key for testing with lower usage limits

### Security Testing

Since this action handles potentially sensitive log data and uses API keys:

1. Verify that API keys are never logged
2. Ensure GitHub tokens have appropriate permissions
3. Check for any accidental exposure of sensitive data in PR comments

### Performance Testing

For repositories with extensive logs, consider testing performance:

1. Test with large log files (>100KB)
2. Measure execution time for different log sizes
3. Verify behavior when logs exceed the API's context limits

## Debugging Test Failures

If you encounter test failures, these tips may help:

1. **Set DEBUG environment variable**:
   ```bash
   DEBUG=voltaflow:* npm test
   ```

2. **Examine Jest snapshots** for changes in expected output

3. **Mock API responses** for consistent testing:
   ```javascript
   jest.mock('openai', () => ({
     default: jest.fn().mockImplementation(() => ({
       chat: {
         completions: {
           create: jest.fn().mockResolvedValue({
             choices: [{ message: { content: 'Test response' } }]
           })
         }
       }
     }))
   }));
   ```

4. **Check GitHub environment variables** if testing GitHub-specific functionality
