# 需求文档

## 1. 应用概述

### 1.1 应用名称
中文教师个人网页

### 1.2 应用描述
为中文教师制作的极简风格个人网页，面向法语用户群体，展示教师背景、教学方法、课程信息及学生评价，提供首次免费课程预约功能。页面采用纯静态设计，无需用户登录或后端数据库。

---

## 2. 用户与使用场景

### 2.1 目标用户
- 法语母语者或法语使用者
- 对学习中文感兴趣的初学者或各级别学习者
- 寻找专业中文教师进行一对一在线课程的用户

### 2.2 核心使用场景
- 用户通过网页了解教师背景与教学理念
- 用户查看课程介绍与教学方法
- 用户通过邮件预约首次免费课程
- 用户查看其他学生的评价反馈

---

## 3. 页面结构与功能说明

### 3.1 页面结构

```
中文教师个人网页
├── 首屏 Hero
├── 关于我（À propos）
├── 课程介绍（Premier cours offert）
├── 教学方法（Ma méthode）
├── 学生评价（Témoignages）
├── 课程价格与预约（Tarif & réservation）
└── 页脚（Footer）
```

### 3.2 功能说明

#### 3.2.1 首屏 Hero
- 展示大标题：ouvrez une fenêtre sur un nouveau monde
- 展示副标题：Apprenez et comprenez mieux le chinois avec une méthode
- 提供行动按钮：🎓 1er cours offert – Réserver votre heure
- 点击按钮后页面滚动至「课程价格与预约」区块

#### 3.2.2 关于我（À propos）
- 采用两列布局
- 左列展示文字介绍：Originaire de Chine, j'enseigne le chinois en cours particuliers depuis près de 15 ans. Ancienne professeur vacataire à l'université et docteure en linguistique, je ne me contente pas de donner des leçons : Je vous explique le \"pourquoi\" derrière chaque règle. Mon approche vous aide à comprendre la logique du chinois (tons, caractères, grammaire) par rapport au français – pour apprendre solidement et durablement.
- 右列展示教师职业照片（图片URL：https://miaoda-conversation-file.cdn.bcebos.com/user-bpytt7ubbb40/app-bpytu3gjmzgh/20260518/WechatIMG35815.jpg）

#### 3.2.3 课程介绍（Premier cours offert）
- 展示标题：Vous hésitez à vous lancer dans le chinois ?
- 展示副标题：Ce cours d'1 heure (offert) n'est pas un \"ni hao\" classique. Je vous fais découvrir :
- 展示三点内容：
  - À quoi ressemble la grammaire chinoise
  - Comment fonctionnent les caractères
  - Pourquoi cette langue n'est pas aussi difficile qu'on le croit
- 展示结尾文案：Résultat : vous repartez avec une vision claire et la motivation pour démarrer.

#### 3.2.4 教学方法（Ma méthode）
- 展示标题：Ma méthode : comprendre plutôt que mémoriser
- 展示介绍文案：Je m'adresse à ceux qui ont besoin de saisir la logique d'une langue pour progresser. Avec mon regard de linguiste, je structure votre apprentissage autour de quatre piliers :
- 展示四个支柱：
  - Prononciation : Le système des tons
  - La formation des caractères
  - Les différences structurelles avec le français
  - La maitrise de la grammaire chinoise comme un jeu
- 展示结尾文案：Un seul but : vous faire aimer le chinois en le rendant accessible.

#### 3.2.5 学生评价（Témoignages）
- 展示标题：Ce que disent mes élèves
- 展示一条五星好评：⭐⭐⭐⭐⭐ \"Han m'a enfin fait comprendre la logique des tons. Je ne les apprends plus par cœur, je les comprends.\" — Marie, débutante

#### 3.2.6 课程价格与预约（Tarif & réservation）
- 展示价格信息：20€ / heure · Premier cours offert
- 展示课程形式：Cours en ligne par webcam · Tous niveaux
- 展示联系邮箱：msxiaohanchn@gmail.com
- 提供邮件链接按钮，点击后打开邮件客户端（mailto:msxiaohanchn@gmail.com）

#### 3.2.7 页脚（Footer）
- 展示联系邮箱：msxiaohanchn@gmail.com
- 展示简洁版权信息

---

## 4. 业务规则与逻辑

### 4.1 页面滚动规则
- 首屏行动按钮点击后，页面平滑滚动至「课程价格与预约」区块
- 支持用户手动滚动浏览各区块内容

### 4.2 邮件联系规则
- 点击邮件链接按钮或邮箱地址时，调用用户设备默认邮件客户端
- 收件人地址自动填充为：msxiaohanchn@gmail.com

### 4.3 响应式布局规则
- 移动端设备访问时，「关于我」区块的两列布局调整为单列垂直排列
- 其他区块内容自适应屏幕宽度，保持可读性

---

## 5. 异常与边界情况

| 场景 | 处理方式 |
|------|----------|
| 教师照片加载失败 | 显示占位图或空白区域 |
| 用户设备无邮件客户端 | 浏览器提示用户手动复制邮箱地址 |
| 移动端小屏幕访问 | 自动调整布局为单列，保持内容完整性 |

---

## 6. 验收标准

1. 用户访问网页，首屏展示大标题、副标题及行动按钮
2. 用户点击首屏行动按钮，页面平滑滚动至「课程价格与预约」区块
3. 用户向下滚动，依次浏览「关于我」「课程介绍」「教学方法」「学生评价」区块内容
4. 用户在「课程价格与预约」区块点击邮件链接按钮，打开邮件客户端并自动填充收件人地址
5. 用户使用移动端设备访问，页面自动调整为响应式布局，内容完整可读

---

## 7. 本期不实现功能

- 在线预约系统（日历选择、时间段预订）
- 用户注册与登录功能
- 后端数据存储与管理
- 在线支付功能
- 多语言切换功能
- 更多学生评价展示或评价提交功能
- 课程详情页或课程列表页
- 教师博客或文章发布功能
- 社交媒体分享功能
- 网站访问统计与分析
- 在线客服或聊天功能