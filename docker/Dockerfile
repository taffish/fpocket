# The base digest fixes the image, not live Debian APT package versions below.
# For repository/TLS failures, check Debian status and indexes first. Package
# inventories record this build, not a dependency lock or offline restore promise.
FROM debian:12-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e AS builder
ARG TARGETARCH
ARG FPOCKET_VERSION=4.2.4
ARG FPOCKET_SHA256=c9bae58627319b2c4c3e2550158c7e9b010095ce7caffe9b1047ef267afd7433
ENV DEBIAN_FRONTEND=noninteractive
RUN test "$TARGETARCH" = amd64 && apt-get -o Acquire::Retries=5 update && \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
    ca-certificates curl gcc g++ libc6-dev libnetcdf-dev make patch python3 && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /build
# This versioned GitHub archive is SHA-pinned, but may become unavailable.
# Separate network/404/truncation from changed bytes; restore only a trusted copy
# matching FPOCKET_SHA256. New source/base/packages require identity, architecture,
# dependency and license review, then rebuild and backend tests. Never bypass
# TLS/checksums or replace hashes blindly; released identities need a successor.
RUN curl --retry 5 --retry-all-errors --connect-timeout 30 -fL \
      "https://github.com/Discngine/fpocket/archive/refs/tags/${FPOCKET_VERSION}.tar.gz" -o source.tar.gz && \
    echo "${FPOCKET_SHA256}  source.tar.gz" | sha256sum -c - && \
    mkdir source && tar -xzf source.tar.gz -C source --strip-components=1
COPY --chmod=644 docker/patches/0001-path-output-io.patch /build/io.patch
COPY --chmod=644 docker/licenses/molfile-UIUC.txt /build/molfile-UIUC.txt
WORKDIR /build/source
RUN patch --batch --fuzz=0 -p1 < /build/io.patch && \
    mkdir -p /opt/fpocket/share/source /opt/fpocket/share/licenses/fpocket && \
    tar -czf /opt/fpocket/share/source/fpocket-4.2.4-patched-build-source.tar.gz \
      src headers scripts makefile LICENSE QHULL_COPYING.txt plugins/include plugins/LINUXAMD64 && \
    cp /build/io.patch /opt/fpocket/share/source/0001-path-output-io.patch && \
    make ARCH=LINUXAMD64 && make ARCH=LINUXAMD64 install
RUN set -eu; \
    mkdir -p /opt/fpocket/share/doc/fpocket /opt/fpocket/share/scripts /opt/fpocket/share/testdata/mdpocket; \
    cp README.md doc/GETTINGSTARTED.md doc/INSTALLATION.md doc/INTRODUCTION.md doc/MANUAL.md /opt/fpocket/share/doc/fpocket/; \
    cp LICENSE QHULL_COPYING.txt /opt/fpocket/share/licenses/fpocket/; \
    cp src/qhull/COPYING.txt /opt/fpocket/share/licenses/fpocket/Qhull-COPYING.txt; \
    cp src/sort.c /opt/fpocket/share/licenses/fpocket/sort.c-notice; \
    cp /usr/share/common-licenses/GPL-3 /opt/fpocket/share/licenses/fpocket/GPL-3; \
    cp /build/molfile-UIUC.txt /opt/fpocket/share/licenses/fpocket/; \
    cp scripts/createMDPocketInputFile.py scripts/extractISOPdb.py /opt/fpocket/share/scripts/; \
    cp data/sample/1UYD.pdb data/sample/1UYD.cif data/sample/7z9t.cif data/sample/3LKF.pdb data/sample/1ATP.pdb data/sample/7TAA.pdb /opt/fpocket/share/testdata/; \
    cp data/sample/mdpocket/input.txt /opt/fpocket/share/testdata/mdpocket/; \
    while IFS= read -r sample; do cp "data/sample/mdpocket/$sample" /opt/fpocket/share/testdata/mdpocket/; done < data/sample/mdpocket/input.txt; \
    printf '%s\n' "fpocket ${FPOCKET_VERSION}" \
      "source=https://github.com/Discngine/fpocket/archive/refs/tags/${FPOCKET_VERSION}.tar.gz" \
      "sha256=${FPOCKET_SHA256}" "upstream_commit=467d058534cea9f12edde309648d6c4018573ab1" \
      'build_arch=LINUXAMD64' 'downstream_patch=0001-path-output-io.patch' > /opt/fpocket/share/doc/fpocket/source.txt; \
    find /opt/fpocket -type d -exec chmod 0755 {} +; \
    find /opt/fpocket -type f -exec chmod 0644 {} +

FROM debian:12-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e
ENV DEBIAN_FRONTEND=noninteractive
# Runtime APT is also live; the same repository/revalidation boundary above applies.
RUN apt-get -o Acquire::Retries=5 update && \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
      bash ca-certificates grep libc-bin libnetcdf19 libstdc++6 python3 python3-numpy sed && \
    rm -rf /var/lib/apt/lists/*
COPY --from=builder --chmod=755 /usr/local/bin/fpocket /usr/local/bin/mdpocket /usr/local/bin/dpocket /usr/local/bin/tpocket /usr/local/bin/
COPY --from=builder /opt/fpocket /opt/fpocket
COPY --chmod=755 docker/python-helper /usr/local/bin/createMDPocketInputFile.py
COPY --chmod=755 docker/python-helper /usr/local/bin/extractISOPdb.py
COPY --chmod=755 docker/fpocket-smoke /usr/local/bin/fpocket-smoke
ENV TAFFISH_ENV=TAFFISH TAFFISH_NAME=fpocket PYTHONDONTWRITEBYTECODE=1
WORKDIR /tmp
RUN set -eu; \
    sha256sum /usr/local/bin/fpocket /usr/local/bin/mdpocket /usr/local/bin/dpocket /usr/local/bin/tpocket \
      /opt/fpocket/share/scripts/*.py /opt/fpocket/share/source/* > /opt/fpocket/share/doc/fpocket/installed.sha256; \
    chmod 0644 /opt/fpocket/share/doc/fpocket/installed.sha256; \
    fpocket-smoke identity; fpocket-smoke dependencies; fpocket-smoke pdb
