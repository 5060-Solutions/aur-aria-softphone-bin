# Maintainer: 5060 Solutions <support@5060solutions.com>
pkgname=aria-softphone-bin
_debname=Aria
pkgver=0.8.5
pkgrel=1
pkgdesc="Aria, a modern SIP softphone for desktop (binary release, free for non-commercial use)"
arch=('x86_64')
url="https://aria-softphone.com"
license=('LicenseRef-Proprietary')
depends=('webkit2gtk-4.1' 'gtk3' 'libayatana-appindicator')
provides=('aria-softphone')
conflicts=('aria-softphone')
options=('!strip' '!debug')
source=("${_debname}_${pkgver}_amd64.deb::https://github.com/5060-Solutions/aria/releases/download/v${pkgver}/${_debname}_${pkgver}_amd64.deb"
        "LICENSE-${pkgver}::https://raw.githubusercontent.com/5060-Solutions/aria/v${pkgver}/LICENSE")
noextract=("${_debname}_${pkgver}_amd64.deb")
sha256sums=('cb23570b70b7f147145f1b5fc3dc430ec4ac0320514e0013aa8be30ec600ab5e'
            'dad23086dcb3eecd77f980df5997250a1074ca985f2bb56c2043bbb143a7fed5')

package() {
  # A .deb is an ar archive containing data.tar.*; bsdtar reads both layers.
  bsdtar -xOf "${srcdir}/${_debname}_${pkgver}_amd64.deb" 'data.tar.*' | bsdtar -xf - -C "${pkgdir}"
  install -Dm644 "${srcdir}/LICENSE-${pkgver}" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
