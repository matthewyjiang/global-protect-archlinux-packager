pkgname=globalprotect
pkgver=6.2.8.1_1057
pkgrel=1
pkgdesc="Palo Alto Networks GlobalProtect VPN client repackaged for Arch Linux"
arch=('x86_64')
url='https://www.paloaltonetworks.com/'
license=('custom')
depends=('qt5-webkit')
options=('!strip')
source=()
sha256sums=()

_pick_bundle() {
  local bundles=()

  shopt -s nullglob
  bundles=("$startdir"/PanGPLinux-*.tgz)
  shopt -u nullglob

  if (( ${#bundles[@]} == 0 )); then
    printf 'No PanGPLinux-*.tgz archive found in %s\n' "$startdir" >&2
    return 1
  fi

  if (( ${#bundles[@]} > 1 )); then
    printf 'Multiple PanGPLinux-*.tgz archives found in %s; keep only one.\n' "$startdir" >&2
    return 1
  fi

  printf '%s\n' "${bundles[0]}"
}

pkgver() {
  local bundle deb_ver

  bundle="$(_pick_bundle)" || return 1

  deb_ver="$({
    tar -tzf "$bundle" | sed -nE 's@^\./GlobalProtect_UI_deb-([0-9.]+)-([0-9]+)\.deb$@\1_\2@p'
    tar -tzf "$bundle" | sed -nE 's@^\./GlobalProtect_deb-([0-9.]+)-([0-9]+)\.deb$@\1_\2@p'
  } | head -n1)"

  if [[ -z "$deb_ver" ]]; then
    printf 'Unable to determine version from archive: %s\n' "$bundle" >&2
    return 1
  fi

  printf '%s\n' "$deb_ver"
}

package() {
  local bundle workdir deb data_tar

  bundle="$(_pick_bundle)" || return 1
  workdir="$srcdir/bundle"

  rm -rf "$workdir" "$srcdir/deb"
  install -d "$workdir" "$srcdir/deb"

  bsdtar -xf "$bundle" -C "$workdir"

  shopt -s nullglob
  local ui_debs=("$workdir"/GlobalProtect_UI_deb-*.deb)
  local cli_debs=("$workdir"/GlobalProtect_deb-*.deb)
  shopt -u nullglob

  if (( ${#ui_debs[@]} > 0 )); then
    deb="${ui_debs[0]}"
  elif (( ${#cli_debs[@]} > 0 )); then
    deb="${cli_debs[0]}"
  else
    printf 'No supported Debian package found in %s\n' "$bundle" >&2
    return 1
  fi

  bsdtar -xf "$deb" -C "$srcdir/deb"

  shopt -s nullglob
  local data_tars=("$srcdir"/deb/data.tar.*)
  shopt -u nullglob

  if (( ${#data_tars[@]} == 0 )); then
    printf 'No data payload found in %s\n' "$deb" >&2
    return 1
  fi

  data_tar="${data_tars[0]}"
  bsdtar -xf "$data_tar" -C "$pkgdir"

  install -Dm644 "$pkgdir/opt/paloaltonetworks/globalprotect/gpd.service" \
    "$pkgdir/usr/lib/systemd/system/gpd.service"
  install -Dm644 "$pkgdir/opt/paloaltonetworks/globalprotect/gpa.service" \
    "$pkgdir/usr/lib/systemd/user/gpa.service"

  install -d "$pkgdir/usr/bin"
  ln -sf /opt/paloaltonetworks/globalprotect/globalprotect "$pkgdir/usr/bin/globalprotect"

  install -Dm644 "$pkgdir/opt/paloaltonetworks/globalprotect/copyright" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
