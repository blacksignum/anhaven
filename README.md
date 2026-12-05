# Anhaven

Anhaven is an open-source project that aims to transform Android into a deeply integrated application environment within Linux. It is designed to run Android applications in rootless containers, without a virtual machine, and integrate them as naturally as possible with the Linux desktop, including individual application windows.

Starting from official Android Generic System Images (GSIs), Anhaven progressively adapts the internal architecture of Android to take advantage of the services, libraries, drivers and infrastructure already available on Linux. Rather than maintaining two independent implementations of equivalent functionality, the project seeks to replace redundant Android components while preserving the interfaces, behaviour and security contracts expected by Android applications.

This approach combines system-level integration, API translation, binary compatibility and native Linux interoperability. Its objective is to retain only the Android components necessary for application compatibility and delegate as much functionality as technically possible to the host system.

Anhaven is designed around a unified architecture in which Android provides the application environment and Linux provides the underlying system capabilities wherever technically possible.

The project targets Android 10–17, with Android 14 currently serving as the primary platform for advanced integration development and validation. The initial hardware focus is on conventional x86 and x86-64 desktop and laptop computers.

## Architecture

The compatibility and translation layer relies on five main types of components:

- **Façades:** preserve the APIs, interfaces and functional contracts expected by Android applications and system components.
- **Adapters:** translate calls, parameters, events and behaviour between Android and Linux.
- **Communication bridges:** connect Android processes to native Linux services and libraries.
- **Binary compatibility mechanisms:** enable Android processes to use native Linux libraries and drivers where differences in binary interfaces would otherwise prevent direct interoperability.
- **Security and supervision mechanisms:** manage permissions, process identity, resource isolation, service recovery and lifecycle management.

Essential Android components, including ART, Bionic, Binder and the necessary parts of the Android framework, are retained. Anhaven-specific replacement components are kept separate from the reduced Android image wherever technically possible.

The project also develops a shared binary compatibility infrastructure between Android's Bionic C library and Linux's glibc environment. This infrastructure enables selected native Linux libraries and drivers to be loaded directly into Android processes, reducing the need for separate Android implementations, additional service processes and inter-process communication.

Graphics and audio development provide initial applications of this mechanism, with further use being explored across other subsystems. Compatibility is established individually for the relevant libraries, drivers and binary interfaces rather than assumed for arbitrary Linux software.

Integration is designed around native Linux capabilities and standard interfaces rather than dependencies on specific desktop applications. KDE Plasma and Wayland currently serve as the primary desktop environment and display protocol for integration development and validation.

## Native Linux integration

The following areas have received implementation or experimental development work. They are at different stages of integration and validation.

| Functionality | Android component or interface | Linux technology |
|---|---|---|
| Window management | WindowManagerService | KWin, Wayland |
| Graphics composition and presentation | SurfaceFlinger, Hardware Composer | KWin, Wayland, Mesa |
| GPU rendering | Android graphics stack | Mesa, Zink, native Linux GPU drivers |
| Direct Vulkan driver integration | Android Vulkan loader and driver interface | Native Linux Vulkan drivers, glibc/Bionic compatibility layer |
| Graphics buffer management | BufferQueue, BLASTBufferQueue, Gralloc, Mapper | DMA-BUF, GBM, Mesa, DRM |
| Graphics synchronisation | Android graphics fences and presentation mechanisms | Linux sync_file, DRM syncobj, Wayland presentation protocols |
| Pointer, keyboard and touch input | EventHub, InputReader, Android input framework | Wayland, libinput, libxkbcommon |
| Stylus and graphics tablet input | Android input framework | Wayland tablet protocols, libinput |
| Game controllers and peripheral management | Android input and device interfaces | Linux evdev, sysfs, power supply and LED interfaces |
| Audio | AudioFlinger, Audio HAL, AAudio | PipeWire, WirePlumber, ALSA |
| Audio effects | Android audio effects framework | PipeWire, native Linux audio processing |
| Real-time scheduling | SchedulingPolicyService | RTKit, Linux scheduler |
| Media resource scheduling | ResourceManager, cpuset policies | Linux cgroups v2 |
| Audio and video codecs | MediaCodec, Codec2, OpenMAX IL | FFmpeg, VA-API |
| Media extraction | MediaExtractor, Stagefright | libavformat |
| Media parsing | MediaParser | libavformat, native Linux media workers |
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
| Notifications and transient messages | NotificationManager, Android toasts | Freedesktop notification services |
| Screen capture and sharing | MediaProjection, virtual displays | KWin, Wayland, Mesa |
| Device locking and authentication | Keyguard, Android credential interfaces | Linux desktop session locking, native authentication integration |
| External display presentation | Presentation API, DisplayManager | Wayland outputs, native Linux display management |
| Cryptographic key management | Android Keystore, KeyMint | Software cryptography, host-side key custody |
| Call management and legacy VoIP interfaces | Telecom, SIP, RTP | Native Linux networking and audio infrastructure |

