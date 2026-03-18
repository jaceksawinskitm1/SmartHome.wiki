# Opis techniczny
SmartHome jest prototypem systemu zarządzania urządzeniami smart, łączący warstwę frontendową, w postaci interfejsu użytkownika, z backendem, który symuluje rzeczywiste środowisko. System został zaprojektowany w sposób mający umożliwić jak najprostszą migracje na prawdziwe urządzenia, poprzez m.in. symulowanie sieci LAN po której urządzenia się komunikują, co umożliwia wykorzystanie różnych języków programowania przy tworzeniu nowego backendu lub frontendu.

## Ogólny schemat
<img width="421" height="431" alt="smarthome" src="https://github.com/user-attachments/assets/cf9dc8e1-18b9-45ca-af52-3138ca2ea96d" />

## Komunikacja sieciowa
System używa autorskiego protokołu sieciowego, opartego o zapytania, składające się z następującej struktury:
> ```<KOD> <ŹRÓDŁO> <CEL> [<ARGUMENT1>,<ARGUMENT2>,...]``` (bez spacji)<br>
> Zaptania zagnieżdżone: ```$(...some request...)```<br>
> Przykład:
> ```SET_POWER 192.168.0.10 192.168.0.15 [5.0,$(GET_TEMPERATURE 192.168.0.15 192.168.0.10 [])]```<br>

Każde urządzenie deklaruje kody które wspiera. Kod może zostać oznaczony jako prywatny przez dodanie ```_``` na początku jego nazwy (np. ```_TEST```).

Każde urządzenie automatycznie posiada 
kod ```ADVERT```, który po wywołaniu zwraca wszystkie dostępne kody danego urządzenia (które nie są prywatne).

## [Założenia projektowe](https://github.com/user-attachments/files/26081247/SmartHome.docx)
