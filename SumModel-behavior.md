
Summing several models and calling the respective method has the following behavior

| method\models: | normed      | mixed       | non-normed   |
|----------------|-------------|-------------|--------------|
| `pdf`          | sum `pdf`   | Error       | Error        |
| `value`        | sum `value` | sum `value` |  sum `value` |
| `func`         | sum `func`  | sum `func`  |  sum `func`  |