pkgname=libjxl
pkgver=0.11.1
pkgrel=1
pkgdesc='JPEG XL image format reference implementation'
arch=('x86_64')
url='https://jpeg.org/jpegxl/'
license=('BSD-3-Clause')
depends=(
    'brotli'
    'gcc-libs'
    'giflib'
    'glibc'
    'highway'
    'lcms2'
    'libjpeg-turbo'
    'libpng'
)
makedepends=(
    'cmake'
    'ninja'
)
source=(https://github.com/libjxl/libjxl/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1492dfef8dd6c3036446ac3b340005d92ab92f7d48ee3271b5dac1d36945d3d9)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_TESTING=OFF
        -D BUILD_SHARED_LIBS=ON
        -D JPEGXL_ENABLE_SKCMS=OFF
        -D JPEGXL_ENABLE_SJPEG=OFF
        -D JPEGXL_ENABLE_PLUGINS=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
