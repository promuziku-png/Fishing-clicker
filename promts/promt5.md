# ЗАДАЧА: Добавление 5 новых растений в игру

Добавь огурец, помидор, грушу, арбуз и тыкву в существующую игру.

## 📁 НОВЫЕ АССЕТЫ

Сохрани изображения в `/assets/images/lowpoly/plants/`:
```
cucumber-ready.png   — огурец
tomato-ready.png     — помидор
pear-ready.png       — груша
watermelon-ready.png — арбуз (половинка)
pumpkin-ready.png    — тыква
```

## 🎨 CSS: УДАЛЕНИЕ БЕЛОГО ФОНА

Добавь ко всем новым изображениям:
```css
.plant-image {
  mix-blend-mode: multiply;
}
```

## 🌱 КОНФИГУРАЦИЯ РАСТЕНИЙ

Обнови объект `PLANTS_CONFIG` в `js/economy.js`:

```javascript
const PLANTS_CONFIG = {
  // Существующие
  carrot: {
    name: 'Морковь',
    growTime: 30,        // секунды
    waterCost: 2,
    yield: 3,
    sellPrice: 3,
    unlockLevel: 1,
    image: '/assets/images/lowpoly/plants/carrot-ready.png'
  },
  apple: {
    name: 'Яблоко',
    growTime: 120,
    waterCost: 10,
    yield: 10,
    sellPrice: 5,
    unlockLevel: 1,
    image: '/assets/images/lowpoly/plants/apple-tree-ready.png'
  },
  wheat: {
    name: 'Пшеница',
    growTime: 60,
    waterCost: 3,
    yield: 5,
    sellPrice: 2,
    unlockLevel: 1,
    image: '/assets/images/lowpoly/plants/wheat-ready.png'
  },
  
  // НОВЫЕ РАСТЕНИЯ
  cucumber: {
    name: 'Огурец',
    growTime: 60,        // 1 минута
    waterCost: 4,
    yield: 4,
    sellPrice: 4,
    unlockLevel: 3,
    seedCost: 15,        // цена семени в магазине
    image: '/assets/images/lowpoly/plants/cucumber-ready.png',
    emoji: '🥒'
  },
  tomato: {
    name: 'Помидор',
    growTime: 90,        // 1.5 минуты
    waterCost: 5,
    yield: 3,
    sellPrice: 6,
    unlockLevel: 5,
    seedCost: 25,
    image: '/assets/images/lowpoly/plants/tomato-ready.png',
    emoji: '🍅'
  },
  pear: {
    name: 'Груша',
    growTime: 240,       // 4 минуты
    waterCost: 12,
    yield: 6,
    sellPrice: 5,
    unlockLevel: 8,
    seedCost: 50,
    image: '/assets/images/lowpoly/plants/pear-ready.png',
    emoji: '🍐'
  },
  watermelon: {
    name: 'Арбуз',
    growTime: 480,       // 8 минут
    waterCost: 20,
    yield: 2,
    sellPrice: 25,
    unlockLevel: 12,
    seedCost: 100,
    image: '/assets/images/lowpoly/plants/watermelon-ready.png',
    emoji: '🍉'
  },
  pumpkin: {
    name: 'Тыква',
    growTime: 720,       // 12 минут
    waterCost: 30,
    yield: 1,
    sellPrice: 40,
    unlockLevel: 15,
    seedCost: 150,
    image: '/assets/images/lowpoly/plants/pumpkin-ready.png',
    emoji: '🎃'
  }
};
```

## 🛒 МАГАЗИН СЕМЯН

Добавь в магазин семян новые позиции. Обнови функцию рендера магазина:

```javascript
function renderSeedShop() {
  const shopContainer = document.getElementById('seed-shop');
  shopContainer.innerHTML = '';
  
  Object.entries(PLANTS_CONFIG).forEach(([key, plant]) => {
    const isLocked = gameState.playerLevel < plant.unlockLevel;
    
    const item = document.createElement('div');
    item.className = `seed-item ${isLocked ? 'locked' : ''}`;
    item.innerHTML = `
      <img src="${plant.image}" alt="${plant.name}" class="seed-icon">
      <div class="seed-info">
        <h3>${plant.emoji} ${plant.name}</h3>
        <p>Рост: ${formatTime(plant.growTime)}</p>
        <p>Вода: ${plant.waterCost}  | Урожай: ${plant.yield} шт</p>
        <p>Цена: ${plant.sellPrice} 🪙 за шт</p>
        ${isLocked ? `<p class="lock-text">🔒 Уровень ${plant.unlockLevel}</p>` : ''}
      </div>
      <button class="buy-seed-btn" 
              data-plant="${key}" 
              ${isLocked ? 'disabled' : ''}>
        ${plant.seedCost} 🪙
      </button>
    `;
    
    shopContainer.appendChild(item);
  });
}
```

## 🎨 CSS ДЛЯ МАГАЗИНА СЕМЯН

```css
.seed-shop {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 15px;
  padding: 20px;
  max-height: 70vh;
  overflow-y: auto;
}

.seed-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: rgba(255,255,255,0.95);
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.seed-item:hover:not(.locked) {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  border-color: #8BC34A;
}

.seed-item.locked {
  opacity: 0.6;
  filter: grayscale(0.7);
  cursor: not-allowed;
}

.seed-icon {
  width: 70px;
  height: 70px;
  object-fit: contain;
  mix-blend-mode: multiply;
  border-radius: 10px;
}

.seed-info {
  flex: 1;
}

.seed-info h3 {
  margin: 0 0 5px 0;
  font-size: 18px;
  color: #333;
}

.seed-info p {
  margin: 2px 0;
  font-size: 13px;
  color: #666;
}

.lock-text {
  color: #F44336 !important;
  font-weight: bold;
}

.buy-seed-btn {
  padding: 10px 18px;
  background: linear-gradient(135deg, #8BC34A, #7CB342);
  color: white;
  border: none;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.buy-seed-btn:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(139, 195, 74, 0.4);
}

.buy-seed-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}
```

