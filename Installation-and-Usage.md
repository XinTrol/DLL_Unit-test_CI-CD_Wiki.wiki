# Установка и использование

## 1. Установка через NuGet

Вы можете установить библиотеку через NuGet Package Manager:
```sh
dotnet add package ArrayLibrary
или вручную добавить в csproj:
<ItemGroup>
    <PackageReference Include="ArrayLibrary" Version="1.0.0" />
</ItemGroup>
```
## 2. Подключение библиотеки
Добавьте в код:
```sh
using ArrayLibrary;
```

## 3. Пример использования
```sh
int[] numbers = { 5, 3, 8, 1 };
int[] sorted = ArrayHelper.SortArray(numbers);
Console.WriteLine(string.Join(", ", sorted)); // 1, 3, 5, 8
```