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

# Лидерборды

Взаимодействие с лидербордами на платформе Яндекс.Игры происходит через объект **YandexLeaderboards**.
Он создается при инициализации _YandexSDK.Init()_, и обратиться к нему можно через поле _YandexSDK.Leaderboards_
Если YandexSDK не инициализирован - будет вызвано исключение.

### Получить информацию о таблице лидеров

**_YandexSDK.Leaderboards.RequestLeaderboards(string leaderboardkey, UnityAction<YandexLeaderboard> OnDataRecieved)_**
Запрашивает данные о таблице лидеров (локализованные названия, убывание или возрастание, числовой или временное значения)

Требует в качестве _leaderboardkey_ - название таблицы, указанное в консоли Яндекс.Игр. В OnDataRecieved - обработчик полученной информации от Яндекса.

### Установить значение в таблице лидеров для игрока

**_YandexSDK.Leaderboards.SetLeaderboardScore(string leaderboardkey,int value)_**
Устанавливает значение _value_ в таблицу лидеров с ключом _leaderboardkey_
**Требует авторизации пользователя в Яндекс.Игры**. Если пользователь не авторизирован - будет вызвано исключение.

### Получить позицию игрока в таблице лидеров

**_YandexSDK.Leaderboards.GetPlayerLeaderboardRating(string leaderboardKey, UnityAction<int, int, LeaderboardError> OnDataRecived)_**

### Получить таблицу игроков из таблицы лидеров

**_YandexSDK.Leaderboards.GetLeaderboardRating(string leaderboardKey, UnityAction<LeaderboardRating> OnDataRecived, bool includeUser = false, int quantityAround = 5, int quantityTop = 5)_**