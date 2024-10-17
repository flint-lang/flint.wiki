In this page, the Flint DCP approach gets compared with the Java OOP approach.

Lets compare the Flint "program" ([Flint DCP](#flint-dcp)) to a OOP approach (java) Using only classes ([1](#java-oop-without-interfaces)) and then with interfaces ([2](#java-oop-with-interfaces)).

- [Easy (Unpractical) Animal program](#easy-unpractical-animal-program)
    - [Java OOP without Interfaces](#java-oop-without-interfaces)
    - [Flint DCP](#flint-dcp)
    - [Java OOP with Interfaces](#java-oop-with-interfaces)

# Easy (Unpractical) Animal program

This comparison between Java and Flint utilizes the least amount of abilities from the Flint programming language. As harder and harder comparisons are made, more and more features from Flint will be used. The amount of code which has to be written with Java vs Flint will (most likely) increase and the complexity and line count difference between the two languages will widen.

## Java OOP without interfaces

```java
// The abstract Animal class
abstract class Animal {
    String sound;

    void quietRoar() {
        System.out.println(sound);
    }
}
```

```java
// The Cat class
class Cat extends Animal {
    // Claw variables
    int clawCount;
    int damage;
    int speed;
    // Fur variables
    double fluffyness;
    boolean waterRepellent;

    public Cat(int clawCount, int damage, int speed, double fluffyness, boolean waterRepellent, String sound) {
        this.clawCount = clawCount;
        this.damage = damage;
        this.speed = speed;
        this.fluffyness = fluffyness;
        this.waterRepellent = waterRepellent;
        super.sound = sound;
    }

    public void setFluffyness(double fluffyness) {
        this.fluffyness = fluffyness;
    }

    public void grate() {
        System.out.println("Makes " + damage + " damage");
    }
}
```

```java
// The Dog class
class Dog extends Animal {
    // Fur variables
    double fluffyness;
    boolean waterRepellent;

    Dog(double fluffyness, boolean waterRepellent, String sound) {
        this.fluffyness = fluffyness;
        this.waterRepellent = waterRepellent;
        super.sound = sound;
    }

    public void setFluffyness(double fluffyness) {
        this.fluffyness = fluffyness;
    }
}
```

```java
// The Eagle class
class Eagle extends Animal {
    // Wing variables
    boolean hasFeathers;
    // Claw variables
    int clawCount;
    int damage;
    int speed;

    public Eagle(boolean hasFeathers, int clawCount, int damage, int speed, String sound) {
        this.hasFeathers = hasFeathers;
        this.clawCount = clawCount;
        this.damage = damage;
        this.speed = speed;
        super.sound = sound;
    }

    public boolean hasFeathers() {
        return hasFeathers;
    }

    public void grate() {
        System.out.println("Makes " + damage + " damage");
    }
}
```

```java
// The main method
public static void main(String[] args) {
    Cat cat = new Cat(10, 4, 8, 6.9, false, "meow");
    Dog dog = new Dog(0.3, true, "wuff");
    Eagle eagle = new Eagle(true, 8, 16, 10, "räääh");

    // This had to be rewritten a bit but still works, as expected
    Animal animal = cat;
    animal.quietRoar(); // prints "meow"
    animal = dog;
    animal.quietRoar(); // prints "wuff"
    animal = eagle;
    animal.quietRoar(); // prints "rääääh"

    // This does not work anymore
    //Grate grate = cat;
    //grate.grate(); // prints "Makes 4 damage"
    //grate = eagle;
    //grate.grate(); // prints "Makes 16 damage"

    // This still works though
    cat.grate();
    eagle.makeABarrelRoll();
    System.out.println(eagle.hasFeathers()); // prints 'true'
    dog.setFluffylness(9000);
}
```

## Flint DCP

```rs
// DATA CONSTRUCTS
data Vocal:
    str sound;
    Vocal(sound);

data Fur:
    flint fluffyness;
    bool waterRepellent;
    Fur(fluffyness, waterRepellent);

data Claw:
    int clawCount;
    int damage;
    int speed;
    Claw(clawCount, daamage, speed);

data Wing:
    bool hasFeathers;
    Wing(hasFeathers);
```


```rs
// FUNC CONSTRUCTS
func Grate requires(Claw claw):
    def grate():
        print($"Makes {claw.damage} damage");

func Roar requires(Vocal vocal):
    def quietRoar():
        print(vocal.sound);

func Fly requires(Wing wing):
    def makeABarrelRoll():
        print("Barrel roll whee");
    def hasFeathers() -> bool:
        return wing.hasFeathers;

func Stink requires(Fur fur):
    def setFluffyness(flint flufflyness):
        fur.fluffyness = fluffyness;
```

```rs
// ENTITY CONSTRUCTS
entity Cat:
    data:
        Claw, Fur, Vocal;
    func:
        Grate, Roar;
    Cat(Claw, Fur, Vocal);

entity Dog:
    data:
        Fur, Vocal;
    func:
        Stink, Roar;
    Dog(Fur, Vocal);

entity Eagle:
    data
        Wing, Claw, Vocal;
    func:
        Fly, Grate, Roar;
    Eagle(Wing, Claw, Vocal);
```


```rs
// MAIN METHOD 
def main():
    // To create an entity class object, its data has to be created beforehand before passing it in.
    cat := Cat(Claw(10, 4, 8), Fur(6.9, false), Vocal("meow"));
    dog := Dog(Fur(0.3, true), Vocal("wuff"));
    eagle := Eagle(Wing(true), Claw(8, 16, 10), Vocal("rääääh"));

    // A func could be used as an Interface, enabling many items to be saved to a single variable type
    Roar roar = cat;
    roar.quietRoar(); // prints "meow"
    roar = dog;
    roar.quietRoar(); // prints "wuff"
    roar = eagle;
    roar.quietRoar(); // prints "rääääh"

    // Both Cats and Eagles have Claws, which means they can be stored in the same variable too
    Grate grate = cat;
    grate.grate(); // prints "Makes 4 damage"
    grate = eagle;
    grate.grate(); // prints "Makes 16 damage"

    // The "normal" function calls work too, as expected
    cat.grate();
    eagle.makeABarrelRoll();
    print(eagle.hasFeathers()); // prints 'true'
    dog.setFluffylness(9000);
```

## Java OOP with interfaces

When using interfaces in java, the code becomes more similar to the code produced by Flints DCP approach.

```java
// (2)
// INTERFACES
interface Grate {
    void grate();
}

interface Roar {
    void quietRoar();
}

interface Fly {
    void makeABarrelRoll();
    boolean hasFeathers();
}

interface Stink {
    void setFluffyness(double fluffyness);
}
```

```java
// ANIMALS THEMSELVES
// CAT
class Cat implements Grate, Roar {
    // Claw variables
    int clawCount;
    int damage;
    int speed;
    // Vocal variables
    String sound;
    // Fur variables
    double fluffyness;
    boolean waterRepellent;

    public Cat(int clawCount, int damage, int speed, String sound, double fluffyness, boolean waterRepellent) {
        this.clawCount = clawCount;
        this.damage = damage;
        this.speed = speed;
        this.sound = sound;
        this.fluffyness = fluffyness;
        this.waterRepellent = waterRepellent;
    }

    @Override 
    public void grate() {
        System.out.println("Makes " + damage + " damage");
    }

    @Override 
    public void quietRoar() {
        System.out.println(sound);
    }
}
```

```java
// DOG
class Dog implements Stink, Roar {
    // Fur variables
    double fluffyness;
    boolean waterRepellent;
    // Vocal variables
    String sound;

    public Dog(double fluffyness, boolean waterRepellent, String sound) {
        this.fluffyness = fluffyness;
        this.waterRepellent = waterRepellent;
        this.sound = sound;
    }

    @Override 
    public void setFluffyness(double fluffyness) {
        this.fluffyness = fluffyness;
    }

    @Override
    public void quietRoar() {
        System.out.println(sound);
    }
}
```

```java
// EAGLE
class Eagle implements Fly, Grate, Roar {
    // Wing variables
    boolean hasFeathers;
    // Claw variables
    int clawCount;
    int damage;
    int speed;
    // Vocal variables
    String sound;

    public Eagle(boolean hasFeathers, int clawCount, int damage, int speed, String sound) {
        this.hasFeathers = hasFeathers;
        this.clawCount = clawCount;
    int damage;
    int speed;
        this.sound = sound;
    }

    @Override
    public boolean hasFeathers() {
        return hasFeathers;
    }

    @Override
    public void grate() {
        System.out.println("Makes " + damage + "damage");
    }

    @Override
    public void quietRoar() {
        System.out.println(sound);
    }
}
```

```java
// MAIN METHOD
public static void main(String[] args) {
    Cat cat = new Cat(10, 4, 8, 6.9, false, "meow");
    Dog dog = new Dog(0.3, true, "wuff");
    Eagle eagle = new Eagle(true, 8, 16, 10, "räääh");

    Roar roar = cat;
    roar.quietRoar(); // prints "meow"
    roar = dog;
    roar.quietRoar(); // prints "wuff"
    roar = eagle;
    roar.quietRoar(); // prints "rääääh"

    Grate grate = cat;
    grate.grate(); // prints "Makes 4 damage"
    grate = eagle;
    grate.grate(); // prints "Makes 16 damage"

    cat.grate();
    eagle.makeABarrelRoll();
    System.out.println(eagle.hasFeathers()); // prints 'true'
    dog.setFluffylness(9000);
}
```