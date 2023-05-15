# Målepinde 
## Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet.
Ja det kan jeg godt gøre se eksempel [her](https://github.com/NickDieni/Galactia-Nick)

## Eleven har en grundlæggende viden om det valgte programmerinssprog/framework.
Ja

## Eleven kan definere og designe egne klasser.
Igen det kan blive set i det øvrige eksempel. Man laver nye klasser ved at gøre dette

![Add class](https://github.com/NickDieni/HovedforlobViden/assets/111486419/2708a9a6-fdee-4c20-8ba8-edf1a3a860dd)

## Eleven kan erklære og instantiere objekter.
Hvis man vil instantiere et nyt objekt skal man skrive dette
```c#
test nytest = new test();
```

## Eleven kan redegøre for typer af collections og kan udpege hensigtmæssigt i forhold til et behov.
Der findes forskellige typer af collections der vær har deres egen brug til noget.
* Dictionary<TKey,TValue>
* List<T>
* Queue<T>
* SortedList<TKey,TValue>
* Stack<T>

```C#
var salmons = new List<string>();
salmons.Add("chinook");
salmons.Add("coho");
salmons.Add("pink");
salmons.Add("sockeye");

foreach (var salmon in salmons)
{
    Console.Write(salmon + " ");
}
```

## Eleven kan anvende en given kodestandard.
Kodestandarder er nogen standarder til at gøre c# nemmer og mere forstårligt. Det kunne være den måde at man skal bruge stor bogstaver, eller access modifers. Man kan læse mere [her](https://blog.submain.com/coding-standards-c-developers-need/), hvor de fortæller godt omkring det.

## Eleven kan håndtere "expection handling".
Her er et eksempel på hvordan man expection handling
```C#
        int[] numbers = { 1, 2, 3 };
        int index = 4; // Tilgår en index ude fra rækkevidde

        int value = numbers[index]; // IndexOutOfRangeException

        Console.WriteLine("Value: " + value); // Dette vil ikke blive brugt
        }
        catch (IndexOutOfRangeException)
        {
            Console.WriteLine("Error: Index is out of range!");
        }
        finally
        {
            Console.WriteLine("Finally block executed.");
        }
```

## Eleven kan redegøre for OOP konceptet såsom indkapsling. polymorfi og arv.
### Indkapsling
Det er forskellige typer man kan bruge i indkapsling, her er de man kan bruge
* Public
* Private
* Protected
* Internal
* Protected internal

### Polymorfi 
Gå [her til](https://github.com/NickDieni/HovedforlobViden/blob/main/Polyexample) for at se et eksempel på polymorfi. Resultatet af det stykke kode giver dette.
```C#
The animal makes a sound
The pig says: wee wee
The dog says: bow wow
```

### Arv
når man laver arv så låner man ting fra andre klasser. Lige som her.
```C#
public class Vehicle
{
    public string Brand { get; set; }
    public string Color { get; set; }

}

public class Car : Vehicle
{

}

public class Motorcycle : Vehicle
{

}

```
Så arver car og motorcycle fra vehickle sådan de osse har get set color og brand.


## Eleven kan udarbejde en applikation som gør brug af OOP konceptet.
Se den første målepind.


## Eleven kan implementere abstrakte klasser og metoder.
### Abstrakte klasser
Abstrakt klasse er en begrænset klasse, der ikke kan bruges til at oprette objekter, og for at få adgang til den skal den nedarves fra en anden klasse.

### Abstrakte metoder
Abstrakt metode kan kun bruges i en abstrakt klasse, og den har ikke en krop. Kroppen er leveret af den afledte klasse.


## Eleven kan skelne mellem override og overload af metoder.
### Override 
Metode overriding er den almindelige måde at implementere polymorfi på. Det er evnen til at omdefinere en funktion i mere end én form.
### Overload
metode overloading gør at flere metoder have det samme navn med forskellige parametre, eksempel nedenfor.
```C#
static int PlusMethod(int x, int y)
{
  return x + y;
}

static double PlusMethod(double x, double y)
{
  return x + y;
}

static void Main(string[] args)
{
  int myNum1 = PlusMethod(8, 5);
  double myNum2 = PlusMethod(4.3, 6.26);
  Console.WriteLine("Int: " + myNum1);
  Console.WriteLine("Double: " + myNum2);
}
```

## Eleven kan begrunde valget af "access modifers"/virkefelter.
### Public
Public kan tilgås fra ethvert sted i programmet.
### Private
Private kan kun tilgås inden for samme klasse eller struktur, hvor de er deklareret. De kan ikke tilgås udefra klassen eller strukturen.
### Protected
Protected kan tilgås inden for samme klasse eller struktur og dens afledte klasser. De er ikke tilgængelige udefra klassehierarkiet.
### Internal
Interal kan tilgås inden for samme assembly. En assembly er en kompileret enhed af kode, såsom en EXE-fil. Interne medlemmer er ikke tilgængelige fra andre assembly'er.
### Protected internal
Protected internal er en kombination af Procted og interal som gør at protected internal gør 2 access modifiers for sammen tid.