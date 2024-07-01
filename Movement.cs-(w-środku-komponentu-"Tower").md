**================================================================================**

**TRANSFORM** (Prywatne Komponenty | **WIDOCZNE** w Inspektorze Unity):

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

**towerRotator [Tower (Transform)] -** Odpowiedzialny za obracanie wieży według środkowego punktu "Y" własnej osi.

**towerRotatorStartPos [TowerRotatorStartPos (Transform)] -** Punkt pozycji startowej dla komponentu "towerRotator".

**leftSideCheck [LeftSideCheck (Transform)] -** Punkt pozycyjny odpowiedzialny za miejsce stworzenia niewidzialnej kuli kolizyjnej za pomocą funkcji "Physics.CheckSphere" aby kiedy gracz dotknie boku platformy (**Z LEWEJ STRONY**), to się wieża zatrzyma.

**rightSideCheck [RightSideCheck (Transform)] -** Punkt pozycyjny odpowiedzialny za miejsce stworzenia niewidzialnej kuli kolizyjnej za pomocą funkcji "Physics.CheckSphere" aby kiedy gracz dotknie boku platformy (**Z PRAWEJ STRONY**), to się wieża zatrzyma.

**================================================================================**

**LAYERMASK** (Prywatny Komponent | **WIDOCZNY** w Inspektorze Unity):

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

**playerCollisionMask [Player (LayerMask)] -** Maska znajdujące się w tym miejscu co punkty kolizyjne odpowiedzalna za wykrywanie czy wyznaczone kolizje mają styczność z warstwą "Player" aby było jakieś działanie (W tym przypadku zatrzymanie rotacji wieży).

**================================================================================**

**FLOAT** (Prywatne Zmienne | **NIE WIDOCZNE** w Inspektorze Unity):

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

**rotationSpeed -** Prędkość poruszania się wieży.

**direction -** Kierunek w którym wieża ma się poruszać kiedy klikamy klawisze A i D.

**sideDistance -** Skala kuli kolizyjnej w punktach typu "left/right SideCheck".

**movementScriptNullVariable -** Zmienna która posiada wartość "0" (Zrobiona aby nie było jakiś potencjalnych luk w kodzie).

**================================================================================**

**BOOL** (Prywatne Zmienne | **NIE WIDOCZNE** w Inspektorze Unity):

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

**isCollidingFromLeftSide -** Definiowany bool przez funkcje w kodzie "Physics.CheckSphere" który jest używany w pewnym if'ie aby sprawdzić czy kiedy gracz klika **PRAWY** przycisk poruszania się to czy ma kolizje z **LEWYM** colliderem czy nie.

**isCollidingFromRightSide -** Definiowany bool przez funkcje w kodzie "Physics.CheckSphere" który jest używany w pewnym if'ie aby sprawdzić czy kiedy gracz klika **LEWY** przycisk poruszania się to czy ma kolizje z **PRAWYM **colliderem czy nie. 

**================================================================================**