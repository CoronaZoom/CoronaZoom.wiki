### Port : 3000
### URL : 코로나줌URL:3000

<hr>

### 🟪 국내 코로나 현황 가져오기
- GET /api/CoronaTotalStatus

### 🟪  지역별 코로나 현황 가져오기
- GET /api/CoronaCityStatus

### 🟪  확진자 정보 가져오기
- GET /api/ConfirmerInfo
- 조건 검색 : GET /api/ConfirmerInfo?Sex=[성별]&MinBirth=[생년최솟값]&MaxBirth=[생년최댓값]&MinDate=[기간최솟값]&MaxDate=[기간최댓값]&Status=[상태]

`ex) 전체 얻기
/api/ConfirmerInfo`

`ex) 모두 검색할 시
/api/ConfirmerInfo?Sex=F&MinBirth=1970&MaxBirth=1980&MinDate=2020-03-01&MaxDate=2020-05-31&Status=격리중`

`ex) 하나만 검색할 시
/api/ConfirmerInfo?Sex=F`



### 🟪  지역 정보 가져오기
- GET /api/RegionInfo

### 🟪  확진자 방문 장소 정보 가져오기
- GET /api/ConfirmerVisitedPlaces

### 🟪  근처 선별진료소 정보 가져오기
- GET /api/HospitalInfo