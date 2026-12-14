# 🚀 SupraCommit

Hard to find a commit name? I'm here to help you!

**SupraCommit** is a powerful AI CLI tool designed to analyze your `git` staged changes and generate meaningful, structured, and professional commit messages.

![SupraCommit in Action](./gitlab/supracommit.gif)

---

## ✨ Features

* **Smart Context Analysis**: Automatically parses your staged changes to understand your code.
* **Format Flexibility**: Supports multiple commit standards (Conventional, Gitmoji, etc.).
* **Custom Instructions**: Direct the AI by providing specific hints using the `--` flag.
* **Highly Configurable**: Easily switch between providers and models.

---

## 🚀 Usage

### Standard Generation
```bash
git add .
supracommit
```

### Using specific instructions
```bash
supracommit -- "i have add a new feature for print hello world with --hello"
```
## 🤖 Supported Models & Providers

SupraCommit is compatible with the leading AI providers:

| Supported Models | Provider |
| ----------------- | ----------- |
| Gemini            | Google      |
| OpenAI            | OpenAI      |
| Mistral           | Mistral     |
| Claude            | Anthropic   |
| AIGlm             | Zhipu-AI    |
| Local             | Local       |
| Copilot           | Github      |

- note for local model add the prefix `local-` to the model name in the config file, for example:

example: `local-qwen3-8b`

for copilot use `copilot-`
for mistal use `mistral-`

---

## ⚙️ Configuration

You can customize your experience in the config file. Run `supracommit --config` to edit your settings:

```yaml
# Example Configuration
api_key: YOUR_API_KEY
model: gemini-3.1-flash-lite-preview
format: conventional_commits
```

### Supported Commit Formats

| Format | Structure | Example |
| :--- | :--- | :--- |
| **Conventional** | `<type>(<scope>): <desc>` | `fix(api): fix bug` |
| **Gitmoji** | `<emoji> <desc>` | `🐛 fix api bug` |
| **Atom** | `[<type>] <desc>` | `[fix] fix api bug` |
| **Karma** | `<type>(<scope>): <subj>` | `fix(api): fix bug` |
| **50/72** | `Capitalized (50 char max)` | `Fix bug in API` |




![SupraCommit in Action](./gitlab/readme_head.png)







