### Цель

Разработка инструмента визуализации структуры размещения файлов в системе BTRFS
### Работа инструмента:
Существующий скрипт использует стандартный инструмент btrfs-debug-tree. Парсит его вывод и на основе полученных данных выводи граф.

### Links

  * http://domino.research.ibm.com/library/cyberdig.nsf/papers/6E1C5B6A1B6EDD9885257A38006B6130/$File/rj10501.pdf

### Зависимости:
python3
graphviz
pyparsing

(pip install graphviz, pip install pyparsing)

Запуск скрипта:

python btrfs_graph.py "устройстово" "путь до файла"

###Пример 
python btrfs_graph.py /dev/sdb1 sample/sample.txt