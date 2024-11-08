## Table props
- `data: `
Your data array.

- `isLoading: (boolean)`
!!!WIP - works but needs adjustments - should be handled outside at the moment.

## Column props
- `accessor: (string | string[])`  
This is the only required prop if Column children are not used. If the header is not defined, the accessor is also used as the header value. If a translate function is passed to the useTable hook, accessor values can also be used as translation keys. If an array of accessors is used, the column will display two or more values.

- `header: (string | string[])`  
Overrides the accessor as the header. If an array of keys is used, two or more headers will be shown. If a translation function is passed to the useTable hook, the values will be used as translation keys.

- `format: (keyof FormatProps)`  
Format can be used to format values (e.g., dates, objects). Available values are those defined in FormatProps.

- `alignment: (left | center | right)`  
Column alignment.

- `colWidth: (number)`  
Specifies the width of the column as a percentage.

- `expander: (boolean)`  
!!! WIP - Renders a column with a button to expand a subrow with additional content. (!!! Feature is still in development; use at your own risk. The goal is to allow multiple expanders to show different content. Currently, it works with only one expander column).

- `defaultExpanded: (rowData) => boolean`
if expander=true then defaultExpanded can be used to define default expanded row(s).

- `footer: string | FooterProps`  
!!! WIP - Can be used to render the table footer. (!!! Feature is still in development; use at your own risk).
footer can be just string or if more control is needed an object of Footer props that contains `value`, `alignment` (overrides column alignment) and `colspan`.