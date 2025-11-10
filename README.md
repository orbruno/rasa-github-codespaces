# Rasa GitHub Codespaces Demo

A Rasa chatbot project configured to train and develop in GitHub Codespaces, bypassing Apple Silicon compatibility issues.

## 🚀 Quick Start

### Option 1: GitHub Codespaces (Recommended)

1. Fork or clone this repository to GitHub
2. Click "Code" → "Codespaces" → "Create codespace on main"
3. Wait for environment to initialize (~2-3 minutes)
4. Once ready, train the model:
   ```bash
   rasa train
   ```
5. Test interactively:
   ```bash
   rasa shell
   ```

### Option 2: Local Development (Not Recommended for Apple Silicon)

```bash
# Only if you have compatible system (Linux x86_64, Windows)
pip install rasa
rasa train
rasa shell
```

## 📂 Project Structure

- `data/` - Training data (NLU, stories, rules)
- `actions/` - Custom action code
- `models/` - Trained models
- `config.yml` - NLU pipeline and policies
- `domain.yml` - Bot domain definition
- `.devcontainer/` - Codespaces configuration

## 🧪 Testing

```bash
# Validate data
rasa data validate

# Test stories
rasa test

# Run in interactive mode
rasa shell
```

## 🌐 Running the Server

```bash
# Start Rasa server
rasa run --enable-api --cors "*"

# In another terminal, test API
curl http://localhost:5005/model/parse -d '{"text":"hello"}'
```

## 📦 Downloading Trained Models

After training in Codespaces:
1. Models are saved in `models/` folder
2. Download via Codespaces file explorer
3. Use locally for testing/deployment

## 🔧 Configuration

### Training Configuration
Edit `config.yml` to adjust:
- NLU pipeline components
- Dialogue policies
- Training epochs

### Domain
Edit `domain.yml` to add:
- New intents
- Entities
- Responses
- Custom actions

### Training Data
Edit files in `data/`:
- `nlu.yml` - Add training examples
- `stories.yml` - Define conversation flows
- `rules.yml` - Add rule-based patterns

## 🐛 Troubleshooting

**Training hangs locally on M1/M2 Mac?**
→ Use GitHub Codespaces instead

**Import errors in Codespaces?**
→ Rebuild container: Cmd/Ctrl + Shift + P → "Rebuild Container"

**Port not accessible?**
→ Check ports tab in VS Code, ensure ports 5005/5055 are forwarded

## 📚 Resources

- [Rasa Documentation](https://rasa.com/docs/rasa/)
- [GitHub Codespaces Docs](https://docs.github.com/en/codespaces)
- [Rasa Community Forum](https://forum.rasa.com)

---

**Created**: November 2025
**Environment**: GitHub Codespaces with Rasa 3.6.21