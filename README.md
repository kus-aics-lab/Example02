# Multivariable Chain Rule Explorer

다변수 함수의 chain rule을 학생들이 직관적으로 이해할 수 있도록 만든 웹 기반 시각화 도구입니다.

## Overview

이 프로그램은 매개변수 `t`의 변화가 `x(t)`, `y(t)`를 거쳐 최종적으로 `z = f(x, y)`에 어떤 영향을 주는지 실시간으로 보여줍니다.

학생들은 다음 관계를 한 화면에서 함께 볼 수 있습니다.

`dz/dt = (∂z/∂x)(dx/dt) + (∂z/∂y)(dy/dt)`

## Features

- 다양한 표면 `f(x, y)` 선택
- 다양한 경로 `(x(t), y(t))` 선택
- `xy` 평면에서의 경로 이동 시각화
- 표면 위 점의 이동 시각화
- `∂z/∂x`, `∂z/∂y`, `dx/dt`, `dy/dt`의 실시간 계산
- 두 경로의 기여도를 막대 형태로 비교

## Files

- `index.html`: 브라우저에서 바로 실행 가능한 단일 파일 웹앱

## Run

별도 설치 없이 `index.html` 파일을 브라우저에서 열면 바로 실행됩니다.

## GitHub Pages Deployment

이 저장소는 정적 사이트이므로 GitHub Pages로 바로 배포할 수 있습니다.

배포 주소:
`https://kus-aics-lab.github.io/Example02/`

설정 방법:

1. 저장소의 기본 브랜치를 `main` 으로 사용합니다.
2. GitHub 저장소에서 `Settings > Pages` 로 이동합니다.
3. `Build and deployment` 의 `Source` 를 `GitHub Actions` 로 선택합니다.
4. 이 저장소에 포함된 [`deploy-pages.yml`](./.github/workflows/deploy-pages.yml) 워크플로가 `main` 브랜치에 푸시될 때마다 자동 배포됩니다.

배포 후 참고:

- 첫 배포에는 수 분 정도 걸릴 수 있습니다.
- 배포가 끝난 뒤에도 잠시 `404` 가 보일 수 있으며, 잠시 후 새로고침하면 열립니다.
- 사이트가 루트가 아닌 `/Example02/` 경로에 배포되므로, 페이지 주소 끝에 저장소 이름이 포함되어야 합니다.

## Teaching Use

이 도구는 다음과 같은 수업 활동에 활용할 수 있습니다.

- 학생들에게 먼저 `dz/dt`를 예상하게 하기
- 각 항의 기여도가 어떻게 합쳐지는지 확인하기
- 표면은 같고 경로만 바꿨을 때 결과가 어떻게 달라지는지 비교하기
- 경로는 같고 표면만 바꿨을 때 편미분의 역할을 비교하기

## Goal

학생들이 chain rule을 단순한 공식 암기가 아니라, 변화가 여러 경로를 통해 전달되는 구조로 이해하도록 돕는 것이 목표입니다.
