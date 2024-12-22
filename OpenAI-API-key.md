
# How to Get an OpenAI API Key

Follow these steps to obtain your OpenAI API key for use in your projects:

## 1. Create an OpenAI Account
- Go to [OpenAI's website](https://platform.openai.com/docs/overview).
- Click **Sign Up** to create an account.
- Use your email or a single sign-on option (e.g., Google or Microsoft).
- If you already have an account, click **Log in**.

## 2. Log In to the API Platform
- After logging in, visit the [OpenAI API Platform](https://platform.openai.com/).

## 3. Navigate to the API Keys Section
- Go to [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)

## 4. Generate an API Key
- Click the **Create new secret key** button.
- Your new API key will be displayed. **Make sure to copy it immediately**, as it will only be shown once.

## 5. Save the API Key
- Store the API key securely, for example:
  - In a password manager.
  - In an environment variable or configuration file in your project.

## 6. Test Your API Key
- Use tools like `curl` or your programming environment to verify the key:
```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "store": true,
    "messages": [
      {"role": "user", "content": "write a haiku about ai"}
    ]
  }'
```

## 7. Secure Your API Key
- **Never share your API key publicly**, such as in GitHub repositories.
- Use environment variables or secrets management to keep it safe.

## 8. Start Using the API
- Use your API key to interact with OpenAI's API in your applications.
- Check the [OpenAI Documentation](https://platform.openai.com/docs/) for detailed guides and examples.

## 9. Funding
- You have a $5 free trial.
- You can add credits at [https://platform.openai.com/usage](https://platform.openai.com/usage).
---

### Additional Resources
- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [OpenAI Support](https://help.openai.com/)
