### Model Data Structure
```
struct Drink {
    let drinkID: String
    let createdAt: Date
    let rating: RatingScale // Include notRecommended, mediocre, good, veryGood, and outstanding
    let location: CLLocation
    let category: Category // Include beer, wine, whiskey, sake, and other
    let photoURL: URL
    let name: String?
    let comment: String?
}
``` 

### Realm Object Schema
```
final class DrinkObject: Object {
    dynamic var drinkID: String // Primary key
    dynamic var createdAt: Date
    dynamic var rating: Int
    dynamic var latitude: Double
    dynamic var longitude: Double
    dynamic var category: String
    dynamic var photoURLString: String
    dynamic var name: String?
    dynamic var comment: String?
}
```