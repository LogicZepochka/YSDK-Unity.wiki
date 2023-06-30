# Основной класс #

Для взаимодействия с YandexSDK используется `YandexSDK.Current`. Через него далее происходит работа с другими компонентами SDK.

# Компоненты SDK #

* `YandexSDK.Current.Ads` - Работа с рекламой
* `YandexSDK.Current.Leaderboards` - Работа с лидербордами
* `YandexSDK.Current.Player` - Работа с данными игрока яндекса

# Использование
Главным классом для работы с SDK Яндекс.Игр является __YandexSDK__
## Игрок ##
Перед получением данных игрока необходимо выполнить его инициализацию
```
YandexSDK.Current.SetupPlayer();
```
Игра выполнит запрос данных об игроке. Если он не был авторизирован, сервис Яндекс.Игры попросит его это сделать.
После получения завершения, получить данные игрока можно свойством
```
YandexSDK.Current.Player
```

## Работа с рекламой ##

За показ рекламы в игре отвечает класс __YandexAds__.

### Полноэкранный блок рекламы ###

> Полноэкранный блок рекламы — блоки с рекламой, которые полностью закрывают фон приложения и показываются между запросом какой-то информации пользователем (например, при переходе на следующий уровень игры) и ее получением.
>
Вызов полноэкранного блока
```
YandexSDK.Current.Ads.ShowClassicAd();
```
### Видеореклама с вознаграждением ###

> Видео с вознаграждением — блоки с видеорекламой, которые используются для монетизации игр. За просмотр видеоролика пользователь получает награду или внутриигровую валюту.
>
Вызов Видеореклама с вознаграждением
```
YandexSDK.Current.Ads.ShowRewardedAd();
```

### Работа с Sticky-баннером ###
> Sticky-баннер - блок с рекламой, который показывается во время игры.
>
По умолчанию sticky-баннер появляется при запуске игры и отображается всю сессию.
Для управления баннером используются `YandexSDK.Current.Ads.ShowStickyBanner()` и `YandexSDK.Current.Ads.HideStickyBanner()`

## Обработка рекламных событий ##
### Обработка полноэкранного блока рекламы ### 
__YandexAds.OnAdvertShown__ - отвечает за события показа рекламы.
Возвращает перечисление __AdResult__

Пример использования:
```
public void ShowAd()
{
    YandexSDK.Current.Ads.ShowClassicAd(OnAdvertShown); // Просим Яндекс показать рекламу, указав обработчик
}   

// Обработчик события
public void OnAdvertShown(AdResult result)
{
        switch(result)
        {
            case AdResult.OK: // Реклама была показана без ошибок
                {
                    ...
                    break;
                }
            case AdResult.Error: // Во время показа возникла ошибка
                {
                    ...
                    break;
                }
            case AdResult.Offline: // Игрок в офлайне
                {
                    ...
                    break;
                }
        }
}
```

### Обработка видеорекламы с вознаграждением ###
__YandexAds.OnRewardAdvertShown__ - отвечает за события показа рекламы.
Возвращает перечисление __RewardedAdResult__

Пример использования:
```
public void ShowRewardedAd()
{
        YandexSDK.Current.Ads.ShowRewardedAd(OnRewardedAdvertShown); // Просим Яндекс показать рекламу и указываем обработчик
}
    
public void OnRewardedAdvertShown(RewardedAdResult result)
{
        switch (result)
        {
            case RewardedAdResult.Rewarded: // Пользователь досмотрел до конца
                {
                    ...
                    break;
                }
            case RewardedAdResult.Error: // Возникла ошибка при показе
                {
                    ...
                    break;
                }
            case RewardedAdResult.Closed: // Пользователь закрыл видеорекламу
                {
                    ...
                    break;
                }
        }
}
```
### Получение статуса Sticky-баннера ###
Для проверки возможности показа или текущего состояния, используется
`YandexSDK.Current.Ads.GetStickyBannerStatus(UnityAction<StickyBannerStatus> callback)`
Пример:
```
public void ToggleStickyBanner()
{
        YandexSDK.Current.Ads.GetStickyBannerStatus(StickyBannerResult);
}

private void StickyBannerResult(StickyBannerStatus status)
{
        switch (status)
        {
            case StickyBannerStatus.AdvIsNotConnected:
                {
                    Debug.LogError("StickyBanner is not enabled!");
                    break;
                }
            case StickyBannerStatus.NotShowing:
                {
                    YandexSDK.Current.Ads.ShowStickyBanner();
                    break;
                }
            case StickyBannerStatus.Showing:
                {
                    YandexSDK.Current.Ads.HideStickyBanner();
                    break;
                }
            case StickyBannerStatus.Unknown:
            default:
                {
                    Debug.LogError("Unknown error detected");
                    break;
                }
        }
}
```

# Получение данных об устройстве #
Получить текущее устройство:
```
YandexSDK.Current.Device
```

# Рейтинг #
Для запроса оценки у игрока:
```
YandexSDK.Current.RateGame()
```
После этого вызова, игроку отобразится окно оценки игрока.
После оценки, будет вызвано событие _OnRated_ c результатом:
- _NoAuth_ - игрок не был авторизирован
- _GameAlreadyRated_ - игрок уже оставлял оценку
- _ReviewAlreadyRequested_ - запрос уже открыт
- _ReviewWasRequested_ - игрока уже спрашивали
- _PlayerRejected_ - игрок отказался оценивать игру
- _PlayerRated_ - игрок поставил оценку
- _Unknown_ - ошибка


# События #
___YandexSDK___
* _OnPlayerDataChanged_ - данные игрока обновлены
* _OnRated_ - Получены данные о результате запроса оценить игру

__YandexAds__
* _OnAdvertShown_ - показ рекламы завершен
* _OnRewardAdvertShown_ - показ видеорекламы с наградой завершен

__YandexLeaderboard__
* _OnLeaderboardDescriptionReceived_ - получено описание таблицы лидеров
* _OnLeaderboardAvailableReceived_ - получен ответ о возможности записи данных в таблицу лидеров
* _OnLeaderboardRatingReceived_ - получены данные о рейтинге игрока
* _OnLeaderboardDataReceived_ - получены данные о таблице лидеров


