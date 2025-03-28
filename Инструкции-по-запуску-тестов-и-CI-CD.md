# Тестирование и CI/CD
## 1. Запуск юнит-тестов
Для тестирования используется `xUnit`. Запустить тесты можно командой:
```sh
dotnet test
```

## 2. Автоматическое тестирование в GitHub Actions
При `push` или `pull request` запускаются автоматические тесты.
### GitHub Actions Workflow:
      ```yaml
      name: .NET Build & Test

      on: [push, pull_request]

      jobs:
        build:
          runs-on: ubuntu-latest
          steps:
          - uses: actions/checkout@v3
          - name: Setup .NET
            uses: actions/setup-dotnet@v3
            with:
              dotnet-version: '8.0.x'
          - name: Restore dependencies
            run: dotnet restore
          - name: Build
            run: dotnet build --configuration Release --no-restore
          - name: Test
            run: dotnet test --configuration Release --no-restore
      ```
