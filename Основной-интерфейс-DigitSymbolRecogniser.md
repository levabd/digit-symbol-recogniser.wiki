DigitSymbolRecogniser служит для распознавания, обучения и демонстрации группового распознавания изображений

digits.bin должно быть в каталоге с DigitSymbolRecogniser.exe

![DSR1.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR1.PNG)

Интерфейс программы DigitSymbolRecogniser

**Горячие клавиши на клавиатуре:**

* Enter - обновить отображение
* Insert - обучить по введенным значениям
* -> (стрелка вправо) - следующее изображение
* <- (стрелка влево) - предыдущее изображение

### Загрузка изображений для обучения

![DSR2.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR2.PNG)

1. Кнопка "Open Image... "
2. В открывшемся окне вибираем изображение, жмем "Открыть"

### Обучение тестовой выборки

![DSR3.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR3.PNG)

В самом интерфейсе видим шаги алгоритма распознавания

1. Вводим цифру в ячейку в которой "*"
2. Обучаем кнопкой "Train ACF recogniser" или кнопкой на клавиатуре Insert 
3. Обновляем отображение изображения либо кнопкой "Refresh" или кнопкой на клавиатуре Enter
4. Переходим к следующему изщбражению либо кнопкой "Next &#9658;" или кнопкой на клавиатуре "->"

Если на одном изображении 2 одинаковые цифры, то обучаем по очереди, сначала одну, потом другую.

![DSR4.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR4.PNG)

### Корректировка из серии 6890
Если распознало неправильно из серии "6890", но в красном прямоугольнике правильная цифра, то 

1. В пограмме  DigitSymbolRecogniser смотрим на номер Template Index, который необходимо скоректировать.
2. Открываем TemplatesViewer
3. Открываем digits.bin
4. Находим Template Index, который необходимо скоректировать.
5. Корректируем темлейт на 6890
6. Сохраняем кнопкой "Save templates"
7. Перезаписываем существующий  digits.bin

Пример: Неправильно распознало 4 цифру "6", но красном прямоугольнике значение "6".

Было

![DSR5.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR5.PNG)

После корректировки "6890"

![DSR6.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR6.PNG)

**!Важно**

Корректировку digits.bin  не нужно производить, если в красном прямоугольнике неправильно распознало цифру.

Пример: Неправильно распознало 5 цифру "9", в красном прямоугольнике значение "8"

![DSR7.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR7.PNG)

### Проверка правильности и демонстрация обучения

1. Кнопкой "Select" загружаем teached.csv файл.
2. Вводим значение n (количество изображений для проверки/сравнения обученых и реальных значений)
3. Кнопкой "Test first n" запускаем на проверку

Результатом проверки будет перечень изображений неправильно обученых либо их отсутствие.

![DSR8.PNG](https://github.com/levabd/digit-symbol-recogniser/blob/master/resources/wiki/DSR8.PNG)

### Коэффициенты
После смены значений в DigitCaptchaRecogniser.exe.config необходимо перезапускать программу DigitSymbolRecogniser.

 Для обучающей выборки были использованы следуюшие коэффициенты в DigitCaptchaRecogniser.exe.config

* MaxAngleForSeven == 0,0514
* MinICF == 0,85
* MaxACFNormaDeviation0 == 2
* MaxACFNormaDeviation1 == 2
* MaxACFNormaDeviation2 == 2
* MaxACFNormaDeviation3 == 2
* MaxACFNormaDeviation4 == 2
* MaxACFNormaDeviation5 == 2
* MaxACFNormaDeviation6 == 2
* MaxACFNormaDeviation7 == 2
* MaxACFNormaDeviation8 == 2
* MaxACFNormaDeviation9 == 2

Для тестовой более лояльные коэффициенты в DigitCaptchaRecogniser.exe.config

* MaxAngleForSeven == 0,0514
* MinICF == 0,76
* MaxACFNormaDeviation0 == 5
* MaxACFNormaDeviation1 == 10
* MaxACFNormaDeviation2 == 10
* MaxACFNormaDeviation3 == 10
* MaxACFNormaDeviation4 == 10
* MaxACFNormaDeviation5 == 8
* MaxACFNormaDeviation6 == 8
* MaxACFNormaDeviation7 == 10
* MaxACFNormaDeviation8 == 5
* MaxACFNormaDeviation9 == 5

Если необходимо жостко обучий цифру, то меняем MaxAngleForSeven == 0 (добиваясь чтобы распознало как "*")  обучаем на правильное значение.
