```cs
namespace Oiski.School.RainStatistic_H2_2021
```
```cs
public class RainDropContainer
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | `Decimal` | ValuePool | The pool containing all the values

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `void` | AddRange(`decimal[]`,`int`) | Adds a range of raindrop values to the pool at the given ´int´ index. If the start index is higher then the length of the `ValuePool` property or lower than zero. This will throw an `IndexOutOfRangeException`. The same exception is thrown if the index exceeds the lenght of the `ValuePool` during iteration.
public | `decimal` | GetMinimum() | Returns the smallest number in `ValuePool`
public | `decimal` | GetMaximum() | Returns the highest number in `ValuePool`
public | `decimal` | GetAverage() | Returns the average of the values in the `ValuePool`
public | `void` | [RainDropContainer]()(`int`) | Creates a new instance of type [RainDropContainer]() where the size of the `ValuePool` is defined