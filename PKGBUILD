pkgname=(
    volume_key
    python-volume_key
)
pkgbase=volume_key
pkgver=0.3.12
pkgrel=1
pkgdesc="A library for manipulating storage volume encryption keys and storing them separately from volumes to handle forgotten passphrases"
arch=('x86_64')
url="https://pagure.io/volume_key"
license=('GPL-2.0-only')
makedepends=(
    'cryptsetup'
    'glib2'
    'glibc'
    'gpgme'
    'nspr'
    'nss'
    'python'
    'python-setuptools'
    'swig'
    'util-linux-libs'
)
source=(https://releases.pagure.org/volume_key/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(6ca3748fc1dad22c450bbf6601d4e706cb11c5e662d11bb4aeb473a9cd77309b)

prepare() {
    cd ${pkgbase}-${pkgver}

    autoreconf -fiv

    find . -name ".pyc" -delete
}

build() {
    cd ${pkgbase}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    export CFLAGS+=" $(python3-config --includes)"

    ./configure "${configure_args[@]}"

    make
}

package_volume_key() {
    depends=(
        'cryptsetup'
        'glib2'
        'glibc'
        'gpgme'
        'nspr'
        'nss'
        'util-linux-libs'
    )

    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} install

    _pick python-${pkgbase} ${pkgdir}/usr/lib64/python*
}

package_python-volume_key() {
    pkgdesc+=" - Python bindings"
    depends=(
        'glib2'
        'glibc'
        'nss'
        'python'
        "volume_key=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}
