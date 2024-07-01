=================================================================================

CHARACTERCONTROLLER (Prywatny Komponent | WIDOCZNY w Inspektorze Unity):

⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

controller [PlayerRotator (Character Controller)] - Odpowiedzialny za czynność wykonania skoku postaci.

Transform:

groundCheck [GroundCheck (Transform)] - Odpowiedzialny za sprawdzanie kiedy ciało postaci ma styczność z ziemią.

LayerMask:

groundMask [Groud (Layer Mask)] - Odpowiedzialny za nałożenie wybranej "Warstwy" dla danego obiektu z inspektora aby wykonał daną czynność (w tym przypadku jest to aby potwierdzić że postać jest na ziemi kiedy stoi na obiekcie z przypisana warstwą "Ground").

Float:

gravity - Poziom przyciągania postaci do ziemi

groundDistance - Promień niewidzialnego punktu kuli dla komponentu "GroundCheck".

jumpHeight - Wartość wysokości skoku dla postaci.

Bool:

isGrounded - Czynnik który sprawdza czy postać znajduję się na ziemi i może wykonać akcję skoku.

Vector3:

velocity - Prędkość z jaką postać skaczę oraz opada.