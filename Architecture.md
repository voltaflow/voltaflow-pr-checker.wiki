# Voltaflow Log Interpreter: Architecture

This document provides a detailed explanation of the internal architecture of the Voltaflow Log Interpreter GitHub Action.

## System Architecture

![Component Architecture](./images/component-architecture.png)

The Voltaflow Log Interpreter consists of several components that work together:

1. **GitHub Action Runner** - The environment where the action executes
2. **Input Processor** - Handles and validates the input parameters
3. **Deepseek API Client** - Communicates with the Deepseek AI service
4. **Response Formatter** - Formats the AI response into markdown
5. **GitHub API Client** - Posts comments to PRs and issues

## Component Details

### Input Processor

The input processor performs the following tasks:
- Validates the required input parameters (GitHub token, Deepseek API key)
- Handles the optional log content input
- Performs necessary preprocessing of logs (e.g., truncating if they exceed Deepseek's context limits)

### Deepseek API Client

The Deepseek API client:
- Establishes a secure connection to the Deepseek API using the OpenAI library
- Formulates the prompt for the AI, including system instructions and log content
- Handles API errors and retries if necessary
- Processes the AI response

### Response Formatter

The response formatter:
- Takes the raw AI interpretation
- Structures it into a well-formatted Markdown document
- Adds consistent branding and formatting 
- Ensures the response is within GitHub comment size limits

### GitHub API Client

The GitHub API client:
- Uses the GitHub token to authenticate with the GitHub API
- Determines the correct PR/issue to comment on based on the workflow context
- Posts the formatted interpretation as a comment
- Handles API errors (rate limits, permissions issues, etc.)

## Processing Flow

![Sequence Diagram](./images/sequence-diagram.png)

The action follows this sequence when processing logs:

1. Action is triggered by a GitHub workflow
2. Input parameters are validated
3. If log content is provided, it's preprocessed
4. A system prompt is constructed with instructions for the AI
5. The logs and prompt are sent to the Deepseek API via the OpenAI library
6. The API returns an interpretation
7. The interpretation is formatted into a Markdown document
8. The formatted interpretation is posted as a comment on the PR
9. The interpretation is also returned as an output parameter

## Decision Logic

![Decision Flow](./images/decision-flow.png)

The action includes several decision points:

1. **Parameter Validation**
   - Are required parameters present?
   - Is the GitHub token valid?
   - Is the Deepseek API key valid?

2. **Log Content Handling**
   - Is log content provided?
   - If not, generate a default message
   - If yes, check for size limits

3. **API Response Handling**
   - Was the API call successful?
   - If not, handle the error appropriately
   - If yes, process the response

4. **GitHub Comment Posting**
   - Is there a valid PR context?
   - If not, output the interpretation to the console
   - If yes, post as a comment

## Code Structure

The action code is organized as follows:

- `index.js` - Main entry point and orchestration
- Core modules:
  - Input validation and processing
  - Deepseek API integration
  - Response formatting
  - GitHub API integration
- Utility functions:
  - Error handling and reporting
  - Log preprocessing
  - Text formatting

## Technology Stack

- **Node.js** - Runtime environment
- **@actions/core** - Core GitHub Actions library
- **@actions/github** - GitHub API integration
- **openai** - Deepseek API client (Deepseek uses OpenAI-compatible endpoints)

## Security Considerations

- **API Keys**: Deepseek API key is stored as a GitHub secret
- **GitHub Token**: Uses the repository token with minimal permissions
- **Log Content**: May contain sensitive information, handled securely
- **Network Requests**: Encrypted communication with Deepseek API

## Testing Strategy

The action includes a comprehensive testing strategy:

- **Unit Tests**: Individual components are tested in isolation
- **Integration Tests**: Components are tested together
- **Mocked Tests**: API calls are mocked to test error handling
- **Live Tests**: Optional tests against the real Deepseek API (when API key is provided)

## Extensibility

The architecture is designed to be extensible:

- Support for additional AI providers could be added
- The formatting system can be enhanced for different types of logs
- Additional input parameters could be added for more specific analysis

## Limitations

Current architectural limitations include:

- Maximum log size limited by Deepseek's context window
- Interpretation quality depends on log clarity and AI capabilities
- Rate limiting by both GitHub and Deepseek APIs
