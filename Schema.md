### Model Data Structure
```
struct Drink {
    let UUID: String
    let createdAt: Date
    let rating: RatingScale
    let location: CLLocation
    let category: Category
    let photoURL: URL
    let name: String?
    let comment: String?
}
``` 
There are five different cases in `RatingScale`, including `notRecommended`, `mediocre`, `good`, `veryGood`, and `outstanding`.
There are also five different cases in `Category`, including `beer`, `wine`, `whiskey`, `sake`, and `other`.

### Realm Object Schema
```
final class DrinkObject: Object {
    dynamic var UUID: String = "" // Primary key
    dynamic var createdAt: Date = Date()
    dynamic var rating: Int = 0
    dynamic var latitude: Double = 0.0
    dynamic var longitude: Double = 0.0
    dynamic var category: String = ""
    dynamic var photoURLString: String = ""
    dynamic var name: String? = nil
    dynamic var comment: String? = nil
}
```