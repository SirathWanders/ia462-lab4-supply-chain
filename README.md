# IA 462 – Lab 4 - Antonio Woods

This Repository houses all assignment and lab work for LAB 4 of IA462.

## Every Supply-Chain Control Enabled

### Week 8 - Pinning vs. Floating Dependencies
- Part 1C
- Part 1D
- Part 4A

### Week 8 - Github Dependency Security Tools
- Part 2A
- Part 2B
- Part 2C
- Part 5

### Week 8 - Dependency Confusion & Supply Chain Attacks
- Part 1C
- Part 2B
- Part 4A
- Part 4B

### Week 8 - Securing Dependencies in GitHub Actions
- Part 2B
- Part 3A
- Part 3B

### Week 8 - Software Bill of Materials (SBOM)
- Part 3A
- Part 5

### Week 8 - Integrating Dependency Scanning into CI/CD
- Part 3A
- Part 4A

### Week 8 - GitHub's Dependency Review Action
- Part 3B
- Part 4A
- Part 4B

## Vulnerable-PR Demo

**Step 1:** Create a new Branch with an identifiable test name. Ex: `test/introduce-vulnerable-dep`

**Step 2:** Make a requirements.txt pinned dependency file with intentional vulnerable versions. Ex:

```text
flask==2.0.0
werkzeug==2.0.0
```

**Step 3:** Regenerate requirements.lock

**Step 4:** Commit and push the changes, then open a pull request to the main branch

**Step 5:** Security checks should flag vulnerabilities and end in failure of a PR

**Step 6:** Do NOT Merge
