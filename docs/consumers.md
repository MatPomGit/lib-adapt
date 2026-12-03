# Odbiorcy i zależności

`app-regulation-mobile @ 4023becd6dac1ea7c0a5413c25f171266f1c22fb` używa Kotlinowego monitora recovery z `lib-adapt @ dc1602097b4feaf5f9cf9b103a18013ab787c746` w cyklu sesji. [CI Android](https://github.com/MatPomGit/app-regulation-mobile/actions/runs/46293574242) potwierdza zbudowanie JAR i testy pięciu wariantów. Wynik nie dowodzi walidacji fizycznego urządzenia ani trafności miary.

Przy zmianie API zachować istniejące przypięcie odbiorcy do czasu regresji u aplikacji. Punktacja i decyzje badawcze pozostają poza biblioteką.
