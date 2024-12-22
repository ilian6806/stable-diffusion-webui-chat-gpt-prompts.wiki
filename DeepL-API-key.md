
# How to Get a DeepL API Key

Follow these steps to obtain your DeepL API key for use in your projects:

## 1. Create a DeepL Account
- Visit the [DeepL website](https://www.deepl.com/).
- Click **Log In** -> **Sign Up** to create an account.
- Provide your email address and set a password, or use a third-party login option if available.
- If you already have an account, click **Log In**.

## 2. Get Your API Key
- Go to **Account** -> **API Keys** -> **Generate Key**.
- Copy the key.
- Done. You have a 500k characters limit per month with the free subscription.

## 2. Subscribe to a Plan
- Navigate to the [DeepL API pricing page](https://www.deepl.com/en/pro/change-plan#developer).
- Choose a plan that suits your needs (e.g., Free or Pro).
- Complete the subscription process.

## 3. Access the API Settings
- After logging in, go to your **Account Settings**:
  - Look for the API section in your account dashboard.

## 4. Retrieve Your API Key
- In the API section, you’ll find your API key.
- Copy the API key and store it in a secure location, such as:
  - A password manager.
  - An environment variable or configuration file.

## 5. Test Your API Key
- Use tools like `curl` or your programming environment to verify the key:
```bash
curl -X POST 'https://api.deepl.com/v2/translate' \
--header 'Authorization: DeepL-Auth-Key [yourAuthKey]' \
--header 'Content-Type: application/json' \
--data '{
  "text": [
    "Hello, world!"
  ],
  "target_lang": "DE"
}'
```

## 6. Secure Your API Key
- **Do not expose your API key publicly**, such as in GitHub repositories.
- Use environment variables or secrets management tools to keep it safe.

## 7. Start Using the API
- Use your API key to interact with DeepL's API in your applications.
- Check the [DeepL API Documentation](https://www.deepl.com/docs-api) for detailed guides and examples.

---

### Additional Resources
- [DeepL API Documentation](https://www.deepl.com/docs-api/)
- [DeepL Support](https://support.deepl.com/)
