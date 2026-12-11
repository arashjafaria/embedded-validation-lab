# Automatic Emergency Braking (AEB) — Python Validation Lab

**Automotive software validation portfolio | Python · pytest · Jenkins · Docker · CI/CD**

A reproducible, educational testing project for a simplified **Automatic Emergency Braking (AEB)** decision model. It demonstrates how to translate driving scenarios into automated tests, check edge cases and response timing, and enforce a measurable quality gate in a CI pipeline.

> **Scope:** This is a synthetic, one-dimensional longitudinal model—not a production AEB controller, sensor model, or ISO 26262/SOTIF validation system.

## What it validates

The simulator calculates time-to-collision (TTC) from the gap and relative speed between an ego and lead vehicle. It triggers AEB when a configurable TTC threshold is reached, applies a response delay and constant braking deceleration, and reports the simulated outcome.

**Scenario inputs:** initial gap, ego speed, lead vehicle speed, TTC threshold, response delay, braking deceleration.

**Reported outputs:** initial TTC, AEB trigger time, braking start, collision result, minimum gap, and final ego speed.

## Verification and CI

| Engineering check | Implementation |
| --- | --- |
| Automated unit tests | **17 pytest tests** covering TTC, trigger thresholds, braking delays, collisions, and invalid inputs |
| Verified code coverage | **100% statement and branch coverage** for `aeb.py` in Jenkins build #8 (11 Dec 2026) | 
| Code coverage quality gate | **95% minimum**, passed (`--cov-fail-under=95`) |
| Test reports | JUnit XML and coverage XML |
| Jenkins Pipeline as Code | Checkout → Python environment → tests and coverage |
| Docker | Reproducible test image defined in `Dockerfile` using Python 3.12 |

**Verified Jenkins build #8 (11 December 2026):** 17 tests passed, zero failures; 56 statements with 0 missed, 20 branches with 0 missed; **100.00% total coverage**; 95% quality gate passed. Pytest reported 0.19 seconds for test execution. Results were inspected from the Jenkins console output. The Jenkinsfile targets an agent labelled `aeb-python`; the Dockerfile provides a container-based test environment. Whether the configured Jenkins worker runs in Docker depends on the local Jenkins setup.

## Project structure

```text
aeb.py                     Simplified longitudinal AEB simulation
tests/test_aeb.py          TTC, threshold and timing tests
tests/test_coverage_edges.py  Parameter validation and boundary cases
generate_report.py         CSV / JSON scenario reporting
Jenkinsfile                Jenkins pipeline and 95% coverage gate
Dockerfile                 Container-based Python test environment
.github/workflows/tests.yml  GitHub Actions test workflow
```

## Run locally

Requires Python 3 and a network connection to install test dependencies.

```bash
git clone https://github.com/arashjafaria/embedded-validation-lab.git
cd embedded-validation-lab
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
python3 generate_report.py
```

Run the same coverage gate used in Jenkins:

```bash
.venv/bin/python -m pytest --cov=aeb --cov-branch --cov-report=term-missing --cov-fail-under=95
```

Or execute the Docker-based test environment:

```bash
docker build -t aeb-validation .
docker run --rm aeb-validation
```

## Engineering relevance

The project emphasizes **automotive test design**, timing and boundary-case analysis, reproducible execution, regression testing, and CI quality gates. The same validation principles are relevant when testing ECU functions and ADAS features against defined requirements.

**Limitations:** No perception/sensor uncertainty, road curvature, tire friction, real vehicle dynamics, CAN bus, or safety certification. Passing tests and high code coverage do **not** establish vehicle-level AEB safety.
