# 파일 목록
## html
- index.html: 국내 코로나 현황 [Main]
- Region.html: 지역별 코로나 현황
- Town.html: 우리동네 코로나 현황
- Bootstrap_index.html: 부트스트랩 index (참고용)
## js
- card.js: 감염 현황 카드 JSON 파싱 [index.html, Region.html에서 사용]
- dotmap.js: JSON 파싱 + 점 찍기 [index.html에서 사용]
- polygon.js: JSON 파싱 + 행정구역 폴리곤 그리기 [Region.html에서 사용]
- getCurrendPosition.js: 현재 위치의 위도, 경도 받아오기 [Town.html에서 사용]
## Resources
- jquery.ajax-cross-origin.min.js: 크롬 CORS 정책 해결 위한 코드


**나머지는 부트스트랩 파일입니다.**

***

# 테이블 정보 (참고용으로 위키에 써뒀어요)

## CoronaTotalStatus [전체 결과]
- ID
- UpdateDateTime
- TotalCase //전체결과
- TotalRecovered //격리해제수
- NowCase //격리자수
- TotalDeath //총사망자수
- NowChecking},...] //검사진행수

## ConfirmerInfo 확진자 정보
- C_id
- Status
- Birthyear
- Sex
- R_if
- InfectionRoute
- H_id
- UpperRegld
- ConfirmDate},...]

## RegionInfo 지역정보
- R_id
- City
- County},...]

## ConfirmerVisitedPlaces 확진자 방문장소 정보
- P_id
- C_id
- VisitDate
- Lat /위도
- Lon /경도
- AdditionalInfo},...]

## HospitalInfo 선별진료소 정보
- H_id //
- H_name
- R_id
- Phone
- SignCode},...]