h2. Overview

@@Length@ enforces the constraint that the number of characters in the input field must be greater than or equal to one specified-value and lesser than or equal to another specified-value. Meaning, the number of characters in the value of the input element must lie between a certain range of values (both values inclusive).

h2. Syntax

Syntax for @@Length@ is:

bc. @Length(min=min-value, 
       max=max-value , [label=label-text] , 
                       [message=message-text] , 
                       [groups=array-of-group-names])

h2. Parameters

table{border:1px solid #bebebe}.
{background:#efefef}.|_.Name|_.Type|_.Required|_.Description|
|=.@min@|=.*Integer*|=._yes_|A required parameter that specifies the minimum acceptable-number of characters in the value of the field.|
{background:#efefef}.|=.@max@|=.*Integer*|=._yes_|A required parameter that specifies the maximum acceptable-number of characters in the value of the field.|
|=.@label@|=.*String*|=._no_|An optional parameter that specifies the label for this input element. Labels are a way to provide friendly names to input elements. If the constraint fails to validate, the value in this field will be used in the default error message. If the constraint has a custom error message which contains @{labe}@, the value of this parameter will be substituted in the place of @{label}@.|
{background:#efefef}.|=.@message@|=.*String*|=._no_|An optional parameter that specifies the error message to use when this constraint fails. The value for this field can contain interpolations of parameters used by the constraint . For example: @{label} needs to be between {min} and {max}@.|
|=.@groups@|=.*Array*|=._no_|An array of group names that specifies the validation groups that this constraint belongs to.|

h2. Examples

h3. Basic usage:

```html
<input id = "trackingNumber"
       name = "trackingNumber"
       type = "text"
       data-constraints = '@Length(min=15, max=200)' />
```

h3. Usage with optional parameters:

```html
<input id = "trackingNumber"
       name = "trackingNumber"
       type = "text"
       data-constraints = '@Length(min=15, max=200,
                                           label="Tracking Number", 
                                           message="{label} can only contain letters and/or numbers!",
                                           groups=[FirstGroup, SecondGroup, ThirdGroup]' />
```

h3=. "Next: @Length":http://github.com/vivin/regula/wiki/@Length
"Previous: @AlphaNumeric":http://github.com/vivin/regula/wiki/@AlphaNumeric