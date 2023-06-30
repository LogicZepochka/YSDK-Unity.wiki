# Инициализация #

### YandexSDK.Init
Инициализирует YandexSDK.
После завершения инициализации будет вызвано событие `OnYSDKInit` и `OnPlayerUpdated`

Пример:

    private void Start()
    {
        YandexSDK.OnYSDKInit.AddListener(OnInit);
        YandexSDK.Init();
    }

# Реклама #
Для вызова рекламы используются две основные функции `YandexSDK.Ads.ShowAdv()` и `YandexSDK.Ads.ShowRewardedAdv()`

### ShowAdv
_Принимает_: ничего или функцию для обработки результата отображения рекламы
_Событие_: `YandexSDK.Ads.OnAdvertShown`
Пример использования: 

    public void ShowAdvert()
    {
        YandexSDK.Ads.ShowAdv(OnAdvShown);
    }


    private void OnAdvShown(AdvResult res)
    {
        if(res == AdvResult.Error)
        {
            Debug.LogError("Advert error")
        }
    }

### ShowRewardedAdv
_Принимает_: ничего или функцию для обработки результата отображения рекламы
_Событие_: `YandexSDK.Ads.OnRewardedAdvertShown`
Пример использования: 

    public void ShowRewardedAdvert()
    {
        YandexSDK.Ads.ShowRewardedAdv(OnRewAdvShown);
    }

    private void OnRewAdvShown(RewardedAdvResult result)
    {
        if(result == RewardedAdvResult.Rewarded)
        {
            Player.AddMoney(300);
        }
    }

# Компоненты
## YandexSDKComponent
Создаётся автоматически во время инициализации YandexSDK в специальном объекте.
Выполняет функцию для связи JSLIB и YandexSDK.

## AvatarLoader
Помещается на элемент UI Image. Позволяет загружать пользовательский аватар.

**Требует**: Image
**Функции:**

`Load(string imageURL)` - загружает изображение по URL ссылке

Пример взаимодействия:

    private void OnPlayerUpdated(YandexPlayer player)
    {
        Debug.Log("PlayerUpdate launch");
        if (player.IsAutorized)
        {
            PlayerAvatar.Load(player.GetPlayerPhoto.GetSmallPhoto);
        }

        PlayerName.text = player.GetName;
        Debug.Log("PlayerUpdate Finished");
    }