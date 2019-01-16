```js
const schema = {
  validate: validateFn,
  params: [
    {
      legend: "Section legend",
      description: "Section description",
      tooltip: "Section tooltip",

      rows: [ ROW, ROW ]
    }
  ]
}
```

Where
- `validateFn` is a function that accepts form values and return either error message or null. e.g.
```js
 validate: ( values ) => {
    if ( values.params.foo === values.params.bar ) {
      return "FOO must not equal BAR";
    }
    return null;
  }
```
- ROW is object literal describing form row:
```js
{
  description: "Row description written using markdown",
  fields: [
    FIELD, FILED
  ]
}
```
- `FIELD` is object literal describing form field:
```js
{
  span: 6, // (optional) how many fractions to span (1-24)
  name: "params.foo", // (required) name prefixed with namespace
  label: "Foo",  // (required) field label 
  control: INPUT, // (required) control type, one of TEXTAREA, RADIO_GROUP, INPUT, INPUT_NUMBER, CHECKBOX, SELECT  
  tooltip: "Foo tooltip", // (optional) appends label with info icon, showing the provided test on hover
  placeholder: "foo placeholder", // (optional) text of the placeholder
  rules: [] // (optional) validation rules and trnsforms as described at https://ant.design/components/alert/#Validation-Rules 
}
```

Field examples:

## INPUT
```js
{ 
  name: "params.url",
  control: INPUT,
  label: "URL",
  rules: [{
   type: "string",
   required: true,
   pattern: /^[a-zA-Z0-9_\-]{1,200}$/,
   message: "Hey invalid URL!"
 }]
}
```

## SELECT
```js
{ 
  name: "params.select",
  control: SELECT,
  label: "SELECT",
  options: [
    { value: 1, description: "ONE "},
    { value: 2, description: "TWO "},
    { value: 3, description: "THREE "}
  ]
}
```
or
```js
{ 
  name: "params.select",
  control: SELECT,
  label: "SELECT",
  options: [ "ONE ", "TWO ", "THREE "  ]
}
```

## CHECKBOX
```js
{
  name: "params.quix",
  control: CHECKBOX,
  label: "Quix"
}
```

## RADIO
```js
{
  name: "params.radio",
  control: RADIO_GROUP,
  label: "Radio",
  options: [ "opt1", "opt2", "opt3" ]
}
```

## TEXTAREA
```js
{
  name: "params.textarea",
  control: TEXTAREA,
  label: "Textarea"
}
```