FROM archlinux:latest

RUN pacman -Syu --noconfirm \
    && pacman -S --needed --noconfirm base-devel bc cpio git libelf mkinitcpio pahole perl python rsync \
    && pacman -Scc --noconfirm \
    && useradd --create-home builder \
    && install -d -o builder -g builder /build /out

WORKDIR /build
COPY --chown=builder:builder packaging/arch/PKGBUILD packaging/arch/linux-i2c-probed.install ./
COPY --chown=builder:builder patches/i2c-Add-device-property-for-probing.patch ./

USER builder
RUN makepkg --syncdeps --noconfirm --cleanbuild \
    && cp ./*.pkg.tar.zst /out/
