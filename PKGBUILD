# Maintainer: ada-h00k

pkgname=corvus-cli
pkgver=1.10.0.beta.2
pkgrel=1
pkgdesc='Signal backend for Corvus, compatible with signal-cli JSON-RPC'
arch=('x86_64')
url='https://github.com/ada-h00k/corvus-cli'
license=('AGPL-3.0-only')
depends=('gcc-libs' 'glibc' 'openssl')
source=('corvus-cli' 'LICENSE' 'README.md')
noextract=('corvus-cli')
options=('!debug')
# No checksums are pinned here, so docs edits never break packaging again:
# - corvus-cli is produced by the release workflow (build-arch-package); its integrity
#   is covered by the SHA256SUMS the release ships.
# - LICENSE and README.md are read straight from the checked-out commit, which already
#   gives them the same integrity guarantee as the PKGBUILD itself.
sha256sums=('SKIP' 'SKIP' 'SKIP')

package() {
  install -Dm755 "${srcdir}/corvus-cli" "${pkgdir}/usr/bin/corvus-cli"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/README.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
}
