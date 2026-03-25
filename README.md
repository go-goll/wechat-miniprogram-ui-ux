# WeChat Mini Program UI/UX Skill

一个面向 Codex 的微信小程序 UI/UX 技能包，用于设计、实现、优化和评审微信小程序界面。

A Codex skill for designing, implementing, refining, and reviewing WeChat Mini Program interfaces.

## Overview | 简介

这个 skill 结合了两类能力：

- 微信小程序官方设计原则与平台约束
- 借鉴 `ui-ux-pro-max` 的轻量设计系统工作流
- 面向移动端小程序的 anti-pattern 过滤
- 面向生产页面的状态与交付检查清单

This skill combines:

- WeChat Mini Program design principles and platform constraints
- A compact design-system workflow inspired by `ui-ux-pro-max`
- Anti-pattern filtering for mobile-first mini program UI
- A delivery checklist for production page states and interaction quality

## What It Is For | 适用场景

适用于以下工作：

- WXML / WXSS / JS 页面设计与实现
- 页面重构、视觉整理、交互优化
- 菜品详情、列表页、表单页、管理页等典型小程序页面
- 小程序 UI/UX 评审与可用性问题排查
- 小程序项目的页面设计系统约束

Use this skill when working on:

- WXML/WXSS/JS mini program pages
- page redesigns and visual cleanup
- detail pages, lists, forms, management screens
- UI/UX reviews for mini program usability issues
- design-system decisions for a mini program codebase

它面向微信小程序，不是通用网页 UI 规范。

It is intended for WeChat Mini Program work specifically, not generic web UI work.

## What It Enforces | 设计约束

这个 skill 会推动产出符合以下方向：

- 页面目标清晰
- 每个主要区域只有一个主操作
- 优先保证移动端层级、阅读节奏和点击舒适度
- 明确处理加载、空态、错误态、权限态
- 固定底部操作栏考虑安全区
- 视觉上更像微信小程序，而不是移植网页落地页

The skill pushes work toward:

- one clear page purpose
- one dominant action per major section
- mobile-first hierarchy and tap comfort
- explicit loading, empty, error, and permission states
- safe-area aware bottom actions
- visuals that feel native to mini programs instead of transplanted web landing pages

## Structure | 目录结构

```text
wechat-miniprogram-ui-ux/
├── README.md
├── SKILL.md
└── references/
    ├── design-system-pattern.md
    └── wechat-design-principles.md
```

## References | 参考来源

- 微信小程序官方设计指南
  `https://developers.weixin.qq.com/miniprogram/design/`
- `ui-ux-pro-max-skill`
  `https://github.com/nextlevelbuilder/ui-ux-pro-max-skill`

## How It Works | 工作方式

这个 skill 引导 agent 按下面顺序工作：

1. 识别页面类型、用户目标和状态复杂度
2. 读取小程序设计原则与轻量设计系统参考
3. 定义页面意图、信息层级、视觉方向和状态覆盖
4. 使用小程序原生模式在 WXML/WXSS/JS 中实现
5. 交付前按小程序专项清单复核

The skill guides the agent through this order:

1. Identify page type, user goal, and state complexity.
2. Read mini program design constraints and compact design-system guidance.
3. Define page intent, hierarchy, visual direction, and states.
4. Implement with mini program-native patterns in WXML/WXSS/JS.
5. Review against a mini program-specific checklist before delivery.

## Typical Output | 典型输出结构

处理具体页面任务时，skill 会优先围绕以下顺序组织思考：

1. 页面意图
2. 主操作
3. 内容层级
4. 状态覆盖
5. 视觉系统
6. 交互细节

For a page task, the skill steers the agent to think in this order:

1. Page intent
2. Primary action
3. Content hierarchy
4. State coverage
5. Visual system
6. Interaction details

## Example Use Cases | 使用示例

- 将菜品详情页重构为更符合微信小程序习惯的详情页，并避免加载失败时白屏
- 将冗长表单拆成更适合手机端的分组结构，并补充校验与反馈
- 审查管理页中的权限表达、危险操作区分和状态覆盖
- 为一个小程序项目建立统一但不过度网页化的界面风格

- Redesign a dish detail page so it feels native in WeChat and never blanks on load failure.
- Refactor a long form into clearer mobile sections with better validation and feedback.
- Review a management screen for permission clarity, destructive action safety, and state handling.
- Create a consistent visual direction for a mini program without overusing web-only effects.

## Notes | 说明

- 这个仓库只包含 skill 本身，不包含演示应用
- 该 skill 优先适配 Codex 本地 skills 工作流，但其中的规则也可复用于其他 agent 场景

- This repo contains the skill itself, not a demo app.
- The skill is optimized for Codex-style local skills, but the guidance is reusable in any agent workflow.
