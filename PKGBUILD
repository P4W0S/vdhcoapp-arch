# Maintainer: P4W0S <arthur@p4w0s.dev>
pkgname=vdhcoapp-bin
pkgver=2.0.20
pkgrel=1
pkgdesc="Companion application for the Video DownloadHelper browser add-on (prebuilt upstream binary, with builtin ffmpeg)"
arch=('x86_64')
url="https://github.com/aclap-dev/vdhcoapp"
license=('GPL2')
provides=('vdhcoapp')
conflicts=('vdhcoapp' 'vdhcoapp-bin-noffmpeg')
options=('!strip')
makedepends=('binutils' 'libarchive')
install=vdhcoapp-bin.install
source=("https://github.com/aclap-dev/vdhcoapp/releases/download/v${pkgver}/vdhcoapp-linux-x86_64.deb")
sha256sums=('312423d4ad54bf8bf391efa3669a4aafa7c98d9aaf1fe4af3d5b5014c28f4730')

package() {
    ar x "${srcdir}/vdhcoapp-linux-x86_64.deb"
    bsdtar -xf data.tar.xz -C "${srcdir}"

    install -dm755 "${pkgdir}/opt/vdhcoapp"
    cp -a "${srcdir}/opt/vdhcoapp/." "${pkgdir}/opt/vdhcoapp/"

    chmod 755 "${pkgdir}/opt/vdhcoapp/vdhcoapp"
    chmod 755 "${pkgdir}/opt/vdhcoapp/ffmpeg"
    chmod 755 "${pkgdir}/opt/vdhcoapp/ffprobe"
    chmod 755 "${pkgdir}/opt/vdhcoapp/filepicker"
    chmod 755 "${pkgdir}/opt/vdhcoapp/xdg-open"

    install -dm755 "${pkgdir}/usr/bin"
    ln -s /opt/vdhcoapp/vdhcoapp "${pkgdir}/usr/bin/vdhcoapp"

    install -Dm644 "${pkgdir}/opt/vdhcoapp/LICENSE.txt" \
        "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.txt"
}
