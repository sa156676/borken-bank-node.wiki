### Bringe das Zeugnis schrittweise nach 3NF: 

![image](https://github.com/user-attachments/assets/758620be-bba6-4723-9aa8-072b2046d355)

**Vorgehen: Alle Attribute werden gesammelt:**

## Bringe die Tabelle nach 1NF!
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, _Fächer_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```


## Bringe die Tabelle nach 2NF! 
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, _Fächer_, Beruf, Fachklasse, Fehlstd, UnentschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

2NF_Student (_Nachname_, _Vorname_, _Geburtsdatum_, Geburtsort)
2NF_Zeugnis (_Nachname_, _Vorname_, _Geburtsdatum_, _Zeugisdatum_, Fehlstd, UnentschFehlstd, Bestanden, Schulleitung, Bemerkung, Ausstellungsort, ) 
2NF_Klasse  (_Fachklasse_, _Schuljahr_, Klassenleitung, Beruf)
2NF_ZeugnisFach (_Nachname_, _Vorname_, _Geburtsdatum_, _Zeugisdatum_, _Fach_, Note)
2NF_Fach (_Fach_, Lernbereich)



```
## Bringe die Tabelle nach 3NF! 






