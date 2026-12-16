FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONIOENCODING=UTF-8

RUN pip install --nocache-dir "pytest>8.0,<9.0"

RUN useradd --create-home --uid 10001 --shell /usr/sbin/nologin sandbox

WORKDIR /workspace

USER sandbox