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
### Drawable
Aby fungovalo tlačítko, musíme do drawable přidat obrázek baseline_add_24.xml.
Kliknout pravém tlačítkem na drawable -> New -> Vector Asset -> Levé kliknutí na obrázek u Clip art: -> Vybrat co chceme -> Uložit

## Vytvoření nového layoutu book.xml
- pravé kliknutí layout -> New -> Layout Resource File

Do nového souboru přidáme textView pro jméno autora, Název knihy, žánru a místo, kde se kniha nachází. Dále přidáme checkBox jestli je kniha zabraná.

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="8dp">


    <TextView
        android:id="@+id/tvBookName"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:text="Název"
        android:textSize="18sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toStartOf="@id/cbBookTaken"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0" />


    <TextView
        android:id="@+id/tvAutor"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Autor"
        android:textSize="14sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/tvType"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="164dp"
        android:text="Žánr"
        android:textSize="14sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="1.0" />

    <TextView
        android:id="@+id/tvPlace"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="56dp"
        android:text="Místo"
        android:textSize="14sp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <CheckBox
        android:id="@+id/cbBookTaken"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zabraná"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:buttonTint="@color/primary"
        />
</androidx.constraintlayout.widget.ConstraintLayout>
```
 

## Vložení nového souboru Library.kt
 - pravé kliknutí com.example.semproject -> New -> Kotlin Class/File -> Class -> napsat název a Enter

```
data class Library(
    val id: String = "", // Identifikátor knihy (pro Firestore)
    var name: String = "" , // Název knihy
    var autor: String = "", //jméno autora
    var place: String = "", //místo, kde se nachází kniha
    var type: String = "", //žánr knihy
    var taken: Boolean = false
)
```

## Vložení nového souboru BookList.kt
- pravé kliknutí com.example.semproject -> New -> Kotlin Class/File -> Class -> napsat název a Enter

```
class BookList (
    private val books: List<Library>, //seznam knih
    private val onBookTaken: (Library) -> Unit //Calback pro změnu stavu
    ) : RecyclerView.Adapter<BookList.BookViewHolder>(){

    inner class BookViewHolder(private val binding: BookBinding) :RecyclerView.ViewHolder(binding.root) {
            fun bind(book: Library) {
                binding.tvBookName.text = book.name
                binding.tvAutor.text = book.autor
                binding.tvType.text = book.type
                binding.tvPlace.text = book.place
                // Temporarily remove the listener to avoid triggering it during binding
                binding.cbBookTaken.setOnCheckedChangeListener(null)
                binding.cbBookTaken.isChecked = book.taken

                // Re-add the listener after setting the checkbox state
                binding.cbBookTaken.setOnCheckedChangeListener { _, isChecked ->
                    book.taken = isChecked
                    onBookTaken(book)
                }
            }
        }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): BookViewHolder {
    val binding = BookBinding.inflate(LayoutInflater.from(parent.context), parent, false)
    return BookViewHolder(binding)
   }

   override fun onBindViewHolder(holder: BookViewHolder, position: Int) {
    holder.bind(books[position])
  }

  override fun getItemCount(): Int = books.size

```

## MainActivity.kt
Do MainActivity.kt přidáme funkce loadBooks, updateBooks, showAddBookDialog a addBook. Zároveň přidáme logiku pro tlačítko přidat knihu. Tato logika se přidá do onCreate.
```
class MainActivity : AppCompatActivity() {
private lateinit var binding: ActivityMainBinding
private val books = mutableListOf<Library>()
private lateinit var bookList: BookList

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)

    bookList = BookList(books) { book -> updateBook(book)}

    binding.recyclerViewBooks.layoutManager = LinearLayoutManager(this)
    binding.recyclerViewBooks.adapter = bookList
        binding.fabAddBook.setOnClickListener {
            showAddBookDialog()
        }

    loadBooks()
}

private fun loadBooks() {
    books.add(Library("1","Velmi anglická vražda","Verity Bright","Lucie","Detektivka",false))
}

