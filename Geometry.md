_Public interface **IGeometric**_ содержит в себе:
* `void Move(Vector delta)`
-> Метод получает на вход вектор дельта. Параллельно перемещает объект по добавленным точкам.
* _void Rotate(double angle, Point? rotationCenter=null)_
-> Метод получает на вход угол и центр вращения. Поворачивает объект на заданный угол.
* _void Scale(Point scale)_
-> Метод получает на вход точку, относительно которой будет осуществляться масштабизация. Увеличивает (?) объект.
* _bool IsClosed { get; }_
-> Свойство
* _PointCollection Points { get; }_
-> Свойство
* _Point Center { get; }_
-> Свойство рассчитывает центр фигуры.
* _bool IsIn(Point position, double eps)_
-> Метод получает на вход местонахождение курсора и эпсилон. Проверяет, находится ли курсор внутри объекта.
* _Polygon BoundingBox { get; }_
-> Свойство

_Public static class **PolygonBuilder**_ интерфейса _**IGeometric**_ включает в себя:
* _public static Polygon CreateRectangle(Point pointA, Point pointB)_
-> Свойство создает прямоугольник по данным на входе двум точкам А и В. Возвращает полигон точек.
* _public static Polygon CreateTriangle(Point pointA, Point pointB)_
-> Свойство создает (равнобедренный?) треугольник по данным двум точкам А и В. Возвращает полигон точек.
* _public static Polygon CreateTriangle(Point pointA, Point pointB, Point pointC)_
-> Свойство создает треугольник по трем точкам на входе, А, В и С. Возвращает полигон точек.
* _public static Polygon CreateEllipse(Point pointA, Point pointB, int? pointCount = null)_
-> Свойство создает эллипс по двум данным точкам и (?) и возвращает полигон точек.
* _public static Polygon CreateCircle(Point center, double radius)_
-> Свойство создает круг, имея на входе точку центра и радиус окружности. Возвращает полигон точек.
 