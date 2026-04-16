# MySkillSystem# 技能網頁生成器操作指南

這是一個專為管理個人技能筆記設計的自動化系統。它能將 `src/` 資料夾中的 Markdown 檔案自動轉換為具備卡片式設計的 HTML 網頁。

## 專案目錄結構
- **src/**: 你的 Markdown 原始檔案（筆記內容）。
- **dist/**: 自動生成的 HTML 網頁成果（點擊這裡的檔案來查看網頁）。
- **templates/**: 存放網頁的佈局模板 (`layout.html`)。
- **references/**: 存放寫作規範與參考資料。
- **build.js**: 系統核心處理腳本。
- **package.json**: 專案設定與套件清單。

## 如何建立新內容？
1. 在 `src/` 資料夾下建立一個主題資料夾（例如 `src/Programming/`）。
2. 在該資料夾下建立 `.md` 檔案（例如 `javascript.md`）。
3. 依照 `references/guide.md` 的規範編寫內容。

## 如何生成網頁？
1. 打開終端機 (Terminal 或 CMD)。
2. 切換至專案目錄：
   ```powershell
   cd "C:\Users\user\OneDrive\デスクトップ\MySkillSystem"
   ```
3. **安裝零件**（僅需執行一次）：
   ```bash
   npm install
   ```
4. **正式生成**：輸入 `npm run build`。
5. **即時開發模式（推薦）**：輸入 `npm run dev`。
   - 此模式會自動開啟瀏覽器。
   - **及時改變**：只要你修改 `src/` 內的筆記並存檔，網頁會立刻更新，且瀏覽器會同步自動重新整理。

## 成果查看
- **技能首頁**：打開 `dist/index.html` 即可看到所有技能的卡片牆。
- **自動排序**：首頁會自動將「最後修改日期」最新的技能排在最前面。
- **返回功能**：每個技能分頁上方都有「← 回到技能首頁」的連結。

## 撰寫規則
請參考 `references/guide.md` 獲取標題 (#)、表格與程式碼區塊的撰寫規範。

[Uploading dist…]()
const fs = require('fs-extra');
const path = require('path');
const { marked } = require('marked');

const SRC_DIR = path.join(__dirname, 'src');
const DIST_DIR = path.join(__dirname, 'dist');
const TEMPLATE_FILE = path.join(__dirname, 'templates/layout.html');

// 確保基礎目錄存在
fs.ensureDirSync(DIST_DIR);

// 簡單的 HTML 模板，如果不存在就建立一個
if (!fs.existsSync(TEMPLATE_FILE)) {
    fs.ensureDirSync(path.dirname(TEMPLATE_FILE));
    fs.writeFileSync(TEMPLATE_FILE, `
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title>{{title}}</title>
        <style>
            body { font-family: sans-serif; line-height: 1.6; max-width: 800px; margin: 40px auto; padding: 20px; background: #f4f4f9; }
            .card { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
            h1 { color: #2c3e50; border-bottom: 2px solid #42b983; }
            h2 { color: #34495e; margin-top: 30px; }
            table { width: 100%; border-collapse: collapse; }
            th, td { border: 1px solid #ddd; padding: 10px; }
            th { background: #f8f8f8; }
        </style>
    </head>
    <body>
        <div class="card">
            {{content}}
        </div>
    </body>
    </html>
    `);
}

async function build() {
    // 遍歷 src 資料夾
    const files = await fs.readdir(SRC_DIR, { recursive: true });

    for (const file of files) {
        const fullPath = path.join(SRC_DIR, file);
        const stats = await fs.stat(fullPath);

        if (stats.isDirectory()) {
            // 如果是資料夾，在 dist 建立對應資料夾
            await fs.ensureDir(path.join(DIST_DIR, file));
        } else if (file.endsWith('.md')) {
            // 如果是 Markdown 檔案，開始轉換
            const mdContent = await fs.readFile(fullPath, 'utf-8');
            const htmlContent = marked(mdContent);
            const template = await fs.readFile(TEMPLATE_FILE, 'utf-8');
            
            const finalHtml = template
                .replace('{{content}}', htmlContent)
                .replace('{{title}}', path.basename(file, '.md'));

            const outputPath = path.join(DIST_DIR, file.replace('.md', '.html'));
            await fs.writeFile(outputPath, finalHtml);
            console.log(`✅ 已生成: ${outputPath}`);
        }
    }
}

build().catch(console.error);

{
  "name": "skill-markdown-system",
  "version": "1.0.0",
  "description": "自動化技能網頁生成系統",
  "main": "build.js",
  "scripts": {
    "build": "node build.js",
    "dev": "node build.js --watch"
  },
  "dependencies": {
    "marked": "^9.0.0",
    "fs-extra": "^11.1.1",
    "chokidar": "^3.5.3",
    "browser-sync": "^3.0.2"
  }
}

# 規範：如何撰寫我的技能筆記

## 1. 大標題 (#)
用於技能的名稱，例如：`# 網頁設計`

## 2. 中標題 (##)
用於階段或分類，例如：`## 基礎工具`

## 3. 小標題 (###)
用於具體項目，例如：`### HTML 語法`

## 4. 清單與表格
- **列點**：使用 `-` 或 `*`。
- **步驟**：使用 `1. 2. 3.`。
- **表格**：
| 項目 | 進度 | 備註 |
| :--- | :--- | :--- |
| 進度條 | 80% | 優 |

const fs = require('fs-extra');
const path = require('path');
const { marked } = require('marked');

const SRC_DIR = path.join(__dirname, 'src');
const DIST_DIR = path.join(__dirname, 'dist');
const TEMPLATE_FILE = path.join(__dirname, 'templates/layout.html');

// 確保基礎目錄存在
fs.ensureDirSync(DIST_DIR);

// 簡單的 HTML 模板，如果不存在就建一個
if (!fs.existsSync(TEMPLATE_FILE)) {
    fs.ensureDirSync(path.dirname(TEMPLATE_FILE));
    fs.writeFileSync(TEMPLATE_FILE, `
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title>{{title}}</title>
        <style>
            body { font-family: sans-serif; line-height: 1.6; max-width: 800px; margin: 40px auto; padding: 20px; background: #f4f4f9; }
            .card { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
            h1 { color: #2c3e50; border-bottom: 2px solid #42b983; }
            h2 { color: #34495e; margin-top: 30px; }
            table { width: 100%; border-collapse: collapse; }
            th, td { border: 1px solid #ddd; padding: 10px; }
            th { background: #f8f8f8; }
        </style>
    </head>
    <body>
        <div class="card">
            {{content}}
        </div>
    </body>
    </html>
    `);
}

async function build() {
    // 遍歷 src 資料夾
    const files = await fs.readdir(SRC_DIR, { recursive: true });

    for (const file of files) {
        const fullPath = path.join(SRC_DIR, file);
        const stats = await fs.stat(fullPath);

        if (stats.isDirectory()) {
            // 如果是資料夾，在 dist 建立對應資料夾
            await fs.ensureDir(path.join(DIST_DIR, file));
        } else if (file.endsWith('.md')) {
            // 如果是 Markdown 檔案，開始轉換
            const mdContent = await fs.readFile(fullPath, 'utf-8');
            const htmlContent = marked(mdContent);
            const template = await fs.readFile(TEMPLATE_FILE, 'utf-8');
            
            const finalHtml = template
                .replace('{{content}}', htmlContent)
                .replace('{{title}}', path.basename(file, '.md'));

            const outputPath = path.join(DIST_DIR, file.replace('.md', '.html'));
            await fs.writeFile(outputPath, finalHtml);
            console.log(`✅ 已生成: ${outputPath}`);
        }
    }
}

build().catch(console.error);

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{{title}}</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: "PingFang TC", "Microsoft JhengHei", sans-serif; line-height: 1.6; max-width: 1000px; margin: 40px auto; padding: 20px; background: #f8f9fa; color: #333; }
        .card { background: white; padding: 40px; border-radius: 16px; box-shadow: 0 4px 30px rgba(0,0,0,0.05); }
        h1 { color: #1a73e8; border-bottom: 3px solid #1a73e8; padding-bottom: 10px; }
        h2 { color: #202124; margin-top: 35px; border-left: 6px solid #34a853; padding-left: 15px; }
        table { width: 100%; border-collapse: collapse; margin: 20px 0; }
        th, td { border: 1px solid #dfe1e5; padding: 12px; text-align: left; }
        th { background: #f8f9fa; color: #5f6368; }
        blockquote { background: #fff3e0; border-left: 5px solid #ff9800; margin: 20px 0; padding: 10px 20px; font-style: italic; }
        .nav-link { display: inline-block; margin-bottom: 20px; color: #1a73e8; text-decoration: none; font-weight: bold; font-size: 0.9em; }
        .nav-link:hover { text-decoration: underline; }
        /* 首頁卡片樣式 */
        .grid-container { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 25px; margin-top: 30px; }
        .skill-card { background: white; border: 1px solid #e0e0e0; border-radius: 12px; padding: 25px; text-align: center; transition: all 0.3s ease; text-decoration: none; color: #333; box-shadow: 0 2px 10px rgba(0,0,0,0.03); display: block; }
        .skill-card:hover { transform: translateY(-5px); box-shadow: 0 15px 35px rgba(0,0,0,0.1); border-color: #1a73e8; }
        .skill-card h3 { margin: 0 0 10px 0; color: #1a73e8; }
        .date-tag { font-size: 0.85em; color: #888; margin-bottom: 10px; }
    </style>
</head>
<body>
    <div class="card">
        {{content}}
    </div>
</body>
</html>

