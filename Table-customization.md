Easiest way to use the hook-table with custom components and format functions is to create a reusable wrapper hook and provide the custom components and format functions as arguments to the hook-table.

```js
type FormatProps = {
  money: (money: MoneyType) => string;
  date: (date: string) => string;
  dateTime: (dateTime: string) => string;
  boolean: (value: boolean) => string;
};

// Reusable wrapper hook to provide format functions and custom components

export const useTable = <T extends TableRecord = TableRecord>() => {
  const tableComponents = useHookTable<T, FormatProps>({
    money: formatMoney,
    date: formatDateFromISOString,
    dateTime: formatDateTimeFromISOString,
    boolean: formatBoolean,
    translate,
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