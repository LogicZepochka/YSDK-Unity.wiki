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
Для вызова рекламы используются две основные функции `YandexSDK.Ads.ShowAdv()` и `YandexSDK.Ads.ShowRewardedAdv`

### YandexSDK.Ads.ShowAdv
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

### YandexSDK.Ads.ShowRewardedAdv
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