##  СИСТЕМА УРОВНЕЙ ИГРОКА

Добавь систему уровней, если её ещё нет:

```javascript
// В gameState.js
const LEVEL_THRESHOLDS = [
  0,      // Уровень 1
  100,    // Уровень 2
  250,    // Уровень 3
  500,    // Уровень 4
  800,    // Уровень 5
  1200,   // Уровень 6
  1700,   // Уровень 7
  2300,   // Уровень 8
  3000,   // Уровень 9
  3800,   // Уровень 10
  4700,   // Уровень 11
  5700,   // Уровень 12
  6800,   // Уровень 13
  8000,   // Уровень 14
  9300    // Уровень 15
];

function calculateLevel(totalXP) {
  for (let i = LEVEL_THRESHOLDS.length - 1; i >= 0; i--) {
    if (totalXP >= LEVEL_THRESHOLDS[i]) {
      return i + 1;
    }
  }
  return 1;
}

function addXP(amount) {
  gameState.totalXP = (gameState.totalXP || 0) + amount;
  const newLevel = calculateLevel(gameState.totalXP);
  
  if (newLevel > gameState.playerLevel) {
    gameState.playerLevel = newLevel;
    showLevelUpNotification(newLevel);
    checkUnlocks(newLevel);
  }
  
  updateUI();
}

function showLevelUpNotification(level) {
  const notification = document.createElement('div');
  notification.className = 'level-up-notification';
  notification.innerHTML = `
    <div class="level-up-content">
      <h2>🎉 Новый уровень!</h2>
      <p>Вы достигли уровня ${level}</p>
      ${getUnlocksForLevel(level).map(u => `<p>🔓 Разблокировано: ${u}</p>`).join('')}
    </div>
  `;
  document.body.appendChild(notification);
  
  setTimeout(() => {
    notification.classList.add('show');
    setTimeout(() => {
      notification.classList.remove('show');
      setTimeout(() => notification.remove(), 500);
    }, 3000);
  }, 100);
}

function getUnlocksForLevel(level) {
  const unlocks = [];
  Object.entries(PLANTS_CONFIG).forEach(([key, plant]) => {
    if (plant.unlockLevel === level) {
      unlocks.push(`${plant.emoji} ${plant.name}`);
    }
  });
  return unlocks;
}
```

##  CSS ДЛЯ УВЕДОМЛЕНИЯ О НОВОМ УРОВНЕ

```css
.level-up-notification {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.8);
  background: linear-gradient(135deg, #FFD54F, #FFA726);
  padding: 30px 50px;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.3);
  z-index: 10000;
  opacity: 0;
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  text-align: center;
}

.level-up-notification.show {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1);
}

.level-up-content h2 {
  margin: 0 0 10px 0;
  font-size: 32px;
  color: #5D4037;
}

.level-up-content p {
  margin: 5px 0;
  font-size: 18px;
  color: #333;
}
```

## 🔄 ОБНОВЛЕНИЕ UI УРОВНЯ

Добавь индикатор уровня в шапку:

```html
<div class="level-indicator">
  <span class="level-icon">⭐</span>
  <span class="level-text">Уровень <span id="player-level">1</span></span>
  <div class="xp-bar">
    <div class="xp-fill" id="xp-fill"></div>
  </div>
  <span class="xp-text" id="xp-text">0/100 XP</span>
</div>
```

```css
.level-indicator {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255,255,255,0.9);
  padding: 8px 16px;
  border-radius: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.15);
}

.level-icon {
  font-size: 24px;
}

.level-text {
  font-weight: bold;
  color: #333;
}

.xp-bar {
  width: 100px;
  height: 8px;
  background: #E0E0E0;
  border-radius: 4px;
  overflow: hidden;
}

.xp-fill {
  height: 100%;
  background: linear-gradient(90deg, #FFD54F, #FFA726);
  transition: width 0.5s ease;
  border-radius: 4px;
}

.xp-text {
  font-size: 12px;
  color: #666;
}
```

## ✅ КРИТЕРИИ ГОТОВНОСТИ

1. Все 5 новых растений добавлены в конфигурацию
2. Магазин семян показывает новые растения
3. Заблокированные растения отображаются с иконкой замка
4. При достижении уровня — разблокировка новых растений
5. Уведомление о новом уровне показывается корректно
6. Индикатор уровня и XP отображается в шапке
7. Белый фон на изображениях удалён через mix-blend-mode
8. Баланс экономики соблюдён (нет слишком выгодных растений)
9. Прогресс сохраняется в localStorage
10. Нет ошибок в консоли

## 🚀 ПЛАН ВЫПОЛНЕНИЯ

**Шаг 1:** Сохрани новые изображения в папку plants.
**Шаг 2:** Обнови PLANTS_CONFIG в economy.js.
**Шаг 3:** Добавь систему уровней и XP.
**Шаг 4:** Обнови магазин семян с отображением блокировок.
**Шаг 5:** Добавь индикатор уровня в шапку.
**Шаг 6:** Добавь уведомления о новом уровне.
**Шаг 7:** Протестируй разблокировку растений.
**Шаг 8:** Проверь баланс экономики.

Начни с Шага 1. После каждого шага показывай результат.