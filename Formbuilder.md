* [Formbuilder configuration](#formbuilder)
* [General field configuration](#general-configuration-for-every-single-field)
* [SingleLine](#singleline)
* [Email](#email)
* [Password](#password)
* [Text area](#textarea)
* [Rich text area](#richtextarea)
* [Check box list](#checkboxlist)
* [Radio list](#radiolist)
* [Resource](#resource)
* [Drop down list](#dropdownlist)

# Formbuilder

Formbuilder is created to ease the job of backend developers.

```javascript
var config   = {
    storageURL: "http://www.domain.com/admin/api/service-name",
    availableLanguages:["en", "de"],
    buttons: [{ "label": "Submit", "type": "submit", "attributes": { "class": "center-block" } }],
    structure: [],
    divID:"#form"
};

var form = HCService.FormManager.createForm (config);
```

Parameter | Usage |
--- | --- |
storageURL | URL of an API where the data should be parsed via AJAX call, if nothing is provided it is posting to SELF |
availableLanguages | When form have some fields which are multilanguage those language needed to be added here first |
buttons | If there is a need for form to have submit button as Login, additional clases or other attributes |
structure | Array of objects for each field |
divID | Location in HTML where form should be generated, if empty form will be added to body |

## General configuration for every single field.

These parameters are used by every single field

```javascript
{
  type: "typeOfField",
  fieldID: "fieldID",
  label: "FieldLabel",
  readonly: 1,
  required: 1,
  requiredVisible: 1,
  hidden: 1,
  note: "Annotation",
  placeholder: 1,
  tabID: "Tab name",
  dependencies: [{"field_id":"","field_value":""},{"field_id":""}],
  ignoreContent:1
}
```
Parameter | Usage |
--- | --- |
type | Type of a field every field will have its own unique type (all types are described below) |
fieldID | ID of the field or value. Under which name it should be sent to backend |
label | Label of the field |
readonly | Is field read only or editable |
required | Is this field required |
requiredVisible | Should required be visible (*) |
hidden | Used in edit forms to hide some information so user can not see it but it required for submit |
note | Annotation for input field (password needs to be 8-20 symbols and etc) |
placeholder | Should field have a visible label or should the label be added as PlaceHolder |
tabID | Form can be splitted into tabs, each field can be assigned to a tab |
dependencies | Field dependency on other fields, when donor field has specific content value or when donor field has specific value, only then this field id should be visible. Value is optional |
ignoreContent| Field will act as option for saving record, but not actual record value (for example call some function after save is complete) |

## SingleLine
Simple single line with multilanguage support.

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "singleLine",
  fieldID: "singleMultiLanguageLine",
  label: "Single Line",
  editable: 1,
  required: 1,
  requiredVisible: 1,

  multiLanguage:true,
  requiredLanguages:["lt", "en"],
  maxLength:255
}
```

Parameter | Usage |
--- | --- |
multiLanguage | Does this field support multi language data input |
requiredLanguages | If some languages are strictly required here must be it's list |
maxLength | Maximum input length for a single line |

## Email
Email input line, validates email structure

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "email",
  fieldID: "email",
  label: "Email",
}
```

Parameter | Usage |
--- | --- |
 - | No additional parameters are required |
 
## Password
Password input line, allows user to enter password

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "password",
  fieldID: "password",
  label: "Password",
}
```

Parameter | Usage |
--- | --- |
 - | No additional parameters are required |

## TextArea
Simple text area with multi language support

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "textArea",
  fieldID: "textArea",
  label: "TextArea",
  
  multiLanguage: 1,
  requiredLanguages: ['en', 'de'],
  rows:"5"
}
```

Parameter | Usage |
--- | --- |
 multiLanguage | Does this field support multi language data input |
requiredLanguages | If some languages are strictly required here must be it's list |
rows | Amount of rows to display |

## RichTextArea
TyniMCE based rich text editor with multi language support

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "richTextArea",
  fieldID: "richTextArea",
  label: "Rich Text Area",
  
  multiLanguage: 1,
  requiredLanguages: ["en", "de"],
  height: 500,
  plugins: [],
  toolbar: []
}
```

Parameter | Usage |
--- | --- |
 multiLanguage | Does this field support multi language data input |
requiredLanguages | If some languages are strictly required here must be it's list |
plugins | Which tinymce plugins should be used |
toolbar | What items toolbar should use |

## CheckBoxList
Check box list

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "checkBoxList",
  fieldID: "checkBoxList",
  label: "Check Box List",
  
  options: [{"id":"id", "label":"label", "children":[]}],
}
```

Parameter | Usage |
--- | --- |
options | Array of available options, contains objects with ID and Label. Also each object can contain children array where more options can be added. |

## RadioList
RadioList

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "radioList",
  fieldID: "radioList",
  label: "Radio List",
  
  options: [{"id":"id", "label":"label"}],
}
```

Parameter | Usage |
--- | --- |
options | Array of available options, contains objects with ID and Label.|

## Resource
Upload resource to server

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "resource",
  fieldID: "logo_id",
  label: "Logo",
  
  uploadURL: "Upload url",
  viewURL: "View url",
  sortable: true,
  uploadDataTypes: ["image/jpg","image/jpeg","image/png"],
  uploadSize: 1024000,
  fileCount: 8
}
```

Parameter | Usage |
--- | --- |
uploadURL | A HTTP URL where file should be uploaded, Response should return ["id":"real_id"] |
viewURL | A URL where from the file should be retrieved, format: viewURL + real_id |
sortable | Can images be sorted or not |
uploadDataTypes | Mimetypes of files, which are available for upload |
uploadSize | Size in Bytes for a single resource |
fileCount | How many files can be uploaded |


## DropDownList
A drop down list. Based on [select2](https://select2.github.io/) code base

### Configuration and usage:
Goes into structure array of form configuration.

```javascript
{
  type: "dropDownList",
  fieldID: "list_id",
  label: "Select",
  
  options: [[id:"uuid", "label":"Option 1"]],
  search: [
    minimumInputLength: 1,
    maximumSelectionLength: 1,
    ...
  ],
  dependencies:[
    [
      field_id: "field_id",
      options_url: http:://myproject.com/data-for-dropdownlist,
    ]
  ]
}
```

Parameter | Usage |
--- | --- |
options| Data list already available, and can be set when form will pop up |
search | This field parsing data to [select2 options](https://select2.github.io/options.html) to enable its functionality |
dependencies | An array with dependencies and options_url. Options_url parameter defines the url where the filtered data should be loaded from. It will automatically add `?field_id=field_value` to the url then field with `field_id` will change. And of course it will load available data. |

Dependencies array element:
```json
[
"field_id":"field_id",
"field_value":"value",
"options_url":"http://...",
"send_as":"new_id"
]
```