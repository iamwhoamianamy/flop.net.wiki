_Public interface **IGeometric**_ содержит в себе:
* `void Move(Vector delta)`
-> Метод получает на вход вектор дельта. Осуществляет параллельный перенос всех вершин фигуры.
* `void Rotate(double angle, Point? rotationCenter=null)`
-> Метод получает на вход угол и центр вращения. Поворачивает объект на заданный угол.
* `void Scale(Point scale, Point? scalePoint=null)`
-> Метод получает на вход точку-множитель, в зависимости от значения которой фигура увеличивается (>1) или уменьшается (на интервале 0;1).
* `bool IsClosed { get; }`
-> Свойство проверяет, замкнута фигура или нет.
* `PointCollection Points { get; }`
-> Коллекция вершин многоугольника.
* `Point Center { get; }`
-> Свойство рассчитывает центр фигуры.
* `bool IsIn(Point position, double eps)`
-> Метод получает на вход местонахождение курсора и эпсилон. Проверяет, находится ли курсор внутри объекта.
* `Polygon BoundingBox { get; }`
-> Свойство, описывающее прямоугольник, стороны которого параллельны осям координат.
* `Polygon BoundingBoxRotated { get; }`
-> Свойство, описывающее прямоугольник, который принимает поворот фигуры.

_Public static class **PolygonBuilder**_ интерфейса _**IGeometric**_ включает в себя:
* `public static Polygon CreateRectangle(Point pointA, Point pointB)`
-> Свойство создает прямоугольник по данным на входе двум точкам А и В. Возвращает экземпляр класса Polygon.
* `public static Polygon CreateTriangle(Point pointA, Point pointB)`
-> Свойство создает равнобедренный треугольник по двум точкам А и В. Возвращает экземпляр класса Polygon.
* `public static Polygon CreateTriangle(Point pointA, Point pointB, Point pointC)`
-> Свойство создает треугольник по трем точкам на входе, А, В и С. Возвращает экземпляр класса Polygon.
* `public static Polygon CreateEllipse(Point pointA, Point pointB, int? pointCount = null)`
-> Свойство создает эллипс по двум точкам и возвращает экземпляр класса Polygon.
* `public static Polygon CreateCircle(Point center, double radius)`
-> Свойство создает круг, имея на входе точку центра и радиус окружности. Возвращает экземпляр класса Polygon.

_Public static class **Polygon**_ интерфейса _**IGeometric**_ состоит из:
* `public double RotationAngle { get; private set; }`
-> Свойство взаимодействует с углом вращения.
* `public PointCollection Points { get; private set; }`
-> Свойство взаимодействует с коллекцией вершин многоугольника из внешнего кода.
* `public Point Center { get }`
-> Свойство возвращает центральную точку многоугольника.
* `public Polygon() { Points = new PointCollection(); }`
-> Свойство собирает вершины многоугольника.
* `public Polygon(PointCollection points, bool isClosed, double rotationAngle=0)`
-> Метод 
* `public Rectangle BoundingBoxRotated { get }`
-> Свойство, описывающее прямоугольник, который принимает поворот фигуры. Возвращает повернутый прямоугольник, в который вписана рассматриваемая фигура.
* `public Rectangle BoundingBox { get }`
-> Свойство, описывающее прямоугольник, стороны которого параллельны осям координат. Возвращает новый прямоугольник.
* `public bool IsClosed { get; set; }`
-> Свойство взаимодействует с данными о замкнутости фигуры.
* `public bool IsIn(Point position, double eps = 0.001)`
-> Метод проверяет, находится ли курсор внутри фигуры. Возвращает положительный или отрицательный результат.
* `public void Move(Vector delta)`
-> Метод получает на вход вектор дельта. Осуществляет параллельный перенос всех вершин фигуры.
* `public void Rotate(double angle, Point? rotationCenter=null)`
-> Метод получает на вход угол и центр вращения. Поворачивает объект на заданный угол.
* `public virtual void Scale(Point scale, Point? scalePoint=null)`
-> Метод масштабирует фигуру.
* `public virtual Polygon AddPoint(Point newPoint)`
-> Метод добавляет новую точку многоугольнику, проверяя его замкнутость.
* `public void HorizontalFlip(Point flipPoint)`
-> Метод горизонтально отражает фигуру.
* `public void VerticalFlip(Point flipPoint)`
-> Метод вертикально отражает фигуру.

_Public static class **Ellipse**_ класса _**Polygon**_ включает в себя:
* `private double Height { get; set; }`
-> Свойство взаимодействует с высотой эллипса из внешнего кода.
* `private double Width { get; set; }`
-> Свойство взаимодействует с шириной эллипса из внешнего кода.
* `public Ellipse(PointCollection points) : base(points, true) `
-> Конструктор создает Эллипс.
* `public override void Scale(Point scale, Point? scalePoint = null)`
-> Метод изменяет число точек при изменении размеров эллипса и масштабирует эллипс, чтобы не падало качество изображения.

_Public class **Rectangle**_ содержит в себе:
* `public PointCollection Points { get; private set; }`
-> Свойство взаимодействует с коллекцией вершин многоугольника из внешнего кода.
* `public Point TopLeft { get; set; }`
-> Свойство возвращает верхнюю левую точку прямоугольника.
* `public Point TopRight { get; set; }`
-> Свойство возвращает верхнюю правую точку прямоугольника.
* `public Point BotRight{ get; set; }`
-> Свойство возвращает нижнюю правую точку прямоугольника.
* `public Point BotLeft { get; set; }`
-> Свойство возвращает нижнюю левую точку прямоугольника.
* `public Point TopCenter`
-> Метод, вычисляющий середину верхней стороны прямоугольника.
* `public Point BotCenter`
-> Метод, вычисляющий середину нижней стороны прямоугольника.
* `public Point LeftCenter`
-> Метод, вычисляющий середину левой стороны прямоугольника.
* `public Point RightCenter`
-> Метод, вычисляющий середину правой стороны прямоугольника.
* `public Point Center`
-> Метод, вычисляющий центральную точку прямоугольника.
* `public Rectangle(PointCollection points)`
-> Метод, собирающий воедино прямоугольник.