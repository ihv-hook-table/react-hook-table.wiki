Easiest way to use the hook-table with custom components and format functions is to create a reusable wrapper hook and provide the custom components and format functions as arguments to the hook-table. 

```js
import { useTable as useHookTable, TableRecord } from '@ihv/react-hook-table';
import {
  Expander,
  Table,
  TableHeader,
  TableHead,
  TableRow,
  TableBody,
  TableData,
  Value
} form './my-custom-components';

type FormatProps = {
  money: (money: MoneyType) => string;
  date: (date: string) => string;
  dateTime: (dateTime: string) => string;
  boolean: (value: boolean) => string;
};

// Reusable wrapper hook to provide format functions and custom components

export const useTable = <T extends TableRecord = TableRecord>() => {
  const {t} = useTranslation(); // react-i18next translation function

  const tableComponents = useHookTable<T, FormatProps>({
    formatFunctions: {
      money: formatMoney,
      date: formatDateFromISOString,
      dateTime: formatDateTimeFromISOString,
      boolean: formatBoolean,
    },
    translate: t,
    components: {
      Expander,
      Table,
      TableHeader,
      TableHead,
      TableRow,
      TableBody,
      TableData,
      Value,
    },
  });

  return tableComponents;
};
```

## Format functions

Data that the format function receives depends on what accessor is used in the column.

Lets say that we have data type like this.
```js
type MoneyType = {
  amount: number;
  currency: string;
}

type DataType = {
  price: MoneyType
}
```

In order to show price object inside table cell, we have three options.
- Use separate columns with nested accessor.

```js
<Table>
 <Column accessor="price.amount" />
 <Column accessor="price.currency" />
</Table>
```

- Use Column return function to access row data and process it.

```js
<Column>
  {({price}) => `${price.amount} ${price.currency}`}
</Column>
```

- Or set up a format function that normalizes the object, received with accessor="price", to a string to be displayed inside the table cell.

```js
type FormatProps = {
  money: (money: MoneyType) => string;
};

const { Column, Table } = useTable<DataType, FormatProps>({
  formatFunctions: {
    money: (price: MoneyType) => `${price.amount} ${price.currency}`
  }
})

return (
  <Table data={data}>
    <Column accessor="price" format="money" />
  </Table>
)

```