# Setup Guide

This guide will help you set up the React Native Interview Preparation repository on your local machine.

## 📥 Clone the Repository

```bash
git clone https://github.com/mukundjogi/reactnative-interview.git
cd reactnative-interview
```

## 📁 Project Structure

```
reactnative-interview/
├── docs/                           # Documentation files
│   ├── introduction.md
│   ├── react-native-basics.md
│   ├── state-management-*.md
│   └── ... (all topics)
├── assets/                         # Assets folder
│   └── hero.svg
├── index.md                        # Homepage
├── README.md                       # Project readme
├── SETUP.md                        # This file
├── CONTRIBUTING.md                 # Contribution guidelines
└── LICENSE                         # License file
```

## 📝 Development Workflow

### Making Changes

1. **Create a branch:**
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make changes to files**

3. **Commit changes:**
   ```bash
   git add .
   git commit -m "Add: Description of changes"
   ```

4. **Push and create PR:**
   ```bash
   git push origin feature/my-feature
   ```

## 📚 Reading the Documentation

You can read the documentation directly from the markdown files:

- Open any `.md` file in the `docs/` folder
- Use a markdown viewer or editor
- View on GitHub when pushed

## 🛠️ Local Development

### Using a Markdown Viewer

You can use various tools to view the documentation:

1. **VS Code / Cursor**: Built-in Markdown preview (`Cmd+Shift+V`)
2. **GitHub Desktop**: View files directly
3. **Online**: Push to GitHub and view there

### GitHub Pages (Optional)

To publish as a static site:

1. Add a `_config.yml` with Jekyll theme settings
2. Enable GitHub Pages in repository settings
3. Point Pages to the `main` branch

### Testing Code Examples

All code examples are production-ready TypeScript/React Native code. To test:

1. Create a React Native project:
   ```bash
   npx @react-native-community/cli init InterviewPrepApp
   ```
2. Copy code examples into your project
3. Run on iOS or Android simulator
4. Experiment with modifications

### Recommended Tools for Interview Prep

| Tool | Purpose |
|------|---------|
| React Native Debugger | Inspect Redux, network, and JS |
| Flipper | Native debugging and profiling |
| Reactotron | State and API logging |
| Detox / Maestro | E2E testing practice |

---

**Need help?** Open an issue or reach out to the maintainers!
