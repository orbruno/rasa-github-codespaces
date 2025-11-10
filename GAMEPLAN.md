# Rasa GitHub Codespaces Setup - Agent Gameplan

## 🎯 Mission Objective

Set up a fully functional Rasa chatbot development environment using GitHub Codespaces to bypass Apple Silicon compatibility issues. This environment will enable training, testing, and development in a native x86_64 Linux environment.

## 📋 Prerequisites

Before starting, ensure:
- [ ] GitHub account with Codespaces access (free tier available)
- [ ] Git installed locally
- [ ] Basic understanding of Rasa project structure

## 🗺️ Gameplan Overview

1. Create Rasa project structure
2. Configure GitHub Codespaces devcontainer
3. Set up Rasa configuration files
4. Create training data
5. Initialize Git repository
6. Push to GitHub
7. Launch Codespace
8. Train model in Codespace
9. Download trained model
10. Verify and test

## 📂 Target Project Structure

```
rasa-github-codespaces/
├── .devcontainer/
│   └── devcontainer.json          # Codespaces configuration
├── .github/
│   └── workflows/
│       └── train-model.yml        # Optional: Auto-train on push
├── data/
│   ├── nlu.yml                    # NLU training data
│   ├── stories.yml                # Conversation flows
│   └── rules.yml                  # Rule-based responses
├── actions/
│   ├── __init__.py
│   └── actions.py                 # Custom actions
├── models/                        # Trained models (gitignored)
├── tests/
│   └── test_stories.yml           # Test conversations
├── config.yml                     # Rasa NLU/Core configuration
├── domain.yml                     # Domain definition
├── credentials.yml                # Channel credentials
├── endpoints.yml                  # External endpoints
├── .gitignore                     # Git ignore rules
├── README.md                      # Project documentation
└── GAMEPLAN.md                    # This file
```

---

## 🚀 Step-by-Step Execution Plan

### STEP 1: Create .devcontainer Configuration

**Objective**: Configure GitHub Codespaces to use Rasa Docker image

**Action**: Create `.devcontainer/devcontainer.json`

**File Content**:
```json
{
  "name": "Rasa Development Environment",
  "image": "rasa/rasa:3.6.21-full",

  "postCreateCommand": "rasa --version && echo '✅ Rasa environment ready!'",

  "forwardPorts": [5005, 5055],

  "portsAttributes": {
    "5005": {
      "label": "Rasa Server",
      "onAutoForward": "notify"
    },
    "5055": {
      "label": "Rasa Actions Server",
      "onAutoForward": "notify"
    }
  },

  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-toolsai.jupyter"
      ],
      "settings": {
        "python.defaultInterpreterPath": "/opt/venv/bin/python",
        "python.linting.enabled": true,
        "python.linting.pylintEnabled": true,
        "editor.formatOnSave": true
      }
    }
  },

  "remoteUser": "root",

  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  }
}
```

**Verification**: File created at `.devcontainer/devcontainer.json`

---

### STEP 2: Create Rasa Configuration File

**Objective**: Define NLU pipeline and dialogue policies

**Action**: Create `config.yml`

**File Content**:
```yaml
recipe: default.v1
assistant_id: github-codespaces-rasa-bot

language: en

pipeline:
  - name: WhitespaceTokenizer
  - name: RegexFeaturizer
  - name: LexicalSyntacticFeaturizer
  - name: CountVectorsFeaturizer
  - name: CountVectorsFeaturizer
    analyzer: char_wb
    min_ngram: 1
    max_ngram: 4
  - name: DIETClassifier
    epochs: 100
    entity_recognition: True
  - name: EntitySynonymMapper
  - name: ResponseSelector
    epochs: 100

policies:
  - name: MemoizationPolicy
  - name: TEDPolicy
    max_history: 5
    epochs: 100
  - name: RulePolicy
    core_fallback_threshold: 0.4
    core_fallback_action_name: "action_default_fallback"
```

**Verification**: File created at `config.yml`

---

### STEP 3: Create Domain Definition

**Objective**: Define intents, entities, responses, and actions

**Action**: Create `domain.yml`

