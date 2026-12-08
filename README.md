# Garaj Auto

## Rulare din surse

Instaleaza dependentele cu `python -m pip install -r requirements.txt`, apoi porneste aplicatia cu `python __main__.py`.

## Persistenta datelor

Aplicatia foloseste SQLite, prin modulul `sqlite3` inclus in Python; nu este necesar un server separat sau un pachet suplimentar. Clasa `BazaDateMasini`, din `model/database.py`, creeaza si acceseaza tabela `masini` din `data/masini.sqlite3`. Aceasta pastreaza tipul caroseriei, marca, modelul, motorul, puterea, anul fabricatiei si calea imaginii.

Clasa `MasiniModel`, din `model/model.py`, foloseste baza de date pentru citirea, adaugarea, editarea, stergerea si sortarea masinilor, precum si pentru calculul statisticilor. La prima pornire, daca tabela nu contine masini, modelul genereaza si salveaza date demonstrative; la pornirile urmatoare sunt incarcate datele persistate.

La prima pornire, aplicatia solicita configurarea unui PIN de 4-12 cifre, apoi il cere la fiecare lansare. PIN-ul este salvat ca hash cu sare in `data/.masini.pin.json`, nu ca text simplu. Acest PIN restrictioneaza accesul prin aplicatie. Aceeasi valoare este utilizata pentru derivatea cheii AES-256-GCM care cripteaza integral fișierul `data/masini.sqlite3`; la prima lansare dupa configurarea PIN-ului, baza SQLite existenta este migrata automat la formatul criptat. Baza ramane criptata pe disc si este incarcare temporar doar in memorie in timpul operatiilor.

## Generarea executabilului Windows

Pe Windows, cu Python si dependentele instalate, ruleaza:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --noconfirm --clean GarajAuto.spec
```

Porneste versiunea actualizata cu `dist\GarajAuto\GarajAuto.exe`. Daca folosesti o copie mai veche a executabilului, reconstruirea surselor nu o actualizeaza automat; ruleaza comenzile de mai sus si foloseste executabilul nou. Pastreaza intregul director `dist\GarajAuto`, nu doar fisierul `.exe`: contine bibliotecile necesare, baza de date initiala si imaginile.

Arhiva `ProiectFinal.zip` contine sursele proiectului si directorul executabilului. Dupa dezarhivare, porneste `Executabil\GarajAuto\GarajAuto.exe`. Baza de date si imaginile adaugate ulterior raman langa executabil.

## Fotografii masini

Fotografiile sunt descarcate din Wikimedia Commons. Autorii si licentele originale:

| Masina | Fisier | Autor | Sursa si licenta |
|---|---|---|---|
| Toyota Camry 2016 | `assets/custom_source_photos/toyota_camry_2016.jpg` | SsmIntrigue | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:2016_Toyota_Camry,_Front_Left,_10-13-2020.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Mercedes-Benz C-Class 2019 | `assets/custom_source_photos/mercedes_c_class_2019.jpg` | Navigator84 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mercedes-Benz_C-Class_W205_63_AMG_China_2019-03-20.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| BMW 5 Series 2019 | `assets/custom_source_photos/bmw_5_series_2019.jpg` | Charles, Port Chester, New York | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:BMW_5-Series_(G30)_530e_(2019)_(53322606646).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Volkswagen Passat 2020 | `assets/custom_source_photos/volkswagen_passat_2020.jpg` | LuvsMG481 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:2020_Volkswagen_Passat_Business_140TSI_front.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| BMW X3 2017 | `assets/custom_source_photos/bmw_x3_2017.jpg` | Makizox | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:2017_BMW_X3_xDrive20d_M_Sport_Automatic_2.0.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Volkswagen Golf 2024 | `assets/custom_source_photos/volkswagen_golf_2024.jpg` | Dinkun Chen | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:VOLKSWAGEN_GOLF_(Mk8_CD1)_China_(11).jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Audi Q5 2017 | `assets/custom_source_photos/audi_q5_2017.jpg` | Steinfeld-feld | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:2017_Audi_Q5_(FY)_front_(silver)_1.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
