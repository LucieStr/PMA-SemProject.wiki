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