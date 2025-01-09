# Knihovna s cloud databází
- pro tuto semestrální práci se využívá Android Studio (xml, kotlin)
- cloudová databáze je Firebase. Firebase je od společnosti Google, která umožňuje vývojářům ukládat a synchronizovat data v reálném čase mezi klienty. Je ideální pro mobilní a webové aplikace díky své jednoduchosti a škálovatelnosti.

## Nastavení Gradle
```
    buildFeatures {
        viewBinding = true
    }
```
```
android {
    namespace = "com.example.semproject"
    compileSdk = 35
```