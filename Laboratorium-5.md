# Pliki źródłowe
* src/IKIN.cpp

Węzeł IKIN rozwiązujący kinematykę odwrotną manipulatora.

* src/OCMD.cpp

Węzeł OCMD odpowiadający za ruch końcówki po prostokącie i elipsie.

* src/OINT2.cpp

Węzeł OINT2 interpolujący trajektorię w przestrzeni konfiguracyjnej.

* srv/oint_control_srv.srv

Serwis używany przy zadawaniu celu węzłowi oint.
* urdf.rviz

Plik konfiguracyjny rviz (do wizualizacji)

* launch/zadanie5.launch

Uruchamia wizualizację robota oraz węzeł IKIN, OINT2 oraz robot_state_publisher.

# Komunikacja

![](http://i67.tinypic.com/ir0zdy.png)

![](http://i66.tinypic.com/2lse9ae.png)

# Uruchamianie
W katalogu catkin_ws wydać polecenie:
> source devel/setup.bash

Następnie:
> roslaunch zadanie5 zadanie5.launch 


Uruchomienie węzła OINT2
> ./devel/lib/zadanie5/OINT2

Uruchomienie węzła IKIN
> ./devel/lib/zadanie5/IKIN

Uruchomienie węzła OCMD
> ./devel/lib/zadanie5/OCMD