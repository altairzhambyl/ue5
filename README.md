# UE5_final

Учебный/игровой 3D-платформер от третьего лица на **Unreal Engine 5.7** (Blueprint-проект с поддержкой Enhanced Input, платформинг-механик, коллекционных предметов, препятствий и босса).

---

## Основные характеристики

| Параметр | Значение |
|---|---|
| **Движок** | Unreal Engine 5.7 |
| **Тип проекта** | Blueprint (без C++ модулей) |
| **Стартовая карта** | `/Game/ThirdPerson/Lvl_ThirdPerson` |
| **GameMode по умолчанию** | `BP_ThirdPersonGameMode` |
| **GameInstance** | `BP_RagDoll` |
| **Система ввода** | Enhanced Input (`EnhancedPlayerInput`) |
| **Рендеринг** | Lumen (включая Hardware Ray Tracing), Nanite, Virtual Shadow Maps, Virtual Textures |
| **Плагины** | `ModelingToolsEditorMode`, `GameplayStateTree` |

---

## Состав проекта

### Карты (`Content/`)
- `Content/LVL_MainMenu.umap` — главное меню
- `Content/lvl2.umap` — уровень 2
- `Content/ThirdPerson/Lvl_ThirdPerson.umap` — основная/стартовая карта
- `Content/ThirdPerson/lvl-menu.umap`, `lvl-reward.umap`, `lvl-credits.umap`, `lvl2.umap` — дополнительные сцены и экраны
- `Content/Variant_Platforming/Lvl_Platforming.umap` — вариант уровня для платформинга

### Ключевые Blueprint-классы и механики (`Content/`)
- **Персонаж и управление:** `BP_ThirdPersonCharacter`, `BP_PlatformingCharacter`, `BP_ThirdPersonPlayerController`, `BP_PlatformingPlayerController`, `BP_SplineCamera`, `BP_RagDoll`
- **Геймплейные объекты и бонусы:** `BP_Checkpoint`, `BP_Hazard`, `BP_Sticky`, `BP_Coin`, `BP_Collectible`, `BP_CollectibleSpawner`, `BP_ExtraLife`, `BP_PowerJump`, `BP_Speed`, `E_CollectibleType`
- **Босс и финиш:** `Boss/BP_Boss`, `Boss/E_BossState`, `Reward/BP_VictoryPortal`
- **Интерфейс (UMG):** `WBP_MainMenu`, `WBP_HUD`, `WBP_Victory`, `WBP_GameOver`
- **Ввод (Enhanced Input):** `IA_Move`, `IA_Look`, `IA_MouseLook`, `IA_Jump`, `IA_Dash`, а также контексты `IMC_Default`, `IMC_MouseLook`, `IMC_Platforming`

### Базовые ассеты шаблона (`Content/`)
- `Characters/`, `LevelPrototyping/` — стандартные персонажи и меши прототипирования шаблона Unreal Engine

### Внешние паки (не включены в репозиторий)
В соответствии с лицензией **Fab Standard License / UE Marketplace EULA** сторонние ассеты исключены из публичного репозитория (через `.gitignore`). Для полного отображения окружения на картах установите их отдельно через **Fab** в папку `Content/`:
- `Fab/` (включая `Megascans` и 3D-сканы/модели храмов и статуй)
- `JayantChakradhariAssets_Free_Stylized_Lava_Rock/`
- `LavaMat/`
- `Magma_Material/`
- `Marble_Materials_4K/`
- `NeonParallax/`
- `RockEnv_Pack/`
- `SciFi_Props/`

---

## Структура репозитория

```text
UE5_final/
├── Config/                  # Конфигурация движка, игры, редактора и ввода (.ini)
├── Content/                 # Карты, Blueprints, виджеты UI, материалы и ассеты
├── .gitattributes           # Правила Git LFS для бинарных файлов (.uasset, .umap, .TGA и др.)
├── .gitignore               # Исключения для DerivedDataCache, Intermediate, Saved, Binaries и IDE
├── README.md                # Документация проекта
└── UE5_final.uproject       # Дескриптор проекта Unreal Engine 5.7
```

---

## Требования и запуск

1. Установите **Unreal Engine 5.7** через Epic Games Launcher.
2. Установите **[Git LFS](https://git-lfs.com/)** (все `.uasset`, `.umap` и текстуры хранятся в LFS).
3. Клонируйте репозиторий и подтяните LFS-файлы:
   ```bash
   git lfs install
   git clone https://github.com/altairzhambyl/ue5.git
   cd ue5
   git lfs pull
   ```
4. При необходимости добавьте внешние паки окружения из **Fab** в `Content/` (см. список выше).
5. Откройте `UE5_final.uproject` в Unreal Editor 5.7 и нажмите **Play (PIE)** для запуска.

---

## Примечания по Git и лицензиям

- Каталоги `Saved/`, `Intermediate/`, `DerivedDataCache/`, `Binaries/` и `Build/` исключены через `.gitignore` и автоматически пересоздаются движком при открытии проекта.
- Сторонние ассеты из Fab / Marketplace / Megascans также исключены через `.gitignore`, чтобы не нарушать условия их распространения.
- Бинарные ассеты проекта и шаблона отслеживаются через Git LFS согласно `.gitattributes`.
- Контент из стандартных шаблонов Unreal Engine (`Characters/`, `LevelPrototyping/`, `ThirdPerson/`, `Variant_Platforming/`) регулируется лицензией **Unreal Engine EULA**.
