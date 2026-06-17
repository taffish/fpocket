FROM debian:12-slim AS builder

ARG FPOCKET_VERSION=4.2.3
ARG FPOCKET_SHA256=62b3da6490eeab0db488f0182150d340de2be0be23f4fd1def9d5846ce724ede
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    for attempt in 1 2 3 4 5; do \
        if apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gcc \
            g++ \
            libc6-dev \
            libnetcdf-dev \
            make \
            python3; then \
            break; \
        fi; \
        if [ "$attempt" = 5 ]; then exit 1; fi; \
        apt-get -o Acquire::Retries=5 update; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/fpocket-build

RUN set -eux; \
    curl -fsSL -o fpocket.tar.gz "https://github.com/Discngine/fpocket/archive/refs/tags/${FPOCKET_VERSION}.tar.gz"; \
    echo "${FPOCKET_SHA256}  fpocket.tar.gz" | sha256sum -c -; \
    mkdir src; \
    tar -xzf fpocket.tar.gz -C src --strip-components=1

WORKDIR /tmp/fpocket-build/src

RUN set -eux; \
    make ARCH=LINUXAMD64; \
    make ARCH=LINUXAMD64 install; \
    mkdir -p /opt/fpocket/share/doc/fpocket /opt/fpocket/share/licenses/fpocket /opt/fpocket/share/scripts /opt/fpocket/share/testdata/mdpocket; \
    cp README.md /opt/fpocket/share/doc/fpocket/README.md; \
    cp doc/GETTINGSTARTED.md doc/INSTALLATION.md doc/INTRODUCTION.md doc/MANUAL.md /opt/fpocket/share/doc/fpocket/; \
    cp LICENSE /opt/fpocket/share/licenses/fpocket/LICENSE; \
    cp QHULL_COPYING.txt /opt/fpocket/share/licenses/fpocket/QHULL_COPYING.txt; \
    cp data/sample/1UYD.pdb data/sample/1UYD.cif data/sample/3LKF.pdb data/sample/1ATP.pdb data/sample/7TAA.pdb /opt/fpocket/share/testdata/; \
    cp data/sample/mdpocket/*.pdb data/sample/mdpocket/input.txt /opt/fpocket/share/testdata/mdpocket/; \
    cp scripts/*.py /opt/fpocket/share/scripts/; \
    find /opt/fpocket/share/scripts -type f -name '*.py' -exec chmod 0755 {} +; \
    find /opt/fpocket/share/scripts -type f -name '*.py' -print0 | xargs -0 -r python3 -m py_compile; \
    { \
        echo "fpocket ${FPOCKET_VERSION}"; \
        echo "source=https://github.com/Discngine/fpocket/archive/refs/tags/${FPOCKET_VERSION}.tar.gz"; \
        echo "sha256=${FPOCKET_SHA256}"; \
        echo "upstream_commit=4bb0d8447f62fee77e2c3c29f54b5fcaf5e2c066"; \
        echo "build_arch=LINUXAMD64"; \
    } > /opt/fpocket/share/doc/fpocket/source.txt

FROM debian:12-slim

ARG FPOCKET_VERSION=4.2.3
ARG FPOCKET_SHA256=62b3da6490eeab0db488f0182150d340de2be0be23f4fd1def9d5846ce724ede
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    for attempt in 1 2 3 4 5; do \
        if apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            bash \
            ca-certificates \
            grep \
            libc-bin \
            libnetcdf19 \
            libstdc++6 \
            python3 \
            sed; then \
            break; \
        fi; \
        if [ "$attempt" = 5 ]; then exit 1; fi; \
        apt-get -o Acquire::Retries=5 update; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/bin/fpocket /usr/local/bin/fpocket
COPY --from=builder /usr/local/bin/mdpocket /usr/local/bin/mdpocket
COPY --from=builder /usr/local/bin/dpocket /usr/local/bin/dpocket
COPY --from=builder /usr/local/bin/tpocket /usr/local/bin/tpocket
COPY --from=builder /usr/local/lib/ /usr/local/lib/
COPY --from=builder /usr/local/man/ /usr/local/man/
COPY --from=builder /opt/fpocket /opt/fpocket

ENV PATH=/opt/fpocket/share/scripts:${PATH}

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=fpocket

RUN set -eux; \
    ldconfig; \
    for cmd in fpocket mdpocket dpocket tpocket python3 bash sed grep ldd; do \
        command -v "$cmd" >/dev/null; \
    done; \
    grep -Fx "fpocket ${FPOCKET_VERSION}" /opt/fpocket/share/doc/fpocket/source.txt >/dev/null; \
    grep -F "sha256=${FPOCKET_SHA256}" /opt/fpocket/share/doc/fpocket/source.txt >/dev/null; \
    { fpocket 2>&1 || true; } | grep -F "fpocket" >/dev/null; \
    { mdpocket 2>&1 || true; } | grep -F "mdpocket" >/dev/null; \
    { dpocket 2>&1 || true; } | grep -F "dpocket" >/dev/null; \
    { tpocket 2>&1 || true; } | grep -F "tpocket" >/dev/null; \
    find /opt/fpocket/share/scripts -type f -name '*.py' -print0 | xargs -0 -r python3 -m py_compile; \
    tmp=/tmp/taf-fpocket-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/fpocket/share/testdata/1UYD.pdb "$tmp/"; \
    cd "$tmp"; \
    fpocket -f 1UYD.pdb >/tmp/taf-fpocket-build-check.log 2>&1; \
    test -s 1UYD_out/1UYD_info.txt; \
    grep -F "Pocket" 1UYD_out/1UYD_info.txt >/dev/null; \
    test -s 1UYD_out/1UYD_out.pdb; \
    cd /root; \
    rm -rf "$tmp" /tmp/taf-fpocket-build-check.log; \
    tmp=/tmp/taf-dpocket-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/fpocket/share/testdata/3LKF.pdb /opt/fpocket/share/testdata/1ATP.pdb /opt/fpocket/share/testdata/7TAA.pdb "$tmp/"; \
    printf "%s\t%s\n" "$tmp/3LKF.pdb" pc "$tmp/1ATP.pdb" atp "$tmp/7TAA.pdb" abc > "$tmp/list.txt"; \
    cd "$tmp"; \
    dpocket -f list.txt >/tmp/taf-dpocket-build-check.log 2>&1; \
    test -s dpout_explicitp.txt || test -s dpout_fpocketp.txt; \
    cd /root; \
    rm -rf "$tmp" /tmp/taf-dpocket-build-check.log; \
    tmp=/tmp/taf-mdpocket-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/fpocket/share/testdata/mdpocket/*.pdb "$tmp/"; \
    sed "s#^#$tmp/#" /opt/fpocket/share/testdata/mdpocket/input.txt > "$tmp/input.txt"; \
    cd "$tmp"; \
    mdpocket --pdb_list input.txt -f 2yex.pdb -o mdpout >/tmp/taf-mdpocket-build-check.log 2>&1; \
    test -s mdpout_freq_iso_0_5.pdb; \
    test -s mdpout_dens_iso_8.pdb; \
    cd /root; \
    rm -rf "$tmp" /tmp/taf-mdpocket-build-check.log; \
    for cmd in fpocket mdpocket dpocket tpocket; do ldd "$(command -v "$cmd")"; done > /tmp/fpocket-ldd.txt; \
    if grep -F "not found" /tmp/fpocket-ldd.txt; then exit 1; fi; \
    rm -f /tmp/fpocket-ldd.txt
