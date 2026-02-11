---
layout: post
title: "CodeQL from Zero to Unhinged: How I stopped treating it like a one-trick scanner"
permalink: /posts/CodeQLFromZeroToUnhinged/
date: 2026-02-11 10:00:00 +0000
---


- Introduction
- Why most people underuse CodeQL
- What CodeQL actually is
- Installation and sanity checks
- Running first scans (JS + Python + compiled langs)
- The part nobody talks about: query packs
- Writing custom queries without losing your mind
- SARIF, BQRS, and GitHub uploads
- CI/CD workflows that dont suck
- Using Codex as a security engineering copilot
- Common pitfalls I hit
- Conclusion

### DISCLAIMER

This post is for defensive security engineering and secure code review in environments you own or are authorized to test.   

# Introduction

I used to treat CodeQL like a glorified button:

1. Run scanner  
2. Read alerts  
3. Be confused  

and then wonder why I still missed real issues.

After grinding through real projects, I realized CodeQL is not “a scanner”. It’s more like a programmable static analysis platform. If you only run one default suite and call it a day, you’re using like 20% of what it can do.

This post is how I now use it end-to-end.


# Why most people underuse CodeQL

Usually it goes like this:

- Only one language gets scanned in a monorepo.
- Only one suite gets run.
- Nobody validates authz logic manually.
- Nobody writes custom queries for app-specific patterns.

Then the team says “CodeQL didnt find anything”, when really they only asked it one very narrow question.


# What CodeQL actually is

At a high level:

- CodeQL builds a **database** from your source code.
- You run **queries** on that database.
- You output findings (usually SARIF) and triage them.

So the core model is:

`source code -> semantic DB -> query engine -> findings`

This is why it can find deeper dataflow problems if you configure it properly.


# Installation and sanity checks

I install from the CodeQL bundle and then sanity check it immediately.

```bash
codeql version
codeql resolve languages
codeql resolve packs
```

If `resolve packs` is basically empty, you probably installed a partial toolchain or your pack paths are wrong.


# Running first scans (JS + Python + compiled langs)

Start with `security-extended`, then expand.

## JavaScript / TypeScript

```powershell
codeql database create db-js --language=javascript --source-root . --build-mode=none --threads=0
codeql database analyze db-js codeql/javascript-queries:codeql-suites/javascript-security-extended.qls `
  --format=sarif-latest --sarif-add-snippets --output results/js-security-extended.sarif --threads=0
```

## Python

```powershell
codeql database create db-py --language=python --source-root . --build-mode=none --threads=0
codeql database analyze db-py codeql/python-queries:codeql-suites/python-security-extended.qls `
  --format=sarif-latest --sarif-add-snippets --output results/py-security-extended.sarif --threads=0
```

## Java / C# / C/C++ (compiled workflow)

For compiled languages, I almost always use explicit build commands.

```powershell
# Java example
codeql database create db-java --language=java --source-root . --command "mvn -DskipTests package" --threads=0

# C# example
codeql database create db-csharp --language=csharp --source-root . --command "dotnet build -c Release" --threads=0
```

If you have a monorepo and only scan one language, your coverage is fake.


# The part nobody talks about: query packs

Query packs are where CodeQL gets really powerful.

You can:

- Reuse internal query libraries.
- Pin versions.
- Share pack logic across teams.
- Add third-party packs like Trail of Bits.

Example flow:

```powershell
codeql pack init my-org/my-pack --dir .
codeql pack add codeql/python-all
codeql pack install
codeql pack ci
```

This is where CodeQL transitions from “tool” to “programmatic security system”.


# Writing custom queries without losing your mind

My loop is simple:

1. Write tiny query.
2. Compile.
3. Run against a DB.
4. Validate results.
5. Add query tests.

```powershell
codeql query compile .\queries\my_query.ql
codeql query run --database ..\db-py .\queries\my_query.ql --output .\results\my_query.bqrs
codeql bqrs decode .\results\my_query.bqrs --format=csv --output .\results\my_query.csv
codeql test run .
```

If your first custom query returns garbage, that’s normal. Every good query starts out cursed.


# SARIF, BQRS, and GitHub uploads

Most teams should standardize on SARIF for reporting and GitHub code scanning.

```powershell
codeql database analyze db-js codeql/javascript-queries:codeql-suites/javascript-security-extended.qls `
  --format=sarif-latest --output results/js.sarif --sarif-add-snippets
```

Merge multiple SARIF files:

```powershell
codeql github merge-results --sarif-file results/js.sarif --sarif-file results/py.sarif --output results/merged.sarif
```

Upload:

```powershell
codeql github upload-results `
  --sarif results/merged.sarif `
  --repository owner/repo `
  --ref refs/heads/main `
  --commit <sha> `
  --github-auth-stdin
```

If your process ends at “generated SARIF”, you’re half done.


# CI/CD workflows that dont suck

What actually works for me:

- PR pipeline: `security-extended` only (fast).
- Nightly pipeline: extended + experimental + custom packs.
- Per-language parallel jobs.
- Persist artifacts for triage.
- Hard fail only on agreed severity thresholds.

This keeps feedback fast and avoids alert fatigue.


