# ЗАДАЧА: Обновление системы уровней с замедленной прогрессией

Измени баланс XP и стартовые условия: на 1 уровне только 1 растение и 1 грядка.

##  НОВЫЙ БАЛАНС XP

### Формула: `XP_для_уровня = 150 * (level ^ 2)`

| Уровень | Нужно XP | Всего XP | Что разблокируется |
|---------|----------|----------|---------------------|
| 1 | 0 | 0 |  Морковь, 1 грядка |
| 2 | 150 | 150 | +1 грядка (всего 2) |
| 3 | 600 | 750 | 🌾 Пшеница, +1 грядка (всего 3) |
| 4 | 1350 | 2100 | Апгрейд "Тара +10" |
| 5 | 2400 | 4500 | 🍎 Яблоко, +1 грядка (всего 4) |
| 6 | 3750 | 8250 | Апгрейд "Авто-полив I" |
| 7 | 5400 | 13650 | 🥒 Огурец, +1 грядка (всего 5) |
| 8 | 7350 | 21000 | Апгрейд "Удобрение" |
| 9 | 9600 | 30600 | 🍅 Помидор, +1 грядка (всего 6) |
| 10 | 12150 | 42750 | Апгрейд "Насос II" |
| 11 | 15000 | 57750 | 🍐 Груша, +1 грядка (всего 7) |
| 12 | 18150 | 75900 | Апгрейд "Авто-полив II" |
| 13 | 21600 | 97500 | 🍉 Арбуз, +1 грядка (всего 8) |
| 14 | 25350 | 122850 | 🎃 Тыква, +1 грядка (всего 9) |
| 15 | 29400 | 152250 | Легендарные растения + Престиж |

**Итого для максимума: ~152,250 XP**

При среднем темпе (~150 XP/мин) = **~17 часов активной игры до максимума**.

## 🌱 СТАРТОВЫЕ УСЛОВИЯ

### Начальное состояние игрока:

```javascript
const DEFAULT_STATE = {
  coins: 0,
  water: 0,
  totalWater: 0,
  totalXP: 0,
  playerLevel: 1,
  plots: [
    { id: 0, plantType: null, stage: 0, plantedAt: null },
    // Остальные 8 грядок заблокированы
  ],
  unlockedPlots: 1, // Только 1 грядка доступна
  inventory: {},
  upgrades: {
    pump: 1,
    barrel: 10,
    fertilizer: 0,
    autopump: 0
  }
};
```

## 🔓 ОБНОВЛЁННАЯ СИСТЕМА РАЗБЛОКИРОВОК

```javascript
const UNLOCKS_CONFIG = {
  // Растения
  plants: {
    carrot: { level: 1, name: 'Морковь', emoji: '🥕' },
    wheat: { level: 3, name: 'Пшеница', emoji: '' },
    apple: { level: 5, name: 'Яблоко', emoji: '' },
    cucumber: { level: 7, name: 'Огурец', emoji: '🥒' },
    tomato: { level: 9, name: 'Помидор', emoji: '🍅' },
    pear: { level: 11, name: 'Груша', emoji: '🍐' },
    watermelon: { level: 13, name: 'Арбуз', emoji: '🍉' },
    pumpkin: { level: 14, name: 'Тыква', emoji: '' }
  },
  
  // Грядки
  plots: {
    2: { level: 2, name: '2-я грядка' },
    3: { level: 3, name: '3-я грядка' },
    4: { level: 5, name: '4-я грядка' },
    5: { level: 7, name: '5-я грядка' },
    6: { level: 9, name: '6-я грядка' },
    7: { level: 11, name: '7-я грядка' },
    8: { level: 13, name: '8-я грядка' },
    9: { level: 14, name: '9-я грядка' }
  },
  
  // Улучшения
  upgrades: {
    barrel: { level: 4, name: 'Тара +10', emoji: '🛢️' },
    autopump_1: { level: 6, name: 'Авто-полив I', emoji: '💧' },
    fertilizer: { level: 8, name: 'Удобрение', emoji: '🧪' },
    pump_2: { level: 10, name: 'Насос II', emoji: '⚙️' },
    autopump_2: { level: 12, name: 'Авто-полив II', emoji: '💦' }
  }
};
```

##  ВИЗУАЛИЗАЦИЯ ЗАБЛОКИРОВАННЫХ ГРЯДОК

### HTML структура грядки:

```html
<div class="plot ${plot.id < gameState.unlockedPlots ? '' : 'locked'}" 
     data-plot-id="${plot.id}">
  ${plot.id < gameState.unlockedPlots ? `
    <img src="/assets/images/lowpoly/objects/plot-empty.png" class="plot-image">
    <img src="" class="plant-image" style="display: none;">
  ` : `
    <div class="plot-locked-overlay">
      <div class="lock-icon">🔒</div>
      <div class="unlock-requirement">
        Уровень ${getPlotUnlockLevel(plot.id)}
      </div>
    </div>
  `}
</div>
```

