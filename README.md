# Sentiment-Analysis

### 1. 프로젝트 개요
'한국어 혐오 발언 데이터'를 이용해 LightGBM 모델을 학습시켜, 최종적으로 **야구 경기 예측 댓글**의 긍정/부정 감성을 예측하는 것을 목표로 합니다.
<br>

### 2. 사용 데이터셋
#### Korean Hate Speech Dataset: https://github.com/kocohub/korean-hate-speech

한국어 온라인 댓글의 혐오 발언 여부를 분류하는 데이터셋입니다.
<br>
모델 학습에는 **'train.tsv'** 데이터셋의 **'hate' 컬럼**을 사용했으며, 'none' 값은 **긍정**으로, 'offensive'와 'hate' 값은 **부정**으로 레이블링하여 모델링을 진행했습니다.
<br>

### 3. 최종 결과
<img width="938" height="387" alt="image" src="https://github.com/user-attachments/assets/5b1dc448-dc42-401d-aa8c-0529063a56ff" />
