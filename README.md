# My Life Planner

A magyar nyelvű, helyi adattárolású Android élet- és egészségtervező első verziója.

## Funkciók
- menstruációs ciklus kezdőnapja, ciklushossz és becsült következő menstruáció
- ciklushoz kapcsolódó tünet- és megjegyzésnapló
- eseménynaptár előzetes értesítési idővel
- vérnyomás- és pulzusnapló
- testsúlynapló
- gyógyszer-emlékeztetők
- vízfogyasztás és napi cél
- hangulatnapló
- JSON adatmentés/export

## Android APK készítése GitHub Actions segítségével
1. Töltsd fel a projekt teljes tartalmát a GitHub-repód gyökérkönyvtárába.
2. Nyisd meg a repóban az **Actions** fület.
3. Válaszd a **Build Android APK** munkafolyamatot, majd a **Run workflow** lehetőséget.
4. A sikeres futás végén nyisd meg a futást, és az **Artifacts** részből töltsd le a `my-life-planner-debug-apk` csomagot.
5. Csomagold ki, majd telepítsd az `app-debug.apk` fájlt az Android telefonra.

## Megjegyzések
- Az adatok a telefonon, a WebView helyi tárhelyén maradnak. Az alkalmazás eltávolítása vagy adattörlés adatvesztést okozhat; használd a JSON exportot.
- Az értesítésekhez Androidon engedélyt kell adni. Az Android gyártói energiatakarékossági beállításai késleltethetik az értesítéseket.
- A gyógyszer- és eseményértesítők egyszerű első verziók. A gyógyszer-emlékeztető napi ismétlődése és az értesítések megbízhatósága további eszköztesztelést igényel.
- A ciklus-előrejelzés becslés, nem fogamzásgátló módszer vagy diagnózis.
- Ez jelenleg debug APK-t készít, nem Play Áruházba szánt aláírt kiadást.
