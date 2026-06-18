# Project Overview

## Introduction

본 프로젝트는 FUSE 기반 실시간 파일 보호 시스템으로, 랜섬웨어와 같은 파일 기반 공격으로부터 사용자 데이터를 보호하기 위해 개발되었다. 경량 탐지, 머신러닝 기반 위험도 분석 및 위험도별 방어 정책을 통해 파일 손상을 최소화하며, 기존 EDR 시스템을 보완하는 파일 보호 계층을 제공한다.

---

## Motivation

랜섬웨어와 같은 파일 기반 공격은 탐지 이후에도 파일 손상을 초래할 수 있다. 본 프로젝트는 기존 EDR의 한계를 보완하기 위해 FUSE 기반 파일 보호 계층을 구축하고, 실시간 위험도 분석과 방어 정책을 통해 파일 손상을 최소화하는 것을 목표로 한다.

---

## Objectives

본 프로젝트의 목표는 다음과 같다.

- 파일 시스템 수준에서 실시간 행위 감시
- 다양한 탐지 기법을 통한 악성 행위 탐지
- 머신러닝 기반 위험도 분석
- 위험도별 대응 정책 수행
- LLM 기반 행위 분석 및 사용자 설명 제공

---

## Key Features

### Honeypot Detection

허니팟 파일에 대한 접근 여부를 감시하여 악성 행위를 탐지한다.

### Extension Detection

비정상적인 확장자 변경을 탐지하여 랜섬웨어 행위를 식별한다.

### High Entropy Detection

파일 엔트로피 변화를 분석하여 암호화 행위를 탐지한다.

### ML-based Risk Analysis

추출된 특징을 바탕으로 머신러닝 모델을 이용해 위험도를 분석한다.

### Defense Policy

위험도에 따라 경고, 차단, 격리 등의 대응 정책을 수행한다.

### LLM-based Behavior Analysis

탐지된 행위를 자연어 형태로 분석하여 사용자에게 설명한다.

---

## Development Environment

| Category | Technology |
|------------|------------|
| Language | Python |
| File System | FUSE |
| Operating System | Linux |
| AI | OpenAI API |
| Machine Learning | Scikit-learn |
| Version Control | Git / GitHub |

---

## Expected Contributions

- 파일 시스템 수준의 실시간 악성 행위 탐지
- 행위 기반 보안 기술 연구에 기여
- 머신러닝과 LLM을 활용한 파일 보호 시스템 구현
- 오픈소스 기반 보안 소프트웨어 발전에 기여