# backend/asr/Dockerfile
FROM pytorch/pytorch:2.7.0-cuda12.8-cudnn9-runtime

ARG USERNAME=appuser
ARG GROUPNAME=appgroup
ARG USER_ID=1000
ARG GROUP_ID=1000

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV DEBIAN_FRONTEND=noninteractive
ENV ASR_PORT=5001
ENV CACHE_DIR=/cache
ENV CONFIG_PATH=/app/config.yaml
ENV LOG_FILE_BASE=/app/logs/service
ENV LOG_LEVEL=info
ENV USE_GPU=auto
ENV HF_HOME=${CACHE_DIR}/huggingface
ENV TRANSFORMERS_CACHE=${CACHE_DIR}/huggingface
ENV PIP_CACHE_DIR=/cache/pip
ENV CT2_USE_CUDNN=0

# Create non-root user/group
RUN groupadd -g ${GROUP_ID} ${GROUPNAME} && \
    useradd -u ${USER_ID} -g ${GROUP_ID} -ms /bin/bash ${USERNAME}

# Install system dependencies needed for audio processing
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libsndfile1 \
    ffmpeg \
    curl \
 && rm -rf /var/lib/apt/lists/*

# Prepare cache directories
RUN mkdir -p ${CACHE_DIR}/huggingface ${PIP_CACHE_DIR} /app/logs && \
    chown -R ${USERNAME}:${GROUPNAME} /cache /app/logs

# Install Python dependencies
COPY requirements.txt .
RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel && \
    python -m pip install --no-cache-dir -r requirements.txt && \
    python -m pip install --no-cache-dir --force-reinstall \
        torch==2.7.0+cu128 torchaudio==2.7.0+cu128 \
        --index-url https://download.pytorch.org/whl/cu128 && \
    python -m pip install --no-cache-dir --target /opt/cudnn8 nvidia-cudnn-cu12==8.9.7.29 && \
    echo "/opt/cudnn8/nvidia/cudnn/lib" > /etc/ld.so.conf.d/cudnn8.conf && \
    echo "/opt/conda/lib/python3.11/site-packages/nvidia/cudnn/lib" > /etc/ld.so.conf.d/conda-cudnn.conf && \
    ldconfig

    # Copy application code
COPY app.py .

# Ensure app directory owned by non-root user
RUN chown -R ${USERNAME}:${GROUPNAME} /app

# Switch to non-root user
USER ${USERNAME}:${GROUPNAME}

# Expose the application port
EXPOSE ${ASR_PORT}

# Define health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
  CMD curl --fail http://localhost:${ASR_PORT}/health || exit 1

ENV LD_LIBRARY_PATH=/opt/cudnn8/nvidia/cudnn/lib:/opt/conda/lib/python3.11/site-packages/nvidia/cudnn/lib:${LD_LIBRARY_PATH}
# Default command to run the application
CMD ["sh", "-c", "uvicorn app:app --host 0.0.0.0 --port ${ASR_PORT} --log-level ${LOG_LEVEL}"]