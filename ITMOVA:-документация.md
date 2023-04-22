1. 3 типа данных: float, string, bool. Все типы данных указываются через ‘:’ и пишутся в нижнем регистре.
2. Объявление переменных осуществляется по следующему шаблону: 
    
    ```cpp
    VAR_NAME_IN_UPPERCASE VALUE : TYPE;
    A (12 / 3 * 23 + 23) : float;
    ```
    
3. 

```cpp
UPPERCASE_VAR_NAME VALUE ! TYPE_lower_case
A (12 / 3 * 23 + 23) ! float
```

```cpp
! func_name_in_lowercase (PARAM_NAME_IN_UPPERCASE : TYPE, ...)
START
<code>
return VAR_NAME;
FINISH

Пример:
! sum (a: float, b: float)
START
a = a + b;
FINISH
```

1. Цикл for осуществляется по следующему шаблону:
    
    ```cpp
    from LOWER_BOARDER to UPPER_BOARDER with STEP:
    START
    <code>
    FINISH
    Пример:
    from A to B with 0.5:
    START
    print();
    FINISH
    
    ```
    
2. Условный оператор осуществляется по следующему шаблону:
    
    ```cpp
    if bool_var:
    START
    <code>
    FINISH
    else:
    START
    <code>
    FINISH
    
    Пример:
    RESULT1 FALSE: bool;
    like(A, B, RESULT1);
    RESULT2 FALSE: bool;
    less(F1, F2, RESULT2);
    OR_RESULT FALSE: bool;
    or(RESULT1, RESULT2, OR_RESULT);
    
    if OR_RESULT:
    START
    F1 = F1 - F2;
    FINISH
    else:
    START
    F2 = F2 - F1;
    FINISH
    ```
    
3. asdf
4. ITMOVA-CORE. Стандартная библиотека языка ITMOVA. Содержит следующие функции:
    1. print - вывод содержимого функции.
    2. min, max, abs - для float.
    3. concat, substr, like, length - для string.
    4. and, or, not - для bool.
    5. less, greater, equal - для всех типов
    6. sin, cos, log, random.
    
    ```cpp
    1. 
    2.
    ```
    
5.