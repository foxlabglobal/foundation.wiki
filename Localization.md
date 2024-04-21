You can access it through the wizard window `Tools` > `Pancake` > `Wizard` > `Localization`

![image](https://github.com/pancake-llc/foundation/assets/44673303/b85310fa-de1c-4ed2-bdb9-041659c2a169)


### Setting

- Avaiable Languages: List of languages supported in game localization
- Import Location: Path to directory to import/export data from csv files
- Google Credential: API Key được tạo từ menu Credentials trong API & Serivices trên Google Play Cloud Console
![image](https://github.com/pancake-llc/foundation/assets/44673303/85a8bc4a-cafb-4b35-9928-a038c699eebd)

### Explore

![image](https://github.com/pancake-llc/foundation/assets/44673303/a845bea7-16eb-4397-9751-8fc321693fe5)

#### Button in bottom bar
- Setting : select locale setting
- Reload : reload data display in explore tree
- Create : menu create locale asset
- Rename : rename selected locale in tree
- Delete : delete selected locale asset in tree
- Import : Import locale data from csv file
- Export : Export current locale data in project to csv file
- Translate By : Translate current selected locale asset in tree (only languages have field empty was translated)
- Translate All : Translate all locale asset in  project
- Fill All Localetext: Sync language for all locale text same with list AvaiableLanguage
- AppLanguage : button change current language using in project
- Button Plus : add language for selected locale asset
- Button Minus : remove language in selected locale asset

### Usages

Attach locale component in to object you want to localization (ex: `LocaleTextComponent`, `LocaleFontComponent`, `LocaleMaterialComponent`...)

![image](https://github.com/pancake-llc/foundation/assets/44673303/0ab3c6a9-2d85-45bb-b455-3278fb219e70)

For example, here we will localize Text curent level in the game, we will add component `LocaleTextComponent` which will automatically receive components and properties if the object contains `Text` or `TextMeshProUGUI` component.

We will drag the `LocaleText` asset into the variable or create it directly with the create button. If the text changes value like (Level 1, Level 2, level 3...) we will use format args because the text level here has only one arg so the Format Args array will only have one element. In localeText text_level we fill in the text as follows

![image](https://github.com/pancake-llc/foundation/assets/44673303/277efa94-a800-48b5-adcd-795e8226847e)


Now we want to change the value of the text level somewhere else, instead of declaring `TextMeshProUGUI` and changing the text as before, we will declare `LocaleTextComponent` and use the `UpdateArgs` function.

```csharp
[SerializeField] private LocaleTextComponent localeText;

private void OnValueChanged(int level) { localeText.UpdateArgs($"{level + 1}"); }
```

