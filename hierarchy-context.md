![image](https://github.com/pancake-llc/heart/assets/44673303/6e9dce10-525a-4417-bb5c-6065062d9447)


This is the default context menu when you right click on the gameObject in Hierarchy. Is it too much stuff and maybe there are menus you will never use in your project.

To solve this problem create a scriptable called `HierarchyMenuSettings` and keep it in a folder that exists only on editor and not included in build like folder Editor

Create via menu `Create` > `ContextMenu` > `HierarchyMenuSettings`

![image](https://github.com/pancake-llc/heart/assets/44673303/ddf982dd-40e8-4ed2-9184-501293492bb2)

By default it will look like this

![image](https://github.com/pancake-llc/heart/assets/44673303/0f295ce9-613e-4cc0-8564-04e70a1e9bd9)

And if you leave the Serialized Property list blank, then when you right click on the Hierarchy, the context menu will not appear.

Click the Reset To Default button to get the shortened context menu settings or you can add them manually by adding the elements to the list and filling in the correct Menu Item Path

And this is the result

![image](https://github.com/pancake-llc/heart/assets/44673303/8d7f4149-4624-4ffe-938f-9df6921a401b)


![image](https://github.com/pancake-llc/heart/assets/44673303/36160a93-e3a0-4bc4-b85a-77ab070bba8b)

Notes: Also don't worry if you want to restore the context menus as they were, just delete the scriptable object file `HierarchyMenuSettings`