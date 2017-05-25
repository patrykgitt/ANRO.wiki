# Pliki źródłowe
* src/NONKDL.cpp

Oblicza pozycję końcówki manipulatora (bez użycia biblioteki KDL) i publikuje ją.

* src/KDL.cpp

Oblicza pozycję końcówki manipulatora (wykorzystując bibliotekę KDL) i publikuje ją.
* urdf/dynamic.urdf

Model dynamiczny.
* rviz/my_robot.rviz

Plik konfiguracyjny rviz (do wizualizacji)
* launch/zadanie3.launch

Uruchamia wizualizację robota oraz utworzone węzły.


# Komunikacja

![](http://i64.tinypic.com/122ypzp.png)

# Uruchamianie
W katalogu catkin_ws wydać polecenie:
> source devel/setup.bash

Uruchomienie całego zadania

> roslaunch zadanie2i3 zadanie3.launch 

Model robota ruchomego należy użyć komendy 

> roslaunch zadanie2i3 dynamic.launch 

Uruchomienie węzła NONKDL_DKIN
> ./devel/lib/zadanie2i3/NONKDL 

Uruchomienie węzła KDL_DKIN
> ./devel/lib/zadanie2i3/KDL