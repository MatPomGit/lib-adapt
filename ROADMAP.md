# lib-adapt: roadmapa

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

## Punkt wyjścia

0.1.0 Kotlin/JVM: niemutowalny monitor recovery z progami i cenzurowaniem na granicy czasu. Jest osobny workflow Kotlin.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main f35f59264a](https://github.com/MatPomGit/lib-adapt/commit/f35f59264a1ebadb63d6b699d3fe86c5e4476225) · [README](https://github.com/MatPomGit/lib-adapt/blob/f35f59264a1ebadb63d6b699d3fe86c5e4476225/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-adapt/blob/f35f59264a1ebadb63d6b699d3fe86c5e4476225/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-adapt/blob/f35f59264a1ebadb63d6b699d3fe86c5e4476225/src/main/kotlin/org/matpomgit/adapt/RecoveryMonitor.kt).

## Kolejność realizacji

1. **Pierwsze zadanie.** Przypiąć JDK/Gradle według repozytorium i uruchomić `gradle test jar`. Zweryfikować stabilność, zerwanie serii, dokładny deadline, przepełnienie i przejścia stanów końcowych.
2. **Weryfikacja.** Zainstalować lokalny artefakt Maven w jednym dotychczasowym adapterze i porównać przebieg stanów na wspólnych danych testowych. JAR nie może zawierać historycznych snapshotów.
3. **Odbiór i dalszy zakres.** Udokumentować granicę mechanizmu: monitor stanu, nie reguły punktacji badania ani przydział uczestników. Przegląd licencji przed dystrybucją.

## Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
