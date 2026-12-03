
# Anhaven

**Android applications on Linux through rootless containers and native system integration.**

Anhaven is an open-source project that aims to transform Android into a deeply integrated application environment within Linux. It is designed to run Android applications in rootless containers, without a virtual machine, and integrate them as naturally as possible with the Linux desktop, including individual application windows.

Starting from official Android Generic System Images (GSIs), Anhaven progressively adapts the internal architecture of Android to take advantage of the services, libraries and infrastructure already available on Linux. Rather than maintaining two independent implementations of equivalent functionality, the project seeks to replace redundant Android components while preserving the interfaces, behaviour and security contracts expected by Android applications.

This approach combines system-level integration, API translation, binary compatibility and native Linux interoperability. Its objective is to retain only the Android components necessary for application compatibility and delegate as much functionality as technically possible to the host system.

The project targets Android 10–17, with Android 14 currently serving as the primary platform for advanced integration development and validation.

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
| GPU rendering | Android graphics stack | Mesa, Venus, Zink |
| Direct Vulkan driver integration | Android Vulkan loader and driver interface | Native Linux Vulkan drivers, experimental glibc/Bionic compatibility layer |
| Pointer and keyboard input | Android input framework | Wayland |
| Audio | AudioFlinger, Audio HAL | PipeWire, WirePlumber |
| Audio effects | Android audio effects framework | PipeWire, native Linux audio processing |
| Audio and video codecs | Codec2, OpenMAX IL | FFmpeg, VA-API |
| Media extraction | MediaExtractor | libavformat |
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
| Memory management | LMKD | Linux cgroups, PSI |
| Performance hints | Power HAL | power-profiles-daemon |
| Clipboard integration | Android clipboard services | Wayland clipboard mechanisms |

## Further integration areas

The following areas are candidates for further development or investigation. Dedicated integration work in these areas has either not started or remains limited to basic implementations, related infrastructure or preliminary experiments. The Linux technologies listed are potential integration targets, not commitments to a particular implementation.

| Functionality | Android component or interface | Linux technology to investigate |
|---|---|---|
| Input methods and text composition | Android input method framework | Wayland text-input protocols, IBus, Fcitx5 |
| Storage management and media indexing | vold, MediaProvider, scoped storage | Linux VFS, UDisks2, KIO |
| Power management and suspend | PowerManager, SystemSuspend, Doze | systemd-logind, UPower, cgroups |
| Hardware-backed security and credentials | Android Keystore, KeyMint, Gatekeeper | TPM2, Secret Service, KWallet, where compatible with security contracts |
| Accounts and autofill | AccountManager, Autofill framework | Native account and credential services |
| Accessibility | Android accessibility framework | AT-SPI |
| Background tasks and alarms | JobScheduler, AlarmManager | systemd, Background Portal |
| Fonts and appearance | Android font and settings frameworks | Fontconfig, FreeType, Settings Portal |
| Regional settings | Android locale, time and timezone services | Linux locale and time services |
| Drag and drop and file associations | Android drag-and-drop, intents | Wayland Data Device, XDG MIME, OpenURI Portal |
| Notifications and actions | NotificationManager | Freedesktop notification services |
| Screen capture and sharing | MediaProjection | ScreenCast Portal, PipeWire |
| Graphics memory accounting | Memtrack HAL | Linux GPU and memory accounting interfaces |
| Telephony and specialised hardware | Telecom, cellular, NFC, biometrics, TV and other hardware services | ModemManager, PC/SC, fprintd, Linux DVB and CEC interfaces |
| Protected media | DRM and CAS frameworks | Authorised content protection technologies, where available |

Not all Android functionality has a direct Linux equivalent. Where delegation is not possible without compromising compatibility or security, the necessary Android implementation is retained.

## Development status

Anhaven is under active development. The integrations described above are not a list of fully released features. Current work focuses on validating individual components, consolidating them into a reduced Android environment and extending compatibility across supported Android versions and hardware configurations.

Experimental implementations are evaluated for functional compatibility, performance, resource consumption and security before being incorporated into the project's intended architecture.

## Licence

Original Anhaven code is licensed under GPL-3.0-only, except for designated compatibility components licensed under Apache-2.0. Third-party components retain their respective licences and attribution requirements.

Android is a trademark of Google LLC. Anhaven is an independent open-source project and is not affiliated with or endorsed by Google LLC.
