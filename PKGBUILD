pkgname=megasync-bin
pkgver=7.0.1.0
pkgrel=1
pkgdesc='MEGAsync with theme-native tray icons (Papirus/Tela support)'
arch=('x86_64')
url='https://github.com/nnfewl/MEGAsync'
license=('custom')
provides=("megasync=$pkgver")
conflicts=('megasync'
           'megatools')
depends=('crypto++'
         'curl'
         'glibc'
         'libgcc'
         'hicolor-icon-theme'
         'icu'
         'libmediainfo'
         'libsodium'
         'libstdc++'
         'libuv'
         'libxcb'
         'libzen'
         'openssl'
         'sqlite'
         'zlib')
if (( ${pkgver%%.*} >= 7 )); then
    depends+=('qt6-base' 'qt6-declarative' 'qt6-scxml' 'qt6-svg')
else
    depends+=('qt5-base' 'qt5-declarative' 'qt5-graphicaleffects'
              'qt5-quickcontrols' 'qt5-quickcontrols2' 'qt5-svg' 'qt5-x11extras')
fi
optdepends=('xdg-desktop-portal: follow the desktop color scheme (using dbus)'
            'glib2: follow the desktop color scheme (using gsettings)')
source=("https://github.com/nnfewl/MEGAsync/releases/download/linux-v${pkgver}/megasync-${pkgver}-arch.tar.zst")
sha256sums=('SKIP')
options=(!debug)

package() {
    cp -a "$srcdir/usr" "$pkgdir/"
}
