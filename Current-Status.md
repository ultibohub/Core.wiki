### Latest versions

------------------------------------------------------------------------

| Component | Version                                      |
|-----------|----------------------------------------------|
| Core      | 2.6.185 (14 November 2026) (Beetroot release) |
| FPC       | Stable 3.2.2 (Fixes 3.2.5 / Main 3.3.1)      |
| Lazarus   | Stable 4.8U (Fixes 4.9U / Main 5.99U)        |
| C/C++ API | 1.0.129 (26 January 2026)                    |

Please note: Unless otherwise stated the information contained in the
tables below applies to all supported platforms.

### Tested versions

------------------------------------------------------------------------

| Platform | Version | Notes |
|----|----|----|
| Raspberry Pi firmware (All models) | Revision 6419E8C8 (6419E6D8 Pi 4B/400/CM4) (18 April 2023) | Commit ID [5c276f55a4b21345cd4d6200a504ee991851ff7a](https://github.com/raspberrypi/firmware/tree/5c276f55a4b21345cd4d6200a504ee991851ff7a/boot) |
| Raspberry Pi (Cypress) wireless firmware | 11 March 2025 | Commit ID [c9d3ae6584ab79d19a4f94ccf701e888f9f87a53](https://github.com/RPi-Distro/firmware-nonfree/tree/c9d3ae6584ab79d19a4f94ccf701e888f9f87a53/debian/config/brcm80211) |
| GNU Toolchain (arm) | Release 13.3.Rel1 (4 July 2024) | arm-none-eabi [Downloads (Win64 i686 / Linux x86_64 / macOS x86_64)](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/13.3.rel1) |
| GNU Toolchain (aarch64) | Release 13.3.Rel1 (4 July 2024) | aarch64-none-elf [Downloads (Win64 i686 / Linux x86_64 / macOS x86_64)](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/13.3.rel1) |
| QEMU | 8.2.0 (25 December 2023) |  |

The versions shown here are the latest that have been tested and
confirmed to work, if you experience problems using releases later than
those listed please test with the version shown before reporting an
issue.

### RTL support

------------------------------------------------------------------------

| Unit | Status | Priority | Effort | Notes | Documentation |
|----|----|----|----|----|----|
| System |<span style="background-color: green">Complete |  |  | Some non relevant features not implemented | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/system/index.html) |
| SysUtils |<span style="background-color: green"> Complete |  |  | Some non relevant features not implemented | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/sysutils/index.html) |
| Classes |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/classes/index.html) |
| Crt |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/crt/index.html) |
| Dos |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/dos/index.html) |
| Objpas |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/objpas/index.html) |
| Iso7185 |<span style="background-color: green"> Complete |  |  | Not tested |  |
| Extpas |<span style="background-color: green"> Complete |  |  | Not tested |  |
| Strings |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/strings/index.html) |
| Math |<span style="background-color: green"> Complete |  |  | Many functions not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/math/index.html) |
| Fgl |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/fgl/index.html) |
| Macpas |<span style="background-color: green"> Complete |  |  | Not tested |  |
| Typinfo |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/typinfo/index.html) |
| Types |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/types/index.html) |
| RtlConsts |<span style="background-color: green"> Complete |  |  |  |  |
| Getopts |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/getopts/index.html) |
| Lineinfo |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/lineinfo/index.html) |
| Ctypes |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/ctypes/index.html) |
| Charset |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/charset/index.html) |
| Character |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/character/index.html) |
| Fpwidestring |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/fpwidestring/index.html) |
| Unicodedata |<span style="background-color: green"> Complete |  |  | Limited testing | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/unicodedata/index.html) |
| Unicodenumtable |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Uuchar |<span style="background-color: green"> Complete |  |  |  |  |
| Softfpu |<span style="background-color: red"> Incomplete | Low | Moderate |  |  |
| Ufloat128 |<span style="background-color: red"> Incomplete | Low | Minor |  |  |
| Heaptrc |<span style="background-color: red"> Incomplete | Medium | Unknown | Unknown if this can be made to work with HeapManager | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/heaptrc/index.html) |
| Exeinfo |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal documentation](https://www.freepascal.org/docs-html/rtl/exeinfo/index.html) |

### Package support

------------------------------------------------------------------------

| Package | Status | Priority | Effort | Notes | Documentation |
|----|----|----|----|----|----|
| Bzip2 |<span style="background-color: green"> Complete |  |  |  |  |
| Chm |<span style="background-color: green"> Complete |  |  | Limited testing | [Free Pascal wiki](http://wiki.freepascal.org/chm) |
| Fastcgi |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Fcl-base |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-base) |
| Fcl-db |<span style="background-color: green"> Complete |  |  | Includes driver for SQLite3 | [Free Pascal documentation](https://www.freepascal.org/docs-html/current/fcl/db/index.html) |
| Fcl-extra |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-extra) |
| Fcl-fpcunit |<span style="background-color: green"> Complete |  |  | Limited testing | [Free Pascal wiki](http://wiki.freepascal.org/fcl-fpcunit) |
| Fcl-image |<span style="background-color: green"> Complete |  |  | Includes FreeType2 (True Type Font) support | [Free Pascal wiki](http://wiki.freepascal.org/fcl-image) |
| Fcl-js |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Fcl-json |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/current/fcl/fpjson/index.html) |
| Fcl-net |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-net) |
| Fcl-passrc |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-passrc) |
| Fcl-process |<span style="background-color: green"> Complete |  |  | Dummy only | [Free Pascal documentation](https://www.freepascal.org/docs-html/current/fcl/process/index.html) |
| Fcl-registry |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-registry) |
| Fcl-res |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-res) |
| Fcl-sdo |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Fcl-sound |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Fcl-stl |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| Fcl-web |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-web) |
| Fcl-xml |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/fcl-xml) |
| Fftw |<span style="background-color: green"> Complete |  |  |  |  |
| Fpmkunit |<span style="background-color: green"> Complete |  |  | Limited testing |  |
| FV (FreeVision) |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/Free_Vision) |
| Hash |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/hash) |
| Hermes |<span style="background-color: green"> Complete |  |  | Not tested | [Free Pascal wiki](http://wiki.freepascal.org/hermes) |
| Libtar |<span style="background-color: green"> Complete |  |  |  | [Free Pascal documentation](https://www.freepascal.org/docs-html/current/fcl/libtar/index.html) |
| Libpng |<span style="background-color: green"> Complete |  |  |  |  |
| OpenGLES |<span style="background-color: green"> Complete |  |  |  |  |
| Pasjpeg |<span style="background-color: green"> Complete |  |  |  |  |
| Paszlib |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/paszlib) |
| Regexpr |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/Regexpr) |
| Rtl-console |<span style="background-color: green"> Complete |  |  |  |  |
| Rtl-extra |<span style="background-color: green"> Complete |  |  |  |  |
| Rtl-generics |<span style="background-color: green"> Complete |  |  |  |  |
| Rtl-objpas |<span style="background-color: green"> Complete |  |  |  |  |
| Rtl-unicode |<span style="background-color: green"> Complete |  |  |  |  |
| Sqlite |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/sqlite) |
| Symbolic |<span style="background-color: green"> Complete |  |  | Not tested |  |
| Unzip |<span style="background-color: green"> Complete |  |  |  | [Free Pascal wiki](http://wiki.freepascal.org/unzip) |
| Zlib |<span style="background-color: green"> Complete |  |  |  |  |
| All others | Incomplete | Unknown | Unknown | Most require libraries or platform specific features |  |

### Feature support

------------------------------------------------------------------------

| Feature | Status | Priority | Effort | Notes | Unit |
|----|----|----|----|----|----|
| Heap |<span style="background-color: green"> Complete |  |  |  | [HeapManager](https://ultibo.org/wiki/Unit_HeapManager) |
| Threads |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Spin locks |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Mutexes |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Semaphores |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Critical sections |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Events |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Condition variables |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Completion objects |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Synchronizers |<span style="background-color: green"> Complete |  |  | Synchronizer is a multi reader single writer lock | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Thread messages |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Messageslots |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Mailslots |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Buffers |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Thread variables |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Thread lists |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Thread queues |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| TLS indexes |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Exceptions |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Timers |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Workers |<span style="background-color: green"> Complete |  |  |  | [Threads](https://ultibo.org/wiki/Unit_Threads) |
| Clock |<span style="background-color: green"> Complete |  |  |  | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Timezones |<span style="background-color: green"> Complete |  |  |  | [Timezone](https://ultibo.org/wiki/Unit_Timezone) |
| Interrupt IRQ |<span style="background-color: green"> Complete |  |  |  | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Interrupt FIQ |<span style="background-color: green"> Complete |  |  |  | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| System calls (SWI) |<span style="background-color: orange"> In progress | Medium | Moderate | Requires update of handler to support new model | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Page tables |<span style="background-color: green"> Complete |  |  |  | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Vector tables |<span style="background-color: green"> Complete |  |  |  | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Shutdown restart |<span style="background-color: green"> Complete |  |  | Requires an interface to register shutdown handlers | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| Devices |<span style="background-color: green"> Complete |  |  |  | [Devices](https://ultibo.org/wiki/Unit_Devices) |
| Console |<span style="background-color: green"> Complete |  |  | Provides multiple text mode console windows including bitmap font and scrolling support | [Console](https://ultibo.org/wiki/Unit_Console) |
| Fonts |<span style="background-color: green"> Complete |  |  | Selection of fonts available plus font tools | [Font](https://ultibo.org/wiki/Unit_Font) |
| Graphics console |<span style="background-color: green"> Complete |  |  | Provides graphics mode console windows with pixel image and DMA rendering support | [GraphicsConsole](https://ultibo.org/wiki/Unit_GraphicsConsole) |
| Keyboard |<span style="background-color: green"> Complete |  |  |  | [Keyboard](https://ultibo.org/wiki/Unit_Keyboard) |
| Mouse |<span style="background-color: green"> Complete |  |  |  | [Mouse](https://ultibo.org/wiki/Unit_Mouse) |
| Touch |<span style="background-color: green"> Complete |  |  |  | [Touch](https://ultibo.org/wiki/Unit_Touch) |
| Joystick |<span style="background-color: green"> Complete |  |  | Joystick and Gamepad support | [Joystick](https://ultibo.org/wiki/Unit_Joystick) |
| Keymaps |<span style="background-color: green"> Complete |  |  | Keymaps included for US English, German, Spanish, French, UK English and US International | [Keymap](https://ultibo.org/wiki/Unit_Keymap) |
| Code Pages |<span style="background-color: blue"> Implemented | Medium | Moderate | Functional but requires additional work | [Locale](https://ultibo.org/wiki/Unit_Locale) |
| Unicode |<span style="background-color: rblueed"><span style="background-color: blue"> Implemented | Medium | Moderate | Functional but requires additional work | [Unicode](https://ultibo.org/wiki/Unit_Unicode) |
| Locales |<span style="background-color: red"> Incomplete | Medium | Moderate | Some initial support APIs completed | [Locale](https://ultibo.org/wiki/Unit_Locale) |
| Cryptography |<span style="background-color: orange"> In progress | High | Moderate |  | [Crypto](https://ultibo.org/wiki/Unit_Crypto) |
| Static C libraries |<span style="background-color: green"> Complete |  |  | Includes Ultibo specific builds of libc.a and libm.a | [Syscalls](https://ultibo.org/wiki/Unit_Syscalls) |
| Static C++ libraries |<span style="background-color: orange"> In progress | High | Moderate |  | [Syscalls](https://ultibo.org/wiki/Unit_Syscalls) |
| POSIX threads |<span style="background-color: green"> Complete |  |  | Includes threads, mutexes, synchronization, condition variables and POSIX semaphores | [Syscalls](https://ultibo.org/wiki/Unit_Syscalls) |
| Dynamic libraries |<span style="background-color: orange"> In progress | High | Moderate | Includes support for loading .so and .dll files at run time |  |
| Debugging |<span style="background-color: red"> Incomplete | High | Moderate | Source level debugging support via QEMU |  |
| Device tree |<span style="background-color: green"> Complete |  |  | Includes boot support, entry lookup, enumeration and decode | [DeviceTree](https://ultibo.org/wiki/Unit_DeviceTree) |

### Device support

------------------------------------------------------------------------

The table below refers to generic support for the device protocol and
functionality, for specific details of supported hardware devices please
see the [[Supported Hardware|Supported-Hardware]] page.

| Device | Status | Priority | Effort | Notes | Unit |
|----|----|----|----|----|----|
| AHCI |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| ATAOE |<span style="background-color: red"> Incomplete | Low | Moderate |  |  |
| ATA/ATAPI |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| Bluetooth |<span style="background-color: red"> Incomplete | Medium | Major |  |  |
| Clock |<span style="background-color: green"> Complete |  |  | Multiple clock source drivers included | [Platform](https://ultibo.org/wiki/Unit_Platform) |
| DAB |<span style="background-color: red"> Incomplete | Low | Major |  |  |
| DMA |<span style="background-color: green"> Complete |  |  |  | [DMA](https://ultibo.org/wiki/Unit_DMA) |
| DVB |<span style="background-color: red"> Incomplete | Low | Major |  |  |
| EHCI |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| Framebuffer |<span style="background-color: green"> Complete |  |  |  | [Framebuffer](https://ultibo.org/wiki/Unit_Framebuffer) |
| GPIO |<span style="background-color: green"> Complete |  |  |  | [GPIO](https://ultibo.org/wiki/Unit_GPIO) |
| HDMI CEC |<span style="background-color: red"> Incomplete | Medium | Unknown | CEC (Consumer Electronics Control) over HDMI. Initial support available via VideoCore IV libraries. |  |
| HID |<span style="background-color: green"> Complete |  |  | Human Interface Device generic parser and report handling | [HID](https://ultibo.org/wiki/Unit_HID) |
| 1-Wire |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| I2C |<span style="background-color: green"> Complete |  |  |  | [I2C](https://ultibo.org/wiki/Unit_I2C) |
| I2S |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| iSCSI |<span style="background-color: red"> Incomplete | Low | Moderate |  |  |
| MMC/SD/SDIO |<span style="background-color: green"> Complete |  |  | Supports SD, MMC, eMMC and SDIO devices | [MMC](https://ultibo.org/wiki/Unit_MMC) |
| PCI |<span style="background-color: orange"> In progress | High | Moderate |  | [PCI](https://ultibo.org/wiki/Unit_PCI) |
| PWM |<span style="background-color: green"> Complete |  |  |  | [PWM](https://ultibo.org/wiki/Unit_PWM) |
| RTC |<span style="background-color: green"> Complete |  |  | Driver available for DS1307 chip | [RTC](https://ultibo.org/wiki/Unit_RTC) |
| SCSI |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| Serial |<span style="background-color: green"> Complete |  |  |  | [Serial](https://ultibo.org/wiki/Unit_Serial) |
| SPI |<span style="background-color: green"> Complete |  |  |  | [SPI](https://ultibo.org/wiki/Unit_SPI) |
| Counters (Timers) |<span style="background-color: green"> Complete |  |  | Driver included for ARM timer on all Raspberry Pi models | [Devices](https://ultibo.org/wiki/Unit_Devices) |
| TFT LCD |<span style="background-color: green"> Complete |  |  | Drivers included for HX8357D and ILI9340 based SPI displays | [TFT Framebuffer](https://ultibo.org/wiki/Unit_TFT_Framebuffer) |
| UART |<span style="background-color: green"> Complete |  |  |  | [UART](https://ultibo.org/wiki/Unit_UART) |
| USB |<span style="background-color: green"> Complete |  |  | Isochronous transfers not supported yet | [USB](https://ultibo.org/wiki/Unit_USB) |
| USB HID |<span style="background-color: green"> Complete |  |  | USB HID (Human Interface Device) class support | [USBHID](https://ultibo.org/wiki/Unit_USBHID) |
| USB Hubs |<span style="background-color: green"> Complete |  |  |  | [USB](https://ultibo.org/wiki/Unit_USB) |
| USB Keyboard |<span style="background-color: green"> Complete |  |  |  | [Keyboard](https://ultibo.org/wiki/Unit_Keyboard) / [HIDKeyboard](https://ultibo.org/wiki/Unit_HIDKEYBOARD) |
| USB Mouse |<span style="background-color: green"> Complete |  |  |  | [Mouse](https://ultibo.org/wiki/Unit_Mouse) / [HIDMouse](https://ultibo.org/wiki/Unit_HIDMOUSE) |
| USB Gamepad |<span style="background-color: green"> Complete |  |  |  | [Joystick](https://ultibo.org/wiki/Unit_Joystick) / [HIDJoystick](https://ultibo.org/wiki/Unit_HIDJOYSTICK) |
| USB Joystick |<span style="background-color: green"> Complete |  |  |  | [Joystick](https://ultibo.org/wiki/Unit_Joystick) / [HIDJoystick](https://ultibo.org/wiki/Unit_HIDJOYSTICK) |
| USB Touchscreen |<span style="background-color: green"> Complete |  |  |  | [Touch](https://ultibo.org/wiki/Unit_Touch) / [HIDTouch](https://ultibo.org/wiki/Unit_HIDTOUCH) |
| USB Storage |<span style="background-color: green"> Complete |  |  |  | [Storage](https://ultibo.org/wiki/Unit_Storage) / [USBStorage](https://ultibo.org/wiki/Unit_USBSTORAGE) |
| USB CDC (Serial) |<span style="background-color: green"> Complete |  |  |  | [USBCDCACM](https://ultibo.org/wiki/Unit_USBCDCACM) |
| USB CDC (Ethernet) |<span style="background-color: green"> Complete |  |  |  | [USBCDCEthernet](https://ultibo.org/wiki/Unit_USBCDCETHERNET) |
| USB Firmware (DFU) |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| USB Audio |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| USB Video |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| VideoCore IV GPU |<span style="background-color: green"> Complete |  |  |  | [VC4](https://ultibo.org/wiki/Unit_VC4) |
| VirtIO |<span style="background-color: red"> Incomplete | Medium | Moderate | Virtual I/O drivers for QEMU/KVM |  |
| XHCI |<span style="background-color: orange"> In progress | High | Moderate | USB eXtensible Host Controller Interface | [XHCI](https://ultibo.org/wiki/Unit_XHCI) |

### Filesystem support

------------------------------------------------------------------------

| Device | Status | Priority | Effort | Notes | Unit |
|----|----|----|----|----|----|
| CDFS |<span style="background-color: green"> Complete |  |  | Includes write support for creating ISO images | [CDFS](https://ultibo.org/wiki/Unit_CDFS) |
| CIFS |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| EXTFS |<span style="background-color: red"> Incomplete | Medium | Major |  |  |
| FATFS |<span style="background-color: green"> Complete |  |  | Includes FAT12/16/32 and long file name support | [FATFS](https://ultibo.org/wiki/Unit_FATFS) |
| NFS |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| NTFS |<span style="background-color: green"> Complete |  |  |  | [NTFS](https://ultibo.org/wiki/Unit_NTFS) |
| RAMDisk |<span style="background-color: green"> Complete |  |  |  | [VirtualDisk](https://ultibo.org/wiki/Unit_VirtualDisk) |

### Networking support

------------------------------------------------------------------------

| Device | Status | Priority | Effort | Notes | Unit |
|----|----|----|----|----|----|
| ARP |<span style="background-color: green"> Complete |  |  |  | [ARP](https://ultibo.org/wiki/Unit_ARP) |
| DHCP |<span style="background-color: green"> Complete |  |  |  | [DHCP](https://ultibo.org/wiki/Unit_DHCP) |
| DNS |<span style="background-color: green"> Complete |  |  |  | [DNS](https://ultibo.org/wiki/Unit_DNS) |
| FTP |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| HTTP |<span style="background-color: green"> Complete |  |  |  | [HTTP](https://ultibo.org/wiki/Unit_HTTP) |
| ICMP |<span style="background-color: green"> Complete |  |  |  | [ICMP](https://ultibo.org/wiki/Unit_ICMP) |
| ICMPv6 |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| IGMP |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| IMAP4 |<span style="background-color: green"> Complete |  |  |  | [IMAP4](https://ultibo.org/wiki/Unit_IMAP4) |
| IP |<span style="background-color: green"> Complete |  |  |  | [IP](https://ultibo.org/wiki/Unit_IP) |
| IPv6 |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| LDAP |<span style="background-color: red"> Incomplete | Medium | Moderate |  |  |
| PING |<span style="background-color: green"> Complete |  |  |  | [Services](https://ultibo.org/wiki/Unit_Services) |
| POP3 |<span style="background-color: green"> Complete |  |  |  | [POP3](https://ultibo.org/wiki/Unit_POP3) |
| NTP |<span style="background-color: green"> Complete |  |  |  | [Services](https://ultibo.org/wiki/Unit_Services) |
| SIP |<span style="background-color: red"> Incomplete | Low | Moderate |  |  |
| SMTP |<span style="background-color: green"> Complete |  |  |  | [SMTP](https://ultibo.org/wiki/Unit_SMTP) |
| SSH |<span style="background-color: red"> Incomplete | Medium | Moderate | Requires Crypto support |  |
| SYSLOG |<span style="background-color: green"> Complete |  |  |  | [Services](https://ultibo.org/wiki/Unit_Services) |
| TCP |<span style="background-color: green"> Complete |  |  |  | [TCP](https://ultibo.org/wiki/Unit_TCP) |
| Telnet |<span style="background-color: green"> Complete |  |  |  | [Services](https://ultibo.org/wiki/Unit_Services) |
| UDP |<span style="background-color: green"> Complete |  |  |  | [UDP](https://ultibo.org/wiki/Unit_UDP) |
| WiFi |<span style="background-color: red"> Incomplete | High | Major |  |  |
