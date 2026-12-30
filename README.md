# La mia Biblioteca — download

Catalogo personale di libri per **Windows** e **Android**. Aggiungi un libro con il codice a barre,
l'ISBN, il titolo o un link: l'app recupera da Internet dati e copertina, poi lo organizza
(generi, tag, serie, collezioni), mostra statistiche e tiene traccia di letture, prestiti e desideri.
In libreria ti dice al volo se un libro ce l'hai già, ti aiuta a scegliere cosa leggere tra i libri
che hai e colora su una mappa i paesi dei tuoi autori.
Esporta in CSV, Excel, Word, PDF e fa backup completi, anche automatici.
In italiano, inglese, spagnolo, francese, tedesco e portoghese, con una guida illustrata
integrata (icona **?** in alto o tasto F1).

## ⬇️ Scarica

| | Download diretto (ultima versione) | Note |
|---|---|---|
| **Windows** 10 / 11 (64 bit) | **[Biblioteca-Setup.exe](https://github.com/andrewsVsCodeGIT/La-mia-Biblioteca-download/releases/latest/download/Biblioteca-Setup.exe)** | installer, ~150 MB |
| **Android** 7.0 o successivo | **[Biblioteca.apk](https://github.com/andrewsVsCodeGIT/La-mia-Biblioteca-download/releases/latest/download/Biblioteca.apk)** | ~27 MB |
| **Android** da Google Play | **[Installa da Google Play](https://play.google.com/store/apps/details?id=app.labiblioteca.android)** | aggiornamenti automatici |

Note di versione e versioni precedenti: **[Releases](../../releases)**.

Questo repository contiene solo i file da scaricare: il codice sorgente non è pubblico.

## Windows
1. Scarica ed esegui `Biblioteca-Setup.exe`.
2. L'eseguibile non è firmato digitalmente, quindi Windows può mostrare l'avviso
   **"Windows ha protetto il PC"** (SmartScreen): fai clic su **Ulteriori informazioni → Esegui comunque**.
3. Scegli se installare **solo per te** (senza diritti di amministratore) o **per tutti gli utenti**.
4. Al primo avvio scegli dove tenere i libri: una **nuova biblioteca su questo PC** oppure il
   **collegamento a Biblioteca Desktop su un altro PC**.

Gli aggiornamenti si installano sopra la versione precedente: biblioteche e impostazioni restano.
I libri si trovano in `Documenti\Biblioteca Desktop`.

## Android
Il modo più semplice è installare l'app da **[Google Play](https://play.google.com/store/apps/details?id=app.labiblioteca.android)**:
si aggiorna da sola. In alternativa puoi installare il file APK:

1. Scarica `Biblioteca.apk` sul telefono e aprilo (da Download, File o Drive).
2. Android chiede di consentire l'installazione di app da **origini sconosciute** per l'app con cui
   apri il file: consentila.
3. **Google Play Protect** può avvisare che lo sviluppatore non è noto: tocca **Installa comunque**.

All'apertura scegli se creare una **biblioteca sul telefono** (funziona anche senza PC; per
recuperare dati e copertina dall'ISBN serve Internet) o **collegarti a Biblioteca Desktop sul PC**
(con Tailscale e il QR mostrato dal PC).

⚠️ Disinstallando l'app le biblioteche salvate sul telefono vengono cancellate: fai ogni tanto un
backup da **Impostazioni → Backup e strumenti**, oppure attiva lì il **backup automatico** (Google Drive e/o una
cartella del telefono). Lo stesso file ZIP si può importare sul PC e viceversa.

## Verifica dei file (facoltativa)
Ogni release riporta l'impronta **SHA-256** dei file. Su Windows puoi confrontarla con:
```powershell
Get-FileHash .\Biblioteca-Setup.exe -Algorithm SHA256
```

## Privacy
Informativa sulla privacy: [PRIVACY.md](PRIVACY.md).
