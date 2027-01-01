TARGET := iphone:clang:16.5:14.0
INSTALL_TARGET_PROCESSES = TrollStore
ARCHS = arm64

TARGET_CODESIGN = ../Exploits/fastPathSign/fastPathSign

ifeq ($(origin ARCHIVE_INCLUDE_DIR), undefined)
ifeq ($(shell uname -s),Darwin)
ARCHIVE_INCLUDE_DIR := $(shell brew --prefix)/opt/libarchive/include
endif
endif
ARCHIVE_CFLAGS := $(if $(ARCHIVE_INCLUDE_DIR),-I$(ARCHIVE_INCLUDE_DIR))

include $(THEOS)/makefiles/common.mk

APPLICATION_NAME = TrollStore

TrollStore_FILES = $(wildcard *.m) $(wildcard ../Shared/*.m)
TrollStore_FRAMEWORKS = UIKit CoreGraphics CoreServices CoreTelephony
TrollStore_PRIVATE_FRAMEWORKS = Preferences MobileIcons MobileContainerManager
TrollStore_LIBRARIES = archive
TrollStore_CFLAGS = -fobjc-arc -I../Shared $(ARCHIVE_CFLAGS)
TrollStore_CODESIGN_FLAGS = --entitlements entitlements.plist

include $(THEOS_MAKE_PATH)/application.mk
