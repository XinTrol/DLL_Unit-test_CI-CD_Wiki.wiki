FilterArray(int[] array, Func<int, bool> predicate)
Описание: Фильтрует массив, оставляя элементы по условию.
Параметры:

array (int[]) — массив чисел.

predicate (Func<int, bool>) — условие фильтрации.
Возвращает:

Новый массив с отфильтрованными значениями.
Пример:
```sh
int[] evenNumbers = ArrayHelper.FilterArray(new int[] { 1, 2, 3, 4 }, x => x % 2 == 0);
