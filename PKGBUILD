pkgname=rav1e
pkgver=0.8.1
pkgrel=1
pkgdesc="An AV1 encoder focused on speed and safety"
arch=('x86_64')
url="https://github.com/xiph/rav1e/"
license=('BSD-2-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cargo-c'
    'git'
    'nasm'
    'rust'
)
source=(git+ssh://git@github.com/xiph/rav1e.git#tag=1fe82de02510767539e89b2ee6fa846920ae2686
    Cargo-rav1e-${pkgver}.lock::https://github.com/xiph/rav1e/releases/download/v${pkgver}/Cargo.lock)
sha256sums=(1f219fec47b4977ef2e74ca2a9b8289abccff7193965fcee5cd77a3b2b3f3437
    861482385bdef579e207bb371937dd49cb9ff47d9406c40660b760fa672d0589)

pkgver() {
    cd rav1e

    git describe --tags | sed 's/^v//'
}

prepare() {
    cd rav1e

    cp -f ${srcdir}/Cargo-rav1e-${pkgver}.lock Cargo.lock

    cargo fetch --locked --manifest-path Cargo.toml
}

build() {
    cd rav1e

    cargo build                 \
          --release             \
          --frozen              \
          --no-default-features \
          --features binaries,asm,threading,signal_support \
          --manifest-path Cargo.toml

    cargo cbuild                \
          --release             \
          --frozen              \
          --no-default-features \
          --features binaries,asm,threading,signal_support \
          --prefix=/usr         \
          --libdir=/usr/lib64   \
          --manifest-path Cargo.toml
}

package() {
    cd rav1e

    cargo install               \
          --frozen              \
          --no-default-features \
          --features binaries,asm,threading,signal_support \
          --offline             \
          --no-track            \
          --path .              \
          --root ${pkgdir}/usr

    cargo cinstall              \
          --release             \
          --frozen              \
          --no-default-features \
          --features binaries,asm,threading,signal_support \
          --prefix /usr         \
          --libdir=/usr/lib64   \
          --destdir ${pkgdir}
}
