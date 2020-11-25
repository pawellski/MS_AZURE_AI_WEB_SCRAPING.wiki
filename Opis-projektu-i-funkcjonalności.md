# Opis projektu i funkcjonalności
## Opis projektu
Projekt polega na napisaniu algorytmu, identyfikującego elementy interaktywne dowolnie wybranej strony internetowej oraz zaimplementowaniu go w technologii udostępnionej przez Microsoft Azure. Finalnym efektem projektu powinny być:
* Odpowiednio spreparowany zestaw danych treningowych umożliwiających utworzenie modelu wykorzystywanego przez algorytm.
* Gotowy wytrenowany model.
* Algorytm w formie reużywalnego kodu napisanego w języku Python.

Dodatkowo algorytm zostanie poddany testowi na wybranym przez klienta sklepie internetowym w celu weryfikacji jego poprawnego działania.


## Wymagania projeku
### Wymagania funkcjonalne
* System będzie pobierać adres strony internetowej, a następnie zawracać interaktywne elementy z danej strony w określonej przez klienta formie.
* System będzie pozyskiwać dane za pomocą web scrapingu, następnie będzie je przetwarzać oraz zapisywać otrzymane wyniki w bazie danych.

### Wymagania niefunkcjonalne
* System będzie działać na platformie MS Azure.
* System będzie oparty na języku Python.
* System będzie w stanie przetworzyć dowolną stronę internetową.
* System będzie się opierał o dwa moduły - moduł gromadzący dane oraz moduł wykorzystujący te dane na wytrenowanym modelu.