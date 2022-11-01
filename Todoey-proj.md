Use Todoey to learn:
1. [Table View Controller](#TableVC)
2. [Pop up and alert](#Alert)
3. [Intro to AppDelegate.swift](#AppDelegate)
4. [Intro to UserDefaults](#UserDefaults)
5. [SQLite in Swift (Core Data)](#SQLite)
6. [Realm in Swift](#Realm)
7. [Swipe to Delete](#Swipe)
8. [Color Framework Chameleon](#Chameleon)

****
## TableVC
### How to set a new initial view controller?
1. Move the arrow to point to the new view controller as soon as you delete the default view controller; 
   Or select the `table view controller` -> go to `attribute inspector` -> click `is initial view controller` to set any vc as the initial one
<p align="center">
<img width="448" alt="arrow&vc" src="https://user-images.githubusercontent.com/112206446/198566546-11e83829-20d0-4bfe-a702-b63e19ef87f9.png">
</p>

2. Change the name of class and its superclass from `UIViewController` to `UITableViewController`
<p align="center">
<img width="548" alt="todoey_initialvc_name" src="https://user-images.githubusercontent.com/112206446/198568633-b8f0f666-464f-441d-aaad-e6f71ecdc789.png">
</p>

3. Go to `identity inspector` to **link** the new file `TodoListViewController`
<p align="center">
<img width="617" alt="todoey_initialvc_identityInspector" src="https://user-images.githubusercontent.com/112206446/198569108-7a7b33e8-3a6e-45cb-a150-0598de3a5c70.png">
</p>


4. Set reusable identifiers for prototype table cell for code file
  * Table consists of many prototype cells 
  * While coding, we will use the name of identifiers to use them
<p align="center">
<img width="620" alt="reusable_identifier" src="https://user-images.githubusercontent.com/112206446/198570555-2ea0a2f3-fd05-43ef-b7e5-77ae22adb84c.png">
</p>

5. Add navigation(Top) bar
<p align="center">
<img width="305" alt="截屏2022-10-28 上午6 49 07" src="https://user-images.githubusercontent.com/112206446/198572526-3dc8b6bc-d86b-424e-ae63-367f7cb67eff.png">
<img width="526" alt="截屏2022-10-28 上午7 01 49" src="https://user-images.githubusercontent.com/112206446/198572546-fbf5c906-07fd-4bd2-8647-350d7067796a.png">
</p>

### Reusing error of Tableview cell 
Because we use the `dequeueReusableCell`, which means the cell will be moved underneath the table when it is moved off the table from the top.

```swift
// Create a resuable cell
        let cell = tableView.dequeueReusableCell(withIdentifier: "ToDoItemCell", for: indexPath)
```

So, if we linked the property, whether the task is done, to cells, **the reused cell will have the same property as the moved off cell.**

```swift
    // Mark -- Table View Delegate Method
    // didSelectRowAt: tell the delegate a row is selected
    override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        // print(indexPath.row) // 0, 1, 2
        
        
        
       if tableView.cellForRow(at: indexPath)?.accessoryType == .checkmark // return the table cell at specified indexPath, then set its accessoryType as checked
       {tableView.cellForRow(at: indexPath)?.accessoryType = .none}
       else{
           tableView.cellForRow(at: indexPath)?.accessoryType = .checkmark
       }
        
        
        tableView.deselectRow(at: indexPath, animated: true) // select then deselect
        
    }
``` 

[check file show reusing error](https://github.com/kaiagaoqy/iOS-Projects/blob/3f6a9d98bf1dfbe21cd682610d8fab19857d1b69/Todoey-iOS13/drafts/TodoListViewController_reuseError.swift)

To solve that problem, we need to combine the "done" property with items themselves instead of cells
 - Use `class` to store properties
 - Reload data source to update properties once we select/deselect items
 - Set Cell's accessory type of `.checkmark\.none' based on `done` property of each item instead of cells

``` swift
    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        // Create a resuable cell
        let cell = tableView.dequeueReusableCell(withIdentifier: "ToDoItemCell", for: indexPath)
        
        let item = itemArray[indexPath.row]
        cell.textLabel?.text = item.title
        
        // Mark -- Terbary Operator
        // value = condition ? valueIfTrue : valueIfFalse
        // Render cell's accessory type based on 'done' property of each item
        cell.accessoryType = item.done ? .checkmark : .none

        return cell
    }
    
    // Mark -- Table View Delegate Method
    // didSelectRowAt: tell the delegate a row is selected
    override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        // Change the status once users click the item
        itemArray[indexPath.row].done = !itemArray[indexPath.row].done

        tableView.reloadData() // reload datasouce to update its "done" property
        
        tableView.deselectRow(at: indexPath, animated: true) // select then deselect
        
    }
```

<p color="red">But it will also trigger an error because we are trying to save an array of custom object to UserDefaults, which is forbidden!</p>



## Alert
-  How to extend a local variable to larger scope?
> Create a variable with a larger scope to refer to that local variable


## AppDelegate


****
When talking about how to persist data, here are two ways: save data to user default database or a self-created database, eg. SQLite, Realm

## UserDefaults
Save standard data to user defaults as a `.plist` file in a format "Key-Type-Value"
- Attention
 * User defaults is not a database!! It must load ALL DATA synchronically even if you only want to look for any SMALL data
 * It is not Flexible!! and only support very limited cases!!! ( As the example to save custom object mentioned above)

### How to use User Defaults
1. Create a shared defaults object in View Controller to link to our user default database
```swift
let defaults = UserDefaults.standard
```

2. Load data stored in user default database to an variable in `viewDidLoad()` function once the view is loaded up
```swift
override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        // Mark -- usage for "as"
        /**
         as: Upcasts(向上转型)
         as!: Mandatory Downcasting(强制类型转换), trigger "runtime" error if fail to converse data type
         as?: same as "as!", but return nil if fail. optional object if succeed
         */
        if let items = defaults.array(forKey: "TodoListArray") as? [String]{
            itemArray = items
        }
    }
```

- How to grab data from user default db?
``` swift
// let v = defaults.DataType(forKey:"name of key")
defaluts.set(Date(),forKey:"AppLastOPenedByUser" )
let volume = defaults.float(forKey:"Volume")
let lastOpenDate = default.object(forKey:"AppLastOPenedByUser")
let myDic = dictionary(forKey:"aDictionary")
```

3. Save data to database in a "key-value" format
```swift
self.defaults.set(self.itemArray, forKey: "TodoListArray") // save key-value pair to user default database
```

### The swift Singleton Object
An object has only ONE COPY cross the entire project

The most common singleton object is a static variable
``` swift
static let singletonCar = Car()

let myCar1 = Car() // copy one
let myCar2 = Car() // copy two
```

UserDefaults is a singleton object so that we always save data to the same file across all our classes
```swift
let defaults = UserDefaults.standard
```

### NSCoder: A custom UserDefaults
Use NSCoder to save custom object to a `.plist` file.

We can use the statement below to find the latest `.plist` file
``` swift
print(NSSearchPathForDirectoriesInDomains(.documentDirectory, .userDomainMask, true).last! as String)
```
> /Users/kaiagao/Library/Developer/CoreSimulator/Devices/xxxxx/data/Containers/Data/Application/xxxxxx/Document

- Tips: To go to the hidden file "Library", we can open Finder --> click 'Go' --> hold "option" to show "library"

1. Let `class` whose object we want to save conform to the `Codable` protocol.
#### Create custom `.plist`
```swift
let dataFilePath = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent("Item.plist")
```
#### Encoding data
1. Encode the requested date into property list then save it to a given file path

- Tips: `encoder.encode` will throw an error if the program fail to encode the data. So it must be included in a `do-catch` structure

2. 
```swift
            let encoder = PropertyListEncoder()
            do{
                let data = try encoder.encode(self.itemArray) // return an encoded value
                try data.write(to: self.dataFilePath!) // write encoded value to requested file path
            } catch{
                print("Error encoding item array, \(error)")
            }
```

<p align="center">
<img width="619" alt="encoding_NSencoder" src="https://user-images.githubusercontent.com/112206446/198848034-4310448a-4b39-467b-b4a4-ffa167781ea9.png">
</p>

#### Decoding data
Decode data from a property list using a requested format

It is a better way than hard-coded input because it loads up prestored data( works more like a database!)
```swift
    func loadItems(){
        if let data = try? Data(contentsOf: dataFilePath!){
            let decoder = PropertyListDecoder()
            do{
                // decode data from a property list using a requested format
                itemArray = try decoder.decode([Item].self, from: data) // use ".self" to reference the type object instead of only a type name if we are not specifying object
            }catch{
                print("Error decoding plist, \(error)")
            }
        }
    }
```

### Reference
[Language Guide for UserDefaults](https://developer.apple.com/documentation/foundation/userdefaults)
[Pros and Cons of UserDefaults](https://stackoverflow.com/questions/137975/what-are-drawbacks-or-disadvantages-of-singleton-pattern)

## SQLite
SQLite is the default persistent container for core data

- Table: Entity
- columns: Attribute
- rows: NSmanagedObject defined in Item+CoreDataClass.swift automatically
<p align="center">
<img width="304" alt="Core Data vs others" src="https://user-images.githubusercontent.com/112206446/198852886-92091013-d662-4fcd-b09b-44858017ce5f.png">
<img width="404" alt="Core Data flow" src="https://user-images.githubusercontent.com/112206446/198853097-9b6f55c0-1dbe-40ab-a75f-9f209a194523.png">
</p>


### Set up Core Data
<p align="center">
<img width="704" alt="Core Data" src="https://user-images.githubusercontent.com/112206446/198851978-5c101d5c-0544-4e0a-aa11-d738154976b3.png">
</p>

### CRUD
Remember to save items to persistent container whenever values of attributes change
```swift
let context = (UIApplication.shared.delegate as! AppDelegate).persistentContainer.viewContext // go to delegate to grab persistent container
```
#### Create

```swift
    func saveItems(){
        
        do{
            try context.save() // save to container
        } catch{
            print("Error saving context, \(error)")
        }
        tableView.reloadData()
    }

    var itemArray = [Item]() // an array stroes Item objects
    // Append the item into itemArray
    let newItem = Item(context: self.context)
    newItem.title = textField.text!
    newItem.done = false // must be initiate if set as "required"
    self.itemArray.append(newItem) // specify it as TodoListViewController.itemArray
            
    self.saveItems()
```

#### Read

``` swift    
    func loadItems(){
        let request : NSFetchRequest<Item> = Item.fetchRequest()
        do{
            itemArray = try context.fetch(request) // load up to container
        } catch{
            print("Error fetching context, \(error)")
        }
    }
```

#### Update
Change the value then save to persistent container
#### Destroy
```swift
         context.delete(itemArray[indexPath.row]) // 1. remove the data from context
         itemArray.remove(at: indexPath.row)  // 2. remove the item from itemArray to load up table view data source
         self.saveItems() // 3. update to persistant container
```

### NSPredicate
- `NSFetchRequest`: Search criteria used to retrieve data from a persistent store.
- `NSPredicate`: Logical conditions for constraining a search for a fetch
- Please be familiar with those `String` comparisons
 - [NSPredicate Cheatsheet](https://academy.realm.io/posts/nspredicate-cheatsheet/)
 - [Mattt Thompson on NSPredicate](https://nshipster.com/nspredicate/)

``` swift
// use extension keyword to split functions
extension TodoListViewController: UISearchBarDelegate{
    func searchBarSearchButtonClicked(_ searchBar: UISearchBar) {
        let request : NSFetchRequest<Item> = Item.fetchRequest() //search criteria used to retrieve data from a persistent store.

        request.predicate = NSPredicate(format: "title CONTAINS %@", searchBar.text!) // How we want to query our database -->  logical conditions for constraining a search for a fetch
        let sortDescriptor = NSSortDescriptor(key: "title", ascending: true) // order a collection of items according to the "title" property
        request.sortDescriptors = [sortDescriptor] // an array of descriptor to sort the items
        loadItems(with: request)
        tableView.reloadData() // reload data satisfying the fetch request’s critieria.
        
    }
    
    func searchBar(_ searchBar: UISearchBar, textDidChange searchText: String) {
        if searchBar.text?.count == 0{
            loadItems()
            
            DispatchQueue.main.async {
                searchBar.resignFirstResponder()
            }
            
        }
    }
```
- Use Compound Predicate to bind more than one predicate to one request
or the newer predicate would overwrite the old one
```swift
let categoryPredicate = NSPredicate(format: "parentCategory.name MATCHES %@", selectedCategory!.name!)
//        request.predicate = predicte
        // Use compound predicate to avoid overwriting predicate for a request
        if let additionPredicate = predicate{
            request.predicate = NSCompoundPredicate(andPredicateWithSubpredicates: [additionPredicate,categoryPredicate])
        }
        else{
            request.predicate = categoryPredicate
        }
```
#### Why multi-tread?
If we use only one thread, we will freeze up our app or current task, view, etc when we are processing other tasks. Then go back to current task after completing other tasks.

It is not efficient at all! For example, what if our app have many functions and pages interacting with both users and database?

So, we use multi-tread instead.

which means, our user interface(background thread) is not going to freeze up while we are waiting for a process to complete. 
1. Only one `main thread`
2. Process tasks on `background threads`
3. Deliver data back so that we can update the user interface using the `main thread`


- Use dispatch to manage execution of each thread
  1. grab the main thread
  2. Schedules a block asynchronously: **after current runloop finishes**, go back to the main thread and running codes in the clause **in the foreground** to relinquish current status of search bar
```swift
DispatchQueue.main.async {
                searchBar.resignFirstResponder()
            }
```

### Try, Try?, Try!
##### try
The `try` keyword is used to indicate that a method can throw an error. To catch and handle an error, the throwing method call needs to be wrapped in a `do-catch` statement.
```swift
func loadItems(with request:NSFetchRequest<Item> = Item.fetchRequest()){ // set a default value
        do{
            itemArray = try context.fetch(request) // load up to container
        } catch{
            print("Error fetching context, \(error)")
        }
    }
```
Throw errors in `do` clause, and handle errors in `catch` clause
``` swift
do {
    // Initialize Data With Contents of URL
    let data = try NSData(contentsOfURL: URL, options: [])

    ...

} catch {
    // Error Handling
    ...
}
```
##### try!
BETTER NOT USE!!!

- error propagation is disabled.
This means that, if an error does get thrown, your application crashes as the result of a runtime error
##### try?
If the operation fails, the method returns an optional without a value. If the operation succeeds, the optional contains a value.

For example:   

An optional is returned and, if successful, its value bound to the data constant.
``` swift
if let data = try? NSData(contentsOfURL: URL, options: []) {
    print("Data Loaded")
} else {
    print("Unable to Load Data")
}
```
### Reference
[Try, Try?, Try!](https://cocoacasts.com/what-is-the-difference-between-try-try-and-try)

## Realm

### Setup Realm
1. create a `Podfile` in your target project
``` bash
cd Documents/Todoey-iOS13; pod init; open Podfile -a Xcode
```
2. Add framework of `swift` to pod
>\# Uncomment the next line to define a global platform for your project          
>  platform :ios, '9.0'

> target 'Todoey' do.        
>   \# Comment the next line if you don't want to use dynamic frameworks        
>   use_frameworks!       

>   \# Pods for Todoey       
> pod 'RealmSwift'       
> end

3. install realmSwift
``` bash
pod install
```
<p align="center">
<img width="474" alt="install RealmSwift" src="https://user-images.githubusercontent.com/112206446/199189106-17ebee0a-56f3-4ef8-8c12-96d2d1b2bc2f.png">
</p>
4. Open the `workspace`file
- not the `.xcodeproject` file in blue background, but the one in white background!
- Build the project

>If you are facing the error “Framework Not Found”, follow https://developer.apple.com/forums/thread/660864 for instruction. 
Remove arm64 from the setting, run the app, add arm64 back, and run it again. The problem should be fixed.

5. import `RealmSwift` in APPdelegate file and create "data.swift" file[for test]
- APPdelegate
``` swift
         func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Get called when your app gets loaded up, so it's does not matter whether the rest of your code would crash
        // Called before the viewDidLoad function inside the first view controller
        // FYI, viewDidLoad() happens after loading the view
        
        let data = Data()
        data.name = "Kaia"
        data.age = 12
        
        do{
            let realm = try Realm()
            try realm.write{ //both can throw!
                realm.add(data)
            }
        }
        catch{
            print("Error initialising realm \(error)")
        }
        return true
    }
```

- data.swift
```swift
import RealmSwift

class Data: Object{
    @objc dynamic var name: String = "" //dynamically update the value in database while the app is running , which is a concept comes from objective-c
    @objc dynamic var age: Int = 0
}
```

6. find Realm Database
```swift
print(Realm.Configuration.defaultConfiguration.fileURL)
```

- then hit `command+shift+G` and paste the url
- download `swift browser` from App Store or [swift studio](https://studio-releases.realm.io/latest/download/mac-dmg) if you are with M1-chip to view the data

!! Remember to delete your `datamodel` for core data to avoid "redeclaration error" for Realm
<img width="395" alt="realm_category" src="https://user-images.githubusercontent.com/112206446/199217401-121cf170-fb06-4572-bad3-89a89d3e6387.png">
<img width="393" alt="realm_items" src="https://user-images.githubusercontent.com/112206446/199217402-f04ec383-1058-4b6a-b1d5-12fe7ede2c54.png">

### CRUD
[realm document](https://www.mongodb.com/docs/realm/sdk/swift/crud/create/)
#### Create
```swift
            let newCategory = Category()
            newCategory.name = textField.text!

            self.saveCategories(category:newCategory)
            
            // Reload the data to show new items
            self.tableView.reloadData()
```
#### Read
```swift
    func loadCategories(){
        categories = realm.objects(Category.self) // load in all categories
        tableView.reloadData()
    }
```
#### Save
```swift
func saveCategories(category: Category){
        do{
            try realm.write{
                realm.add(category)
            }
        }catch{
            print("Saving Categories error: \(error)")
        }
        
        tableView.reloadData() // reload data from container to current table view because of newly stored data
    }
    
```

#### Update
Same as the "Save"

#### Damage
```swift
      do{
            try realm.write{
                realm.delete(category)
            }
        }catch{
            print("Saving Categories error: \(error)")
        }
```

### Query data
```swift
todoItems = todoItems?.filter("title CONTAINS[cd] %@", searchBar.text!).sorted(byKeyPath:"dateCreated",ascending: true)
```


## Swipe
- [SwipeCellKit Documentation on Github](https://github.com/SwipeCellKit/SwipeCellKit)
- [Link to trash icon](https://github.com/SwipeCellKit/SwipeCellKit/blob/develop/Example/MailExample/Assets.xcassets/Trash.imageset/Trash%20Icon.png) from SwipeCellKit's example
1. install SwipeCellKit and Add icons
> pod 'SwipeCellKit'

2. change custom class from "UITableViewCell" to "SwipeTableViewCell" in StoryBoard
<img width="574" alt="SwipeTableViewCell" src="https://user-images.githubusercontent.com/112206446/199221963-fcaa75ff-76f5-472d-9f2f-30f87fa86f0e.png">

3. Adjust row height for cells
```swift
override func viewDidLoad() {
        super.viewDidLoad()
        
        loadCategories() //load all Categories
        tableView.rowHeight = 80.0
        
    
    }
```

### Inheriting from SwipeTableViewController
Put reusable codes in a View Controller.swift which conforms to `UITableViewController`

Advantages:    

- No need to import SwipeKit in every script
- Override functions in superclass to specialize its own features

1. Create a class with `Cocoa Touch Class`
2. let the class conforms to necessary protocols
```swift
import UIKit
import SwipeCellKit

class SwipeTableViewController: UITableViewController,SwipeTableViewCellDelegate {
override func viewDidLoad() {
        super.viewDidLoad()
    }
}
```
3. Put Reusable codes in here
See more details in


## Chameleon
[Swift 5 compatible Chameleon repo](https://github.com/wowansm/Chameleon/tree/swift5)

### Install 
I use SSH instead of html

``` bash
pod 'ChameleonFramework/Swift', :git => 'git@github.com:wowansm/Chameleon.git', :branch => 'swift5'
```
### Assign random color
```swift
override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        // user super class to create cell
        let cell = super.tableView(tableView,cellForRowAt:indexPath)
        let currentCategory = categories?[indexPath.row]
        cell.textLabel?.text = currentCategory?.name ?? "No Category added"
        cell.backgroundColor = UIColor(hexString: currentCategory?.color ?? "1D98F6")
        return cell
    }
```

### Create gradient flow cells
Change the color based on the number of its row

```swift
            if let color = UIColor(hexString: selectedCategory!.color)?.darken(byPercentage: CGFloat(indexPath.row)/CGFloat(todoItems!.count)){ // Can not be whole/whole --> whole number = 0
                cell.backgroundColor = color
                cell.textLabel?.textColor = ContrastColorOf(color, returnFlat: true)
            }
```