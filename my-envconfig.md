PI Configuration models.json

```json

{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        { "id": "llama3.1:8b" },
        { "id": "qwen2.5-coder:7b" }
      ]
    },
    "lmstudio": {
      "baseUrl": "http://localhost:1234/v1",
      "api": "openai-completions",
      "apiKey": "whatever",
      "models": [
        { "id": "qwen/qwen3.5-9b",
          "contextWindow": 9888,
          "reasoning": true,
          "input": ["text", "image"] 
        },
        { "id": "qwen2.5-coder-1.5b-instruct",
          "contextWindow": 4096,
          "reasoning": true,
          "input": ["text", "image"] 
        }
      ]
    }

  }
}


```

chatLanguageModels.json for integrating with Copilot

```json

[
	{
		"name": "LM Studio - Custom Endpoint",
		"vendor": "customendpoint",
		"models": [
			{
				"id": "qwen/qwen3.5-9b",
				"name": "Qwen-3.5-9B",
				"url": "http://127.0.0.1:1234",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 9888,
				"maxOutputTokens": 16000
			}
		]
	}
]


``` 


config.yaml for Continue

```yaml
name: Main Config
version: 1.0.0
schema: v1
models:
  # - name: Qwen 2.5 Coder 7b
  #   provider: lmstudio
  #   model: qwen/qwen3.5-9b #qwen-coder2.5-7b
  #   apiBase: http://localhost:1234/v1/
  - name: Qwen-Autocomplete
    provider: lmstudio
    roles:
      - autocomplete
    model: qwen2.5-coder-1.5b-instruct
    apiBase: http://localhost:1234/v1/
  - name: Qwen3.5-9b
    provider: lmstudio
    model: qwen/qwen3.5-9b #qwen-coder2.5-7b
    apiBase: http://localhost:1234/v1/
    capabilities:
      - tool_use
      - image_input


```