# Nmag: pacote local para Arch e CachyOS. Gere com: makepkg -si
pkgname=nmag
pkgver=3.0.0
pkgrel=1
pkgdesc="Levantamento de redes locais com autorização: descoberta, portas, Wi-Fi e relatórios"
arch=('any')
license=('custom')
depends=('python' 'iproute2' 'iputils')
optdepends=('nmap: descoberta e detalhe completos'
            'networkmanager: lista de redes Wi-Fi com nmcli'
            'iwd: lista de redes Wi-Fi com iwctl'
            'iw: lista de redes Wi-Fi com iw'
            'sudo: detecção de SO e varredura SYN')
source=("nmag")
sha256sums=('SKIP')

package() {
  install -Dm755 "$srcdir/nmag" "$pkgdir/usr/bin/nmag"
}
