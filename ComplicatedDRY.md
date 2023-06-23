## Summary

DRY (Don't Repeat Yourself) is very simple in principle. If you see duplicated code, you are supposed to consolidate it and put that code in a single place. You can use functions and object-oriented programming techniques to help you achieve this.

In reality, it is not that simple. There are many cases where removing duplication requires techniques that you may not be familiar with.

## Example

Let's say you have the following two methods for shopping on Monday and Friday. They differ in what you are going to buy, but are exactly the same in regards to how you get there and what to do after you return home.

The question is, how do you DRY up your code?

```java
public void goShoppingMonday() {
    pickUpYourShoppingBag();
    driveToTheSupermarket();

    buyFruits();
    buyFish();
    buyIceCream();

    driveHome();
    putStuffIntoTheFridge();
}

public void goShoppingFriday() {
    pickUpYourShoppingBag();
    driveToTheSupermarket();

    buyFruits();
    buyMeat();
    buyCake();

    driveHome();
    putStuffIntoTheFridge();
}
```

```java
// You do shopping by calling these methods
goShoppingMonday();
goShoppingFriday();
```

### Multiple Extract Methods

One way to DRY your code is to do multiple Extract Method refactorings. Then your code may look like this.

This is certainly an improvement, but we have to remember to always first call `goToTheSupermarket()` and then after shopping call `returnFromTheSupermarket()`. It would be nicer if we could always keep these two methods together.

```java
public void goShoppingMonday() {
    goToTheSupermarket();

    buyFruits();
    buyFish();
    buyIceCream();

    returnFromTheSupermarket();
}

public void goShoppingFriday() {
    goToTheSupermarket();

    buyFruits();
    buyMeat();
    buyCake();

    returnFromTheSupermarket();
}

private void goToTheSupermarket() {
    pickUpYourShoppingBag();
    driveToTheSupermarket();
}

private void returnFromTheSupermarket() {
    driveHome();
    putStuffIntoTheFridge();
}
```

```java
// You do shopping by calling these methods
goShoppingMonday();
goShoppingFriday();
```


### Form Template Method refactoring

One way of `goToTheSupermarket()` and `returnFromTheSupermarket()` together is to use the Form Template Method refactoring. Then the code may look like this. 

Note that we are using inheritance and polymorphism, so we need to create a set of classes for this so the code actually becomes more complicated. This approach would be fine if we were doing a lot of other tasks and we needed the classes anyway. However it is clearly an overkill for a simple DRY refactoring.

```java
class Monday extends ShoppingDay {
    protected void buyItems() {
        buyFruits();
        buyFish();
        buyIceCream();
    }
}

class Friday extends ShoppingDay {
    protected void buyItems() {
        buyFruits();
        buyMeat();
        buyCake();
    }
}

class ShoppingDay {
    public void goShopping() {
        pickUpYourShoppingBag();
        driveToTheSupermarket();

        buyItems();

        driveHome();
        putStuffIntoTheFridge();
    }

    abstract protected void buyItems();
}
```

```java
// You do shopping by calling these methods
(new Monday()).goShopping();
(new Friday()).goShopping();
```

### Using Java Lambdas

Functional programming provides a more lightweight solution. Normally, you would send in data and objects as arguments to functions. Functional programming tools like Lambdas (also called anonymous functions) allow you to additionally send in functions. In other words, they let you slot in just the code that you want to change.

This is an extremely powerful technique but was not commonly used up until the 2010s. This idea was simply not part of object-oriented programming and was not available in Java nor PHP until about 10 years ago, although some other languages adopted it much earlier. Lambdas in Java were introduced only in 2014 with the release of Java 8 and previously you had to use anonymous classes for the same purpose. That's why I think it is still underused in Java today, at least by judging from the projects that we are working on.

Interesting, JavaScript uses Lambdas very heavily in almost all aspects of coding, so it's a good idea to practice using this. Ruby also uses them a lot. PHP originally did not make heavy use of Lambdas but Laravel does. Whether you will need to use Lambdas or not will heavily depend on how the methods in your framework or library were designed, and in Java's case it won't be an essential part of your toolbox, but it's good to use occasionally.

```java
public void goShoppingMonday() {
    goToAndReturnFromTheSupermarket(() -> {
        buyFruits();
        buyFish();
        buyIceCream();
    });
}

public void goShoppingFriday() {
    goToAndReturnFromTheSupermarket(() -> {
        buyFruits();
        buyMeat();
        buyCake();
    });
}


interface BuyingFunction {
    void run();
}

public void goToAndReturnFromTheSupermarket(BuyingFunction buyingFunction) {
    pickUpYourShoppingBag();
    driveToTheSupermarket();

    buyingFunction.run();

    driveHome();
    putStuffIntoTheFridge();
}
```

```java
// You do shopping by calling these methods
goShoppingMonday();
goShoppingFriday();
```

## Conclusion

I showed a very common example where DRYing up your code is harder than it initially sounds. Knowing techniques like Lambdas greatly increases your ability to do this. Although usage may be relatively uncommon, if they are supported, I think it is a good idea to try them out and get used to them.

Writing clean code is obviously desirable. It makes it much easier to understand and harder for bugs to lurk in the darkness. It makes it easier to modify in order to adapt to new requirements.

On the other hand, writing clean code is often viewed as a luxury -- something that we will strive to do, but is often neglected in the interest of time. Many developers view clean code as a tradeoff. You either write messy code quickly, or you write clean code slowly. The reality is not that simple.

A lot of the techniques for writing clean code have to be practiced and developed. There are new methodologies that need to be learned. And once you learn these, you will experience that you can actually move faster by writing clean code.

What I have shown above is just one example of where knowing the techniques can make a big difference. 