private fun updateBook(book: Library) {
        // Tady později napojíme Firestore update
        println("Task updated: ${book.name}, completed: ${book.isTaken}")
}
}

```

```
private fun showAddBookDialog() {
    val builder = AlertDialog.Builder(this)
    builder.setTitle("Přidat knihu")

    val input = EditText(this)
    input.hint = "Název knihy"
    input.inputType = InputType.TYPE_CLASS_TEXT
    builder.setView(input)

    builder.setPositiveButton("Přidat") {_,_ ->
        val bookName = input.text.toString()
        if (bookName.isNotBlank()) {
            addBook(bookName)
        } else {
            Toast.makeText(this, "Kniha nemůže být bez názvu", Toast.LENGTH_SHORT).show()
        }

    }
    builder.setNegativeButton("Zrušit") { dialog, _ ->
        dialog.cancel()
    }

    builder.show()
    }

private fun addBook(name: String) {
    val newBook = Library(
        id = (books.size + 1).toString(),
        name = name,
        autor = "",
        place = "",
        isTaken = false,
        type = ""
    )
    books.add(newBook)
    bookList.notifyItemInserted(books.size - 1)
}
```

Přidáme funkci pro zobrazení dialogového okna, do kterého se zadá nová kniha.
```
private fun showAddBookDialog() {
        val builder = AlertDialog.Builder(this)
        builder.setTitle("Přidat knihu")

        val layout = LinearLayout(this)
        layout.orientation = LinearLayout.VERTICAL

        val inputName = EditText(this)
        inputName.hint = "Název knihy"
        inputName.inputType = InputType.TYPE_CLASS_TEXT
        layout.addView(inputName)

        val inputAuthor = EditText(this)
        inputAuthor.hint = "Autor knihy"
        inputAuthor.inputType = InputType.TYPE_CLASS_TEXT
        layout.addView(inputAuthor)

        val inputPlace = EditText(this)
        inputPlace.hint = "Místo"
        inputPlace.inputType = InputType.TYPE_CLASS_TEXT
        layout.addView(inputPlace)

        val inputType = EditText(this)
        inputType.hint = "Typ knihy"
        inputType.inputType = InputType.TYPE_CLASS_TEXT
        layout.addView(inputType)

        builder.setView(layout)

        builder.setPositiveButton("Přidat") { _, _ ->
            val bookName = inputName.text.toString()
            val bookAuthor = inputAuthor.text.toString()
            val bookPlace = inputPlace.text.toString()
            val bookType = inputType.text.toString()
            if (bookName.isNotBlank()) {
                addBook(bookName, bookAuthor, bookPlace, bookType)
            } else {
                Toast.makeText(this, "Kniha nemůže být bez názvu", Toast.LENGTH_SHORT).show()
            }
        }
        builder.setNegativeButton("Zrušit") { dialog, _ ->
            dialog.cancel()
        }

        builder.show()
    }

```
# FireBase
Vytvoříme projekt **Library** https://console.firebase.google.com/ a postupujeme podle instrukcí.
Jakmile je projekt vytvořený, přidáme do něj aplikaci, pomocí tlačítka **Add App**.

Po dokončení nastavení musíme stáhnout JSON soubor a vložíme potřebné části kódu do aplikace.

V průběhu celého postupu je ve firebase napsáno co dělat.


## Vytvoření kolekce
- Otevřeme Firebase Console (https://console.firebase.google.com/)
- Vybereme svůj projekt.
- Povolíme Firestore

Na levém panelu klikneme na Build -> Firestore Database. 
Klikneme na Create Database a vybereme Start in test mode (testovací režim, povolené čtení i zápis).
Vytvoříme kolekci

Klikneme na Start Collection (Začít kolekci).
Zadáme název kolekce, například books.
Přidáme ukázkový dokument s libovolnými daty.
Klikneme na Save.

## Úprava kódu pro Firebase
Do Mainactivity přidáme inicializaci Firebase.
```
import com.google.firebase.firestore.FirebaseFirestore

