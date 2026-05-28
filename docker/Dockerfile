ARG FASTTREE_VERSION=2.2.0
ARG FASTTREE_TAG=v2.2.0
ARG FASTTREE_COMMIT=29c5e62fbcd93230ee325f9c6a17b81f00e3c72a
ARG FASTTREE_SOURCE_SHA256=db5f0d2d1e2b9099193a3a68a5c44f71166a870a7a4269398b9258b1e3478e12
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS build

ARG FASTTREE_VERSION
ARG FASTTREE_TAG
ARG FASTTREE_COMMIT
ARG FASTTREE_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        bash \
        build-essential \
        ca-certificates \
        curl \
        file \
        tar \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/fasttree

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/morgannprice/fasttree/archive/refs/tags/${FASTTREE_TAG}.tar.gz" \
      -o fasttree.tar.gz; \
    echo "${FASTTREE_SOURCE_SHA256}  fasttree.tar.gz" | sha256sum -c -; \
    mkdir -p src; \
    tar -xzf fasttree.tar.gz -C src --strip-components=1; \
    gcc -O3 -fopenmp-simd -funsafe-math-optimizations \
      -o FastTree src/FastTree.c -lm; \
    gcc -DOPENMP -O3 -fopenmp -fopenmp-simd -funsafe-math-optimizations \
      -o FastTreeMP src/FastTree.c -lm; \
    mkdir -p /opt/fasttree/bin /opt/fasttree/share/doc/fasttree /opt/fasttree/share/fasttree; \
    install -m 0755 FastTree /opt/fasttree/bin/FastTree; \
    install -m 0755 FastTreeMP /opt/fasttree/bin/FastTreeMP; \
    install -m 0755 src/CompareToBootstrap.pl /opt/fasttree/bin/CompareToBootstrap.pl; \
    install -m 0755 src/CompareTree.pl /opt/fasttree/bin/CompareTree.pl; \
    install -m 0755 src/GammaLogToPaup.pl /opt/fasttree/bin/GammaLogToPaup.pl; \
    install -m 0755 src/reroot.pl /opt/fasttree/bin/reroot.pl; \
    install -m 0644 src/MOTree.pm /opt/fasttree/bin/MOTree.pm; \
    cp -a src/LICENSE src/README.md src/ChangeLog.txt src/FastTree.c \
          src/index.html src/treecmp.html src/treecmp.txt src/splits.png \
          /opt/fasttree/share/doc/fasttree/; \
    cp -a src/wag.mat /opt/fasttree/share/fasttree/; \
    printf "%s\n" "${FASTTREE_VERSION}" > /opt/fasttree/share/doc/fasttree/VERSION; \
    { \
      printf "upstream_repo=https://github.com/morgannprice/fasttree\n"; \
      printf "upstream_tag=%s\n" "${FASTTREE_TAG}"; \
      printf "upstream_commit=%s\n" "${FASTTREE_COMMIT}"; \
      printf "source_url=https://github.com/morgannprice/fasttree/archive/refs/tags/%s.tar.gz\n" "${FASTTREE_TAG}"; \
      printf "source_sha256=%s\n" "${FASTTREE_SOURCE_SHA256}"; \
      printf "build_fasttree=gcc -O3 -fopenmp-simd -funsafe-math-optimizations -o FastTree FastTree.c -lm\n"; \
      printf "build_fasttreemp=gcc -DOPENMP -O3 -fopenmp -fopenmp-simd -funsafe-math-optimizations -o FastTreeMP FastTree.c -lm\n"; \
    } > /opt/fasttree/share/doc/fasttree/source.txt; \
    /opt/fasttree/bin/FastTree -help 2>&1 | grep -F "FastTree ${FASTTREE_VERSION} Double precision:" >/dev/null; \
    OMP_NUM_THREADS=2 /opt/fasttree/bin/FastTreeMP -help 2>&1 | grep -F "FastTree ${FASTTREE_VERSION} Double precision, OpenMP (" >/dev/null; \
    file /opt/fasttree/bin/FastTree | grep -F "executable" >/dev/null; \
    file /opt/fasttree/bin/FastTreeMP | grep -F "executable" >/dev/null

FROM debian:12-slim

