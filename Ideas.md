* Does `CardCollection` really need to be abstract? If it isn't, then users will be able to use `CardCollection<Card>` without necessarily needing to create a subclass; OTOH, creating a subclass allows a more meaningful class name to be used, improving code readability - and creation of an explicit named subclass can be avoided if need be:
  ```kotlin
  val c = object: CardCollection<Card>() {}
  ```

* Move vararg and string-based constructors up from `BlackjackHand`/`PokerHand` into `CardCollection`?

* Allow `sort()` in `CardCollection` to take a lambda argument specifying a different method of card comparison?