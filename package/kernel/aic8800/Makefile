include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=aic8800
PKG_VERSION:=2026.01
PKG_RELEASE:=1
PKG_BUILD_DEPENDS:=mac80211

include $(INCLUDE_DIR)/package.mk

define KernelPackage/aic8800-sdio
  SUBMENU:=Wireless Drivers
  TITLE:=AICSemi AIC8800 SDIO Wi-Fi driver
  DEPENDS:=@TARGET_sunxi +kmod-cfg80211 +kmod-mac80211 +kmod-mmc
  FILES:= \
	$(PKG_BUILD_DIR)/aic8800_bsp/aic8800_bsp.ko \
	$(PKG_BUILD_DIR)/aic8800_fdrv/aic8800_fdrv.ko
  AUTOLOAD:=$(call AutoProbe,aic8800_bsp aic8800_fdrv)
endef

define KernelPackage/aic8800-sdio/description
  Kernel modules and firmware for AICSemi AIC8800 SDIO Wi-Fi chipsets (C8A1:0082).
endef

MAKE_OPTS:= \
	$(KERNEL_MAKE_FLAGS) \
	M="$(PKG_BUILD_DIR)" \
	NOSTDINC_FLAGS="-I$(PKG_BUILD_DIR) -I$(STAGING_DIR)/usr/include/mac80211-backport -I$(STAGING_DIR)/usr/include/mac80211-backport/uapi -I$(STAGING_DIR)/usr/include/mac80211 -I$(STAGING_DIR)/usr/include/mac80211/uapi -include backport/backport.h" \
	CONFIG_AIC_WLAN_SUPPORT=m \
	CONFIG_AIC_FW_PATH="/lib/firmware/aic8800_sdio" \
	CONFIG_AIC8800_WLAN_SUPPORT=m \
	CONFIG_AIC8800_BTLPM_SUPPORT=n \
	CONFIG_PLATFORM_ALLWINNER=n

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
	find $(PKG_BUILD_DIR) -name "Makefile" -exec sed -i 's/-Werror//g; s/CONFIG_PLATFORM_ROCKCHIP = y/CONFIG_PLATFORM_ROCKCHIP = n/g' {} +
	sed -i 's/150000000/50000000/g' $(PKG_BUILD_DIR)/aic8800_bsp/aic_bsp_driver.h
	find $(PKG_BUILD_DIR) -type f \( -name "*.c" -o -name "*.h" \) -exec sed -i 's/\bfrom_timer(/timer_container_of(/g; s/\bdel_timer_sync(/timer_delete_sync(/g; s/\bdel_timer(/timer_delete(/g' {} +
	find $(PKG_BUILD_DIR) -type f \( -name "*.c" -o -name "*.h" \) -exec sed -i 's/MODULE_IMPORT_NS(VFS_internal_I_am_really_a_filesystem_and_am_NOT_a_driver)/MODULE_IMPORT_NS("VFS_internal_I_am_really_a_filesystem_and_am_NOT_a_driver")/g' {} +
	find $(PKG_BUILD_DIR) -name "*wakelock.c" -exec sed -i 's/ws = wakeup_source_create(name);/ws = wakeup_source_register(NULL, name);/g; s/wakeup_source_add(ws);//g; s/wakeup_source_remove(ws);//g; s/wakeup_source_destroy(ws);/wakeup_source_unregister(ws);/g' {} +
	find $(PKG_BUILD_DIR)/aic8800_fdrv -type f -name "*.c" -exec sed -i -E 's/\bcfg80211_stop_iface[[:space:]]*\([^;]*\);/(void)0;/g' {} +
	sed -i '1i #include <linux/vmalloc.h>' $(PKG_BUILD_DIR)/aic8800_bsp/aic8800d80n_compat.c
	sed -i -E 's/sta->mac_addr,[[:space:]]*GFP_ATOMIC\);/sta->mac_addr, -1, GFP_ATOMIC);/g; s/hdr->addr2,[[:space:]]*GFP_ATOMIC\);/hdr->addr2, -1, GFP_ATOMIC);/g' $(PKG_BUILD_DIR)/aic8800_fdrv/rwnx_rx.c
	sed -i 's/rwnx_tdls.o//g' $(PKG_BUILD_DIR)/aic8800_fdrv/Makefile
	sed -i -E 's/rwnx_tdls_send_mgmt_packet_data\([^;]*\);/-EOPNOTSUPP;/g' $(PKG_BUILD_DIR)/aic8800_fdrv/rwnx_main.c
	python3 -c 'import re; p="$(PKG_BUILD_DIR)/aic8800_fdrv/rwnx_main.c"; s=open(p).read(); \
	s=s.replace("BIT(NL80211_IFTYPE_WDS) |","").replace("| BIT(NL80211_IFTYPE_WDS)",""); \
	s=s.replace("ret = wiphy_register(wiphy);", "wiphy->pmsr_capa = NULL; ret = wiphy_register(wiphy);"); \
	s=s.replace("cfg80211_new_sta(rwnx_vif->ndev,", "cfg80211_new_sta(rwnx_vif->ndev->ieee80211_ptr,"); \
	s=s.replace("cfg80211_del_sta(rwnx_vif->ndev,", "cfg80211_del_sta(rwnx_vif->ndev->ieee80211_ptr,"); \
	s=s.replace("rwnx_cfg80211_add_key(wiphy, dev,", "rwnx_cfg80211_add_key(wiphy, dev->ieee80211_ptr,"); \
	s=s.replace("rwnx_cfg80211_del_station_compat(wiphy, dev,", "rwnx_cfg80211_del_station_compat(wiphy, dev->ieee80211_ptr,"); \
	s=re.sub(r"(static int rwnx_cfg80211_(?:add_key|get_key|del_key|set_default_mgmt_key)\([^;{]*?)struct net_device \*netdev([^;{]*?\{)", r"\1struct wireless_dev *wdev\2\n\tstruct net_device *netdev = wdev->netdev;", s); \
	s=re.sub(r"(static int rwnx_cfg80211_(?:add_key|get_key|del_key)\([^;{]*?)bool pairwise([^;{]*?\{)", r"\1enum nl80211_key_type key_type\2\n\tbool pairwise = (key_type == NL80211_KEYTYPE_PAIRWISE);", s); \
	s=re.sub(r"(static int rwnx_cfg80211_(?:add_station|del_station_compat|change_station|get_station|dump_station)\([^;{]*?)struct net_device \*dev([^;{]*?\{)", r"\1struct wireless_dev *wdev\2\n\tstruct net_device *dev = wdev->netdev;", s); \
	s=re.sub(r"rwnx_cfg80211_remain_on_channel\(struct wiphy \*wiphy,\s*struct wireless_dev \*wdev,\s*struct ieee80211_channel \*chan,\s*unsigned int duration,\s*u64 \*cookie\)", "rwnx_cfg80211_remain_on_channel(struct wiphy *wiphy, struct wireless_dev *wdev, struct ieee80211_channel *chan, unsigned int duration, u64 *cookie, const u8 *mac_addr)", s); \
	s=re.sub(r"static int rwnx_cfg80211_set_monitor_channel\s*\([^;{]*\)", "static int rwnx_cfg80211_set_monitor_channel(struct wiphy *wiphy, struct net_device *dev, struct cfg80211_chan_def *chandef)", s); \
	s=re.sub(r"static int rwnx_cfg80211_set_wiphy_params\s*\([^;{]*\)", "static int rwnx_cfg80211_set_wiphy_params(struct wiphy *wiphy, int radio_idx, u32 changed)", s); \
	s=re.sub(r"static int rwnx_cfg80211_set_tx_power\s*\([^;{]*\)", "static int rwnx_cfg80211_set_tx_power(struct wiphy *wiphy, struct wireless_dev *wdev, int link_id, enum nl80211_tx_power_setting type, int mbm)", s); \
	s=re.sub(r"static int rwnx_cfg80211_get_tx_power\s*\([^;{]*\)", "static int rwnx_cfg80211_get_tx_power(struct wiphy *wiphy, struct wireless_dev *wdev, int link_id, unsigned int link_mbm, int *mbm)", s); \
	s=s.replace("rwnx_cfg80211_set_monitor_channel(wiphy, ", "rwnx_cfg80211_set_monitor_channel(wiphy, NULL, "); \
	open(p,"w").write(s)'
	echo "ccflags-y += -Wno-implicit-fallthrough -Wno-error" >> $(PKG_BUILD_DIR)/aic8800_bsp/Makefile
	echo "ccflags-y += -Wno-implicit-fallthrough -Wno-error" >> $(PKG_BUILD_DIR)/aic8800_fdrv/Makefile
	echo 'int rwnx_tdls_send_mgmt_packet_data(struct rwnx_hw *rwnx_hw, struct rwnx_vif *rwnx_vif, const u8 *peer, u8 action_code, u8 dialog_token, u16 status_code, u32 peer_capability, bool initiator, const u8 *extra_ies, size_t extra_ies_len, u8 oper_class, struct cfg80211_chan_def *chandef) { return -EOPNOTSUPP; }' >> $(PKG_BUILD_DIR)/aic8800_fdrv/rwnx_main.c
endef

define Build/Compile
	$(MAKE) -C "$(LINUX_DIR)" $(MAKE_OPTS) modules
endef

define KernelPackage/aic8800-sdio/install
	$(INSTALL_DIR) $(1)/lib/firmware/aic8800_sdio
	$(CP) ./firmware/aic8800_sdio/* $(1)/lib/firmware/aic8800_sdio/
	$(CP) ./firmware/aic8800/SDIO/aic8800D80/* $(1)/lib/firmware/aic8800_sdio/
endef

$(eval $(call KernelPackage,aic8800-sdio))
