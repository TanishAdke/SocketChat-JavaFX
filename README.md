# SocketChat-JavaFX

A lightweight LAN chat application built with **Java**, **TCP sockets**, and **JavaFX**, allowing multiple devices on the same local network to message in real time — no external server or internet access required.

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/UI-JavaFX%2017%2B-437291?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)

---

## Features

- Real-time local network (LAN) messaging over TCP sockets
- Host or join chat sessions dynamically
- Multi-client server support using Java threads
- Cross-platform JavaFX GUI (Windows, macOS, Linux)
- Clean separation between CLI (`ChatServer`, `ChatClient`) and GUI (`ChatServerGUI`, `ChatClientGUI`) classes

## Requirements

- **JDK 17+** (e.g., [Eclipse Adoptium](https://adoptium.net/))
- **JavaFX SDK 17+** (e.g., [openjfx.io](https://openjfx.io/) — tested with `25.0.1`)

## Running Locally

Replace the `--module-path` with your local JavaFX SDK `lib` folder:

**Start Server GUI:**
```powershell
java --module-path "C:\javafx-sdk-25.0.1\lib" --add-modules javafx.controls --enable-native-access=javafx.graphics -Dprism.order=sw -Dprism.forceGPU=false ChatServerGUI
```

**Start Client GUI:**
```powershell
java --module-path "C:\javafx-sdk-25.0.1\lib" --add-modules javafx.controls --enable-native-access=javafx.graphics -Dprism.order=sw -Dprism.forceGPU=false ChatClientGUI
```

## License

Licensed under the [MIT License](LICENSE).
