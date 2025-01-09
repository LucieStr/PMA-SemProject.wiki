# Knihovna s cloud databází
- pro tuto semestrální práci se využívá Android Studio (xml, kotlin)
- cloudová databáze je Firebase. Firebase je od společnosti Google, která umožňuje vývojářům ukládat a synchronizovat data v reálném čase mezi klienty. Je ideální pro mobilní a webové aplikace díky své jednoduchosti a škálovatelnosti.

## Nastavení Gradle
Do build.gradle.kts (Mdule:App) přidáme viewBinding a přenastavíme compileSdk na 35.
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
## Nastavení barev
V souboru colors.xml nastavíme barvy, které chceme využívat v naší aplikaci. Nastavíme barvu pro tlačítka přidat, upravit, smazat. Barvy se mohou upravovat v průběhu.
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="black">#FF000000</color>
    <color name="white">#FFFFFFFF</color>
    <color name="primary">#50A3EF</color>
    <color name="delete">#F25555</color>
    <color name="add">#99C9E4</color>

</resources>
```
## Activity_main
Do activity_main.xml přidáme RecyklerView pro zobrazování knížek. Poté přidáme tlačítko (FloatingActionButton), kterým se budou přidávat knihy.

```
    <!-- RecyclerView for displaying the list of books -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewBooks"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:padding="8dp"
        app:layout_constraintBottom_toTopOf="@+id/fabAddBook"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/searchEditText"
        tools:listitem="@layout/book" />

```
```
    <!-- FloatingActionButton for adding a new book -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddBook"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="16dp"
        android:contentDescription="Add Book"
        android:src="@drawable/baseline_add_24"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:backgroundTint="@color/add"/>
```