**File Content**:
```yaml
version: "3.1"

intents:
  - greet
  - goodbye
  - affirm
  - deny
  - mood_great
  - mood_unhappy
  - bot_challenge
  - ask_weather
  - ask_time

entities:
  - name
  - location
  - time

slots:
  name:
    type: text
    mappings:
      - type: from_entity
        entity: name

  location:
    type: text
    mappings:
      - type: from_entity
        entity: location

responses:
  utter_greet:
    - text: "Hey! How are you?"
    - text: "Hello! How can I help you today?"

  utter_cheer_up:
    - text: "Here is something to cheer you up:"
      image: "https://i.imgur.com/nGF1K8f.jpg"

  utter_did_that_help:
    - text: "Did that help you?"

  utter_happy:
    - text: "Great, carry on!"

  utter_goodbye:
    - text: "Bye! Have a great day!"
    - text: "See you later!"

  utter_iamabot:
    - text: "I am a bot, powered by Rasa and trained in GitHub Codespaces!"

  utter_ask_name:
    - text: "What's your name?"

actions:
  - utter_greet
  - utter_cheer_up
  - utter_did_that_help
  - utter_happy
  - utter_goodbye
  - utter_iamabot
  - utter_ask_name

session_config:
  session_expiration_time: 60
  carry_over_slots_to_new_session: true
```

**Verification**: File created at `domain.yml`

---

### STEP 4: Create NLU Training Data

**Objective**: Provide training examples for intent classification

**Action**: Create `data/nlu.yml`

**File Content**:
```yaml
version: "3.1"

nlu:
- intent: greet
  examples: |
    - hey
    - hello
    - hi
    - hello there
    - good morning
    - good evening
    - moin
    - hey there
    - let's go
    - hey dude
    - goodmorning
    - goodevening
    - good afternoon

- intent: goodbye
  examples: |
    - cu
    - good by
    - cee you later
    - good night
    - bye
    - goodbye
    - have a nice day
    - see you around
    - bye bye
    - see you later
    - catch you later

- intent: affirm
  examples: |
    - yes
    - y
    - indeed
    - of course
    - that sounds good
    - correct
    - yep
    - yeah
    - sure
    - absolutely

- intent: deny
  examples: |
    - no
    - n
    - never
    - I don't think so
    - don't like that
    - no way
    - not really
    - nope
    - nah

- intent: mood_great
  examples: |
    - perfect
    - great
    - amazing
    - feeling like a king
    - wonderful
    - I am feeling very good
    - I am great
    - I am amazing
    - I am going to save the world
    - super stoked
    - extremely good
    - so so perfect
    - so good
    - so perfect

- intent: mood_unhappy
  examples: |
    - my day was horrible
    - I am sad
    - I don't feel very well
    - I am disappointed
    - super sad
    - I'm so sad
    - sad
    - very sad
    - unhappy
    - not good
    - not very good
    - extremely sad
    - so sad

- intent: bot_challenge
  examples: |
    - are you a bot?
    - are you a human?
    - am I talking to a bot?
    - am I talking to a human?
    - are you real?
    - is this a bot?
    - who are you?
    - what are you?
```

**Verification**: File created at `data/nlu.yml`

---

### STEP 5: Create Stories (Conversation Flows)

**Objective**: Define conversation patterns for dialogue management

**Action**: Create `data/stories.yml`

**File Content**:
```yaml
version: "3.1"

stories:
- story: happy path
  steps:
  - intent: greet
  - action: utter_greet
  - intent: mood_great
  - action: utter_happy

- story: sad path 1
  steps:
  - intent: greet
  - action: utter_greet
  - intent: mood_unhappy
  - action: utter_cheer_up
  - action: utter_did_that_help
  - intent: affirm
  - action: utter_happy

- story: sad path 2
  steps:
  - intent: greet
  - action: utter_greet
  - intent: mood_unhappy
  - action: utter_cheer_up
  - action: utter_did_that_help
  - intent: deny
  - action: utter_goodbye

- story: interactive conversation
  steps:
  - intent: greet
  - action: utter_greet
  - intent: mood_great
  - action: utter_happy
  - intent: goodbye
  - action: utter_goodbye

- story: bot challenge
  steps:
  - intent: bot_challenge
  - action: utter_iamabot
```

