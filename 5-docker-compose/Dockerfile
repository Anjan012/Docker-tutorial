FROM python:3.12-slim

# accessing uv binaries copy to our file system of docker. Take the uv program from another Docker image and copy it into our Python image.
COPY --from=ghcr.io/astral-sh/uv:0.6.14 /uv /usr/local/bin/uv

WORKDIR /app

# all the dependenccies will get stored here
ENV UV_PROJECT_ENVIRONMENT=/opt/venv

COPY pyproject.toml uv.lock ./


# uv sync: Install dependencies from your project configuration
# --frozen: Use the existing lockfile without updating it
# --no-dev: Don't install development dependencies
# --no-install-project: Don't install your application itself as a package
RUN uv sync --frozen --no-dev --no-install-project

COPY . .

ENV PATH="/opt/venv/bin:$PATH"


EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]


# uv is a fast Python package and project manager. It helps you install dependencies and manage virtual environments.