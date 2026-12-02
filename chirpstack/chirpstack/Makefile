include $(TOPDIR)/rules.mk

PKG_NAME:=chirpstack
PKG_VERSION:=4.19.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/chirpstack/chirpstack/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=583cd9bc9b3c0f7bf8202fba743816ec1fc90b03e6f8cad54eb74d92ac9bd409

# The UI's gRPC-web bindings come from npm, and ChirpStack doesn't publish them for every
# release: there is no 4.19.1 on npm, and 4.19.1's api/proto is identical to 4.19.0's.
# On the next version bump, check npm and set this back to $(PKG_VERSION) if it exists.
CHIRPSTACK_API_VERSION:=4.19.0

# ChirpStack pins the UI's dependencies in ui/pnpm-lock.yaml, which yarn ignores, so yarn
# takes the newest versions the ranges allow. chart.js 4.6 brings @kurkle/color 0.6, whose
# color().rgbString() is typed string | undefined, and the UI no longer type-checks
# (src/components/MetricHeatmap.tsx). Pin what the lockfile pins.
CHIRPSTACK_UI_PINS:=chart.js@4.5.1

PKG_MAINTAINER:=Orne Brocaar <info@brocaar.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=rust/host protobuf/host node-yarn/host

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/rust/rust-package.mk

export CXX:=$(TARGET_CXX_NOCACHE)
export BINDGEN_EXTRA_CLANG_ARGS:=--sysroot=$(TOOLCHAIN_DIR)

CARGO_VARS += \
	PROTOC=$(STAGING_DIR_HOSTPKG)/bin/protoc

RUSTC_LDFLAGS +=-latomic

define Package/chirpstack
	SECTION:=chirpstack
	CATEGORY:=ChirpStack
	TITLE:=ChirpStack
	URL:=https://github.com/chirpstack/chirpstack
	DEPENDS:=+libatomic +libsqlite3 +openssl-util
endef

define Package/chirpstack/description
	ChirpStack
endef

define Package/chirpstack/conffiles
	/etc/config/chirpstack
endef

define Package/chirpstack/install
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/chirpstack.config $(1)/etc/config/chirpstack

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/chirpstack.init $(1)/etc/init.d/chirpstack

	$(INSTALL_DIR) $(1)/etc/chirpstack
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/chirpstack/configuration/region_*.toml $(1)/etc/chirpstack

	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/* $(1)/usr/bin

	$(INSTALL_DIR) $(1)/etc/nginx/conf.d
	$(INSTALL_DATA) ./files/chirpstack.nginx $(1)/etc/nginx/conf.d/chirpstack.locations

	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_DATA) ./files/uci-defaults/90_set_random_api_key $(1)/etc/uci-defaults/90_set_random_api_key

	$(INSTALL_DIR) $(1)/opt/chirpstack
	$(INSTALL_BIN) ./files/backup.sh $(1)/opt/chirpstack/backup.sh
	$(INSTALL_BIN) ./files/restore.sh $(1)/opt/chirpstack/restore.sh
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	mkdir -p $(PKG_BUILD_DIR)/.cargo
	cp ./files/cargo.config.toml $(PKG_BUILD_DIR)/.cargo/config.toml
endef

define Build/Compile
	(cd $(PKG_BUILD_DIR)/ui && \
		yarn install --ignore-engines && \
		yarn add --ignore-engines @chirpstack/chirpstack-api-grpc-web@$(CHIRPSTACK_API_VERSION) $(CHIRPSTACK_UI_PINS) && \
		yarn build \
	)
	$(call Build/Compile/Cargo,chirpstack,--no-default-features --features sqlite)
endef

$(eval $(call RustBinPackage,chirpstack))
$(eval $(call BuildPackage,chirpstack))
