# syntax=docker/dockerfile:1.6
FROM spark:3.5.0-scala2.12-java17-python3-ubuntu

USER root

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PATH="/opt/spark/bin:${PATH}"

WORKDIR /opt/spark

COPY requirements.txt .
RUN python3 -m pip install -r requirements.txt

COPY conf/ /opt/spark/conf/
COPY jobs/ /opt/spark/jobs/

# Pre-create the checkpoint dir so the streaming sink can write without root perms.
RUN install -d -o spark -g spark /home/spark /opt/spark/checkpoints

USER spark

CMD ["bash", "-c", "echo 'spark image ready — call with spark-submit'"]
