include $(TOPDIR)/rules.mk

PKG_NAME:=mm81x-firmware
PKG_VERSION:=1.0
PKG_RELEASE=3

PKG_LICENSE:=LicenseRef-MorseMicro-Binary
PKG_LICENSE_FILES:=LICENSE.MorseMicro

PKG_MAINTAINER:=Morse Micro
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

MM81X_URL:=https://raw.githubusercontent.com/MorseMicro/openwrt/5f0ee58e89d1e7e3d80703cc55f5c5a5dbeda964/package/firmware/mm81x-firmware/files/lib/firmware/morsemicro

define Download/mm81x-bcf_failsafe
  FILE:=mm81x-5f0ee58e89d1-bcf_failsafe.bin
  URL:=$(MM81X_URL)
  URL_FILE:=bcf_failsafe.bin
  HASH:=3ea09b433f20bb423c6a897f9bc83ac767a8c03618916c3ffb80646d0aa54571
endef
$(eval $(call Download,mm81x-bcf_failsafe))

define Download/mm81x-bcf_mf15457
  FILE:=mm81x-5f0ee58e89d1-bcf_mf15457.bin
  URL:=$(MM81X_URL)
  URL_FILE:=bcf_mf15457.bin
  HASH:=60d66d5df39066c9b1bb08577b1de3d65b140a14d22ec1d70732dfd6c9622db5
endef
$(eval $(call Download,mm81x-bcf_mf15457))

define Download/mm81x-mm8108b2-rl
  FILE:=mm81x-5f0ee58e89d1-mm8108b2-rl.bin
  URL:=$(MM81X_URL)
  URL_FILE:=mm8108b2-rl.bin
  HASH:=db052f98380d43c99331e0e6efbceec4ae96aea57ec96c0d0d1d33b1c16c899c
endef
$(eval $(call Download,mm81x-mm8108b2-rl))

define Package/mm81x-firmware
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=MM8108 Chip Firmware
  FILES:=\
    $(PKG_BUILD_DIR)/mm81x.ko
endef

define Build/Prepare
	$(INSTALL_DIR) $(PKG_BUILD_DIR)
	$(INSTALL_DATA) ./LICENSE.MorseMicro $(PKG_BUILD_DIR)/LICENSE.MorseMicro
	(cd "$(DL_DIR)" && echo '3ea09b433f20bb423c6a897f9bc83ac767a8c03618916c3ffb80646d0aa54571  mm81x-5f0ee58e89d1-bcf_failsafe.bin' | sha256sum -c -)
	$(INSTALL_DATA) $(DL_DIR)/mm81x-5f0ee58e89d1-bcf_failsafe.bin $(PKG_BUILD_DIR)/bcf_failsafe.bin
	(cd "$(DL_DIR)" && echo '60d66d5df39066c9b1bb08577b1de3d65b140a14d22ec1d70732dfd6c9622db5  mm81x-5f0ee58e89d1-bcf_mf15457.bin' | sha256sum -c -)
	$(INSTALL_DATA) $(DL_DIR)/mm81x-5f0ee58e89d1-bcf_mf15457.bin $(PKG_BUILD_DIR)/bcf_mf15457.bin
	(cd "$(DL_DIR)" && echo 'db052f98380d43c99331e0e6efbceec4ae96aea57ec96c0d0d1d33b1c16c899c  mm81x-5f0ee58e89d1-mm8108b2-rl.bin' | sha256sum -c -)
	$(INSTALL_DATA) $(DL_DIR)/mm81x-5f0ee58e89d1-mm8108b2-rl.bin $(PKG_BUILD_DIR)/mm8108b2-rl.bin
endef

define Build/Compile

endef

define Package/mm81x-firmware/install
	$(INSTALL_DIR) $(1)/usr/share/licenses/mm81x-firmware
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/LICENSE.MorseMicro $(1)/usr/share/licenses/mm81x-firmware/
	$(INSTALL_DATA) ./PROVENANCE.md $(1)/usr/share/licenses/mm81x-firmware/
	$(INSTALL_DIR) $(1)/etc/boot-defaults
	$(INSTALL_BIN) ./files/etc/boot-defaults/99-set-default-driver $(1)/etc/boot-defaults/

	$(INSTALL_DIR) $(1)/lib/firmware/morsemicro
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bcf_failsafe.bin $(1)/lib/firmware/morsemicro/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bcf_mf15457.bin $(1)/lib/firmware/morsemicro/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mm8108b2-rl.bin $(1)/lib/firmware/morsemicro/

	ln -sf bcf_mf15457.bin \
		$(1)/lib/firmware/morsemicro/bcf_boardtype_0804.bin

	ln -sf bcf_mf15457.bin \
		$(1)/lib/firmware/morsemicro/bcf_boardtype_0807.bin

	ln -sf bcf_mf15457.bin \
		$(1)/lib/firmware/morsemicro/bcf_boardtype_0a02.bin

	ln -sf bcf_failsafe.bin \
		$(1)/lib/firmware/morsemicro/bcf_default.bin
endef
$(eval $(call BuildPackage,mm81x-firmware))
