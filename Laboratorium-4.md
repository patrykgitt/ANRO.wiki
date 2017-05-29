# Pliki źródłowe
* src/jint.cpp

Węzeł jint interpolujący trajektorię końcówki mnipulatora w przestrzeni konfiguracyjnej.

* src/oint.cpp

Węzeł oint interpolujący trajektorię układu niezwiązanego z robotem w przestrzeni konfiguracyjnej.

* srv/jint_control_srv.srv

Serwis używany przy zadawaniu celu węzłowi jint.

* srv/oint_control_srv.srv

Serwis używany przy zadawaniu celu węzłowi oint.
* urdf.rviz

Plik konfiguracyjny rviz (do wizualizacji)
* urdf2.rviz

Plik konfiguracyjny rviz (do wizualizacji drugiej części zadania)

* launch/zadanie4.launch

Uruchamia wizualizację robota oraz węzeł jint.

* launch/zadanie4_2.launch

Uruchamia wizualizację układu niezwiązanego z robotem oraz węzeł oint.
# Komunikacja

![](http://i67.tinypic.com/ir0zdy.png)

![](http://i66.tinypic.com/2lse9ae.png)

# Uruchamianie
W katalogu catkin_ws wydać polecenie:
> source devel/setup.bash

Uruchomienie pierwszej części (jint)

> roslaunch zadanie4 zadanie4.launch 

Uruchomienie drugiej części (oint) 

> roslaunch zadanie4 zadanie4_2.launch 

Uruchomienie węzła jint
> ./devel/lib/zadanie4/jint 

Uruchomienie węzła oint
> ./devel/lib/zadanie4/oint

Przykładowa komenda do węzła oint:
> rosservice call /oint_control_srv "{x: 0.0, y: 0.0, z: 0.0, czasRuchu: 0.0, xkat: 0.0, ykat: 0.0, zkat: 0.0}" 

Przykładowa komenda do węzła jint:
> rosservice call /jint_control_srv "{pozycjaZadana1: 0.0, pozycjaZadana2: 0.0, pozycjaZadana3: 0.0, czasRuchu: 0.0, rodzaj: ''}" 

pozycjaZadana1 - teta 1
pozycjaZadana2 - teta 2
pozycjaZadana3 - teta 3


