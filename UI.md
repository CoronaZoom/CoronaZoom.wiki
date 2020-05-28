# 테이블 정보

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