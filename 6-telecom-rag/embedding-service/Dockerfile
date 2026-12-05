FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:0.6.14 /uv /usr/local/bin/uv

WORKDIR /app

# download and store the models (hugging face) \ line break
# UV_LINK_MODE tells uv not to download anything from scratch but copy it from the cache
# path allows us to find whatever commands we are going to run
ENV HF_HOME=/models \ 
    UV_LINK_MODE=copy \
    PATH="/app/.venv/bin:$PATH"


# download and package the model at build time even if we change anything dependencies etc the model not get download again since it is heavy
# install huggingface_hub as a system dependencies once download run after using python
RUN uv pip install --system huggingface_hub && \
    python -c "from huggingface_hub import snapshot_download; \
snapshot_download('sentence-transformers/all-MiniLM-L6-v2', \
ignore_patterns=['*.onnx', '*.h5', '*.ot', '*.msgpack', 'onnx/*', 'openvino/*'])"

COPY pyproject.toml uv.lock ./

# the first parameters will helps us cache all our dependencies it will mount in our file system not in container etc it is outside
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
