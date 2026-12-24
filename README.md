# pi-small-enhance
Fix Pi Roam: it does not support the three-model configuration from the third-party API. Please extend it to handle all three models.

```json
{
  "baseUrl": "http://127.0.0.1:8317/v1",
  "api": "openai-completions",
  "models": [
    {
      "id": "deepseek-v4.1-flash-1214",
      "name": "DeepSeek V4.1 Flash 1214",
      "contextWindow": 1000000,
      "maxTokens": 16384,
      "reasoning": true
    }
  ]
}
```

<img width="2556" height="1342" alt="image" src="https://github.com/user-attachments/assets/1c8601aa-0103-4bd9-98c0-30ff29781617" />
