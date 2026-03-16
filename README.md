# Business Idea Killer

A Claude plugin that ruthlessly evaluates business ideas using a weighted 14-category rubric.

## What it does

Give it a business idea — anything from a one-sentence pitch to a full PRD — and it will:

- Ask targeted clarifying questions (if needed)
- Optionally research the market to validate claims
- Score across 14 categories (Pain Severity, Unit Economics, Defensibility, etc.)
- Apply confidence caps and sanity checks to prevent inflated scores
- Deliver a verdict: **Go** / **Narrow and Test** / **Pivot** / **No-go**
- List top 5 customer objections, execution risks, and red flags
- Pressure-test unit economics with realistic (not optimistic) assumptions
- Identify what would have to be true for the idea to become a great business

## Install

### As a Cowork plugin
Download the `.skill` file and use "Copy to your skills" in Cowork.

### As a Claude Code plugin marketplace
```bash
gh repo create business-idea-killer --public --description "Ruthless business idea evaluator plugin for Claude"
cd business-idea-killer-plugin
git init
git add .
git commit -m "Initial release: Business Idea Killer v1.0.0"
git remote add origin <your-repo-url>
git push -u origin main
```

Then anyone can install with:
```
/plugin marketplace add <your-username>/business-idea-killer
/plugin install business-idea-killer@business-idea-killer
```

## Philosophy

Most business ideas fail — not because founders are stupid, but because the gap between "interesting idea" and "viable business" is enormous and invisible from the inside. This plugin's default assumption is that the idea will fail. The burden of proof is on the idea to convince it otherwise.

When an idea scores Pivot or No-go, the plugin doesn't offer a rescue plan. Bad ideas deserve to be killed, not resuscitated.