private lateinit var firestore: FirebaseFirestore
```

Nezapomenout přidat do OnCreate.
```
firestore = FirebaseFirestore.getInstance()
```
## Úprava funkce addBook
```
    private fun addBook(name: String, autor: String, place: String, type: String) {
        val newBook = Library(
            id = firestore.collection("books").document().id,
            name = name,
            autor = autor,
            place = place,
            type = type,
            taken = false
        )
        firestore.collection("books").document(newBook.id).set(newBook)
            .addOnSuccessListener {
                println("Book added to Firestore: $name")
            }
            .addOnFailureListener { e ->
                println("Error adding book: ${e.message}")
            }
    }
```
## Fukce pro načítání z FireBase
```
    private fun loadBooksFromFirestore() {
        firestore.collection("books").get()
            .addOnSuccessListener { result ->
                books.clear()
                for (document in result) {
                    val book = document.toObject(Library::class.java)
                    books.add(book)
                }
                bookList.notifyDataSetChanged()
                println("Books loaded from Firestore")
            }
            .addOnFailureListener { e ->
                println("Error loading books: ${e.message}")
            }
    }
```
Přidáme funkci pro aktualizaci v reálném čase.
```
   private fun listenToBooksUpdates() {
        firestore.collection("books").addSnapshotListener { snapshots, e ->
            if (e != null) {
                println("Listen failed: ${e.message}")
                return@addSnapshotListener
            }

            books.clear()
            for (document in snapshots!!) {
                val book = document.toObject(Library::class.java)
                books.add(book)
            }
            bookList.notifyDataSetChanged()
        }
    }
```
Nesmíme zapomenout přidat nové funkce do onCreate.

## Mazání  a úprava knih 
Nejprve přidáme do book.xml tlačítko pro mazání  a úpravu záznamů.
Pro kontrolu je vložen celý kód.
```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="8dp">


    <TextView
        android:id="@+id/tvBookName"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:text="Název"
        android:textSize="18sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toStartOf="@id/cbBookTaken"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0" />


    <TextView
        android:id="@+id/tvAutor"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Autor"
        android:textSize="14sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/tvType"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="164dp"
        android:text="Žánr"
        android:textSize="14sp"
        app:layout_constraintBottom_toBottomOf="@id/cbBookTaken"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="1.0" />

    <TextView
        android:id="@+id/tvPlace"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="56dp"
        android:text="Místo"
        android:textSize="14sp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <CheckBox
        android:id="@+id/cbBookTaken"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zabraná"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:buttonTint="@color/primary"
        />


    <Button
        android:id="@+id/btnEdit"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="68dp"
        android:layout_marginEnd="28dp"
        android:layout_weight="1"
        android:text="Upravit"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:backgroundTint="@color/primary"
        />

    <Button
        android:id="@+id/btnDelete"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="68dp"
        android:layout_marginEnd="12dp"
        android:layout_weight="1"
        android:text="Smazat"
        app:layout_constraintEnd_toStartOf="@+id/btnEdit"
        app:layout_constraintTop_toTopOf="parent"
        android:backgroundTint="@color/delete"
        />

</androidx.constraintlayout.widget.ConstraintLayout>
```

Do MainActivity.kt přidáme funkci **deleteBook**.
```
    private fun deleteBook(book: Library) {
        if (book.id.isNotBlank()) {
            val bookRef = firestore.collection("books").document(book.id)
            bookRef.delete()
                .addOnSuccessListener {
                    books.remove(book)
                    bookList.notifyDataSetChanged()
                    println("Book deleted successfully: ${book.name}")
                    Toast.makeText(this, "Smazáno", Toast.LENGTH_SHORT).show()
                }
                .addOnFailureListener { e ->
                    println("Error deleting book: ${e.message}")
                    Toast.makeText(this, "Chyba", Toast.LENGTH_SHORT).show()
                }
        } else {
            println("Error: Book ID is blank")
            Toast.makeText(this, "Kniha nemá ID", Toast.LENGTH_SHORT).show()
        }
    }
