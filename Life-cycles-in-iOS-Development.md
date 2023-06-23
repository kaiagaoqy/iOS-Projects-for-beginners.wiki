## View controller Life Cycle
### What is View Controller
- Apps often have more than one view controller (>= 1)
- VC control what is on the screen 
  - subviews like button
  - animations and interaction(like tapping a button)
  - Connecting models(wrapper of data) and views (UI)

### Life Cycle
|Order|Func|When to use|Example|
|---|---|---|---|
|1|Initialize ViewController|||
|2|viewDidLoad()|After loading content views in (only called once)| for view controller UI customization, such as setting the text property of an on-screen messageLabel|
|3|viewWillAppear()|Before a view controller’s content view is added to the app’s view hierarchy|pre-appearance tasks, such as updating the UI with new information from back-end data models
|4|viewDidAppear() ||After a view controller’s content view is added to the app’s view hierarchy|post-appearance tasks, such as checking if a user is logged in, and presenting a LoginViewController
|5|viewWillDisappear() |Before a view controller’s content view is removed from the app’s view hierarchy. |pre-disappearance tasks, such as committing changes to the database and deregistering observers
|6|viewDidDisappear() |After a view controller’s content view is removed from the app’s view hierarchy. | post-disappearance tasks, such as tearing down the view controller to save memory

## Reference
[1] [UI View Controller Life Cycle](https://stevenpcurtis.medium.com/the-uiviewcontroller-lifecycle-b964cf18256b)