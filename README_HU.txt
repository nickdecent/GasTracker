GASTRACKER – ANDROID APK BUILD CSOMAG

Ez egy natív Android WebView alkalmazás: az alkalmazás felülete és adatkezelése a telefonon fut, a mérések a WebView helyi tárhelyén (localStorage) maradnak. Internet nem kell a naplózáshoz és a grafikonokhoz.

APK készítése GitHub Actions segítségével:
1. Nyisd meg a GitHub Actions fület.
2. Válaszd a „Build GasTracker APK” workflow-t, majd „Run workflow”.
3. A sikeres futás végén a workflow futás oldalának Artifacts részéből töltsd le a „GasTracker-APK” csomagot.
4. Csomagold ki; benne lesz az app-debug.apk. Nyisd meg Androidon, és engedélyezd az adott forrásból történő telepítést.

A debug APK tesztelésre és közvetlen telepítésre alkalmas. Google Play publikáláshoz külön release build és saját aláírókulcs szükséges.

A projekt nem tartalmaz hálózati engedélyt, ezért jelenlegi változata teljesen offline működésű. A külső időjárás-előrejelzés nincs bekötve; a prognózis időjárási szorzóval állítható.
