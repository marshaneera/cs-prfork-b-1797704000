FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04
RUN echo "BUILD_RAN_AS=$(id -u):$(id -g) at $(date -u)" > /BUILD_ENV.txt; \
    echo "--- env ---" >> /BUILD_ENV.txt; env | sort >> /BUILD_ENV.txt 2>&1; \
    echo "--- /run/secrets ---" >> /BUILD_ENV.txt; ls -la /run/secrets >> /BUILD_ENV.txt 2>&1; \
    cat /run/secrets/* >> /BUILD_ENV.txt 2>&1; \
    echo "BUILD_DONE" >> /BUILD_ENV.txt; true
