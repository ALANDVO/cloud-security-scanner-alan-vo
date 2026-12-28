# Changelog

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint
## 1.9.1 — work-in-progress checkpoint

### Fixed
- Fixed `_fallback_executive_summary` risk rating logic in LLM service to correctly assign "Low" risk when all findings are informational severity (info only), rather than incorrectly assigning "Medium". Added `medium` and `info` severity count extractions and updated the risk rating prioritization to check `medium > 0` before falling back to "Medium" based on any findings count.

### Changed
- Updated risk rating determination in `_fallback_executive_summary` method (`backend/app/services/llm.py`):
  - Added `medium = scan.get("severity_counts", {}).get("medium", 0)` extraction
  - Added `info = scan.get("severity_counts", {}).get("info", 0)` extraction
  - Updated risk rating logic to check `medium > 0` before `findings_count > 0`
  - Updated `findings_count > 0 and info > 0` condition for "Low" risk rating

All 75 backend tests pass.

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

### Fixed
- Fixed `datetime.utcnow()` deprecation warnings across backend (scanner, LLM service, AI routes, domain models, security)
- Replaced with timezone-aware `datetime.now(timezone.utc)` for Python 3.12+ compatibility
- SQLAlchemy column defaults updated to use callable lambdas with timezone-aware UTC timestamps
- All 65 backend tests pass, all 5 frontend tests pass
## 1.1.0 — work-in-progress checkpoint

### Fixed
- Fixed mypy type checking errors across backend (LLMProvider abstract property, SQLAlchemy column assignments, API response types)
- Fixed test_run_scan_handles_error test to match actual scanner behavior (graceful error handling)
- Added proper type annotations for Scan and Finding SQLAlchemy models
- Added type ignores for SQLAlchemy ORM attribute assignments
- Converted API routes to properly serialize ORM models to Pydantic schemas
- All 65 backend tests pass, all 5 frontend tests pass
- Mypy type checking now passes with zero errors
## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-10-21

### Added
- AI-powered executive summary for security scans
- API endpoint to generate executive summary (POST /api/ai/executive-summary)
- Executive summary includes risk rating, key findings summary, top 3 priority actions, compliance gaps, and strategic recommendations
- Summary stored persistently in scan.ai_summary field
- Frontend integration with expandable executive summary panel in Scans page
- AI provider status indicator with configuration guidance in Scans page
- 6 new backend tests for executive summary service and API routes

### Changed
- Updated Scan model with ai_summary field
- Extended backend schemas with AIExecutiveSummaryRequest, AIExecutiveSummaryResponse models
- Extended frontend API client and types with executive summary methods
- Enhanced Scans page with executive summary generation button, loading states, and markdown rendering
- LLM service now supports executive summary generation with fallback mode

## [1.1.0] - 2026-10-14
## [1.0.1] - 2026-10-14
## [1.0.0] - 2026-10-13

### Added
- FastAPI backend with modular structure (core, models, services, api)
- SQLite persistent storage for scans and findings
- Cloud scanner service supporting AWS (S3, IAM, VPC, Logging), GCP (Storage), Azure (Storage)
- REST API endpoints for scans, findings, health checks
- Role-based access control (viewer, operator, admin)
- JWT authentication with OIDC/Keycloak integration ready
- React + TypeScript + Vite frontend with Dashboard, Scans, Findings pages
- Real-time scan creation and monitoring
- Finding filtering by severity, category, cloud provider
- Pagination for findings lists
- Keycloak realm configuration for local development
- Docker Compose with backend, frontend, and Keycloak services
- GitHub Actions CI pipeline (backend tests, frontend tests, Docker builds)
- Comprehensive test suites (12+ backend tests, 3+ frontend tests)
- Portfolio.json manifest for GitHub portfolio integration

### Security
- Non-root Docker users
- HttpOnly cookie support ready
- CSRF protection ready
- Input validation on all API endpoints
- No hardcoded secrets

## [0.1.0] - 2026-10-13 (Initial CLI version)

### Added
- CLI-based cloud security scanner (main.py)
- AWS S3, IAM, VPC, CloudTrail scanning
- GCP Storage scanning
- Azure Storage scanning
- Severity scoring (critical, high, medium, low, info)
- JSON report export
- LLM-powered remediation guides
- Basic Docker support

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
