
!NB - documentation is very outdated - I'm still maintaining/adding funtionality to this project, but since this is not my everyday job I just have to cut corners sometimes.


To use the table component in your project, follow these steps:

1. **Install the package** using your preferred package manager. For example, with npm:

```shell
npm install @ihv/react-hook-table
```

2. **Import the hook**:

```js
import { useTable } from '@ihv/react-hook-table';
// import css to test with default styles
import '@ihv/react-hook-table/dist/style.css';
```

3. **Render the table component with the data**:

```jsx
type DataType = {
  name: string;
  birthday: string;
  age: number;
  city: string;
  salary: {
    amount: number;
    currency: string;
  }
};

export type MoneyType = {
  amount: number;
  currency: string;
};

type FormatProps = {
  date: (date: string) => string;
  money: (money: MoneyType) => string;
};

// Format functions can be passed into useTable to format table values

const { Table, Column } = useTable<DataType, FormatProps>({
  formatFunctions: {
    date: (date) => formatDate(date),
    money: (money) => formatMoney(money),
  },
  translate: (string) => translateFunction(string),
});

<Table data={data}>
  <Column
    expandable
    defaultExpanded={({ id }) => ['ID-2', 'ID-4'].includes(id)}
  >
    {({ additionalData }) => <Subtable data={additionalData} />}
  </Column>
  <Column accessor={['name', 'birthday']} format={[undefined, 'date']} />
  <Column accessor="age" header="Age" />
  <Column accessor="city" header="City" alignment="right" />
  <Column accessor="salary" header="Salary" format="money" />
  <Column>
  Hello world
  </Column>
  <Column>
    {(row) => ...do something custom with row data}
  </Column>
</Table>
```