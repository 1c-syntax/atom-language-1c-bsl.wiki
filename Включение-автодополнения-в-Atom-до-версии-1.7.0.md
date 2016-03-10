В текущем (1.5 и 1.6) релизе Atom автодополнение по кириллическим символам "из коробки" не работает.

Для работы автодополнения нужно открыть консоль и выполнить команды (вариант для windows):
* `cd %userprofile%\.atom\packages`
* `git clone https://github.com/atom/autocomplete-plus.git`
* `cd autocomplete-plus`
* `apm install`

Далее, нужно открыть Atom, перейти в настройки пакета autocomplete-plus и поставить галочку напротив пункта "Enable extended unicode support"

После выхода Atom 1.7 данный каталог необходимо будет удалить.