ARG FASTTREE_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive
ENV PATH=/opt/fasttree/bin:${PATH}
ENV FASTTREE_HOME=/opt/fasttree

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        grep \
        libgomp1 \
        perl \
        sed \
    ; \
    rm -rf /var/lib/apt/lists/*

COPY --from=build /opt/fasttree /opt/fasttree

RUN set -eux; \
    ln -s /opt/fasttree/bin/FastTree /usr/local/bin/FastTree; \
    ln -s /opt/fasttree/bin/FastTreeMP /usr/local/bin/FastTreeMP; \
    ln -s /opt/fasttree/bin/FastTree /usr/local/bin/fasttree; \
    ln -s /opt/fasttree/bin/FastTreeMP /usr/local/bin/fasttreeMP; \
    ln -s /opt/fasttree/bin/CompareToBootstrap.pl /usr/local/bin/CompareToBootstrap.pl; \
    ln -s /opt/fasttree/bin/CompareTree.pl /usr/local/bin/CompareTree.pl; \
    ln -s /opt/fasttree/bin/GammaLogToPaup.pl /usr/local/bin/GammaLogToPaup.pl; \
    ln -s /opt/fasttree/bin/reroot.pl /usr/local/bin/reroot.pl; \
    FastTree -help 2>&1 | grep -F "FastTree ${FASTTREE_VERSION} Double precision:" >/dev/null; \
    OMP_NUM_THREADS=2 FastTreeMP -help 2>&1 | grep -F "FastTree ${FASTTREE_VERSION} Double precision, OpenMP (" >/dev/null; \
    fasttree -help 2>&1 | grep -F "FastTree ${FASTTREE_VERSION} Double precision:" >/dev/null; \
    ldd "$(command -v FastTree)" >/tmp/taf-fasttree-ldd.txt; \
    ldd "$(command -v FastTreeMP)" >>/tmp/taf-fasttree-ldd.txt; \
    ! grep -F "not found" /tmp/taf-fasttree-ldd.txt >/dev/null; \
    tmp=/tmp/taf-fasttree-runtime-check; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    printf '%s\n' \
      '>s1' 'MKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQ' \
      '>s2' 'MKTAYIAKQRQISFVKSYFSRQLEERLGLIEVQ' \
      '>s3' 'MKTAYIAKQRQISFIKSHFSRQLDERLGLIEVQ' \
      '>s4' 'MKTAYIAKQRQISFVKAHFSRQLEERLGLIEVQ' \
      > protein.fa; \
    FastTree -quiet -nosupport protein.fa > protein.nwk 2> protein.log; \
    test -s protein.nwk; \
    grep -F "s1:" protein.nwk >/dev/null; \
    reroot.pl -midpoint < protein.nwk > rooted.nwk; \
    test -s rooted.nwk; \
    FastTree -quiet -gamma -log gamma.log protein.fa > gamma.nwk 2> gamma.stderr; \
    test -s gamma.log; \
    GammaLogToPaup.pl gamma.log > paup.tsv; \
    grep -F "Tree" paup.tsv >/dev/null; \
    CompareTree.pl -tree protein.nwk -versus protein.nwk > compare.tsv; \
    grep -F "Len1" compare.tsv >/dev/null; \
    CompareToBootstrap.pl -tree protein.nwk -boot protein.nwk > boot.nwk; \
    test -s boot.nwk; \
    FastTree -quiet -nosupport -trans /opt/fasttree/share/fasttree/wag.mat protein.fa > trans.nwk 2> trans.log; \
    test -s trans.nwk; \
    printf '%s\n' \
      '>s1' 'ACGTACGTACGTACGTACGTACGT' \
      '>s2' 'ACGTACGTACGTTCGTACGTACGT' \
      '>s3' 'ACGTACGTTCGTACGTACGTACGT' \
      '>s4' 'ACGTTCGTACGTACGTACGTACGT' \
      > dna.fa; \
    OMP_NUM_THREADS=2 FastTreeMP -quiet -nt -gtr -nosupport dna.fa > dna.nwk 2> dna.log; \
    test -s dna.nwk; \
    FastTree -quiet -nt -makematrix dna.fa > dna.dist 2> matrix.log; \
    test -s dna.dist; \
    cd /root; \
    rm -rf "$tmp" /tmp/taf-fasttree-ldd.txt

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=fasttree
