pkgname=python-charset-normalizer
pkgver=3.4.3
pkgrel=1
pkgdesc="Encoding and language detection alternative to chardet"
arch=('x86_64')
url="https://github.com/Ousret/charset_normalizer"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/jawah/charset_normalizer/releases/download/${pkgver}/charset_normalizer-${pkgver}.tar.gz)
sha256sums=(6fce4b8500244f6fcb71465d4a4930d132ba9ab8e71a7859e6a5d59851068d14)

build() {
    cd  charset_normalizer-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd  charset_normalizer-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
