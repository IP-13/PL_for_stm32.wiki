1. 3 типа данных: float, string, bool. Все типы данных указываются через ‘:’ и пишутся в нижнем регистре.
2. Объявление переменных осуществляется по следующему шаблону: 
    
    ```cpp
    VAR_NAME_IN_UPPERCASE VALUE : TYPE;
    A (12 / 3 * 23 + 23) : float;
    ```
    
3. Объявление функций осуществляется по следующему шаблону:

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

4. Цикл for осуществляется по следующему шаблону:
    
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
    
5. Условный оператор осуществляется по следующему шаблону:
    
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

6. Вызов функций осуществялется по следующему шаблону:
    ```cpp
    CALL func_name_in_lowercase (PARAM_NAME_IN_UPPERCASE, ...);
    
    Пример:
    CALL print(A);

    Еще пример (с выражением):
    CALL print("this is string");
    ```

// перенести на отдельную страницу
5. ITMOVA-CORE. Стандартная библиотека языка ITMOVA. Содержит следующие функции:
    a. print - вывод содержимого функции. // добавить println
    b. min, max, abs - для float.
    c. concat, substr, like, length - для string.
    d. and, or, not - для bool.
    e. less, greater, equal - для всех типов
    f. sin, cos, log, random.
    
    ```cpp
    1. 
    2.
    ```