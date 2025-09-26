pkgname=opencl-headers
pkgver=2025.07.22
pkgrel=1
pkgdesc="OpenCL (Open Computing Language) header files"
arch=('x86_64')
url="https://www.khronos.org/registry/cl"
license=('Apache-2.0')
makedepends=(
    'cmake'
    'python'
)
source=(https://github.com/KhronosGroup/OpenCL-Headers/archive/v${pkgver}/OpenCL-Headers-${pkgver}.tar.gz)
sha256sums=(98f0a3ea26b4aec051e533cb1750db2998ab8e82eda97269ed6efe66ec94a240)

build() {
    cd OpenCL-Headers-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd OpenCL-Headers-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
