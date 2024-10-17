In this page, the Flint DCP approach gets compared with the Java OOP approach.

Lets compare the Flint "program" ([Flint DCP](#flint-dcp)) to a OOP approach (java) Using only classes ([1](#java-oop-without-interfaces)) and then with interfaces ([2](#java-oop-with-interfaces)).

- [Easy (Unpractical) Animal Program](#easy-unpractical-animal-program)
    - [Java OOP without Interfaces](#java-oop-without-interfaces)
    - [Flint DCP](#flint-dcp)
    - [Java OOP with Interfaces](#java-oop-with-interfaces)
- [Normal (Practical) Game Program](#normal-practical-game-program)
    - [Java Game](#java-game)
    - [Flint Game](#flint-game)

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

# Normal (practical) Game Program

In this comparison, a small game will be built. No graphics or anything alike has to be made. There has to exist a Player and Enemy class, both with health, defense and attacks. These have to be able to hit each other inside the main function in the Game Loop until one of them dies. The Winner has to be printed to the console at the end. Is is relied only on integer values for the whole program, no floats or doubles are needed. The player has an inventory filled with healing potions too. A healing potion can have a specific healing power.

## Java Game

In Java, we start by creating the `classes` and the `main function`.

```java
record Potion(int strength) {
    public Potion(int strength) {
        if(strength <= 0)
            throw new ArgumentException("A healing potion which does not heal? Who are you?");
        this(strength);
    }
}

class Inventory {
    Potion[] potions;

    public Inventory(Potion[] potions) {
        this.potions = potions;
    }

    public int useNextPotion() {
        if(potions.length == 0) {
            System.out.println("There are no potions left");
            return 0;
        }
        int amount = potions[0].strength;
        Potion[] newPotions = Potion[potions.length - 1];
        System.arraycopy(potions, 1, newPotions, 0, newPotions.length);
        potions = newPotions;
        return amount;
    }
}
```

```java
abstract class Character {
    protected int maxHealth;
    protected int health;
    protected int shieldStrength;
    protected int attackStrength;

    public void heal(int amount) {
        this.health += amount;
        if(this.health > this.maxHealth) {
            this.health = this.maxHealth;
        }
    }

    public void recieveDamage(int amount) {
        int _amount -= (this.shieldStrength > _amount) ? _amount : this.shieldStrength;
        this.health -= (this.health > _amount) ? _amount : this.health;
    }

    public boolean isAlive() {
        return this.health > 0;
    }
}
```

```java
class Player extends Character {
    Inventory inventory;

    public Player(int maxHealth, int health, int attackStrength, int shieldStrength, Inventory inventory) {
        if(maxHealth <= 0)
            throw new ArgumentException("The maximum amount of health must be bigger than 0!");
        if(health < 0)
            throw new ArgumentException("The health cannot be negative!");
        if(shieldStrength < 0)
            throw new ArgumentException("The shield strength must be positive!");
        if(attackStrength < 0)
            throw new ArgumentException("Attack strength must be positive!");

        super.maxHealth = maxHealth;
        super.health = health > maxHealth ? maxHealth : health;
        super.shieldStrength = shieldStrength;
        super.attackStrength = attackStrength;
        this.inventory = inventory;
    }

    public void useNextPotion() {
        super.heal(inventory.useNextPotion());
    }
}
```

```java
class Enemy extends Character {

    public Enemy(int maxHealth, int health, int attackStrength, int shieldStrength) {
        if(maxHealth <= 0)
            throw new ArgumentException("The maximum amount of health must be bigger than 0!");
        if(health < 0)
            throw new ArgumentException("The health cannot be negative!");
        if(shieldStrength < 0)
            throw new ArgumentException("The shield strength must be positive!");
        if(attackStrength < 0)
            throw new ArgumentException("Attack strength must be positive!");

        super.maxHealth = maxHealth;
        super.health = health > maxHealth ? maxHealth : health;
        super.shieldStrength = shieldStrength;
        super.attackStrength = attackStrength;
    }
}
```

```java
public static void main(String[] args) {
    Player player = new Player(100, 100, 20, 30, new Inventory(new Potion[]{
        Potion(10), Potion(20), Potion(30)
    }));
    Enemy enemy = new Enemy(130, 130, 25, 25);

    while(player.isAlive() || enemy.isAlive()) {
        enemy.recieveDamage(player.attackStrength);
        if(!enemy.isAlive())
            break;
        player.recieveDamage(enemy.attackStrength);
        if(!player.isAlive())
            break;
        player.useNextPotion();
    }

    System.out.println((player.isAlive() ? "Player" : "Enemy") + " won!");
}
```

## Flint Game

In Flint, we first start by thinking about which `data` is and will be needed for the program. Then we think about which `functionalities` are required by the program, and only then, when both of these considerations have been made, we think about which `entities` we need and which data and functionalities these entities should have.
As seen, with flint each `func` component only cares about its own functionality. If it has to call functions of other func constructs on the entity, a `link` is used. Through the keyword `extern`, a function can be declared as "defined externally, callable from inside". Whenever `extern` is used, the function is required to be marked as `linked` and linked through the entity to a function of another func. This is more or less the "interface" for the called function. The signatures have to be the same, of course.
This addition, of callable functions which point to extern functions, did not exist in Flint and was added because it is a must-have feature! (No, seriously, things get messy really quick without it...)

```rs
// DATA
data HealthD:
    int maxHealth:
        assert(maxHealth > 0, "The maximum amount of health must be bigger than 0!");
    int health = maxHealth:
        assert(health >= 0, "The health cannot be negative!");
        range(0, maxHealth);
    HealthD(maxHealth, health);


data ShieldD:
    int strength:
        assert(strength >= 0, "The shield strength must be positive!");
    ShieldD(strength);


data AttackD:
    int strength:
        assert(strength >= 0, "Attack strength must be positive!");
    AttackD(strength);


data PotionD:
    int strength:
        assert(strength > 0, "A healing potion which does not heal? Who are you?");
    PotionD(strength);


data InventoryD:
    PotionD[] potions;
    InventoryD(potions);
```

```rs
// FUNCTIONS
func HealthF requires(HealthD h):
    #linked
    def heal(int amount):
        h.health -= amount;
    
    #linked
    def recieveDamage(int amount):
        h.health += amount;
    
    def isAlive() -> bool:
        return h.health > 0;


func AttackF requires(AttackD attack):
    def getAttackStrength() -> int:
        return attack.strength;


func ShieldF requires(ShieldD shield):
    def defendAttack(int attackStrength):
        int strength = attackStrength - shield.strength;
        recieveDamage(strength >= 0 ? strength : 0);
    
    #linked
    def extern recieveDamage(int amount);


func InventoryF requires(InventoryF inventory):
    def useNextPotion():
        if inventory.positons.len() > 0:
            int amount = inventory.potions[^1].strength;
            heal(amount);
            inventory.potions = inventory.potions[:^1:];
        else:
            println("No potions left!");
    
    #linked
    def extern heal();
```

```rs
// ENTETIES
entity Player:
    data:
        HealthD, ShieldD, AttackD, InventoryD;
    func:
        HealthF, ShieldF, AttackF, InventoryF;
    link:
        ShieldF::recieveDamage to HealthF::recieveDamage,
        InventoryF::heal to HealthF::heal;
    Player(HealthD, ShieldD, AttackD, InventoryD);


entity Enemy:
    data:
        HealthD, ShieldD, AttackD;
    func:
        HealthF, ShieldF, AttackF;
    link:
        ShieldF::recieveDamage to HealthF::recieveDamage;
    Enemy(HealthD, ShieldD, AttackD);
```

```rs
// MAIN
def main():
    player := Player(
        HealthD(100, _),
        ShieldD(20), 
        AttackD(30), 
        InventoryD(PotionD[]{10, 20, 30})
    );
    enemy := Enemy(130, _, 25, 25);

    while player.isAlive() and enemy.isAlive():
        enemy.defendAttack(player.getAttackStrength());
        if not enemy.isAlive():
            break;
        player.defendAttack(enemy.getAttackStrength());
        if not player.isAlive():
            break;
        player.useNextPotion();
    
    println(("Player" if player.isAlive() else "Enemy") + " won!");
```