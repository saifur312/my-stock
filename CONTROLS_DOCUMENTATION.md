# Angular Controls Documentation



### VERSION HISTORY

#### [v0.1.3] - 2026-03-16

**Added**
- New Address Component

**Fixed**
- Panel header unique ID issue
- Input time error message style
- Sorting issue in all-pending list in approval menu
- Input select option field issue
- Alignment of number column on DataGrid
- Date picker onBlur issue
- First path search issue
- Navbar action button enable/disable issue

---

This documentation provides comprehensive information about all the custom controls and components available in the application. Each component follows a consistent format with features, import statements, parameter tables, and usage examples.

## Table of Contents
1. [InputTextBox](#inputtextbox)
2. [Button](#button)
3. [InputAmount](#inputamount)
4. [AmountInWord](#amountinword)
5. [OfficeBox](#officebox)
6. [InputTextArea](#inputtextarea)
7. [InputTime](#inputtime)
8. [Switch](#switch)
9. [InputDate](#inputdate)
10. [MonthYearPicker](#monthyearpicker)
11. [InputAddressSearch](#inputaddresssearch)
12. [FileInput](#fileinput)
13. [InputNumber](#inputnumber)
14. [InputIdBox](#inputidbox)
15. [InputSelectOptionField](#inputselectoptionfield)
16. [InputTag](#inputtag)
17. [File Preview Components](#file-preview-components)
18. [Chart Components (ApexCharts)](#chart-components-apexcharts)
19. [Data Grid Component](#data-grid-component)
20. [Expansion Panel Controls](#expansion-panel-controls)
21. [Modal Components](#modal-components)
22. [Multi-Select Components](#multi-select-components)
23. [Generic Table Component](#generic-table-component)
24. [Real-World Usage Patterns & Best Practices](#real-world-usage-patterns--best-practices)
25. [Navbar Action Controls](#navbar-action-controls)
26. [Grid Layout with Multiple Display Modes](#grid-layout-with-multiple-display-modes)

---

**Every component Required fields**
```html
<input-text-box
  [frmGroup]="form"
  [controlName]="'firstName'"
  [label]="'First Name'">
</input-text-box>
```


### Special Required Fields:

1. **Amount in Word**
  => `[currency]="selectedCurrency()"` - Currency code (e.g., 'BDT', 'USD')

2. **Dropdowns (InputSelectOptionField)**
  => `[options]="dropdownOptions"` - Array of { key: any, value: string }
  => `(onSelect)="handleCategorySelection($event)"` - Selection event handler

3. **Multi-select (GenericMultiInputSelectOption)**
  => `(selectionChange)="onCategoryChanged($event)"` - Selection change event

4. **Data Grid**
  => `[dataSource]="sampleTransactions()"` - Array of data objects for loading


## Common Fields for all components

The following table lists the common input and output properties shared across most input components in the application:

### Common Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | The parent Reactive Form group (required for form components) |
| controlName | string | — | The form control name (required for form components) |
| label / labelText | string | — | Label text displayed with the input (required) |
| placeholder | string | '' | Placeholder text shown when input is empty |
| isReadonly | boolean | false | Makes input read-only, preventing user modifications |
| displayMode | 'vertical' \| 'horizontal' \| 'outline' | 'vertical' | Controls layout orientation and appearance |
| tooltip | string | '' | Tooltip text displayed on hover |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Position of tooltip relative to element |
| tooltipDelay | number | 500 | Delay (in ms) before tooltip appears |
| tooltipClass | string | 'custom-tooltip' | CSS class applied to tooltip |
| customErrorMessages | { [key: string]: string } | {} | Map of custom error messages for validation errors |
| id | string | '' | HTML ID attribute for the element |
| enable / visible | boolean | true | Enable/disable or show/hide the component |

### Common Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| valueChanged | string \| any | Emitted when the input value changes |
| onChanged | any | Generic change event emitter |
| onBlurred | any | Fired when the component loses focus |
| onChange | Event | Fired on native change events |
| onInput | Event | Fired on native input events |

### Common Required Fields Pattern
Most form-based components follow this minimal required pattern:
```html
<app-component 
  [frmGroup]="form" 
  [controlName]="'fieldName'" 
  [label]="'Field Label'">
</app-component>
```

### Notes
- **FormGroup integration**: Most input components require integration with Angular Reactive Forms via `frmGroup` and `controlName`.
- **Validation**: Components typically leverage Angular's built-in validators (`Validators.required`, `Validators.min`, etc.) and support custom error messages.
- **Display modes**: The `displayMode` property controls visual presentation (vertical stacking, horizontal alignment, or outline style).
- **Tooltip support**: Nearly all components support tooltips with configurable position, delay, and custom styling.
- **Layout flexibility**: Components support `displayMode` for flexible layout control with options: 'vertical', 'horizontal', or 'outline'.




## InputTextBox

🚀 **Features**
• Works with Reactive Forms (FormGroup, FormControl)
• Supports min/max length validation
• Prevents special characters when disabled
• Tooltip support with configurable position & class
• Custom error messages
• Readonly mode
• Vertical or horizontal layout
• Clear button to reset input
• Output events for value changes, double click, blur and F8 key events

📦 **Importing the Component**
```typescript
import { InputTextBox } from './input-text-box/input-text-box';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | The parent form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Label text displayed above input (required) |
| type | string | 'text' | Input type (text, number, password, etc.) |
| isReadonly | boolean | false | Makes input readonly |
| placeholder | string | 'Enter ' + label | Placeholder text |
| minLength | number | — | Minimum length validation |
| maxLength | number | — | Maximum length validation |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout orientation |
| isAllowSpecialChars | boolean | true | Prevents special characters if false |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip show delay in ms |
| tooltipClass | string | 'custom-tooltip' | CSS class for tooltip |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |
| isVertical | boolean | false | If true, layout is vertical |


### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onDoubleClick | void | Emits when input is double-clicked |
| valueChanged | string | Emits when value changes |
| onChanged | any | Emits control changes |
| onBlurred | any | Emits when input loses focus |
| onF8 | void | Emits when F8 key is pressed (shortcut event) |

**Required fields**
```html
<input-text-box [frmGroup]='form' [controlName]="'firstName'" [label]="'First Name'"></input-text-box>
```
📚 **Other Usage Examples**
```html
<input-text-box [frmGroup]='form' [controlName]="'password'" [label]="'Password'" 
[type]="'password'"></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'city'" [label]="'City'" 
[placeholder]="'Enter your city name'"></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'employeeId'" [label]="'Employee ID'" 
[isReadonly]='true'></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'username'" [label]="'Username'" 
[minLength]='3' [maxLength]='10'></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'phone'" [label]="'Phone Number'" 
></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'username'" [label]="'Username'" 
[isAllowSpecialChars]='false'></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'email'" [label]="'Email'" 
[tooltip]="'We will never share your email.'" [tooltipPosition]="'right'" 
[tooltipClass]="'info-tooltip'"></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'email'" [label]="'Email'" 
[customErrorMessages]="{ email: 'Please enter a valid email address', domain: 'Email must be from company.com' }"></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'customerCode'" [label]="'Customer Code'" 
(onDoubleClick)='openCustomerLookup()'></input-text-box>
<input-text-box [frmGroup]='form' [controlName]="'phone'" [label]="'Phone'" 
(valueChanged)='onPhoneChanged($event)'></input-text-box>
```

---

## Button

🚀 **Features**
• Material Design icons support
• Enable/disable functionality
• Visibility control
• Custom CSS classes and inline styles
• Click event handling
• Value change events
• Consistent theming

📦 **Importing the Component**
```typescript
import { GenericButton } from '../generic-component-type/generic-button/generic-button';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| id | string | '' | Button ID attribute |
| value | string | '' | Button value |
| cssClass | string | '' | Additional CSS classes |
| styles | string | '' | Inline styles |
| enable | boolean | true | Enable/disable button |
| visible | boolean | true | Show/hide button |
| label | string | '' | Button label text |
| icon | string | '' | Material icon name |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| valueChanged | string | Fired when button value changes |
| onClick | MouseEvent | Fired when button clicked |

📚 **Usage Examples**
```html
<generic-button label="Save" icon="save" (onClick)="saveForm()"></generic-button>
<generic-button label="Delete" icon="delete" cssClass="btn-danger" [enable]="canDelete" (onClick)="deleteItem()"></generic-button>
<generic-button label="Download" icon="download" value="pdf" (onClick)="downloadFile($event)" (valueChanged)="onValueChange($event)"></generic-button>
<generic-button label="Submit" [enable]="formValid" cssClass="btn-primary" (onClick)="submitForm()"></generic-button>
```

## InputAmount

🚀 **Features**
• Amount validation with min/max constraints
• Decimal places control
• Leading zeros prevention
• Negative amount handling
• Numeric-only input with decimal support
• Clear functionality with built-in button
• Multiple display modes (vertical/horizontal/outline)
• Tooltip support with positioning
• Reactive forms integration

📦 **Importing the Component**
```typescript
import { InputAmount } from './input-amount/input-amount';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| decimalPlaces | number | 2 | Number of decimal places allowed |
| allowLeadingZeros | boolean | false | Allow leading zeros in input |
| allowNegative | boolean | false | Allow negative amounts |
| maxLen | number | undefined | Maximum length of input |
| maxAmt | number | undefined | Maximum amount allowed |
| minAmt | number | undefined | Minimum amount allowed |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| isReadonly | boolean | false | Read-only state |
| enable | boolean | true | Enable/disable input |
| placeholder | string | '' | Placeholder text |
| cssClass | string | '' | Additional CSS classes |
| labelText | string | '' | Alternative label text |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |
| isVertical | boolean | false | If true, layout is vertical |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onBlurred | any | Fired when input loses focus |
| onChanged | any | Fired when amount value changes |
| valueChanged | string | Emits the current string value when changed |
| valueChange | any | Emits on value change events (input-level) |

📚 **Usage Examples**
```html
<input-amount [frmGroup]="frmGroup" [controlName]="'amount'" [label]="'Transaction Amount'" displayMode="outline" [decimalPlaces]="2" [allowLeadingZeros]="false" [maxLen]="12" [tooltip]="'Amount affects tax calculation'" (onBlurred)="onBlur($event)" (onChanged)="onAmountChanged($event)"></input-amount>
<input-amount [frmGroup]="frmGroup" [controlName]="'budgetAmount'" [label]="'Budget Amount'" displayMode="horizontal" [decimalPlaces]="2" [allowNegative]="false" [maxAmt]="1000000" [tooltip]="'Maximum budget amount is 1M'" (onChanged)="updateBudget($event)"></input-amount>
<input-amount [frmGroup]="frmGroup" [controlName]="'salary'" [label]="'Monthly Salary'" [decimalPlaces]="2" [maxLen]="10" [isReadonly]="false" (onChanged)="calculateTax($event)"></input-amount>
```

---

## AmountInWord

🚀 **Features**
• Converts numeric amounts into words with currency support
• Supports multiple currencies with configurable names, subunits and symbols
• Uses Indian number system (Lakh/Crore) for BDT/INR and Western system (Million/Billion) for others
• Handles decimal/subunit conversion (e.g., Taka and Paisa, Dollar and Cent)
• Reactive Forms integration and validation-aware behavior
• Runtime addition of new currency configurations via API

📦 **Importing the Component**
```typescript
import { InputAmountInWord } from './input-amount-in-word/input-amount-in-word';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| currency | string | 'BDT' | Currency code used for conversion (e.g., 'BDT', 'USD') |
| decimalPlaces | number | 2 | Number of decimal places to consider for subunits |
| allowNegative | boolean | false | Allow negative amounts |
| allowLeadingZeros | boolean | false | Allow leading zeros in input |
| maxLen | number | undefined | Maximum input length |
| maxAmt | number | undefined | Maximum allowed amount |
| minAmt | number | undefined | Minimum allowed amount |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout orientation |
| isReadonly | boolean | false | Read-only mode |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| valueChange | any | Emitted on value change events (input-level) |
| valueChanged | string | Emits the current raw string value when changed |
| onChanged | any | Generic change event emitter |
| onBlurred | any | Fired when the control loses focus |
| onInput | Event | Fired on native input events |
| onChange | Event | Fired on native change events |

📚 **Usage Examples**
```html
<input-amount-in-word
  [frmGroup]="form"
  [controlName]="'amountInWords'"
  [label]="'Amount'">
</input-amount-in-word>

<!-- With currency selection and custom options -->
<input-amount-in-word [frmGroup]="form" [controlName]="'payment'" [label]="'Payment Amount'" [currency]="'USD'" [decimalPlaces]="2" [allowNegative]="false" (valueChanged)="onAmountWordChanged($event)"></input-amount-in-word>
```

🧰 **Notes & API**
- Use `amountToWord()` (component method) to get the converted string programmatically.
- Add new currencies dynamically with `addCurrencyConfig({ code, name, subunit, symbol })`.
- Retrieve available currency configurations with `getAvailableCurrencies()`.


## OfficeBox

🚀 **Features**
• Office code lookup with automatic name display
• Real-time office name updates
• Character restrictions and length validation
• Built-in office database mappings
• Multiple display modes support
• Input validation with error handling
• Reactive forms integration
• Tooltip support

📦 **Importing the Component**
```typescript
import { InputOfficeBox } from './input-office-box/input-office-box';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| id | string | '' | Input ID attribute |
| placeholder | string | 'Enter Office Code' | Placeholder text |
| enable | boolean | true | Enable/disable input |
| visible | boolean | true | Show/hide input |
| isReadonly | boolean | false | Read-only state |
| allowSpecialChars | boolean | false | Allow special characters |
| maxLen | number | undefined | Maximum length |
| minLen | number | undefined | Minimum length |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| errorMessage | string | 'Invalid Office Code' | Default error message |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |
| isVertical | boolean | false | If true, layout is vertical |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| valueChanged | number | Fired when office code value changes |
| onChanged | {officeCode: string, officeName: string} | Fired with office details |
| onBlurred | any | Fired when input loses focus |

📚 **Usage Examples**
```html
<input-office-box [frmGroup]="frmGroup" [controlName]="'officeCode'" [label]="'Office Code'" displayMode="outline" [enable]="true" [visible]="true" [maxLen]="4" [placeholder]="'Enter office code'" (onChanged)="onOfficeSelected($event)"></input-office-box>
<input-office-box [frmGroup]="frmGroup" [controlName]="'branchOffice'" [label]="'Branch Office'" displayMode="horizontal" [allowSpecialChars]="false" [maxLen]="4" [minLen]="3" [tooltip]="'Enter valid office code'" (onChanged)="updateBranchInfo($event)" (onBlurred)="validateOffice($event)"></input-office-box>
```

## InputTextArea

🚀 **Features**
• Auto-resize functionality based on content
• Configurable min/max rows with auto-expansion
• Character validation with error display
• Vertical/horizontal layout options
• Optional row count display
• Integration with reactive forms validation
• Width and column controls
• Placeholder support

📦 **Importing the Component**
```typescript
import { InputTextArea } from './input-text-area/input-text-area';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | '' | Input label |
| id | string | '' | Textarea ID attribute |
| placeholder | string | '' | Placeholder text |
| rows | number | 1 | Initial number of rows |
| cols | number | undefined | Number of columns |
| minRows | number | undefined | Minimum number of rows |
| maxRows | number | undefined | Maximum number of rows |
| minCols | number | undefined | Minimum number of columns |
| maxCols | number | undefined | Maximum number of columns |
| width | string | '100%' | Textarea width |
| maxWidth | string | '' | Maximum width |
| minWidth | string | '' | Minimum width |
| widthClass | string | '' | CSS class for width control |
| showRowCount | boolean | false | Show row count indicator |
| showCharacterCount | boolean | true | Show character count indicator |
| autoResize | boolean | false | Enable auto-resize based on content |
| showManualResize | boolean | true | Show manual resize buttons |
| resizeStep | number | 1 | Step size for manual resize |
| enforceRowLimits | boolean | true | Enforce row limits strictly |
| maxLen | number | 2147483647 | Maximum character length |
| minLen | number | -2147483648 | Minimum character length |
| required | boolean | false | Mark field as required |
| enable | boolean | true | Enable/disable textarea |
| visible | boolean | true | Show/hide textarea |
| cssClass | string | '' | Additional CSS classes |
| styles | string | '' | Inline styles |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onChanged | any | Fired when textarea value changes |
| valueChanged | string | Emits the current string value when changed |
| onRowLimitExceeded | RowLimitExceededEvent | Fired when row limit is exceeded |
| onColLimitExceeded | ColLimitExceededEvent | Fired when column limit is exceeded |
| onManualResize | { rows: number; action: 'increase' \| 'decrease' } | Fired when manual resize occurs |

#### Public Methods
| Method | Description |
|--------|-------------|
| `setSmallSize()` | Sets rows to 3 |
| `setMediumSize()` | Sets rows to 6 |
| `setLargeSize()` | Sets rows to 10 |

📚 **Usage Examples**
```html
<input-text-area [frmGroup]="frmGroup" [controlName]="'description'" [label]="'Description'" [rows]="3" [maxRows]="8" [placeholder]="'Enter detailed description...'" (onChanged)="onDescriptionChange($event)"></input-text-area>
<input-text-area [frmGroup]="frmGroup" [controlName]="'notes'" [label]="'Additional Notes'" displayMode="horizontal" [rows]="4" [minRows]="2" [maxRows]="12" [width]="'100%'" [showRowCount]="true" [tooltip]="'Add any additional comments'" (onChanged)="onNotesChange($event)"></input-text-area>
<input-text-area [frmGroup]="frmGroup" [controlName]="'comments'" [label]="'Comments'" [placeholder]="'Enter your comments here...'" [rows]="5" [maxRows]="15" [maxCols]="80" [showRowCount]="true" (onChanged)="updateComments($event)"></input-text-area>
```

---

## InputTime

🚀 **Features**
• Automatic 24-hour to 12-hour format conversion
• Min/max time constraints with validation
• Native HTML5 time input for better UX
• Time display in 12-hour format with AM/PM
• Proper ARIA labeling and keyboard support
• Static method for reverse conversion
• Reactive forms integration
• Read-only mode support

📦 **Importing the Component**
```typescript
import { InputTime } from './input-types/input-time/input-time';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| minTime | string | '00:00' | Minimum allowed time |
| maxTime | string | '23:59' | Maximum allowed time |
| isReadonly | boolean | false | Read-only state |
| placeholder | string | '--:--' | Placeholder text |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| timeChange | string | Fired when time value changes (12-hour format) |

📚 **Usage Examples**
```html
<input-time [frmGroup]="reminderForm" [controlName]="'reminderTime'" label="Reminder Time" [minTime]="'09:00'" [maxTime]="'18:00'" (timeChange)="onReminderTimeChange($event)"></input-time>
<input-time [frmGroup]="scheduleForm" [controlName]="'startTime'" label="Start Time" [minTime]="'08:00'" [maxTime]="'20:00'" placeholder="Select start time" (timeChange)="updateSchedule($event)"></input-time>
<input-time [frmGroup]="meetingForm" [controlName]="'meetingTime'" label="Meeting Time" [minTime]="'09:00'" [maxTime]="'17:00'" [isReadonly]="meetingLocked" (timeChange)="scheduleMeeting($event)"></input-time>
```

---

## Switch

🚀 **Features**
• Reactive form integration with FormGroup and FormControl
• Visual state indicators (checkmark/X icons)
• Smooth toggle animations
• Boolean value conversion and validation
• Enable/disable functionality
• Visibility control
• Custom CSS classes and styling
• Accessibility features with proper ARIA labels

📦 **Importing the Component**
```typescript
import { GenericSwitch } from '../generic-component-type/generic-switch/generic-switch';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| id | string | '' | Switch ID |
| value | string | '' | Switch value |
| label | string | '' | Label text |
| displayMode | string | 'vertical' | Display mode |
| isChecked | boolean | false | Initial checked state |
| enable | boolean | true | Enable/disable switch |
| visible | boolean | true | Show/hide switch |
| isVisible | boolean | true | Alternative visibility control |
| cssClass | string | '' | Additional CSS classes |
| style | string | '' | Inline styles |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| isCheckedChanged | boolean | Fired when checked state changes |
| onSwitchChanged | boolean | Fired when switch toggled |

📚 **Usage Examples**
```html
<generic-switch [frmGroup]="settingsForm" [controlName]="'emailNotifications'" [label]="'Email Notifications'" [isChecked]="true" (onSwitchChanged)="updateNotificationSettings($event)"></generic-switch>
<generic-switch [frmGroup]="frmGroup" [controlName]="'switch'" [label]="'Express Processing'" [isChecked]="frmGroup.get('switch')?.value || false"></generic-switch>
<generic-switch [frmGroup]="userForm" [controlName]="'isActive'" [label]="'Active User'" [enable]="canEdit" (isCheckedChanged)="onUserStatusChange($event)"></generic-switch>
```

## InputDate

🚀 **Features**
• Calendar popup with intuitive date selection
• Optional time input integration
• Custom date format support (YYYY-MM-DD, DD/MM/YYYY, etc.)
• Min/max date constraints with validation
• Year range validation controls
• Keyboard navigation and accessibility
• Multiple display modes (vertical/horizontal)
• Reactive forms integration
• Real-time validation feedback

📦 **Importing the Component**
```typescript
import { InputDate } from './input-types/input-date/input-date';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| dateFormat | 'DD/MM/YYYY' \| 'MM/DD/YYYY' \| 'YYYY/MM/DD' \| 'DD-MM-YYYY' \| 'MM-DD-YYYY' \| 'YYYY-MM-DD' \| 'DD MMM, YYYY' | 'DD/MM/YYYY' | Date format pattern |
| maxYear | number | 2030 | Maximum allowed year |
| minYear | number | 1900 | Minimum allowed year |
| minDate | Date \| string \| null | null | Minimum allowed date (optional) |
| maxDate | Date \| string \| null | null | Maximum allowed date (optional) |
| includeTime | number | 1 | Time input mode (0=none, 1=date only, 2=date+time, 3=date+time+milliseconds) |
| enableYearRangeValidation | boolean | true | Enable min/max year validation |
| isReadonly | boolean | false | Read-only state |
| isVertical | boolean | false | Legacy layout flag (prefer `displayMode`) |
| tooltip | string | 'Select a date' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

#### Validation Logic
- **Year Range**: Enforced by `minYear` and `maxYear`.
- **Min/Max Date**: Strictly validated against `minDate` and `maxDate` inputs.
- **Form Integration**: Values are synced with `frmGroup` via `controlName`.

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onBlurred | any | Fired when input loses focus |

📚 **Usage Examples**
```html
<input-date [frmGroup]="frmGroup" [controlName]="'date'" [label]="'Transaction Date'" displayMode="vertical" [dateFormat]="'YYYY-MM-DD'" [maxYear]="2034" [includeTime]="2" [enableYearRangeValidation]="false" (onBlurred)="onBlur($event)"></input-date>
<input-date [frmGroup]="eventForm" [controlName]="'eventDate'" [label]="'Event Date'" [dateFormat]="'DD/MM/YYYY'" [minYear]="2024" [maxYear]="2025" (onBlurred)="onEventDateBlur($event)"></input-date>
<input-date [frmGroup]="bookingForm" [controlName]="'checkIn'" [label]="'Check-in Date'" [includeTime]="1" displayMode="horizontal" (onChanged)="updateBookingDates($event)"></input-date>
```

---

## MonthYearPicker

🚀 **Features**
• Month + year selection (no day granularity)
• Reactive forms integration (`frmGroup` + `controlName`)
• Min/max year constraints
• Tooltip + custom error message support
• Same `displayMode` options as other inputs

📦 **Selector**
`month-year-picker`

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Label text (required) |
| placeholder | string | 'MM/YYYY' | Placeholder text |
| isReadonly | boolean | false | Read-only state |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |
| minYear | number | 1900 | Minimum selectable year |
| maxYear | number | 2099 | Maximum selectable year |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| dateChange | Date | Fired when month/year selection changes |
| onBlurred | any | Fired when input loses focus |

📚 **Usage Examples**
```html
<month-year-picker
  [frmGroup]="frmGroup"
  [controlName]="'billingMonth'"
  [label]="'Billing Month'"
  displayMode="outline"
  [minYear]="2000"
  [maxYear]="2099"
  (dateChange)="onBillingMonthChanged($event)">
</month-year-picker>
```

---

## InputAddressSearch

🚀 **Features**
• Search-and-select address lookup with dropdown results
• Emits selected `AddressDto` and keeps a full address object in the form control
• Optional display of individual address fields (thana, district, etc.)
• Can make the address fields readonly (default) or editable
• Reactive forms integration (`frmGroup` + `controlName`)

📦 **Selector**
`input-address-search`

🛠️ **Inputs & Outputs**

### Inputs (standard)
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Label text (required) |
| placeholder | string | 'Search for area, thana, post office, or district...' | Placeholder text |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode for the search box |
| isReadonly | boolean | false | Read-only state for search input |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Inputs (address fields visibility)
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| showAreaNameField | boolean | true | Show/hide Area Name field |
| showThanaField | boolean | true | Show/hide Thana field |
| showPostOfficeField | boolean | true | Show/hide Post Office field |
| showDistrictField | boolean | true | Show/hide District field |
| showPostalCodeField | boolean | false | Show/hide Postal Code field |
| showCountryField | boolean | true | Show/hide Country field |
| showMouzaField | boolean | true | Show/hide Mouza field |
| showManualField | boolean | true | Show/hide Additional Information field |

### Inputs (address field labels)
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| areaNameLabel | string | 'Area Name' | Label for Area Name field |
| thanaLabel | string | 'Thana' | Label for Thana field |
| postOfficeLabel | string | 'Post Office' | Label for Post Office field |
| districtLabel | string | 'District' | Label for District field |
| postalCodeLabel | string | 'Postal Code' | Label for Postal Code field |
| countryLabel | string | 'Country' | Label for Country field |
| mouzaLabel | string | 'Mouza' | Label for Mouza field |
| manualFieldLabel | string | 'Additional Information' | Label for manual field |

### Inputs (address field behavior)
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| makeFieldsReadonly | boolean | true | If true, disables address fields (except manual info) |
| addressFieldsDisplayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode for address fields area |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| addressSelected | AddressDto | Fired when an address is selected from dropdown |
| searchChanged | string | Fired on search text changes |
| valueChanged | AddressDto \| null | Fired when selected address object changes |
| manualInfoChanged | string | Fired when manual info field changes |

📚 **Usage Examples**
```html
<input-address-search
  [frmGroup]="frmGroup"
  [controlName]="'presentAddress'"
  [label]="'Present Address'"
  displayMode="outline"
  [makeFieldsReadonly]="true"
  [showPostalCodeField]="false"
  (addressSelected)="onPresentAddressSelected($event)"
  (manualInfoChanged)="onPresentAddressManualChanged($event)">
</input-address-search>
```

**Form Control Value**
- The bound form control should store an `AddressDto` (or `null` when cleared).

---

## FileInput

🚀 **Features**
• Drag and drop file upload interface
• File type filtering by extension
• Single or multiple file selection
• Custom file naming and save paths
• File size validation and restrictions
• Upload progress tracking
• Custom styling with CSS classes
• Vertical/horizontal layout options
• File selection change events

📦 **Importing the Component**
```typescript
import { InputFile } from './input-types/input-file/input-file';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | undefined | Optional reactive form group |
| controlName | string | undefined | Optional form control name |
| id | string | '' | File input ID |
| multipleFile | boolean | false | Allow multiple file selection |
| fileExtension | string | '*/*' | Allowed file extensions (e.g., .pdf, .jpg, .pdf,.jpg) |
| label | string | 'Upload Files' | Upload area label text |
| cssClass | string | '' | Custom CSS classes for styling |
| styles | string | '' | Inline styles |
| savePath | string | '' | Custom save directory path |
| customFileName | string | '' | Custom file name prefix |
| visible | boolean | true | Show/hide file input |
| enable | boolean | true | Enable/disable file input |
| tooltip | string | '' | Tooltip text |
| isVertical | boolean | false | Switches between vertical and horizontal layout container |
| isImageMode | boolean | false | Enables image-only uploader UI with preview (circular/square avatar-style picker) |
| imageShape | 'circle' \| 'square' | 'circle' | Shape of the image picker when `isImageMode` is true |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| selectedFilesChanged | File[] | Fired when files are selected |
| onFileChanged | { files: File[], savePath: string, customFileName: string } | Fired when file input changes with context |
| onInvalidFiles | { invalidFiles: File[], message: string } | Fired when file validation fails |

📚 **Usage Examples**
```html
<!-- Standard file upload -->
<input-file #pdfFileInput [id]="'pdf-upload'" [multipleFile]="false" [fileExtension]="'.pdf'" [label]="'Upload Supporting Document'" [cssClass]="'border-green-300 bg-green-50'" [savePath]="'documents/transactions'" [customFileName]="'transaction-document'" (selectedFilesChanged)="onPdfSelected($event)" (onFileChanged)="onFileInputChanged('Transaction Document')"></input-file>

<!-- Avatar-style image uploader (uses circular/square image picker with preview) -->
<input-file
  [id]="'profile-photo'"
  [fileExtension]="'.png,.jpg,.jpeg'"
  [label]="'Profile Photo'"
  [isImageMode]="true"
  [imageShape]="'circle'"   <!-- or 'square' -->
  (selectedFilesChanged)="onProfileImageSelected($event)"
  (onFileChanged)="onProfileFileChanged($event)">
</input-file>

<!-- Multi-image upload in horizontal layout -->
<input-file [id]="'image-upload'" [multipleFile]="true" [fileExtension]="'.jpg,.png,.gif'" [label]="'Upload Images'" (selectedFilesChanged)="onImagesSelected($event)"></input-file>
```

---

## InputNumber

🚀 **Features**
• Numeric-only input with validation
• Min/max value constraints
• Maximum digit length control
• Input filtering to prevent non-numeric characters
• Multiple display modes (vertical/horizontal/outline)
• Reactive forms integration
• Custom placeholder and validation messages

📦 **Importing the Component**
```typescript
import { InputNumber } from './input-types/input-number/input-number';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| minValue | number | undefined | Minimum allowed value |
| maxValue | number | undefined | Maximum allowed value |
| maxLen | number | undefined | Maximum number of digits |
| minLen | number | undefined | Minimum number of digits |
| placeholder | string | '' | Placeholder text |
| isReadonly | boolean | false | Read-only state |
| enable | boolean | true | Enable/disable input |
| allowLeadingZeros | boolean | false | Allow leading zeros in input |
| tooltip | string | 'Enter a number' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| cssClass | string | '' | Additional CSS classes |
| labelText | string | '' | Alternative label text |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onBlurred | any | Fired when input loses focus |
| onChanged | any | Fired when numeric value changes |
| valueChanged | string | Emits the current string value when changed |
| valueChange | any | Emits on value change events (input-level) |

📚 **Usage Examples**
```html
<input-number [frmGroup]="frmGroup" [controlName]="'referenceNumber'" [label]="'Reference Number'" displayMode="horizontal" [minValue]="1" [maxValue]="9999" [maxLen]="4" [placeholder]="'Auto-generated number'" (onChanged)="onNumberChanged($event)"></input-number>
<input-number [frmGroup]="productForm" [controlName]="'quantity'" [label]="'Quantity'" [minValue]="0" [maxValue]="1000" (onChanged)="updateInventory($event)"></input-number>
<input-number [frmGroup]="settingsForm" [controlName]="'percentage'" [label]="'Percentage (0-100)'" [minValue]="0" [maxValue]="100" displayMode="outline" (onBlurred)="validatePercentage($event)"></input-number>
```

---

## InputIdBox

🚀 **Features**
• ID input with optional dots button for lookup
• Character restrictions and length validation
• Special character control
• Multiple display modes support
• Input validation with error handling
• Reactive forms integration
• Tooltip support
• Double-click and dots click events

📦 **Importing the Component**
```typescript
import { InputIdBox } from './input-types/input-id-box/input-id-box';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Input label (required) |
| id | string | '' | Input ID attribute |
| value | string | '' | Input value |
| isReadonly | boolean | false | Read-only state |
| placeholder | string | '' | Placeholder text |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| visible | boolean | true | Show/hide input |
| isAllowSpecialChars | boolean | false | Allow special characters |
| minLen | number | undefined | Minimum length |
| maxLen | number | undefined | Maximum length |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| isDotsVisible | boolean | true | Show dots button for lookup |
| leadingZero | string | '' | Leading zero prefix |
| labelText | string | '' | Alternative label text |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| valueChanged | string | Fired when ID value changes |
| onChanged | any | Fired when input changes |
| onBlurred | any | Fired when input loses focus |
| onDoubleClick | void | Fired when input is double-clicked |
| dotsClicked | void | Fired when dots button is clicked |
| valueChange | any | Emits on value change events |

📚 **Usage Examples**
```html
<input-id-box [frmGroup]="frmGroup" [controlName]="'accountId'" [label]="'Account ID'" displayMode="outline" [isDotsVisible]="true" [tooltip]="'Click to select account ID'" (dotsClicked)="openModal()" (onDoubleClick)="openLookup()"></input-id-box>
<input-id-box [frmGroup]="frmGroup" [controlName]="'customerId'" [label]="'Customer ID'" [isAllowSpecialChars]="true" [maxLen]="10" [minLen]="3" (onChanged)="onIdChanged($event)"></input-id-box>
```

---

## InputSelectOptionField

🚀 **Features**
• Single selection with searchable options
• Custom option templates and display formatting
• Async data loading with loading indicators
• Validation integration with reactive forms
• Multiple display modes (vertical/horizontal/outline)
• Read-only mode for display purposes
• Tooltip support with configurable positioning
• Custom placeholder and empty state messages
• Option filtering and search functionality
• Dynamic option updates based on other form values

📦 **Importing the Component**
```typescript
import { InputSelectOptionField } from './input-types/input-select-option-field/input-select-option-field';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| frmGroup | FormGroup | — | Reactive form group (required) |
| controlName | string | — | Form control name (required) |
| label | string | — | Select field label (required) |
| options | Option[] \| null | null | Array of selectable options (Option: { key: any, value: string }) |
| displayMode | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| isReadonly | boolean | false | Read-only state |
| searchable | boolean | true | Enable option search/filtering |
| placeholder | string | '' | Placeholder text |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipDelay | number | 500 | Tooltip display delay in ms |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| customErrorMessages | { [key: string]: string } | {} | Custom error messages map |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onSelect | { selectedOption: Option, selectedKey: any, selectedValue: string, formControl: any } | Fired when option is selected |

📚 **Usage Examples**
```html
<input-select-option-field [frmGroup]="frmGroup" [controlName]="'currency'" [label]="'Currency'" displayMode="outline" [options]="currencyOptions" [tooltip]="'Currency selection affects country and tax rate'" [searchable]="false" (onSelect)="handleCategorySelection($event)"></input-select-option-field>
<input-select-option-field [frmGroup]="frmGroup" [controlName]="'country'" [label]="'Country'" [isReadonly]="true"  [options]="countryOptions" [tooltip]="'Country affects risk level and validation rules'"></input-select-option-field>
<input-select-option-field [frmGroup]="userForm" [controlName]="'department'" [label]="'Department'" [options]="departmentOptions" [searchable]="true" [placeholder]="'Search departments...'" (onSelect)="onDepartmentSelected($event)"></input-select-option-field>
```

---

### Update Action (`app-update`)

**Purpose**: Provides an update button for modifying existing data.

**Selector**: `app-update`

**Parameters**: None (uses global form group signal)

**Features**:
- Disabled when form is invalid
- Triggers global update signal

**Usage**:
```html
<app-update></app-update>
```

### View Action (`app-view`)

**Purpose**: Provides a view button for read-only data display.

**Selector**: `app-view`

**Parameters**: None (uses global form group signal)

**Features**:
- Disabled when form is invalid
- Triggers global view signal
- Logs view activity

**Usage**:
```html
<app-view></app-view>
```

---

## Data Grid Component

Located in `src/app/shared/common-components/generic-component-type/generic-data-grid/`

**Purpose**: Advanced data table component with sorting, filtering, pagination, inline editing, summary capabilities, custom rendering, conditional styling, and backend pagination support.

**Selector**: `generic-data-grid`

**Version**: 2.0 (Enhanced) - January 18, 2026

**Key Features (v2.0)**:
- ✅ **Custom Cell Rendering**: Render HTML content, images, buttons, and complex layouts
- ✅ **Conditional Styling**: Cell and row-level styling based on data conditions
- ✅ **Backend Pagination**: Server-side pagination with state change events
- ✅ **Advanced Actions**: SVG icons, custom tooltips, and flexible action buttons
- ✅ **Enhanced Editing**: Time pickers, multi-select dropdowns, and checkbox columns
- ✅ **Grouping & Summary**: Data grouping with summary calculations
- ✅ **Search & Filtering**: Built-in search functionality
- ✅ **Backward Compatible**: All existing features preserved

### Input Parameters

#### Basic Configuration
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `id` | string | '' | Unique identifier for the grid |
| `dataSource` | T[] | [] | Array of data objects to display |
| `initPageSize` | number | 5 | Initial number of rows per page |
| `pageSizeOptions` | number[] | [] | Custom page size options |
| `tblClass` | string | '' | Additional CSS classes for table |
| `gridTitle` | string | '' | Title displayed above the grid |
| `iconPathPrefix` | string | '/asset/icons' | Path prefix for action icons |
| `backendPaginationEnabled` | boolean | false | Enable backend-driven pagination |

#### Display Options
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `selectedColumns` | string[] | [] | Array of column names to display |
| `customColumnNames` | Record<string, string> | {} | Custom header names for columns |
| `editableColumns` | string[] | [] | Columns that can be edited inline |
| `numberColumns` | string[] | [] | Columns containing numeric data |
| `useInlineEdit` | boolean | true | Enable/disable inline editing |

#### Action Buttons
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `showEditButton` | boolean | false | Show edit action button |
| `showDeleteButton` | boolean | false | Show delete action button |
| `showViewButton` | boolean | false | Show view action button |
| `showProgressButton` | boolean | false | Show progress action button |
| `showPrintButton` | boolean | false | Show print action button |
| `showCustomAction1` | boolean | false | Show custom action button 1 |
| `customActionIcon1` | string | '' | Icon for custom action 1 |
| `customActionTooltip1` | string | '' | Tooltip for custom action 1 |
| `showCustomAction2` | boolean | false | Show custom action button 2 |
| `customActionIcon2` | string | '' | Icon for custom action 2 |
| `customActionSvg1` | string | '' | SVG content for custom action 1 |
| `customActionSvg2` | string | '' | SVG content for custom action 2 |
| `customActionTooltip2` | string | '' | Tooltip for custom action 2 |

#### Advanced Features (v2.0)
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enableSelection` | boolean | false | Enable row selection checkboxes |
| `actionVisibility` | (row: T) => ActionVisibilityMap \| undefined | undefined | Per-row action visibility override function |
| `cellRenderFunctions` | Record<string, CellRenderFunction> | {} | Custom rendering functions per column |
| `cellStyleResolvers` | Record<string, CellStyleDefinition[]> | {} | Conditional cell styling per column |
| `rowStyleResolvers` | RowStyleDefinition[] | [] | Conditional row styling rules |
| `searchEnabled` | boolean | false | Enable search functionality |
| `groupOptionEnabled` | boolean | false | Enable grouping options |
| `summaryGridEnabled` | boolean | false | Enable summary calculations |
| `summaryGridPosition` | 'above' \| 'below' | 'above' | Position of summary grid |

#### Dropdown Configuration
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `dropdownColumns` | string[] | [] | Columns with dropdown selection |
| `dropdownOptions` | Record<string, DropdownOption[]> | {} | Options for dropdown columns |
| `multiSelectColumns` | string[] | [] | Columns with multi-select dropdowns |
| `dynamicDropdownSources` | Record<string, string> | {} | Dynamic dropdown data sources |
| `timeColumns` | string[] | [] | Columns that should use time picker |

#### Checkbox Configuration
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `checkboxColumns` | string[] | [] | Columns displayed as checkboxes |
| `checkboxSelectAllColumns` | string[] | [] | Checkbox columns with select all |
| `readOnlyCheckboxColumns` | string[] | [] | Read-only checkbox columns |
| `selectionStateField` | string | '' | Field name for selection state |
| `selectionStateFunction` | (item: any) => boolean \| undefined | undefined | Function to determine selection state |
| `selectionUpdateField` | string | '' | Field name to update on selection change |

#### Summary & Grouping
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `summaryColumns` | string[] | [] | Columns to include in summary |
| `groupByColumns` | string[] | [] | Columns available for grouping |

#### Row Styling
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rowDesignerList` | TableRowDesigner[] | [] | Conditional row styling rules |

#### Advanced Features
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `searchEnabled` | boolean | false | Enable search functionality |
| `groupOptionEnabled` | boolean | false | Enable grouping options |
| `summaryGridEnabled` | boolean | false | Enable summary calculations |
| `summaryGridPosition` | string | 'above' | Position of summary grid |

#### Dropdown Configuration
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `dropdownColumns` | string[] | [] | Columns with dropdown selection |
| `dropdownOptions` | Record<string, DropdownOption[]> | {} | Options for dropdown columns |
| `multiSelectColumns` | string[] | [] | Columns with multi-select dropdowns |
| `dynamicDropdownSources` | Record<string, string> | {} | Dynamic dropdown data sources |
| `timeColumns` | string[] | [] | Columns that should use time picker |

#### Checkbox Configuration
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `checkboxColumns` | string[] | [] | Columns displayed as checkboxes |
| `checkboxSelectAllColumns` | string[] | [] | Checkbox columns with select all |
| `readOnlyCheckboxColumns` | string[] | [] | Read-only checkbox columns |
| `selectionStateField` | string | '' | Field name for selection state |
| `selectionStateFunction` | (item: any) => boolean | undefined | Function to determine selection state |
| `selectionUpdateField` | string | '' | Field name to update on selection change |

#### Summary & Grouping
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `summaryColumns` | string[] | [] | Columns to include in summary |
| `groupByColumns` | string[] | [] | Columns available for grouping |

#### Row Styling
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rowDesignerList` | TableRowDesigner[] | [] | Conditional row styling rules |

### Output Events

| Event | Type | Description |
|-------|------|-------------|
| `onSelectAllChange` | {isSelectAll: boolean, selectedRows: T[], count: number} | Fired when select all changes |
| `onFHEditClick` | T | Fired when edit button clicked with row data |
| `onFHDeleteClick` | T | Fired when delete button clicked with row data |
| `onFHViewClick` | T | Fired when view button clicked with row data |
| `onFHProgressClick` | T | Fired when progress button clicked with row data |
| `onExtraAction1Click` | T | Fired when custom action 1 clicked with row data |
| `onExtraAction2Click` | T | Fired when custom action 2 clicked with row data |
| `onChecked` | {data: string, checked: boolean} | Fired when row checked |
| `onPrint` | T | Fired when print button clicked with row data |
| `dataSourceChanged` | T[] | Fired when data source changes |
| `onRowDoubleClick` | T | Fired when row double-clicked with row data |
| `onCheckboxValueChange` | CheckboxChangeEvent | Fired when checkbox value changes |
| `onColumnSelectAll` | ColumnSelectAllEvent | Fired when column select all changes |
| `onPaginationChange` | {pageNumber: number, pageSize: number} | Fired when pagination changes |
| `onDataGridStateChange` | DataGridStateChange | Fired when grid state changes (backend pagination) |
| `onCellButtonClick` | any | Fired when custom buttons in cells are clicked |

### Interfaces

#### GridColumn (Enhanced v2.0)
```typescript
interface GridColumn {
  property: string;           // Column property name
  header: string;            // Display header text
  isEditable: boolean;       // Can be edited inline
  isNumeric: boolean;        // Numeric data type
  isVisible: boolean;        // Show/hide column
  width?: string;            // Column width
  sortable?: boolean;        // Enable sorting
  filterable?: boolean;      // Enable filtering
  isDropdown?: boolean;      // Dropdown column
  dropdownOptions?: DropdownOption[];
  dropdownOptionsSource?: string;
  isMultiSelect?: boolean;   // Multi-select dropdown
  isCheckbox?: boolean;      // Checkbox column
  showSelectAll?: boolean;   // Show select all for checkboxes
  readOnly?: boolean;        // Read-only checkboxes
  isTimeField?: boolean;     // Time picker field

  // New in v2.0 - Styling & Rendering
  cssClasses?: string | string[];                    // CSS classes for cells
  styles?: Record<string, string | number>;         // Inline styles for cells
  headerCssClasses?: string | string[];             // CSS classes for header
  headerStyles?: Record<string, string | number>;   // Inline styles for header
  cellStyleDefinitions?: CellStyleDefinition[];     // Conditional cell styling
  renderFunction?: CellRenderFunction;              // Custom cell renderer
  cellTemplate?: TemplateRef<any>;                  // Angular template
}
```

#### CellStyleDefinition (New in v2.0)
```typescript
interface CellStyleDefinition {
  condition: (cellValue: any, rowData?: any) => boolean;  // Condition function
  styles?: Record<string, string | number>;              // Inline styles to apply
  cssClasses?: string | string[];                        // CSS classes to apply
}
```

#### RowStyleDefinition (New in v2.0)
```typescript
interface RowStyleDefinition {
  condition: (rowData: any) => boolean;             // Row condition function
  styles?: Record<string, string | number>;         // Inline styles to apply
  cssClasses?: string | string[];                   // CSS classes to apply
}
```

#### DataGridStateChange (New in v2.0)
```typescript
interface DataGridStateChange {
  pageIndex: number;           // Current page index (0-based)
  pageSize: number;           // Number of items per page
  sortColumn?: string;        // Column being sorted
  sortDirection?: 'asc' | 'desc'; // Sort direction
  searchTerm?: string;        // Current search term
  totalItems?: number;        // Total items available
}
```

#### CellRenderFunction (New in v2.0)
```typescript
type CellRenderFunction = (
  cellValue: any,
  rowData: any,
  rowIndex?: number
) => string;
```

#### TableRowDesigner (Legacy - still supported)
```typescript
interface TableRowDesigner {
  condition: (item: any) => boolean;  // Row condition function
  backgroundColor?: string;           // Row background color
  textColor?: string;                // Row text color
  fontWeight?: string;               // Row font weight
  borderColor?: string;              // Row border color
}
```

### Usage Examples

#### Basic Data Grid
```html
<generic-data-grid
  [dataSource]="employees"
  [selectedColumns]="['name', 'email', 'department']"
  [initPageSize]="10"
  gridTitle="Employee List">
</generic-data-grid>
```

#### Editable Grid with Actions
```html
<generic-data-grid
  [dataSource]="products"
  [selectedColumns]="['name', 'price', 'category']"
  [editableColumns]="['name', 'price']"
  [showEditButton]="true"
  [showDeleteButton]="true"
  [useInlineEdit]="true"
  (onFHEditClick)="editProduct($event)"
  (onFHDeleteClick)="deleteProduct($event)">
</generic-data-grid>
```

#### Grid with Dropdowns and Checkboxes
```html
<generic-data-grid
  [dataSource]="tasks"
  [selectedColumns]="['title', 'status', 'completed']"
  [dropdownColumns]="['status']"
  [dropdownOptions]="statusOptions"
  [checkboxColumns]="['completed']"
  [checkboxSelectAllColumns]="['completed']">
</generic-data-grid>
```

#### Enhanced Grid with Custom Rendering (v2.0)
```html
<generic-data-grid
  [dataSource]="transactions"
  [selectedColumns]="['profileCard', 'amount', 'currency', 'statusAction', 'quickActions']"
  [cellRenderFunctions]="enhancedCellRenderers()"
  [cellStyleResolvers]="enhancedCellStyleResolvers()"
  [rowStyleResolvers]="enhancedRowStyleResolvers()"
  [backendPaginationEnabled]="true"
  (onDataGridStateChange)="onBackendPaginationChange($event)">
</generic-data-grid>
```

#### Grid with Conditional Styling (v2.0)
```html
<generic-data-grid
  [dataSource]="products"
  [selectedColumns]="['name', 'price', 'stock', 'category']"
  [cellStyleResolvers]="productCellStyles"
  [rowStyleResolvers]="productRowStyles">
</generic-data-grid>
```

#### Advanced Cell Rendering Examples (v2.0)

##### Custom Cell Renderers
```typescript
// Component class
enhancedCellRenderers = () => ({
  // Currency formatting with icons
  amount: (cellValue: any, rowData: any) => {
    const amount = parseFloat(cellValue) || 0;
    const currency = rowData.currency || 'USD';
    const formatter = new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: currency
    });
    return `<strong style="color: #059669;">${formatter.format(amount)}</strong>`;
  },

  // Status badges with colors
  status: (cellValue: any) => {
    const colors: Record<string, string> = {
      'completed': '#10b981',
      'failed': '#ef4444',
      'pending': '#f59e0b'
    };
    const color = colors[cellValue] || '#6b7280';
    return `<span style="background-color: ${color}; color: white; padding: 4px 12px; border-radius: 9999px; font-size: 12px; font-weight: 600;">${cellValue?.toUpperCase()}</span>`;
  },

  // Profile pictures with fallback
  profilePic: (cellValue: any, rowData: any) => {
    const imageUrl = cellValue || rowData.profileImage;
    const name = rowData.name || 'User';
    const initials = name.split(' ').map((n: string) => n[0]).join('').toUpperCase().slice(0, 2);

    if (imageUrl) {
      return `<img src="${imageUrl}" alt="${name}" style="width: 32px; height: 32px; border-radius: 50%; object-fit: cover;" />`;
    } else {
      return `<div style="width: 32px; height: 32px; border-radius: 50%; background-color: #3b82f6; color: white; display: flex; align-items: center; justify-content: center; font-weight: bold;">${initials}</div>`;
    }
  },

  // Action buttons
  actions: (cellValue: any, rowData: any) => {
    const id = rowData.id;
    return `
      <div style="display: flex; gap: 4px;">
        <button onclick="editItem('${id}')" style="background-color: #3b82f6; color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer;">Edit</button>
        <button onclick="deleteItem('${id}')" style="background-color: #ef4444; color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer;">Delete</button>
      </div>
    `;
  }
});
```

##### Cell Style Resolvers (Conditional Styling)
```typescript
// Component class
productCellStyles = {
  price: [
    {
      // High prices in red
      condition: (cellValue: any) => parseFloat(cellValue) > 1000,
      styles: { color: '#dc2626', fontWeight: 'bold' },
      cssClasses: ['high-price']
    },
    {
      // Medium prices in orange
      condition: (cellValue: any) => parseFloat(cellValue) > 500 && parseFloat(cellValue) <= 1000,
      styles: { color: '#d97706' }
    }
  ],
  stock: [
    {
      // Low stock warning
      condition: (cellValue: any) => parseInt(cellValue) < 10,
      styles: { backgroundColor: '#fef3c7', color: '#92400e' },
      cssClasses: ['low-stock']
    }
  ]
};
```

##### Row Style Resolvers (Row-Level Styling)
```typescript
// Component class
productRowStyles = [
  {
    // Highlight discontinued products
    condition: (rowData: any) => rowData.status === 'discontinued',
    styles: {
      backgroundColor: '#fee2e2',
      opacity: 0.8
    },
    cssClasses: ['discontinued-row']
  },
  {
    // Premium products
    condition: (rowData: any) => rowData.category === 'premium',
    styles: {
      backgroundColor: '#fef7ed',
      borderLeft: '4px solid #f59e0b'
    }
  }
];
```

##### Backend Pagination Integration
```typescript
// Component class
onBackendPaginationChange(state: DataGridStateChange) {
  console.log('Grid state changed:', state);
  // Call your API with pagination parameters
  this.loadDataFromServer({
    page: state.pageIndex + 1, // Convert to 1-based indexing
    size: state.pageSize,
    sortBy: state.sortColumn,
    sortDir: state.sortDirection,
    search: state.searchTerm
  });
}

private loadDataFromServer(params: any) {
  this.http.get('/api/products', { params })
    .subscribe((response: any) => {
      this.dataSource.set(response.data);
      // Update total count if available
      this.totalItems = response.totalCount;
    });
}
```

#### Grid style's example
```html
<generic-data-grid
                  #enhancedShowcaseGrid
                  [id]="'enhanced-showcase-grid'"

                  [backendPaginationEnabled]="true"
                  [dataSource]="sampleTransactions()"
                  [initPageSize]="6"
                  [pageSizeOptions]="[5, 10, 15, 20]"
                  [enableSelection]="true"
                  [showEditButton]="true"
                  [showDeleteButton]="true"
                  [showViewButton]="true"
                  [showCustomAction1]="showCustomActionButtons()"
                  [customActionSvg1]="approveSvgIcon"
                  [customActionTooltip1]="'Approve Transaction'"
                  (onExtraAction1Click)="onApproveTransaction($event)"
                  [showCustomAction2]="showCustomActionButtons()"
                  [customActionSvg2]="downloadSvgIcon"
                  [customActionTooltip2]="'Download Report'"
                  (onExtraAction2Click)="onDownloadTransaction($event)"
                  [searchEnabled]="true"
                  [showPrintButton]="true"
                  [useInlineEdit]="true"

                  [editableColumns]="['amount', 'status', 'priority', 'riskLevel']"
                  [numberColumns]="['amount', 'calculatedTax', 'totalAmount', 'taxRate']"
                  [dropdownColumns]="['status', 'priority', 'riskLevel']"
                  [dropdownOptions]="enhancedDropdownOptions()"
                  [selectedColumns]="['id', 'profileCard', 'amount', 'currency', 'statusAction', 'priorityAction', 'quickActions', 'riskLevel']"

                  [tblClass]="'showcase-enhanced-table'"
                  [gridTitle]="'Enhanced Transaction Grid'"

                  [cellRenderFunctions]="enhancedCellRenderers()"
                  [cellStyleResolvers]="enhancedCellStyleResolvers()"
                  [rowStyleResolvers]="enhancedRowStyleResolvers()"
                  [backendPaginationEnabled]="true"

                  [actionVisibility]="enhancedActionVisibility"

                  (onFHEditClick)="onTransactionEdit($event)"
                  (onFHDeleteClick)="onTransactionDelete($event)"
                  (onFHViewClick)="onTransactionView($event)"
                  (onPrint)="onTransactionPrint($event)"
                  (onPaginationChange)="onEnhancedPaginationChange($event)"
                  (onDataGridStateChange)="onEnhancedStateChange($event)"
                  (dataSourceChanged)="onTransactionDataChanged($event)"
                  (onChecked)="onTransactionRowSelect($event)"
                  (onSelectAllChange)="onTransactionSelectAll($event)"
                >
                </generic-data-grid>
                ```
              ```ts
                     // SVG icons for custom action buttons
                approveSvgIcon = `<path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41L9 16.17Z" fill="currentColor" />`;
                downloadSvgIcon = `<path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z" fill="currentColor" />`;

                // Enhanced action visibility with more granular control
                enhancedActionVisibility = (row: any) => {
                  return {
                    delete: row.column1 !== 'high' || row.column2 === 'pending', // prevent delete on high-risk unless pending
                    edit: row.column !== 'completed' && row.column !== 'failed',
                    view: true,
                    print: true,
                    progress: row.column1 === 'high' && row.column2 === 'high'
                  };
                };

                enhancedCellRenderers = () => ({
    // Amount column: formatted currency with conditional styling
    amount: (cellValue: any, rowData: any) => {
      const amount = parseFloat(cellValue) || 0;
      const currency = rowData.currency || 'USD';
      const formatter = new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: currency,
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
      return formatter.format(amount);
    },

    // Status column: colored badge with HTML
    status: (cellValue: any) => {
      const statusColors: Record<string, string> = {
        'completed': '#10b981',
        'failed': '#ef4444',
        'pending': '#f59e0b',
        'processing': '#3b82f6',
        'cancelled': '#6b7280'
      };
      const color = statusColors[cellValue] || '#6b7280';
      return `<span style="display: inline-block; background-color: ${color}; color: white; padding: 4px 12px; border-radius: 9999px; font-size: 12px; font-weight: 600;">${cellValue?.toUpperCase()}</span>`;
    },

    // Priority column: icon + text
    priority: (cellValue: any) => {
      const icons: Record<string, string> = {
        'high': '⚠️',
        'normal': '➖',
        'low': '✓',
        'critical': '🔴'
      };
      const icon = icons[cellValue] || '➖';
      return `<span style="font-size: 14px; margin-right: 4px;">${icon}</span>${cellValue?.toUpperCase()}`;
    },

    // Risk level column: color-coded badges
    riskLevel: (cellValue: any) => {
      const riskColors: Record<string, { bg: string; text: string }> = {
        'high': { bg: '#fee2e2', text: '#991b1b' },
        'medium': { bg: '#fef3c7', text: '#92400e' },
        'low': { bg: '#dcfce7', text: '#15803d' }
      };
      const colors = riskColors[cellValue] || { bg: '#f3f4f6', text: '#374151' };
      return `<span style="background-color: ${colors.bg}; color: ${colors.text}; padding: 4px 12px; border-radius: 6px; font-size: 12px; font-weight: 600;">${cellValue?.toUpperCase()}</span>`;
    },

    // Total amount with formatted currency
    totalAmount: (cellValue: any, rowData: any) => {
      const amount = parseFloat(cellValue) || 0;
      const currency = rowData.currency || 'USD';
      const formatter = new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: currency,
        minimumFractionDigits: 2
      });
      return `<strong>${formatter.format(amount)}</strong>`;
    },

    // ============= NEW: BUTTON EXAMPLES =============
    // Action buttons example
    actionButtons: (cellValue: any, rowData: any) => {
      const rowDataJson = btoa(JSON.stringify(rowData));
      return `
        <div style="display: flex; gap: 2px;">
          <button class="grid-button" data-action="approve" data-row="${rowDataJson}" style="background-color: #10b981; color: white; padding: 6px 12px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ✓ Approve
          </button>
          <button class="grid-button" data-action="reject" data-row="${rowDataJson}" style="background-color: #ef4444; color: white; padding: 6px 12px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ✕ Reject
          </button>

        </div>
      `;
    },

    // Single action button with dynamic styling
    downloadButton: (cellValue: any, rowData: any) => {
      const canDownload = rowData.status === 'completed' || rowData.status === 'processing';
      const bgColor = canDownload ? '#3b82f6' : '#d1d5db';
      const cursor = canDownload ? 'pointer' : 'not-allowed';
      const opacity = canDownload ? 1 : 0.5;
      return `
        <button style="background-color: ${bgColor}; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: ${cursor}; opacity: ${opacity}; font-size: 12px; font-weight: 600;" ${canDownload ? '' : 'disabled'}>
          📥 Download
        </button>
      `;
    },

    // ============= NEW: PROFILE PICTURE EXAMPLES =============
    // Profile picture with initials fallback
    profilePic: (cellValue: any, rowData: any) => {
      const imageUrl = cellValue || rowData.profileImage;
      const name = rowData.name || rowData.fromAccount || 'User';
      const initials = name.split(' ').map((n: string) => n[0]).join('').toUpperCase().slice(0, 2);

      if (imageUrl && imageUrl.startsWith('http')) {
        // Image URL provided - show image
        return `
          <img src="${imageUrl}" alt="${name}"
               style="width: 28px; height: 28px; border-radius: 50%; object-fit: cover; border: 1px solid #e5e7eb; cursor: pointer;"
               title="${name}" />
        `;
      } else {
        // Fallback to initials avatar
        const colors = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6'];
        const colorIndex = initials.charCodeAt(0) % colors.length;
        const bgColor = colors[colorIndex];
        return `
          <div style="width: 28px; height: 28px; border-radius: 50%; background-color: ${bgColor}; color: white; display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 12px; border: 1px solid #e5e7eb;">
            ${initials}
          </div>
        `;
      }
    },

    // Profile with name and role combo
    profileCard: (cellValue: any, rowData: any) => {
      const imageUrl = cellValue || rowData.profileImage;
      const name = rowData.name || rowData.fromAccount || 'Unknown User';
      const role = rowData.department || rowData.assignedRole || 'User';
      const initials = name.split(' ').map((n: string) => n[0]).join('').toUpperCase().slice(0, 2);

      let profileHtml = '';
      if (imageUrl && imageUrl.startsWith('http')) {
        profileHtml = `<img src="${imageUrl}" alt="${name}" style="width: 24px; height: 24px; border-radius: 50%; object-fit: cover;" />`;
      } else {
        const colors = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6'];
        const colorIndex = initials.charCodeAt(0) % colors.length;
        const bgColor = colors[colorIndex];
        profileHtml = `
          <div style="width: 24px; height: 24px; border-radius: 50%; background-color: ${bgColor}; color: white; display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 11px;">
            ${initials}
          </div>
        `;
      }

      return `
        <div style="display: flex; align-items: center; gap: 8px;">
          ${profileHtml}
          <div style="display: flex; flex-direction: column;">
            <span style="font-weight: 600; font-size: 12px; color: #1f2937;">${name}</span>
            <span style="font-size: 11px; color: #6b7280;">${role}</span>
          </div>
        </div>
      `;
    },

    // Link renderer - makes any cell clickable
    id: (cellValue: any, rowData: any) => {
      const id = cellValue || 'N/A';
      return `
        <a href="https://chatgpt.com/"
           onclick="alert('Transaction ID: ${id}')"
           style="color: #0ea5e9; text-decoration: none; font-weight: 600; cursor: pointer; border-bottom: 1px dotted #0ea5e9; padding-bottom: 2px;">
          ${id}
        </a>
      `;
    },

    // Generic link renderer
    link: (cellValue: any, rowData: any) => {
      const text = cellValue || 'View';
      const url = rowData.url || 'javascript:void(0)';
      const isExternal = url && url.startsWith('http');
      return `
        <a href="${url}"
           ${isExternal ? 'target="_blank" rel="noopener noreferrer"' : ''}
           style="color: #0ea5e9; text-decoration: none; font-weight: 600; cursor: pointer; border-bottom: 1px dotted #0ea5e9; padding-bottom: 2px;">
          ${text} ${isExternal ? '↗' : ''}
        </a>
      `;
    },

    // Clickable name (with link to profile)
    nameLink: (cellValue: any, rowData: any) => {
      const name = cellValue || rowData.name || 'Unknown';
      const profileId = rowData.id || 'N/A';
      return `
        <a href="javascript:void(0)"
           onclick="alert('View profile for: ${name} (ID: ${profileId})')"
           style="color: #0ea5e9; text-decoration: none; font-weight: 600; cursor: pointer; border-bottom: 1px solid #0ea5e9;">
          ${name}
        </a>
      `;
    },

    // ============= BUTTON IN COLUMN - Status Action Button =============
    // Single button per status (Edit button for pending status)
    statusAction: (cellValue: any, rowData: any) => {
      const status = cellValue || 'Unknown';
      const rowDataJson = btoa(JSON.stringify(rowData));

      if (status === 'pending') {
        return `
          <button class="grid-button" data-action="edit" data-row="${rowDataJson}"
                  style="background-color: #f59e0b; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ✎ Edit
          </button>
        `;
      } else if (status === 'completed') {
        return `
          <button class="grid-button" data-action="view" data-row="${rowDataJson}"
                  style="background-color: #10b981; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ✓ View
          </button>
        `;
      } else if (status === 'failed') {
        return `
          <button class="grid-button" data-action="retry" data-row="${rowDataJson}"
                  style="background-color: #ef4444; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ↻ Retry
          </button>
        `;
      }
      return `<span style="color: #6b7280;">${status}</span>`;
    },

    // ============= BUTTON IN COLUMN - Priority Action Button =============
    // Priority based action buttons
    priorityAction: (cellValue: any, rowData: any) => {
      const column = cellValue || 'normal';
      const rowDataJson = btoa(JSON.stringify(rowData));

      if (column === 'critical' || column === 'high') {
        return `
          <button class="grid-button" data-action="escalate" data-row="${rowDataJson}"
                  style="background-color: #dc2626; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            ⬆ Escalate
          </button>
        `;
      } else if (column === 'value') {
        return `
          <button class="grid-button" data-action="archive" data-row="${rowDataJson}"
                  style="background-color: #6b7280; color: white; padding: 6px 14px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: 600;">
            📦 Archive
          </button>
        `;
      }
      return `<span style="color: #6b7280;">${column}</span>`;
    },

    // ============= BUTTON IN COLUMN - Multiple Buttons Row =============
    // Quick action buttons (View + Edit + Delete inline)
    quickActions: (cellValue: any, rowData: any) => {
      const rowDataJson = btoa(JSON.stringify(rowData));
      return `
        <div style="display: flex; gap: 6px;">
          <button onClick="console.log(1)" class="grid-button" data-action="quick-view" data-row="${rowDataJson}"
                  title="View"
                  style="background-color: #3b82f6; color: white; width: 32px; height: 32px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; display: flex; align-items: center; justify-content: center;">
            👁
          </button>
          <button class="grid-button" data-action="quick-edit" data-row="${rowDataJson}"
                  title="Edit"
                  style="background-color: #f59e0b; color: white; width: 32px; height: 32px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; display: flex; align-items: center; justify-content: center;">
            ✎
          </button>
          <button class="grid-button" data-action="quick-delete" data-row="${rowDataJson}"
                  title="Delete"
                  style="background-color: #ef4444; color: white; width: 32px; height: 32px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; display: flex; align-items: center; justify-content: center;">
            🗑
          </button>
        </div>
      `;
    }
  });

  // Cell style resolvers for conditional cell styling
  enhancedCellStyleResolvers = () => ({
    amount: [
      {
        // Green text for amounts > 50K
        condition: (cellValue: any) => parseFloat(cellValue) > 50000,
        styles: { color: '#059669', fontWeight: 'bold', fontSize: '16px' }
      },
      {
        // Bold for amounts > 100K
        condition: (cellValue: any) => parseFloat(cellValue) > 100000,
        cssClasses: ['font-bold', 'text-lg'],
        styles: { color: '#dc2626', fontWeight: 'bold', fontSize: '16px' }
      }
    ],
    status: [
      {
        condition: (cellValue: any) => cellValue === 'completed',
        styles: { fontWeight: 'bold', color: '#059669' }
      },
      {
        condition: (cellValue: any) => cellValue === 'failed',
        styles: { fontWeight: 'bold', color: '#dc2626' }
      }
    ],
    priority: [
      {
        condition: (cellValue: any) => cellValue === 'high' || cellValue === 'critical',
        cssClasses: ['font-bold'],
        styles: { color: '#dc2626', fontWeight: 'bold' }
      }
    ],
    riskLevel: [
      {
        condition: (cellValue: any) => cellValue === 'high',
        styles: { backgroundColor: '#fee2e2', color: '#991b1b', fontWeight: 'bold' }
      },
      {
        condition: (cellValue: any) => cellValue === 'medium',
        styles: { backgroundColor: '#fef3c7', color: '#92400e', fontWeight: 'bold' }
      },
      {
        condition: (cellValue: any) => cellValue === 'low',
        styles: { backgroundColor: '#dcfce7', color: '#15803d', fontWeight: 'normal' }
      }
    ]
  });

  // Row style resolvers for conditional row styling
  enhancedRowStyleResolvers = () => {
    const resolvers: any[] = [
      {
        // Highlight high-risk AND high-amount transactions with light red background
        condition: (rowData: any) =>
          rowData.riskLevel === 'high' && parseFloat(rowData.totalAmount) > 100000,
        cssClasses: [],
        styles: {
          backgroundColor: '#fef2f2',
          borderLeft: '4px solid #dc2626',
          fontWeight: 'bold'
        }
      },
      {
        // Highlight pending transactions with light blue background
        condition: (rowData: any) => rowData.status === 'pending',
        cssClasses: [],
        styles: {
          backgroundColor: '#eff6ff',
          borderLeft: 'none',
          fontWeight: 'normal'
        }
      },
      {
        // Highlight failed transactions with reduced opacity
        condition: (rowData: any) => rowData.status === 'failed',
        cssClasses: [],
        styles: {
          backgroundColor: '#fecaca',
          opacity: 0.8,
          fontWeight: 'normal'
        }
      }
    ];
    return resolvers;
  };

// PAGINATION PARAMS FOR BACKEND 

   onEnhancedStateChange(state: DataGridStateChange) {
    console.log('Enhanced grid state changed:', state);
    const params = {
      pageIndex: state.pageIndex,
      pageSize: state.pageSize,
      sortColumn: state.sortColumn,
      sortDirection: state.sortDirection,
      search: state.searchTerm
    };
    console.log('Requesting data with params:', params);

  }


            ```

                    


---

## Multi-Select Components

Located in `src/app/shared/common-components/generic-component-type/generic-multi-select-option/`

🚀 **Features**
• Multi-selection with searchable options
• "Select All" functionality for filtered results
• Indeterminate state support
• Reactive forms integration (`frmGroup` + `controlName`)
• Tooltip support with configurable positioning
• Chip-like summary of selected items in the input box
• Automatic dropdown positioning and document click handling
• Responsive layout support (horizontal/vertical/outline)

📦 **Importing the Component**
```typescript
import { GenericMultiInputSelectOption } from '../generic-component-type/generic-multi-select-option/generic-multi-select-option';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| `frmGroup` | FormGroup | required | Reactive form group |
| `controlName` | string | required | Form control name |
| `label` | string | required | Input label |
| `options` | Option[] \| null | null | Array of { key: any; value: string } |
| `displayMode` | 'horizontal' \| 'vertical' \| 'outline' | 'vertical' | Layout mode |
| `isReadonly` | boolean | false | Read-only state |
| `placeholder` | string | '' | Input placeholder |
| `searchable` | boolean | true | Enable search-within-options |
| `showSelectAll` | boolean | true | Show "Select All" toggle |
| `tooltip` | string | 'Select options' | Tooltip text |
| `tooltipPosition` | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| `selectionChange` | Option[] | Fired when selection changes (emits full option objects) |

📚 **Usage Example**
```html
<generic-multi-select-option
  [frmGroup]="frmGroup"
  [controlName]="'productCategories'"
  [label]="'Categories'"
  [options]="categoryOptions"
  [displayMode]="'outline'"
  [searchable]="true"
  (selectionChange)="onCategoriesChanged($event)">
</generic-multi-select-option>
```

---

## Generic Table Component

🚀 **Features**
• Auto-generates tables from any JSON data structure
• Zero-configuration table generation with intelligent data mapping
• Supports nested objects and flat single objects
• Field-level customization with highlighting, styling, and formatting
• Currency, date, and number formatting
• Custom field labels and ordering
• Section-based table organization
• Rowspan/colspan support for advanced layouts
• Custom row insertion and cell styling
• Responsive design with mobile-friendly layout
• Loading states and error handling
• Theme-aware styling with header customization

📦 **Importing the Component**
```typescript
import { DynamicTableComponent, DynamicTableConfig, TableSection, TableRow, TableCell } from './generic-component-type/generic-table/generic-table';
import { AutoTableService, AutoTableOptions } from '../../../services/data-mapper.service';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| `config` | DynamicTableConfig \| null | null | Complete table configuration object |
| `showHeader` | boolean | true | Show/hide table header section |
| `showFooter` | boolean | true | Show/hide table footer with timestamp |
| `customTitle` | string | undefined | Custom title for header section |
| `customSubtitle` | string | undefined | Custom subtitle for header section |

### AutoTableService Configuration Options

#### Basic Grouping
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `groupBy` | 'none' \| 'object' | 'object' | How to group data into sections |

#### Field Customization
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `excludeFields` | string[] | [] | Fields to exclude from table |
| `fieldLabels` | Record<string, string> | {} | Custom labels for fields |
| `fieldOrder` | string[] | [] | Custom ordering of fields |

#### Formatting Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `highlightFields` | string[] | [] | Fields to highlight with background |
| `fullWidthFields` | string[] | [] | Fields that span full width |
| `currencyFields` | string[] | [] | Fields to format as currency |
| `dateFields` | string[] | [] | Fields to format as dates |

#### Advanced Customization
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `fieldCustomizations` | Record<string, FieldCustomization> | {} | Advanced field styling and behavior |
| `customRows` | CustomRowLayout[] | [] | Custom rows to insert |
| `columnsPerRow` | number | 2 | Number of columns per row |
| `sectionTitles` | Record<string, string> | {} | Custom titles for sections |

### FieldCustomization Interface
```typescript
interface FieldCustomization {
  colspan?: number;           // Number of columns to span
  rowspan?: number;           // Number of rows to span
  highlighted?: boolean;      // Yellow background highlight
  className?: string;         // Custom CSS class
  style?: Record<string, string>; // Inline styles (e.g., { color: 'red', fontWeight: 'bold' })
  formatter?: (value: any) => string; // Custom value formatter
}
```

### Usage Patterns

#### Zero Configuration (Auto-Generation)
```typescript
// Inject the service
constructor(private autoTable: AutoTableService) {}

// Simple auto-generation
loadAutoGeneratedTable(): void {
  const config = this.autoTable.autoGenerateTable(yourDataObject);
  this.tableConfig.set(config);
}
```

#### With Minimal Configuration
```typescript
loadWithFormatting(): void {
  const config = this.autoTable.autoGenerateTable(yourDataObject, {
    // Highlight important fields
    highlightFields: ['accountHolderName', 'availableBalance'],

    // Format specific field types
    currencyFields: ['availableBalance', 'currentBalance'],
    dateFields: ['openDate', 'maturityDate'],

    // Full-width fields
    fullWidthFields: ['accountHolderName', 'contactAddress']
  });
  this.tableConfig.set(config);
}
```

#### Full Customization
```typescript
loadWithFullCustomization(): void {
  const config = this.autoTable.autoGenerateTable(yourDataObject, {
    // Grouping
    groupBy: 'object', // or 'none' for flat objects

    // Field management
    excludeFields: ['internalId', 'secretField'],
    fieldOrder: ['name', 'email', 'phone', 'address'],

    // Formatting
    highlightFields: ['name', 'email'],
    currencyFields: ['salary', 'bonus'],
    dateFields: ['hireDate', 'birthDate'],
    fullWidthFields: ['address', 'notes'],

    // Custom labels
    fieldLabels: {
      'accountHolderName': 'Account Holder',
      'contactAddress': 'Contact Address',
      'availableBalance': 'Available Balance'
    },

    // Advanced styling
    fieldCustomizations: {
      'city': {
        colspan: 3,
        highlighted: true,
        style: { color: '#dc2626', fontWeight: 'bold', fontSize: '14px' }
      },
      'status': {
        className: 'status-cell',
        formatter: (value: string) => value?.toUpperCase()
      }
    },

    // Custom section titles
    sectionTitles: {
      'personalInfo': 'Personal Information',
      'accountInfo': 'Account Details'
    },

    // Layout
    columnsPerRow: 2
  });
  this.tableConfig.set(config);
}
```

#### Manual Configuration (Advanced)
```typescript
createManualTable(): void {
  const config: DynamicTableConfig = {
    sections: [
      {
        title: 'Account Information',
        rows: [
          {
            cells: [
              { label: 'Account Name', value: 'John Doe', type: 'label' },
              { label: 'Account Number', value: '123456789', type: 'value' }
            ]
          },
          {
            cells: [
              { label: 'Balance', value: '$1,250.00', type: 'value', highlighted: true },
              { label: 'Status', value: 'Active', type: 'value', className: 'status-active' }
            ]
          }
        ],
        headerClass: 'bg-blue-500'
      }
    ],
    loading: false,
    error: null
  };
  this.tableConfig.set(config);
}
```

### HTML Usage Examples

#### Basic Auto-Generated Table
```html
<generic-table
  [config]="tableConfig()"
  [showHeader]="true"
  [showFooter]="true"
  [customTitle]="'Account Information'"
  [customSubtitle]="'Banking account details'">
</generic-table>
```

#### Table with Custom Styling
```html
<generic-table
  [config]="tableConfig()"
  [showHeader]="true"
  [showFooter]="false"
  customTitle="Transaction Summary">
</generic-table>
```

### Data Structure Examples

#### Nested Object Structure (Default)
```javascript
const accountData = {
  "accountInfo": {
    "accountHolderName": "John Doe",
    "accountNumber": "123456789",
    "accountType": "Savings"
  },
  "balanceDetails": {
    "availableBalance": 1250.50,
    "currentBalance": 1250.50,
    "currency": "USD"
  }
};
```

#### Flat Single Object Structure
```javascript
const flatData = {
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "department": "Engineering",
  "salary": 75000,
  "hireDate": "2023-01-15"
};

// Use groupBy: 'none' for flat objects
const config = this.autoTable.autoGenerateTable(flatData, {
  groupBy: 'none'
});
```

### Advanced Features

#### Custom Row Insertion
```typescript
const config = this.autoTable.autoGenerateTable(data, {
  customRows: [
    {
      sectionKey: 'accountInfo',
      position: 'start', // 'start', 'end', or number
      cells: [
        { label: 'Important Notice', value: 'Account under review', colspan: 4, highlighted: true }
      ]
    }
  ]
});
```

#### Conditional Cell Styling
```typescript
const config = this.autoTable.autoGenerateTable(data, {
  fieldCustomizations: {
    'balance': {
      style: { fontWeight: 'bold', color: '#059669' },
      formatter: (value: number) => `$${value?.toLocaleString() || '0'}`
    },
    'status': {
      className: 'status-badge',
      formatter: (value: string) => {
        const colors: Record<string, string> = {
          'active': 'green',
          'inactive': 'gray',
          'suspended': 'red'
        };
        return `<span style="color: ${colors[value] || 'black'}">${value?.toUpperCase()}</span>`;
      }
    }
  }
});
```

### Responsive Behavior

The generic-table component automatically adapts to different screen sizes:
- **Desktop**: Traditional table layout with all columns visible
- **Mobile**: Stacked card layout for better readability
- **Horizontal scroll**: Enabled for wide tables on smaller screens

### Integration with Angular Signals

```typescript
export class MyComponent {
  // Signal for table configuration
  tableConfig = signal<DynamicTableConfig>({ sections: [] });

  // Signal for loading state
  isLoading = signal(false);

  constructor(private autoTable: AutoTableService) {}

  loadTableData(): void {
    this.isLoading.set(true);

    // Simulate API call
    setTimeout(() => {
      const config = this.autoTable.autoGenerateTable(apiResponse);
      this.tableConfig.set(config);
      this.isLoading.set(false);
    }, 1000);
  }
}
```

### Error Handling

```typescript
// Handle errors in table configuration
const config: DynamicTableConfig = {
  sections: [],
  loading: false,
  error: 'Failed to load data. Please try again.'
};

this.tableConfig.set(config);
```

### Best Practices

1. **Use Auto-Generation**: Leverage the AutoTableService for most use cases - it handles data mapping automatically
2. **Flat vs Nested**: Use `groupBy: 'none'` for single objects, `groupBy: 'object'` (default) for nested structures
3. **Field Customization**: Use `fieldCustomizations` for advanced styling rather than manual cell creation
4. **Performance**: For large datasets, consider pagination or virtualization
5. **Accessibility**: The component includes proper ARIA labels and keyboard navigation
6. **Theming**: Customize header styles using `headerClass` and CSS variables

### Common Use Cases

- **API Response Display**: Automatically display REST API responses in table format
- **Configuration Management**: Show application settings and configuration data
- **User Profile Display**: Present user information in organized sections
- **Transaction History**: Display financial transactions with proper formatting
- **System Status Dashboard**: Show system metrics and status information

---

## Expansion Panel Controls

Located in `src/app/shared/common-components/expansion-panel-header/` and `src/app/shared/common-components/expansion-sub-panel-header/`

### Expansion Panel Header (`app-expansion-panel-header`)

**Purpose**: Creates expandable/collapsible panel headers with toggle functionality.

**Selector**: `app-expansion-panel-header`

#### Input Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `panelTitle` | string | undefined | Title text for the panel |
| `isOpenSignal` | WritableSignal<boolean> | required | Signal controlling open/closed state |

#### Features
- Click to toggle panel state
- Visual arrow indicator
- Smooth transition animations
- Theme-aware styling

#### Usage
```html
<app-expansion-panel-header
  panelTitle="Customer Information"
  [isOpenSignal]="customerPanelOpen">
</app-expansion-panel-header>
```

### Expansion Sub Panel Header (`app-expansion-sub-panel-header`)

**Purpose**: Creates sub-panel headers with optional action buttons.

**Selector**: `app-expansion-sub-panel-header`

#### Input Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `subPanelTitle` | string | undefined | Title text for the sub-panel |
| `isOpenSignal` | WritableSignal<boolean> | required | Signal controlling open/closed state |
| `isButton` | boolean | false | Show action button |
| `buttonText` | string | 'Action' | Text for action button |
| `buttonIcon` | string | 'add' | Icon for action button |
| `buttonClass` | string | default classes | CSS classes for button |

#### Output Events
| Event | Type | Description |
|-------|------|-------------|
| `addAction` | void | Fired when action button clicked |

#### Features
- Toggle panel functionality
- Optional action button
- Customizable button styling
- Icon-based visual indicators

#### Usage
```html
<app-expansion-sub-panel-header
  subPanelTitle="Contact Details"
  [isOpenSignal]="contactsPanelOpen"
  [isButton]="true"
  buttonText="Add Contact"
  buttonIcon="add"
  (addAction)="addNewContact()">
</app-expansion-sub-panel-header>
```

---

## Modal Components

Located in `src/app/shared/common-components/generic-component-type/generic-modal/`

### LDS Modal (`generic-modal`)

**Purpose**: Flexible modal dialog component with dynamic content support.

**Selector**: `generic-modal`

#### Input Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `isVisible` | boolean | false | Controls modal visibility |
| `modalTitle` | string | 'Modal Dialog' | Modal header title |
| `cssClass` | string | '' | Additional CSS classes |
| `showDefaultFooter` | boolean | true | Show default footer |
| `showOkButton` | boolean | true | Show default OK button |
| `okButtonText` | string | 'OK' | Text for OK button |
| `closeOnBackdropClick` | boolean | true | Close when clicking backdrop |
| `modalComponent` | Type<any> | undefined | Dynamic component to load |
| `modalComponentData` | any | undefined | Data to pass to component |

#### Output Events
| Event | Type | Description |
|-------|------|-------------|
| `modalClosed` | void | Fired when modal closes |
| `modalOpened` | void | Fired when modal opens |
| `isVisibleChanged` | boolean | Fired when visibility changes |
| `modalResult` | any | Fired when OK button clicked with result data |

#### Methods
| Method | Description |
|--------|-------------|
| `openModal()` | Programmatically show modal |
| `closeModal()` | Programmatically hide modal |

#### Features
- Dynamic component loading
- Backdrop click handling
- Keyboard escape handling
- Template content support
- Accessibility features (ARIA)
- Smooth animations

#### Usage Examples

##### Basic Modal
```html
<generic-modal
  [isVisible]="showModal"
  modalTitle="Confirm Action"
  (modalClosed)="showModal = false"
  (modalResult)="confirmAction($event)">
  <p>Are you sure you want to proceed?</p>
</generic-modal>
```

```

#### Dynamic Component Loading (Rendering Other Pages)

To render another component (like a page or form) inside the modal, follow these steps:

1. **Import the Component**: In your parent component's TypeScript file, import the component you want to display.
2. **Assign a Reference**: Store the component class in a property or use a property typed `Type<any>`.
3. **Pass to Modal**: Bind this property to `[modalComponent]` and any data to `[modalComponentData]`.

**Parent Component (TS):**
```typescript
import { UserEditComponent } from './user-edit/user-edit.component';

export class ParentComponent {
  showEditModal = false;
  selectedUser = null;
  
  // Reference to the component class
  UserEditComponent = UserEditComponent;

  openEditModal(user: any) {
    this.selectedUser = user;
    
    // Pattern to ensure clean re-render:
    this.showEditModal = false;
    setTimeout(() => {
      this.showEditModal = true;
    }, 50);
  }

  onModalResult(result: any) {
    console.log('Data from child:', result);
    this.showEditModal = false;
    // Process results...
  }
}
```

**Parent Component (HTML):**
```html
<generic-modal
  [isVisible]="showEditModal"
  modalTitle="Edit User"
  [modalComponent]="UserEditComponent"
  [modalComponentData]="selectedUser"
  (modalClosed)="showEditModal = false"
  (modalResult)="onModalResult($event)">
</generic-modal>
```

**Child Component (TS):**
The child component receives data via `initialData` and communicates back via `modalResult`.

```typescript
export class UserEditComponent {
  @Input() initialData?: any; // Receives [modalComponentData]
  @Output() modalResult = new EventEmitter<any>();
  @Input() modalParent?: { close(result?: any): void; closeModal(): void };

  save() {
    // Send data back to parent
    this.modalResult.emit({ id: 123, status: 'updated' });
  }
}
```


##### Custom Footer Modal

You can provide a custom footer using the `footer` slot.

```html
<generic-modal
  [isVisible]="showCustomModal"
  modalTitle="Custom Actions"
  [showDefaultFooter]="false"
  (modalClosed)="closeCustomModal()">
  <p>Modal content here...</p>
  <ng-template [slot]="'footer'">
    <button (click)="saveChanges()">Save</button>
    <button (click)="closeCustomModal()">Cancel</button>
  </ng-template>
</generic-modal>
```

---




## Global State Management

### Button Signals

Located in `src/app/shared/constant/button-signals.constant.ts`

The application uses Angular signals for global state management of button actions and form states.

#### Available Signals
- `ONCLICK_SAVE`: Triggered when save action occurs
- `ONCLICK_VIEW`: Triggered when view action occurs  
- `ONCLICK_RESET`: Triggered when reset action occurs
- `ONCLICK_EXIT`: Triggered when exit action occurs
- `ONCLICK_DELETE`: Triggered when delete action occurs
- `ONCLICK_UPDATE`: Triggered when update action occurs
- `FormGroupSignal`: Global form group signal
- `BUTTON_VISIBILITY`: Controls visibility of action buttons
- `MENU_NAME`: Current menu/page name

#### Usage
```typescript
import { ONCLICK_SAVE, FormGroupSignal } from './shared/constant/button-signals.constant';

// Listen for save events
effect(() => {
  if (ONCLICK_SAVE()) {
    this.saveData();
    ONCLICK_SAVE.set(false); // Reset signal
  }
});

// Access global form
const form = FormGroupSignal();
```

---

## Best Practices

### 1. Form Integration
- Always use reactive forms with form controls
- Implement proper validation
- Handle form state consistently

### 2. Event Handling
- Use output events for component communication
- Implement proper error handling
- Clean up subscriptions in ngOnDestroy

### 3. Accessibility
- Provide proper ARIA labels
- Ensure keyboard navigation
- Use semantic HTML elements

### 4. Performance
- Use OnPush change detection where possible
- Implement proper loading states
- Optimize large data sets with pagination

### 5. Styling
- Use consistent CSS classes
- Follow theme guidelines
- Ensure responsive design

### 6. Validation
- Implement client-side validation
- Provide clear error messages
- Handle edge cases gracefully

---

## Common Integration Patterns

### 1. Form with Validation
```typescript
ngOnInit() {
  this.userForm = this.fb.group({
    firstName: ['', [Validators.required, Validators.minLength(2)]],
    email: ['', [Validators.required, Validators.email]],
    isActive: [false]
  });
}
```

### 2. Data Grid with Actions
```typescript
onEditClick(id: string) {
  const user = this.users.find(u => u.id === id);
  this.openEditModal(user);
}

onDeleteClick(id: string) {
  if (confirm('Are you sure?')) {
    this.deleteUser(id);
  }
}
```

### 3. Modal Communication
```typescript
openEditModal(user: User) {
  this.selectedUser = user;
  this.showEditModal = true;
}

onModalClose() {
  this.showEditModal = false;
  this.refreshData();
}
```

---

## Real-World Usage Examples

Based on the actual implementation in the application, here are comprehensive examples showing how these components work together in real scenarios:

### Transaction Form Implementation

This example shows how multiple components work together in a complete transaction management form:

```html
<form [formGroup]="frmGroup" class="transaction-form">
  <!-- Header Panel -->
  <app-expansion-panel-header
    [isOpenSignal]="businessHeaderPanel"
    [panelTitle]="'Transaction Management'">
  </app-expansion-panel-header>

  <!-- OUTLINE MODE SECTION -->
  <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
    
    <!-- Transaction Reference with Custom Validation -->
    <input-text-box
      [frmGroup]="frmGroup"
      [controlName]="'textBox'"
      [label]="'Transaction Reference'"
      [isReadonly]="false"
      displayMode="outline"
      [tooltip]="'Auto-generated based on currency and category'"
      [tooltipPosition]="'above'"
      [tooltipDelay]="300"
      [tooltipClass]="'success-tooltip'"
      (onBlurred)="onBlur($event)"
      (onChanged)="onTextBoxChanged($event)"
      [customErrorMessages]="{
        required: 'Transaction reference is required',
        minlength: 'Minimum 3 characters required',
        maxlength: 'Maximum 20 characters allowed',
        pattern: 'Only alphanumeric characters and underscores are allowed'
      }">
    </input-text-box>

    <!-- Currency Selection -->
    <input-select-option-field
      [frmGroup]="frmGroup"
      [controlName]="'currency'"
      [label]="'Currency'"
      displayMode="outline"  
      [options]="currencyOptions"
      [tooltip]="'Currency selection affects country and tax rate'"
      [searchable]="false"
      (onSelect)="handleCategorySelection($event)">
    </input-select-option-field>

    <!-- Amount Input with Validation -->
    <input-amount
      [frmGroup]="frmGroup"
      [controlName]="'amount'"
      [label]="'Transaction Amount'"
      displayMode="outline"
      [decimalPlaces]="2"
      [allowLeadingZeros]="false"
      [maxLen]="12"
      [tooltip]="'Amount affects tax calculation and approval requirements'"
      (onBlurred)="onBlur($event)"
      (onChanged)="onAmountChanged($event)">
    </input-amount>

    <!-- Amount in Words (Auto-sync) -->
    <input-amount-in-word
      [frmGroup]="frmGroup"
      [controlName]="'amountToWord'"
      [label]="'Amount in Words'"
      displayMode="outline"
      [currency]="selectedCurrency()"
      [decimalPlaces]="2"
      [maxLen]="12"
      [tooltip]="'Automatically synced with amount field'"
      (onBlurred)="onBlur($event)"
      (onChanged)="onAmountToWordChanged($event)">
    </input-amount-in-word>
  </div>

  <!-- VERTICAL LAYOUT SECTION -->
  <app-expansion-sub-panel-header
    [isOpenSignal]="subPanel2"
    [subPanelTitle]="'Configuration Fields'">
  </app-expansion-sub-panel-header>

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
    
    <!-- ID Box with Modal Integration -->
    <input-id-box
      [frmGroup]="frmGroup"
      [controlName]="'id'"
      [label]="'Account ID'"
      [allowSpecialChars]="true"
      [isDotsVisible]="true"
      [tooltip]="'Click to select account ID'"
      [tooltipPosition]="'above'"
      [tooltipDelay]="300"
      displayMode="vertical"
      (onBlurred)="onBlur($event)"
      (dotsClicked)="openModal()"
      (onChanged)="onIdBoxChanged($event)">
    </input-id-box>

    <!-- Date Input with Time -->
    <input-date
      [frmGroup]="frmGroup"
      [controlName]="'date'"
      [label]="'Transaction Date'"
      displayMode="vertical"
      [dateFormat]="'YYYY-MM-DD'"
      [maxYear]="2034"
      [includeTime]="2"
      [enableYearRangeValidation]="false"
      (onBlurred)="onBlur($event)">
    </input-date>

    <!-- Office Code with Auto-lookup -->
    <input-office-box
      [frmGroup]="frmGroup"
      [controlName]="'officeCode'"
      [label]="'Office Code'"
      displayMode="vertical"
      [enable]="true"
      [visible]="true"
      [maxLen]="4"
      [placeholder]="'Auto-suggested based on currency'"
      (onChanged)="onOfficeBoxChanged($event)">
    </input-office-box>
  </div>

  <!-- HORIZONTAL LAYOUT SECTION -->
  <div class="space-y-6">
    
    <!-- Switch with Description -->
    <div class="component-section">
      <generic-switch
        [frmGroup]="frmGroup"
        [controlName]="'switch'"
        [label]="'Express Processing'"
        [isChecked]="frmGroup.get('switch')?.value || false">
      </generic-switch>
      <div class="text-xs text-gray-600 mt-1">
        Express processing reduces validation requirements
      </div>
    </div>

    <!-- File Upload -->
    <input-file
      #pdfFileInput
      [id]="'pdf-upload'"
      [multipleFile]="false"
      [fileExtension]="'.pdf'"
      displayMode="horizontal"
      [label]="'Upload Supporting Document'"
      [cssClass]="'border-green-300 bg-green-50'"
      [savePath]="'documents/transactions'"
      [customFileName]="'transaction-document'"
      (selectedFilesChanged)="onPdfSelected($event)"
      (onFileChanged)="onFileInputChanged('Transaction Document')">
    </input-file>

    <!-- Text Area with Row Management -->
    <input-text-area
      [frmGroup]="frmGroup"
      [controlName]="'textArea'"
      [label]="'Transaction Notes'"
      displayMode="horizontal"
      [rows]="3"
      [minRows]="2"
      [width]="'100%'"
      [maxRows]="10"
      [maxCols]="80"
      [placeholder]="'Enter transaction description and notes...'"
      [showRowCount]="true"
      (onChanged)="onInputTextAreaChanged($event)">
    </input-text-area>
  </div>

  <!-- Action Buttons -->
  <div class="flex gap-4">
    <generic-button
      id="saveBtn"
      value="save"
      labelText="Save"
      (onClick)="addCurrentFormToGrid()">
    </generic-button>
    <generic-button
      id="openModalBtn"
      value="open"
      labelText="Open in Modal"
      (onClick)="openModal()">
    </generic-button>
  </div>

  <!-- Data Grid Integration -->
  <generic-data-grid 
    #transactionGrid
    [id]="'enhanced-transactions'"
    [dataSource]="sampleTransactions()"
    [initPageSize]="8"
    [enableSelection]="true"
    [showEditButton]="true"
    [showDeleteButton]="true"
    [showViewButton]="true"
    [searchEnabled]="true"
    [showPrintButton]="true"
    [useInlineEdit]="true"
    [editableColumns]="['amount', 'status', 'priority', 'currency']"
    [numberColumns]="['amount', 'calculatedTax', 'totalAmount', 'taxRate']"
    [dropdownColumns]="transactionDropdownColumns()"
    [dropdownOptions]="transactionDropdownOptions()"
    [selectedColumns]="['id', 'amount', 'currency', 'country', 'status', 'totalAmount']"
    [rowDesignerList]="transactionRowDesigners()"
    [groupOptionEnabled]="true"
    [summaryGridEnabled]="true"
    [summaryColumns]="['amount','calculatedTax']"
    [groupByColumns]="['currency', 'country','productCategory']"
    [summaryGridPosition]="'above'"
    [gridTitle]="'Transaction Grid'"
    (onFHEditClick)="onTransactionEdit($event)"
    (onFHDeleteClick)="onTransactionDelete($event)"
    (onFHViewClick)="onTransactionView($event)"
    (onPrint)="onTransactionPrint($event)"
    (onChecked)="onTransactionRowSelect($event)"
    (onSelectAllChange)="onTransactionSelectAll($event)"
    (dataSourceChanged)="onTransactionDataChanged($event)">
  </lds-data-grid>

  <!-- Modal Integration -->
  <generic-modal
    [isVisible]="showModal"
    [modalTitle]="'Account Selection'"
    [cssClass]="'modal-sm'"
    [okButtonText]="'Process'"
    [modalComponent]="modalComponent"
    [modalComponentData]="modalComponentData"
    (modalClosed)="onModalClose(false)"
    (modalResult)="onModalResult($event)">
  </generic-modal>
</form>
```

### Component State Management

```typescript
export class TransactionComponent {
  // Form setup with comprehensive validation
  frmGroup = this.fb.group({
    textBox: ['', [Validators.required, Validators.minLength(3), Validators.maxLength(20)]],
    currency: ['', Validators.required],
    amount: [0, [Validators.required, Validators.min(0.01)]],
    amountToWord: [''],
    officeCode: ['', [Validators.required, Validators.pattern(/^\d{4}$/)]],
    date: ['', Validators.required],
    switch: [false],
    textArea: ['', Validators.maxLength(500)]
  });

  // Signal-based panel management
  businessHeaderPanel = signal(true);
  subPanel1 = signal(false);
  subPanel2 = signal(true);
  
  // Dynamic data for dropdowns
  currencyOptions = signal([
    { value: 'USD', text: 'US Dollar' },
    { value: 'EUR', text: 'Euro' },
    { value: 'GBP', text: 'British Pound' }
  ]);

  // Component integration handlers
  onAmountChanged(amount: number) {
    // Auto-sync amount to words
    const control = this.frmGroup.get('amountToWord');
    if (control) {
      control.setValue(this.convertAmountToWords(amount));
    }
    
    // Trigger tax calculation
    this.calculateTax(amount);
  }

  onOfficeBoxChanged(office: {officeCode: string, officeName: string}) {
    console.log('Office selected:', office);
    // Update related fields based on office selection
    this.updateOfficeRelatedFields(office);
  }

  onCurrencySelection(currency: any) {
    // Update country and tax rate based on currency
    this.updateCurrencyRelatedFields(currency);
  }
}
```

### Advanced Data Grid Configuration

```typescript
// Row designer for conditional styling
transactionRowDesigners = signal<TableRowDesigner[]>([
  {
    condition: (item: any) => item.status === 'pending',
    backgroundColor: '#fff3cd',
    textColor: '#856404',
    borderColor: '#ffeaa7'
  },
  {
    condition: (item: any) => item.amount > 10000,
    backgroundColor: '#f8d7da',
    textColor: '#721c24',
    fontWeight: 'bold'
  }
]);

// Dynamic dropdown configuration
transactionDropdownColumns = signal(['status', 'priority', 'currency']);

transactionDropdownOptions = signal({
  status: [
    { value: 'pending', text: 'Pending' },
    { value: 'approved', text: 'Approved' },
    { value: 'rejected', text: 'Rejected' }
  ],
  priority: [
    { value: 'low', text: 'Low' },
    { value: 'medium', text: 'Medium' },
    { value: 'high', text: 'High' },
    { value: 'critical', text: 'Critical' }
  ]
});
```

### Time Management Integration

```html
<!-- Meeting Scheduler Example -->
<div class="meeting-scheduler">
  <input-time
    [frmGroup]="meetingForm"
    [controlName]="'startTime'"
    label="Meeting Start"
    [minTime]="'09:00'"
    [maxTime]="'18:00'"
    (timeChange)="onStartTimeChange($event)">
  </input-time>

  <input-time
    [frmGroup]="meetingForm"
    [controlName]="'endTime'"
    label="Meeting End"
    [minTime]="getMinEndTime()"
    [maxTime]="'18:00'"
    (timeChange)="onEndTimeChange($event)">
  </input-time>
</div>
```

```typescript
// Time management logic
onStartTimeChange(startTime: string) {
  this.selectedStartTime.set(startTime);
  // Update minimum end time
  const endTimeControl = this.meetingForm.get('endTime');
  if (endTimeControl) {
    endTimeControl.updateValueAndValidity();
  }
}

getMinEndTime(): string {
  const startTime = this.selectedStartTime();
  if (!startTime) return '09:00';
  
  // Add 30 minutes to start time for minimum meeting duration
  const start24 = InputTime.convertTo24Hour(startTime);
  const [hours, minutes] = start24.split(':').map(Number);
  const minEndTime = new Date(2024, 0, 1, hours, minutes + 30);
  
  return minEndTime.toTimeString().substring(0, 5);
}
```

This comprehensive documentation covers all the major components and their usage patterns. Each component is designed to work together as part of a cohesive UI framework with consistent behavior and styling.

---

## InputTag

🚀 **Features**
• Chip-based tag input (Angular Material chips + autocomplete)
• Works as a `ControlValueAccessor` (bind with `formControlName` / `ngModel`)
• Optional autocomplete from static list, observable callback, or API endpoint
• Duplicate prevention and max item limit
• Optional drag-and-drop reordering
• Emits add/remove/select/edit/focus/blur events

📦 **Importing the Component**
```typescript
import { InputTagComponent } from './input-tag';
```

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| placeholder | string | 'Add a tag...' | Placeholder text |
| label | string | '' | Label text |
| maxItems | number \| null | null | Max number of tags allowed (null = unlimited) |
| minItems | number | 0 | Minimum number of tags |
| allowDuplicates | boolean | false | Allow duplicate tags |
| modelAsStrings | boolean | true | If true, the value is `string[]`; otherwise it can be `TagItem[]` |
| removable | boolean | true | Allow removing tags |
| editable | boolean | false | Allow editing tags inline |
| draggable | boolean | true | Allow drag-and-drop reorder |
| disabled | boolean | false | Disable input |
| displayBy | string | 'name' | Property to display for `TagItem` objects |
| identifyBy | string | 'id' | Identity property for `TagItem` objects |
| autocompleteItems | `TagItem[] \| string[]` | [] | Static autocomplete items |
| autocompleteItemsApiEndpoint | string | '' | Load initial autocomplete items from API (simple GET) |
| autocompleteObservable | `(text: string) => Observable<any>` \| null | null | Provide autocomplete results via observable callback |
| onlyFromAutocomplete | boolean | true | If true, only allow selecting values that exist in autocomplete list |
| separatorKeysCodes | number[] | [ENTER, COMMA] | Keys that create a tag |
| theme | string | 'default' | Visual theme key |
| inputId | string | '' | Input id attribute |
| inputClass | string | '' | Extra CSS class for input |
| tooltip | string | '' | Tooltip text |
| tooltipPosition | 'above' \| 'below' \| 'left' \| 'right' | 'above' | Tooltip position |
| tooltipClass | string | 'custom-tooltip' | Tooltip CSS class |
| apiEndpoint | string | '' | API endpoint for live search (optional) |
| apiSearchParam | string | 'search' | Query param name for live search |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onAdd | TagItem \| string | Fired when a tag is added |
| onRemove | TagItem \| string | Fired when a tag is removed |
| onSelect | TagItem \| string | Fired when a tag is selected from autocomplete |
| onTagEdited | { oldValue: TagItem \| string; newValue: TagItem \| string } | Fired when a tag is edited |
| onTextChange | string | Fired when user types |
| onFocus | Event | Fired on input focus |
| onBlur | Event | Fired on input blur |

📚 **Usage Examples**
```html
<input-tag
  formControlName="categories"
  [label]="'Categories'"
  [placeholder]="'Add category...'"
  [maxItems]="10"
  [allowDuplicates]="false"
  [autocompleteItems]="categorySuggestions"
  (onAdd)="onTagAdded($event)"
  (onRemove)="onTagRemoved($event)">
</input-tag>
```

**TypeScript Setup:**
```typescript
frmGroup = this.fb.group({
  // With modelAsStrings=true, value is string[]
  categories: this.fb.control<string[]>([], { validators: [Validators.required] }),
});
```

**Notes:**
- Bind using `formControlName` / `ngModel` (this component is a CVA; it does not use `frmGroup`/`controlName` inputs).
- With `modelAsStrings=true`, the form value is `string[]`. With `modelAsStrings=false`, it can store `TagItem[]`.
- If you set `onlyFromAutocomplete=true`, users can only add tags that exist in `autocompleteItems` / API results.

---

## File Preview Components

These are utility components for previewing files (PDF/Excel/Image/Text) and optionally opening them in a dialog.

### FilePreview (Standalone Component)

Located in `src/app/shared/common-components/file-preview/`

🚀 **Features**
• Previews `pdf`, `xlsx/xls/csv`, images, and text
• Works with `base64`, `Blob`, or `url` sources
• Optional controls (download, fullscreen, debug)
• Emits load/download/error events for parent handling

📦 **Selector**
`file-preview`

🛠️ **Inputs & Outputs**

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| fileData | `{ base64?: string; url?: string; fileName?: string; mimeType?: string; data?: Blob; fileSize?: number; } \| null` | null | The file payload (any one of base64/data/url is enough) |
| width | string | '100%' | Container width |
| height | string | '500px' | Container height |
| showControls | boolean | true | Show header controls |
| showDownload | boolean | false | Show download button |
| showFullscreen | boolean | true | Show "open in modal" button |
| loading | boolean | false | External loading flag (optional) |
| placeholder | string | 'No file to preview' | Placeholder text when no fileData |
| maxExcelRows | number | 1000 | Excel row limit for performance |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onDownload | any | Fired when user downloads from preview |
| onFullscreen | any | Fired when user requests fullscreen/modal |
| onError | string | Fired on preview error |
| onLoad | void | Fired when preview loads |

#### Usage Example
```html
<file-preview
  [fileData]="previewFile"
  [showDownload]="true"
  [showFullscreen]="true"
  (onFullscreen)="openPreviewDialog($event)">
</file-preview>
```

### FilePreviewDialog

📦 **Selector**
`file-preview-dialog`

**How it works**
- It reads `FilePreviewData` from Angular Material dialog `data` (`MAT_DIALOG_DATA`).
- Use it when you want a simple fullscreen viewer.

#### Example: open dialog (TypeScript)
```typescript
import { MatDialog } from '@angular/material/dialog';
import { FilePreviewDialogComponent } from './shared/common-components/file-preview/file-preview-dialog.component';

openPreviewDialog(file: any) {
  this.dialog.open(FilePreviewDialogComponent, {
    width: '90vw',
    maxWidth: '90vw',
    data: file,
  });
}
```

---

## Chart Components (ApexCharts)

All chart components are standalone wrappers around `ng-apexcharts` with optional weekly/monthly/yearly toggles.

### Common patterns

**Range toggles**
- Most charts accept `showWeekly`, `showMonthly`, `showYearly`.
- They accept `range` (optional) and emit `rangeChange` when the user changes range.

**Backend-driven input**
- Most charts accept `dataByRange` as the primary input, e.g.:
  - `weekly`, `monthly`, `yearly` keys are optional (partial is supported).

### Available chart components

1. **Line Chart**
   - **Selector**: `common-line-chart`
   - **Key Inputs**: `dataByRange`, `range`, `series`, `categories`, `height`, `curve`, `colors`, `yMin`, `yMax`, `yTitle`, `xTitle`, `showLegend`
   - **Outputs**: `rangeChange`

2. **Bar Chart**
   - **Selector**: `common-bar-chart`
   - **Key Inputs**: `dataByRange`, `range`, `height`, `barColor`, `colors`, `horizontal`, `xTitle`, `yTitle`, `showLegend`
   - **Outputs**: `rangeChange`

3. **Pie Chart**
   - **Selector**: `common-pie-chart`
   - **Key Inputs**: `dataByRange`, `range`, `height`, `colors`, `showLegend`, `legendPosition`, `showDataLabels`
   - **Outputs**: `rangeChange`

4. **Donut Chart**
   - **Selector**: `common-donut-chart`
   - **Key Inputs**: `dataByRange`, `range`, `height`, `colors`
   - **Outputs**: `rangeChange`

5. **Gauge Chart**
   - **Selector**: `common-gauge-chart`
   - **Key Inputs**: `dataByRange`, `range`, `height`, `min`, `max`, `suffix`, `gradient`
   - **Outputs**: `rangeChange`

6. **Histogram**
   - **Selector**: `common-histogram`
   - **Key Inputs**: `dataByRange`, `height`, `barColor`, `xTitle`, `yTitle`, `tooltipLabel`

7. **Stacked Column Chart**
   - **Selector**: `common-stacked-column-chart`
   - **Key Inputs**: `dataByRange`, `range`, `series`, `categories`, `height`, `colors`, `yMin`, `yMax`, `yTitle`, `xTitle`, `showLegend`, `annotations`
   - **Outputs**: `rangeChange`

#### Usage Example (Line Chart)
```html
<common-line-chart
  headerTitle="Transactions"
  [showWeekly]="true"
  [showMonthly]="true"
  [showYearly]="true"
  [dataByRange]="txnSeriesByRange"
  [colors]="['#2563eb', '#f97316']">
</common-line-chart>
```

---

## Real-World Usage Patterns & Best Practices

Based on actual implementation examples from the codebase, here are comprehensive patterns and notes for common use cases:

### Modal Usage Patterns

#### Opening a Modal with Dynamic Component

The `generic-modal` component supports loading dynamic components. Here's the recommended pattern:

**TypeScript Component Setup:**
```typescript
import { Type } from '@angular/core';
import { GenericModal } from './shared/common-components/generic-component-type/generic-modal/generic-modal';

export class MyComponent {
  showModal = false;
  modalComponent?: Type<any>;
  modalComponentData?: any;
  
  // Component to load in modal (must be imported)
  OtherComponentsPageComponent = OtherComponentsPage;

  // Method to open modal with component and data
  openModal(componentToLoad?: Type<any>, data?: any) {
    // Reset modal state first
    this.showModal = false;
    this.modalComponent = undefined;

    // Use setTimeout to ensure Angular change detection picks up the changes
    setTimeout(() => {
      // Set the component to load (or use default)
      this.modalComponent = componentToLoad || this.OtherComponentsPageComponent;

      // Prepare data to pass to modal component
      const currentFieldData = this.frmGroup?.getRawValue ? this.frmGroup.getRawValue() : {};
      this.modalComponentData = {
        initialData: currentFieldData,
        ...(data || {})
      };

      // Show the modal
      this.showModal = true;
    }, 50);
  }

  // Handle modal result
  onModalResult(result: any) {
    console.log('Modal result:', result);
    // Process the result (e.g., update form, save data, etc.)
    if (result && typeof result === 'object') {
      // Update form with result data
      this.frmGroup.patchValue(result);
    }
  }

  // Handle modal close
  onModalClose(isVisible: boolean) {
    this.showModal = isVisible;
  }
}
```

**HTML Template:**
```html
<!-- Button to trigger modal -->
<generic-button
  label="Open Modal"
  (onClick)="openModal()">
</generic-button>

<!-- Modal Component -->
<generic-modal
  [isVisible]="showModal"
  [modalTitle]="'Account Selection'"
  [cssClass]="'modal-sm'"
  [okButtonText]="'Process'"
  [modalComponent]="modalComponent"
  [modalComponentData]="modalComponentData"
  (modalClosed)="onModalClose(false)"
  (modalResult)="onModalResult($event)">
</generic-modal>
```

**Notes:**
- Always reset `showModal` and `modalComponent` before setting new values
- Use `setTimeout` with 50ms delay to ensure Angular change detection works properly
- The modal component receives data via `modalComponentData` input
- Child components can access `modalParent.close(result)` to close modal and return data
- Modal automatically subscribes to EventEmitter outputs from child component

#### Modal with ID Box Integration

Common pattern for lookup fields:

```html
<input-id-box
  [frmGroup]="frmGroup"
  [controlName]="'accountId'"
  [label]="'Account ID'"
  [isDotsVisible]="true"
  [tooltip]="'Click to select account ID'"
  (dotsClicked)="openModal(AccountSelectionComponent, { field: 'accountId' })">
</input-id-box>
```

---

### Data Grid Configurations

#### Standard Transaction Grid

```html
<generic-data-grid
  #transactionGrid
  [id]="'enhanced-transactions'"
  [dataSource]="sampleTransactions()"
  [initPageSize]="8"
  [enableSelection]="true"
  [showEditButton]="true"
  [showDeleteButton]="true"
  [showViewButton]="true"
  [searchEnabled]="true"
  [showPrintButton]="true"
  [useInlineEdit]="true"
  [editableColumns]="['amount', 'status', 'priority', 'currency']"
  [numberColumns]="['amount', 'calculatedTax', 'totalAmount']"
  [dropdownColumns]="['status', 'priority']"
  [dropdownOptions]="statusDropdownOptions"
  [selectedColumns]="['id', 'amount', 'currency', 'status', 'totalAmount']"
  [rowDesignerList]="transactionRowDesigners()"
  [groupOptionEnabled]="true"
  [summaryGridEnabled]="true"
  [summaryColumns]="['amount','calculatedTax']"
  [groupByColumns]="['currency', 'country']"
  [summaryGridPosition]="'above'"
  [gridTitle]="'Transaction Grid'"
  (onFHEditClick)="onTransactionEdit($event)"
  (onFHDeleteClick)="onTransactionDelete($event)"
  (onFHViewClick)="onTransactionView($event)">
</generic-data-grid>
```

#### Data Grid with Time Picker Columns

For scheduling or time-based data:

```html
<generic-data-grid
  #timePickerGrid
  [id]="'time-picker-schedule'"
  [dataSource]="scheduleData()"
  [pageSizeOptions]="[4, 8, 12]"
  [enableSelection]="true"
  [useInlineEdit]="true"
  [editableColumns]="['name', 'startTime', 'endTime', 'breakTime']"
  [timeColumns]="['startTime', 'endTime', 'breakTime']"
  [dropdownColumns]="['status']"
  [dropdownOptions]="statusOptions"
  [selectedColumns]="['id', 'name', 'startTime', 'endTime', 'breakTime', 'totalHours']">
</generic-data-grid>
```

**Notes:**
- `timeColumns` array specifies which columns should use time picker input
- Time columns support inline editing with 12/24 hour format conversion
- Works seamlessly with `editableColumns` for inline editing

#### Data Grid with Custom Action Buttons

```html
<generic-data-grid
  [dataSource]="sampleData()"
  [showCustomAction1]="true"
  [customActionIcon1]="'apps.svg'"
  [customActionTooltip1]="'Flag row'"
  (onExtraAction1Click)="handleExtra1($event)"
  [showCustomAction2]="true"
  [customActionIcon2]="'report'"
  [customActionTooltip2]="'Download row data'"
  (onExtraAction2Click)="handleExtra2($event)"
  [iconPathPrefix]="'/asset/icons'">
</generic-data-grid>
```

**Notes:**
- Custom actions appear as additional buttons in the action column
- Icons can be SVG files (with path) or Material icon names
- Each custom action has its own click event handler

#### Data Grid with Selection State Management

For grids that need to track selection state in the data:

```html
<generic-data-grid
  [dataSource]="transactions()"
  [enableSelection]="true"
  [selectionStateField]="'isSelected'"
  [selectionStateFunction]="isOrderProcessable"
  [selectionUpdateField]="'isSelected'"
  (onChecked)="onRowSelect($event)"
  (onSelectAllChange)="onSelectAll($event)">
</generic-data-grid>
```

**TypeScript:**
```typescript
// Function to determine if row should be pre-selected
isOrderProcessable = (item: any): boolean => {
  return item.status === 'pending' && item.amount > 1000;
};

onRowSelect(event: { data: string, checked: boolean }) {
  // Update selection state in data source
  const item = this.transactions().find(t => t.id === event.data);
  if (item) {
    item.isSelected = event.checked;
  }
}
```

**Notes:**
- `selectionStateField`: Field name in data object to store selection state
- `selectionStateFunction`: Function to determine initial selection state
- `selectionUpdateField`: Field to update when selection changes
- Useful for maintaining selection state across data refreshes

#### Data Grid with Per-Row Action Visibility

Control which actions are visible per row:

```typescript
// In component
transactionActionVisibility = (row: any): ActionVisibilityMap => {
  return {
    delete: row.status !== 'completed',
    edit: row.status === 'pending',
    view: true, // Always show view
    print: row.amount > 1000
  };
};
```

```html
<generic-data-grid
  [dataSource]="transactions()"
  [actionVisibility]="transactionActionVisibility"
  [showEditButton]="true"
  [showDeleteButton]="true"
  [showViewButton]="true"
  [showPrintButton]="true">
</generic-data-grid>
```

---

### Input Tag Component

**Purpose**: Chip-based tag input that works as a `ControlValueAccessor` (bind with `formControlName` / `ngModel`).

**Selector**: `input-tag`

#### Key Parameters (common)
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `placeholder` | string | 'Add a tag...' | Placeholder text |
| `maxItems` | number \| null | null | Maximum number of tags |
| `allowDuplicates` | boolean | false | Allow duplicate tags |
| `autocompleteItems` | `TagItem[] \| string[]` | [] | Static autocomplete list |
| `onlyFromAutocomplete` | boolean | true | Restrict tag creation to autocomplete values |
| `draggable` | boolean | true | Drag-and-drop reorder |
| `removable` | boolean | true | Allow removing tags |
| `editable` | boolean | false | Allow editing tags |
| `modelAsStrings` | boolean | true | Store value as `string[]` (otherwise `TagItem[]`) |

#### Output Events (common)
| Event | Type | Description |
|-------|------|-------------|
| `onAdd` | TagItem \| string | Fired when a tag is added |
| `onRemove` | TagItem \| string | Fired when a tag is removed |
| `onSelect` | TagItem \| string | Fired when a tag is selected from autocomplete |

#### Usage Example
```html
<form [formGroup]="frmGroup">
  <input-tag
    formControlName="categories"
    [placeholder]="'Add tags (press Enter or comma)'"
    [maxItems]="10"
    [autocompleteItems]="categorySuggestions"
    [modelAsStrings]="true"
    (onAdd)="onTagAdded($event)"
    (onRemove)="onTagRemoved($event)">
  </input-tag>
</form>
```

**Notes:**
- This component **does not** use `frmGroup`/`controlName` inputs; it binds via Angular forms (CVA).
- When `modelAsStrings=true`, your form value is `string[]`.

---

### Common Quill Editor Component

**Purpose**: Rich text editor component using Quill.

**Selector**: `common-quill-editor`

#### Inputs & Outputs

### Inputs
| Input Name | Type | Default | Description |
|------------|------|---------|-------------|
| formGroup | FormGroup | — | Reactive form group (required). Note: this component uses `formGroup`, not `frmGroup`. |
| controlName | string | — | Form control name (required) |
| labelName | string | '' | Label text |
| classProperty | string | '' | Extra CSS class for the editor wrapper |
| labelClass | string | '' | Extra CSS class for the label |
| isRequired | boolean | false | Force required indicator (UI) |
| configType | 'min' \| 'max' \| 'spec' \| 'medium' \| 'minCk' | 'min' | Preset editor toolbar/config selection |
| customModules | any | — | Optional override for Quill modules config |

### Outputs
| Output Name | Type | Description |
|-------------|------|-------------|
| onEditorCreated | any | Re-emits ngx-quill `onEditorCreated` event (gives Quill instance) |

#### Usage Example
```html
<common-quill-editor
  [formGroup]="frmGroup"
  [controlName]="'quillEditor'"
  [labelName]="'Detailed Notes'">
</common-quill-editor>
```

**Notes:**
- Requires `formGroup` (not `frmGroup`) input
- Stores HTML content in form control
- Supports rich text formatting, images, links, etc.

---

### Component Layout Patterns

#### Using Display Modes

All input components support three display modes:

1. **Vertical** (default): Label above input
   ```html
   <input-text-box
     [frmGroup]="form"
     [controlName]="'field'"
     [label]="'Field Name'">
   </input-text-box>
   ```

2. **Horizontal**: Label beside input
   ```html
   <input-text-box
     [frmGroup]="form"
     [controlName]="'field'"
     [label]="'Field Name'"
     displayMode="horizontal">
   </input-text-box>
   ```

3. **Outline**: Floating label design
   ```html
   <input-text-box
     [frmGroup]="form"
     [controlName]="'field'"
     [label]="'Field Name'"
     displayMode="outline">
   </input-text-box>
   ```

## Grid Layout with Multiple Display Modes

```html
<!-- Responsive grid (example) -->
<div class="grid grid-cols-4 md:grid-cols-3 lg:grid-cols-4 gap-4">
  <input-text-box displayMode="outline" ...></input-text-box>
  <input-amount displayMode="outline" ...></input-amount>
  <input-select-option-field displayMode="outline" ...></input-select-option-field>
  <input-date displayMode="outline" ...></input-date>
</div>

<!-- Outline mode section (alternative) -->
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
  <input-text-box displayMode="outline" ...></input-text-box>
  <input-amount displayMode="outline" ...></input-amount>
  <input-select-option-field displayMode="outline" ...></input-select-option-field>
</div>

<!-- Vertical mode section -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
  <input-id-box displayMode="vertical" ...></input-id-box>
  <input-date displayMode="vertical" ...></input-date>
  <input-office-box displayMode="vertical" ...></input-office-box>
</div>

<!-- Horizontal mode section -->
<div class="space-y-6">
  <generic-switch ...></generic-switch>
  <input-text-area displayMode="horizontal" ...></input-text-area>
</div>
```

---

### Form Integration Patterns

#### Complete Form Setup

```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

export class MyComponent {
  private fb = inject(FormBuilder);
  
  frmGroup = this.fb.group({
    // Text inputs
    textBox: ['', [Validators.required, Validators.minLength(3)]],
    
    // Amount inputs
    amount: [0, [Validators.required, Validators.min(0.01)]],
    amountToWord: [''],
    
    // Dropdowns
    currency: ['', Validators.required],
    country: ['', Validators.required],
    
    // Numbers
    referenceNumber: [null, [Validators.min(1), Validators.max(9999)]],
    
    // Dates
    transactionDate: ['', Validators.required],
    
    // Switches
    expressProcessing: [false],
    
    // Tags
    categories: [[], Validators.required],
    
    // Text areas
    notes: ['', Validators.maxLength(500)]
  });

  // Signal-based panel management
  headerPanel = signal(true);
  subPanel = signal(false);
}
```

---


---

## Navbar Action Controls

Located in `src/app/layout/layouts/navbar/actions/`

These components provide standardized action buttons for the application navbar, integrated with global state signals.

### Available Actions

| Component | Selector | Icon | Signal |
|-----------|----------|------|--------|
| **Save** | `app-save` | Save | `ONCLICK_SAVE` |
| **Reset** | `app-reset` | Reset | `ONCLICK_RESET` |
| **View** | `app-view` | Visibility | `ONCLICK_VIEW` |
| **Exit** | `app-exit` | Exit | `ONCLICK_EXIT` |
| **Delete** | `app-delete` | Delete | `ONCLICK_DELETE` |
| **Update** | `app-update` | Update | `ONCLICK_UPDATE` |
| **Search** | `app-search` | Search | (Local Fast Path) |
| **Custom** | `custom-action` | Dynamic | `ONCLICK_CUSTOM_ACTION` |

### Key Features
- **Global State Integration**: Automatically interacts with signals from `button-signals.constant.ts`.
- **Form Validation Awareness**: Most buttons automatically disable if the global `FormGroupSignal` is invalid.
- **Consistent Styling**: Shared design across all navbar actions.

### Usage Example
```html
<!-- Usually placed in navbar or action area -->
<div class="flex gap-2">
  <app-save></app-save>
  <app-reset></app-reset>
  <app-exit></app-exit>
</div>
```

---

## Best Practices & Patterns Summary

1. **Reactive Forms**: Always bind input controls via `[frmGroup]` and `[controlName]`.
2. **Display Modes**: Use `displayMode="outline"` for modern floating labels, `vertical` for standard, and `horizontal` for side-by-side layouts.
3. **Signals**: Use Angular signals for managing open/closed states of panels and modals.
4. **Data Grid**: Leverage `cellRenderFunctions` and `styleResolvers` for complex data display instead of manual template hacking.
5. **Modal Communication**: Handle results via `(modalResult)` and use the `modalComponentData` input to pass context.
