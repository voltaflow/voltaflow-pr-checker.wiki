# Voltaflow Log Interpreter: API Integration

This document provides detailed information about the integration between the Voltaflow Log Interpreter GitHub Action and the Deepseek AI API.

## Overview

The Voltaflow Log Interpreter uses the Deepseek AI API to analyze and interpret log content. Deepseek is an advanced AI platform that provides powerful natural language processing capabilities through an API that follows the OpenAI API format.

## API Access

### Deepseek API vs OpenAI API

While this action uses the Deepseek API, it leverages the OpenAI library for making the API calls because Deepseek provides an OpenAI-compatible endpoint. This approach offers several benefits:

1. Consistent and familiar implementation pattern
2. Well-documented client library
3. Easy switching between providers if needed in the future

### Authentication

The action authenticates with the Deepseek API using an API key that you provide as a GitHub secret. The API key is passed to the action via the `deepseek_api_key` input parameter.

The API key is kept secure by:
- Never being logged or displayed in the GitHub Actions logs
- Being stored as a GitHub secret
- Only being used at runtime within the action's execution context

## API Requests

### Endpoint

The action connects to the Deepseek API endpoint:

```
https://api.deepseek.com
```

### Request Format

The action sends requests to the `/chat/completions` endpoint with the following payload structure:

```json
{
  "messages": [
    {
      "role": "system",
      "content": "You are an expert in interpreting computer system logs. Your task is to:..."
    },
    {
      "role": "user",
      "content": "The log content to be analyzed"
    }
  ],
  "model": "deepseek-chat",
  "temperature": 0.5,
  "max_tokens": 1000
}
```

#### System Prompt

The system prompt instructs the model on how to interpret the logs. It includes directions to:

1. Analyze the provided log content
2. Identify patterns, errors, warnings, and important events
3. Explain in clear language what is happening
4. Suggest possible solutions if problems are detected
5. Organize the response with markdown formatting

#### User Content

The user content contains the actual log data to be analyzed. This is provided through the `log_content` parameter of the action.

### Response Handling

The action processes the API response, which follows this structure:

```json
{
  "choices": [
    {
      "message": {
        "content": "The AI-generated interpretation of the logs"
      }
    }
  ]
}
```

The action extracts the message content and uses it in two ways:
1. Adding it to a formatted comment on the PR
2. Setting it as the `interpretation` output parameter

## Error Handling

The action includes robust error handling for various API-related issues:

### Authentication Errors

If the Deepseek API key is invalid or expired, the API will return a 401 error. The action handles this by:

1. Catching the authentication error
2. Adding a clear error message to the workflow log
3. Marking the action as failed

### Rate Limiting

Deepseek, like other AI API providers, implements rate limiting. If you encounter rate limiting errors, the action will:

1. Log the specific rate limit error
2. Provide information about when the rate limit will reset
3. Mark the action as failed

### Network Errors

For network-related issues connecting to the Deepseek API, the action:

1. Logs the specific network error
2. Provides troubleshooting suggestions
3. Marks the action as failed

### Context Length Errors

If the provided logs exceed Deepseek's maximum context length, the action:

1. Logs a specific error about the context limit
2. Suggests ways to reduce the log content
3. Marks the action as failed

## Optimization

### Token Usage

To optimize token usage and costs:

1. The action uses a temperature setting of 0.5 to balance creativity and determinism
2. The `max_tokens` parameter is set to 1000 to get detailed but concise analyses
3. The system prompt is crafted to be clear but efficient

### Response Quality

To ensure high-quality log interpretations:

1. The system prompt provides specific instructions to guide the model
2. The model is directed to format the response with Markdown for readability
3. The prompt encourages providing actionable solutions, not just identifying problems

## Extending or Customizing

### Custom System Prompts

You can create a fork of this action and modify the system prompt in `index.js` to customize how the AI interprets logs:

```javascript
const systemPrompt = `
You are an expert in interpreting [SPECIFIC TYPE] logs. Your task is to:

1. Focus particularly on [SPECIFIC ASPECTS]
2. Identify [SPECIFIC PATTERNS]
...
`;
```

### Supporting Other Models

The action is built to work with Deepseek's API, but since it uses the OpenAI client library format, you could modify it to work with other compatible APIs by changing:

1. The `baseURL` in the OpenAI client initialization
2. The `model` parameter in the completion request
3. Any provider-specific parameters

## API Pricing and Usage

Deepseek's API pricing is based on the number of tokens processed. A token is approximately 4 characters of text.

To estimate usage:
1. Log content: Input tokens - approximately 0.25 tokens per character
2. Interpretation: Output tokens - varies based on the complexity of the logs

For large-scale usage, consider:
1. Filtering logs to only include relevant sections
2. Setting up budget alerts in your Deepseek account
3. Implementing scheduled rather than per-PR analysis for very active repositories

## Troubleshooting API Issues

### Common API Errors

| Error | Cause | Solution |
|-------|-------|----------|
| 401 Unauthorized | Invalid API key | Check that your API key is correct and has not expired |
| 429 Too Many Requests | Rate limit exceeded | Reduce the frequency of requests or upgrade your Deepseek plan |
| 413 Payload Too Large | Log content too large | Reduce the size of the logs or split into multiple requests |
| 500 Internal Server Error | Deepseek service issue | Wait and retry, check Deepseek status page |

### Debugging API Calls

If you need to debug API interactions, you can:

1. Set `NODE_DEBUG=http` in your environment to see detailed HTTP requests
2. Create a fork of this action and add more detailed logging for API requests/responses
3. Test the API directly using curl or Postman with your logs to verify behavior

## Security Best Practices

When working with the Deepseek API:

1. Never commit your API key to your repository
2. Rotate API keys periodically
3. Review logs before sending to ensure they don't contain sensitive information
4. Consider pre-processing logs to remove sensitive data like passwords, tokens, or personal information

## Additional Resources

- [Deepseek API Documentation](https://platform.deepseek.com/docs/api)
- [OpenAI Compatible Libraries](https://github.com/openai/openai-node)
- [GitHub Secrets Documentation](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