**Verification**: File created at `data/stories.yml`

---

### STEP 6: Create Rules

**Objective**: Define rule-based conversation patterns

**Action**: Create `data/rules.yml`

**File Content**:
```yaml
version: "3.1"

rules:
- rule: Say goodbye anytime the user says goodbye
  steps:
  - intent: goodbye
  - action: utter_goodbye

- rule: Say 'I am a bot' anytime the user challenges
  steps:
  - intent: bot_challenge
  - action: utter_iamabot

- rule: Greet user
  steps:
  - intent: greet
  - action: utter_greet
```

**Verification**: File created at `data/rules.yml`

---

### STEP 7: Create Credentials File

**Objective**: Configure channel credentials

**Action**: Create `credentials.yml`

**File Content**:
```yaml
# This file contains the credentials for the voice & chat platforms
# which your bot is using.

# Rest connector (for custom integrations)
rest:

# Socket.io (for web chat widget)
socketio:
  user_message_evt: user_uttered
  bot_message_evt: bot_uttered
  session_persistence: true
```

**Verification**: File created at `credentials.yml`

---

### STEP 8: Create Endpoints Configuration

**Objective**: Configure external endpoints (action server, tracker store, etc.)

**Action**: Create `endpoints.yml`

**File Content**:
```yaml
# This file contains the different endpoints your bot can use.

# Action server endpoint
# Uncomment when using custom actions
# action_endpoint:
#   url: "http://localhost:5055/webhook"

# Tracker store (for conversation history)
# tracker_store:
#   type: sql
#   dialect: "sqlite"
#   db: "rasa.db"
```

**Verification**: File created at `endpoints.yml`

---

### STEP 9: Create Custom Actions Scaffold

**Objective**: Set up custom actions structure

**Action**: Create `actions/__init__.py` and `actions/actions.py`

**File: `actions/__init__.py`**:
```python
# Custom actions module
```

**File: `actions/actions.py`**:
```python
from typing import Any, Text, Dict, List
from rasa_sdk import Action, Tracker
from rasa_sdk.executor import CollectingDispatcher

class ActionHelloWorld(Action):
    """Example custom action"""

    def name(self) -> Text:
        return "action_hello_world"

    def run(self, dispatcher: CollectingDispatcher,
            tracker: Tracker,
            domain: Dict[Text, Any]) -> List[Dict[Text, Any]]:

        dispatcher.utter_message(text="Hello from custom action!")
        return []
```

**Verification**: Files created at `actions/__init__.py` and `actions/actions.py`

---

### STEP 10: Create Test Stories

**Objective**: Define test cases for conversation flows

**Action**: Create `tests/test_stories.yml`

**File Content**:
```yaml
version: "3.1"

stories:
- story: test happy path
  steps:
  - user: |
      hello
    intent: greet
  - action: utter_greet
  - user: |
      I'm feeling great today
    intent: mood_great
  - action: utter_happy

- story: test sad path
  steps:
  - user: |
      hi
    intent: greet
  - action: utter_greet
  - user: |
      I'm feeling sad
    intent: mood_unhappy
  - action: utter_cheer_up
  - action: utter_did_that_help
  - user: |
      yes
    intent: affirm
  - action: utter_happy

- story: test bot challenge
  steps:
  - user: |
      are you a bot?
    intent: bot_challenge
  - action: utter_iamabot
```

**Verification**: File created at `tests/test_stories.yml`

---

### STEP 11: Create .gitignore

**Objective**: Exclude unnecessary files from Git

**Action**: Create `.gitignore`

**File Content**:
```
# Rasa
models/*.tar.gz
.rasa/
results/

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
.venv/
venv/
ENV/
env/

# IDEs
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
*.log

# Testing
.pytest_cache/
.coverage
htmlcov/
```

**Verification**: File created at `.gitignore`

---

### STEP 12: Create README.md

**Objective**: Document the project

**Action**: Create `README.md`

**File Content**:
```markdown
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
```

**Verification**: File created at `README.md`

---

### STEP 13: (Optional) Create GitHub Actions Workflow

**Objective**: Automatically train model on data changes

**Action**: Create `.github/workflows/train-model.yml`

