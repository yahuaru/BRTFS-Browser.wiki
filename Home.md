### Цель

Разработка инструмента визуализации структуры размещения файлов в системе BTRFS
### Работа инструмента:
Существующий скрипт использует стандартный инструмент btrfs-debug-tree. Парсит его вывод и на основе полученных данных выводи граф.

### Links

  * http://domino.research.ibm.com/library/cyberdig.nsf/papers/6E1C5B6A1B6EDD9885257A38006B6130/$File/rj10501.pdf

***

### Зависимости:
Python 2.7.11 (включен в Ubuntu)  
Tkinter (включен в python 2.7.11)  
graphviz  
pyparsing  

### Установка требуемых библиотек:
    sudo apt-get install pip  
    pip install graphviz  
    pip install pyparsing  

Или  

    sudo apt-get install graphviz
    sudo apt-get install python-pyparsing

### Запуск скрипта:
Запуск консольной командой

    python btrfs_graph.py

Или же запуском bash-скрипта launch.sh (даблклик) В этом случае требуется установка gksu

    sudo apt-get install gksu

В обоих случаях запрашиваются root права для выполнения btrfs-debug-tree.
### Работа с приложением
GUI требует от пользователя ввода  
+ диска с BTRFS  
+ пути к файлу  

Не обязательный ввод:
+ путь выходных файлов - при отсутствии файлы будут созданы в том каталоге где находится исполняемый файл
+ имена выходных файлов - при отсутствии, файлам будут присвоены имена btrfs-graph.gv.dot.*
+ выбор типов выходных файлов - при отсутствии отмеченных типов, будет создан один файл btrfs-graph.gv.dot

####Пример вызова
![](http://s28.postimg.org/56kidc4d9/2015_12_24_07_41_18.png)
![](http://s3.postimg.org/ntvvmcyb7/2015_12_24_06_27_18.png)

####Результат выполнения

http://s13.postimg.org/h7n52sqme/fire_gv_dot_gv_dot.jpg   
http://s2.postimg.org/wvbj6w8a0/out_gv_dot_gv_dot.jpg