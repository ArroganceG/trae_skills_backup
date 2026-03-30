# CSS技巧

## 高级CSS技巧与最佳实践

### 1. CSS变量（Custom Properties）
```css
:root {
    --primary-color: #0ea5e9;
    --secondary-color: #7e22ce;
    --background: #0f172a;
    --surface: #1e293b;
    --text-primary: #f8fafc;
    --text-secondary: #cbd5e1;
    --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.3);
    --radius: 12px;
    --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### 2. 渐变背景
```css
.gradient-bg {
    background: linear-gradient(135deg, rgba(14, 165, 233, 0.1) 0%, rgba(126, 34, 206, 0.1) 100%);
}

.animated-gradient {
    background: linear-gradient(90deg, var(--primary), var(--secondary), var(--primary));
    background-size: 200% 100%;
    animation: gradient-shift 3s ease infinite;
}

@keyframes gradient-shift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}
```

### 3. 玻璃态效果（Glassmorphism）
```css
.glass {
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: var(--radius);
}
```

### 4. 微光效果（Shimmer）
```css
.shimmer::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--primary), transparent);
    animation: shimmer 3s infinite;
}

@keyframes shimmer {
    0% { transform: translateX(-100%); }
    100% { transform: translateX(100%); }
}
```

### 5. 悬浮效果
```css
.card {
    transition: var(--transition);
    position: relative;
    overflow: hidden;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-lg);
    border-color: var(--primary);
}

.card::after {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--primary), transparent);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s ease;
}

.card:hover::after {
    transform: scaleX(1);
}
```

### 6. 脉冲动画
```css
.pulse {
    animation: pulse 2s infinite;
}

@keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.7; transform: scale(1.1); }
}
```

### 7. 加载动画
```css
.spinner {
    width: 40px;
    height: 40px;
    border: 3px solid var(--border);
    border-top: 3px solid var(--primary);
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
```

### 8. 文字渐变
```css
.gradient-text {
    background: linear-gradient(135deg, var(--text-primary), var(--primary));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}
```

### 9. 网格布局
```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}
```

### 10. Flexbox居中
```css
.flex-center {
    display: flex;
    align-items: center;
    justify-content: center;
}
```

### 11. 响应式断点
```css
/* Mobile First */
.container {
    padding: 20px;
}

@media (min-width: 768px) {
    .container {
        padding: 40px;
    }
}

@media (min-width: 1200px) {
    .container {
        padding: 60px;
    }
}
```

### 12. 暗色模式支持
```css
@media (prefers-color-scheme: dark) {
    :root {
        --background: #0f172a;
        --text-primary: #f8fafc;
    }
}
```

### 13. 自定义滚动条
```css
::-webkit-scrollbar {
    width: 8px;
    height: 8px;
}

::-webkit-scrollbar-track {
    background: var(--surface);
}

::-webkit-scrollbar-thumb {
    background: var(--primary);
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--primary-dark);
}
```

### 14. 卡片阴影层级
```css
.shadow-sm { box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1); }
.shadow { box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); }
.shadow-md { box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1); }
.shadow-lg { box-shadow: 0 20px 25px rgba(0, 0, 0, 0.15); }
.shadow-xl { box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25); }
```

### 15. 边框动画
```css
.border-animation {
    position: relative;
}

.border-animation::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    padding: 2px;
    background: linear-gradient(90deg, var(--primary), var(--secondary));
    -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
}
```