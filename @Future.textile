h2. Overview

@@Future@ enforces the constraint that the date value of the input element must be in the future.

h2. Syntax

Syntax for @@Future@ is:

bc. @Future(format=format-value, [label=label-text] , 
                      [message=message-text] , 
                      [groups=array-of-group-names])

h2. Parameters

table{border:1px solid #bebebe}.
{background:#efefef}.|_.Name|_.Type|_.Required|_.Description|
|=.@format@|=.*String*|=._yes_|A required parameter that specifies the format of the date. String representations of any of the values in "*DateFormat*":https://github.com/vivin/regula/wiki/regula.DateFormat are acceptable.|
{background:#efefef}.|=.@separator@|=.*String*|=._no_|An optional parameter that specifies the separator between the months, years, and days in a date. If one is not provided, Regula will attempt to guess the separator in the following order: slash, dot, space, any non-numeric character.|
|=.@label@|=.*String*|=._no_|An optional parameter that specifies the label for this input element. Labels are a way to provide friendly names to input elements. If the constraint fails to validate, the value in this field will be used in the default error message. If the constraint has a custom error message which contains @{label}@, the value of this parameter will be substituted in the place of @{label}@.|
{background:#efefef}.|=.@message@|=.*String*|=._no_|An optional parameter that specifies the error message to use when this constraint fails. The value for this field can contain interpolations of parameters used by the constraint . For example: @{label} needs to be less than or equal to {value}@.|
|=.@groups@|=.*Array*|=._no_|An array of group names that specifies the validation groups that this constraint belongs to.|

h2. Examples

h3. Basic usage:

```html
<input id = "reservationDate"
       name = "reservationDate"
       type = "text"
       data-constraints = '@Future(format="MDY")' />
```


h3. Usage with optional parameters:

```html
<input id = "reservationDate"
       name = "reservationDate"
       type = "text"
       data-constraints = '@Future(format="MDY", 
                                label="reservation date", 
                                message="The {label} needs to be in the future", 
                                groups=[FirstGroup, SecondGroup, ThirdGroup]' />
```


h3. Programmatic binding (shows the usage of "*DateFormat*":https://github.com/vivin/regula/wiki/regula.DateFormat):

```js
regula.bind({
   element: document.getElementById("reservationDate"),
   constraints: [
     {constraintType: regula.Constraint.Future,
      params: {format: regula.DateFormat.MDY, message: "The date of birth must be in the past."}
     }
     {constraintType: regula.Constraint.NotEmpty,
      params: {message: "{label} cannot be empty", label: "age", groups: [regula.Group.SomeGroup, "NewGroup"]}
     }
   ]
});
```

h3=. "Next: @Future":http://github.com/vivin/regula/wiki/@Future
"Previous: @Past":http://github.com/vivin/regula/wiki/@Past