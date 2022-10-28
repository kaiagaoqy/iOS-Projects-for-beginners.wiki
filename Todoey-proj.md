Use Todoey to learn:
1. [Table View Controller](#TableVC)
2. [Pop up and alert](#Alert)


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
<img width="626" alt="截屏2022-10-28 上午7 01 49" src="https://user-images.githubusercontent.com/112206446/198572546-fbf5c906-07fd-4bd2-8647-350d7067796a.png">
</p>



## Alert
-  How to extend a local variable to larger scope?
> Create a variable with a larger scope to refer to that local variable