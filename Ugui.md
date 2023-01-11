## Popup

### Store popup in addressable
![image](https://user-images.githubusercontent.com/44673303/211753120-3f4e1d2e-ea94-4756-8491-0feb99303f43.png)

To use popup with addressable, you need to import addressable package and enable `For Popup` option as shown above

When using addressable you must mark the prefab popup as addressable and set it as `popup`

![image](https://user-images.githubusercontent.com/44673303/211755872-e16ff984-fe7d-4085-aa40-89ce86713d01.png)


After marking as addressable you can find it in menu `Window` > `Asset Management` > `Addressables` > `Groups`

![image](https://user-images.githubusercontent.com/44673303/211755510-4b7ea5b6-030c-4bbb-a2a5-079864addbd0.png)

> Note: the addressable name will always have to match the name class. If you mark using the Mark As Popup button this will always be true

### Store popup in resources
![image](https://user-images.githubusercontent.com/44673303/211753179-6fd32469-9252-420b-b644-9f514bc8f937.png)

To use popup with Resources, you need to disable the addressable module or disable the "For Popup" option as shown above

When using with resources prefab your popup needs to be placed in the `Resources/Popup` folder

![image](https://user-images.githubusercontent.com/44673303/211759048-f77d96b7-dc01-4f9b-bf9a-16aed7749d60.png)


> Note: that the prefab name of the popup will have to match the name of the class


### Syntax

The syntax to use is quite simple

> using Pancake.UI;

```csharp
Popup.Show<PopupSetting>();
```

```csharp
Popup.Show<PopupSetting>(Callback);
    
private void Callback(PopupSetting popup)
{
  // TO_DO
}
```

#### Where are popups spawn?

You need to add the `PopupRootHolder` script to the canvas which will contain the entire popup

![image](https://user-images.githubusercontent.com/44673303/211760840-1d8ac7d4-3cad-43bd-befc-3277769cf7c3.png)

