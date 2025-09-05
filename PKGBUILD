pkgname=libxaw
pkgver=1.0.16
pkgrel=1
pkgdesc="X11 Athena Widget library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'MIT-open-group'
    'X11'
    'HPND'
    'HPND-sell-variant'
    'SMLNJ'
    'NTP'
)
depends=(
    'glibc'
    'libx11'
    'libxext'
    'libxmu'
    'libxpm'
    'libxt'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXaw-${pkgver}.tar.xz)
sha256sums=(731d572b54c708f81e197a6afa8016918e2e06dfd3025e066ca642a5b8c39c8f)

build() {
    cd libXaw-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXaw-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXaw-${pkgver}

    make DESTDIR=${pkgdir} install
}
