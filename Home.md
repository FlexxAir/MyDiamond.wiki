## Commands & Permissions:

* /mydiamond collect OR /mydiamond - Give diamonds to inventory

* /mydiamond give <player> <amount> Give diamonds to a player balance

* /mydiamond take <player> <amount> Remove diamonds from a player

* /mydiamond see <player> Check a player's diamond balance

* /mydiamond reload Reload the plugin configuration

* mydiamond.give

* mydiamond.reload

* mydiamond.see

* mydiamond.take

## Configuration (config.yml):

* language: ru_RU # Select language

* reminder-interval: 5 # Reminder interval (in minutes)

## How to Install?

1️⃣ Download MyDiamond.jar

2️⃣ Move the file to your server’s plugins folder

3️⃣ Restart the server

4️⃣ Configure config.yml and reload with /mydiamond reload

## Plug-in language change:

1️⃣Download [en_US.yml](https://github.com/FlexxAir/MyDiamond/blob/main/src/main/resources/lang/en_US.yml)

2️⃣Copy it to plugins/MyDiamonds/lang/en_US.yml 

3️⃣Change the language in config.yml language: ru_EN to language: en_US


----------------------------------------------------------------------------------------

## Building
#### Requirements
* Java 21 JDK or newer
* Git
#### Compiling from source
```sh
git clone https://github.com/FlexxAir/MyDiamond.git
cd MyDiamond/
./gradlew.bat ShadowJar
```

You can find the output jars in the `loader/build/libs` or `build/libs` directories.

## en_US.yml

``` yml
messages:
  command_usage: "&eIts use: /mydiamond <see|give|take|reload> [player] [quantity]"
  reload_success: "&aConfiguration and localization have been reloaded!"
  no_permission: "&cYou do not have the rights to execute this command!"
  console_player: "&cThis command can only be used by the player!"

  invalid_amount: "&cEnter a valid number greater than 0!"
  invalid_number: "&cError: enter the correct number!"

  diamonds_balance: "&aPlayer %player% %amount% diamonds"
  give_success: "&aYou gave %amount% diamonds to player %player%"
  take_success: "&aYou took %amount% diamonds from player %player%"

  reminder: "&eYou have diamonds! Use /mydiamond to check the balance!"
  diamond_received: "&aYou got diamonds!"
  no_diamonds: "&cYou don't have any diamonds!"
  collect_success: "&aYou got diamonds!"
update:
  available: "An update is available! Current version: %current%, new version: %latest%"
  download: "You can download it here: https://www.spigotmc.org/resources/%resource_id %"
  up_to_date: "You have the latest version installed!"
  error: "Update verification error: %error%"
```
## ru_RU.yml
``` yml
messages:
  command_usage: "&eИспользование: /mydiamond <see|give|take|reload> [игрок] [количество]"
  reload_success: "&aКонфигурация и локализация перезагружены!"
  no_permission: "&cУ вас нет прав на выполнение этой команды!"
  console_player: "&cЭту команду может использовать только игрок!"

  invalid_amount: "&cВведите корректное число больше 0!"
  invalid_number: "&cОшибка: укажите правильное число!"

  diamonds_balance: "&aУ игрока %player% %amount% алмазов"
  give_success: "&aВы выдали %amount% алмазов игроку %player%"
  take_success: "&aВы забрали %amount% алмазов у игрока %player%"

  reminder: "&eУ вас есть алмазы! Используйте /mydiamond, чтобы проверить баланс!"
  diamond_received: "&aВы получили алмазы!"
  no_diamonds: "&cУ вас нет алмазов!"
  collect_success: "&aВы получили алмазы!"
update:
  available: "Доступно обновление! Текущая версия: %current%, новая версия: %latest%"
  download: "Скачать можно здесь: https://www.spigotmc.org/resources/%resource_id%"
  up_to_date: "У вас установлена последняя версия!"
  error: "Ошибка проверки обновлений: %error%"
```