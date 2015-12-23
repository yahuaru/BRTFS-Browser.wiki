### Цель

Разработка инструмента визуализации внктрненних структур BTRFS ( Отладчик btrfs)

### Будущие фичи:

* Визуализация размещения заданного файла
* Визуализация структуры дерева (блоки и экстенты) и связи между узлами (nodes)

### Links

  * http://domino.research.ibm.com/library/cyberdig.nsf/papers/6E1C5B6A1B6EDD9885257A38006B6130/$File/rj10501.pdf

### Зависимости:
python3
graphviz
pyparsing

(pip install graphviz, pip install pyparsing)

Запуск скрипта имеет тот же что запуск btrfs-debug-tree

python btrfs_graph.py "устройстово" "путь до файла"

###Пример 
python btrfs_graph.py /dev/sdb1 sample/sample.txt