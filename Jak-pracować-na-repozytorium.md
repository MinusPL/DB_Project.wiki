# Jak pracować na repozytorium

W celu zapewnienia w pełni sprawnego i płynnego rozwoju projektu oraz uniknięcia niepotrzebnych problemów zamieszczam tutaj kilka zasad, które powinny obowiązywać na repozytorium.
* Nie pracujemy na branchu master.
* Każda nowa funkcjonalność lub poprawka błędu powinna zostać utworzona na nowym branchu, co ułatwi późniejsze mergowanie oraz pozwoli uniknąć zbędnych konfliktów.
* Nazwy commitów powinny być krótkie i treściwe, np. "Dodano widok A", ułatwi to wyszukiwanie zmian i ewentualny proces szukania błędów.
* Każda ukończona zmiana zostaje zwieńczona wysłaniem pull requesta, który później jest przez jedną osobę sprawdzany oraz ostatecznie mergowany do brancha master.
* Proszę nie wykonywać mergów na branch master na własną rękę.
* Po zakończeniu pracy na danym branchu należy go usunąć w celu utrzymania jak najmniejszej liczby aktywnych branchy.

Aktywnym branchem głównym jest master. W przypadku namieszania na tym branchu proszę nie próbować odkręcać sytuacji, bo może to doprowadzić do dalszych zamieszań. Jeśli branch ulegnie jakiemuś uszkodzeniu postaram się go własnoręcznie przywrócić do stanu pierwotnego.

Informacje te są ważne dla każdego z członków grupy. Zarówno tych, którzy już doświadczenie z git i githubem posiadają, jak i tych, co dopiero będą się tego uczyć. Na branchu master znajdować się będzie plik z listą imion i nazwisk (oraz potwierdzenie że wyrażamy zgodę na umieszczenie w tym pliku naszych imion i nazwisk) wraz z adnotacją o aktualnym stanie wiedzy o systemie kontroli wersji GIT.