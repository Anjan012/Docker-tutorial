### Stage BUILDER
FROM python:3.12-slim AS builder

WORKDIR /app

COPY requirements.txt .
# below code prefex ensure all my dependencies are in a specific folder
RUN pip install --prefix=/install --no-cache-dir -r requirements.txt

COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt

COPY . .

# using the pythin verstion that we have install in /install path (ensuring all the runtime dependencies are available)
RUN PYTHONPATH=/install/lib/python3.12/site-packages pytest test_main.py -v

### Stage RUNTIME----------------
    # everytime we are starting the new stage we have to start with the new base iamge
FROM python:3.12-slim AS runtime

WORKDIR /app

# copy /install and adding in /usr/local
COPY --from=builder /install /usr/local

COPY main.py .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# Docker runs in isolation it has its own network, localhost and port until you don't map the port we are unable to access it