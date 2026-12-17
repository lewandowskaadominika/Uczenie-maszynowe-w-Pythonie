# Przewidywanie ryzyka długotrwałego pobytu zwierząt w schroniskach z wykorzystaniem algorytmów uczenia maszynowego

Projekt na zajęcia z przedmiotu Uczenie maszynowe w Pythonie (Politechnika Gdańska, 2026).

## O projekcie
Celem jest zbudowanie modelu klasyfikacji binarnej, który na podstawie danych z momentu przyjęcia zwierzęcia do schroniska Austin Animal Center przewidzi, czy zostanie ono w nim dłużej niż 90 dni (`target_90d = 1`). Może to pomóc w szybszym wytypowaniu zwierząt, które trudniej znajdują dom.

## Dane
Korzystamy ze zbioru [Austin Animal Center Shelter Intakes and Outcomes](https://www.kaggle.com/datasets/aaronschlegel/austin-animal-center-shelter-intakes-and-outcomes) z Kaggle.
- Rozmiar przed czyszczeniem: 79 672 wiersze, 41 kolumn (po usunięciu duplikatów: 79 637).
- Klasa pozytywna (`target_90d = 1`, pobyt > 90 dni): 2 617 przypadków (3,29%).
- Główna metryka: F1-score (pomocniczo ROC-AUC i macierz pomyłek), bo klasy są mocno niezbalansowane.

## Pliki w repozytorium
- `Przewidywanie_ryzyka_długotrwałego_pobytu_w_schronisku.ipynb` – główny notebook z analizą, czyszczeniem danych i przygotowaniem pod modele
- `raport.pdf` – raport końcowy z projektu
- `requirements.txt` – wymagane biblioteki i ich wersje
- `dane/Aac shelter.zip` – spakowany zbiór danych
- `.gitignore`

## Uruchomienie
1. Sklonować repozytorium:
   `git clone https://github.com/lewandowskaadominika/Uczenie-maszynowe-w-Pythonie.git`
2. Zainstalować zależności:
   `pip install -r requirements.txt`
3. Otworzyć notebook i uruchomić wszystkie komórki od góry do dołu (*Restart & Run All*). Dane są już w folderze `dane/`.
