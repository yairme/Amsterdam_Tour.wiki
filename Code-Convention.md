# CODE CONVENTIE.
## Haken
Functions haken {} worden onder de destbetreffende code geopent/soten. Tenzij het getters, setters of 1 lijn code is. Dan komen de haken {} achter de functie.

Functions: 
```ruby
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
```ruby
private string _example;

public string Example { get => _example; set => _example = value; }
```

Single line Functions:
```ruby
private void FunctionReturn() { print("Hello World"); }
```

## Variabelen
Alle variabelen zijn private, als het aangepast moet worden buiten het script word [SerializeField] gebruikt. 

Hoe we onze variabelen schrijven: Private variable PasCal, local variable met _PasCal, public/actions camelCase.

Rangorde variabellen: serialize, protected, private, public, objects, Int, long, float, string, bool.

```ruby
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
## Namen & Summary
Namen moeten zichzelf uitleggen anders een summary om het uit te leggen.
## Afkortingen
Er word gebruik gemaakt van algemene afkortingen die onderling bekend zijn.
## Waarden
Variable krijgen geen waardes in de code zelf.
## Comments
Comments voor onduidelijke code.
