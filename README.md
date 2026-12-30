# Wykrywanie maseczek na twarzy

Zadanie 3 z przedmiotu Grafika komputerowa i przetwarzanie obrazów.
Jakub Mulet, nr albumu 67722, grupa 2.

Program znajduje twarze na zdjęciu i sprawdza, czy jest na nich maseczka.

## Jak to działa

1. Sieć SSD z OpenCV znajduje twarze.
2. Twarz jest wycinana, zmniejszana do 96×96 i ma wyrównany kontrast (CLAHE).
3. Z obrazu liczone są cechy: HOG i mały podgląd kolorów 8×8.
4. Klasyfikator SVM, wytrenowany w notatniku, decyduje: maseczka albo brak.

## Wynik

Ponad 98% poprawnych odpowiedzi na 676 zdjęciach testowych. Liczone są tylko zdjęcia, na których udało się znaleźć twarz. Na 369 zdjęciach z maseczką detektor jej nie znalazł.

## Uruchomienie

Otwórz `wykrywanie_maseczek.ipynb` w Google Colab i wybierz „Uruchom wszystko". Dane pobierają się same. Całość trwa kilka minut.

Lokalnie potrzebne są: `opencv-python` w wersji 4, `numpy`, `matplotlib`, `scikit-learn`, `jupyter` i `git`.

## Źródła

Zdjęcia i detektor twarzy: [balajisrinivas/Face-Mask-Detection](https://github.com/balajisrinivas/Face-Mask-Detection). Model maseczek z tego repozytorium nie jest używany.

## Użycie AI

Claude (https://claude.ai), 30.12.2026. Pomoc przy napisaniu kodu i opisów.
