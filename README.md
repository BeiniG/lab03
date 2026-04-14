# Лабораторная работа №3
## Homework



Рассмотрим дерево репозитория:
```
projects/

├── formatter_lib/

├── formatter_ex_lib/

├── hello_world/

└── solver/ 

    └── solver_lib/  
```

В каждой из папок есть один файл `CMakeLists.txt`. Папки `formatter_lib`, `formatter_ex_lib` и `solver_lib` отвечают за сборку трех библиотек. В папках `solver_application` и `hello_world_application` собираются две программы, а главный `CMakeLists.txt` собирает совокупность из `solver_application` и `hello_world_application`.

Проверим работу исполяемых файлов
```
-------------------------
Hello World!
-------------------------
```

```
-2
3
1
-------------------------
x1 = 1.780776
-------------------------
-------------------------
x2 = -0.280776
-------------------------

```

Файлы успешно скомпилированы. Программы работают
