## FilterArray(int[] array, Func<int, bool> predicate)
Описание: Фильтрует массив, оставляя элементы по условию.
Параметры:
```sh
array (int[]) — массив чисел.
predicate (Func<int, bool>) — условие фильтрации.
```
Возвращает:
Новый массив с отфильтрованными значениями.
Пример:
```sh
int[] evenNumbers = ArrayHelper.FilterArray(new int[] { 1, 2, 3, 4 }, x => x % 2 == 0);
```
##FindElement(int[] array, int value)
Описание: Ищет элемент в массиве и возвращает его индекс.
Параметры:
```sh
array (int[]) — массив чисел.
value (int) — искомый элемент.
```
Возвращает:
Индекс элемента или -1, если он не найден.
Пример:
```sh
int index = ArrayHelper.FindElement(new int[] { 10, 20, 30 }, 20);
```
### **4. Примеры использования методов (Examples)**
```markdown
# Примеры использования ArrayLibrary

## 1. Сортировка массива
```csharp
int[] numbers = { 9, 3, 6, 2 };
int[] sorted = ArrayHelper.SortArray(numbers);
Console.WriteLine(string.Join(", ", sorted)); // 2, 3, 6, 9