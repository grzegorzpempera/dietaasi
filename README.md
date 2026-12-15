# DietaAsi — GitHub Pages
Aplikacja statyczna w HTML i JavaScript, bez serwera danych i bez kont użytkowników. Na stronę trafiają wyłącznie funkcje i ogólnodostępna baza przepisów. Paragony, pomiary, plan, spiżarnia i ustawienia są zapisywane lokalnie przez przeglądarkę. Nie synchronizują się automatycznie między urządzeniami. W ustawieniach można wyeksportować kopię JSON. Nie wrzucaj kopii ani paragonów do repozytorium.

Opublikuj `index.html` i pusty `.nojekyll` w katalogu głównym osobnego repozytorium `dietaasi`. Następnie GitHub → Settings → Pages → Deploy from a branch → main / (root) → Save. Dostępność sprawdź po zakończeniu wdrożenia w zakładce Pages.

Aby uzupełnić jadłospis, wybierz **Dieta → Zaplanuj okres**, zakres do 31 dni, pory posiłków i czas gotowania obiadów. Sprawdź podgląd przed zapisem. Dotychczasowe dania, posiłki odhaczone i blokady zostają. Planer uwzględnia wykluczenia ustawione w aplikacji, ale nie zastępuje sprawdzania etykiet produktów.

Aby zachować ikonę na ekranie głównym, opublikuj również `manifest.webmanifest`, `dietaasi-192.png` i `dietaasi-512.png` w tym samym katalogu. Zaktualizowana ikona może wymagać ponownego dodania skrótu.