### Graphics and window management

Graphics development focuses on replacing Android's original window management and composition implementations with a reduced compatibility infrastructure connected directly to the Linux display system.

The intended architecture removes the need for a separate Android Hardware Composer implementation. Android applications retain the graphical interfaces and functional contracts they require, whilst window presentation, display management and composition are integrated with the Linux compositor.

Individual application windows are managed through native desktop mechanisms. Development also addresses application overlays, system dialogs, accessibility surfaces, virtual displays, screen capture, focus management and protected content.

Further work targets redundant buffer management, allocation, synchronisation and graphics transport mechanisms. DMA-BUF sharing and native Linux graphics infrastructure are used to reduce unnecessary buffer copies, conversions, intermediate objects and communication overhead.

The reduction of HWUI, Skia and their rendering dependencies extends this approach to the earlier stages of the graphics pipeline, including typography, image processing, colour management and GPU rendering. Native Linux libraries are preferred where their integration can preserve Android rendering behaviour and application compatibility.

### Input

Input development replaces substantial parts of Android's original device discovery and input reading infrastructure with direct integration with the Linux desktop and its peripheral interfaces.

Keyboard layouts, pointer events, touch input, stylus events, graphics tablets and game controllers are handled through native Linux mechanisms and translated into the corresponding Android input contracts.

Android-specific event dispatch, application permissions, focus policies and other necessary input semantics are preserved. Further reduction of the dispatch and processing infrastructure is evaluated separately.

### Audio

Audio development includes the normal and low-latency FAST paths, shared MMAP through PipeWire and exclusive MMAP through native ALSA.

The exclusive path is designed to grant exclusive access only when the host can establish ownership of the physical PCM endpoint. Hardware-level exclusivity, real-time scheduling and physical latency remain subject to live validation.

The integration also seeks to delegate audio routing, mixing, scheduling, resource management and device access to native Linux infrastructure without retaining unnecessary parallel Android implementations.

### Multimedia

Multimedia development focuses on direct integration with native Linux libraries and workers, progressively removing redundant Android processing services rather than maintaining parallel Codec2 or OpenMAX IL implementations.

Media extraction, parsing, decoding, encoding, recording and muxing are progressively delegated to native Linux multimedia infrastructure. Redundant intermediate processing and transcoding services are also targeted for removal.

The Android application-facing media interfaces remain necessary for compatibility, including their resource management, permissions, buffer ownership and lifecycle contracts.

### Security

Security integration preserves Android's application permissions, process identities, credential handling and isolation requirements whilst making use of native Linux security infrastructure.

The experimental software KeyMint implementation delegates key-encryption-key custody to the host without claiming hardware-backed security.

Integration with desktop authentication and session locking must preserve Android credential requirements. Native Linux authentication mechanisms are not treated as interchangeable with Android security guarantees unless their equivalence can be demonstrated.

TPM2 integration, biometric authentication and hardware-backed security guarantees require separate qualification.

## Further integration areas

The following areas are candidates for further development or remain at preliminary stages of integration. The Linux technologies listed are potential integration targets, not commitments to a particular implementation.

