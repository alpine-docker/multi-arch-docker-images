FROM alpine

# Defaults to the latest stable release; set e.g. v1.36.8 to rebuild an older series.
ARG KUBECTL_VERSION

RUN apk upgrade --no-cache && \
    apk add --no-cache curl

# Install kubectl
RUN ARCH=$(uname -m) && \
    case $ARCH in \
        x86_64) ARCH=amd64 ;; \
        aarch64) ARCH=arm64 ;; \
        armv7l) ARCH=arm ;; \
        s390x) ARCH=s390x ;; \
        ppc64le) ARCH=ppc64le ;; \
        *) echo "Unsupported architecture: $ARCH" && exit 1 ;; \
    esac && \
    KUBECTL_VERSION=${KUBECTL_VERSION:-$(curl -fsSL https://dl.k8s.io/release/stable.txt)} && \
    KUBECTL_VERSION=v${KUBECTL_VERSION#v} && \
    curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl" && \
    curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl.sha256" && \
    echo "$(cat kubectl.sha256)  kubectl" | sha256sum -c - && \
    rm kubectl.sha256 && \
    chmod +x kubectl && \
    mv kubectl /usr/local/bin/

ENTRYPOINT ["/usr/local/bin/kubectl"]
CMD ["--help"]
