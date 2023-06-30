# Инициализация #

Дли инициализации YSDK-Unity вызовите в скрипте `YandexSDK.Init();`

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
`public void ShowAdvert()
    {
        YandexSDK.Ads.ShowAdv(OnAdvShown);
    }


    private void OnAdvShown(AdvResult res)
    {
        if(res == AdvResult.Error)
        {
            Debug.LogError("Advert error")
        }
    }`