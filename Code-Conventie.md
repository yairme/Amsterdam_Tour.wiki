## Variabelen
Alle variabelen zijn private, als het aangepast moet worden buiten het script word [SerializeField] gebruikt. 

Hoe we onze variabelen schrijven: Private variabel met PasCal, local variabelen met _PasCal, public/actions camelCase.

Rangorde variabelen: serialize, protected, private, public, objects, Int, long, float, string, bool.

```csharp
[SerializeField] protected int Int;
[SerializeField] private long Long;
[SerializeField] private float Float;
[SerializeField] public int intInt;
[SerializeField] public bool boolBool;

private float Float;

Functinon(Int);

private void Function(int _Int)
{
   var _temptInt;
   _temptInt = _Int;
{

```

## Waarden
Variabelen krijgen geen waardes in de code zelf.

```csharp
[SerializeField] private int _int;
[SerializeField] private int _int = 1; // Dit kan maar met een rede.
[SerializeField] private int _int = 69; // Niet dit.
```

## Namen & Summary
Namen moeten zichzelf uitleggen anders een summary om het uit te leggen.

Simple naam:
```csharp
public void CameraZoom()
{
   if (zoom == true) { cameraZoom++; }
   else { cameraZoom = 0; }
}
```

Ingewikkelde naam:
```csharp
/// <summary>
/// Deze functie voegt twee ints toe aan een vector3.
/// _x is de x-vector van de vector3.
/// _y is de y-vector van de vector3.
/// _z is de z-vector van de vector3.
/// _vector is de vector3 waarvan u de x of y optelt.
/// Door ze een waarde binnen de functie te geven, worden ze optioneel, zodat je niets hoeft in te vullen, zoals de y niet hoeft te worden ingevuld als je alleen de x wilt, hetzelfde geldt voor de z.
/// </summary>
public vector3 ZoomModifier(vector3 _vector, int _x = 0, int _y = 0 , int _z = 0) 
{
  _vector.y += _y;
  _vector.x += _x;
  _vector.z += _z;

  return _vector;
{
```
## Headers
Om een header te gebruiken, heb je variabelen nodig die met elkaar kunnen worden gemengd en deze zullen allemaal in de inspecteur worden gebruikt. Je groepeert de variabelen met de header, dat is wanneer de header worden gebruikt.

Elke header reset de variabelenregels, maar ze worden nog steeds gevolgd. Het enige verschil is dat niet-Serializable variabelen onderaan wordt ingesteld na alle headers en serializable variabelen.

```csharp
["Header 1"]
[SerializeField] protected int Int;
[SerializeField] private long Long;
[SerializeField] private float Float;
[SerializeField] public int intInt;
[SerializeField] public bool boolBool;

["Header 2"]
[SerializeField] protected int Int;
[SerializeField] private long Long;
[SerializeField] private float Float;
[SerializeField] public int intInt;
[SerializeField] public bool boolBool;

protected int Int;
private long Long;

```


## Comments
Comments voor onduidelijke code.

```csharp
for ( var i = 0; i < 10; i++; )
{
    score -= 10; // Je verliest elke seconde gedurende 10 seconden 10 punten.
} 
```

## Haken
Functions haken {} worden onder de desbetreffende code geopend/gesloten. Tenzij het getters, setters of 1 lijn code is. Dan komen de haken {} achter de functie.

Functions: 
```csharp
public void Example()
{
     if (example = true) { print("True"); }
     else
     {
        print("False");
        example == true;
     }
}
```

Getter Setter: 
```csharp
private string _example;

public string Example { get => _example; set => _example = value; }
```

Single line Functions:
```csharp
private void FunctionReturn() { print("Hello World"); }
```

## Afkortingen
Er wordt gebruik gemaakt van algemene afkortingen die onderling bekend zijn.


