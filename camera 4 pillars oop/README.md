# Object-Oriented Programming Data Structure

## Abstraction

```java
abstract class Kamera {
    public abstract void capture();
}
```

## Encapsulation

```java
    private String merk;
    private String lensa;
    private String type;

    public Kamera(String merk, String lensa, String type){
        this.merk = merk;
        this.lensa = lensa;
        this.type = type;
    }

    public String getMerk(){
        return merk;
    }

    public String getLensa(){
        return lensa;
    }

    public String getType(){
        return type;
    }
```

## Inheritance
```java
class DSLR extends Kamera {
    
    public DSLR(String merk, String lensa, String type) {
        super(merk, lensa, type);
    }
```

## Polymorphism
```java
    @Override
    public void capture() {
        System.out.println(getMerk() + " " + getLensa() + " " + getType());
    }
```
## ALL round CODES
```java
abstract class Kamera {

    private String merk;
    private String lensa;
    private String type;

    public Kamera(String merk, String lensa, String type){
        this.merk = merk;
        this.lensa = lensa;
        this.type = type;
    }

    public String getMerk(){
        return merk;
    }

    public String getLensa(){
        return lensa;
    }

    public String getType(){
        return type;
    }

    public abstract void capture();
}


class DSLR extends Kamera {
    
    public DSLR(String merk, String lensa, String type) {
        super(merk, lensa, type);
    }
    

    @Override
    public void capture() {
        System.out.println(getMerk() + " " + getLensa() + " " + getType());
    }
}


class Mirrorless extends Kamera {
    
    public Mirrorless(String merk, String lensa, String type) {
        super(merk, lensa, type);
    }


    @Override
    public void capture() {
        System.out.println(getMerk() + " " + getLensa() + " " + getType());
    }
}


public class Main {
    public static void main(String[] args) {
        Kamera cam1 = new DSLR("Nikon", "Lensa Tele", "D90");
        Kamera cam2 = new Mirrorless("Sony", "Lensa Wide", "A7IV");

        cam1.capture();
        cam2.capture();
    }
}
```
