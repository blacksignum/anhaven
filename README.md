# Anhaven

Anhaven is an open-source project that aims to transform Android into a deeply integrated application environment within Linux. It is designed to run Android applications in rootless containers, without a virtual machine, and integrate them as naturally as possible with the Linux desktop, including individual application windows.

Starting from official Android Generic System Images (GSIs), Anhaven progressively adapts the internal architecture of Android to take advantage of the services, libraries and infrastructure already available on Linux. Rather than maintaining two independent implementations of equivalent functionality, the project seeks to replace redundant Android components while preserving the interfaces, behaviour and security contracts expected by Android applications.

This approach combines system-level integration, API translation, binary compatibility and native Linux interoperability. Its objective is to retain only the Android components necessary for application compatibility and delegate as much functionality as technically possible to the host system.

The project targets Android 10–17, with Android 14 currently serving as the primary platform for advanced integration development and validation. The initial hardware focus is on conventional x86 and x86-64 desktop and laptop computers.

## Architecture

The compatibility and translation layer relies on five main types of components:

- **Façades:** preserve the APIs, interfaces and functional contracts expected by Android applications and system components.
- **Adapters:** translate calls, parameters, events and behaviour between Android and Linux.
- **Communication bridges:** connect Android processes to native Linux services and libraries.
- **Binary compatibility mechanisms:** enable Android processes to use native Linux libraries and drivers where differences in binary interfaces would otherwise prevent direct interoperability.
- **Security and supervision mechanisms:** manage permissions, process identity, resource isolation, service recovery and lifecycle management.

Essential Android components, including ART, Bionic, Binder and the necessary parts of the Android framework, are retained. Anhaven-specific replacement components are kept separate from the reduced Android image wherever technically possible.

Integration is designed around native Linux capabilities and standard interfaces rather than dependencies on specific desktop applications. KDE Plasma and Wayland currently serve as the primary desktop environment and display protocol for integration development and validation.

## Native Linux integration

The following areas have received implementation or experimental development work. They are at different stages of integration and validation.

| Functionality | Android component or interface | Linux technology |
|---|---|---|
| Window management | WindowManager | KWin, Wayland |
| Graphics composition | SurfaceFlinger | KWin, Wayland |
| GPU rendering | Android graphics stack | Mesa, Zink, native Linux GPU drivers |
| Direct Vulkan driver integration | Android Vulkan loader and driver interface | Native Linux Vulkan drivers, experimental glibc/Bionic compatibility layer |
| Pointer and keyboard input | Android input framework | Wayland |
| Audio | AudioFlinger, Audio HAL, AAudio | PipeWire, WirePlumber, ALSA |
| Audio effects | Android audio effects framework | PipeWire, native Linux audio processing |
| Real-time scheduling | SchedulingPolicyService | RTKit, Linux scheduler |
| Media resource scheduling | ResourceManager, cpuset policies | Linux cgroups v2 |
| Audio and video codecs | MediaCodec, Codec2, OpenMAX IL | FFmpeg, VA-API |
| Media extraction | MediaExtractor, Stagefright | libavformat |
| Media recording and muxing | MediaRecorder, MediaMuxer | FFmpeg |
| Media playback and streaming | MediaPlayer, media framework | FFmpeg, Linux media infrastructure |
| WebView | Chromium WebView | WebKitGTK |
| Camera | CameraService, Camera HAL | PipeWire, Camera Portal |
| Bluetooth | Android Bluetooth stack | BlueZ |
| USB | Android USB framework | libusb, USB Portal |
| MIDI | Android MIDI framework | ALSA Sequencer, PipeWire |
| Battery | Health HAL | UPower |
| Thermal management | Thermal HAL | Linux hwmon |
| Networking | Android network stack | NetworkManager, pasta |
| Sensors | Sensors HAL | Linux IIO |
| Vibration | Vibrator HAL | Linux evdev |
| Location | Android location services | GeoClue |
| File access | Storage Access Framework | XDG Desktop Portals |
| Printing | Android printing framework | CUPS, IPP |
| Contacts | ContactsProvider | Akonadi |
| Calendar | CalendarProvider | Akonadi, libical |
| Text-to-speech | Android TTS framework | Speech Dispatcher, eSpeak NG |
| Memory management | LMKD | Linux cgroups v2, PSI |
| Performance hints | Power HAL | power-profiles-daemon |
| Clipboard integration | Android clipboard services | Wayland clipboard mechanisms |
| Cryptographic key management | Android Keystore, KeyMint | Software cryptography, host-side key custody |
| Call management and legacy VoIP interfaces | Telecom, SIP, RTP | Native Linux networking and audio infrastructure |

