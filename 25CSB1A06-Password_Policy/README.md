# Password Policy Compiler v7

A compiler for a small **password-policy language (DSL)**. You write rules such as `minLength 12` or `blockCommon true`; the compiler checks them, scores them, verifies them with automata, and generates a standalone validator program. A browser dashboard and a **rule-based secure agent** sit on top.

- **C++17 engine:** lexer, parser, semantic analysis, IR, analyzer, code generator
- **Python layer (standard library only):** web server, secure agent, DFA/NFA verifier
- **Dashboard:** vanilla-JavaScript single page
- **No LLM, no API key, no outbound network.** The "AI" is classical (expert system, automated reasoning, heuristic scoring); no trained models are used.

![Architecture](docs/architecture.png)

---

## Table of contents
1. [Features](#features)
2. [Repository layout (source code)](#repository-layout-source-code)
3. [Quick start](#quick-start)
4. [Policy language](#policy-language)
5. [Command-line reference](#command-line-reference)
6. [Web dashboard](#web-dashboard)
7. [Documentation](#documentation)
8. [Security design](#security-design)
9. [Standards alignment](#standards-alignment)
10. [Testing](#testing)
11. [Limitations](#limitations)

---

## Features

| Area | What it does |
|---|---|
| **Compiler** | Lexer, recursive-descent parser, semantic checks (types, ranges, duplicates, contradictions, "did you mean…"), IR with a SHA-256 policy fingerprint |
| **Analyzer** | Quality score 0-100, findings, keyspace estimate, NIST-style guidance |
| **Code generation** | Standalone validators in C++, Python, TypeScript and JSON |
| **Neuro-symbolic evaluator** | Exact per-rule checks plus a hand-weighted pattern model (dictionary words, leetspeak, years, keyboard walks, repeats) giving entropy bits and crack time |
| **Agentic compiler** | Self-healing parser, SMT-style satisfiability prover, compliance audit, red-team crack-time simulation, multi-target synthesis with HMAC seal |
| **AI-Guard** | Detects prompt injection, policy bypass, role hijack, exfiltration, obfuscation, encoded payloads, code injection and malicious code; blocks policy drift |
| **DFA verifier** | Rules as finite automata: NFA to DFA subset construction, minimisation, product construction, emptiness proof, policy comparison |
| **Secure agent** | Plain-English goal to verified policy proposal; password coach |
| **Dashboard** | Analyze, Secure agent, Batch runner, DFA view, Vulnerabilities, Attack simulation, Log viewer |
| **Audit log** | HMAC hash-chained, tamper-evident, stores hashes only |

---

## Repository layout (source code)

```
.
├── main.cpp                 CLI driver / orchestration
├── token.h  lexer.*         Tokens and lexer
├── ast.h    parser.*        AST and recursive-descent parser
├── semantic.*               Semantic analysis
├── ir.*                     IR builder, fingerprint
├── ir_analyzer.*            Quality score and findings
├── neurosymbolic.*          Evaluator (symbolic + weighted model)
├── pw_runtime.h             Shared runtime: rules, entropy, CSPRNG, SHA-256
├── runtime_embedded.h       Generated copy of pw_runtime.h (do not edit)
├── codegen.*                Validator code generator
├── agentic_ai.*             Healing, prover, audit, red team, synthesis
├── ai_guard.*               AI-Guard and attack simulation
├── server.py                Local HTTP bridge for the dashboard
├── secure_agent.py          Secure agent (author + coach)
├── dfa_check.py             DFA/NFA verifier
├── testgen.py               Seeded batch test cases
├── vulns.json               Security findings shown in the dashboard
├── index.html               Dashboard
├── Makefile                 Build rules
├── samples/                 Example policies
├── tests/                   Unit and adversarial tests
├── tools/embed_runtime.py   Regenerates runtime_embedded.h
├── docs/                    Architecture diagram
└── FEATURES.md              Detailed change history
```

---

## Quick start

**Requirements:** a C++17 compiler (`g++`), `make`, and Python 3.8+. No pip packages needed.

```bash
# 1. Build the compiler
make                                  # or: g++ -std=c++17 -O2 *.cpp -o policy_compiler

# 2. Try it on a sample policy
./policy_compiler samples/policy_strong.txt --user priya

# 3. Start the dashboard
python3 server.py                     # then open http://localhost:8000
```

If you edit `pw_runtime.h`, run `python3 tools/embed_runtime.py` before building.

---

## Policy language

A policy is a plain text file, one rule per line. `#` starts a comment.

```text
# a serious policy
minLength 12
maxLength 64
minUpper 2
requireLower true
requireDigit true
requireSpecial true
maxRepeat 2
maxSequence 3
minUnique 6
minEntropy 55
blockCommon true
noKeyboardPatterns true
noRepeatedBlocks true
noUserInfo true
forbidWord "acme"
```

| Rule | Meaning |
|---|---|
| `minLength N`, `maxLength N` | length limits |
| `requireUpper/Lower/Digit/Special true` | each class must appear |
| `minUpper/Lower/Digit/Special N` | at least N characters of that class |
| `noSpaces true` | no spaces allowed |
| `maxRepeat N` | no more than N identical characters in a row |
| `maxSequence N` | no ascending or descending run longer than N (`abcd`, `4321`) |
| `minUnique N` | at least N distinct characters |
| `minEntropy N` | estimated entropy of at least N bits |
| `blockCommon true` | reject common or breached passwords (incl. `P@ssw0rd`) |
| `noKeyboardPatterns true` | reject keyboard walks (`qwer`, `1qaz2wsx`) |
| `noRepeatedBlocks true` | reject `abcabc` |
| `noUserInfo true` | reject the username (or its reverse); pass `--user NAME` |
| `forbidWord "text"` | forbidden word, repeatable, leetspeak-aware |

See `FEATURES.md` for the full list and history.

---

## Command-line reference

```text
policy_compiler <policyfile> [options]

Standard
  --out <file>       where to write the generated validator
  --user <name>      username for the noUserInfo rule
  --generate [N]     print N random passwords that satisfy the policy
  --harden <file>    write a stronger version of the policy
  --no-prompt        compile only; do not ask for a password
  --verbose          also print the IR pass log

Agentic and security
  --agentic          self-healing, SMT prover, defence across all levels
  --auto-heal        repair syntax errors and contradictions
  --audit            compliance audit (NIST, OWASP, PCI-DSS, ISO 27001)
  --redteam          red-team crack-time simulation
  --emit-all <base>  write <base>.py / .ts / .json validators (C++ goes to --out)
  --trace            show the agent trace across all pipeline levels
  --guard            scan input and generated code (BLOCK = exit 3)
  --attack-sim       precision / recall / F1 / attack success rate

Machine-readable (used by the dashboard)
  --json             whole analysis as one JSON document
  --pw-stdin         with --json: read a password from stdin
  --batch <file>     with --json: many passwords (category<TAB>password)

Exit codes: 0 ok / valid, 1 compile error / invalid, 2 usage or I/O error
```

Examples:

```bash
./policy_compiler samples/policy_strong.txt --generate 5
./policy_compiler samples/policy_original.txt --agentic --auto-heal --audit --redteam
./policy_compiler samples/policy_strong.txt --emit-all out/validator
./policy_compiler samples/policy_strong.txt --attack-sim
python3 secure_agent.py -h     # secure agent CLI: author, coach, audit
```

---

## Web dashboard

`python3 server.py` serves the dashboard at `http://localhost:8000` (localhost only).

| Tab | Purpose |
|---|---|
| **Analyze** | Edit a policy, see score and verdict, test and generate passwords |
| **Secure agent** | Describe a goal to get a verified policy proposal; password coach |
| **Batch runner** | 100-200 labelled test passwords, entropy charts, CSV export |
| **DFA view** | Machines, password trace, policy comparison and drift |
| **Vulnerabilities** | Security findings with live verification |
| **Attack simulation** | AI-Guard detection metrics on a labelled corpus |
| **Attack log** | Audit log and hash-chain status |

---

## Documentation

- **`FEATURES.md`**: detailed feature list and change history.
- **`docs/architecture.png` / `.svg`**: full system architecture (client, Python layer, C++ engine).
- **Secure agent pipeline:** sanitize, AI-Guard gate, rule-based planner, strict parser, security floor and no-weakening check, DFA proof, compile verification, output filter and DLP, audit log. The agent only proposes; nothing is applied until you copy it.
- **Key algorithms:** NFA to DFA subset construction, DFA minimisation (Moore), product construction, BFS emptiness and counterexample search, recursive-descent parsing, Levenshtein suggestions, noisy-OR risk fusion, SHA-256, HMAC, rejection-sampling password generation with Fisher-Yates shuffle.

---

## Security design

**Principle: the planner is an untrusted advisor; the C++ compiler is the trusted judge.**

- Input is sanitised (Unicode normalisation, hidden and look-alike characters removed) and scanned by AI-Guard before use.
- AI-Guard combines finding weights with noisy-OR, `R = 1 - Π(1 - wi)`: ALLOW below 0.30, WARN from 0.30, BLOCK from 0.60.
- Planner output must pass a strict allow-list parser, a minimum security floor, a no-weakening check against any baseline, a DFA proof and the real compiler.
- Two independent verifiers (C++ engine and Python DFA) must agree, otherwise the answer is refused.
- Passwords reach the engine through stdin, never the command line or the planner; child processes receive no secrets.
- The web server checks Host and Origin, requires a per-run token, caps bodies at 20 KB and sends no CORS headers.
- The audit log is HMAC-chained and stores hashes only.

---

## Standards alignment

Password-control checks are aligned with **NIST SP 800-63B**, **OWASP ASVS v4.0**, **PCI-DSS v4.0 (req. 8.3.6)** and **ISO/IEC 27001:2022 / SOC 2**. The audit checks selected requirements from each, not the full standards, and the project is not certified against any of them.

---

## Testing

```bash
python3 -m unittest tests/test_secure_agent.py tests/test_dfa.py
g++ -std=c++17 -O2 tests/test_runtime.cpp -I. -o test_runtime && ./test_runtime
./policy_compiler samples/policy_strong.txt --attack-sim
```

- `test_secure_agent.py`: adversarial and hijacked-planner simulations
- `test_dfa.py`: automata proofs and C++/Python cross-check
- `test_runtime.cpp`: engine unit tests

---

## Limitations

- The strength estimator and AI-Guard are **heuristic**, hand-weighted rules; nothing is learned from data.
- Attack-simulation scores are measured on a small corpus written together with the rules, so treat them as upper bounds.
- The rule-based planner understands keywords, not free-form language; vague goals fall back to general defaults.
- Red-team crack times use fixed hardware speed assumptions and the weakest allowed password.
- The DFA product construction is size-capped; very large policy combinations report "unknown".

---

## License

Add a license of your choice (e.g. MIT) before publishing.
