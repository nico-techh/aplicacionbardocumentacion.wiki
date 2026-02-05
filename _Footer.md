Guía de Despliegue — Android e iOS



1. Introducción

Esta guía explica de forma sencilla cómo desplegar la aplicación Flutter en dispositivos Android e iOS.  
El objetivo es poder ejecutar la app en móviles reales o emuladores y generar las versiones finales de la aplicación.

La aplicación está desarrollada en Flutter, por lo que el proceso de despliegue es similar en ambas plataformas.

---

2. Requisitos generales

Antes de realizar el despliegue es necesario tener instalado:

- Flutter SDK
- Dart SDK (incluido con Flutter)
- Git
- Visual Studio Code o Android Studio

Para comprobar que Flutter está correctamente instalado, ejecutar:

```bash
flutter doctor
Este comando mostrará si falta algún componente necesario para Android o iOS.

3. Despliegue en Android
3.1 Requisitos para Android
Android Studio instalado

Android SDK configurado

Emulador Android o dispositivo físico

Depuración USB activada (si se usa móvil real)

3.2 Ejecutar la aplicación en Android
Abrir el proyecto Flutter.

Iniciar un emulador Android o conectar un móvil por USB.

Ejecutar el comando:

flutter run
La aplicación se instalará y ejecutará automáticamente en el dispositivo seleccionado.

3.3 Generar APK de la aplicación
Para generar el archivo instalable (APK):

flutter build apk
El archivo generado se encuentra en:

build/app/outputs/flutter-apk/app-release.apk
Este archivo puede instalarse manualmente en cualquier dispositivo Android.

4. Despliegue en iOS
4.1 Requisitos para iOS
Ordenador con macOS

Xcode instalado

Cuenta de Apple Developer

iPhone físico o simulador de iOS

4.2 Ejecutar la aplicación en iOS
Abrir el proyecto iOS desde la carpeta del proyecto:

open ios/Runner.xcworkspace
Seleccionar un simulador o un iPhone conectado.

Ejecutar la aplicación desde Xcode o con el comando:

flutter run
4.3 Generar versión iOS
Para generar la versión final de la aplicación:

flutter build ios
Nota: Para publicar la aplicación en la App Store, es necesario configurar certificados, perfiles y firmar la app desde Xcode.

5. Conclusión
El despliegue en Android e iOS es sencillo gracias a Flutter, ya que permite usar el mismo código para ambas plataformas.
Siguiendo estos pasos, la aplicación puede ejecutarse en móviles reales o generar archivos listos para su distribución.

