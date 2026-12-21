# История обновлений — RSurvivalStoreFerrite

[Описание](./RSurvivalStoreFerrite.md) | **История обновлений**

## Что изменилось в 3.0.1
- Добавлены `using Oxide.Core;` и `using Oxide.Core.Libraries;` — после обновления сборок Carbon
  типы `Timer` и `RequestMethod` (пространство `Oxide.Core.Libraries`, сборка `Carbon.Oxide.dll`)
  перестали попадать в компиляцию без явных директив.
- Тип поля таймера heartbeat изменён с `Timer` на `Oxide.Plugins.Timer`: Carbon содержит два разных
  типа `Timer` — библиотечный `Oxide.Core.Libraries.Timer` (его метод `timer.Every()`) и обёртку
  `Oxide.Plugins.Timer` (экземпляр, который `timer.Every()` возвращает). Поле объявлено типом обёртки,
  у которой `Destroy()` вызывается без параметров; преобразование между типами невозможно (CS0029).
- Изменений в логике, конфиге, правах и командах нет.
