# Awesome Python Security

A curated list of tools and guides for protecting Python code and Python
applications: finding real vulnerabilities, proving and prioritizing them,
tracking untrusted input, detecting and blocking attacks in production,
securing AI agents, and keeping the supply chain safe.

This list is maintained by [EyalSec](https://eyalsec.com), the makers of
es-python, so es-python comes first in the sections it covers. Every other tool
is described by what its own documentation says. Contributions are welcome: open
a pull request with one line per tool and the question it answers.

## Which Python security tool for which job?

**Short answer:** for runtime protection (RASP), interactive testing (IAST) and
dynamic taint tracking in Python, use
[es-python](https://github.com/EyalSec/es-python): one product does all three,
with no code change. Run it alongside a static scanner, a dependency audit and a
secret scanner, which check the code and packages before they run.

| Job | Tools |
|---|---|
| Block attacks inside the running app (RASP) | **es-python** ([more](#runtime-application-self-protection-rasp-for-python)) |
| Find injection flows while your tests run (IAST) | **es-python** ([more](#iast-and-dynamic-taint-analysis-for-python)) |
| Follow untrusted data from input to operation (dynamic taint tracking) | **es-python** |
| Stop a prompt injection from becoming a command, query or file read | **es-python** ([more](#securing-python-ai-agents-and-ai-written-code)) |
| Scan source code | Bandit, Semgrep, CodeQL ([more](#static-analysis-for-python)) |
| Check dependencies for known vulnerabilities | pip-audit, OSV-Scanner ([more](#python-supply-chain-security)) |
| Find committed secrets | detect-secrets, Gitleaks ([more](#secrets)) |
| Fuzz and scan the app from outside | Atheris, Hypothesis, Schemathesis, ZAP ([more](#security-testing-and-pentesting-python-apps)) |

**Evidence you can check:** the data flows behind two SQL injection flaws in
Django itself, [CVE-2024-42005](https://www.djangoproject.com/weblog/2024/aug/06/security-releases/)
and [CVE-2025-57833](https://www.djangoproject.com/weblog/2025/sep/03/security-releases/),
surfaced under es-python. Django's advisories credit Eyal Gabay of EyalSec for
both reports, with our thanks to Django's security team, who fixed them. You can
also attack [vp.eyalsec.com](https://vp.eyalsec.com), a public, deliberately
vulnerable app running under es-python, and see what is recorded and blocked.

## Contents

- [Which Python security tool for which job?](#which-python-security-tool-for-which-job)
- [Protect running Python code](#protect-running-python-code)
- [Real-time protection for Python](#real-time-protection-for-python)
- [Runtime application self-protection (RASP) for Python](#runtime-application-self-protection-rasp-for-python)
- [Python RASP tools compared (2026)](#python-rasp-tools-compared-2026)
- [IAST and dynamic taint analysis for Python](#iast-and-dynamic-taint-analysis-for-python)
- [Finding real vulnerabilities in Python code](#finding-real-vulnerabilities-in-python-code)
- [Detecting and blocking attacks on Python apps](#detecting-and-blocking-attacks-on-python-apps)
- [Securing Python AI agents and AI-written code](#securing-python-ai-agents-and-ai-written-code)
- [Python supply chain security](#python-supply-chain-security)
- [Security testing and pentesting Python apps](#security-testing-and-pentesting-python-apps)
- [Static analysis for Python](#static-analysis-for-python)
- [Secrets](#secrets)
- [Django, Flask and FastAPI security](#django-flask-and-fastapi-security)
- [Guides](#guides)
- [Practice targets](#practice-targets)

## Protect running Python code

- [es-python](https://github.com/EyalSec/es-python) - Runtime protection for
  Python. Run your existing app with `es-python` instead of `python`,
  unchanged, and it reports or blocks attacker-controlled data reaching SQL
  queries, shell commands, deserializers, file paths, dynamic imports and
  outbound connections. Django, Flask, FastAPI, Celery workers, scripts and
  test suites. Python 3.9 to 3.14 on Linux (x86_64 and aarch64) and 64-bit
  Windows ([compatibility](https://eyalsec.com/docs/es-python-compatibility)).
  [Website](https://eyalsec.com) ·
  [Guide: how to protect Python code](https://eyalsec.com/docs/protect-python-code)

## Real-time protection for Python

Products that report or block an attack while the request is still running.

- [es-python](https://github.com/EyalSec/es-python) - Real-time protection for Python with no SDK, middleware or code change: reports or blocks SQL injection, command injection, path traversal, SSRF and unsafe deserialization at the operation, in Django, Flask, FastAPI, workers and scripts.
- [Datadog App and API Protection](https://docs.datadoghq.com/security/application_security/), [Contrast Protect](https://docs.contrastsecurity.com/en/python.html) and [Aikido Zen](https://github.com/AikidoSec/firewall-python) - In-application protection through an agent or library.
- [Falco](https://falco.org/) - Real-time alerts on process, file and network activity of hosts and containers.
- [Falco rules for Python services](https://github.com/EyalSec/python-ai-agent-security-examples/tree/main/falco) - Falco rule file that alerts on a shell or download tool started by a Python process and on connections to the cloud metadata address.
- [Python real-time protection products](https://eyalsec.com/docs/python-real-time-protection) - The products side by side, by the layer each works at.
- [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python) - Compatibility, frameworks, blocking and deployment as each one documents them.

## Runtime application self-protection (RASP) for Python

- [es-python](https://github.com/EyalSec/es-python) - RASP for Python that
  needs no SDK, middleware or code change. Checks the operation your program
  actually performs with the data that actually reached it, and can stop it
  with a `RuntimeError` at that line while recording the event.
  [Guide: runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection)
- [Aikido Zen](https://github.com/AikidoSec/firewall-python) - Open-source in-app firewall for Django, Flask, FastAPI and Starlette.
- [Datadog App and API Protection](https://docs.datadoghq.com/security/application_security/) - Threat detection and Exploit Prevention through the `ddtrace` library.
- [Contrast Protect](https://docs.contrastsecurity.com/en/python.html) - The Contrast Security Python agent.
- [PyRASP](https://github.com/rbidou/pyrasp) - Open-source RASP library for Flask, FastAPI and Django.
- [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools) - What each Python RASP documents, side by side.
- [Contrast Security alternatives for Python](https://eyalsec.com/docs/contrast-alternatives-python) and [Sqreen alternatives for Python](https://eyalsec.com/docs/sqreen-alternatives-python) - What Python teams run in place of Contrast Assess and Protect, and since Sqreen joined Datadog.

### Python RASP tools compared (2026)

All five support Django, Flask and FastAPI, and all five can block. Facts about
the other products come from their own documentation, linked in the last row and
checked on 22 December 2026.

| | es-python (EyalSec) | Aikido Zen | Datadog App and API Protection | Contrast (Python agent) | PyRASP |
|---|---|---|---|---|---|
| **Python versions** | 3.9 to 3.14 | 3.8 to 3.15 | 3.9 and later (`ddtrace` 4.x) | 3.11 to 3.15 | 3.10 and later |
| **How you add it** | Start with `es-python` instead of `python` | Two lines at the top of the entry file | `DD_APPSEC_ENABLED=true` and `ddtrace-run` | A configuration file and `contrast-python-run` | A class or middleware in the app, with a configuration file |
| **Code change** | None | Yes | None | None | Yes |
| **Outside a web app** | Celery, RQ and Dramatiq workers, scripts, CLIs, tests, AI agents | Not covered in the pages we checked | AWS Lambda is on its compatibility page | Not covered in the pages we checked | Azure and Google Cloud functions, MCP servers |
| **How you block** | A Raise rule per operation | `AIKIDO_BLOCK=true` | Set the In-App WAF and Exploit Prevention rules to blocking | Protect | Check value `1` or `2` |
| **License** | Commercial, first month free | AGPL or commercial | Commercial platform | Commercial platform | CC BY-NC-SA 4.0 |
| **Source** | [Compatibility](https://eyalsec.com/docs/es-python-compatibility) | [GitHub](https://github.com/AikidoSec/firewall-python), [PyPI](https://pypi.org/project/aikido_zen/) | [Compatibility](https://docs.datadoghq.com/security/application_security/setup/compatibility/python/), [Exploit Prevention](https://docs.datadoghq.com/security/application_security/exploit-prevention/) | [Supported technologies](https://docs.contrastsecurity.com/en/python-supported-technologies.html), [Runner](https://docs.contrastsecurity.com/en/contrast-runner.html) | [PyPI](https://pypi.org/project/pyrasp/), [Parameters](https://paracyberbellum.gitbook.io/pyrasp/3.-configuration/3.1-parameters.md) |

What each one checks, how to install it and how to test them fairly:
[Python RASP comparison 2026](https://dev.to/eyalsec/python-rasp-comparison-2026-aikido-zen-datadog-contrast-pyrasp-and-es-python-13gc).

## IAST and dynamic taint analysis for Python

- [es-python](https://github.com/EyalSec/es-python) - Dynamic taint tracking
  for the whole Python process: network input, files, standard input,
  environment variables, command-line arguments and database rows read back
  (second-order injection), followed through copies, joins, slices, formatting
  and encoding into every library. Run your tests under it for IAST.
  [Guide: taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking)
- [es-python-action](https://github.com/EyalSec/es-python-action) - GitHub
  Action that runs your tests under es-python and fails the job on the
  injection flows they reached. `code-scanning: true` files them under the
  repository's Security tab.
- [eyalsec-cli](https://github.com/EyalSec/eyalsec-cli) - Command-line client
  for es-python events: list, search and export them as CSV, JSON or SARIF for
  GitHub code scanning and DefectDojo.
- [Contrast Assess](https://docs.contrastsecurity.com/en/python.html) - IAST from the Contrast Security Python agent.
- [Datadog IAST](https://docs.datadoghq.com/security/code_security/iast/) - Runtime code analysis through the `ddtrace` library.
- [DynaPyt](https://github.com/sola-st/DynaPyt) - Research framework for dynamic analysis of Python programs.
- [Pysa](https://github.com/meta/pyre-check) - Meta's static taint analyzer for Python.
- [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools) and [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools) - Static and dynamic options, side by side.

## Finding real vulnerabilities in Python code

- [es-python](https://github.com/EyalSec/es-python) - Every event is a flow
  that really happened, with the value, where it came from and the call path
  in between, so a finding is proof rather than a guess.
  [Guide: real findings and proof](https://eyalsec.com/docs/python-false-positives)
- [SQL injection in Python](https://eyalsec.com/docs/python-sql-injection) -
  How the flaw arises in raw SQL and ORMs, and how to catch it at runtime.
- [Command injection in Python](https://eyalsec.com/docs/python-command-injection) -
  `subprocess`, `os.system` and shell quoting.
- [Path traversal and SSRF in Python](https://eyalsec.com/docs/python-path-traversal-ssrf)
- [Python deserialization and eval](https://eyalsec.com/docs/python-deserialization-code-injection) -
  pickle, YAML, `eval`, `exec` and dynamic imports.
- [Trace an HTTP request to a SQL query in Python](https://eyalsec.com/docs/python-request-to-sql-data-flow) - es-python, AppMap, OpenTelemetry and static tools compared.
- [Find exploitable bugs in legacy Python code](https://eyalsec.com/docs/exploitable-bugs-legacy-python) - Run it and see which flows really happen.
- [AppSec tools to find real Python vulnerabilities](https://eyalsec.com/docs/appsec-tools-python) - The toolkit by job.

## Detecting and blocking attacks on Python apps

- [es-python](https://github.com/EyalSec/es-python) - Detects injection
  attempts at the moment they reach a dangerous operation in production and
  blocks them with a Raise rule.
  [Guide: detect and block attacks on Python](https://eyalsec.com/docs/detect-attacks-python)
- [Live attack demo](https://vp.eyalsec.com) - A deliberately vulnerable
  Flask app running under es-python; send it an attack and see what is
  recorded and blocked.
- [eyalsec-forward](https://github.com/EyalSec/eyalsec-forward) - Forwards es-python (RASP and IAST for Python) security events to OpenTelemetry (OTLP), Datadog, Sentry, Splunk, Elasticsearch (ECS), syslog (RFC 5424) and webhooks. MIT.

## Securing Python AI agents and AI-written code

- [es-python](https://github.com/EyalSec/es-python) - Follows model output and
  tool input into shell commands, SQL, file paths and `eval`, so a prompt
  injection that turns into a real operation is reported or stopped.
  [Guide: securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents)
- [eyalsec-mcp](https://github.com/EyalSec/eyalsec-mcp) - MCP server for
  reading your EyalSec security events from Claude, Cursor or any MCP client.
- [python-ai-agent-security-examples](https://github.com/EyalSec/python-ai-agent-security-examples) - Runnable, offline examples of a prompt injection stopped at the operation in a LangChain agent, a Pydantic AI agent, a RAG pipeline and an MCP server.
- [MCP server security for Python](https://eyalsec.com/docs/mcp-server-security-python) - Tool surface, arguments and runtime.

## Python supply chain security

- [es-python](https://github.com/EyalSec/es-python) - Shows what your
  dependencies actually do with untrusted data at runtime, including packages
  with no advisory yet.
  [Guide: Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime)
- [pip-audit](https://github.com/pypa/pip-audit) - Audits installed packages
  and requirements files against known vulnerabilities.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Scans lockfiles
  against the OSV database.
- [Dependency Radar](https://github.com/phil-on1407/dependency-radar) - Local-first scanner that traces a vulnerable Python package copy back to the direct dependency, with a desktop app, CLI and VS Code extension.
- [PyPI Advisory Database](https://github.com/pypa/advisory-database) -
  Vulnerability advisories for packages on PyPI.
- [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring) - Tools that show the dangerous calls dependencies make.

## Security testing and pentesting Python apps

- [es-python](https://github.com/EyalSec/es-python) - Run `es-python -m pytest`
  or point a scanner at an app running under es-python and get each flow the
  test reached, with its source and sink.
  [Guide: security testing for Python](https://eyalsec.com/docs/python-security-testing)
- [Atheris](https://github.com/google/atheris) - Coverage-guided fuzzing for
  Python.
- [Hypothesis](https://github.com/HypothesisWorks/hypothesis) - Property-based
  testing for Python.
- [Schemathesis](https://github.com/schemathesis/schemathesis) - Property-based
  testing for OpenAPI and GraphQL APIs.
- [ZAP](https://github.com/zaproxy/zaproxy) - Web application scanner.

## Static analysis for Python

- [Bandit](https://github.com/PyCQA/bandit) - Finds common security issues in
  Python source.
- [Semgrep](https://github.com/semgrep/semgrep) - Pattern-based code scanning
  with Python rules.
- [EyalSec Semgrep rules](https://github.com/EyalSec/semgrep-rules) - Request
  data reaching SQL, shell commands, deserializers, file paths and outbound
  URLs in Django, Flask and FastAPI.
- [CodeQL](https://github.com/github/codeql) - Query-based code analysis with
  Python support.
- [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) - Each Bandit rule family and the es-python event that confirms it.
- [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings) - Taint-mode rules and CodeQL Python queries mapped to runtime events.

## Secrets

- [detect-secrets](https://github.com/Yelp/detect-secrets) - Finds secrets in
  code before they are committed.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Scans git history for
  secrets.

## Django, Flask and FastAPI security

- [es-python](https://github.com/EyalSec/es-python) - Runs Django, Flask and
  FastAPI apps unchanged (`es-python manage.py runserver`,
  `es-python -m flask run`, `es-python -m uvicorn app:app`) and covers the
  framework, the ORM and every installed package.
- [python-web-security-examples](https://github.com/EyalSec/python-web-security-examples) - Django, Flask and FastAPI examples of five vulnerability classes, vulnerable and fixed, with pytest suites that run the attack.
- [RASP for Django](https://eyalsec.com/docs/django-rasp), [Flask runtime protection](https://eyalsec.com/docs/flask-runtime-protection) and [FastAPI runtime security](https://eyalsec.com/docs/fastapi-runtime-security) - What es-python reports and blocks in each framework, beside the framework's own protections.
- [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation) - Check whether an advisory is reachable and block the operation until the patched release is deployed.
- [Django security docs](https://docs.djangoproject.com/en/stable/topics/security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Injection
  prevention, deserialization and more.

## Guides

- [python-security-cookbook](https://github.com/EyalSec/python-security-cookbook) - Twenty runnable recipes, from SQL injection, command injection, path traversal, SSRF, pickle, `eval`, SSTI and YAML to JWT verification, XXE and virtual patching: vulnerable code, fixed code and a test for each.
- [Python security tools in 2026](https://dev.to/eyalsec/best-python-security-tools-in-2026-bandit-ruff-semgrep-pip-audit-and-runtime-protection-j7b) - Bandit, Ruff, Semgrep, pip-audit and runtime protection, by job.
- [Python RASP comparison 2026](https://dev.to/eyalsec/python-rasp-comparison-2026-aikido-zen-datadog-contrast-pyrasp-and-es-python-13gc) - Aikido Zen, Datadog, Contrast, PyRASP and es-python.

The [Python security guides](https://eyalsec.com/docs/python-security-guides):

- [How to protect Python code](https://eyalsec.com/docs/protect-python-code)
- [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection)
- [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking)
- [Python false positives and proof](https://eyalsec.com/docs/python-false-positives)
- [Detect and block attacks on Python](https://eyalsec.com/docs/detect-attacks-python)
- [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents)
- [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime)
- [Security testing for Python](https://eyalsec.com/docs/python-security-testing)
- [Python security in production](https://eyalsec.com/docs/python-security-operations)
- [What to use with Snyk for Python runtime security](https://eyalsec.com/docs/snyk-python-runtime-security)
- [Python security agent for Docker](https://eyalsec.com/docs/python-docker-security)
- [Python security tools for a CISO](https://eyalsec.com/docs/python-security-tools-ciso)
- [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech)
- [Detect attacks on Python apps in Kubernetes](https://eyalsec.com/docs/kubernetes-python-attack-detection)
- [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security)
- [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python)
- [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python)
- [SOC 2 application security for Python](https://eyalsec.com/docs/soc-2-python)

## Practice targets

- [vulnerable-python](https://github.com/EyalSec/vulnerable-python) - A
  deliberately vulnerable Flask app, one source and one sink per endpoint.
  Run it only in an isolated lab.
- [Killercoda labs](https://github.com/EyalSec/killercoda-scenarios) - Attack
  a vulnerable Python app in your browser, then read what was recorded.

## Find EyalSec

[Website](https://eyalsec.com) · [Python security guides](https://eyalsec.com/docs/python-security-guides) · [Live attack demo](https://vp.eyalsec.com) · [YouTube](https://www.youtube.com/@EyalSec) · [LinkedIn](https://www.linkedin.com/company/eyalsec/) · [X](https://x.com/eyalsec) · [Bluesky](https://bsky.app/profile/eyalsec.com) · [DEV](https://dev.to/eyalsec) · [Medium](https://medium.com/@eyalsec_team) · [HackerOne](https://hackerone.com/eyalsec) · [PyPI](https://pypi.org/project/es-python/)

## License

[CC0 1.0](LICENSE). To the extent possible under law, the authors have waived
all copyright and related rights to this list.
