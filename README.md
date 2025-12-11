# Easy Skeet Shooting 🎯

一個簡單有趣的飛碟射擊遊戲，使用純 HTML5 Canvas 和 JavaScript 開發。

A simple and fun skeet shooting game built with pure HTML5 Canvas and JavaScript.

## 🎮 線上遊玩 / Play Online

[點擊這裡開始遊戲 / Click here to play](https://你的使用者名稱.github.io/easy-skeet-shooting/)

> 請將上方連結中的「你的使用者名稱」替換為你的 GitHub 使用者名稱
> Please replace "你的使用者名稱" with your GitHub username in the link above

## 📖 遊戲說明 / Game Instructions

### 目標 / Objective
射擊飛過天空的橘色飛碟來得分，但要小心紅色飛碟和炸彈！

Shoot the orange skeets flying across the sky to score points, but watch out for red skeets and bombs!

### 遊戲規則 / Rules
- 🟠 **橘色飛碟**：射擊得 100 分
- 🔴 **紅色飛碟**：射擊會扣 1 條命（危險！）
- 💣 **炸彈**：射擊會扣 1 條命（危險！）
- ❤️ **生命值**：總共 3 條命
- 🎯 **失誤懲罰**：橘色飛碟飛出螢幕會扣 1 條命

### English Rules
- 🟠 **Orange Skeet**: Shoot to earn 100 points
- 🔴 **Red Skeet**: Shooting will cost you 1 life (Dangerous!)
- 💣 **Bomb**: Shooting will cost you 1 life (Dangerous!)
- ❤️ **Lives**: You have 3 lives total
- 🎯 **Miss Penalty**: Orange skeets flying off-screen will cost you 1 life

### 操作方式 / Controls
- 🖱️ **滑鼠移動**：瞄準 / Move mouse to aim
- 🖱️ **左鍵點擊**：射擊 / Left click to shoot
- ⏸️ **暫停按鈕**：點擊右上角暫停 / Click pause button (top-right) to pause

## ✨ 遊戲特色 / Features

- 🎨 精美的畫面設計，包含天空、雲朵、山丘、樹木、動物等背景元素
- 🎯 流暢的準星動畫效果
- 💥 精緻的粒子爆破效果
- 📈 難度隨分數逐漸增加
- 💾 最佳分數記錄（使用 localStorage 保存）
- 📱 響應式設計，支援各種螢幕尺寸
- 🎵 視覺回饋效果（震動、浮動文字等）

### English Features
- 🎨 Beautiful graphics with sky, clouds, hills, trees, and animals
- 🎯 Smooth crosshair animation
- 💥 Stunning particle explosion effects
- 📈 Progressive difficulty system
- 💾 Best score tracking (saved with localStorage)
- 📱 Responsive design for all screen sizes
- 🎵 Visual feedback effects (screen shake, floating text, etc.)

## 🚀 如何部署到 GitHub Pages

### 步驟 1：建立 GitHub Repository
1. 登入 [GitHub](https://github.com)
2. 點擊右上角的 "+" → "New repository"
3. 輸入 Repository 名稱（例如：`easy-skeet-shooting`）
4. 選擇 "Public"
5. 點擊 "Create repository"

### 步驟 2：上傳檔案
```bash
cd "easy skeet shooting"
git init
git add .
git commit -m "Initial commit: Easy Skeet Shooting game"
git branch -M main
git remote add origin https://github.com/你的使用者名稱/easy-skeet-shooting.git
git push -u origin main
```

### 步驟 3：啟用 GitHub Pages
1. 進入你的 Repository
2. 點擊 "Settings"
3. 在左側選單找到 "Pages"
4. 在 "Source" 下拉選單選擇 "main" 分支
5. 點擊 "Save"
6. 等待幾分鐘，你的遊戲就會部署在：`https://你的使用者名稱.github.io/easy-skeet-shooting/`

## 🛠️ 技術棧 / Tech Stack

- HTML5 Canvas
- Vanilla JavaScript (ES6+)
- CSS3

## 📁 專案結構 / Project Structure

```
easy-skeet-shooting/
├── index.html          # 遊戲主檔案（包含 HTML、CSS、JavaScript）
└── README.md          # 說明文件
```

## 🎯 遊戲機制 / Game Mechanics

### 難度系統 / Difficulty System
- 每獲得 500 分，速度增加
- 每獲得 300 分，生成頻率增加
- 紅色飛碟出現機率隨分數增加（5% + 分數/2000，最高 30%）
- 炸彈固定 25% 出現率

### 拋物線運動 / Parabolic Motion
所有目標都遵循真實的拋物線軌跡，在螢幕中央達到最高點。

All targets follow realistic parabolic trajectories, reaching their peak at the screen center.

## 🎨 視覺效果 / Visual Effects

- ☁️ 動態雲朵飄動
- 🐦 飛鳥動畫
- 🐄 牛和羊的地面動物
- 💥 粒子爆破系統
- 📳 螢幕震動效果
- ✨ 浮動分數提示

## 📊 分數系統 / Scoring System

| 動作 / Action | 分數 / Points | 生命值 / Lives |
|--------------|--------------|---------------|
| 擊中橘色飛碟 / Hit Orange Skeet | +100 | - |
| 擊中紅色飛碟 / Hit Red Skeet | 0 | -1 ❤️ |
| 擊中炸彈 / Hit Bomb | 0 | -1 ❤️ |
| 橘色飛碟逃脫 / Orange Skeet Escaped | 0 | -1 ❤️ |

## 🎮 遊戲截圖 / Screenshots

遊戲包含：
- 美麗的自然背景（天空漸層、山丘、草地）
- 動態背景元素（雲朵、鳥、牛、羊）
- 精準的準星系統
- 華麗的爆破特效

## 📝 授權 / License

此專案採用 MIT 授權 - 詳見 LICENSE 檔案

This project is licensed under the MIT License - see the LICENSE file for details

## 🤝 貢獻 / Contributing

歡迎提交 Issue 和 Pull Request！

Issues and Pull Requests are welcome!

## 👨‍💻 作者 / Author

開發於 2024

Developed in 2024

---

⭐ 如果你喜歡這個專案，請給它一個星星！

⭐ If you like this project, please give it a star!
