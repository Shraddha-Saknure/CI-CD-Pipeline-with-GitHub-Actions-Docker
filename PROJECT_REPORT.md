# Flask CI/CD Project Report

**Author:** Shraddha Saknure

**Project:** CI/CD Pipeline with GitHub Actions and Docker
**Date:** December 5, 2026

## Project overview

This project packages a small Flask REST API in a Docker image and includes automated tests and a GitHub Actions workflow. The app exposes health, information, sample-data, and request-echo endpoints.

## Technology

- Python 3.9 and Flask 2.3.3
- `unittest` tests, also runnable with pytest 7.4.2
- Docker and Docker Compose
- GitHub Actions for test and image-publishing jobs

## API

| Route | Purpose |
|---|---|
| `GET /` | Returns a greeting, version, and environment |
| `GET /health` | Returns the health status |
| `GET /info` | Returns application and Python version information |
| `GET /api/data` | Returns three sample records and a timestamp |
| `GET /api/echo` | Returns query and form parameters |
| `POST /api/echo` | Returns the submitted JSON, form, and query data |

## Container and pipeline

The container uses `python:3.9-slim`, installs dependencies from `requirements.txt`, exposes port 3000, and starts `src/app.py`. The Compose configuration sets production environment variables. The GitHub Actions workflow is configured to run tests on pushes and pull requests to `main`, and to build and publish an image on `main`.

## Verification

Tested against the repository contents on December 5, 2026:

- **Unit tests:** 6 passed using `python -m unittest discover -s src\tests`.
- **Docker build:** passed using the repository's Dockerfile.
- **Container smoke test:** passed for `/health`, `/`, and `/api/data` (`healthy`, `production`, and 3 records respectively).

## Running locally

Install dependencies and run the test suite:

```powershell
python -m pip install -r requirements.txt
python -m pytest src/tests/test.py -v --tb=short
```

Run the API directly:

```powershell
python src/app.py
```

Build and run the container:

```powershell
docker build -f Dockerfile.txt -t flask-ci-cd-app .
docker run --rm -p 3000:3000 -e ENV=production -e VERSION=1.0.0 flask-ci-cd-app
```

## Notes

- The Dockerfile is named `Dockerfile.txt`; Docker build commands and automation must specify that filename, or the file must be renamed to `Dockerfile`.
- The current workflow uses `ubuntu-latest` with Python 3.9. A previous run failed when that label selected Ubuntu 26.04, where the setup action could not find Python 3.9.
- Publishing to Docker Hub requires the `DOCKER_HUB_USERNAME` and `DOCKER_HUB_ACCESS_TOKEN` repository secrets, and the configured image namespace must match the Docker Hub account.
