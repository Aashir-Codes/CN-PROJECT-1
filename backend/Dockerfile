# ==============================================================================
# Clinic Patient Appointment & Intake Portal — FastAPI Backend Dockerfile
# Phase 4 (Part 5): Runs purely from built image (zero host source bind-mount)
# ==============================================================================
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

# Install system dependencies required by psycopg / cryptography if needed
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies first for layer caching
COPY requirements.txt ./
RUN pip install --upgrade pip && pip install -r requirements.txt

# Copy backend application source and admin seed script into the image
COPY app ./app
COPY scripts ./scripts

# Run as an unprivileged application user
RUN useradd --create-home --shell /usr/sbin/nologin clinic && \
    chown -R clinic:clinic /app
USER clinic

EXPOSE 8000

# Initialize schema & seed admin account (non-fatal if DB fault is injected),
# then start Uvicorn listening on all container interfaces (port 8000, unexposed on host).
CMD ["sh", "-c", "python -m scripts.seed_admin || true; exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips='172.16.0.0/12,192.168.67.10'"]
