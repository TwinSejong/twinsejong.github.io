# 트윈 세종

[트윈 세종 열기](https://twinsejong.github.io/)

세종시 15개 행정동을 한 지형에서 둘러보는 시민 제작 3D 디오라마입니다. 시청이나 사업 시행자의 공식 서비스가 아닙니다.

![제천과 방축천이 만나는 지점을 트윈 세종에서 바라본 모습](./rivers.jpg)

## 눈과 비

[눈 내리는 이응다리](https://twinsejong.github.io/?weather=snow&season=winter#bridge/night) · [비 오는 천변](https://twinsejong.github.io/?weather=rain&season=summer#rivers/cam2)

상단 **날씨**(휴대전화의 구름 아이콘)에서 **맑음, 비, 눈**을 고르세요. 비와 눈은 세기를 세 단계로 바꿀 수 있습니다. 직접 고른 날씨는 시각과 계절을 바꿔도 유지됩니다. 일시정지를 누르면 눈·비가 멈추고 사진 저장에도 담깁니다.

**세종 날씨와 6시간 예보 → 현재 날씨와 예보 조회**에서 원하는 시각을 고르면 [Open-Meteo](https://open-meteo.com/en/docs)의 세종 중심부 격자 모델을 적용합니다. 강수확률만으로는 강수를 표시하지 않습니다. 눈이 쌓이는 모습은 연출입니다.

## 둘러보기

WebGL 2를 지원하는 브라우저로 `index.html`을 여세요. 화면 위 **장소 찾기**에서 **천변**, **국회**, **이응다리**, **나릿재마을**, **B0** 등을 검색할 수 있습니다. 휠을 굴리면 확대하고, 휠을 누른 채 끌면 시점을 바꿉니다. 휴대전화에서는 두 손가락으로 확대할 수 있습니다.

- **천변 산책**에서 방축천과 제천, 두 물길이 만나는 곳, 이응다리 양쪽, 금강 합류부를 볼 수 있습니다. 하천 폭, 수위, 식재와 사람의 움직임은 추정하거나 연출했습니다.
- **아파트**에서 동별 층수와 건축물대장 높이를 비교할 수 있습니다. 총 1,778개 주거동의 대장 높이가 있고, 지도에서 대응이 확인된 건물 847개에 높이를 연결했습니다. 이 중 390개 주거동은 두 집계에 모두 들어갑니다.
- **미래 풍경**에서 사업별 완공 가정을 확인하세요. 연도와 외관은 바뀔 수 있습니다. 교통과 유동인구는 시간대별 모의실험입니다. 이 정적 버전은 실시간 도로 속도와 버스 위치를 조회하지 않습니다.

## 자료와 표시 기준

공개 지도와 위성자료, 건축물대장, 교통 통계로 장면을 구성했습니다. 국토지리정보원 정사영상과 이 영상에서 추출한 좌표·도형은 사용하지 않습니다.

앱의 **자료**에서 기준일과 출처를 검색하고 가공 지도와 활용대장을 내려받을 수 있습니다. 활용대장 97건에는 용도가 다른 같은 자료, 미사용 자료, 아직 확보하지 못한 자료도 포함됩니다.

- OpenFreeMap © OpenMapTiles © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · 가공 지도 DB [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- [통계청 SGIS](https://sgis.kostat.go.kr) 행정동 경계 · [vuski/admdongkor](https://github.com/vuski/admdongkor) 가공 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [건축HUB 건축물대장](https://www.hub.go.kr/portal/opn/lps/idx-lgcpt-pvsn-srvc-list.do?opnLgcptTaskSeCd=03) · [한국부동산원 동별 정보](https://www.data.go.kr/data/15106866/fileData.do) · [행정안전부 자전거길](https://www.data.go.kr/data/3038533/fileData.do)
- [Copernicus DEM](https://registry.opendata.aws/copernicus-dem/) · Contains modified Copernicus Sentinel data 2026.

Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA. All rights reserved. The European Union and ESA accept no liability for any use of the Copernicus WorldDEM-30.
