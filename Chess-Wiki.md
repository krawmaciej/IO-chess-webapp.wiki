1. Skład grupy: Jarosław Czerwik, Oleksandr Galyuk, Maciej Krawczyk
1. Temat projektu: Gra w szachy
1. Rodzaj aplikacji: webowa - mobile friendly
1. Języki programowania: C#, JavaScript
1. Krótki opis funkcjonalności:
   * standardowa gra w szachy dla dwóch graczy,
   * obsługa wielu rozgrywek np. dla 10 graczy będzie 5 rozgrywek,
   * wymaganie rejestracji, każdy gracz ma swoje konto i żeby rozpocząć grę musi:
     * wcisnąć przycisk "Graj" - serwer czeka na kolejnego gracza, który zrobi to samo, wtedy dla tych graczy rozpoczyna się gra,
     * lub wyświetlić listę aktywnych użytkowników i wysłać drugiemu graczowi zaproszenia do wspólnej gry,
   * tablica z historią wszystkich rozegranych gier (np. do 100 ostatnich gier), wiersz zawiera nazwy graczy którzy ze sobą grali, czas gry i który z nich wygrał,
   * ranking graczy (na podstawie systemu Elo), wiersz zawiera nazwę gracza, ilość rozegranych gier, w tym zwycięstw i przegranych.