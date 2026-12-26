# 카페인·수면 기록 및 분석 앱

## GitHub + Streamlit Community Cloud 배포
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 폴더 안의 세 파일을 저장소 최상위(root)에 업로드합니다.
   - `caffeine_app.py`
   - `requirements.txt`
   - `README.md`
3. Streamlit Community Cloud에서 해당 GitHub 저장소를 연결합니다.
4. Main file path를 `caffeine_app.py`로 지정하고 Deploy를 누릅니다.

## 로컬 실행
```bash
pip install -r requirements.txt
streamlit run caffeine_app.py
```

## 수정 사항
- 새 음료를 추가하거나 음료 종류를 바꾸면 기본 카페인 함량이 입력됩니다.
- 매번 기본값으로 덮어쓰지 않아 직접 수정한 함량이 유지됩니다.
- 2단계 입력 행의 수량 × 1회 카페인 함량이 총량에 반영됩니다.
- 3단계 분석에서도 같은 입력값으로 총 섭취량과 잔여 카페인을 계산합니다.

교육·프로젝트 시연용 앱이며 의학적 진단이나 안전성 판정 도구가 아닙니다.
