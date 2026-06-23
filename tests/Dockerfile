FROM python:3.12.10-slim-bookworm

WORKDIR /tests

# Separate-mode verifiers skip the tests/ upload, so the image must own
# /tests/* itself. Build context is this directory (tasks/<name>/tests/).
COPY . /tests/

RUN chmod +x /tests/test.sh && mkdir -p /app /logs/verifier
