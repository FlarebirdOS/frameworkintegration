pkgname=frameworkintegration
pkgver=6.19.0
pkgrel=1
pkgdesc="Framework providing components to allow applications to integrate with a KDE Workspace"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'kcolorscheme'
    'kconfig'
    'ki18n'
    'kiconthemes'
    'knewstuff'
    'knotifications'
    'kwidgetsaddons'
    'noto-fonts'
    'qt6-qtbase'
)
makedepends=(
    'appstream-qt'
    'cmake'
    'extra-cmake-modules'
    'packagekit-qt'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(fb6bc12b342b66811bd52812448d8a67e1fe6e0d37f1c66c54168852147e59a4)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
