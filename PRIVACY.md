# Informativa sulla privacy — La mia Biblioteca

*Ultimo aggiornamento: 30 dicembre 2026* · [English version below](#privacy-policy--la-mia-biblioteca)

Questa informativa riguarda l'app **La mia Biblioteca** per Android (pacchetto
`app.labiblioteca.android`) e il programma **Biblioteca Desktop** per Windows.

## In breve
- Non serve un account e non ci sono pubblicità né strumenti di tracciamento.
- I tuoi libri e tutti i dati che inserisci restano **sul tuo dispositivo**: lo sviluppatore non li
  riceve e non può vederli.
- Internet viene usato solo per cercare i dati e le copertine dei libri.

## Dati salvati sul dispositivo
Le biblioteche (libri, note, citazioni, voti, prestiti con i nomi di chi ha preso un libro in
prestito, copertine, impostazioni ed eventuale password) sono salvate nella memoria privata
dell'app sul telefono o nella cartella `Documenti\Biblioteca Desktop` sul PC. Non vengono inviate
allo sviluppatore né a terzi. Restano finché non elimini la biblioteca o disinstalli l'app
(disinstallando l'app Android le biblioteche del telefono vengono cancellate, tranne le copie di
backup che hai salvato altrove).

## Ricerche di libri online
Quando cerchi un libro (per codice a barre, ISBN, titolo o link), l'ISBN o il testo cercato vengono
inviati, tramite connessione cifrata HTTPS, ai servizi che forniscono i dati e le copertine:
Google Books (Google), Open Library (Internet Archive), AbeBooks, Amazon e Altroconsumo. Come per
qualsiasi richiesta web, questi servizi ricevono anche l'indirizzo IP del dispositivo. La ricerca
avviene solo quando la avvii tu; i libri si possono anche inserire a mano, senza ricerche online.

## Il giro del mondo in libri
Se apri «Il giro del mondo in libri» (in Statistiche) e scegli di trovare i paesi degli autori,
l'app invia a **Wikidata** (Wikimedia Foundation), tramite HTTPS, solo i nomi degli autori dei tuoi
libri: nessun titolo, nota o altro dato della biblioteca. I paesi trovati restano salvati nella
biblioteca. Come per qualsiasi richiesta web, Wikidata riceve anche l'indirizzo IP del dispositivo.
Finché non scegli di usare questa funzione non viene inviato nulla.

## Fotocamera
La fotocamera serve solo a leggere i codici a barre dei libri e, se lo scegli, a fotografare una
copertina. Le immagini sono elaborate sul dispositivo e non vengono inviate allo sviluppatore.
La lettura dei codici usa la libreria **Google ML Kit**, che può inviare a Google dati tecnici
anonimi di diagnostica (modello del dispositivo, versione del sistema e dell'app, prestazioni,
un identificativo legato all'installazione), secondo le
[norme di Google](https://developers.google.com/ml-kit/android-data-disclosure). Le immagini della
fotocamera non vengono inviate.

## Collegamento a Biblioteca Desktop
Se colleghi il telefono alla biblioteca sul tuo PC, i dati viaggiano direttamente tra i tuoi
dispositivi (anche tramite Tailscale, se lo usi). Lo sviluppatore non ha accesso a questo
collegamento.

## Backup ed esportazioni
I file di backup ed esportazione (ZIP, Excel, Word, PDF, CSV, JSON, immagini) vengono creati quando
li richiedi e li salvi o condividi dove scegli tu.

Il **backup automatico** è facoltativo e resta spento finché non lo attivi:
- sul telefono le biblioteche possono essere incluse nel backup di Android sul tuo account Google
  Drive, gestito da Google secondo le sue norme: lo sviluppatore non vi ha accesso;
- sul telefono puoi anche far salvare ogni settimana una copia ZIP in una cartella che scegli tu;
- sul PC una copia ZIP viene salvata periodicamente nella cartella che scegli (per esempio una
  cartella sincronizzata con OneDrive).

## Notifiche e widget
Gli avvisi dei prestiti in ritardo sono facoltativi: sono notifiche programmate sul dispositivo e
non inviano nulla in rete. Il widget della schermata Home mostra il libro che stai leggendo usando
i dati salvati sul telefono.

## Minori
L'app non è rivolta a bambini di età inferiore ai 13 anni e non raccoglie consapevolmente dati
che li riguardano.

## Modifiche e contatti
Eventuali modifiche a questa informativa saranno pubblicate in questa pagina con una nuova data.
Per domande scrivi tramite il [modulo di contatto](https://andrewsebastiano.altervista.org/contatti/).

---

# Privacy policy — La mia Biblioteca

*Last updated: 30 December 2026*

This policy covers the Android app **La mia Biblioteca** (package `app.labiblioteca.android`) and
the Windows program **Biblioteca Desktop**.

## In short
- No account is needed, and there are no ads or tracking tools.
- Your books and everything you enter stay **on your device**: the developer does not receive
  them and cannot see them.
- The internet is used only to look up book details and covers.

## Data stored on your device
Libraries (books, notes, quotes, ratings, loans including the names of borrowers, covers,
settings and an optional password) are stored in the app's private storage on the phone, or in
the `Documents\Biblioteca Desktop` folder on the PC. They are not sent to the developer or to
third parties. They remain until you delete the library or uninstall the app (uninstalling the
Android app deletes the libraries stored on the phone, except backup copies you saved elsewhere).

## Online book lookups
When you look up a book (by barcode, ISBN, title or link), the ISBN or the search text is sent
over an encrypted HTTPS connection to the services that provide book details and covers: Google
Books (Google), Open Library (Internet Archive), AbeBooks, Amazon and Altroconsumo. As with any
web request, these services also receive the device's IP address. Lookups only happen when you
start them; books can also be entered manually without any online lookup.

## Around the world in books
If you open "Around the world in books" (in Statistics) and choose to find the authors' countries,
the app sends **Wikidata** (Wikimedia Foundation), over HTTPS, only the names of the authors of
your books: no titles, notes or other library data. The countries found stay saved in the
library. As with any web request, Wikidata also receives the device's IP address. Nothing is sent
until you choose to use this feature.

## Camera
The camera is used only to read book barcodes and, if you choose, to photograph a cover. Images
are processed on the device and are not sent to the developer. Barcode reading uses the
**Google ML Kit** library, which may send Google anonymous technical diagnostics (device model,
system and app version, performance metrics, a per-installation identifier) under
[Google's terms](https://developers.google.com/ml-kit/android-data-disclosure). Camera images are
not sent.

## Connection to Biblioteca Desktop
If you connect your phone to the library on your own PC, data travels directly between your
devices (also through Tailscale, if you use it). The developer has no access to this connection.

## Backups and exports
Backup and export files (ZIP, Excel, Word, PDF, CSV, JSON, images) are created when you ask for
them, and are saved or shared wherever you choose.

**Automatic backup** is optional and stays off until you turn it on:
- on the phone, libraries can be included in Android's backup to your Google Drive account,
  handled by Google under its terms: the developer has no access to it;
- on the phone you can also have a ZIP copy saved every week to a folder you choose;
- on the PC a ZIP copy is saved periodically to the folder you choose (for example a folder synced
  with OneDrive).

## Notifications and widget
Reminders for overdue loans are optional: they are notifications scheduled on the device and send
nothing over the network. The Home screen widget shows the book you are reading using the data
stored on the phone.

## Children
The app is not directed at children under 13 and does not knowingly collect data about them.

## Changes and contact
Any changes to this policy will be published on this page with a new date.
For questions, use the [contact form](https://andrewsebastiano.altervista.org/contatti/).
