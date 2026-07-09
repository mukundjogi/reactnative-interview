# Contributing to React Native Interview Preparation Guide

Thank you for your interest in contributing to this project! This document provides guidelines and instructions for contributing.

## 🎯 How to Contribute

We welcome contributions in the following areas:

### 1. Content Improvements
- Fix typos and grammatical errors
- Improve clarity of explanations
- Add more code examples
- Enhance question quality
- Update outdated information (especially New Architecture changes)

### 2. New Content
- Add new topics
- Provide more interview questions
- Share real-world examples
- Document best practices
- Create additional resources

### 3. Code Examples
- Improve existing code examples
- Add error handling
- Provide alternative solutions
- Add performance optimizations
- Include unit tests

### 4. Translations
- Translate content to other languages
- Maintain consistency across translations

## 📝 Contribution Process

### Step 1: Fork the Repository

```bash
git clone https://github.com/mukundjogi/reactnative-interview.git
cd reactnative-interview
```

### Step 2: Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### Step 3: Make Changes

- Make your changes following the guidelines below
- Test your changes locally
- Ensure all content is accurate and up-to-date

### Step 4: Commit Your Changes

```bash
git add .
git commit -m "Add: Brief description of changes"
```

**Commit Message Guidelines:**
- Use prefixes: `Add:`, `Fix:`, `Update:`, `Remove:`
- Keep messages concise and descriptive
- Example: `Add: FlatList optimization examples in performance.md`

### Step 5: Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub against [mukundjogi/reactnative-interview](https://github.com/mukundjogi/reactnative-interview).

## ✍️ Content Guidelines

### Code Examples

1. **Use TypeScript** — Prefer TypeScript over JavaScript for all examples
2. **Production-Ready** — Code should compile and work with current React Native versions
3. **Commented** — Add comments explaining non-obvious logic
4. **Modern APIs** — Use functional components and hooks (no class components unless demonstrating legacy)
5. **Platform-Aware** — Mention iOS/Android differences when relevant

### Interview Questions

Each topic file should include:

1. **Theory sections** with clear explanations
2. **Code examples** demonstrating concepts
3. **Interview Questions & Answers** section at the end
4. **Navigation links** to previous/next topics

**Question Format:**

```markdown
### Q1: Your question here?

**Answer:**

Clear, interview-ready explanation with code examples where appropriate.
```

### File Naming

- Use kebab-case: `state-management-redux.md`
- Prefix state management files: `state-management-*.md`
- Keep filenames descriptive and consistent

### Topic Structure Template

```markdown
# Topic Title

## Table of Contents
- [Section 1](#section-1)
- [Interview Questions & Answers](#interview-questions--answers)

## Section 1
...content...

## Interview Questions & Answers

### Q1: ...
**Answer:** ...

---

## Navigation

**Previous:** [Previous Topic](previous.md)
**Next:** [Next Topic](next.md)
```

## 🔍 Review Checklist

Before submitting a PR, verify:

- [ ] Content is technically accurate for current React Native (0.73+)
- [ ] Code examples use TypeScript and functional components
- [ ] New Architecture notes included where relevant
- [ ] Questions have complete, interview-ready answers
- [ ] QUESTIONS_INDEX.md updated if questions added/removed
- [ ] README.md topic table updated if new topic added
- [ ] No broken internal links

## 📋 Adding a New Topic

1. Create `docs/your-topic.md` following the template
2. Add entry to `docs/QUESTIONS_INDEX.md`
3. Add row to README.md topic table
4. Add link to `index.md`
5. Update navigation links in adjacent topic files

## 🐛 Reporting Issues

When reporting issues, include:

- Topic/file name
- Description of the problem
- Suggested fix (if any)
- React Native version if code-related

## 📜 Code of Conduct

- Be respectful and constructive
- Focus on improving the guide for all learners
- Credit original sources when referencing external content
- No plagiarism — write original explanations

---

Thank you for helping the React Native community prepare for interviews! 🚀
