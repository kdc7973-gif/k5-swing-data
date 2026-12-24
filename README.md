# k5-swing-data

K5 스윙 학습봇 미니앱이 읽는 **공개 숫자 JSON 미러**입니다.

- 코드·전략 로직·계정 정보·개인정보는 전혀 없습니다.
- 매매 기록(`ledger`), 후보(`candidates`), 그림자 매매(`shadow`), 학습 상태(`learning`), 글로벌 시장 지표(`global_market`), 실행 상태(`status`) 6개 숫자 JSON만 들어 있습니다.
- 미니앱 백엔드는 `https://raw.githubusercontent.com/kdc7973-gif/k5-swing-data/main/{name}.json` 에서 토큰 없이 읽습니다.
- 원본(비공개): `kdc7973-gif/k5-swing-bot` 의 `data/` 폴더가 자동 실행 때마다 이곳으로 복사됩니다.

> 투자 권유나 실제 주문이 아닌, 모의투자 학습 기록입니다.
