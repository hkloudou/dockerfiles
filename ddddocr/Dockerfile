FROM python:3.11-slim

WORKDIR /app

ENV DDDDOCR_COMMIT=bdb2cb0faec5f0f44234e082ba04295f2cb42e0d

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgl1 \
    && pip install --no-cache-dir opencv-python-headless \
    && pip install --no-cache-dir "ddddocr[api] @ git+https://github.com/sml2h3/ddddocr.git@${DDDDOCR_COMMIT}" \
    && apt-get purge -y git \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

EXPOSE 8000

CMD ["python", "-m", "ddddocr", "api", "--host", "0.0.0.0", "--port", "8000"]