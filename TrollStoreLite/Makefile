TARGET := iphone:clang:16.5:14.0
INSTALL_TARGET_PROCESSES = TrollStoreLite
ARCHS = arm64

ifeq ($(origin ARCHIVE_INCLUDE_DIR), undefined)
ifeq ($(shell uname -s),Darwin)
ARCHIVE_INCLUDE_DIR := $(shell brew --prefix)/opt/libarchive/include
endif
endif
ARCHIVE_CFLAGS := $(if $(ARCHIVE_INCLUDE_DIR),-I$(ARCHIVE_INCLUDE_DIR))

include $(THEOS)/makefiles/common.mk

APPLICATION_NAME = TrollStoreLite

TrollStoreLite_FILES = $(wildcard ../TrollStore/*.m) $(wildcard ../Shared/*.m)
TrollStoreLite_FRAMEWORKS = UIKit CoreGraphics CoreServices
TrollStoreLite_PRIVATE_FRAMEWORKS = Preferences MobileContainerManager
TrollStoreLite_LIBRARIES = archive
TrollStoreLite_CFLAGS = -fobjc-arc -I../Shared $(ARCHIVE_CFLAGS) -DTROLLSTORE_LITE
TrollStoreLite_CODESIGN_FLAGS = -Cadhoc -Sentitlements.plist

include $(THEOS_MAKE_PATH)/application.mk

# Sign the complete staged application bundle so that Info.plist and resources are sealed.
# -M preserves the per-file entitlements already present on trollstorehelper.
# CI uses an ldid build patched to propagate -Cadhoc into bundle signing (scripts/ldid-bundle-flags.patch).
before-package::
	@$(ECHO_NOTHING)$(THEOS_BIN_PATH)/convert_xml_plist.sh -D "$(THEOS_STAGING_DIR)"$(ECHO_END)
	@$(ECHO_NOTHING)$(TARGET_CODESIGN) -Cadhoc -M -S"$(CURDIR)/entitlements.plist" "$(THEOS_STAGING_DIR)/Applications/TrollStoreLite.app"$(ECHO_END)
