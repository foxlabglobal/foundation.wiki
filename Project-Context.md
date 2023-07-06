![image](https://github.com/pancake-llc/heart/assets/44673303/d96bdc9f-7770-428c-bf94-da4a280cf3f5)

This is the default context menu when you right click on the project area. 
Is it too much stuff and maybe there are menus you will never use in your project.


To solve this problem create a scriptable called `ProjectWindowMenuSettings` and keep it in a folder that exists only on editor and not included in build like folder Editor

Create via menu `Create` > `ContextMenu` > `ProjectWindowMenuSettings`

![image](https://github.com/pancake-llc/heart/assets/44673303/7b496482-31bc-47d0-9e2b-902db3e434cf)


By default it will look like this

![image](https://github.com/pancake-llc/heart/assets/44673303/4b35c1c3-498c-4e2a-816e-7d3700800c77)


And if you leave the Serialized Property list blank, then when you right click on the Project, the context menu will not appear.

Click the Reset To Default button to get the shortened context menu settings or you can add them manually by adding the elements to the list and filling in the correct `Menu Item Path`

And this is the result

![image](https://github.com/pancake-llc/heart/assets/44673303/5cbec4ee-ddd5-4117-8865-236a20bf57e3)

![image](https://github.com/pancake-llc/heart/assets/44673303/95fce477-238b-4fe7-ba36-74790ec1e6b3)


Notes: that if you create `ProjectWindowMenuSettings` before creating `HierarchyMenuSettings` you won't see the ContextMenu to create `HierarchyMenuSettings` anymore so do create `HierarchyMenuSettings` first.

Also don't worry if you want to restore the context menus as they were, just delete the scriptable object file `ProjectWindowMenuSettings`

