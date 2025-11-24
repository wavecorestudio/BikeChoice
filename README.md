# 🏍️ RIDER'S CHOICE (AI 바이크 추천 키오스크)

> **국토교통부 등록 데이터 기반, 사용자 맞춤형 모터사이클 추천 서비스**
> **Live Demo:** [https://wavecorestudio.github.io/BikeChoice/](https://wavecorestudio.github.io/BikeChoice/)


![CBR-1000RRR](https://github.com/user-attachments/assets/0e54a123-6cac-4c18-864c-08502c09dc33)

## 📖 Project Overview

**RIDER'S CHOICE**는 사용자의 면허 종류, 선호하는 라이딩 스타일, 브랜드 선호도, 예산 등을 종합적으로 분석하여 최적의 바이크를 추천해 주는 **인터랙티브 웹 키오스크**입니다.

단순한 필터링을 넘어, 국토교통부 이륜차 등록 통계 데이터를 기반으로 한 **'인기도(Popularity Score)' 알고리즘**을 적용하여 신뢰도 높은 추천 결과를 제공합니다.

## ✨ Key Features

### 1. 🎨 Neumorphism UI Design
- **Soft UI:** 빛과 그림자를 활용한 깊이감 있는 뉴모피즘 디자인 시스템 구축.
- **Micro-Interactions:** 버튼 클릭, 카드 선택 시 부드러운 인터랙션과 애니메이션 제공.
- **Responsive Layout:** 모바일(세로), 태블릿, 데스크탑(가로) 등 모든 디바이스에 최적화된 반응형 웹.

### 2. 🔍 Smart Recommendation System (4-Step)
- **Step 1 (License):** 보유 면허(2종 소형/원동기)에 따른 배기량 필터링.
- **Step 2 (Style):** 그랜드 투어, 스피드, 오프로드, 클래식 등 라이딩 성향 분석.
- **Step 3 (Brand):** 혼다, 야마하, BMW, 할리데이비슨 등 16개 글로벌 브랜드 멀티 셀렉트.
- **Step 4 (Budget):** 신차 구매 예산 범위 설정.

### 3. 📊 Data-Driven Ranking
- **Real Data Integration:** 국토교통부 이륜차 등록 데이터를 매핑하여 실제 시장 인기도 반영.
- **Detailed Specs:** 연비, 출력, 무게, 주요 기능(ABS, TFT 계기판 등) 상세 스펙 제공.

## 🛠 Tech Stack

| Category | Technology |
| :--- | :--- |
| **Core** | HTML5, CSS3 (Flexbox/Grid/Variables) |
| **Scripting** | Vanilla JavaScript (ES6+) |
| **Styling** | Neumorphism Design System, CSS Animations |
| **Data** | JSON (Gov Data Mapping) |
| **Deployment** | GitHub Pages |

## 📂 Project Structure

```bash
BikeChoice/
├── index.html          # Main Application Structure
├── data/
│   └── bike-gov-data.json  # Government Registration Statistics
├── assets/
│   └── images/         # Brand Logos & Bike Images
└── README.md           # Project Documentation
