FROM python:3.12.3-slim AS builder

WORKDIR /build

COPY requirements.txt .

RUN pip install --upgrade pip \
    && pip install --no-cache-dir \
    --target=/python \
    -r requirements.txt 

COPY . . 

FROM gcr.io/distroless/python3-debian12 AS starter

WORKDIR /app

COPY --from=builder --chown=nonroot:nonroot /build/src .
COPY --from=builder /python /python

ENV PYTHONPATH=/python
ENV PORT=5000

EXPOSE 5000

USER nonroot:nonroot

CMD ["app.py"]