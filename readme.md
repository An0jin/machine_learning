# 2030년 경제 성장률 예측 프로젝트

## 프로젝트 목표

이 프로젝트는 바이브 코딩 기법으로 과거 경제 성장률 데이터를 바탕으로 2030년의 경제 성장률을 예측하는 머신러닝 모델을 개발하고 시각화하는 것을 목표로 합니다.

## 데이터 설명

- **데이터 출처**: [대한민국 경제 성장률 데이터](https://www.index.go.kr/unify/idx-info.do?idxCd=4201 "출처")
- **주요 컬럼**:
  - `연도`: 1954년부터 2024년까지의 연도
  - `경제 성장률`: 해당 연도의 경제 성장률 (%)

## 기술 스택

- Python 3.8+
- pandas: 데이터 처리
- numpy: 수치 계산
- scikit-learn: 머신러닝 모델링
- matplotlib: 데이터 시각화
- koreanize_matplotlib: 한글 폰트 지원

## 파일 구조

```
machine_learning/
├── main.ipynb              # 주요 분석 코드 (주피터 노트북)
├── 경제 성장률 데이터.xlsx   # 원본 데이터
├── 대한민국_경제_성장률_보고서.docx   # 보고서
├── plot.png   # 그래프
└── README.md               # 프로젝트 설명 문서
```

## 사용 방법

1. 필요한 라이브러리 설치:

   ```bash
   pip install pandas numpy scikit-learn matplotlib koreanize_matplotlib openpyxl
   ```
2. Jupyter Notebook 실행:

   ```bash
   jupyter notebook main.ipynb
   ```
3. 노트북의 셀을 순서대로 실행하여 결과 확인

## 분석 내용

- **사용 모델**: 2차 다항 회귀 (Polynomial Regression)
- **예측 결과**: 2030년 경제 성장률은 약 -2.96%로 예측됨

## 참고 사항

- 본 프로젝트는 교육 목적으로 제작되었습니다.
- 예측 결과는 참고용이며, 실제 경제 상황과는 차이가 있을 수 있습니다.
- 모델의 정확도는 사용된 데이터의 범위와 품질에 따라 달라질 수 있습니다.

## 라이선스

이 프로젝트는 수행평가 용도로 자유롭게 사용하실 수 있습니다.
