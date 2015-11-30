#Moduły

##backgammon.py

Główny plik uruchomieniowy. Obsługuje GUI, jak i system do testów.

##backgammon.bots.\*

Przykładowe boty grające w Backgammona:

- backgammon.bots.doors - stara się nie pozostawiać pionków samotnych tak, żeby
	nie dało się ich zbić

- backgammon.bots.killer - stara się zbijać pionki przeciwnika

- backgammon.bots.push\_forward - stara się iść naprzód

- backgammon.bots.random - losuje ruch

- backgammon.bots.random\_tactic - przed grą losuje podzbiór z powyższych
	taktyk i się go trzyma

##backgammon.model.\*

Cała mechanika gry.

Plansza jest reprezentowana jako lista int-ów, gdzie dodatnia wartość oznacza,
że pole okupowane jest przez białe pionki, ujemna zaś, że przez czarne. Wartość
bezwzględna wyznacza liczbę pionków na danym polu.

##backgammon.gui.\*

Obsługuje interfejs graficzny gry. Wspiera grę z wykorzystaniem botów, jak i
ludzi. W przypadku gry samych botów, nie blokuje gry. Działa, jak tryb
obserwatora.

##backgammon.judge.\*

Obsługuję grę bez interfejsu graficznego. Zwraca wynik rozgrywki (kolor
wygranego gracza)

##run\_forever.sh, interpret.py

Programy pomocnicze do automatyzacji rozgrywek
