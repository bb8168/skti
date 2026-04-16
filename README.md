# skti
16人格测试
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes, viewport-fit=cover">
    <title>留学生人格测试｜你是哪种活动狠人？</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background: linear-gradient(145deg, #f7f0ea 0%, #e8dfd7 100%);
            font-family: system-ui, -apple-system, 'Segoe UI', 'PingFang SC', Roboto, 'Helvetica Neue', sans-serif;
            padding: 1.5rem 1rem;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .test-card {
            max-width: 600px;
            width: 100%;
            margin: 0 auto;
            background: #ffffffef;
            border-radius: 2.5rem;
            box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.3);
            overflow: hidden;
            border: 1px solid rgba(255,255,240,0.5);
        }

        .progress-area {
            padding: 1.5rem 1.8rem 0.5rem 1.8rem;
            background: white;
        }
        .progress-bar-bg {
            background: #ede0d4;
            border-radius: 40px;
            height: 8px;
            width: 100%;
            overflow: hidden;
        }
        .progress-fill {
            background: #c47a44;
            width: 0%;
            height: 100%;
            border-radius: 40px;
            transition: width 0.2s ease;
        }
        .q-counter {
            font-size: 0.75rem;
            color: #9b7b5c;
            margin-top: 0.5rem;
            text-align: right;
            font-weight: 500;
        }

        .question-container {
            padding: 1rem 1.8rem 1.8rem 1.8rem;
        }
        .question-text {
            font-size: 1.65rem;
            font-weight: 700;
            line-height: 1.3;
            margin-bottom: 2rem;
            color: #2c241a;
            letter-spacing: -0.3px;
        }
        .options-list {
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
            margin-bottom: 1.2rem;
        }
        .option-btn {
            background: #fef9f4;
            border: 1.5px solid #eedbcb;
            border-radius: 60px;
            padding: 0.9rem 1.4rem;
            font-size: 1rem;
            font-weight: 500;
            text-align: left;
            color: #2f241b;
            transition: all 0.2s;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .option-btn:hover {
            background: #fff2e8;
            border-color: #dbb68c;
            transform: scale(0.98);
        }
        .option-emoji {
            font-size: 1.4rem;
        }
        .restart-btn {
            background: transparent;
            border: none;
            color: #b87a4a;
            font-size: 0.85rem;
            margin-top: 1.2rem;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            font-weight: 500;
            padding: 0.4rem 0.8rem;
            border-radius: 40px;
            transition: 0.1s;
        }
        .restart-btn:hover {
            background: #f0e3d9;
        }
        footer {
            font-size: 0.7rem;
            text-align: center;
            padding: 1rem 1rem 1.5rem;
            color: #b98f6e;
            border-top: 1px solid #f0e2d6;
            margin-top: 0.2rem;
        }

        .result-area {
            text-align: center;
            padding: 1rem 1.8rem 2rem;
        }
        .result-badge {
            background: #e7d9cf;
            display: inline-block;
            padding: 0.2rem 1rem;
            border-radius: 60px;
            font-size: 0.85rem;
            font-weight: 600;
            color: #8b5a2e;
            margin-bottom: 1rem;
        }
        .result-code {
            font-family: monospace;
            font-size: 2rem;
            font-weight: 800;
            background: #2c241a;
            display: inline-block;
            padding: 0.2rem 1.2rem;
            border-radius: 60px;
            color: #f0cfaa;
            letter-spacing: 2px;
            margin-bottom: 0.75rem;
        }
        .result-name {
            font-size: 2.2rem;
            font-weight: 800;
            margin: 0.5rem 0;
            color: #442f1f;
        }
        .result-tagline {
            font-size: 1rem;
            background: #f7ede4;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            display: inline-block;
            margin: 0.5rem 0;
        }
        .result-events {
            background: #fff7ef;
            border-radius: 1.5rem;
            padding: 1rem;
            margin: 1rem 0;
            text-align: left;
        }
        .roast {
            font-style: italic;
            background: #fceee2;
            padding: 0.7rem;
            border-radius: 1rem;
            margin-top: 1rem;
            color: #a55f2c;
        }
        .share-tip {
            margin-top: 1rem;
            font-size: 0.8rem;
            color: #b87a4a;
        }
        
        /* 人格形象图片样式 */
        .personality-image {
            width: 180px;
            height: 180px;
            margin: 0.5rem auto 1rem;
            border-radius: 50%;
            overflow: hidden;
            background: linear-gradient(135deg, #f0e6dc, #e8d9cc);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
            border: 3px solid #fff;
        }
        .personality-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .image-placeholder {
            font-size: 3rem;
            text-align: center;
            color: #b87a4a;
        }
        .image-caption {
            font-size: 0.7rem;
            color: #b98f6e;
            margin-top: -0.5rem;
            margin-bottom: 0.8rem;
        }

        button {
            background: none;
            border: none;
        }

        .poster-area {
            text-align: center;
            padding: 2rem 1.8rem 2.5rem;
        }
        .poster-icon {
            font-size: 4rem;
            margin-bottom: 1rem;
        }
        .poster-title {
            font-size: 1.8rem;
            font-weight: 800;
            color: #442f1f;
            margin-bottom: 0.5rem;
        }
        .poster-subtitle {
            font-size: 1rem;
            color: #b87a4a;
            margin-bottom: 1.5rem;
        }
        .poster-badge {
            background: #e7d9cf;
            display: inline-block;
            padding: 0.3rem 1rem;
            border-radius: 60px;
            font-size: 0.8rem;
            color: #8b5a2e;
            margin-bottom: 1.5rem;
        }
        .poster-features {
            background: #fef9f4;
            border-radius: 1.5rem;
            padding: 1.2rem;
            margin: 1.5rem 0;
            text-align: left;
        }
        .poster-features p {
            margin: 0.5rem 0;
            font-size: 0.9rem;
            color: #5c4a3a;
        }
        .start-btn {
            background: #c47a44;
            color: white;
            border: none;
            padding: 0.9rem 2rem;
            border-radius: 60px;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            width: 100%;
            transition: all 0.2s;
            box-shadow: 0 4px 12px rgba(196, 122, 68, 0.3);
        }
        .start-btn:hover {
            background: #a85f2e;
            transform: scale(0.98);
        }
        .poster-footnote {
            font-size: 0.7rem;
            color: #b98f6e;
            margin-top: 1.2rem;
        }

        @media (max-width: 500px) {
            .question-text {
                font-size: 1.4rem;
            }
            .result-name {
                font-size: 1.7rem;
            }
            .option-btn {
                padding: 0.7rem 1rem;
            }
            .poster-title {
                font-size: 1.5rem;
            }
            .personality-image {
                width: 140px;
                height: 140px;
            }
        }
    </style>
</head>
<body>
<div class="test-card" id="appRoot">
    <div id="dynamicContent"></div>
    <footer>🍻 3分钟测出你的活动人设 · 小组作业渡劫指南</footer>
</div>

<script>
    // ============================================================
    // 人格形象图片配置
    // 说明：将你用 AI 生成的图片上传到图床（如 Imgur、七牛云、GitHub 等）
    //       然后把图片链接替换到下方对应的 URL 中
    //       如果暂时没有图片，会显示一个带 emoji 的彩色占位符
    // ============================================================
    const PERSONALITY_IMAGES = {
        // NEC 经济学组
        "提案粉碎机": { url: "", emoji: "🗑️📄", bgColor: "#2c5f8a" },
        "温柔操盘手": { url: "", emoji: "📊😇", bgColor: "#e8963e" },
        "战略老狐狸": { url: "", emoji: "🦊📈", bgColor: "#2d6a4f" },
        "Excel诗人": { url: "", emoji: "📉📝", bgColor: "#40916c" },
        
        // BPA 商业组
        "共识建筑师": { url: "", emoji: "🏛️🤝", bgColor: "#bc6c25" },
        "画饼实干家": { url: "", emoji: "🥞🏗️", bgColor: "#d62828" },
        "冷眼看客": { url: "", emoji: "❄️👀", bgColor: "#495057" },
        "稳定原子": { url: "", emoji: "⚛️🔧", bgColor: "#1e6091" },
        
        // WYF 社科/公益组
        "信仰充值机": { url: "", emoji: "⛽🙌", bgColor: "#e9c46a" },
        "银河绘图员": { url: "", emoji: "🌌📐", bgColor: "#7b2cbf" },
        "无声智库": { url: "", emoji: "📚🤫", bgColor: "#5c4d7d" },
        "温柔反叛者": { url: "", emoji: "🪶💣", bgColor: "#9c89b8" },
        
        // DPT 设计/创新组
        "提案点火器": { url: "", emoji: "🔥🧨", bgColor: "#e85d04" },
        "孤狼代码机": { url: "", emoji: "🐺💻", bgColor: "#212529" },
        "望远镜持有者": { url: "", emoji: "🔭🌠", bgColor: "#0b3b60" },
        "万能胶水": { url: "", emoji: "🧴🫂", bgColor: "#52b788" }
    };
    
    // 生成形象图片 HTML（如果 url 为空则显示占位符）
    function getPersonalityImageHTML(personalityName) {
        const config = PERSONALITY_IMAGES[personalityName] || { url: "", emoji: "🧠", bgColor: "#b87a4a" };
        
        if (config.url && config.url.trim() !== "") {
            return `
                <div class="personality-image">
                    <img src="${config.url}" alt="${personalityName}">
                </div>
                <div class="image-caption">✨ 你的专属人格形象 ✨</div>
            `;
        } else {
            // 占位符：显示带背景色的 emoji
            return `
                <div class="personality-image" style="background: linear-gradient(135deg, ${config.bgColor}, ${config.bgColor}dd);">
                    <div class="image-placeholder">${config.emoji}</div>
                </div>
                <div class="image-caption">🎨 形象即将解锁 · 敬请期待</div>
            `;
        }
    }
    
    // ---------- 状态管理 ----------
    let userTraits = {
        role: null,
        evidence: null,
        scope: null,
        conflict: null
    };
    
    let currentStep = "start";
    
    function setRole(val) { if (val === 'L' || val === 'S') userTraits.role = val; }
    function setEvidence(val) { if (val === 'P' || val === 'I') userTraits.evidence = val; }
    function setScope(val) { if (val === 'T' || val === 'V') userTraits.scope = val; }
    function setConflict(val) { if (val === 'D' || val === 'H') userTraits.conflict = val; }
    
    function resetTest() {
        userTraits = {
            role: null,
            evidence: null,
            scope: null,
            conflict: null
        };
        currentStep = "start";
        renderCurrentScreen();
    }
    
    function startTest() {
        currentStep = "q1";
        renderCurrentScreen();
    }
    
    function getPersonalityResult() {
        const r = userTraits.role;
        const e = userTraits.evidence;
        const s = userTraits.scope;
        const c = userTraits.conflict;
        if (!r || !e || !s || !c) {
            return {
                code: "P–L–T–D",
                name: "提案粉碎机",
                tagline: "数据驱动，细节拉满，开麦即暴击",
                recommend: "BPA / FBLA 运营管理类活动 · 小组作业质检员",
                roast: "你适合当组长，但不适合当情人。",
                emoji: "⚙️"
            };
        }
        const key = `${e}-${r}-${s}-${c}`;
        const map = {
            "P-L-T-D": { code: "P–L–T–D", name: "提案粉碎机", tagline: "开会时最怕遇到的人，但也是拿A的保障", recommend: "BPA / FBLA 运营管理 · 商科活动策略担当", roast: "你适合当组长，但不适合谈恋爱。", emoji: "🗑️📄" },
            "P-L-T-H": { code: "P–L–T–H", name: "温柔操盘手", tagline: "表面温和，背后已经把Excel排到下周了", recommend: "NEC 团队经济学 · 数据分析类活动", roast: "隐形卷王，笑面调度员", emoji: "📊😇" },
            "P-L-V-D": { code: "P–L–V–D", name: "战略老狐狸", tagline: "用历史数据告诉你'这局我十年前就看过了'", recommend: "IEO / 宏观经济类活动 · 商业分析", roast: "你说话像教授，但年龄像新生", emoji: "🦊📈" },
            "P-L-V-H": { code: "P–L–V–H", name: "共识建筑师", tagline: "能让吵架的团队在散会前握手言和", recommend: "CTB / 社会创新 · 公益类活动", roast: "团队没有你会散，但有了你会慢", emoji: "🏛️🤝" },
            "P-S-T-D": { code: "P–S–T–D", name: "Excel 诗人", tagline: "在单元格里写出哲学，但绝不主讲", recommend: "BPA 财务分析 · 数据类活动幕后推手", roast: "幕后大脑，前台哑巴", emoji: "📉📝" },
            "P-S-T-H": { code: "P–S–T–H", name: "稳定原子", tagline: "放哪都能运转，从不爆炸也不掉链子", recommend: "DPT / 各类活动执行位", roast: "你是组里的六边形工兵", emoji: "⚛️🔧" },
            "P-S-V-D": { code: "P–S–V–D", name: "冷眼看客", tagline: "不说话则已，一说话就是终局判断", recommend: "经济学论文 / 研究型项目", roast: "人间清醒，但没人敢和你组队", emoji: "❄️👀" },
            "P-S-V-H": { code: "P–S–V–H", name: "无声智库", tagline: "你知道他很厉害，但他说自己'只是随便看看'", recommend: "NEC 案例研究支持位", roast: "低调大神，信息黑洞", emoji: "📚🤫" },
            "I-L-T-D": { code: "I–L–T–D", name: "提案点火器", tagline: "不管三七二十一，先干了再说", recommend: "创业类活动 · 快速迭代项目", roast: "易燃易爆炸，队友心脏要好", emoji: "🔥🧨" },
            "I-L-T-H": { code: "I–L–T–H", name: "画饼实干家", tagline: "画饼的时候像诗人，落地的时候像工头", recommend: "BPA 营销路演 · 团队领导力活动", roast: "梦想要能当饭吃，你做到了", emoji: "🥞🏗️" },
            "I-L-V-D": { code: "I–L–V–D", name: "银河绘图员", tagline: "想法大到装不下会议室，但没人能拦住他", recommend: "DPT 创新设计 / 未来学方向", roast: "野心膨胀，小心落地骨折", emoji: "🌌📐" },
            "I-L-V-H": { code: "I–L–V–H", name: "信仰充值机", tagline: "能让队友相信'我们能改变世界'", recommend: "CTB / 公益创变类活动", roast: "传销头子（褒义），团魂发动机", emoji: "⛽🙌" },
            "I-S-T-D": { code: "I–S–T–D", name: "孤狼代码机", tagline: "不解释、不合群、但交出的东西让你闭嘴", recommend: "个人项目 / 技术类活动", roast: "人狠话不多，社交不通过", emoji: "🐺💻" },
            "I-S-T-H": { code: "I–S–T–H", name: "万能胶水", tagline: "哪缺补哪，从不抢功，但没他团队会散", recommend: "各类活动的执行辅助", roast: "团队维生素，但别老做冤种", emoji: "🧴🫂" },
            "I-S-V-D": { code: "I–S–V–D", name: "望远镜持有者", tagline: "看得太远，导致眼前的人觉得他'不合时宜'", recommend: "独立研究 · 创意写作", roast: "未来人穿越，当代梵高", emoji: "🔭🌠" },
            "I-S-V-H": { code: "I–S–V–H", name: "温柔反叛者", tagline: "内心想颠覆一切，但说出来像在分享读书心得", recommend: "社科创新 · 设计思维活动", roast: "绵里藏针，安静的革命", emoji: "🪶💣" }
        };
        return map[key] || map["P-L-T-D"];
    }
    
    function handleOption(action) {
        if (action.setRole) setRole(action.setRole);
        if (action.setEvidence) setEvidence(action.setEvidence);
        if (action.setScope) setScope(action.setScope);
        if (action.setConflict) setConflict(action.setConflict);
        if (action.goto) {
            currentStep = action.goto;
            renderCurrentScreen();
        } else if (action.result) {
            showResultScreen();
        }
    }
    
    function showResultScreen() {
        const personality = getPersonalityResult();
        const container = document.getElementById('dynamicContent');
        if (!container) return;
        
        // 获取形象图片 HTML
        const imageHTML = getPersonalityImageHTML(personality.name);
        
        container.innerHTML = `
            <div class="result-area">
                <div class="result-badge">✨ 你的留学生活动人格 ✨</div>
                ${imageHTML}
                <div class="result-code">${personality.code}</div>
                <div class="result-name">${personality.emoji} ${personality.name}</div>
                <div class="result-tagline">“${personality.tagline}”</div>
                <div class="result-events">
                    🎯 <strong>推荐活动 / 角色定位</strong><br>${personality.recommend}
                </div>
                <div class="roast">
                    💬 毒舌一句：${personality.roast}
                </div>
                <div class="share-tip">
                    📸 截图发朋友圈 / 艾特你的队友，看看谁是粉碎机谁是胶水
                </div>
                <button class="restart-btn" id="restartFromResultBtn" style="background:#f0e3d9; margin-top:1.2rem; padding:0.6rem 1.4rem; border-radius:40px; font-weight:600;">⟳ 重新测试</button>
            </div>
        `;
        const restartBtn = document.getElementById('restartFromResultBtn');
        if (restartBtn) restartBtn.addEventListener('click', () => resetTest());
        currentStep = "result";
    }
    
    function renderStartPoster() {
        const container = document.getElementById('dynamicContent');
        if (!container) return;
        container.innerHTML = `
            <div class="poster-area">
                <div class="poster-icon">🧠✨</div>
                <div class="poster-title">留学生人格测试</div>
                <div class="poster-subtitle">你是哪种活动狠人？</div>
                <div class="poster-badge">小组作业渡劫版</div>
                <div class="poster-features">
                    <p>📌 10道题 · 测出你的团队角色</p>
                    <p>🎯 16种人格 · 专为留学生设计</p>
                    <p>💡 推荐适合你的活动方向</p>
                    <p>🔥 毒舌金句 · 扎心但真实</p>
                </div>
                <button class="start-btn" id="startTestBtn">🚀 开始测试</button>
                <div class="poster-footnote">约3分钟 · 答案无对错 · 真实做自己</div>
            </div>
        `;
        const startBtn = document.getElementById('startTestBtn');
        if (startBtn) startBtn.addEventListener('click', () => startTest());
    }
    
    function renderCurrentScreen() {
        if (currentStep === "start") {
            renderStartPoster();
            return;
        }
        if (currentStep === "result") {
            showResultScreen();
            return;
        }
        
        const questions = {
            q1: {
                text: "📌 第1关 · 小组作业开会，你通常是？",
                options: [
                    { emoji: "👑", text: "主动拉群、定ddl、分任务，不然没人动", action: { setRole: "L", goto: "q2" } },
                    { emoji: "🤐", text: "等群建好了再默默认领最难的part", action: { setRole: "S", goto: "q3" } },
                    { emoji: "🤷", text: "被拉进群之后，先问“所以我们要干嘛”", action: { setRole: "S", goto: "q3" } }
                ]
            },
            q2: {
                text: "🎯 第2关 · 你做preference的时候更信什么？",
                options: [
                    { emoji: "📊", text: "“上届学长这么做拿了奖” → 数据/案例", action: { setEvidence: "P", goto: "q4" } },
                    { emoji: "✨", text: "“虽然没人做过，但我感觉能成” → 直觉", action: { setEvidence: "I", goto: "q4" } }
                ]
            },
            q3: {
                text: "🧠 第3关 · 你处理信息的方式更像？",
                options: [
                    { emoji: "📑", text: "喜欢整理表格、数据、checklist", action: { setEvidence: "P", goto: "q5" } },
                    { emoji: "🎨", text: "喜欢画思维导图、脑暴、找规律", action: { setEvidence: "I", goto: "q5" } }
                ]
            },
            q4: {
                text: "🏆 第4关 · 你被夸最多的是？",
                options: [
                    { emoji: "🔍", text: "“他真的好细，连字体都统一了”", action: { setScope: "T", goto: "q6" } },
                    { emoji: "🔭", text: "“他真的能看到我们看不到的下一步”", action: { setScope: "V", goto: "q6" } }
                ]
            },
            q5: {
                text: "😵 第5关 · 你最容易在哪一步卡住？",
                options: [
                    { emoji: "🌫️", text: "不想开始，因为还没想清楚全貌", action: { setScope: "V", goto: "q6" } },
                    { emoji: "⏳", text: "做着做着就钻进去忘了deadline", action: { setScope: "T", goto: "q6" } }
                ]
            },
            q6: {
                text: "💥 第6关 · 队友提出一个你觉得不靠谱的想法，你会？",
                options: [
                    { emoji: "🗣️", text: "直接说“我觉得不行，因为…”", action: { setConflict: "D", goto: "q7" } },
                    { emoji: "🤲", text: "先“嗯…有意思”，然后找机会委婉说", action: { setConflict: "H", goto: "q7" } }
                ]
            },
            q7: {
                text: "📱 第7关 · 你朋友圈/ig story的画风更接近？",
                options: [
                    { emoji: "☕", text: "学习打卡、咖啡、图书馆窗户光影", action: { setScope: "T", goto: "q8" } },
                    { emoji: "🌚", text: "吐槽、meme、深夜emo、抽象文案", action: { setScope: "V", goto: "q8" } },
                    { emoji: "🐈", text: "几乎不发，或者只发风景/猫", action: { goto: "q8" } }
                ]
            },
            q8: {
                text: "⏱️ 第8关 · 小组presentation前10分钟，你在干嘛？",
                options: [
                    { emoji: "📋", text: "最后一遍对稿、调ppt、检查翻页笔", action: { setScope: "T", goto: "q9" } },
                    { emoji: "💪", text: "给队友打气、活跃气氛、拍照发群", action: { setConflict: "H", goto: "q9" } },
                    { emoji: "🧘", text: "一个人安静过流程，不打扰别人", action: { goto: "q9" } }
                ]
            },
            q9: {
                text: "🤝 第9关 · 如果必须用一个词形容你在团队里的角色？",
                options: [
                    { emoji: "🧠", text: "脑子（出策略）", action: { setRole: "L", setScope: "V", goto: "q10" } },
                    { emoji: "🖐️", text: "手（干活）", action: { setRole: "S", setScope: "T", goto: "q10" } },
                    { emoji: "🩹", text: "胶水（调和气氛）", action: { setConflict: "H", goto: "q10" } }
                ]
            },
            q10: {
                text: "🌍 第10关 · 选一个你最认同的“留学真相”",
                options: [
                    { emoji: "📚", text: "GPA is everything, 但又不完全是", action: { result: true } },
                    { emoji: "🤝", text: "Networking比上课重要", action: { result: true } },
                    { emoji: "❤️", text: "最终你会发现，队友比项目重要", action: { result: true } }
                ]
            }
        };
        
        const qData = questions[currentStep];
        if (!qData) {
            resetTest();
            return;
        }
        
        let stepNum = 0;
        if (currentStep === 'q1') stepNum = 1;
        else if (currentStep === 'q2') stepNum = 2;
        else if (currentStep === 'q3') stepNum = 3;
        else if (currentStep === 'q4') stepNum = 4;
        else if (currentStep === 'q5') stepNum = 5;
        else if (currentStep === 'q6') stepNum = 6;
        else if (currentStep === 'q7') stepNum = 7;
        else if (currentStep === 'q8') stepNum = 8;
        else if (currentStep === 'q9') stepNum = 9;
        else if (currentStep === 'q10') stepNum = 10;
        const progressPercent = (stepNum / 10) * 100;
        
        const container = document.getElementById('dynamicContent');
        if (!container) return;
        
        let optionsHtml = '';
        for (let opt of qData.options) {
            optionsHtml += `
                <div class="option-btn">
                    <span class="option-emoji">${opt.emoji}</span>
                    <span>${opt.text}</span>
                </div>
            `;
        }
        
        const html = `
            <div class="progress-area">
                <div class="progress-bar-bg"><div class="progress-fill" style="width: ${progressPercent}%;"></div></div>
                <div class="q-counter">第 ${stepNum} / 10 关 · 留学生渡劫指南</div>
            </div>
            <div class="question-container">
                <div class="question-text">${qData.text}</div>
                <div class="options-list" id="optionsList">
                    ${optionsHtml}
                </div>
                <button class="restart-btn" id="restartBtnMid">⟳ 重新开局</button>
            </div>
        `;
        container.innerHTML = html;
        
        const optionDivs = document.querySelectorAll('.option-btn');
        optionDivs.forEach((btn, idx) => {
            btn.addEventListener('click', () => {
                const optAction = qData.options[idx].action;
                if (optAction) {
                    handleOption(optAction);
                } else {
                    resetTest();
                }
            });
        });
        const restartMid = document.getElementById('restartBtnMid');
        if (restartMid) restartMid.addEventListener('click', () => resetTest());
    }
    
    const root = document.getElementById('dynamicContent');
    if (root) {
        resetTest();
    }
</script>
</body>
</html>
