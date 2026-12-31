<p align="center"><img src="icon.png" width="128" alt=""></p>
<h1 align="center">Limits</h1>
<p align="center">Usage limits for Claude in your Mac's menu bar</p>
<p align="center"><a href="https://github.com/mikhail-yablakau/limits-releases/releases/latest/download/Limits.dmg"><b>Download · Скачать</b></a></p>
<p align="center"><img src="strip.png" width="298" alt="Limits strip in five states: blue, green, orange, red and black"></p>
<p align="center"><img src="views.png" width="298" alt="Limits as a block with all the details and as a gauge in the menu bar"></p>

## English

Limits shows how much of your weekly and 5-hour Claude limits you have used and when they reset. Every day opens
1/7 of the weekly limit, and the color tells how much of today's share is gone: blue means you are behind the plan,
green is fine, red means today's share is spent, black means you are eating into tomorrow. The number on the scale
counts down today's share from 100 to 0.

- three views, click to switch: a thin strip, a block with all the details, or just a gauge in the menu bar
- drag the strip anywhere, even onto the menu bar, pull its edge to change the width, hover for details
- 17 languages; any other one can be translated by your own Claude Code if you agree (uses a tiny part of your limit)
- signed and checked by Apple, updates in one click

**You need** macOS 14 or later and [Claude Code](https://code.claude.com/docs/en/setup), signed in with a subscription. If the numbers do not appear, update Claude Code first.

**To install,** open `Limits.dmg` and double-click the icon.

**To remove,** turn off “Backup data from the Claude Code terminal” in the menu if you turned it on, quit the app, move it to the Trash and delete the folder `~/Library/Application Support/ClaudeLimits`.

**Privacy.** Limits asks the Claude Code on your Mac for the numbers and never reads your sign-in data. The numbers come from the free
`/usage` command, so checking them does not use your limit. As a backup, the menu lets you also take them from Claude Code in
the terminal; this adds a status line to its settings. The app itself connects only to GitHub, to look for new versions. The log stays on your Mac.

Free to use, provided as is, without any warranty. The numbers may lag a few minutes behind the real ones.
This is an unofficial app. It is not made, endorsed or supported by Anthropic. Claude is a trademark of Anthropic.

## Русский

Limits показывает, сколько недельного и 5-часового лимита Claude уже израсходовано и когда он обновится. Каждый день
открывается 1/7 недельного лимита, а цвет говорит, сколько от сегодняшней доли потрачено: синий — вы отстаёте от
плана, зелёный — всё в порядке, красный — сегодняшняя доля закончилась, чёрный — вы тратите завтрашнюю. Число на шкале
показывает остаток дневной доли: от 100 до 0.

- три вида, щелчок переключает их: тонкая полоска, блок с подробностями или только спидометр в верхней панели
- полоску можно перетащить куда угодно, даже на верхнюю панель, и растянуть за край; наведите указатель, чтобы увидеть подробности
- 17 языков; на любой другой программу с вашего согласия переведёт ваш Claude Code (расход лимита крошечный)
- подпись и проверка Apple, обновление одной кнопкой

**Нужны** macOS 14 или новее и [Claude Code](https://code.claude.com/docs/en/setup), в котором выполнен вход с подпиской. Если цифры не появляются, сначала обновите Claude Code.

**Установка:** откройте `Limits.dmg` и дважды щёлкните по значку.

**Удаление:** если включали в меню «Запасные данные из терминала Claude Code», выключите, закройте программу, перенесите её в Корзину и удалите папку `~/Library/Application Support/ClaudeLimits`.

**Данные.** Limits спрашивает цифры у Claude Code на вашем Mac и не читает данные входа. Их даёт бесплатная
команда `/usage`, поэтому проверка не тратит лимит. Про запас в меню можно включить данные из Claude Code в терминале: программа
добавит в его настройки строку состояния. Сама программа обращается только к GitHub за новыми версиями. Журнал остаётся на вашем Mac.

Программа бесплатная и предоставляется как есть, без гарантий. Цифры могут отставать от настоящих на несколько минут.
Это неофициальная программа. Anthropic её не выпускает, не одобряет и не поддерживает. Claude — товарный знак Anthropic.