| Functionality | Android component or interface | Linux technology to investigate |
|---|---|---|
| Application interface rendering | HWUI, Skia, RenderThread | Native Linux Skia, Mesa and graphics libraries |
| Typography and font management | Minikin, Android font infrastructure | HarfBuzz, FreeType, Fontconfig |
| Image processing and colour management | Android graphics and imaging libraries | Native Linux image codecs, colour management libraries |
| Frame scheduling | Choreographer, RenderThread | Wayland presentation feedback, native Linux synchronisation mechanisms |
| Input methods and text composition | Android input method framework | Wayland text-input protocols, IBus, Fcitx5 |
| Storage management | vold, scoped storage | Linux VFS, UDisks2, native filesystem infrastructure |
| Media indexing and thumbnails | MediaProvider | Native Linux file indexing and thumbnail services |
| Power management and suspend | PowerManager, SystemSuspend, Doze | systemd-logind, UPower, cgroups |
| Hardware-backed security and credentials | Android Keystore, KeyMint, Gatekeeper | TPM2, Secret Service, KWallet, where compatible with security contracts |
| Biometric authentication | BiometricPrompt, Android biometric framework | fprintd, native Linux authentication infrastructure |
| Accounts and autofill | AccountManager, Autofill framework | Native account and credential services |
| Accessibility | Android accessibility framework | AT-SPI |
| Background tasks and alarms | JobScheduler, AlarmManager | systemd, Background Portal |
| Appearance and desktop preferences | Android settings framework | Settings Portal, native desktop settings |
| Regional settings | Android locale, time and timezone services | Linux locale and time services |
| Drag and drop and file associations | Android drag-and-drop, intents | Wayland Data Device, XDG MIME, OpenURI Portal |
| Extended notification integration | NotificationManager | Freedesktop notification services and actions |
| System interfaces | SystemUI | Native Linux desktop interfaces |
| Extended screen capture and sharing | MediaProjection | ScreenCast Portal, PipeWire |
| Graphics memory accounting | Memtrack HAL | Linux GPU and memory accounting interfaces |
| System logging and diagnostics | Android logging and diagnostic services | systemd-journald, native Linux diagnostic infrastructure |
| Specialised hardware | Cellular, NFC, TV and other hardware services | ModemManager, PC/SC, Linux DVB and CEC interfaces |
| Protected media | DRM and CAS frameworks | Authorised content protection technologies, where available |

Not all Android functionality has a direct Linux equivalent. Where complete delegation is not possible without compromising compatibility or security, Anhaven seeks to retain the smallest functional Android implementation necessary to preserve the relevant contracts.

## Architectural reduction

Beyond integrating Android functionality with Linux, Anhaven systematically removes redundant Android services, libraries, hardware abstraction layers and system modules.

The project distinguishes between the interfaces required by Android applications and the internal implementations responsible for providing their functionality. Preserving an interface does not necessarily require preserving its original Android implementation.

Current architectural reduction targets include:

- Legacy HIDL and HWBinder infrastructure.
- Redundant Vendor Native Development Kit (VNDK) snapshots and compatibility libraries.
- Hardware Composer implementations.
- Original window management and graphics composition implementations.
- Redundant graphics buffer management, allocation and synchronisation mechanisms.
- Device discovery and input processing infrastructure.
- Redundant audio and multimedia processing services.
- Duplicate graphics, rendering and image processing libraries.
- Unnecessary APEX modules and their dependencies.
- Hardware-specific services and implementations that are not required by the Linux desktop environment.
- Redundant storage, memory management and system service infrastructure.

In the current offline Android 14 development composition, the removal of the audited HIDL/HWBinder infrastructure has reached the point at which no direct dependencies on `libhidlbase.so` remain.

Historical VNDK snapshots have been removed, and the remaining snapshots have been reduced to minimal compatibility sets that preserve the required linker namespaces, binary interfaces and isolation boundaries.

These reductions remain subject to integrated runtime validation. Essential mechanisms, including Binder, the necessary AIDL interfaces and native library isolation, are preserved.

The preferred architectural approach is to eliminate redundant implementations entirely. Where complete removal is not technically possible, their responsibilities are delegated to native Linux infrastructure through minimal compatibility components. Selective reduction is used where the original implementation must remain.

This process also aims to separate Android-version-specific compatibility requirements from the shared Linux integration infrastructure, reducing the development and maintenance effort required to support multiple Android releases.

The intended public architecture consists of the reduced Android environment and its corresponding Linux integration components. Earlier experimental implementations are retained as development references rather than maintained as parallel product architectures.

Components are removed only when their remaining responsibilities have been identified and their replacement or redundancy can be demonstrated without compromising application compatibility, security or performance.

## Development status

Anhaven is under active development. The integrations described above are not a list of fully released features.

Current work focuses on implementing and validating individual components, consolidating them into a unified and reduced Android environment, and subsequently extending the new architecture across the targeted Android versions and hardware configurations.

Development includes reproducible builds, dependency analysis, binary interface verification, component isolation, resource consumption measurements and reversible system modifications.

Experimental implementations are evaluated for functional compatibility, performance, resource consumption and security before being incorporated into the project's intended architecture.

Offline validation, validation within a running Android environment and testing on physical hardware are treated as distinct stages. Successful offline validation does not, by itself, establish complete runtime compatibility.

## Licence

Original Anhaven code is licensed under GPL-3.0-only, except for designated compatibility components licensed under Apache-2.0. Third-party components retain their respective licences and attribution requirements.

Android is a trademark of Google LLC. Anhaven is an independent open-source project and is not affiliated with or endorsed by Google LLC.
