* Does `CardCollection` really need to be abstract? If it isn't, then users will be able to use `CardCollection<Card>` without necessarily needing to create a subclass; OTOH, creating a subclass allows a more meaningful class name to be used, improving code readability - and creation of an explicit named subclass can be avoided if need be:
  ```kotlin
  val c = object: CardCollection<Card>() {}
  ```

* Move vararg and string-based constructors up from `BlackjackHand`/`PokerHand` into `CardCollection`?

* Move generation of string representations up into `CardCollection`?

* Support use of chars/strings other than space to separate cards in string representations of a collection?

  * By overloading `toString()` and adding a parameter to `plainString()`

    ```kotlin
    fun toString(sep: String) { ... }
    fun plainString(sep: String = " ") { ... }
    ```

* Allow optional prefix and suffix when generating string reps? Together with support for alternate seperators, this would allow generation of representations like `[AC,JH]` or `<TS:3C:9D:4S:9H>`.

* Replace infix `contains` in `CardCollection` with operator equivalent? Or support both variants?

* Allow `sort()` in `CardCollection` to take a lambda argument specifying a different method of card comparison?