```

Abychom nesmazali knihu, kterou nechceme, přidáme dialog pro potvrzení smazání.
```
  private fun confirmDeleteBook(book: Library) {
        val builder = AlertDialog.Builder(this)
        builder.setTitle("Smazat knihu")
        builder.setMessage("Opravdu chcete smazat tuto knihu?")

        builder.setPositiveButton("Ano") { _, _ ->
            deleteBook(book)
        }
        builder.setNegativeButton("Ne") { dialog, _ ->
            dialog.cancel()
        }

        builder.show()
    }
```
Nezapomenou přidat funkce do OnCreate.

Dále přidáme funkci **showEditBookDialog**.
```
 private fun showEditBookDialog(book: Library) {
        val builder = AlertDialog.Builder(this)
        builder.setTitle("Upravit knihu")

        val layout = LinearLayout(this)
        layout.orientation = LinearLayout.VERTICAL

        val inputName = EditText(this)
        inputName.hint = "Název knihy"
        inputName.inputType = InputType.TYPE_CLASS_TEXT
        inputName.setText(book.name)
        layout.addView(inputName)

        val inputAuthor = EditText(this)
        inputAuthor.hint = "Autor knihy"
        inputAuthor.inputType = InputType.TYPE_CLASS_TEXT
        inputAuthor.setText(book.autor)
        layout.addView(inputAuthor)

        val inputPlace = EditText(this)
        inputPlace.hint = "Místo"
        inputPlace.inputType = InputType.TYPE_CLASS_TEXT
        inputPlace.setText(book.place)
        layout.addView(inputPlace)

        val inputType = EditText(this)
        inputType.hint = "Typ knihy"
        inputType.inputType = InputType.TYPE_CLASS_TEXT
        inputType.setText(book.type)
        layout.addView(inputType)

        builder.setView(layout)

        builder.setPositiveButton("Upravit") { _, _ ->
            val bookName = inputName.text.toString()
            val bookAuthor = inputAuthor.text.toString()
            val bookPlace = inputPlace.text.toString()
            val bookType = inputType.text.toString()
            if (bookName.isNotBlank()) {
                book.name = bookName
                book.autor = bookAuthor
                book.place = bookPlace
                book.type = bookType
                updateBook(book)
            } else {
                Toast.makeText(this, "Kniha nemůže být bez názvu", Toast.LENGTH_SHORT).show()
            }
        }
        builder.setNegativeButton("Zrušit") { dialog, _ ->
            dialog.cancel()
        }

        builder.show()
    }

```
## Vyhledávání
Do MainActivity.kt přidáme funkci na vyhledávání.
```
 private fun searchBooks(query: String) {
        if (query.isNotBlank()) {
            firestore.collection("books")
                .whereEqualTo("name", query)
                .get()
                .addOnSuccessListener { result ->
                    books.clear()
                    for (document in result) {
                        val book = document.toObject(Library::class.java)
                        books.add(book)
                    }
                     bookList.notifyDataSetChanged()
                    println("Books loaded from Firestore")
                }
                .addOnFailureListener { e ->
                    println("Error loading books: ${e.message}")
                }
        } else {
            // Pokud je vyhledávací dotaz prázdný, načtěte všechny knihy
            loadBooksFromFirestore()
        }
    }
```
Dále upravíme activity_main.xml.
- přidáme textView s názvem Knihovna, zarovnáme na střed
- přidáme editText pro vyhledávání
```
  <TextView
        android:id="@+id/headerTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="152dp"
        android:layout_marginTop="16dp"
        android:text="Knihovna"
        android:textAlignment="center"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <EditText
        android:id="@+id/searchEditText"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="Vyhledávání"
        android:layout_marginTop="8dp"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="16dp"
        app:layout_constraintTop_toBottomOf="@id/headerTitle"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

```