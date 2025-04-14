You can access it through the wizard window `Tools` > `Pancake` > `Wizard` > `Localization`

![image](https://github.com/pancake-llc/foundation/assets/44673303/c987b077-f6c6-4c6f-aa2f-4f8e2a59ceae)

### Enabling the API

You must enable the Cloud Translation API for your project. For more information on enabling APIs, see the [Service Usage documentation](https://cloud.google.com/service-usage/docs/enable-disable).

Enable the Cloud Translation API.

[Enable the API](https://console.cloud.google.com/flows/enableapi?apiid=translate.googleapis.com)



### Setting

- Avaiable Languages: List of languages supported in game localization
- Detect Device Language: First time open app using device language to display locale
- Import Location: Path to directory to import/export data from csv files
- Google Translate API Key: API Keys are generated from the Credentials menu in API & Serivces on the Google Play Cloud Console

![image](https://github.com/pancake-llc/foundation/assets/44673303/85a8bc4a-cafb-4b35-9928-a038c699eebd)

- Spreasheet Key: your google sheet identifier, from your browser's address bar, you can extract your Google Sheet identifier. The format is like this:

![image](https://github.com/pancake-llc/foundation/assets/44673303/e0dc99c3-c3fe-4f88-96df-da2382162081)

- Service Account Credential

First, visit [Google API Console](https://console.cloud.google.com/). Pick `API & Services` > `Credentials` from sidebar menu.

Create project if you don't have any. Then pick `Create Credentials` > `Service Account`.

![image](https://github.com/pancake-llc/foundation/assets/44673303/77642954-41a5-4341-94ff-4cf00235caf8)

Then please fill in all information

![image](https://github.com/pancake-llc/foundation/assets/44673303/331abeaf-4ce1-4162-bacc-349f830face0)

Then create successful now you can get key service account Credential by click your new service account and select `Keys` tab. Pick `Add Key` > `Create New Key`.

![image](https://github.com/pancake-llc/foundation/assets/44673303/b7c4d32d-7b20-42b4-9b78-c2546f5ac8f5)

![image](https://github.com/pancake-llc/foundation/assets/44673303/a7f8a01f-0fde-4786-b9aa-6d29af7c8f3b)

After you have downloaded this key, copy its contents and fill in the `Service Account Credential` field

**Note that you need to enable Google Sheet API service on google cloud console**

![image](https://github.com/pancake-llc/foundation/assets/44673303/6c63f594-612c-4ae1-9fd9-e6963ed55b3c)

Now go back to your google sheet and share this sheet with the email of the service account you just created so this account has access

![image](https://github.com/pancake-llc/foundation/assets/44673303/852f6b2f-df09-454d-95e9-2bd2acdfb546)

At this point, you can press the import button right next to the spreadsheet field to retrieve all the data from the google sheet and create new locale text if not available. If available, the content will be updated, including changes. like adding a new language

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

