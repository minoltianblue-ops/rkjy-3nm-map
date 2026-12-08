# Yeosu Airport (RKJY) — 3 NM Micro-Voxel Map

여수공항(ICAO: `RKJY`, IATA: `RSU`)과 반경 3 NM 영역을 고해상도 단일 판형 마이크로복셀로 구현한 인터랙티브 3D 웹 지도입니다.

- **라이브 보기**: https://minoltianblue-ops.github.io/rkjy-3nm-map/
- **주의**: 시각화 전용 산출물이며 실제 항공기 운항, 측량 또는 항법 판단에 사용할 수 없습니다.

## 주요 구성
- **범위 및 해상도**: ARP(`34°50′32″N 127°37′02″E`, 표고 `16 m`) 중심 반경 3 NM(`±5,556 m`), 6 m 네이티브 / 12 m 모션 LOD, 1 m 수직 해상도 (`×1` 기본 / `×2` 전환)
- **공항 배치**: 대한민국 eAIP AIRAC 2026-11-25 (`RKJY AD 2.2–2.20`, `AD CHART 2-1/2-3`) 기준 활주로 17/35(`2,100 × 45 m`), 평행·연결 유도로 P/A/B/C/G, 계류장 1·2·3 및 Spot 1–5, 접근등(`RWY 17 ALSF-I 750 m`, `RWY 35 SSALF 420 m`), 양측 PAPI, 항행안전시설(`VOR/DME YSU`, `ILS 17 IYSO`, `ILS 35 IYSU`)
- **청사 및 공항 시설**: 여객청사, 탑승교 2기, 관제탑·비행장등대, 한국공항공사 여수사무동, MET/ARO, 소방대 및 해경 격납고·G 계류장
- **주변 지형 및 해안**: 광양만·여수 해안선과 갯벌, 주변 산지·도로망 및 장애물 제한 표면(OLS) 기준을 반영한 주변 시가지·산단 절차 건물

## 출처 및 라이선스
- 대한민국 항공정보포털시스템(KOCA AIM) eAIP RKJY (AIRAC 2026-11-25)
- 지형 표고: Mapzen / AWS Terrain Tiles (Skadi SRTM 1″)
- 토지피복: ESA WorldCover 2021 v200 (© ESA WorldCover project 2021 / Copernicus Sentinel data, CC BY 4.0)
- 도로·해안·수계: © OpenStreetMap contributors (ODbL 1.0)
- 청사 외곽·유도로 대조: 국토교통부 V-World 건물통합정보(`LT_C_BLDGINFO`)·항공영상
- 3D 렌더링: Three.js (MIT License, HTML 번들 내 전문 포함)
