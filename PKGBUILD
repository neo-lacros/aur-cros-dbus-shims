# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgbase=cros-dbus-shims
pkgname=(
  'cros-shim-pipewire-cras'
  'cros-shim-networkmanager'
  'cros-shim-upower'
  'cros-shim-logind'
  'cros-shim-udisks2'
  'cros-shim-timedate'
  'cros-shim-spaced'
)
pkgver=0.1.0
pkgrel=1
pkgdesc='FreeDesktop to ChromeOS D-Bus bridge suite for Ash'
arch=('x86_64')
url='https://github.com/neo-lacros/cros-dbus-shims'
license=('BSD-3-Clause')
depends=('dbus' 'systemd-libs')
makedepends=('gcc' 'git' 'pkgconf')
source=(
  'LICENSE'
  'cros-dbus-shims::git+https://github.com/neo-lacros/cros-dbus-shims.git#tag=v${pkgver}'
)
sha256sums=('SKIP' 'SKIP')

prepare() {
  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  cp -a "${srcdir}/cros-dbus-shims/." "${srcdir}/work/"
}

build() {
  cd "${srcdir}/work"
  g++ -std=c++17 ${CXXFLAGS:-} cros-dbus-shimd.cpp \
    $(pkg-config --cflags --libs dbus-1) ${LDFLAGS:-} \
    -o cros-dbus-shimd
}

check() {
  cd "${srcdir}/work"
  ./cros-dbus-shimd --self-test
}

package_cros-shim-pipewire-cras() {
  pkgdesc='FreeDesktop PipeWire/WirePlumber to ChromeOS org.chromium.cras D-Bus shim'
  provides=('cros-dbus-provider-audio')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-pipewire-cras"
  install -Dm644 "${srcdir}/work/cros-shim-pipewire-cras.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-pipewire-cras.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.cras.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-networkmanager() {
  pkgdesc='FreeDesktop NetworkManager to ChromeOS Shill/Flimflam D-Bus shim'
  provides=('cros-dbus-provider-network')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-networkmanager"
  install -Dm644 "${srcdir}/work/cros-shim-networkmanager.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-networkmanager.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.networkmanager.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-upower() {
  pkgdesc='FreeDesktop UPower/logind to ChromeOS org.chromium.PowerManager D-Bus shim'
  provides=('cros-dbus-provider-power')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-upower"
  install -Dm644 "${srcdir}/work/cros-shim-upower.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-upower.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.upower.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-logind() {
  pkgdesc='FreeDesktop systemd-logind to ChromeOS org.chromium.SessionManager D-Bus shim'
  provides=('cros-dbus-provider-session')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-logind"
  install -Dm644 "${srcdir}/work/cros-shim-logind.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-logind.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.logind.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-udisks2() {
  pkgdesc='FreeDesktop UDisks2 to ChromeOS org.chromium.CrosDisks D-Bus shim'
  provides=('cros-dbus-provider-disks')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-udisks2"
  install -Dm644 "${srcdir}/work/cros-shim-udisks2.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-udisks2.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.udisks2.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-timedate() {
  pkgdesc='FreeDesktop systemd-timedated to ChromeOS org.torproject.tlsdate D-Bus shim'
  provides=('cros-dbus-provider-timedate')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-timedate"
  install -Dm644 "${srcdir}/work/cros-shim-timedate.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-timedate.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.timedate.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

package_cros-shim-spaced() {
  pkgdesc='POSIX statvfs to ChromeOS org.chromium.Spaced D-Bus shim'
  provides=('cros-dbus-provider-spaced')
  install -Dm755 "${srcdir}/work/cros-dbus-shimd" "${pkgdir}/usr/bin/cros-shim-spaced"
  install -Dm644 "${srcdir}/work/cros-shim-spaced.service" "${pkgdir}/usr/lib/systemd/system/cros-shim-spaced.service"
  install -Dm644 "${srcdir}/work/org.chromium.CrosDbusShims.conf" "${pkgdir}/usr/share/dbus-1/system.d/org.chromium.CrosDbusShim.spaced.conf"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
