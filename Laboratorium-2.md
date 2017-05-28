# Pliki źródłowe
* src/zamiana.cpp

Konwersja wartosci DH do urdf.

* urdf/static.urdf

Model statyczny.
* urdf/dynamic.urdf

Model dynamiczny.
* rviz/my_robot.rviz

Plik konfiguracyjny rviz (do wizualizacji)
* launch/static.launch

Wizualizacja modelu statycznego.
* launch/dynamic.launch

Wizualizacja modelu dynamicznego.
# Diagram robota w urdf
![](http://i65.tinypic.com/oi7vc.jpg)
# Komunikacja
* Dynamiczny

![](http://i65.tinypic.com/2rfzyir.jpg)
* Statyczny

![](http://i66.tinypic.com/nmcl89.png)
# Uruchamianie
W katalogu catkin_ws wydać polecenie:
> source devel/setup.bash

Model robota statycznego-należy użyć komendy 

> roslaunch zadanie2i3 static.launch 

Model robota ruchomego należy użyć komendy 

> roslaunch zadanie2i3 dynamic.launch 

Aby zamienić dh na urdf (RPY)
w katalogu catkin_ws (po inicjalizacji przestrzeni roboczej poleceniem catkin_make) wpisujemy polecenie:
> ./devel/lib/zadanie2i3/convert 