Audio development includes the normal and low-latency FAST paths, shared MMAP through PipeWire and exclusive MMAP through native ALSA. The exclusive path is designed to grant exclusive access only when the host can establish ownership of the physical PCM endpoint. Hardware-level exclusivity, real-time scheduling and physical latency remain subject to live validation.

Multimedia development focuses on direct integration with native Linux libraries and workers, progressively removing redundant Android processing services rather than maintaining parallel Codec2 or OpenMAX IL implementations. The Android application-facing media interfaces remain necessary for compatibility.

The experimental software KeyMint implementation delegates key-encryption-key custody to the host without claiming hardware-backed security. TPM2 integration and hardware-backed security guarantees require separate qualification.

## Further integration areas

The following areas are candidates for further development or investigation. Dedicated integration work in these areas has either not started or remains limited to basic implementations, related infrastructure or preliminary experiments. The Linux technologies listed are potential integration targets, not commitments to a particular implementation.

| Functionality | Android component or interface | Linux technology to investigate |
|---|---|---|
| Input methods and text composition | Android input method framework | Wayland text-input protocols, IBus, Fcitx5 |
| Storage management and media indexing | vold, MediaProvider, scoped storage | Linux VFS, UDisks2, KIO, native file indexing and thumbnail services |
| Incremental media parsing and compatible media transcoding | MediaParser, media.transcoding | libavformat, FFmpeg and existing Linux media workers |
| Power management and suspend | PowerManager, SystemSuspend, Doze | systemd-logind, UPower, cgroups |
| Hardware-backed security and credentials | Android Keystore, KeyMint, Gatekeeper | TPM2, Secret Service, KWallet, where compatible with security contracts |
| Accounts and autofill | AccountManager, Autofill framework | Native account and credential services |
| Accessibility | Android accessibility framework | AT-SPI |
| Background tasks and alarms | JobScheduler, AlarmManager | systemd, Background Portal |
| Fonts and appearance | Android font and settings frameworks | Fontconfig, FreeType, Settings Portal |
| Regional settings | Android locale, time and timezone services | Linux locale and time services |
| Drag and drop and file associations | Android drag-and-drop, intents | Wayland Data Device, XDG MIME, OpenURI Portal |
| Notifications and actions | NotificationManager | Freedesktop notification services |
| System and launcher interfaces | SystemUI, Launcher3 | Native Linux desktop interfaces |
| Screen capture and sharing | MediaProjection | ScreenCast Portal, PipeWire |
| Graphics memory accounting | Memtrack HAL | Linux GPU and memory accounting interfaces |
| System logging and diagnostics | Android logging and diagnostic services | systemd-journald, native Linux diagnostic infrastructure |
| Specialised hardware | Cellular, NFC, biometrics, TV and other hardware services | ModemManager, PC/SC, fprintd, Linux DVB and CEC interfaces |
| Protected media | DRM and CAS frameworks | Authorised content protection technologies, where available |

Not all Android functionality has a direct Linux equivalent. Where delegation is not possible without compromising compatibility or security, the necessary Android implementation is retained.

## Architectural reduction

Beyond integrating Android functionality with Linux, Anhaven systematically investigates the removal of redundant Android services, libraries, hardware abstraction layers and system modules.

Current work includes reducing dependencies on legacy HIDL and HWBinder infrastructure, eliminating redundant multimedia services, minimising VNDK and APEX components, and simplifying the internal paths through which Android applications access native Linux functionality. Further reductions also target window management, input processing, memory management, storage, WebView, camera processing and system interfaces where their responsibilities can be delegated to the host.

This process also aims to separate Android-version-specific compatibility requirements from the shared Linux integration infrastructure, reducing the development and maintenance effort required to support multiple Android releases.

Components are removed only when their remaining responsibilities have been identified and their replacement or redundancy can be demonstrated without compromising application compatibility, security or performance.

## Development status

Anhaven is under active development. The integrations described above are not a list of fully released features. Current work focuses on validating individual components, consolidating them into a reduced Android environment and extending compatibility across the targeted Android versions and hardware configurations.

Experimental implementations are evaluated for functional compatibility, performance, resource consumption and security before being incorporated into the project's intended architecture. Offline validation is distinguished from validation within a running Android environment and testing on physical hardware.

## Licence

Original Anhaven code is licensed under GPL-3.0-only, except for designated compatibility components licensed under Apache-2.0. Third-party components retain their respective licences and attribution requirements.

Android is a trademark of Google LLC. Anhaven is an independent open-source project and is not affiliated with or endorsed by Google LLC.
