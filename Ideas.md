### Abstractness

Does `CardCollection` really need to be abstract?

### Use of Generics

Could make `CardCollection` a parameterised type:

```kotlin
abstract class CardCollection<T: Card>() {
    protected var cards = mutableListOf<T>()
    ...
}
```

Leading to

```kotlin
class Shoe(numDecks: Int = 6): CardCollection<BaccaratCard>() {
    ...
}

class BaccaratHand: CardCollection<BaccaratCard>() {
    ...
}
```

### Dealing of Cards

Could call `removeFirstOrNull()` on underlying list instead of `removeFirst()` - in which case the return type of `deal()` would become `Card?` and code using `Shoe` would need to change.

For example, `dealInitialCards()` in `BaccaratGame` would change to
```kotlin
fun dealInitialCards() {
    repeat(2) {
        shoe.deal()?.let { player.add(it) }
        shoe.deal()?.let { banker.add(it) }
    }
    showHands()
}
```