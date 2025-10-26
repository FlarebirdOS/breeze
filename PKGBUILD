pkgname=breeze
pkgver=6.5.0
pkgrel=1
pkgdesc="Artwork, styles and assets for the Breeze visual style for the Plasma Desktop"
arch=('x86_64')
url="ttps://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'breeze-icons'
    'frameworkintegration'
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kdecoration'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kirigami'
    'kwidgetsaddons'
    'kwindowsystem'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtsvg'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(49af5bc271227028df70b22149fe6fcfb15b6d4b8e6f3eb329decde3ae4df369)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D BUILD_QT5=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
