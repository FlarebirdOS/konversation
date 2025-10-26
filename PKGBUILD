pkgname=konversation
pkgver=25.08.2
pkgrel=1
pkgdesc="A user-friendly and fully-featured IRC client"
arch=('x86_64')
url="https://apps.kde.org/konversation"
license=('GPL-2.0-or-later')
groups=('kde-applications' 'kde-network')
depends=(
    'bash'
    'gcc-libs'
    'glibc'
    'karchive'
    'kbookmarks'
    'kcodecs'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kglobalaccel'
    'ki18n'
    'kidletime'
    'kio'
    'kitemviews'
    'knewstuff'
    'knotifications'
    'knotifyconfig'
    'kparts'
    'kstatusnotifieritem'
    'ktextwidgets'
    'kwallet'
    'kwidgetsaddons'
    'kwindowsystem'
    'kxmlgui'
    'perl'
    'qca'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtmultimedia'
    'qt6-qttools'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(4a0e63d707bd39ff6ea915d754cbca2af11ca8d6a93bb6ad106ac56e22b4f3a9)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
