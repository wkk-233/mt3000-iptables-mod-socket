include $(TOPDIR)/rules.mk

PKG_NAME:=iptables-mod-socket
PKG_VERSION:=1.8.7
PKG_RELEASE:=4

include $(INCLUDE_DIR)/package.mk

define Package/iptables-mod-socket
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Dummy iptables socket match
  PKGARCH:=all
endef

define Package/iptables-mod-socket/description
  Dummy package. No real functionality.
endef

define Build/Compile
endef

define Package/iptables-mod-socket/install
	$(INSTALL_DIR) $(1)/etc/iptables-mod-socket
endef

$(eval $(call BuildPackage,iptables-mod-socket))
