# BT Controller for DIY · BT-пульт для самоделок

[Русский](#поддержка) · [English](#support) · [Политика конфиденциальности / Privacy Policy](PRIVACY.md)

## Поддержка

Приложение управляет самодельным роботом с iPhone по Bluetooth LE. У модуля должна быть доступная для записи BLE-характеристика. Подключение проверено с JDY‑33/31 по BLE. Варианты только с Bluetooth Classic SPP, включая HC‑05 и HC‑06, не поддерживаются.

1. Включите модуль и Bluetooth на iPhone. В приложении нажмите **Найти устройства**, выберите **Авто**, коснитесь имени модуля и дождитесь **Готово**. Если автоматический выбор не подошёл, выберите **Вручную** и укажите характеристику записи и режим по документации модуля.
2. Откройте **Коды кнопок**, выберите свой модуль и нажмите **Загрузить команды WASD + X → Заменить коды**. Стрелки отправляют `w` вперёд, `s` назад, `a` влево, `d` вправо. **СТОП** отправляет `x`. Скетч должен принимать эти байты без окончания строки.
3. Если скетч использует другие команды, выберите нужную кнопку, введите текст или HEX-байты и нажмите **Сохранить**. В режиме **Повтор при удержании** отпускание стрелки отправляет команду остановки.

[Задать вопрос или сообщить о проблеме в GitHub Issues](https://github.com/ramonaman/btcontroller-support/issues/new). Укажите модель модуля и версию приложения. Не включайте личные данные в публичное обращение.

## Support

Use the app to drive a DIY robot from an iPhone over Bluetooth LE. The module needs a writable BLE characteristic. BLE connectivity was tested with JDY‑33/31. Bluetooth Classic SPP-only devices, including the HC‑05 and HC‑06, are unsupported.

1. Turn on the module and Bluetooth on your iPhone. In the app, tap **Find devices**, select **Auto**, choose the module, and wait for **Ready**. If Auto cannot select the right settings, choose **Manual** and select the write characteristic and mode from your module's documentation.
2. Open **Button codes**, select the module, and tap **Load WASD + X commands → Replace codes**. The arrows send `w` forward, `s` reverse, `a` left, and `d` right. **STOP** sends `x`. Your sketch must accept these bytes with no line endings.
3. For other sketch commands, select a button, enter its text or hex bytes, and tap **Save**. In **Hold to repeat** mode, releasing a direction sends the stop command.

[Ask a question or report an issue on GitHub](https://github.com/ramonaman/btcontroller-support/issues/new). Include the module model and app version. Keep personal information out of public issues.