### CSS для заблокированных грядок:

```css
.plot.locked {
  position: relative;
  cursor: not-allowed;
  opacity: 0.6;
}

.plot.locked .plot-image {
  filter: grayscale(1) brightness(0.5);
}

.plot-locked-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  z-index: 10;
}

.lock-icon {
  font-size: 40px;
  margin-bottom: 5px;
  animation: lockPulse 2s infinite;
}

@keyframes lockPulse {
  0%, 100% { transform: scale(1); opacity: 0.8; }
  50% { transform: scale(1.1); opacity: 1; }
}

.unlock-requirement {
  font-size: 12px;
  color: white;
  font-weight: bold;
  text-shadow: 0 2px 4px rgba(0,0,0,0.5);
  background: rgba(0,0,0,0.7);
  padding: 4px 8px;
  border-radius: 10px;
}

/* При наведении на заблокированную грядку */
.plot.locked:hover .plot-locked-overlay {
  background: rgba(0, 0, 0, 0.7);
}

.plot.locked:hover .lock-icon {
  animation: lockShake 0.5s ease;
}

@keyframes lockShake {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(-10deg); }
  75% { transform: rotate(10deg); }
}
```

## 🔄 ФУНКЦИЯ РАЗБЛОКИРОВКИ ГРЯДОК

```javascript
function unlockPlot(plotId) {
  if (plotId >= gameState.unlockedPlots) {
    gameState.unlockedPlots = plotId + 1;
    
    // Визуальный эффект разблокировки
    const plot = document.querySelector(`[data-plot-id="${plotId}"]`);
    plot.classList.remove('locked');
    plot.classList.add('unlocking');
    
    // Анимация
    setTimeout(() => {
      plot.classList.remove('unlocking');
      plot.innerHTML = `
        <img src="/assets/images/lowpoly/objects/plot-empty.png" class="plot-image">
        <img src="" class="plant-image" style="display: none;">
      `;
    }, 1000);
    
    // Звук
    playSound('unlock');
    
    saveGame();
  }
}

function getPlotUnlockLevel(plotId) {
  const unlockData = UNLOCKS_CONFIG.plots[plotId + 1];
  return unlockData ? unlockData.level : 999;
}
```

### CSS для анимации разблокировки:

```css
.plot.unlocking {
  animation: plotUnlock 1s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

@keyframes plotUnlock {
  0% {
    transform: scale(0.8) rotate(-5deg);
    filter: brightness(0.5);
  }
  50% {
    transform: scale(1.1) rotate(2deg);
    filter: brightness(1.5);
  }
  100% {
    transform: scale(1) rotate(0);
    filter: brightness(1);
  }
}
```

## 🎯 ОБНОВЛЁННАЯ ФУНКЦИЯ ПРОВЕРКИ РАЗБЛОКИРОВОК

```javascript
function checkUnlocks(newLevel) {
  const unlocked = [];
  
  // Проверяем растения
  Object.entries(UNLOCKS_CONFIG.plants).forEach(([key, data]) => {
    if (data.level === newLevel) {
      unlocked.push({ type: 'plant', key, ...data });
    }
  });
  
  // Проверяем грядки
  Object.entries(UNLOCKS_CONFIG.plots).forEach(([plotNum, data]) => {
    if (data.level === newLevel) {
      const plotId = parseInt(plotNum) - 1;
      unlocked.push({ type: 'plot', plotId, ...data });
    }
  });
  
  // Проверяем улучшения
  Object.entries(UNLOCKS_CONFIG.upgrades).forEach(([key, data]) => {
    if (data.level === newLevel) {
      unlocked.push({ type: 'upgrade', key, ...data });
    }
  });
  
  return unlocked;
}

function applyUnlocks(unlocks) {
  unlocks.forEach(unlock => {
    if (unlock.type === 'plot') {
      unlockPlot(unlock.plotId);
    }
    // Растения и улучшения просто отображаются в магазинах
  });
}
```

## 🛒 ОБНОВЛЁННЫЙ МАГАЗИН СЕМЯН

```javascript
function updateSeedShop() {
  const shopContainer = document.getElementById('seed-shop');
  shopContainer.innerHTML = '';
  
  Object.entries(PLANTS_CONFIG).forEach(([key, plant]) => {
    const unlockData = UNLOCKS_CONFIG.plants[key];
    const isLocked = !unlockData || gameState.playerLevel < unlockData.level;
    
    const item = document.createElement('div');
    item.className = `seed-item ${isLocked ? 'locked' : ''}`;
    
    item.innerHTML = `
      <img src="${plant.stages[3]}" alt="${plant.name}" class="seed-icon">
      <div class="seed-info">
        <h3>${plant.emoji} ${plant.name}</h3>
        <p>Вода: ${plant.waterPerStage.join(' + ')} 💧</p>
        <p>Урожай: ${plant.yield} шт × ${plant.sellPrice} 🪙</p>
        ${isLocked ? `
          <p class="lock-text">🔒 Уровень ${unlockData.level}</p>
        ` : ''}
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