**File Content**:
```yaml
name: Train Rasa Model

on:
  workflow_dispatch:  # Manual trigger
  push:
    paths:
      - 'data/**'
      - 'config.yml'
      - 'domain.yml'

jobs:
  train:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Train Rasa model
        run: |
          docker run --rm \
            -v $(pwd):/app \
            rasa/rasa:3.6.21-full \
            train

      - name: Upload model artifact
        uses: actions/upload-artifact@v3
        with:
          name: rasa-model-${{ github.sha }}
          path: models/*.tar.gz
          retention-days: 30

      - name: Create release (if tag)
        if: startsWith(github.ref, 'refs/tags/')
        uses: softprops/action-gh-release@v1
        with:
          files: models/*.tar.gz
```

**Verification**: File created at `.github/workflows/train-model.yml`

---

### STEP 14: Initialize Git Repository

**Objective**: Set up version control

**Actions**:
```bash
# Navigate to project directory
cd /Users/orlandobruno/Documents/05\ -\ Dev/rasa/rasa-github-codespaces

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial Rasa project setup for GitHub Codespaces

- Configure devcontainer for Rasa 3.6.21
- Add training data (NLU, stories, rules)
- Set up config and domain files
- Include GitHub Actions workflow for auto-training
- Add comprehensive README

🤖 Ready for Codespaces deployment"
```

**Verification**: Git repository initialized with initial commit

---

### STEP 15: Create GitHub Repository and Push

**Objective**: Upload project to GitHub

**Actions**:
```bash
# Create repository on GitHub (via CLI or web)
gh repo create rasa-github-codespaces --public --source=. --remote=origin

# Or manually:
# 1. Go to https://github.com/new
# 2. Create repository named "rasa-github-codespaces"
# 3. Don't initialize with README (we have one)

# Add remote (if created manually)
git remote add origin https://github.com/YOUR_USERNAME/rasa-github-codespaces.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Verification**: Repository visible on GitHub with all files

---

### STEP 16: Launch GitHub Codespace

**Objective**: Start development environment in the cloud

**Actions via GitHub Web Interface**:
1. Navigate to your repository on GitHub
2. Click green "Code" button
3. Select "Codespaces" tab
4. Click "Create codespace on main"
5. Wait 2-3 minutes for environment to build

**What Happens**:
- GitHub provisions a VM
- Pulls `rasa/rasa:3.6.21-full` Docker image
- Runs `postCreateCommand` to verify Rasa
- Opens VS Code in browser

**Verification**: VS Code interface opens with terminal showing `✅ Rasa environment ready!`

---

### STEP 17: Train Model in Codespace

**Objective**: Train Rasa model in native x86_64 environment

**Actions in Codespace Terminal**:
```bash
# Verify Rasa installation
rasa --version

# Validate data
rasa data validate

# Train model (this should work without hanging!)
rasa train

# Training should take 2-5 minutes
# Model saved to models/TIMESTAMP.tar.gz
```

**Expected Output**:
```
Starting Rasa training...
...
Your Rasa model is trained and saved at 'models/20251110-123456.tar.gz'
```

**Verification**: Model file exists in `models/` directory

---

### STEP 18: Test Model in Codespace

**Objective**: Verify trained model works correctly

**Actions in Codespace Terminal**:
```bash
# Test in interactive shell
rasa shell

# Try these commands:
# - "hello"
# - "I'm feeling great"
# - "are you a bot?"
# - "goodbye"

# Press Ctrl+C to exit
```

**Expected Behavior**:
- Bot responds appropriately to inputs
- No errors or warnings

**Verification**: Bot responds correctly to test inputs

---

### STEP 19: Download Trained Model

**Objective**: Get trained model for local use

**Actions in Codespace**:

**Method 1: VS Code File Explorer**
1. Navigate to `models/` folder
2. Right-click on `.tar.gz` file
3. Select "Download"

**Method 2: Command Line**
```bash
# In Codespace terminal
cd models
ls -lh  # Note the filename

# In your local terminal (outside Codespace)
gh codespace cp remote:models/TIMESTAMP.tar.gz ./models/
```

**Method 3: GitHub Artifacts (if using Actions)**
1. Go to repository "Actions" tab
2. Click on workflow run
3. Download artifact

**Verification**: Model file downloaded to local `models/` directory

---

### STEP 20: (Optional) Run Model Locally

**Objective**: Use trained model on local machine for testing

**Note**: This is for **serving** only, not training

**Actions on Local Mac**:
```bash
# Navigate to project directory
cd /Users/orlandobruno/Documents/05\ -\ Dev/rasa/rasa-github-codespaces

# Run with Docker (serving pre-trained model)
docker run -d \
  -v "$(pwd):/app" \
  -w /app \
  -p 5005:5005 \
  rasa/rasa:3.6.21-full \
  run --enable-api --cors "*" --model models/TIMESTAMP.tar.gz

# Test API
curl http://localhost:5005/model/parse -d '{"text":"hello"}'
```

**Verification**: API responds with parsed intent and entities

---

## ✅ Success Criteria

The setup is successful when ALL of the following are true:

- [ ] `.devcontainer/devcontainer.json` exists and is properly configured
- [ ] All Rasa config files created (config.yml, domain.yml, etc.)
- [ ] Training data files populated with examples
- [ ] Git repository initialized and pushed to GitHub
- [ ] GitHub Codespace launches successfully
- [ ] `rasa --version` works in Codespace
- [ ] `rasa train` completes without errors (2-5 minutes)
- [ ] Trained model exists in `models/` folder
- [ ] `rasa shell` works and bot responds correctly
- [ ] Model can be downloaded from Codespace
- [ ] (Optional) Model can be served locally via Docker

---

## 🐛 Troubleshooting Guide

### Issue: Codespace fails to build

**Symptoms**: Error during container creation

**Solutions**:
1. Check `.devcontainer/devcontainer.json` syntax
2. Verify Rasa image tag exists: `rasa/rasa:3.6.21-full`
3. Rebuild container: Cmd/Ctrl + Shift + P → "Rebuild Container"

### Issue: Training hangs in Codespace

**Symptoms**: `rasa train` appears frozen

**Solutions**:
1. This shouldn't happen in Codespace (x86_64 environment)
2. Check Codespace machine resources (upgrade if needed)
3. Try minimal config: `rasa train --config config-fast.yml`

### Issue: Ports not accessible

**Symptoms**: Can't access Rasa server on port 5005

**Solutions**:
1. Check "PORTS" tab in VS Code
2. Ensure port 5005 is forwarded
3. Change visibility to "Public" if needed

### Issue: Files not syncing

**Symptoms**: Changes not reflected in Codespace

**Solutions**:
1. Commit and push changes locally
2. Pull in Codespace: `git pull`
3. Or use Codespace file upload feature

---

## 📊 Performance Expectations

| Operation | Expected Time | Environment |
|-----------|---------------|-------------|
| Codespace creation | 2-3 minutes | GitHub |
| Model training | 2-5 minutes | Codespace |
| Model download | 10-30 seconds | Local |
| Interactive testing | Instant | Both |

---

## 🎓 Learning Outcomes

After completing this gameplan, you will have:

1. ✅ Functional Rasa development environment in Codespaces
2. ✅ Trained Rasa model (working on x86_64 Linux)
3. ✅ Understanding of devcontainer configuration
4. ✅ Workflow for cloud-based ML training
5. ✅ Solution to Apple Silicon compatibility issues

---

## 🔄 Iteration Workflow

For ongoing development:

1. **Local**: Edit training data, config, domain
2. **Local**: Commit and push changes
3. **Codespace**: Pull latest changes
4. **Codespace**: Train model
5. **Codespace**: Test in shell
6. **Local**: Download model for deployment

Or use GitHub Actions for automatic training on push!

---

## 📚 References

- [Rasa Documentation](https://rasa.com/docs/rasa/)
- [GitHub Codespaces](https://docs.github.com/en/codespaces)
- [Devcontainer Specification](https://containers.dev/)
- [Rasa Docker Images](https://hub.docker.com/r/rasa/rasa)

---

**Document Version**: 1.0
**Created**: November 10, 2025
**Author**: Orlando Bruno
**Status**: Ready for Execution
**Estimated Completion Time**: 30-45 minutes