##  ОБНОВЛЁННАЯ МОДАЛКА LEVEL UP

```javascript
function showLevelUpModal(newLevel, unlocks) {
  const modal = document.createElement('div');
  modal.className = 'level-up-modal';
  
  const unlocksHTML = unlocks.map((unlock, index) => {
    let icon = '';
    let name = '';
    
    if (unlock.type === 'plant') {
      icon = unlock.emoji;
      name = unlock.name;
    } else if (unlock.type === 'plot') {
      icon = '';
      name = `Новая грядка (${unlock.plotId + 1})`;
    } else if (unlock.type === 'upgrade') {
      icon = unlock.emoji;
      name = unlock.name;
    }
    
    return `
      <div class="unlock-item" style="animation-delay: ${index * 0.15}s">
        ${icon} ${name}
      </div>
    `;
  }).join('');
  
  modal.innerHTML = `
    <div class="level-up-content">
      <div class="level-up-title">🎉 Новый уровень!</div>
      <div class="level-up-number">${newLevel}</div>
      ${unlocks.length > 0 ? `
        <div class="unlocks-list">
          <div style="font-size: 16px; margin-bottom: 10px; color: #5D4037;">
            Разблокировано:
          </div>
          ${unlocksHTML}
        </div>
      ` : ''}
      <button class="level-up-btn" onclick="this.closest('.level-up-modal').remove()">
        Отлично!
      </button>
    </div>
  `;
  
  document.body.appendChild(modal);
  
  playSound('level-up');
  createConfetti();
  
  // Применяем разблокировки
  applyUnlocks(unlocks);
}
```

## 🎮 ОБНОВЛЕНИЕ UI ГРЯДОК

```javascript
function renderPlots() {
  const farmGrid = document.getElementById('farm-grid');
  farmGrid.innerHTML = '';
  
  for (let i = 0; i < 9; i++) {
    const plot = gameState.plots[i];
    const isUnlocked = i < gameState.unlockedPlots;
    
    const plotElement = document.createElement('div');
    plotElement.className = `plot ${isUnlocked ? '' : 'locked'}`;
    plotElement.dataset.plotId = i;
    
    if (isUnlocked) {
      plotElement.innerHTML = `
        <img src="/assets/images/lowpoly/objects/plot-empty.png" class="plot-image">
        <img src="" class="plant-image" style="display: none;">
      `;
      
      // Восстанавливаем визуал растения
      if (plot.plantType && plot.stage > 0) {
        updatePlantVisual(i, plot.plantType, plot.stage);
      }
    } else {
      const unlockLevel = getPlotUnlockLevel(i);
      plotElement.innerHTML = `
        <div class="plot-locked-overlay">
          <div class="lock-icon">🔒</div>
          <div class="unlock-requirement">
            Уровень ${unlockLevel}
          </div>
        </div>
      `;
    }
    
    farmGrid.appendChild(plotElement);
  }
}
```

## ✅ КРИТЕРИИ ГОТОВНОСТИ

1. На 1 уровне доступна только 1 грядка и только Морковь
2. Остальные грядки заблокированы с иконкой замка
3. При клике на заблокированную грядку показывается требуемый уровень
4. При достижении нового уровня грядка разблокируется с анимацией
5. Магазин семян показывает только доступные растения
6. Заблокированные растения серые с замком
7. XP-бар заполняется медленнее (новая формула)
8. Уровень 2 достигается за ~1 минуту
9. Уровень 5 достигается за ~8 минут
10. Уровень 15 достигается за ~17 часов
11. Прогресс сохраняется после перезагрузки
12. Нет ошибок в консоли

##  ПЛАН ВЫПОЛНЕНИЯ

**Шаг 1:** Обнови DEFAULT_STATE с unlockedPlots: 1.
**Шаг 2:** Обнови UNLOCKS_CONFIG с новыми уровнями разблокировки.
**Шаг 3:** Обнови формулу calculateLevel на `150 * (level ^ 2)`.
**Шаг 4:** Добавь функцию renderPlots с отображением заблокированных грядок.
**Шаг 5:** Добавь CSS для заблокированных грядок и анимации разблокировки.
**Шаг 6:** Обнови функцию checkUnlocks для проверки грядок.
**Шаг 7:** Обнови функцию applyUnlocks для разблокировки грядок.
**Шаг 8:** Обнови магазин семян с новыми уровнями разблокировки.
**Шаг 9:** Обнови модалку level up для отображения разблокировки грядок.
**Шаг 10:** Протестируй полный цикл прогрессии.

Начни с Шага 1. После каждого шага показывай результат.