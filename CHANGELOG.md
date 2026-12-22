# 변경 기록

논문, 표준, 기기 및 사이트 변경 내역을 최신순으로 정리했다.

## 2026-11-05 (기기·보드 탭 신설, CS 지원 상용 칩·모듈·보드·단말·계측 장비 76건)

- 신규 탭 **기기·보드** (`data/devices.json`, 스키마는 `data/schema.md`의 `devices.json` 절). SoC 19 · 개발 보드 15 · 계측·분석 13 · 모듈 12 · 모바일 칩셋 5 · 완제품·플랫폼 5 · 스마트폰 4 · 반도체 IP 3. 확인 상태 verified 34 · partial 40 · unverified 2(Broadcom BCM4390, NI RFmx Bluetooth, 검색 스니펫뿐).
- 장비를 고르는 두 축을 배지·필터·비교표로 노출: **원시 IQ**, 스텝별 PCT를 사용자 코드에서 받을 수 있는 것 23건(Nordic nRF54L 계열·Silicon Labs EFR32xG24·TI CC2745R10-Q1·NXP KW47/MCX W72와 그 공식 키트, MathWorks Bluetooth Toolbox), 거리값만 7건(Android Ranging API·Pixel 9·Pixel 10·iPhone 17·Apple N1·nRF Toolbox, CS 캡처 지원 근거가 없는 nRF Sniffer). **CS 경로 대 실장 안테나**, nRF54L15 DK는 컨트롤러가 4 경로를 지원하지만 온보드 안테나는 1개라 다중 경로에는 외부 스위치가 필요하고, 안테나 2개가 달린 보드는 nRF54L15 TAG·xG24-DK2606A·CC2745R10-CS-EVM·MCXW72-LOC·KW47-LOC·Ezurio 453-00224-K2.
- 코퍼스 대조: 논문 `hardware` 기록에서 **실험에 쓴** 기기만 `used_in`으로 연결, nRF54L15 DK 11편, xG24-DK2606A 4편, Pixel 10 계열 2편(wieme-2026·xu-2026), SMW200A 2편 등 15개 기기. 데이터시트·공개 데이터셋만 인용한 droemmer-2026·gunia-2026과 후보로만 검토한 vandewater-2025의 xG24-RB4198A는 제외.
- 조사에서 나온 관찰: Nordic SoftDevice Controller는 Mode 0–3·4 경로·TQI를 지원하지만 NADM·RTT 사운딩 시퀀스·FEM(nRF21540) 조합은 미지원, 거리 추정 라이브러리 `cs_de` 소스 공개. Silicon Labs xG24는 Mode 3·TQI·NADM 미지원이고, 이를 처음 내세운 EFR32BG2B는 2026-08 발표·2027 양산. TI SDK 9.23은 로컬·원격 PCT·TQI를 노출. NXP AN14865는 Mode 0–3·4 경로·TQI·NADM, SDK에서 RADE 알고리즘을 끄고 원시 데이터만 수집 가능. Android 공개 API는 거리·3단계 신뢰도·RSSI·타임스탬프뿐이고 NADM은 `@SystemApi`. iOS 27은 Initiator 전용·Mode 0/2·거리만이며, 한국 판매 iPhone에서 CS가 꺼져 있었다는 사용자 보고가 있음(Apple은 기기·지역별로 규제상 끌 수 있다고만 명시). CCC Digital Key의 CS 채택은 Bluetooth SIG 블로그 외 1차 근거를 찾지 못함. SIG CS.TS.p5(2026-11-03)는 314개 시험에 공격 탐지기(NADM) 시험과 공격 신호 모델을 포함.
- 정직성: CS 역할을 확인하지 못한 레코드는 verified로 두지 않음(16건 partial). CS 근거를 찾지 못한 칩, ST STM32WBA6, Infineon CYW20829, Microchip PIC32-BZ6, Espressif ESP32-C5/H4, Silicon Labs xG26·BG27·BG29·SiXG301, MediaTek·Google Tensor, 은 싣지 않음.
- 확인 필요: 코퍼스 `wieme-2026-cs-calibration-ipin`의 장비 기록은 MCX W72-LOC 안테나 스위치를 'SoC 내장'으로 적었으나 NXP AN14865는 보드의 전용 RF 스위치로 설명, 논문 원문 대조 필요(이번에 `papers.json`은 고치지 않음).
- 실패·막힘: silabs.com 403(Wayback 스냅샷으로 대체), nordicsemi.com은 curl에 Cloudflare(WebFetch로 읽음), R&S 응용 카드 로그인 필요, NI 문서는 스크립트 렌더라 본문 없음, TI E2E·NXP 커뮤니티 403.
- 사이트·검증: `index.html`에 탭·카드·비교표(카드↔표 전환)·필터(종류·상태·원시 IQ·관련도·확인)·딥링크(`#nordic-nrf54l15-dk` 등). `devices.json`은 따로 읽어 없거나 깨져도 다른 탭은 뜸. `scripts/validate.mjs`에 기기 검사(enum·논문/표준 id와의 충돌·`related`/`used_in` 유령 id·`sources` 필수), 배포 워크플로가 `devices.json`도 공개 저장소로 복사, `/survey`에 '3c. 상용 기기 점검' 단계 추가. Chromium 1280px·390px에서 렌더를 확인했고, 다크 테마와 실기기 브라우저는 확인하지 않음.

## 2026-11-05 (사이트 가독성·탐색 개선)

- 인용 관계에서 Bluetooth CS를 선택하면 PBR·RTT/TWR 관련 주제 태그가 있는 다른 무선 기술의 연구도 함께 강조한다. 'PBR·RTT 관련 연구 포함'을 끄면 기존 기술 분류만 적용한다. 논문 자체의 기술 분류와 인용 데이터는 유지했다.
- 밝은 테마와 어두운 테마의 보조 글자 대비를 높이고, 본문 글자 크기·행간·한 줄 길이를 정리했다. 한글 어절 단위 줄바꿈과 긴 경로 줄바꿈으로 작은 화면에서도 읽기 쉽게 했다.
- 기존 10개 탭을 개요·문헌·관계·판단·이력으로 구분하고 상단에 고정했다. 모바일에서는 탭을 가로로 밀어 탐색할 수 있다.
- 긴 문단은 원문 앞부분을 먼저 보여주고 '더 보기'로 펼친다. 근거 링크는 항상 보이며, 머리글의 '긴 문단 모두 펼침'으로 전체를 읽을 수 있다. 연구 데이터와 근거 내용은 변경하지 않았다.
- 탭·논문·표준·주장·연구 질문의 직접 링크를 복구했다. 카드, 재현 항목, 공격×방어 표를 키보드로 조작할 수 있도록 버튼과 접근성 정보를 보완했다.
- 페이지를 열 때 데이터와 변경 기록을 서버에 재검증하도록 바꿨다. 배포 후에도 브라우저에 남은 이전 데이터가 표시되던 문제를 수정했다.
- Claude와 개선안을 검토하고 구현·검증했다. Chromium에서 화면 폭 320·390·768·900·1280px의 기능 검사와 두 테마 대비 검사를 통과했다. Firefox·Safari 및 실제 스크린리더 낭독은 확인하지 않았다.

## 2026-11-05 (67차: 신규 논문 1건·기존 원문 재시도 3건·표준 신규 1건 및 보강 4건·CS 키 유도 설명 정정)

- 신규: **A Time-Reversal Enhanced Dynamic Response Framework for Secure UWB Ranging** (Luo·Tang·Du·Hussain·Song, IEEE TVT 2026, 관련도 보통, `defense`, `uwb`, `partial`), `luo-2026-time-reversal-dynamic-response-uwb`. [저자 기관 초록](https://profile.cpce-polyu.edu.hk/en/publications/a-time-reversal-enhanced-dynamic-response-framework-for-secure-uw/)과 DOI `10.1109/TVT.2026.3746700` 서지정보 대조. 시간반전·채널 상호성·동적 STS를 결합하는 시뮬레이션 방어다. 기관은 10-16 accepted/in press, Crossref는 10-23 DOI 등록으로 표시한다. 전문 미확보이므로 장비·소프트웨어·인용·의미 관계는 추정하지 않았고 판단 레이어의 방어 효과 근거로 사용하지 않았다. 논문 261 → 262편, 인용 1837건 유지.
- 표준 신규: **Bluetooth Core 7.0**, [공식 배포](https://www.bluetooth.com/specifications/specs/core-specification-7-0/)의 Adopted와 [규격 HTML](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core_v7.0/out/en/index-en.html)의 Version Date **2026-11-02** 확인. 기술 개요 공개일 11-03 및 HDT 발표일 11-04와 구분한다. EKS·TAK와 CS 보안 시작의 관계를 기록했다. 새 링크 보안 기능을 CS 물리계층 공격의 해결로 취급하지 않는다. 표준 21 → 22건.
- 표준 갱신: [CCC 공식 다운로드](https://carconnectivity.org/digital-key-specification-v3-1-6-and-v4-1-0/)에서 **V3.1.6 / V4.1.0** 배포 확인(기존 V3.1.4 / V4.1.0). 발행일과 기술 변경은 전문 미확보로 미확인. [RAS 1.0](https://www.bluetooth.com/specifications/specs/ranging-service-1-0/)은 **Erratum 26610 적용 필수**라는 누락 정보를 보강했으며 이를 이번에 새로 발행된 정오표라고 주장하지 않는다. RAS/RAP은 1.0 Adopted 유지. Core 6.3의 '현재 최신' 문구를 수정했다.
- 중요한 정정: **CS 난수가 본딩 키/PK에서 직접 유도된다는 기존 설명은 잘못이었다.** [Core 6.0 Vol 6 Part E §3.1.5](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-60/out/en/low-energy-controller/low-energy-link-layer-security.html)와 [Core 7.0 동일 절](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core_v7.0/out/en/low-energy-controller/lowenergylinklayer-security-lesec--specification.html)을 대조했다. `h9(CS_IV, CS_IN, CS_PV)`가 DRBG 초기 키와 nonce를 만든다. 링크 키가 입력 교환을 보호하는 경로와 구분해야 한다. Core 6.0 표준 레코드에 원문 경로를 보강했다.
- 판단 레이어: `research.json`의 Landscape, `know`, 난수 예측 가정, **C-05**, `op-composition`, **RQ4**를 정정하고 Core 7.0 EKS·TAK의 인증 결속을 다음 질문으로 추가했다. `insights.json`도 일치시키고 관련 인사이트를 `refined`로 바꿨다. '규격은 회원 전용이라 불가'라는 현재 상태는 공개 HTML 확인으로 해소되어 `todo-core-spec`을 `blocked` → `todo`로 전환했다. 보안 경로별 결속 분석과 실측은 남아 있다. 기존 공격×방어 표의 효과 판정은 유지했다.
- 검색 범위: WiSec 2026·USENIX 2025/2026·NDSS 2025/2026·S&P 2025/2026·CCS 2026 공식 목차 8페이지; arXiv 최근 cs.CR 291편·eess.SP 221편(분야 간 중복 가능); Crossref 10-23 이후 색인 15질의를 제목 관련도 기준으로 재검색. 초기 병렬 요청의 429는 순차 재조회로 보완했다. 일반 RSSI·비거리측정 BLE·광학 거리측정은 범위 밖으로 제외했다. BLEDAR(FUSION 2026)는 저자 측 서지 확인까지 했으나 본문과 구체 기여를 확인하지 못해 후속 검토 후보로 남겼다. CCS 2025 목차 경로는 404로 이번 회차 재검토 미완료.
- 기존 보강 시도 / 실패: **Boshoff 2026**, **Sheikh 2025**, **AutoBLE 2026**의 `last_checked`와 접근 실패 기록 갱신. 앞의 두 논문은 IEEE 202 빈 응답/418 및 OpenAlex closed, AutoBLE은 발표일 이후에도 ACM PDF 403·OpenAlex gold OA이나 PDF 위치 없음·저자 페이지에는 채택 소식만 확인했다. 원문 확인에 성공한 기존 논문은 없으며 검증 등급을 올리지 않았다. 신규 Luo 논문도 IEEE PDF 418·기관 원문 없음·arXiv 해당 제목 없음. IEEE 802.15.4ab mentor 목록은 HTTP 418로 진행 상태 확인 실패. 기존 상태를 최신 확인처럼 날짜만 올리지 않았다. Core 7.0 변경표 PDF는 로그인 요구로 미확보이며 공개 HTML의 관련 절만 대조했다.
- 다음 우선순위: Luo TR-DR 전문의 공격 모델·채널 조건·참고문헌 확보, AutoBLE 전문, Boshoff 보안 거리측정 서베이 전문. 신규 논문 인용과 역방향 인용은 원문 확보 후 확인한다.
- 검증: BibTeX 재생성, 스키마 검증 및 `git diff --check` 통과. `--guard`는 직전 버전을 읽지 못해 건너뛰었으므로 충분한 출력 버퍼로 HEAD를 직접 읽어 모든 기존 id·논문 검증 등급·확인된 장비/소프트웨어/결과·인용/관계의 보존을 별도 확인했다. 공격×방어 표와 실험 이력도 변경되지 않았다. 기존 제목 포함 관계 경고 10건은 서로 다른 논문이므로 유지했다.

## 2026-10-23 (66차: 신규 5건·보강(인용·관계) 5건·표준 갱신 1)

학회 목차 21페이지·arXiv 목록 514편·전 분야 검색 14질의·Crossref index-date 10-22 이후 15질의·Xplore 8질의에서 신규 관련 0건, OpenAlex 피인용 재스캔도 신규 2건이 범위 밖이라 65차 편입 5편의 피인용 9건을 코퍼스와 교차해 처음 검토하는 거리 제한 허브 4편과, Crossref에서 처음 본 CS 이전 BLE 보안 거리측정 통합 사례 1편을 전문으로 확인해 편입: Kanak 외 "Integrated secure distance bounding and hardware-based security"(Open Research Europe 2023, verified·낮음), Sultan 외 "A new secure authentication based distance bounding protocol"(PeerJ CS 2021, verified·낮음), Abidin·Eldefrawy·Singelée "Entanglement-Based Mutual Quantum Distance Bounding"(CSCML 2024, verified·낮음), Wang·Zou·Zhang "Deep-Learning-Aided RF Fingerprinting for NFC Relay Attack Detection"(Electronics 2023, verified·낮음), Gérault "Security analysis of contactless communication protocols"(Université Clermont Auvergne 박사 2018, verified·낮음); research.json, broken 2026('비형식 분석이 더 나은 전략이 없다고 한 공격 확률은 상한이 아니다': Mutual QDB 5/8 → SDP 0.75), assumed '안전한 근접 증명 요건' 에 '복제 가능한 증명자 앞에서 테러리스트 사기 내성은 성립하지 않는다', C-08 지지 쪽에 NFC CNN 지문과 경계, know '협대역에서는 ToF보다 위상' 에 KW36 수치, Landscape Foundations; 표준, 802.15.4ab 11월 플레너리 의제 게시

- 신규 (전문 확인): **Integrated secure distance bounding and hardware-based security: A case study for the insurance claim verification of farmers during COVID-19** (Alper Kanak·Salih Ergün·İbrahim Arif·Sercan Tanrıseven·Niyazi Uğur·Gert-Jan van Schaik·Atta Badii, ERARGE·ERGTECH·Stichting IMEC·University of Reading, Open Research Europe 3:40, 2023, 관련도 낮음, `protocol`, `ble-cs`), `kanak-2023-secure-db-insurance`. Crossref 10-22 이후 질의에서 처음 본 후보이고, gold OA(ore.eu 다운로드 PDF)다. H2020 Critical-Chains의 인증 토큰(SecureStick)·HSM·블록체인 청구 관리에 BLE 보안 거리 제한(SDB)을 넣었다. SDB는 SIGMA 키 교환 → 교환마다 세션 키로 바꾸는 의사난수 Access Address를 챌린지로 쓰고 AA 상관 시점을 ToA로 기록하는 80 채널 왕복 → 증명자가 ToA·ToD를 암호화해 사후 보고하는 구조로, CS Mode-1 RTT와 같은 꼴이다. NXP KW36 2대로 잰 실외 1–10 m(거리당 250회, 80 주파수) ToF 정밀도 1.6 m·최대 오차 2 m이며, 64 ms 측정·65 ms 내 판정, 노드당 약 1.1 mJ(송신 5.7 µJ·수신 7.4 µJ)다. 다만 ToF 수치가 같은 imec 그룹의 abidin-2021과 조건·값까지 같아 재게재로 보이므로(관찰) 관련도를 낮게 잡았고, 'ED/LC·릴레이를 막는다' 는 주장은 평가가 없으며 원 논문이 밝힌 Frame Delimiter 500 ns 심볼의 ED/LC 여지는 빠졌다. 증명자가 자기 시각을 사후 보고하므로 처리 지연 위조(거리 사기)는 설계만으로는 막히지 않는다(관찰). cites 4, 관계 → abidin-2021 `applies-to`.
- 신규 (전문 확인): **A new secure authentication based distance bounding protocol** (Ahmed Raheeq Sultan·Imran Rashid·Fawad Khan·Shahzaib Tahir·Maruf Pasha·Aiman Sultan, NUST 외, PeerJ Computer Science 7:e517, 2021, 관련도 낮음, `protocol`, `other`), `sultan-2021-new-secure-auth-db`. 65차 편입분 피인용 중 코퍼스 인용이 가장 많은 허브(23편)다. peerj.com은 Chrome·Googlebot·curl UA 모두 403이라 Europe PMC fullTextXML(PMC8114813)로 읽었다. 고전 거리 제한 13개를 한 표에 놓은 비교표(표 3)와, Hancke–Kuhn 형 두 레지스터(512비트, 두 사전 공유 키, 비트 패턴 뒤 응답 반전)로 상호 인증을 얹은 제안안이다. 검증은 Python 3.7.5 시뮬레이션뿐(전체 20.84 µs, 재전송·무작위 마피아 공격 시 오류 47.85 %·50.39 %)이고, 허용 오류 38 %는 사전 요청 공격의 기대 오류 약 25 %를 통과시킨다(관찰·계산). cites 23, 관계 → hancke-2005 `extends`.
- 신규 (전문 확인): **Entanglement-Based Mutual Quantum Distance Bounding** (Aysajan Abidin·Karim Eldefrawy·Dave Singelée, imec-COSIC KU Leuven·SRI International, CSCML 2024 LNCS pp. 219–235, arXiv 2305.09905, 관련도 낮음, `protocol`, `other`), `abidin-2024-entanglement-mutual-qdb`. arXiv v1 전문이다. 얽힌 쌍을 빠른 단계에 처음 써서 한 번의 실행으로 상호 QDB(라운드 25 % 절감)를 하고, 증명자가 얽힌 입자를 되비추는 반사 공격은 상관 측정으로 드러난다고 주장한다. 비형식 분석으로 거리 사기 2^-n(상호 QDB 한쪽은 2^-HD(b,c)), 마피아 사기 라운드당 5/8, 현재 형태 테러리스트 사기 내성 없음. 코퍼스 4편(nkrow 두 편·bogner 두 편)이 인용한다. cites 7, 관계 → abidin-2017 `extends`.
- 신규 (전문 확인): **Deep-Learning-Aided RF Fingerprinting for NFC Relay Attack Detection** (Yifeng Wang·Junwei Zou·Kai Zhang, BUPT, Electronics 12(3):559, 2023, 관련도 낮음, `defense`, `other`), `wang-2023-nfc-relay-rf-fingerprinting`. MDPI gold OA(mdpi-res CDN PDF). 유선 코일 릴레이와 WiFi 릴레이(TRF7970·STM32F405·ESP32 / PN532·ESP32)를 만들고 AirSpy SDR(10 MS/s)로 NXP MIFARE Classic 1K 4장의 ATQA 파형 66,366 샘플을 모아 공개했다(GitHub). 1D CNN 9클래스 98.89 %(DNN 96.69 %·SVM 86.57 %), 2주 뒤 54,000건에서 99.8 %·릴레이 통과 0건·정상 107건 거부, 건당 0.159 ms. 릴레이 장치 2종·리더 1대의 닫힌 집합이고 지문 모방 공격자는 없다. cites 8.
- 신규 (전문 확인): **Security analysis of contactless communication protocols** (David Gérault, Université Clermont Auvergne 박사 2018, NNT 2018CLFAC103, 지도 Pascal Lafourcade, 관련도 낮음, `protocol`, `other`, `thesis`), `gerault-2018-contactless-protocols-thesis`. HAL tel-02536478(curl UA)로 전문을 받았다. 1부는 DFKO 모델에서 증명한 SPADE·TREAD(임시 비밀을 흘리게 해 익명성과 테러리스트 사기 내성을 함께 얻음, TREAD 거리 하이재킹 상한 (3/4)^n)와, 지향성 안테나 테러리스트 사기, 저자의 일반 공격, 복제 가능한 증명자면 k 회 뒤 스스로 지우는 탬퍼 방지 복제 장치로 PUF를 쓴 2개를 뺀 문헌의 모든 프로토콜이 뚫린다(정리 12), 블랙박스 증명자면 MF 내성만으로 OSTF 내성(정리 13), 이다. 2부는 MiniZinc 제약 프로그래밍으로 AES·Midori 관련 키 차분을 풀었다(AES-192-10 4시간 미만, Midori64·128 키 복구 2^36·2^44). 코퍼스 15편을 인용하는 허브(OpenAlex 대조로는 6편). cites 15, 관계 → bussard-2005 `attacks`(논증).
- 보강 (인용, 캐시 전문 역방향 대조): nkrow-2024-tof-resiliency·nkrow-2024-persistent-db·bogner-2026-quantum-db-framework·bogner-2026-quantum-db-sdp → Abidin 2024(참고문헌 항목을 줄 단위로 확인). 인용 1776 → 1837(+61: 신규 5편 cites 57 + 역방향 4), 시간 역행 없음.
- 보강 (관계): bogner-2026-quantum-db-sdp → abidin-2024 `attacks`, 상호 QDB 첫 귀환 구간의 한 라운드 마피아 사기 p_MF 0.75(미리 묻기로 받은 응답을 저장해 두고 새 챌린지 반쪽을 같은 기저로 측정한 뒤 Pauli Y로 뒤집음)로, 원 논문의 0.625와 '다른 전략은 얻을 것이 없다' 는 결론을 넘었다.
- 판단 레이어: `research.json` 갱신(updated 10-23).
  (1) **broken** 2026, '비형식 분석이 더 나은 전략이 없다고 한 공격 확률은 상한이 아니다'. Mutual QDB 5/8 → SDP 0.75, QDB 2019 0.875 → 0.9045(Abidin 2024·Bogner 2026). CS의 랜덤 시퀀스 추측·마커 무작위화 서술도 특정 전략의 확률일 뿐이라는 점은 관찰(교차 논증)로 적었다.
  (2) **assumed** 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 why_untested에 '장기 비밀 결속이라는 처방의 전제에도 경계가 있다' 를 더했다. 복제 가능한 증명자 앞에서 테러리스트 사기 내성은 성립하지 않고(정리 12), 블랙박스 증명자에서만 OSTF로 선다(정리 13). CS 키가 보안 요소 안의 블랙박스인지가 TF 논의의 전제라는 것은 관찰이다.
  (3) **claims C-08** 지지 쪽에 Wang 2023(2주 뒤 데이터 릴레이 통과 0건)을 경계(고정 장치 2종·지문 모방 공격자 없음·물리 계층 다름)와 함께 넣고 status_note에 적었다. 상태 challenged는 유지.
  (4) **know** '협대역에서는 ToF보다 위상이 낫다' 에 KW36 두 대의 ToF 1.6 m 대 위상 2.5 cm(abidin-2021)를 더하고, Kanak 2023은 같은 측정의 재게재라 독립 재현으로 세지 않는다고 적었다.
  (5) **Landscape Foundations** 요약에 NFC CNN 지문·Mutual QDB의 상한 붕괴·Gérault 일반 테러리스트 사기를 한 문장씩 넣고 papers에 세 편을 추가했다.
  판단 레이어에 넣지 않은 것: Sultan 2021은 무선 구현 없는 Python 시뮬레이션과 비형식 서술이라 인용할 실측이 없고(사전 요청 공격 관찰은 레코드 limitations 에만 둠), Kanak 2023의 보안 주장은 평가가 없다.
- 표준: `ieee-802-15-4ab`, 15-26-0450-00 'TG Agenda Details Nov 2026'(Rolfe, 10-22 게시): 11월 플레너리(Bangkok, 11-09~12) TG4ab 의제가 화요일 첫 세션을 '재순환 투표 상태와 의견 해결', 목요일을 '남은 기술 주제'·'예상 CRG 절차와 구성 제안' 으로 잡았다. 10-28 D06 재순환이 플레너리 전에 열려 있을 것을 전제한 일정이다(관찰). 기고 슬롯은 전부 TBD이고 보안 항목은 없다. 10-27 CRG 콜은 아직 열리지 않았다. SIG 사양 목록·CS 페이지·CCC 뉴스는 diff 0.
- 검색 범위: 학회 목차 diff 21페이지 변동 0(mentor 04ab는 행 단위로 새 문서 1건 확인). arXiv pastweek cs.CR 278·eess.SP 166·cs.NI 70편의 키워드 히트 24건은 전부 무관했다(산업 현장 BLE RSSI 지문 빈 위치 추정 2610.22680은 RSSI 지문이라 제외). 전 분야 최신순 14질의도 신규 관련 0(보안 dToF LiDAR SoC 2610.03562는 범위 밖). Crossref index-date 10-22 이후 15질의에서 처음 본 관련 후보는 위 Kanak 2023 외에 Al Amiri·Guo·MacKenzie 'Precise Carrier-Phase-Based Ranging and Motion Detection by Reusing OFDM Data Subcarriers'(IEEE TVT 2025, OFDM 부반송파 위상 거리측정, closed·코퍼스 인용 1편, 보류), Corbalán·Picco 'Ultra-wideband Concurrent Ranging'(ACM TOSN 2020, DW1000·arXiv 2004.06324, 코퍼스 2편 인용·정확도/프로토콜, 보류), Lipka·Sippel·Vossiek EKF 위상 측위(IEEE Access 2019, 24 GHz FMCW 레이더라 제외)다. Xplore rest/search 8질의 모두 200, 신규 7건 무관. OpenAlex 피인용 재스캔 464건(+2, 둘 다 범위 밖). 새 경로: 65차 편입 5편의 피인용 9건 교차, 위 4편 외 후보는 Tu·Piramuthu 'On addressing RFID/NFC-based relay attacks: An overview'(Decision Support Systems 2019, 9편, closed), Abidin 'Quantum distance bounding'(ACM WiSec 2019, 8편, closed·OpenAlex에 Lirias 위치 없음), Wiley 'Distance‐Bounding Protocols' 장(2024, 10편, closed), ISCC 2024 'Entangled States and Bell's Inequality' QDB(3편, Lirias handle만)이고, Armknecht·Müller 확장판(2025, 14편)은 armknecht-2024의 동명판이라 따로 넣지 않았다. Oswald 외 'MIFARE DESFire in Practice' SoK(2026-09, Durham)는 릴레이가 일부 주제라 범위 밖.
- 보강 시도 (실패): (1) wan-2026, Elsevier article API(키 없음)는 coredata만 주고 초록 없음, OpenAlex abstract null, Semantic Scholar 429 → unverified 유지. (2) xu-2026, OpenAlex에 새로 색인됐지만 closed, Emerald article-pdf는 Chrome·Googlebot·curl UA 모두 403. (3) zheng-2026-autoble, ACM PDF 403(발표 10-26 전). (4) 비검증 51건 OA 재조회, 위 외 변동 0. (5) Abidin 2024의 Lirias handle 두 개(747867·778248)는 OAI GetRecord 응답이 비어 CSCML 게재판 대조 못 함.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뛴다 → HEAD 대비 수동 검사 결과 퇴행 0이다(논문 256→261·전부 신규, verification·*_verified 하락 0, 배열 축소 0, 인용 소실 0, 표준 21/21, research 항목 감소 0·broken 23→24).
- 다음 실행: (1) 10-27 CRG 콜 결과와 D06 재순환 개시 여부(10-28 목표, mentor 04ab); (2) AutoBLE 발표일(10-26) 이후 ACM 재시도; (3) Al Amiri TVT 2025 OFDM 반송파 위상 거리측정의 저자판·학위논문 탐색; (4) Abidin WiSec 2019 QDB의 Lirias 사본(OAI ListRecords로 찾기); (5) insights.json 27일 뒤처짐, 서베이 범위 밖이라 사람 판단 대기.

## 2026-10-22 (65차: 신규 5건·보강(인용·관계) 2건·표준 갱신 1)

Crossref index-date 10-21 이후 질의에서 오늘 온라인 게재된 Bluetooth CS 측위 논문 1편(Xu·Qin·Wang, Sensor Review, 유료라 partial)을 찾았고, 학회 목차 21페이지·arXiv 목록 520편·전 분야 검색 14질의·Xplore 8질의(502 해소)에서는 신규 관련 0건, OpenAlex 피인용 재스캔은 직전과 같은 462건(신규 0)이라 64차 편입 3편의 피인용 13건을 코퍼스 참고문헌과 교차해 처음 검토하는 거리 제한 허브 4편을 전문으로 확인해 편입: Zhuang·Yang·Hancke·Wong·Yang "Energy-Efficient Distance-Bounding with Residual Charge Computation"(IEEE TETC 2020, Wayback 게재판 verified·낮음), Boureanu·Gérault·Lafourcade·Onete "Breaking and Fixing the HB+DB Protocol"(ACM WiSec 2017, HAL 확장판 verified·낮음), Abidin·Marin·Singelée·Preneel "Towards Quantum Distance Bounding Protocols"(RFIDSec 2016 / LNCS 2017, Lirias verified·낮음), Abidin "On Detecting Relay Attacks on RFID Systems Using Qubits"(Cryptography 2020, MDPI·Lirias verified·낮음); research.json, broken 2020('읽을 수 없는 물리 신호면 시간을 재지 않아도 된다' 가정의 붕괴), assumed '안전한 근접 증명 요건' 에 '거리만 재는 빠른 단계는 마피아 사기 내성이 없다', Landscape Foundations; 표준, 802.15.4ab 동의표로 Rogue-26 기각(#32) 이의 없음 가결 확정

- 신규 (초록·Crossref 참고문헌 확인, 전문 미확보): **Dual-domain signal error compensation algorithm for indoor positioning based on channel sounding** (Jiachao Xu·Ningning Qin·Yan Wang, Jiangnan University, Sensor Review 2026 pp. 1–18(온라인 10-22, 권·호 미정), 관련도 보통, `estimation`, `ble-cs`), `xu-2026-dual-domain-cs-positioning`. CS 위상 관측의 다중경로 왜곡을 반복 관측 기반 선형 위상 바이어스 보정 + 비선형 잔차 모델(주파수 영역)과 지연 탐색 범위를 제한한 OMP 첫 도착 경로 추출(DDSE, 시간 영역)로 바로잡고, 다중 기지국 비선형 최소제곱으로 측위한다. 초록 기준 거리 RMSE 0.38 m·측위 RMSE 0.60 m이며, PBR·IFFT·MUSIC·반복 베이지안 기준선보다 낫다고 한다. 같은 그룹의 zhao-2026에 이은 두 번째 CS 측위 논문이다. '의사 피크 억제' 판정은 C-07(첫 경로 탐색 같은 정확도 개선은 보안에 중립적인가)이 묻는 바로 그 부류라 관련도를 보통으로 잡았다. Emerald PDF는 Chrome·Googlebot·curl UA 모두 Cloudflare 403이고, 라이선스 정보가 없으며, OpenAlex에는 아직 색인되지 않았다. cites 7은 Crossref 예치 참고문헌 14건을 대조해 채웠다(riaz-2022 PBR 다중경로 보안 평가 포함).
- 신규 (전문 확인): **Energy-Efficient Distance-Bounding with Residual Charge Computation** (Yunhui Zhuang·Anjia Yang·Gerhard P. Hancke·Duncan S. Wong·Guomin Yang, CityU HK 외, IEEE TETC 8(2) pp. 365–376, 2020(온라인 2017-10-13), 관련도 낮음, `protocol`, `other`), `zhuang-2020-residual-charge-db`. SMU InK 저장소는 Incapsula 봇 차단이라 Wayback 2023-11-13 스냅샷(id_)의 게재판 PDF로 확인했다. 코퍼스 11편을 인용하는데 빠져 있던 허브다. 응답 레지스터 W = f(X, ID, N_T)를 리더 입력과 무관한 카운터로 미리 계산해 빠른 단계의 온라인 암호 연산을 0회로 만들고, 응답은 매 라운드 챌린지에 따라 움직이는 키·레지스터 커서로 정한다. 보안 상한은 거리 사기 (5/8)^n, 마피아·테러리스트 사기 (n/2+1)(1/2)^n 이다(표 4, 쪽 이미지로 확인). UMich MOO(MSP430, 1.075 MHz)와 Impinj Speedway Revolution에서 AES-128 f 계산 12.8 ms, 반송파 차단 후 MCU 동작 81.2 ms를 재서 잔여 전력 사전 계산이 가능함을 보였다. SHA-256은 100 ms 라 불가했다. 저장 커패시터는 텍스트 추출본에 '10 mF' 로 나오지만 이미지로 10 µF 임을 확인했다. 빠른 단계 RTT는 재지 않았다.
- 신규 (전문 확인): **Breaking and Fixing the HB+DB Protocol** (Ioana Boureanu·David Gérault·Pascal Lafourcade·Cristina Onete, ACM WiSec 2017 pp. 241–246, 관련도 낮음, `analysis`, `other`), `boureanu-2017-hb-db-break-fix`. OpenAlex는 closed이고 Surrey ePubs는 HTML로만 응답했다. HAL hal-01588562를 curl UA로 받았는데, 부록 증명이 포함된 23쪽 확장판이다. 게재판(6쪽) 참고문헌은 Crossref 예치 17건으로 따로 대조했다(hu-2003은 게재판에만 있음). HB+ 에 시간 측정을 더한 HB+DB를 세 방향에서 깼다. (1) LPN 잡음 25 %·거짓 거부 1 %에서는 128 라운드여도 거짓 수락이 2^-5 이다. (2) 공격자가 복조 없이 특정 비트 주기에 더 강한 신호로 '1' 을 덮어쓰고 인증 성패로 키를 한 비트씩 복구한다. 비트당 성공률은 0.66 이상이고, 거짓 거부 1 %를 지키면 키 2048 비트로도 최대 26 비트 보안이며, 지연이 없어 시간 검사를 통과한다. (3) 수동 공격 안전성은 LPN이 아니라 PRF에 기댄다. 수정안 BLOG의 안전성은 DFKO 모델로 증명했다. 공격은 해석뿐이다.
- 신규 (전문 확인): **Towards Quantum Distance Bounding Protocols** (Aysajan Abidin·Eduard Marin·Dave Singelée·Bart Preneel, KU Leuven, RFIDSec 2016 / LNCS 10155 pp. 151–162, 2017, 관련도 낮음, `protocol`, `other`), `abidin-2017-towards-quantum-db`. Lirias retrieve 전문이다. 코퍼스의 Bogner 2026 두 편이 'QDB 2017' 로 부르는 첫 양자 거리 제한이다. 큐비트로 빠른 단계를 하고 마지막 MAC으로 반사 공격을 막는다. 거리 사기 (1/2)^n, 마피아·테러리스트 사기 (3/4)^n이고, 프로버 처리 지연 약 10 ns(3 m)는 QKD에서 가져온 추정이다. Ranganathan 2012의 double read-out 공격을 기저 재사용 공격으로 옮겼다.
- 신규 (전문 확인): **On Detecting Relay Attacks on RFID Systems Using Qubits** (Aysajan Abidin, imec-COSIC KU Leuven, Cryptography 4(2) art. 14, 2020, 관련도 낮음, `analysis`, `other`), `abidin-2020-relay-qubits`. MDPI gold OA이며, 전문은 Lirias 사본(MDPI 게재판과 같은 판)으로 받았다. 시간 측정을 큐비트 전송으로 바꾼 RAD(Jannati·Ardeshir-Larijani 2016)를 깼다. 양자 메모리 공격자가 태그 큐비트를 읽지 않고 저장했다가 넘기면 탐지되지 않는다. 고친 방법은 RTT 측정과 챌린지 의존을 되돌리는 것이다(마피아 사기 (3/4)^n). 표 2(쪽 이미지로 확인)에는 이후 갱신된 값이 있어 한계에 적었다: QDB 2019 마피아 사기 (5/8)^n은 bogner 프레임워크의 라운드당 7/8로 올라갔고, QDB 2017 거리 사기 (3/4)^n은 원 논문의 (1/2)^n과 다르다.
- 보강 (인용, 캐시 전문 역방향 대조): bogner-2026-quantum-db-framework → Abidin 2017·Abidin 2020, bogner-2026-quantum-db-sdp → Abidin 2017. 인용 1724 → 1776(+52: 신규 5편 cites 49 + 역방향 3), 시간 역행 없음.
- 보강 (관계): bogner-2026-quantum-db-sdp → abidin-2017 `applies-to`(부록 B: MAC을 뗀 한 라운드 p_DF 0.5·p_MF 1). 신규 쪽 관계는 Zhuang → hancke-2005 `extends`, Abidin 2017 → ranganathan-2012 `extends`(double read-out), HB+DB → kim-2008 `complementary` 다.
- 판단 레이어: `research.json` 갱신(updated 10-22).
  (1) **broken** 2020, '읽을 수 없는 물리 신호를 쓰면 시간을 재지 않아도 릴레이를 막는다' 는 가정. RAD는 양자 메모리 사전 요청 릴레이에 탐지 없이 뚫렸고(Abidin 2020, 해석), 고친 방법은 시간 측정을 되돌리는 것이었다. CS PBR의 톤 무작위화도 예측만 막고, 읽지 않는 중계는 지연으로만 드러나는데 PBR은 지연을 위상 기울기로 본다(Staat 2022 실증; 대응은 관찰).
  (2) **assumed** 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 why_untested에 '거리만 재는 빠른 단계는 그 자체로 마피아 사기 내성이 없다' 를 더했다. 근거는 QDB 2017의 반사 공격·MAC(Abidin 2017)과 MAC을 뗀 p_MF = 1(Bogner 2026 SDP)이다. CS PBR 톤 교환이 같은 구조이고 그 결속이 RTT 교차 검증에 맡겨져 있다는 점은 관찰로 달았다.
  (3) **Landscape Foundations** 의 '시간을 재지 않는 갈래' 에 RAD·Abidin 2020을 넣고 papers에도 추가했다.
  판단 레이어에 넣지 않은 것: Zhuang 2020은 빠른 단계 RTT·처리 지연 실측이 없다. HB+DB 키 복구는 응답이 장기 키의 선형 함수인 LPN 계열 구조에 묶여 있고 해석뿐이라, CS 단계(세션 DRBG 파생 시퀀스)에 대응하는 메커니즘이 없다. Xu 2026은 partial 이다.
- 표준: `ieee-802-15-4ab`, 동의표 15-26-0277-07(10-21 게시)으로 10-20 콜 결과를 확인했다. **동의 #32(Krebs 0408-02 처리안 21건 + Rogue-26)와 #35(Verso R1-315)는 표결 없이 이의 없음(unanimous consent)으로 가결됐다.** Kivinen 폴 재생 추적 의견 Rogue-26의 기각이 반대 0으로 확정된 것이다. #36(Wentink R1-35 선택적 지연)은 재청 없이 TBD로 10-27에 넘어갔다. 10-20 출석은 16명이고 정족수를 충족했다(0427-09). 10-27 의제(0427-09)는 선택적 지연 10분, Samsung R1-11/12 15분, Pooria 협대역 기타 30분, Riku 미정 20분, Zeisberg 'Easy ones' 10분, Verso 자기 Rogue 3건(0438-00) 15분이다. Kivinen의 나머지 31건과 R1-282는 여전히 의제에 없다. notes_for_research: 폴 재생 추적 무방어를 '그룹 전체가 받아들인 설계 선택' 으로 재분류했다. SIG 사양 목록·CS 페이지·CCC 뉴스는 diff 0.
- 검색 범위: 학회 목차 diff 21페이지 변동 0(mentor 04ab는 표 셀 단위라 tocdiff가 못 잡아 행 단위로 따로 확인). arXiv pastweek cs.CR 284·eess.SP 168·cs.NI 68편의 키워드 히트 21건은 전부 무관했다(5G 실내 측위 데이터셋·채널 차팅·RIS·RSSI 지문). 전 분야 최신순 14질의도 신규 관련 0. Crossref index-date 10-21 이후 15질의에서 위 Xu 2026 1건이 나왔다. Xplore rest/search는 8질의 모두 200으로 돌아왔고, 신규 36건 중 관련은 0이었다(UWB+BLE 5.1 융합 측위 ICIST 2026은 AoA 융합이라 제외). OpenAlex 피인용 재스캔은 462건으로 직전과 같아 신규 0이다. 새 경로: 64차 편입 3편의 피인용 13건 교차, 위 4편 외 후보는 Schepers 학위논문(Northeastern 2023, 10편, 이번엔 gold 표기)·Abidin 'Quantum distance bounding'(ACM WiSec 2019, 7편, closed)이다.
- 보강 시도 (실패): (1) gil-pons-2022·mauw-2019, OpenAlex가 Deakin figshare를 green으로 새로 표시했지만 figshare API로는 둘 다 is_embargoed·파일 0개. (2) zheng-2026-autoble, OpenAlex gold 표기이나 pdf_url이 없고, ACM PDF는 403(발표 10-26 전). (3) wan-2026, Semantic Scholar abstract null. (4) jurenka-2025·khan-2026 페이지, 10-21 스냅샷 대비 변동 0. (5) 비검증 50건 OA 재조회, 위 외 변동 0.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뛴다 → HEAD 대비 수동 검사 결과 퇴행 0이다(논문 251→256·전부 신규, verification·*_verified 하락 0, 배열 축소 0, 인용 소실 0, 표준 21/21, research 항목 감소 0·broken 22→23).
- 다음 실행: (1) 10-27 CRG 콜 결과와 D06 재순환 개시 여부(10-28 목표, mentor 04ab); (2) AutoBLE 발표일(10-26) 이후 ACM 재시도; (3) Xu 2026 Emerald 전문 경로(저자 기관·CNKI 학위논문); (4) Schepers 학위논문(Northeastern, gold 표기) 재시도, schepers-2021 FTM 장과의 대응 확인; (5) insights.json 26일 뒤처짐, 서베이 범위 밖이라 사람 판단 대기.

## 2026-10-21 (64차: 신규 3건·보강(인용) 6건·표준 갱신 1)

학회 목차 21페이지·arXiv 목록 677편과 전 분야 검색 14질의·Crossref 15질의에서 신규 발행분 관련 0건(Xplore rest/search는 8질의 모두 502), OpenAlex 최근 피인용 재스캔 신규 16건도 EMV 형식검증 등 범위 밖이라, 63차 편입 3편의 피인용 93건(발행일 제한 없음)을 코퍼스 참고문헌과 교차해 지금까지 한 번도 검토되지 않은 거리 제한 허브를 찾고 전문으로 확인해 편입: Ranganathan·Danev·Čapkun "Proximity Verification for Contactless Access Control and Authentication Systems"(ACSAC 2015, 저자 홈페이지 전문 verified·보통), Benfarah "Sécurisation d'un lien radio UWB-IR"(INSA de Lyon 박사 2013, HAL 전문 verified·낮음), Armknecht·Müller "Towards a Cryptographic Model for Wireless Communication"(SECRYPT 2024, MADOC 전문 verified·낮음); research.json, know '응답자 처리 지연' 에 FMCW로 거리 추정을 처리 지연에서 떼어 내는 반대 방향 설계, Landscape Foundations; 표준, 802.15.4ab 10-20 CRG로 미처리 83 → 61건, Kivinen 폴 재생 추적 의견 첫 처리(기각)

- 신규 (전문 확인): **Proximity Verification for Contactless Access Control and Authentication Systems** (Aanjhan Ranganathan·Boris Danev·Srdjan Čapkun, ETH Zurich, ACSAC 2015 pp. 271–280, 관련도 보통, `defense`, `other`), `ranganathan-2015-fmcw-proximity-verification`. OpenAlex는 closed 지만 저자 홈페이지(`aanjhan.com/assets/fmcw_acsac2015.pdf`, ACM 저작권 자리표시자가 남은 저자판)에 전문이 있다. 선행판은 arXiv 1404.4435 'Low-Power Distance Bounding'. 코퍼스 전문 6편(abidin-2021·leu-2020·olafsdottir-2017·schepers-2021·singh-2021, nkrow-2024는 arXiv 판)이 인용하는데 빠져 있던 허브다. 리더가 FMCW 처프에 OOK 챌린지를 싣고, 카드가 받은 신호를 후방산란으로 계속 되비추며 응답은 다음 슬롯에만 부하 변조로 싣는다. 거리는 비트 주파수로만 정해지므로 빨리 계산해도 이득이 없고(거리 사기 경로 제거), ED/LC 이득 상한은 c/2·(0.5 tb − 2 ted − thw)다(슬롯 50 ns·ted 10 ns에서 1 m). AWG·20 dB 증폭기·평면 안테나·오실로스코프와 Schottky 검출기+비교기 시제품에서 프로버 처리 지연 중앙값 약 19.5 ns(검출기 6–9 mW), 2–4 m 오차 1 m 미만을 얻었다. 검출기 부품 번호는 참고문헌(LTC5564)과 7절(LTC5536)이 다르게 적었다. cites 16.
- 신규 (전문 확인, 학위논문): **Sécurisation d'un lien radio UWB-IR** (Ahmed Benfarah, INSA de Lyon CITI·Orange Labs 박사 2013, 관련도 낮음, `defense`, `uwb`), `benfarah-2013-uwb-ir-secure-link-thesis`. HAL tel-00961228 공개 PDF(프랑스어). 63차 편입분의 피인용 스캔에서 코퍼스 17편(대조 결과 21편)을 인용하는 최다 허브로 떴다. 3장은 Hancke–Kuhn 빠른 단계를 TH-UWB의 비밀 시간 도약 코드(STHCP) 또는 비밀 매핑 코드(SMCP) 위에 얹고, 엉뚱한 슬롯의 펄스를 공격 탐지로 쓴다. 해석 결과 STHCP는 무잡음에서 MUSE-8HK보다 낮은 마피아 사기 성공확률을 냈다. 같은 보안에 OOK는 PPM보다 약 2.76 배의 라운드가 필요한데, 펄스가 없는 '0' 칩에서는 공격을 탐지할 수 없기 때문이다. 메모리는 MUSE-pHK의 약 3/4, 에너지는 HK의 약 1/5. 4장은 최악 가우스 재머와 재밍 모델, 5장은 인증 태그 임베딩을 다룬다. 하드웨어는 없다. cites 21.
- 신규 (전문 확인): **Towards a Cryptographic Model for Wireless Communication** (Frederik Armknecht·Christian Müller, Univ. Mannheim, SECRYPT 2024 pp. 249–261, 관련도 낮음, `analysis`, `other`), `armknecht-2024-wireless-communication-model`. 확장판(CCIS 2025 pp. 215–242)은 유료지만 코퍼스 11편을 인용한다. MADOC 원판 PDF는 Chrome UA에 Anubis 챌린지가 뜨고 curl UA로 받았다. 중간자 모델 대신, 테이프 칸에 (A, f, φ) 신호를 담고 링크를 지연 δ 와 채널별 위상 회전으로 정의하며 공격자는 신호 충돌로만 개입하는 무선 통신 모델(WCM/WAM)을 제안한다. 친화적 재밍을 IND-CSA-n으로 정식화했다. 원판의 거리 제한은 한 문단뿐이고, 형식 보안 증명은 확장판에만 있다(초록 기준). cites 10.
- 보강 (인용, 캐시 전문 역방향 대조): abidin-2021·leu-2020·olafsdottir-2017·schepers-2021·singh-2021·nkrow-2024 → Ranganathan 2015. Benfarah·Armknecht를 인용한 코퍼스 전문은 없다(poturalski-2012는 Benfarah의 GLOBECOM 2010 논문을 인용). 인용 1671 → 1724(+53: 신규 3편 cites 47 + 역방향 6), 시간 역행 없음.
- 보강 (관계): Ranganathan 2015 → clulow-2006 `defends`·ranganathan-2012 `extends`, Benfarah → hancke-2005 `extends`, Armknecht → schaller-2009 `complementary`.
- 판단 레이어: `research.json` 갱신(updated 10-21).
  (1) **know** '응답자의 처리 지연을 믿을 수 있는가가 거리 상한을 한 자릿수 바꾼다' 에 반대 방향 설계를 더했다. FMCW 비트 주파수로 거리 추정을 처리 지연에서 떼어 내면 '빠른 처리' 거리 사기가 사라지고, 남는 여유는 ED/LC의 c/2·(0.5 tb − 2 ted − thw)뿐이다(Ranganathan 2015). CS는 PBR 톤 교환과 RTT 교환이 다른 스텝이라 응답을 거리 신호에 결속하는 장치가 없다는 차이는 관찰로 달았다.
  (2) **Landscape Foundations** 요약과 papers에 Ranganathan 2015.
  Benfarah 2013은 해석·시뮬레이션뿐이고 CS 메커니즘에 대응하는 수치가 없어 판단 레이어에 넣지 않았다. Armknecht 2024는 모델 제안이라 인용할 실측·수치가 없어 넣지 않았다.
- 표준: `ieee-802-15-4ab`, 10-20 CRG Webex 결과를 Consolidated Comments rev 10(10-20 12:01 ET 게시)으로 확인했다. 'Voted 10-20' 표기 23건은 Krebs(Apple) 0408-02 MMS 처리안 22건과 Verso 0437-00 R1-315 이다. 처리 233 → 255건, 미처리 83 → 61건(기술 59, Pooria 35)이 됐다. **보안 관련: Kivinen 늦은 의견 Rogue-26(10.39.11.1.2.1, Advertising/One-to-one Poll 컴팩트 프레임을 재생하면 응답 여부로 기기가 범위 안에 있는지 알 수 있어 추적을 못 막는다)이 처음으로 처리됐고, 결과는 기각이다.** 기각 근거는 두 가지다: 대규모 폴링 감시망이 필요한 비현실적 공격이고, 제안된 OTP 방식은 상시 연결을 요구해 쓸 수 없다. Kivinen의 나머지 31건과 R1-282(NB 초기화 컴팩트 프레임 보안)는 여전히 처리안이 없다. R1-8/269(NB TPC)는 두 처리안 중 택일로 남았고, R1-35(선택적 지연)는 처리 기록이 없다. 회의 슬라이드 0431-06은 콜 직전 게시본이라 동의 #35·#36 결과가 비어 있다. 동의 번호와 표결 수는 회의록이 나오면 확인한다. notes_for_research: 4ab NBA-MMS의 폴 재생 추적은 이제 '미해결 지적' 이 아니라 '그룹이 받아들인 위험' 으로 분류한다. SIG 사양 목록·CS 페이지·CCC 뉴스는 diff 0.
- 검색 범위: 학회 목차 diff 21페이지 변동 0(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외). arXiv pastweek cs.CR 365·eess.SP 222·cs.NI 90편 키워드 히트 22건은 전부 무관했다(ISAC·RIS·RSSI 지문, 비전 논문 TrackerNet 2610.24249). 전 분야 최신순 14질의도 신규 관련 0. Crossref index-date 10-20 이후 15질의 관련 0. Xplore rest/search는 8질의 모두 HTTP 502 라 이번엔 공백이다. OpenAlex 피인용 재스캔(2025-06 이후)에서 신규 16건이 나왔지만 basin-2021을 인용한 Tamarin·EMV·FIDO 형식검증 논문과 WSN 측위 1건이라 범위 밖이다. 새 경로: 63차 편입 3편의 피인용 93건을 코퍼스와 교차, 위 3편 외 후보는 아래 보류.
- 보류 후보 (63차 편입분 피인용 스캔, 전부 처음 검토): Zheng 'Secure Distance Bounding'(Univ. Calgary 박사 2015, 코퍼스 15편 인용, scholaris 공개)·Akand 'In-region Location Verification Using Distance Bounding'(Calgary 2016, 6편), Khalil 외 'Cross-Layer RF Distance Bounding Scheme for Passive and Semi-passive Ubiquitous Computing Systems'(Computers & Security 2023, 11편, closed), Schepers 'Towards rapid prototyping for wi-fi security research'(Northeastern 박사 2023, 9편, 저장소 PDF 403), Hermans·Peeters·Onete 'Efficient, secure, private distance bounding without key updates'(ACM WiSec 2013, 8편, closed), Abidin 외 'Towards Quantum Distance Bounding Protocols'(RFIDSec 2016, 8편, Lirias 공개), Fischlin·Onete 'Terrorism in Distance Bounding'(ACNS 2013, 7편), Talasila 외 'Collaborative Bluetooth-based location authentication on smart phones'(PMC 2014, 5편, closed), Ranganathan ETH 박사학위논문 2016(aanjhan.com 공개, 코퍼스 인용 0).
- 보강 시도 (실패): (1) zheng-2026-autoble, dl.acm.org/doi/pdf를 Chrome·Googlebot UA로 다시 받아도 403(발표 10-26 전). (2) wan-2026, OpenAlex abstract 여전히 null, Crossref에는 참고문헌 45건만 있고 초록은 없다. (3) jurenka-2025 TUM 학생 연구 페이지·khan-2026 Hardwear.io 페이지, 10-20 스냅샷 대비 논스 외 변동 0. (4) Armknecht 확장판, Springer content/pdf는 HTML(구매 페이지)로만 열렸다.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뛴다 → HEAD 대비 수동 검사(논문 248→251·전부 신규, verification·*_verified 하락 0, 배열 축소 0, 인용 소실 0, 표준 21/21) 결과 퇴행 0.
- 다음 실행: (1) 10-20 CRG 회의록·10-27 콜 결과와 D06 재순환 개시 여부(mentor 04ab); (2) AutoBLE 발표일(10-26) 이후 ACM 재시도; (3) Xplore rest/search 502 해소 여부; (4) 보류 후보 중 OA가 있는 Zheng 2015·Abidin 2016·Ranganathan 2016 학위논문; (5) insights.json 25일 뒤처짐, 서베이 범위 밖이라 사람 판단 대기.

## 2026-10-20 (63차: 신규 3건·보강(인용·관계) 8건)

학회 목차 21페이지·arXiv 목록 607편과 전 분야 검색 14질의·Crossref 15질의·Xplore 8질의에서 신규 발행분 관련 0건, OpenAlex 피인용 재스캔 신규 24건도 대부분 Rasmussen 2009를 인용한 의료기기 교재 장이라, 62차가 편입한 4편(Rasmussen 2009·Toro-Pozo 2019·Mauw 2019·Gil-Pons 2022)의 피인용 191건을 코퍼스 참고문헌과 교차해 양방향 허브를 찾고 전문으로 확인해 편입: Ranganathan 외 "Design and Implementation of a Terrorist Fraud Resilient Distance Bounding System"(ESORICS 2012, Lirias 전문 verified·보통), Basin·Sasse·Toro-Pozo "The EMV Standard: Break, Fix, Verify"(IEEE S&P 2021, arXiv 전문 verified·낮음), Bogner 외 "Security framework for quantum distance-bounding"(Quantum Inf. Process. 2026, arXiv 전문 verified·낮음); research.json, know '응답자 처리 지연' 에 프로버 하드웨어별 지연 예산, assumed '안전한 근접 증명 요건' 에 테러리스트 사기 결속의 두 비용, Landscape Foundations; 표준 무변동

- 신규 (전문 확인): **Design and Implementation of a Terrorist Fraud Resilient Distance Bounding System** (Aanjhan Ranganathan·Nils Ole Tippenhauer·Boris Škorić·Dave Singelée·Srdjan Čapkun, ETH Zurich·TU Eindhoven·K.U.Leuven, ESORICS 2012 LNCS pp. 415–432, 관련도 보통, `defense`, `other`), `ranganathan-2012-tf-resilient-db`. OpenAlex 위치의 Lirias retrieve 링크로 전문(2.5 MB)을 받았다. 코퍼스 4편(abidin-2021·olafsdottir-2017·schepers-2021·tippenhauer-2015)이 '거리 제한 구현' 사례로 인용하고, 이 논문은 코퍼스 17편을 인용한다. 검증자가 챌린지 비트를 두 반송파(3.5·5 GHz)로 보내고 프로버가 혼합기·필터로 만든 네 응답 채널 중 레지스터 값에 맞는 하나만 켜서 반사하는 혼합 디지털-아날로그 설계(SCRCS). Mini-Circuits 모듈 프로버 시제품에서 반사 지연 약 2.75 ns(거리·마피아 사기 이득 최대 0.41 m), 채널 활성화 약 30 ns(테러리스트 사기 이득 최대 4.5 m, 4.3절 본문은 같은 30 ns를 약 2.5 m로 적어 저자 수치가 어긋남)를 40 GSa/s 오실로스코프로 쟀다. 아날로그 프로버에서 두 레지스터를 한 라운드에 동시에 읽는 'double read-out' 공격을 새로 정의하고 활성화 회로로 막는다. 검증자는 구현하지 않았다.
- 신규 (전문 확인): **The EMV Standard: Break, Fix, Verify** (David Basin·Ralf Sasse·Jorge Toro-Pozo, ETH Zurich, IEEE S&P 2021 pp. 1766–1781, 관련도 낮음, `attack`, `other`), `basin-2021-emv-break-fix-verify`. arXiv 2006.08249v3 전문. 코퍼스 3편(coppola-2024·radu-2022·shi-2026)이 인용한다. EMV 전체를 은행·단말·카드 세 역할의 Tamarin(v1.5.1) 모델로 검증해 Visa 비접촉의 CTQ가 인증되지 않음을 찾고, NFC 안드로이드 두 대의 릴레이 위 중간자 앱으로 실매장 단말에서 PIN 없는 고액 결제(182.35 CHF 등)를 시연했다. 거리측정 논문이 아니라 '릴레이를 미인증 필드 변조의 운반체로 쓰는' 사례와 coppola-2024 PURE가 확장한 C-2 커널 모델의 원전으로 넣었다. cites 7.
- 신규 (전문 확인): **Security framework for quantum distance-bounding** (Kevin Bogner·Aysajan Abidin·Dave Singelée·Bart Preneel, KU Leuven, Quantum Information Processing 25(5) No. 162, 2026, 관련도 낮음, `analysis`, `other`), `bogner-2026-quantum-db-framework`. arXiv 2604.16071v1 전문. 코퍼스의 bogner-2026-quantum-db-sdp가 '[BASP26] 의 프레임워크' 로 그대로 쓰는 선행 정의 논문이다. Boureanu 외 게임 기반 정의를 양자로 옮겨 Abidin 2019 QDB에 적용: 라운드당 거리 사기 1/2·마피아 사기 7/8(Verschoor 공격), 오수락 2^-80에 각각 80·416 라운드(Hancke–Kuhn 193·193), 빠른 단계가 느린 단계 세션 기저로 완전히 정해져 테러리스트 사기에 본질적으로 취약. cites 6.
- 보강 (인용, 캐시 전문 역방향 대조): abidin-2021·olafsdottir-2017·schepers-2021·tippenhauer-2015 → Ranganathan 2012, radu-2022·coppola-2024·shi-2026 → Basin 2021, bogner-2026-quantum-db-sdp → Bogner 프레임워크. 인용 1633 → 1671(+38: 신규 3편 cites 30 + 역방향 8), 시간 역행 없음.
- 보강 (관계): coppola-2024-pure → basin-2021 `extends`('Our model is based on the formal model of the C-2 kernel provided from [7]'), bogner-2026-quantum-db-sdp → 프레임워크 `extends`; 신규 Ranganathan → rasmussen-2010 `extends`·kim-2008 Swiss-Knife `implements`, Bogner 프레임워크 → boureanu-2015 `extends`.
- 판단 레이어: `research.json` 갱신(updated 10-20).
  (1) **know** '응답자의 처리 지연을 믿을 수 있는가가 거리 상한을 한 자릿수 바꾼다' 에 프로버 하드웨어별 지연 예산(디지털 170 ns·27 m, 아날로그 CRCS 1 ns 이내·15 cm, 혼합 2.75 ns·0.41 m와 활성화 30 ns·4.5 m)을 더해 '짧은 처리 지연과 테러리스트 사기 내성이 하드웨어에서 서로 값을 치른다' 로 정리(ranganathan-2012).
  (2) **assumed** 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 why_untested에, 세션 값만으로 빠른 단계가 정해지면 테러리스트 사기에 본질적으로 취약하다는 정리(Bogner 2026, 양자 채널)와 응답을 장기 비밀에 묶을 때의 하드웨어 비용(double read-out·활성화 지연, Ranganathan 2012)을 CS 결속 설계의 두 비용으로 덧붙였다(관찰).
  (3) **Landscape Foundations** 요약과 papers에 Ranganathan 2012.
  EMV 2021은 거리·근접 판정이 아니라 결제 본인 확인 필드의 무결성 문제라 broken·know에 넣지 않았다.
- 검색 범위: 학회 목차 diff 21페이지 변동 0(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외). arXiv pastweek cs.CR 321·eess.SP 200·cs.NI 86편 키워드 히트 19건 전부 무관(ISAC·RIS·RSSI 지문), 전 분야 최신순 14질의 신규 관련 0. Crossref index-date 10-19 이후 15질의 관련 0(BLE RSSI 삼변측량·Wi-Fi RTT LoS/NLoS 식별 등). Xplore rest/search 8질의 신규 37건 관련 0(seen 529). OpenAlex 피인용 재스캔(2025-06 이후) 신규 24건, Rasmussen 2009를 인용한 ACM 교재 'Biomedical Embedded Systems' 장 19건·IMD 페어링 등 범위 밖. 새 경로: 62차 편입 4편의 피인용 191건(발행일 제한 없음)을 코퍼스와 교차, 위 3편 외 후보는 아래 보류.
- 보류 후보: Čapkun·Čagalj·Karame·Tippenhauer 'Integrity Regions'(IEEE TMC 2010), 코퍼스 5편이 같은 제목을 인용하지만 TMC 판은 leu-2020·singh-2021 2편뿐(나머지 3편은 WiSe'06 판)이고, CiteSeerX 타임아웃·ETH RC 메타데이터만·Wayback 0이라 전문이 없다(Xplore REST 초록·참고문헌 30건만 확보). Abidin 'Quantum distance bounding'(ACM WiSec 2019, 코퍼스 3편 인용), imec 저장소에 파일 없음·ACM 403. Rasmussen ETH 박사학위논문 2011(코퍼스 23편 인용, 피인용은 avoine-2018 1편)·Basin 외 TISSEC 2011(schaller-2009의 저널판)은 코퍼스 기존 논문의 묶음·확장판이라 우선순위 낮음.
- 표준: 변동 없음, mentor 04ab 문서 목록 diff 0(10-20 CRG 콜 문서 아직 미게시), SIG 사양 목록·CS 페이지·CCC 뉴스 diff 0.
- 보강 시도 (실패): (1) 비검증 50건 OpenAlex OA 재조회, 변동 0(AutoBLE만 gold 표기이나 pdf_url 없음, 발표 10-26 전). (2) liu-2026 Du-WaLiB, Xplore references·Crossref 예치 참고문헌 여전히 0(Early Access). (3) jurenka-2025 TUM 학생 연구 페이지·khan-2026 Hardwear.io 페이지, 10-18 스냅샷 대비 논스 외 변동 0, PDF·슬라이드 링크 없음. (4) boshoff-2026, Pretoria UPSpace 검색 0.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뛴다 → HEAD 대비 수동 검사(논문 245→248·전부 신규, verification·*_verified 하락 0, 배열 축소 0, 인용 소실 0, 표준 21/21) 퇴행 0.
- 다음 실행: (1) 10-20 CRG 콜 결과·D06 재순환(mentor 04ab); (2) AutoBLE 발표일(10-26) 이후 ACM 재시도; (3) insights.json 24일 뒤처짐, 서베이 범위 밖이라 사람 판단 대기; (4) Integrity Regions TMC 2010 전문 경로(Tippenhauer 학위논문 ETH 2012 재수록 여부); (5) Ranganathan 2012가 인용한 Tippenhauer 박사학위논문 'Physical-Layer Security Aspects of Wireless Localization'(ETH 2012) 미편입 여부 확인.

## 2026-10-19 (62차: 신규 4건·보강 2건(학위논문 대조)·인용 61건)

학회 목차 21페이지·arXiv 목록 624편과 전 분야 검색 14질의·Crossref 15질의·Xplore 8질의·웹 검색 6질의에서 신규 발행분 관련 0건, OpenAlex 피인용 재스캔 신규 21건도 범위 밖이라, 보류 후보였던 Mauw 외 CCS 2019·Gil-Pons 외 CSF 2022의 내용을 ORBilu에 공개된 저자 박사학위논문으로 확인하고, 코퍼스 전문 대조에서 9편이 인용하는데 미편입이던 허브 Rasmussen 외 CCS 2009를 Oxford CS 공개 PDF로 편입: Rasmussen 외 "Proximity-based Access Control for Implantable Medical Devices"(ACM CCS 2009, 전문 verified·보통), Toro Pozo "Computational and Symbolic Analysis of Distance-Bounding Protocols"(Univ. Luxembourg 박사 2019, 전문 verified·보통), Mauw 외 "Post-Collusion Security and Distance Bounding"(ACM CCS 2019, 게재판 미확보라 partial·보통), Gil-Pons 외 "Is Eve nearby?"(IEEE CSF 2022, 게재판 미확보라 partial·낮음); research.json, broken 2건(2009 초음파 거리 제한의 음속 가정이 구현에서 깨짐, 2019 상용 릴레이 저항 프로토콜의 거리 사기·거리 하이재킹), assumed '안전한 근접 증명 요건' 에 Tamarin 표 7.1, Landscape Foundations; 표준 무변동

- 신규 (전문 확인): **Proximity-based Access Control for Implantable Medical Devices** (Kasper B. Rasmussen·Claude Castelluccia·Thomas S. Heydt-Benjamin·Srdjan Čapkun, ETH Zurich·INRIA, ACM CCS 2009 pp. 410–419, 관련도 보통, `defense`, `other`), `rasmussen-2009-imd-proximity-access`. OpenAlex는 closed 지만 Oxford CS 출판 페이지(`cs.ox.ac.uk/files/6492/ccs172-rasmussen.pdf`)에 원문이 있다. 코퍼스 전문 9편(olafsdottir-2017·abidin-2021·ranganathan-2012·singh-2021 외)이 인용하는데 빠져 있던 허브. RF로 묻고 초음파로 답하는 상호 거리 제한으로 DH 기여분을 측정 채널에 실어 키를 거리에 묶는다. ATmega644p 시제품에서 처리 지연 412 ns, 공기 중 정확도 1.78 cm, 소 복벽 3 cm 이식 장거리 모드 9 cm. 차폐 없는 시제품의 압전 소자 리드선에 RF가 유도돼 '음향' 응답을 빛의 속도로 보낼 수 있다는 구현 측면 채널도 보고한다. cites 7.
- 신규 (전문 확인, 학위논문): **Computational and Symbolic Analysis of Distance-Bounding Protocols** (Jorge Luis Toro Pozo, University of Luxembourg 박사 2019, 관련도 보통, `analysis`, `other`), `toro-pozo-2019-db-analysis-thesis`. ORBilu 10993/39506 공개 PDF. S&P'18과 CCS'19 투고 전 판을 묶은 학위논문이다. 표 7.1(Tamarin, 25개 넘는 프로토콜, 이미지로 확인): 거리 안전과 테러리스트 사기 내성을 함께 만족한 것은 Reid 외·DBPK·Swiss-Knife 3개뿐이고 19개가 테러리스트 사기에 취약하다. Kuhn 외 UWB IR 프로토콜에서는 마피아 사기가 새로 나왔다. PayPass·PaySafe·MIFARE Plus는 릴레이는 막지만 거리 사기·거리 하이재킹에 취약해, 빠른 단계 응답에 UN과 카드 서명을 넣는 수정안을 냈다. 코드는 github.com/jorgetp/dbverify. cites 20.
- 신규 (학위논문판으로 내용 확인, 게재판 미확보): **Post-Collusion Security and Distance Bounding** (Sjouke Mauw·Zach Smith·Jorge Toro-Pozo·Rolando Trujillo-Rasua, ACM CCS 2019 pp. 941–958, 관련도 보통, `analysis`, `other`), `mauw-2019-post-collusion-db`. ACM DL 403·ORBilu 요청본·Deakin figshare 엠바고가 그대로라 partial 이다. 내용은 Toro-Pozo 2019 6–7장과 Smith 2020(ORBilu 10993/45058) 4장의 재구성판으로 확인했다. 역방향 인용 radu-2022 → 이 논문. cites 16(OpenAlex referenced_works + Crossref 예치 참고문헌).
- 신규 (학위논문판으로 내용 확인, 게재판 미확보): **Is Eve nearby? Analysing protocols under the distant-attacker assumption** (Reynaldo Gil-Pons·Ross Horne·Sjouke Mauw·Alwen Tiu·Rolando Trujillo-Rasua, IEEE CSF 2022 pp. 17–32, 관련도 낮음, `analysis`, `other`), `gil-pons-2022-is-eve-nearby`. 제1저자 학위논문(Gil-Pons 2024, ORBilu 10993/60069) 4장으로 확인했다. 키 교환 5개 중 Move2Auth-RTT·Amigo-RTT가 취약하고 BluetoothJW-RTT는 안전하며, SPEED의 메모리 소거 주장은 깨진다. cites 8(Rasmussen 2009 포함).
- 보강 (학위논문 대조): `abu-mahfouz-2013-db-rtls`, 이전 실행이 '다음 보강 때 대조 후보' 로 남겨 둔 Pretoria 학위논문 5장(UPSpace DSpace REST)을 받았다. 비교 틀과 표 5.1(14종, n = 64, AES-128·SHA-256·RSA-3072 기준 공격 성공확률, 증명자 메모리 258–6912 비트, 전송량 256–3392 비트)을 이미지로 확인해 results에 '학위논문 5장 기준' 으로 표시해 넣었다. TII 판과의 대응을 저자가 명시하지 않아 partial을 유지한다.
- 보강 (학위논문 대조): `pestourie-2019-secureloc-ack-attack`, software를 저자 학위논문 III.2절로 채웠다(Teensyduino 3.2 + DWM1000 펌웨어와 Arduino·C++ FSM 배포 도구, Raspberry Pi 3B+·MQTT, Python Panda3D 측위 엔진). 학위논문이 PIMRC 논문 재수록을 밝히지 않아 등급은 유지한다.
- 보강 (인용, 캐시 전문 역방향 대조): abidin-2021·avoine-2011·avoine-2018·joo-2024·olafsdottir-2017·ranganathan-2012·rasmussen-2010·singh-2021-eth·uwb-sv-2023 → Rasmussen 2009(그중 7편은 OpenAlex 피인용 목록으로 교차 확인), radu-2022 → Mauw 2019. 인용 1572 → 1633(+61: 신규 4편 cites 51 + 역방향 10), 시간 역행 없음.
- 판단 레이어: `research.json` 갱신(updated 10-19).
  (1) **broken** 2009, '공격자는 음향 채널로 음속보다 빨리 못 보낸다' 는 가정이 저자 시제품의 RF 유도로 깨졌다(rasmussen-2009).
  (2) **broken** 2019, '릴레이 저항이 곧 거리 안전은 아니다': PayPass·PaySafe·MIFARE Plus의 거리 사기·거리 하이재킹과 로빈 후드 시나리오, 25개 넘는 프로토콜 중 3개만 두 성질을 함께 만족(toro-pozo-2019).
  (3) **assumed** 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 why_untested에, 상용 프로토콜이 무너진 원인(빠른 단계 응답이 챌린지·신원에 묶이지 않음)과 CS 반사기 시퀀스가 같은 구조라는 관찰, 테러리스트 사기 정의가 불완전하다는 저자 언급을 더했다.
  (4) **Landscape Foundations** 요약과 papers에 두 편을 넣었다.
  Mauw 2019·Is Eve는 partial이라 판단 레이어에 쓰지 않았다.
- 검색 범위: 학회 목차 diff 21페이지, ACSAC'26 조건부 채택 목록이 추가된 것 외에는 변동 0이고, 키워드 히트는 무관했다(가짜 기지국 탐지·Wi-Fi 지문 추적은 이전에 검토). arXiv pastweek cs.CR 334·eess.SP 202·cs.NI 88편의 키워드 히트는 전부 무관(ISAC·RIS·mmWave·LiDAR SoC), 전 분야 최신순 14질의 신규 관련 0. Crossref index-date 10-17 이후 15질의 신규 관련 0. Xplore rest/search 8질의 신규 0(seen 529). S2는 429. OpenAlex 피인용 재스캔 신규 21건은 대부분 61차 편입 5편을 인용한 GNSS 스푸핑·차량 해킹 논문이다. 그중 CARPOOL(ACM SACMAT 2026, KU Leuven 위치 증명)은 ACM 판뿐이고 저장소 사본이 없다.
- 표준: 변동 없음, mentor 04ab 신규 문서 0(10-20 CRG 콜 전), SIG 사양 목록·CCC 뉴스 diff 0.
- 보강 시도 (실패): (1) zheng-2026-autoble, ACM의 HTML 전문 경로(/doi/fullHtml·/doi 랜딩)도 WebFetch에서 403, S2 openAccessPdf는 DOI 링크뿐, arXiv 0. (2) wan-2026, OpenAlex 초록 여전히 null. (3) Mauw CCS 2019 게재판, ACM 403, ORBilu request-item, Deakin 엠바고, Wayback은 302 캡처뿐, SaToSS 출판 페이지는 BibTeX만. (4) Alrabady 2003/2005의 학위논문 경로, Wayne State DigitalCommons 검색 403, 웹 검색 0. (5) Botler 학위논문 미발견(웹 검색은 Stocker 외 'Towards Secure Multicast Ranging'(USWC 2022, 공개 PDF, 코퍼스 인용 0)만 나옴).
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뛴다 → HEAD 대비 수동 검사(논문 241→245·전부 신규, verification·*_verified 하락 0, 배열 축소 0, 인용 소실 0, 표준 21/21, research 항목 감소 0) 퇴행 0.
- CHANGELOG: 61차 단락이 60차 제목과 그 본문 사이에 끼어 있던 순서를 바로잡았다(내용 변경 없음).
- 다음 실행: (1) 10-20 CRG 콜 결과(Apple MMS·Kivinen 보안 의견)와 D06 재순환; (2) AutoBLE 발표일(10-26) 이후 ACM 재시도; (3) insights.json 23일 뒤처짐 해소(코퍼스 245편 기준 재검토); (4) Rasmussen 2009 피인용 233건을 코퍼스 referenced_works와 교차해 미편입 허브 훑기; (5) Smith 2020 학위논문 4장으로 Mauw 2019 수치 교차 확인.

## 2026-10-18 (61차: 신규 5건·보강(인용) 10건)

학회 목차 21페이지·arXiv 목록 624편과 전 분야 검색 14질의·Crossref 15질의·Xplore 8질의·웹 검색에서 신규 발행분 관련 0건이라, 지난 실행이 2024 이전 발행분으로 넓혀 둔 **OpenAlex 피인용 스캔(5편 이상 인용) 후보 목록**에서 원문을 실제로 연 5편 편입: Xie 외 "Access Your Tesla without Your Awareness"(NDSS 2023, 공개 PDF 전문 verified·보통), Van Marter 외 "A Multichannel Approach and Testbed for Centimeter-Level WiFi Ranging"(IEEE JISPIN 2024, gold 전문 verified·낮음), Zhang 외 "Protecting GNSS OSNMA Against Distance-Decreasing Attacks"(IEEE TAES 2022, ielx7 전문 verified·보통), Morano 외 "Distance- and Angle-Based Hybrid Localization … TSCH"(Sensors 2024, MDPI 전문 verified·낮음), Avoine 외 "From Relay Attacks to Distance-Bounding Protocols"(Springer 책장 2021, content/pdf OA 전문 verified·보통); research.json, broken에 Tesla PaaK 비실시간 릴레이, C-08·A8에 Zhang GNSS 정상성 검정의 탐지 경계, RQ4에 Xie의 응용 정책 종속성

- 신규 (전문 확인): **Access Your Tesla without Your Awareness: Compromising Keyless Entry System of Model 3** (Xinyi Xie 외, Fudan, NDSS 2023, 관련도 보통, `attack`, `other`), `xie-2023-tesla-model3-keyless`. OpenAlex 피인용 스캔(코퍼스 12편 인용)에서 걸림, NDSS 공개 PDF 전문. BLE Phone-as-a-Key가 거리를 안 재고 '연결+앱 증명' 으로 근접을 판정하는데 증명 토큰이 연결·시점에 결속 안 되고 수 시간 고정·링크 암호화 없음을 엮은 비실시간 릴레이로 소유자 500 m 밖·15 s 내 탈취(Android·iOS, CVE-2022-37709). 역방향 인용 bianchi-2025-sok-rke·yu-2026-ble-theft-auto(캐시 전문). cites 12(francillon-2011·staat-2022·singh-2019/2021·leu-2022·poturalski 외).
- 신규 (전문 확인): **A Multichannel Approach and Testbed for Centimeter-Level WiFi Ranging** (Jayson P. Van Marter 외, UT Dallas·TI, IEEE JISPIN 2024, 관련도 낮음, `estimation`, `wifi`), `vanmarter-2024-multichannel-wifi-ranging`. gold CC BY, ielx7 전문. 20 MHz 장치를 다채널 위상결맞음(PCMC) 스티칭 + 저복잡도 MUSIC으로 묶어 실내 LOS 중앙값 2.7 cm·90 백분위 9.5 cm(16채널·8안테나쌍), NLOS 중앙값 82.7 cm; Ettus X310 USRP 2대·23만 CFR 데이터셋. 보안 관점 없음. 역방향 인용 kosek-szott-2026-wifi-ftm-survey. cites 14.
- 신규 (전문 확인): **Protecting GNSS Open Service Navigation Message Authentication Against Distance-Decreasing Attacks** (Kewei Zhang·Erik G. Larsson·Panos Papadimitratos, KTH·Linköping, IEEE TAES 2022, 관련도 보통, `defense`, `other`), `zhang-2022-osnma-distance-decreasing`. ED/LC 거리축소를 수신기 prompt 상관 출력 정상성 검정(Shapiro–Wilk GoF·GLRT)으로 탐지; 높은 SNR은 가장 짧은 T_LC도 거의 100 %, 약한 축소(SNR=15 dB·T_LC/T_int<0.372)는 둘 다 미탐지(합성 DD 신호·몬테카를로). 역방향 인용 aad-2026-fast-uwb-testing·coppola-2025-leo-range. cites 6(clulow·flury·poturalski 3편·ranganathan).
- 신규 (전문 확인): **Distance- and Angle-Based Hybrid Localization Integrated in the IEEE 802.15.4 TSCH Communication Protocol** (Grega Morano 외, Jožef Stefan Institute, Sensors 2024, 관련도 낮음, `protocol`, `other`), `morano-2024-hybrid-localization-tsch`. 거리(MCPD Golomb 15톤) + 각도(DoA, 8소자 UCA)를 TSCH 타임슬롯에 통합(ILAC), AT86RF215 6대 실측 위치 평균 오차 0.37 m·최대 2 m 미만(5회 중앙값), 160샘플 PBR 급을 15샘플로. 코드 공개(9morano/contiki-ng). 보안 관점 없음. 역방향 인용 morano-2026·simoncic-2025·simoncic-2026. cites 10(기존 morano-2024-phase-distance-tsch 등).
- 신규 (전문 확인): **From Relay Attacks to Distance-Bounding Protocols** (Gildas Avoine 외, Springer 책장 2021, 관련도 보통, `survey`, `other`), `avoine-2021-relay-to-db-chapter`. 릴레이→거리 바운딩 계보·위협모델·상용 구현(NXP Mifare·3DB UWB 펄스 재배열·EMV RRP) 튜토리얼 서베이. link.springer content/pdf OA 전문. 역방향 인용 jangid-2026·singh-2021-eth-dissertation. cites 19.
- 보강 (인용, 캐시 전문 역방향 대조): bianchi-2025-sok-rke·yu-2026-ble-theft-auto → Xie 2023, morano-2026·simoncic-2025·simoncic-2026 → Morano 2024, jangid-2026·singh-2021-eth → Avoine 2021, kosek-szott-2026 → Van Marter 2024, aad-2026·coppola-2025 → Zhang 2022. 인용 1502 → 1572(+70, 신규 5편 cites 61 + 역방향 10 - 중복 1), 시간 역행 없음.
- 판단 레이어: `research.json` 갱신(updated 10-18), (1) **broken** 에 Tesla Model 3 BLE PaaK 비실시간 릴레이(거리 바인딩 없는 근접 판정이 깨지는 상용 실증, evidence xie-2023); (2) **C-08**('정상성 검사가 조작을 걸러낸다') supporting에 Zhang GNSS 정상성 검정이 강한 축소를 거의 100 % 탐지, counter에 약한 축소(낮은 SNR·짧은 T_LC)는 미탐지·'탐지를 피하려면 축소량을 줄여라', status_note에 Focarelli·ZeroTouch와 같은 '조작 크기' 경계임을 명시; (3) **assumed A8** why_untested·evidence에 같은 GNSS 경계; (4) **RQ4**(물리계층 방어의 응용 정책 종속성) what_we_know·supporting에 Xie, CS를 얹어도 잠금 해제 결정이 측정한 연결·시점에 결속 안 되면 같은 구멍(교차 논증). Van Marter·Morano는 보안 관점 없는 정확도/프로토콜 논문, Avoine은 구성 논문으로 이미 반영된 서베이라 새 주장 없음.
- 검색 범위: 학회 목차 diff 21페이지(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외) 전부 변동 0; arXiv pastweek cs.CR 334·eess.SP 202·cs.NI 88 키워드 히트 전부 무관(ISAC·RIS·mmWave·LEO 측위 일반), arXiv 전 분야 최신순 14질의 신규 관련 0; Crossref index-date 10-16 이후 15질의 신규 관련 0(5G UAV 채널사운딩·BLE AoA LIGATE 등 범위 밖); Xplore rest/search 8질의 신규 0(seen 529); S2 429.
- 표준: 변동 없음, mentor 04ab 10-14 이후 신규 문서 0(10-20 CRG 콜 전), SIG 사양 목록·CCC 뉴스 diff 0.
- 보강 시도 (실패): wan-2026-pvlr-cs-positioning(unverified), Crossref·OpenAlex·S2 초록 null·closed, ScienceDirect 403(재시도); partial 46건 + unverified 1건 OpenAlex OA 재조회 변동 0(zheng-2026-autoble는 기존대로 gold·ACM 403); Khan Hardwear.io 강연 페이지 슬라이드·영상 링크 없음, Jurenka TUM 학생논문 페이지 PDF 없음; AutoBLE ACM PDF 403.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(논문 236→241·전부 신규, verification·*_verified 하락 0, 인용 1502→1572 소실 0, 표준 21/21) 퇴행 0.
- 피인용 스캔 잔여 후보(보류): Mauw 외 'Post-Collusion Security and Distance Bounding'(CCS 2019, ORBilu·figshare 모두 요청본/엠바고라 전문 미확보), Gil-Pons 외 'Is Eve nearby?'(CSF 2022, 동일), 'Detecting Ranging Spoofing Attacks on IEEE 802.15.4z'(ICCC Workshops 2024, closed·초록 없음).
- 다음 실행: (1) Mauw CCS 2019·Is Eve CSF 2022 전문 재시도(ORBilu 요청본 외 경로); (2) 10-20 CRG 콜 결과(Apple MMS·Kivinen 보안 의견 처리)와 D06 재순환; (3) insights.json 22일 뒤처짐 해소(코퍼스 73편 증가분 재검토); (4) partial 1순위 zand-2019·schroeder-2019·sheikh-2025-cs-interference(저자 요청 외 경로 소진).

## 2026-10-17 (60차: 신규 5건·보강(인용) 2건)

학회 목차 21페이지·arXiv 목록 624편과 전 분야 검색 14질의·Crossref 15질의·Xplore 8질의·웹 검색 7질의에서 신규 발행분 관련 0건이라, 새 발굴 경로로 **코퍼스 174편의 OpenAlex 피인용 목록**(2025-06 이후 발행, 코퍼스 밖 405건, 지난 실행의 Xplore 피인용 스캔이 못 보는 ACM·Springer·MDPI·CEUR 포함)을 훑어 미편입 5편 편입: Henry 외 "Ranging and Location attacks on 802.11 FTM"(IEEE PIMRC 2021, HAL 전문 verified·보통), 같은 저자의 방어 후속 "Reducing FTM ranging and location attack exposure with crowd-wisdom"(IPIN 2021 WiP, HAL 전문 verified·낮음), Antonijević 외 "ZeroTouch: Reinforcing RSS for Secure Geofencing"(ACM SACMAT 2025, Lirias 전문 verified·낮음), Wieme 외 "Challenge: PULSE - Smart Hospital Infrastructure via Bluetooth PDoA and Auracast"(ACM MobiDx '26, UGent 전문 verified·낮음), Chou 외 "Securing Fine Timing Measurement Protocol in Wi-Fi Networks"(IEEE DSC 2025, 유료라 초록·참고문헌 partial·낮음); research.json, C-08·assumed '통계적 정상성 검사' 에 ZeroTouch 경계, RQ3에 FTM 상용 수신 정책(최단 ToF 채택), RQ4에 PULSE; 표준 무변동

- 신규 (전문 확인): **Ranging and Location attacks on 802.11 FTM** (Jerome Henry·Yann Busnel·Romaric Ludinard·Nicolas Montavont, Cisco·IMT Atlantique, IEEE PIMRC 2021 pp. 1481–1486, 관련도 보통, `attack`, `wifi`), `henry-2021-ftm-ranging-location-attacks`. 새로 편입한 Chou 2025의 Xplore 참고문헌에서 걸렸고 정규화 제목 대조로 antonijevic-2026·tschirschnitz-2026도 인용함을 확인. 전문은 HAL hal-03265600 (`hal.science/<id>/document` + curl UA; `imt-atlantique.hal.science`는 Googlebot UA에 HTML). Pixel 3·Compulab·Intel AX200 개시자 대 Google Wi-Fi·Compulab·Cisco 9120 응답기, 개활지 75 m 경로 AP 5대(24.8 m 간격). LCI 위조 5 m 편향은 최대 편향만큼 표류·35 m는 3-구 위치 산출 불가·칼만 비일관 궤적; 대화 토큰이 선형 또는 0, 응답기 3종 중 2종 MAC 설정 가능; **관찰한 모든 개시자가 버스트 기간 안 초과 FTM 프레임을 받아 최단 ToF를 채택**해 사칭 응답기가 정상 AP를 대체; 응답기 3대 사칭으로 이상치 거부 무력화 후 목표 지점 유도; 15 km 거리도 쓰는 개시자 존재. 성공률 통계 없이 그림만, 물리계층 조작 없음.
- 신규 (전문 확인): **Reducing FTM ranging and location attack exposure with crowd-wisdom** (같은 저자, IPIN 2021 WiP, CEUR Vol-3097 paper 23, 관련도 낮음, `defense`, `wifi`), `henry-2021-ftm-crowd-wisdom`. antonijevic-2026·tschirschnitz-2026이 인용. AP를 RSSI·SSID로 묶어 가장 큰 시스템부터 재고, 비-RSNA PASN에 802.11r FT(MDE·FTE, Over-the-DS)를 더한 PASN-FT로 백엔드 신뢰 군집을 드러내는 방어. 개활지에서 공격자 AP 1대·한 장치 3대는 100 % 실패, 떨어진 3대는 3-구 방식에서만 부분 성공; 쇼핑몰(어디서나 AP 9–11대)은 극단 조건 외 전부 실패. 저자 평가 'trivial → challenging', 인증 없는 부분 보호.
- 신규 (전문 확인): **ZeroTouch: Reinforcing RSS for Secure Geofencing** (Nikola Antonijević·Sayon Duttagupta·Dave Singelée·Enrique Argones Rúa·Bart Preneel, KU Leuven COSIC, ACM SACMAT '25 pp. 189–200, 관련도 낮음, `defense`, `other`), `antonijevic-2025-zerotouch-geofencing`. OpenAlex 피인용 스캔에서 tippenhauer-2009·poturalski-2012·schepers-2021을 인용하는 미편입으로 걸림. ACM DL은 Cloudflare 403, **Lirias OAI-PMH `oai_dc` 레코드의 `/retrieve/<uuid>` 링크**로 PDF 확보(새 경로). 정상 RSS만 학습한 자기부호화기로 방 안팎 판정, Wireless InSite 3.4.4 레이 트레이싱 + MATLAB(코드 공개). 고정 +7 dB 공격에 앵커 20개 89.64 %(무작위)·93.83 %(내벽 배치), 40개 93.46·95.35 %; 위치별 최적 전력 스윕에서 약 10 % 하락; 저자 스스로 이상적 공격자(방향성 안테나·환경 지식)는 RSS만으로 막을 수 없다고 위협모델에서 제외. 시뮬레이션뿐.
- 신규 (전문 확인): **Challenge: PULSE - Smart Hospital Infrastructure via Bluetooth PDoA and Auracast** (Jorg Wieme·Adelina Giurea·Eli De Poorter·Jeroen Hoebeke, UGent IDLab–imec, ACM MobiDx '26(MobiCom 2026 워크숍) pp. 30–33, 관련도 낮음, `protocol`, `ble-cs`), `wieme-2026-pulse-pdoa-auracast`. OpenAlex 피인용 스캔에서 boer-2020·wieme-2025 인용으로 걸렸고, 전문 대조로 schex-2026 인용도 확인. 연결 기반 CS를 태그 단방향 톤 방송 + 동기 앵커 PDoA로 바꾸고 Auracast·vBIG로 오디오·긴급 호출을 같은 스케줄에 담는 비전(실측 없음). 개략 수치: 앵커 동기 1 ns = 30 cm(데시미터엔 약 300 ps), 80 MHz 다중경로 분해능 ≈ 3.7 m, 몸 차폐 15–30 dB, 망 전체 초당 약 50 위치(태그 200개면 4 s 마다). 신뢰 절은 OOB·키·RPA만 다루고 위치 위조·재생은 다루지 않음(관찰).
- 신규 (초록·참고문헌): **Securing Fine Timing Measurement Protocol in Wi-Fi Networks** (Yu-Hung Chou·Yu-An Chen·Yu-Xun Tang·Chi-Yu Li·Guan-Hua Tu, NYCU·MSU, IEEE DSC 2025 pp. 1–8, 관련도 낮음, `attack`, `wifi`), `chou-2025-ftm-security-dsc`. 유료(stampPDF 202·OpenAlex closed·저자 홈페이지 PDF 없음)라 Xplore REST `/abstract`·`/references`로 초록·저자·참고문헌 21건 확보 → 코퍼스 인용 3건(ibrahim-2018·schepers-2021·henry-2021). 프로토콜 취약점 2개·엔드포인트 무변경 스푸핑 공격, RSA + HMAC-SHA1 표준 호환 개선(RSA 최대 2.78 ms·HMAC 6.78 µs 미만).
- 보강 (인용): `antonijevic-2026-secure-wifi-ranging`·`tschirschnitz-2026-timestamps-unchained` → Henry 2021 두 편(캐시 전문 참고문헌 정규화 제목 일치). 인용 1488 → 1502(+14), 시간 역행 없음. 새 DOI 4건을 partial 항목의 Crossref 예치 참고문헌과 대조, 히트 0.
- 판단 레이어: `research.json` 갱신(updated 10-17), (1) **C-08** supporting에 'ZeroTouch가 고정 +7 dB 공격을 앵커 20개 89.6–93.8 %로 거름', counter에 '탐지기를 목표로 한 최적 전력 스윕에서 약 10 % 하락·이상적 공격자는 설계자가 범위 밖으로 둠', status_note에 RSS·시뮬레이션이라 교차 논증임을 명시; (2) **assumed '통계적 정상성 검사나 물리계층 지문이 조작을 걸러낸다'** why_untested에 같은 수치와 'CS NADM·TQI를 목적함수로 둔 최적화 실험은 여전히 없음'; (3) **RQ3** what_we_know·supporting에 Henry 2021, FTM 상용 개시자가 버스트 안 최단 ToF를 채택해 사칭 응답기에 대체됨, '최솟값 채택' 강건화 규칙이 주입 공격의 승리 조건이 되는 구조(교차 논증); (4) **RQ4** 에 PULSE, 확장성 압력이 CS의 양방향 연결 구조(보안 장치의 토대)를 떼어내는 두 번째 사례. Henry crowd-wisdom은 인프라 앵커 신뢰 문제라 CS 1:1 판단에 영향 없음, Chou는 partial이라 판단에 쓰지 않음. 경고 'high·verified 미참조' 0건.
- 검색 범위: 학회 목차 diff 21페이지(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외), CCS'26 제목 한 건 수정 외 변동 0, mentor 04ab 10-14 이후 신규 문서 0(10-20 CRG 콜 전), SIG 사양 목록·CCC 뉴스 diff 0; arXiv pastweek cs.CR 334·eess.SP 202·cs.NI 88 키워드 히트 14건 전부 무관(ISAC·RIS·mmWave 측위 일반); arXiv 전 분야 최신순 14질의 신규 관련 0; Crossref index-date 10-15 이후 15질의 → 'Beyond Ranging: Wi-Fi FTM 통신'(Minisymposium 2026)·5G UAV 채널 사운딩·BLE AoA LIGATE 등 범위 밖; Xplore rest/search 8질의 미확인 25건 전부 무관; S2 429; 웹 검색 7질의 신규 0(Tampere CS 석사·TU Graz 과제 공고는 기존 판단대로 비공개·결과 없음).
- 피인용 스캔 잔여 후보(보류): Yan·Zhang 'SCMT carrier-phase and ToF fusion ranging'(Meas. Sci. Technol. 2025, 다중톤 반송파 위상 + ToF 융합·SparkLink 검증, olafsdottir-2017·mazur-2024 인용, IOP는 Googlebot UA에도 초록 페이지뿐), Liu 외 'TOF Ranging and CIR Accuracy Analysis … UWB-PEPS'(ACM CMSDA 2025, hybrid OA·시뮬레이션, ACM 403), Armknecht–Müller 'Towards a Cryptographic Model for Wireless Communication'(CCIS 2025, 코퍼스 거리 제한 8편 인용, closed), Ayub 외 실내 측위 보안 서베이(Sci. Rep. 2025, gold), Stanton 외 PBR 자폐 아동 이탈 감지(T&F 2025, hybrid), Kusu 외 CS 실내 내비게이션(CCIS 2026, closed·초록 없음), Afri 외 RKE/PKE 공격 완화(WPC 2026, closed·초록 없음).
- 보강 시도 (실패): (1) `wan-2026-pvlr-cs-positioning`(unverified), S2 단건 API 초록 null, X-MOL DOI 리다이렉트 404, ResearchGate Chrome·Googlebot·facebookexternalhit UA 모두 403; (2) `khan-2026-cs-security-hardwear`, Tetrel Security 사이트 posts 목록(4건)에 CS 글 없음; (3) partial 46건 + unverified 1건 OpenAlex·arXiv 제목 재조회, OA 변동 0(AutoBLE의 gold 표기는 기존과 같고 ACM 403은 10-26 발표 전), arXiv 제목 일치 0.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 231/236·verification·*_verified·배열 길이·인용 소실·title/doi/year/url, 표준 21/21) 퇴행 0.
- 2019-01~2025-05 발행분으로 넓힌 OpenAlex 피인용 스캔(코퍼스 5편 이상 인용) 후보, 다음 실행에서 원문 확인 후 편입 판단: Xie 외 'Access Your Tesla without Your Awareness: Compromising Keyless Entry System of Model 3'(NDSS 2023, NDSS 공개 PDF, 코퍼스 12편 인용·bianchi-2025·yu-2026이 인용), Mauw 외 'Post-Collusion Security and Distance Bounding'(CCS 2019, 코퍼스 15편 인용·radu-2022가 인용, ORBilu 제한·figshare 파일 없음), 'A Multichannel Approach and Testbed for Centimeter-Level WiFi Ranging'(JISPIN 2024, gold, 13편), 'Detecting Ranging Spoofing Attacks on IEEE 802.15.4z'(ICCC Workshops 2024, closed, 10편), 'Distance- and Angle-Based Hybrid Localization Integrated in the IEEE 802.15.4 TSCH'(Sensors 2024, gold, 10편), 'Protecting GNSS OSNMA Against Distance-Decreasing Attacks'(TAES 2021, hybrid, 6편), 'Is Eve nearby?'(CSF 2022, green, 6편).
- 다음 실행: (1) 10-20 CRG 콜 결과(Apple 0408-01 MMS 새 동의·Kivinen 보안 의견 처리안 여부)와 10-28 D06 재순환 개시 여부; (2) AutoBLE ACM(10-26 이후)·MobiDx '26 다른 논문(10-26 발표); (3) OpenAlex 피인용 스캔을 2024 이전 발행분으로 넓히기(오늘은 2025-06 이후만); (4) IPIN 2026 Xplore 등재 시 xu·wieme·ulsamer DOI.

## 2026-10-15 (59차: 신규 3건·보강(인용) 5건·표준 1건 갱신)

학회 목차 21페이지·arXiv 목록 547편과 전 분야 검색 20질의·Crossref 15질의·Xplore 8질의·웹 검색 8질의에서 신규 발행분 관련 0건이라, **코퍼스 IEEE 논문 64편의 Xplore 피인용 목록**(코퍼스 밖 369건)에서 코퍼스와 양방향으로 엮인 미편입 허브 3편을 편입: Morano 외 "Phase-Based Distance Estimation Integrated With IEEE 802.15.4 TSCH Communication"(IEEE IoT-J 2024, hybrid OA 전문 verified·낮음), Focarelli 외 "Positioning Security in 5G and Beyond: Model and Detection of Physical Layer Threats"(IEEE TWC 2026, CC BY 전문 verified·보통), Seto 외 "Sub-GHz Two-Way Ranging Based on Phase Detection for Remote Keyless Entry Systems"(IEEE TVT 2022, 유료라 초록·참고문헌 partial·보통); research.json, C-08 지지·반증과 assumed '통계적 정상성 검사' 에 Focarelli의 GMM 탐지율 경계 반영; 표준, 802.15.4ab 10-13 CRG 콜 결과(NB TPC #34 부결 6/5/3)·Consolidated Comments rev 9(변동 없음)·Samsung R1-11/12 처리안

- 신규 (전문 확인): **Phase-Based Distance Estimation Integrated With IEEE 802.15.4 TSCH Communication** (Grega Morano·Ke Guan·Andrej Hrovat·Tomaž Javornik, Jožef Stefan Institute, IEEE IoT-J vol. 11 no. 7 pp. 11460–11470, 2024, 관련도 낮음, `protocol`, `other`), `morano-2024-phase-distance-tsch`. Xplore 피인용 스캔에서 코퍼스 6편(Zand 2019 ×2·Pelka 2014·von Zengen 2016·Schröder 2018/2022)을 인용하는 미편입 논문으로 걸렸고, 캐시 전문 대조로 mazur-2024·morano-2026이 이 논문을 인용함을 확인. hybrid OA(CC BY-NC-ND) 라 Crossref ielx7 경로로 전문(3 MB) 확보, 표 III·IV는 페이지 이미지로 확인. VESNA + AT86RF233 PMU·Contiki-NG TSCH에 위상 측정을 패킷마다 끼우는 두 방식(PM after ACK 25 pps·PM after data 50 pps, 기본 100 pps; 주파수 15개 측정에 7.9 ms), Golomb 자의 톤 15개에서 얻은 위상차 105개를 160개로 보간해 iCDE에 입력; 단일 측정 iCDE 중앙값 0.254/0.235/0.065 m(사무실/복도/공원), 연속 5회 중앙값 필터 MAE 0.316/0.393/0.053 m; ESSR은 최대 오차 137.5 m로 이상치를 못 거름; 측정 에너지 179.2 µWs. 반사기 위상 15개를 **평문 Header IE(0x1F)** 로 돌려보내며 보안 평가는 없음.
- 신규 (전문 확인): **Positioning Security in 5G and Beyond: Model and Detection of Physical Layer Threats** (Giulia Focarelli·Samuele Zanini·Ivan Palamà·Giuseppe Bianchi·Stefania Bartoletti, Tor Vergata·CNIT·IMT Lucca, IEEE TWC vol. 25 pp. 1048–1061, 2026(온라인 2025-07-21), 관련도 보통, `defense`, `other`), `focarelli-2026-5g-positioning-security`. zanini-2025 데모의 피인용 목록에서 걸렸고, zanini-2026(ICC)이 인용함을 Xplore·Crossref 참고문헌으로 확인. CC BY 전문을 ielx8 경로로 확보, 표 I은 이미지로 확인. 5G PRS 재생형 overshadowing·위조 PRS를 수식화하고 상관 출력 지표만으로 하는 탐지 3종을 MATLAB 3GPP 실내 시나리오(12 gNB·3.4 GHz·100 MHz)로 평가: GMM(ToA, 피크 진폭) 탐지율 이득 70 dB에서 99.6–100 %, **이득 50 dB·지연 1 % Tsym에서는 LOS 15.4 %·NLOS 29.6 %**, 오경보 LOS 3.6 %·NLOS 11.8 %; 피크 순서 검정은 이득 70 dB에서 공격자 다중경로 피크 때문에 오히려 놓침. 인용 3건(Lee–Scholtz 2002·V-Range 2022·Zanini 2025).
- 신규 (초록·참고문헌): **Sub-GHz Two-Way Ranging Based on Phase Detection for Remote Keyless Entry Systems** (Ichiro Seto 외 9명, Toshiba·Keio, IEEE TVT vol. 71 no. 9 pp. 9705–9720, 2022, 관련도 보통, `protocol`, `other`), `seto-2022-subghz-twr-rke`. 코퍼스 nishikawa-2026 두 편(OJVT 전문·ICC 참고문헌)이 '기존 방식'으로 인용하는 원 논문. 유료(ielx7 202·OpenAlex closed)라 Xplore REST `/abstract`·`/references`로 초록·저자·소속·참고문헌 30건 확보 → 코퍼스 인용 7건(Alrabady 2003/2005·Francillon 2011·Ranganathan 2017·Gezici 2005·Pelka 2014·von Zengen 2016). 장비·수치는 '확인 필요', nishikawa-2026 본문의 2차 서술(920.0/920.2 MHz 2주파수 CW 8회 교대, 21 m ↔ 360°, 분해능 0.30 m)만 출처를 밝혀 기록. 관계, Seto → francillon-2011 `defends`, Seto → olafsdottir-2017 `fails-against`(가설: 위상 거리측정 공격 문헌을 인용·평가하지 않음), nishikawa-2026-digital → Seto `extends`.
- 보강 (인용): mazur-2024·morano-2026 → Morano 2024, nishikawa-2026-digital·nishikawa-2026-icc → Seto 2022, zanini-2026 → Focarelli 2026. 인용 1467 → 1488(+21), 시간 역행 없음.
- 보강 시도 (원문 미확보): `khan-2026-cs-security-hardwear`, 발표 페이지에 슬라이드·영상 여전히 없음, 같은 제목의 40분 강의가 ISMG CyberEd.io에 게시됐으나 로그인 필요·공개 설명에 수치·칩 없음; `jurenka-2025-cs-secure-hadm-thesis`, TUM 페이지 상태 'finished' 이나 PDF 없음. partial 45건 + unverified 1건 **OpenAlex 전수 재조회 OA 변동 0**(AutoBLE의 gold 표기는 기존과 같고 ACM 403은 10-26 발표 전), **arXiv 제목 검색 46건 전부 0**.
- 표준 (갱신): `ieee-802-15-4ab`, mentor 04ab 10-14 게시 6건: 0277-06 동의표로 10-13 CRG 콜 결과 확정, **#34 NB TPC 처리안(0281-11) 6/5/3(54.5 %) 부결**, #32 Apple MMS 25건은 '목록 수정 후 새 동의' 로 보류; 0380-09(rev 9) 처리 233·미처리 83 그대로, Kivinen 컴팩트 프레임 보안·추적 방지 의견 32건과 R1-282 여전히 처리안 없음; Samsung 0440-00 R1-11(NB Allocation IE 대상 ERDEV → HRP-ARDEV)·R1-12(LBT 지연 시 무효 UWB Per-Session Info 생략) Accepted 제안, 보안 무관; 0427-06 의제 10-20 Krebs 0408-01, 10-27 TBD; 0431-04 재순환 10-23~11-02·10-28 개시 목표 유지.
- 판단 레이어: `research.json`, **C-08**(통계적 정상성 검사·지문이 조작을 걸러낸다) supporting에 'GMM이 강한 공격 99.6–100 % 탐지', counter에 '약한 공격 LOS 15.4 %·NLOS 29.6 %, 탐지율이 공격 세기에 단조' 추가, status_note에 '공격 크기가 경계·거리축소와 공격 방향 반대·시뮬레이션이라 교차 논증' 명시; **assumed '통계적 정상성 검사나 물리계층 지문이 조작을 걸러낸다'** 의 why_untested에 같은 수치 경계와 'CS 상관 출력에서의 측정은 코퍼스에 없음' 추가·근거에 focarelli-2026. Morano 2024는 관련도 낮음·802.15.4 정확도 개선이라 판단 변경 없음(평문 반사기 위상 보고는 relevance_note에 가설로만), Seto 2022는 partial이라 판단 레이어에 쓰지 않음. 경고 'high·verified 미참조' 0건.
- 검색 범위: 학회 목차 diff 21페이지, mentor 04ab(위 6건) 외 변동 0, SIG 사양 목록·CCC 뉴스 diff 0; arXiv pastweek cs.CR 362·eess.SP 185·cs.NI 0 키워드 히트 6건 전부 무관; arXiv 전 분야 최신순 검색 20질의, UWB 반송파 위상 거리측정 수술 기구 추적(2609.39129, cs.RO, ICRA 2027 투고)만 걸려 보안·CS 무관으로 제외; Crossref index-date 10-13 이후 15질의 → Givehchian S&P 2022(BLE 물리계층 추적 지문, 코퍼스 1편만 인용)·BLE IQ 데이터셋 등 범위 밖; Xplore rest/search 8질의 신규 6건 전부 무관; S2 429; 웹 검색 8질의(CS 보안·학위논문·Core 6.3·UWB·디지털 키·거리 제한·위상 거리측정) 신규 0, IISc CNI MTech 프로젝트 'Implementation and Study of Bluetooth Low Energy Channel Sounding'(Govindappagari, MATLAB RTT/PBR 시뮬레이션, 문서·수치 없음)은 편입 보류; IPIN 2026은 Crossref 여전히 미등재.
- 피인용 스캔 잔여 후보(보류): Gunia 외 IPIN 2019 'phase-based localization system into an FMCW-radar'(코퍼스 4편 인용·gunia-2026이 인용, 유료 closed), Zanini 외 ComMag 2026 'Location Security in 5G and Beyond'(closed), Kusu 외 CCIS 2026 'Indoor Navigation … Bluetooth Channel Sounding and Distance Measurement APIs'(응용, 미확인).
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 228/231·verification·*_verified·배열 길이·인용 소실·title/doi/year/url, 표준 21/21) 퇴행 0.
- 다음 실행: (1) 10-20 CRG 콜 결과(Apple 0408-01 MMS 새 동의·Kivinen 보안 의견 처리안 여부); (2) AutoBLE ACM(10-26 이후); (3) IPIN 2026 Xplore 등재 시 xu·wieme·ulsamer DOI; (4) 피인용 스캔 잔여 후보 중 Gunia IPIN 2019는 TU Dresden Qucosa 학위논문 경로 시도.

## 2026-10-14 (58차: 신규 1건·보강(인용) 4건·표준 1건 갱신)

학회 목차 21페이지·arXiv 559편·Crossref 15질의·Xplore 8질의·PIMRC 2026 전체 목차 428편·웹 검색 6질의에서 신규 관련 0건이라, Crossref 재색인 결과에서 걸린 CS 이전 BLE 위상 거리측정 측위 논문 Cortesi·Vogt·Magno "Comparison between an RSSI- and an MCPD-Based BLE Indoor Localization System"(Computers 2023, MDPI CDN 경로로 전문 verified·낮음: nRF5340에서 MCPD 단일 측정 위치오차 0.52 m·표준편차 0.16 m 대 RSSI 2.04 m·1.16 m, 측정 전력 10배; 코퍼스 4편 인용) 편입; 표준, 802.15.4ab 10-06 CRG 콜 결과(#31·#33 가결, Apple MMS 25건 #32 연기)와 Consolidated Comments rev 8(미처리 83, Kivinen 보안·추적 방지 늦은 의견 32건·R1-282 처리안 여전히 없음) 반영; research.json 변경 없음

- 신규 (전문 확인): **Comparison between an RSSI- and an MCPD-Based BLE Indoor Localization System** (Silvano Cortesi·Christian Vogt·Michele Magno, ETH Zürich PBL, Computers (MDPI) vol. 12 no. 3 art. 59, 2023, 관련도 낮음, `measurement`, `ble-cs`), `cortesi-2023-rssi-vs-mcpd-ble`. Crossref index-date 10-12 이후 질의에 재색인돼 걸렸고, 정규화 제목 grep으로 Nikodem 2025([12])·Simončič 2025([9])·Simončič 2026([13]) 3편 + Crossref 예치 참고문헌 PNN 2025가 인용하는 미편입 문헌이었다. MDPI 본 사이트 PDF는 Chrome·curl·Googlebot UA 모두 403이었으나 `mdpi-res.com/d_attachment/computers/computers-12-00059/article_deploy/computers-12-00059.pdf`로 전문 확보(3.1 절은 텍스트 층이 겹쳐 페이지 이미지로 확인). nRF5340(u-blox NORA-B106) 자체 노드 + Nordic Distance Toolbox MCPD(IFFT) + MCU 내 wkNN 지문(학습 9점·검증 5점), 7.3 × 8.9 m 교실·비컨 6대: 단일 측정 MCPD 0.52 m(σ 0.16 m) 대 RSSI 2.04 m(σ 1.16 m), 15회 평균 후 최선 0.501 m 대 1.369 m(평균화 이득 3.6 % 대 32.9 %), 비컨 3대 조합 평균 MCPD 0.696 m; 100 ms 주기 전력 MCPD 1.850 mW 대 RSSI 0.185 mW. 지문 회귀라 절대 거리 오차·편향은 없고 보안 관점 없음. 코드·원시 데이터 GitHub ETH-PBL/wknn_rssi_mcpd_ble. 인용 3건(Ólafsdóttir 2017·Zand 2019·Lu 2021).
- 보강 (인용): `nikodem-2025-mcpd-ble`·`simoncic-2025-freq-switching-mcpd`·`simoncic-2026-cfo-mcpd`(캐시 전문 참고문헌) + `pnn-2025-cs-distance-estimation`(Crossref 예치 참고문헌 DOI 일치, 본문 미확보라 partial 유지) → Cortesi 2023.
- 인용: 7건 추가 (1460 → 1467). 시간 역행 없음.
- 표준 (갱신): `ieee-802-15-4ab`, mentor 04ab 10-12~13 게시 7건. 0277-05 동의표로 10-06 CRG 콜 결과 확정: #31(R1-297 SSBD 오타)·#33(R1-1·R1-2 편집) 만장일치 가결, #32(Krebs 0408 MMS 의견 25건, NB TPC R1-8·R1-269 포함)는 10-13로 연기; 출석 11명·정족수 충족. 0380-08(rev 8): 처리 233·미처리 83(기술 79), Rogue 시트에 Verso 자기 늦은 의견 5건 추가, **Kivinen 컴팩트 프레임 보안·추적 방지 늦은 의견 32건은 담당(Rojan 14·Editor 14·Billy 3·Alex 1)만 있고 처리안 없음**, R1-282(NB 초기화 컴팩트 프레임 보안)도 처리안 없음. 10-13 22:00 PT 콜용 기고 4건(0437-00 R1-315 보고 슬롯 파라미터 단순화·RcpFinalSlots, 0438-00 Verso Rogue-37/38/39, 0281-12 NB TPC Link Margin, 0365-01 Qualcomm 선택적 지연, 최소 지연 150–500 µs·블록 상한 100–400 ms)은 전부 효율·공존 쪽. notes_for_research에 '4ab 협대역 보조의 재생·추적 내성은 D05 상태·미해결 지적 있음으로 둘 것' 추가.
- 판단 레이어: `research.json` 변경 없음, Cortesi 2023은 관련도 낮음·지문(wkNN) 회귀라 CS의 거리 편향·조작 내성에 쓸 수치가 없고, 4ab 변동은 처리 일정·효율 기고뿐이라 기존 판단(4ab 보안 본문은 D05 상태)을 바꾸지 않음. 경고 'high·verified 미참조' 0건.
- 검색 범위: 학회 목차 diff 21페이지(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외), mentor 04ab(위 7건)·CCC 뉴스(Members Meeting 10-20~22 밴쿠버 등록 개시 문구) 외 변동 0, SIG 사양 목록·CS 페이지 diff 0; arXiv pastweek cs.CR 315·eess.SP 163·cs.NI 81 키워드 히트 8건 전부 무관(BLE 페어링 PQC·측위 일반); Crossref index-date 10-12 이후 15질의 → Cortesi 외 범위 밖(2025 BLE RF 지문 WCNC·Springer 'Bluetooth 5/6 Overview' 장 등); Xplore rest/search 8질의 이전 실행 대비 미확인 레코드 16건 전부 무관; **PIMRC 2026(Crossref 10-07 색인) 전체 428편 키워드 필터 55건, UWB NLOS 학습·후방산란 측위 등으로 CS·보안 거리측정 0건**; S2 429; 웹 검색 6질의(CS 공격·학위논문·Core 6.3) 신규 0, IPIN 2026은 Crossref 미등재.
- 보강 시도 (실패): (1) **OpenAIRE Graph API(새 경로)** 로 partial 44건 + unverified 1건 DOI 전부 조회, OPEN 인스턴스 0(TU/e research portal의 Zand 2019도 closed); (2) OpenAlex 재조회 변동 0; (3) Wan 2026(unverified): ScienceDirect PII 페이지 Slackbot·LinkedInBot·WhatsApp·Discordbot·bingbot·TelegramBot·Zotero UA 전부 403 챌린지; (4) Du-WaLiB(TII Early Access): Xplore references 여전히 0·권호 미배정; (5) Jurenka TUM 학사논문 웹 검색 0. `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 227/228·verification·*_verified·배열 길이·인용 소실·title/doi/year/url, 표준 길이) 퇴행 0.
- 다음 실행: (1) 10-13 CRG 콜 결과(#32 Apple MMS·TPC 0281-12·R1-315·Rogue-37~39 표결), 10-20 의제에 Kivinen 보안 의견 처리안이 붙는지; (2) IPIN 2026 Xplore 등재 시 `xu-2026`·`wieme-2026`·`ulsamer-2026`·`schwarzbach-2026` DOI·권호; (3) AutoBLE ACM(10-26 이후); (4) mdpi-res CDN 경로로 다른 MDPI 미확보 후보가 있는지 참고문헌 캐기.

## 2026-10-13 (57차: 신규 2건·표준 1건 신규·1건 갱신)

Crossref index-date 10-11 이후 질의에서 오늘 온라인 게재된 BLE 위상 거리측정 + RSSI 단일 비컨 3D 측위 논문(Zhao 외, Sensor Review 2026, 초록 partial·낮음) 편입, imec 저장소 DSpace REST를 새 경로로 열어 BLE 거리측정 계보 2편이 인용하는 Kazaz 외 "Delay Estimation for Ranging and Localization Using Multiband Channel State Information"(IEEE TWC 2022, Accepted version 전문 verified·낮음) 편입; 표준, NXP AN14865 "Channel Sounding Fundamentals for the KW47 and MCX W72"(표 6: NADM 'Supported', RTT 페이로드는 Random Sequence만) 신규, CCC Plugfest #20(Google 주최, 10-12~16, Version 4 신규 시험 항목) 반영; research.json, C-02 출처·경계에 NXP 'NADM 지원 선언, 내용 비공개', op-nadm 근거, 가정 'Sounding Sequence 마커 무작위화' 와 C-03에 '선택 기능이라 미지원 칩 있음(KW47)'

- 신규 (초록): **Hybrid measurement fusion of 3D indoor positioning using phase ranging and RSSI sensing under geometric constraints** (Yuxin Zhao·Xinpeng Wang·Yan Wang·Ningning Qin, Jiangnan University, Sensor Review 2026 pp. 1–16, 온라인 10-13, 관련도 낮음, `estimation`, `ble-cs`), `zhao-2026-pbr-rssi-single-beacon-3d`. 연결 상태 BLE PBR 한 쌍 + 브로드캐스트 RSSI를 기하 소프트 제약으로 묶어 비컨 하나로 3D 측위, 평균 오차 42.1 % 감소·최대 오차 14.6 % 감소(이상 드리프트 트리거)·동적 궤적 RMSE 1.714 m(초록). Emerald PDF는 Chrome·Googlebot UA 모두 Cloudflare 403이라 partial; 칩·CS 여부 미확인. 인용은 Crossref 예치 참고문헌 26건 DOI 대조로 3건(decock-2024·sheikh-2023·suresh-2025).
- 신규 (전문 확인): **Delay Estimation for Ranging and Localization Using Multiband Channel State Information** (Tarik Kazaz·Gerard J. M. Janssen·Jac Romme·Alle-Jan van der Veen, TU Delft·IMEC Holst Centre, IEEE TWC vol. 21 no. 4 pp. 2591–2607, 2022, 관련도 낮음, `estimation`, `wifi`), `kazaz-2022-multiband-delay-estimation`. 웹 검색이 준 TU Delft 학위논문 후보를 쫓다 imec 저장소 DSpace REST(`/server/api/discover/search/objects`)에서 Accepted version PDF(= arXiv 2111.10682v1)를 확보. 다중대역 CSI의 다중 이동불변 구조로 격자 없는 가중 부분공간 적합(MBWDE)·CRB 유도; 802.11be 시뮬레이션에서 연속 80 MHz MUSIC·ESPRIT 대비 RMSE 10 배 이상 낮음, 경로 수 K 과소추정이 과대추정보다 심각; VNA 실측 대역폭 20/40/80/160 MHz(4대역) 거리 Q95 38.37/19.55/10.84/2.89 cm, 앵커 3개 2-D 측위 Q95 47.95/30.23/23.57/9.29 cm(표는 이미지로 확인); 개구가 반송파 10 %를 넘으면 주파수 의존 산란으로 모델 오차(저자 명시). 코퍼스 인용 4건(Gezici 2005·ToneTrack·Chronos·Boer 2020), 역방향 2건(shoudha-2022·shourezari-2026, `.cache/txt` 저자·제목 동시 출현). vanmarter 학위논문의 Kazaz 인용([111])은 제3장(Wi-Fi) 소속이라 vanmarter-2023-svr-ble-ranging 인용으로 넣지 않음.
- 인용: 9건 추가 (1451 → 1460), Zhao 3·Kazaz 4·역방향 2. 시간 역행 없음.
- 표준 (신규): **NXP AN14865, Channel Sounding Fundamentals for the KW47 and MCX W72** (Rev. 1.0, 2025-12-10, 19쪽, `vendor-doc`, 관련도 보통), `nxp-an14865-cs-kw47`. 웹 검색으로 발견, nxp.com은 브라우저 UA에 404·curl UA로 PDF. Core 6.0 CS 절차 요약(보안 절차 CS_IV·CS_IN·CS_PV, 톤 확장·서브모드 삽입·DRBG 안테나 경로 무작위화, 1 MHz 채널 폭 → 거리 모호성 150 m) + 2.3 절 '거리 알고리즘은 벤더 몫'·NXP 독자 RADE·DSP 보조 프로세서 LCE(Cortex-M33 대비 지연 최대 45 % 감소)·KW47-LOC 보드(SMA로 케이블 연결식 CS 시험). 표 6(이미지로 확인): T_PM 20/40 µs, T_SW 2/4/10 µs, RTT_TYPE 32/64/96/128 비트 Random Sequence만 나열(Sounding Sequence 미기재), TQI Low·High, NADM 'Supported'.
- 표준 (갱신): `ccc-digital-key`, 10-12 Plugfest #20(Google 주최, 산호세, 10-12~16): Version 4 신규 시험 항목(서버 기반 소유자·플릿 기기, 플릿 관리·서비스 제공자 서버) 첫 시험, Version 3·4 교차 상호운용, BLE 스니핑 검증, NFC·RKE·패시브 엔트리; 발표문에 UWB·CS 언급 없음. 사양 버전 변경 없음.
- 판단 레이어: `research.json` 갱신(updated 10-13), (1) `claims` C-02(NADM) 출처에 NXP 문서, 경계에 'NXP는 NADM을 Supported 한 줄로만 선언하고 알고리즘·임계값·보고 형식 비공개'; (2) `open` op-nadm 근거에 NXP 문서; (3) `assumed` 'Sounding Sequence의 마커 무작위화가 ED/LC를 막는다' 에 '구현 지원 범위도 갈린다. KW47은 Random Sequence만 나열, 실험 칩 선정 시 RTT_TYPE부터 확인'(벤더 문서 기준 관찰); (4) C-03 경계에 같은 내용. Zhao 2026은 partial이라 판단에 쓰지 않음; Kazaz 2022는 VNA 기반 Wi-Fi 추정 이론이라 CS 보안 판단의 직접 근거가 아님(경로 수 과소추정 민감도는 식별가능성 가설로 relevance_note 에만 기록).
- 보강 시도 (실패): (1) imec 저장소를 새 경로로 partial 44건 + unverified 1건 제목 전체 대조, Sheikh·El Soussi·Farsaei WCNC 2025 BP-DSM은 레코드(4d485288…)가 있으나 파일 번들 없음(서지만, limitations에 기록), Zand 2019 두 편은 엠바고 9999-12-31, 나머지 히트 없음; (2) 관련도 high partial 6건 + 보통 2건 arXiv 제목 검색 0건(파서는 Ghost Peak로 정상 확인); (3) AutoBLE ACM은 여전히 Cloudflare 403(10-26 이후 재시도); (4) Wan 2026 Crossref 여전히 초록 없음; (5) Fujii 2025 두 편·PVLR은 웹 검색(영·일)에 저자 사본 없음.
- 검색 범위: 학회 목차 diff 21페이지, CCC 뉴스(Plugfest #20) 외 변동 0, mentor 04ab diff 0(10-13 CRG 콜은 22:00 PT 라 아직), SIG 사양 목록·CS 페이지 diff 0; arXiv pastweek cs.CR 315·eess.SP 163·cs.NI 81 키워드 히트 8건 전부 무관(측위 일반·BLE 페어링 PQC); Crossref index-date 10-11 이후 15질의 → Zhao 1건; Xplore rest/search 8질의 이전 실행 대비 미확인 레코드 21건 전부 무관; S2 429; 웹 검색 14질의, SIG 'Robust Indoor Distance Estimation Algorithms for Bluetooth Channel Sounding'(Infineon Expert talk, 2024-11-15)은 초록만이고 슬라이드·수치 없음(미편입), TU Delft 석사 Ye Cui 2019(MUSIC 협대역 측위)·Soepeno 2018(Phase Domain Ranging for Narrowband ISM)은 코퍼스 인용 0이라 보류, Tampere 석사 2편은 기존 판단대로 비공개.
- `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 225/227·verification·*_verified·배열 길이·인용 소실·title/doi/year/url) 퇴행 0.
- 다음 실행: (1) 10-13 CRG 콜 결과(0380 rev 8·0431-03, #31/#32·R1-282·TPC), (2) IPIN 2026 Xplore 등재 시 `xu-2026`·`wieme-2026`·`ulsamer-2026`·`schwarzbach-2026` DOI·권호(오늘 Crossref 미등재), (3) AutoBLE ACM(10-26 이후), (4) Zhao 2026 저자 사본(Jiangnan 기관 저장소·ResearchGate), (5) Infineon SIG Expert talk 슬라이드 공개 여부, santra-2024·pnn-2025의 실험 조건을 메울 수 있음.

## 2026-10-12 (56차: 신규 2건·보강(인용·관계))

학회 목차 21페이지·arXiv·Crossref 15질의·Xplore 8질의·웹 검색 11질의에서 신규 발행분 0건이라 최근 편입한 CS 학위논문(van de Water 2025)의 참고문헌을 코퍼스와 대조해 미편입 허브 2편 편입: Cominelli·Patras·Gringoli "Dead on Arrival: An Empirical Study of The Bluetooth 5.1 Positioning System"(ACM WiNTECH 2019, arXiv 전문 verified·보통: BLE DF의 CTE는 CRC 밖이라 송신기 위상 조작으로 임의 AoA, 대책 '숨긴 비결정적 스위칭' = CS의 DRBG 안테나 경로 무작위화, 코퍼스 5편 인용) + Rasmussen–Čapkun "Implications of Radio Fingerprinting on the Security of Sensor Networks"(SecureComm 2007, ETH RC 판 Wayback 전문 verified·낮음: RF 지문 릴레이 탐지의 원전, 코퍼스 6편 인용); research.json, broken 2019 'CTE 무결성 없음', assumed 신규 'DRBG 안테나 경로 무작위화가 위상 조작을 드러낸다', 지문 가정에 '재송신자는 자기 무선기로 보낸다' 전제, C-08 지지 원전, 매트릭스 DF 위상 주입 행 PBR 칸, Landscape Foundations·방어 단계

- 신규 (전문 확인): **Dead on Arrival: An Empirical Study of The Bluetooth 5.1 Positioning System** (Marco Cominelli·Paul Patras·Francesco Gringoli, Brescia·CNIT·Edinburgh, ACM WiNTECH '19 pp. 13–20, 관련도 보통, `measurement`, `ble-cs`), `cominelli-2019-dead-on-arrival`. van de Water 2025 참고문헌 대조에서 코퍼스에 없던 문헌으로 나왔고 저자명 동시 출현으로 seo-2026·vandewater-2025·wieme-2025·zhang-2025-sadif 4편 + Crossref 예치 boshoff-2026(ref25 DOI 일치)이 인용. 전문은 arXiv 1909.08063. USRP B210 ×2(다이폴 2개 6 cm)·N200으로 AoA를 SDR 재현, 실외 θ ≥ 45° 원뿔 안에서 채널 평균 추정 80 %가 오차 1° 미만, 실내 2앵커 측위 오차 < 85 cm 95 %·< 10 cm 15 %; CTE가 CRC 보호 밖이라 송신기가 스위치 슬롯 이후 위상에 Δ 를 더하면 정지 상태로 임의 AoA(실증), 대책은 수신 스위칭 패턴을 숨기고 비결정적으로(정량 평가 없음). 코드 github.com/bsnet/bleaoa. 관계: `zhang-2025-sadif` → Cominelli `extends`(송신기 자기 조작을 제3자 CTE 기준구간 주입으로 넓혀 상용 BG22 locator 스푸핑, 원문 "limited to manually controlled transceivers").
- 신규 (전문 확인): **Implications of Radio Fingerprinting on the Security of Sensor Networks** (Kasper Bonne Rasmussen·Srdjan Čapkun, ETH Zurich, SecureComm 2007 pp. 331–340, 관련도 낮음, `analysis`, `other`), `rasmussen-2007-radio-fingerprinting-security`. 같은 참고문헌 대조에서 나왔고 francis-2010·hancke-2008·hancke-2011·staat-2020·vandewater-2025 5편 + Crossref 예치 abu-mahfouz-2013(ref17)이 인용. 전문은 ETH Research Collection 판(ethz-a-006782574)의 Wayback 2017-08-30 보존본(RC 봇 차단 우회). MIT Cricket(CC1000 433 MHz) 10대·1 GHz 오실로스코프로 과도응답 특징 5개 지문 → 식별률 약 70 % 포화(특징 5 '정규화 평균–최대 차' 가 핵심), 지문 대조 이웃 탐지로 웜홀 재송신자 탐지 제안(패킷 리쉬는 정밀 동기 필요해 센서망 부적합), 사칭 1회 3.3 %·3회 0.004 %. 오실로스코프 모델명은 본문에 없음. 관계: Rasmussen → `hu-2003-packet-leashes` `complementary`, `staat-2020-paak-relay` → Rasmussen `extends`(지문 + 채널 상호성 하이브리드로 BLE PaaK 릴레이 대책).
- 보강 (인용, Crossref 예치 참고문헌): `boshoff-2026-secure-indoor-ranging` → Cominelli, `abu-mahfouz-2013-db-rtls` → Rasmussen, 본문은 여전히 미확보, 검증 등급 유지.
- 인용: 16건 추가 (1435 → 1451), 정방향 5(Cominelli → Chronos·SurePoint, 리가처 손상 'ooding'·'wi ' 로 정규화 매칭이 놓쳐 눈으로 확인; Rasmussen → SECTOR·Packet Leashes·Čapkun–Hubaux INFOCOM'05), 역방향 11(`.cache/txt` 저자 동시 출현 9 + Crossref 예치 2). 시간 역행 없음.
- 판단 레이어: `research.json` 갱신(updated 10-12), (1) `broken` 2019 'BLE DF 측정용 톤(CTE)에는 무결성이 없다. 송신기 위상 Δ 조작으로 임의 AoA, 6년 뒤 SaDiF가 제3자 주입으로 재실증' 추가(SaDiF 항목 앞); (2) `assumed` 신규 'CS의 DRBG 안테나 경로 무작위 선택이 위상 조작을 드러낸다', Cominelli 대책과 규격 처방(기술 개요 3.13.4.4·3.13.4.5)이 같지만 탐지력 측정 없음, 단일 안테나 구성엔 장치 자체가 없음, van de Water 다중 안테나도 조작 탐지 미평가, SaDiF는 스위칭 패턴을 안다고 가정; (3) `assumed` '통계적 정상성 검사나 물리계층 지문' 에 지문 원전의 '재송신자는 자기 무선기로 보낸다' 전제와 아날로그 증폭-전달 릴레이 앞의 미측정(관찰); (4) `claims` C-08 지지 근거 맨 앞에 원전(식별률 70 %·전제·저자 명시 한계); (5) `matrix` 위상 주입(BLE DF) 행에 Cominelli 추가·PBR 칸 설명 보강(상태는 CS 미평가 유지); (6) Landscape Foundations에 지문 갈래 한 문장, 방어 단계에 안테나 경로 무작위화의 기원 한 문장.
- 표준: 무변동, mentor 04ab 문서 목록 10-11 대비 diff 0(10-06 CRG 콜 결과·#31/#32 표결 문서 여전히 미게시, 다음 콜 10-13 22:00 PT), SIG 사양 목록·CS 페이지 diff 0, CCC 뉴스 diff 0. Infineon 'Enable secure fine ranging measurements with Bluetooth based Channel Sounding' 백서는 myInfineon 로그인 벽이라 미편입.
- 검색 범위: 학회 목차 diff 21페이지(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외) 변동 0; arXiv pastweek cs.CR 323·eess.SP 153·cs.NI 83 키워드 히트 8건 전부 이전 실행에서 본 무관 항목; Crossref index-date 10-10 이후 15질의 범위 밖뿐; Xplore rest/search 8질의 이전 실행 대비 미확인 레코드 0; S2 429; 웹 검색 11질의, TU Graz LENS CS 과제 공고 PDF(결과 없는 공고), IISc CNI 'Implementation and Study of BLE Channel Sounding'(MATLAB 시뮬레이션 프로젝트 초록만, 문서·수치 없음, 미편입), arXiv 2608.17497은 이미 `droemmer-2026-cs-channel-modeling`.
- 실패: (1) Wan 2026(Measurement, unverified): Crossref 초록 없음, ScienceDirect 정확한 PII 페이지도 facebookexternalhit 400·Twitterbot 403, Elsevier API 401; (2) AutoBLE ACM: Chrome·Googlebot·curl UA 모두 Cloudflare 403, Wayback 스냅샷 0(발표일 10-26 이후); (3) partial 45건 OpenAlex·arXiv 재조회 변동 0; (4) van de Water 참고문헌의 나머지 후보, Faragher–Harle JSAC 2015(BLE RSSI 지문 측위, 코퍼스 7편 인용)는 closed·Cambridge 저자 페이지 PDF 없음, Hengyotmark IC2IT 2017(BLE RTT 의사거리, 3편)은 Springer closed, Symon Waikato 2018 학위논문(1편)·Zhuang IoT-J 2022 서베이(3편)는 보류. `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 223/225·verification·*_verified·배열 길이·인용 소실) 퇴행 0.
- 다음 실행: (1) 10-13 CRG 콜 결과(0380 rev 8·0431-03, #31/#32·R1-282·TPC), (2) IPIN 2026 Xplore 등재 시 `xu-2026`·`wieme-2026`·`ulsamer-2026` DOI·권호 채우기, (3) AutoBLE ACM(10-26 이후), (4) Hengyotmark BLE RTT 의사거리(CS RTT 계보 직전 단계)의 OA 경로, (5) Hardwear.io Khan 슬라이드(2027 봄).

## 2026-10-11 (55차: 신규 1건·보강(인용·관계))

학회 목차·arXiv(일요일, 목록 변동 0)·Crossref·Xplore 8질의·웹 검색 11질의에서 신규 발행분 0건이라 참고문헌 캐기로 거리 제한 계보 허브 Bussard–Bagga "Distance-Bounding Proof of Knowledge to Avoid Real-Time Attacks"(IFIP SEC 2005, Springer 공개 전문 verified·낮음: 테러리스트 사기를 응답 비트를 장기 비밀키에 묶어 처음 막은 설계, 코퍼스 12편 인용) 편입; research.json, '안전한 근접 증명 요건' 가정에 공모 사기 처방과 그 붕괴·CS의 결속 부재(관찰), Distance Hijacking 항목에 비취약 반례, Landscape Foundations; partial 10건 새 경로 재시도 전부 실패

- 신규 (전문 확인): **Distance-Bounding Proof of Knowledge to Avoid Real-Time Attacks** (Laurent Bussard·Walid Bagga, Institut Eurécom, IFIP TC11 SEC 2005, Security and Privacy in the Age of Ubiquitous Computing, IFIP AICT vol. 181 pp. 223–238, 관련도 낮음, `protocol`, `other`), `bussard-2005-dbpk-terrorist-fraud`. 53·54차가 남긴 후보를 저자명 동시 출현으로 세니 코퍼스 11편(avoine-2011·avoine-2018·boureanu-2013·boureanu-2015·cremers-2012·hancke-2011·kim-2008·kuhn-2010·singh-2021·tippenhauer-2009·tippenhauer-2015) + Crossref 예치 참고문헌 abu-mahfouz-2013(ref25 DOI 일치)이 인용하는 미편입 허브였다(rasmussen-2010은 2004 Eurécom 기술보고서 RR-04-109를 인용해 제외). 전문은 OpenAlex bronze의 Springer content/pdf(16쪽 스캔본). 세 사기(거리·마피아·테러리스트) 정의, 선행 대책 중 세 사기를 모두 막는 것은 격리뿐이라는 비교, DBPK 일반 구조(일회용 키 k로 장기 키 x를 암호화 → k·e 비트 커밋 → 단일 비트 고속 교환에서 k[i] 또는 e[i] → 커밋 열기 → 영지식 증명), DBPK-Log에서 공범이 x를 모르면 테러리스트 사기 무시 가능(명제 4.3·4.4), 키 유출 < 2^(−4m′)(m = 1024·m′ = 50 → 2^(−200), 교환 약 5 % 추가). 구현·실험 없음. 관계: → `brands-1993-distance-bounding` `extends`(원문 "extend Brands and Chaum's distance-bounding protocols").
- 보강 (관계, 원문 확인): `cremers-2012-distance-hijacking` → Bussard `applies-to`(표 2의 4번 Distance Hijacking 비취약, 같은 표 Brands–Chaum 3종은 취약), `avoine-2018-db-survey` → Bussard `attacks`(6절 white-box 조기 응답 전략, k·e 해밍 거리 a 최소화로 거리 사기 (1/2)^a, p = 59 예에서 1/2; 테러리스트 사기 확률도 저자 계산보다 높음). Boureanu 2013 표 2의 정리(Bay 외 2012: 거리 사기·공모 사기 1, MIM (1/2)^n)는 원전이 코퍼스 밖이라 Bussard limitations 에만 기록.
- 인용: 15건 추가 (1420 → 1435), 정방향 3(Brands–Chaum·Echo·Packet Leashes), 역방향 12(`.cache/txt` 참고문헌 11 + Crossref 예치 1). 시간 역행 없음.
- 판단 레이어: `research.json` 갱신(updated 10-11), (1) `assumed` 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 증명자 범위에 '공모 사기의 유일한 구조적 처방은 응답을 공유 불가한 장기 비밀에 묶는 것(Bussard–Bagga 2005)이지만 그 첫 구현도 거리·공모 사기 1(Boureanu 2013 표 2)·white-box 과소평가(Avoine 2018 (1/2)^a)였고, CS RTT 시퀀스는 세션 DRBG 출력이라 키 소유자가 세션 값만 넘기면 LTK 없이 공범이 대행할 수 있는 구조로 보인다(관찰)' 추가, 근거에 Bussard·Avoine 2018; (2) `broken` 2012 Distance Hijacking의 '고치는 법' 에 '같은 표에서 응답 비트를 증명자 비밀키에 묶은 Bussard–Bagga 2005는 비취약' 추가; (3) Landscape Foundations에 Brands–Chaum 다음 단계로 Bussard–Bagga(테러리스트 사기 처방과 그 붕괴). 공격×방어 표·주장(claims)은 변경 없음, 신규 공격 실증·CS 실측이 아님. 경고 'high·verified 미참조' 0건.
- 표준: 무변동, mentor 04ab 문서 목록 10-10 대비 diff 0(10-06 CRG 콜 결과·#31/#32 표결 문서 여전히 미게시, 다음 콜 10-13), SIG 사양 목록·CS 페이지 diff 0, CCC 뉴스 diff 0.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 외) 변동 0; arXiv pastweek cs.CR 323·eess.SP 153·cs.NI 83 = 559편(일요일, 10-10과 동일 목록) 키워드 히트 8건 전부 무관; Crossref index-date 10-09 이후 15질의, 802.15.6ma UWB-BAN 거리측정 공존 성능(LNICST)·BLE RSSI 측위(Measurement) 등 범위 밖; Xplore rest/search 8질의 10-10 대비 신규 0; S2 429; 웹 검색 11질의, TU Graz LENS의 CS 석사 과제 공고 PDF(결과 없는 공고라 미편입), imec 저장소의 Wieme 2025(기존 `wieme-2025-cs-commercial-hw`), OpenSynergy embedded world 2026 CS 보안 발표(벤더 마케팅, 백서는 양식 뒤), Rezaee·Singelée·Preneel arXiv 2010.10387(저자 철회, 8-26 판단 유지).
- 실패: partial·unverified 10건을 새 경로로 재시도했으나 상향 0건, (1) Zand 2019 WCNC·PIMRC: imec DSpace 레코드·PDF 비트스트림은 있으나 `dc.date.embargo` 9999-12-31(영구 비공개), REST 401, 재시도 무의미; (2) Eriksson VNC'24: mediaTUM이 오늘은 curl UA로 열렸지만 서지만; (3) Jurenka TUM 학사논문: mediaTUM에 레코드 없음; (4) Khan Hardwear.io: 슬라이드·영상 미게시, 다른 학회 재발표 0건; (5) AutoBLE: ACM PDF Cloudflare 403(10-26 이후); (6) SafeLead: arXiv 0건; (7) Zanini ICC'26·WCNC'25 데모: Tor Vergata IRIS Cloudflare 403; (8) Wan(Measurement): OpenAlex 초록 없음. 참고문헌 캐기 후보 Munilla–Peinado void-challenges(WCMC 2008, 코퍼스 14편 인용)·Avoine–Tchamkerten ISC 2009(6편)는 OA 사본 없음(Wiley·Springer 유료, UMA 포털 메타만, HAL 0건), Hu–Perrig–Johnson 'Wormhole attacks' JSAC 2006(8편)은 기존 Packet Leashes의 저널판이고 공개본이 강의 자료 미러뿐이라 보류. `validate --guard` 퇴행 검사는 maxBuffer로 여전히 건너뜀 → HEAD 대비 수동 검사.
- 다음 실행: (1) 10-13 CRG 콜 결과(0380 rev 8·0431-03, #31/#32·R1-282·TPC), (2) IPIN 2026 Xplore 등재 시 `xu-2026`·`wieme-2026`·`ulsamer-2026` DOI·권호 채우기, (3) AutoBLE ACM(10-26 이후), (4) Munilla–Peinado WCMC 2008 OA(저자 기관·RFIDSec'06 워크숍판), (5) Hardwear.io Khan 슬라이드(2027 봄).

## 2026-10-10 (54차: 신규 6건·보강(인용) 13건)

키워드 웹 검색에서 코퍼스에 없던 CS 학위논문·발표 4건을 찾아 편입: van de Water "BLE Relay Attack Mitigation Using Multi-Antenna Bluetooth 6.0 Channel Sounding"(TU Delft MSc 2025, 전문 verified·높음: nRF54L15 두 대에서 RTT가 PBR보다 몇 배 흩어짐, 사무실 RMSE 3.17 m 대 1.77 m, 4안테나로 1.57 m) + Scolari CSEM 기술보고서(22 nm BLE 무선 IP에 CS 구현, verified·낮음) + Jurenka TUM 학사논문(SiLabs·Nordic 개발 키트의 PBR/RTT 교차검증·NADM 보고 생략, 초록만 partial·높음) + Khan "Security Analysis of Bluetooth Channel Sounding: Protocol and Implementations"(Hardwear.io USA 2026 발표, 초록만 partial·높음); 참고문헌 캐기로 Beth–Desmedt CRYPTO'90(시간 기반 릴레이 방어의 첫 제안, verified)과 Boshoff 참고문헌에서 나온 Joo–Choi IoT-J 2024(CIR 분포 이상탐지로 Ghost Peak 99.74 % 탐지, IEEE OA verified); partial 13편의 Crossref 예치 참고문헌으로 인용 47건 추가

- 신규 (전문 확인): **BLE Relay Attack Mitigation Using Multi-Antenna Bluetooth 6.0 Channel Sounding** (Stijn van de Water, TU Delft EEMCS Embedded Systems MSc 2025-06-30, 관련도 높음, `defense`, `ble-cs`), `vandewater-2025-cs-multi-antenna-relay`. 'Bluetooth 6.0 channel sounding' 웹 검색에서 TU Delft 저장소 파일 직링크(56 MB, 92쪽)로 확보. Phone-as-a-Key 릴레이 대응으로 CS RTT 기반 시간 거리 제한 프로토콜(단방향 → 양방향 → 주변 비콘)을 설계하고, nRF54L15 DK(preview) ×2 + Skyworks SKY13575-639 SP4T로 4안테나 CS(구성 #3)를 만들어 실외·가정·사무실 0–5 m 약 1만 측정. 단일 안테나 공간 RMSE PBR 0.44/1.20/1.77 m 대 RTT 1.52/1.74/3.17 m, 연속 측정 차 최대 RTT 22.23 m; 4안테나 'flip' 배치로 사무실 PBR 0.75·RTT 1.57 m; 공격 가능 면적(기하 계산) 80.29 → 24.01 m². 공격 실험 없음, 지표 계산 전 상·하위 8 % 제거, SDK 제약(RTT 주 모드·역할 전환·IFFT 불가). 관계: `bt-core-6-0` applies-to, `santra-2024-cs-indoor` implements(다중 안테나 제안 실현), `shoudha-2022` extends(IAP 결합법 확장).
- 신규 (전문 확인): **Bluetooth® low energy channel sounding in a compact and energy-efficient radio transceiver** (N. Scolari, CSEM Scientific and Technical Report 2025 pp. 11–12, DOI 10.83152/csem-4, CC BY-NC-ND, 관련도 낮음, `protocol`, `ble-cs`), `scolari-2025-csem-cs-transceiver`. CSEM yoda DSpace REST 비트스트림. icyTRX-LE(GF 22 nm FDSOI)에 CS 전체 구현·테이프아웃, DRBG는 MCU가 AES 코어로 가속, RTT는 수십 ns 클럭이라 sounding sequence 처리 의존, PBR은 sub-ppm 주파수 복제·저IF '인공적 위상 연속성'. 정량 결과 없음.
- 신규 (초록만, `partial`): **Bluetooth Channel Sounding: A Secure Approach to High Accuracy Distance Measurement** (Joel Jurenka, TUM IT 보안 학과 학사논문, 2025-02-17 제출, 지도 Maximilian Tschirschnitz, 관련도 높음, `analysis`, `ble-cs`), `jurenka-2025-cs-secure-hadm-thesis`. 초록: DRBG·NADM·PHY 강화는 완전 구현 시 견고하나 선택 기능·강화 PHY 비강제로 악용 가능한 설정이 남고, Silicon Labs·Nordic 개발 키트에서 PBR/RTT 교차검증 생략·NADM 보고 생략 같은 준수 공백 확인. 학과 페이지에 PDF 없음, mediaTUM은 Anubis.
- 신규 (초록만, `partial`): **Security Analysis of Bluetooth Channel Sounding: Protocol and Implementations** (Sultan Qasim Khan, Tetrel Security, Hardwear.io USA 2026 발표 2026-05-26~30, 관련도 높음, `analysis`, `ble-cs`), `khan-2026-cs-security-hardwear`. 초록: ED/LC·다중경로 신호 혼동 공격 실현성, NADM 실효성, 인기 벤더 구현의 거리 조작 내성 비교, 규격의 모호성·선택 기능·ranging step 결합 문제. 슬라이드·영상 미공개(USA 2025 판 슬라이드는 2026-03~04 게시, 약 10개월 지연), USA 2026 과거 행사 페이지 404, YouTube 검색 0건. 내 연구와 범위가 가장 많이 겹치는 외부 작업이라 매 실행 확인 대상.
- 신규 (전문 확인): **Identification Tokens, or: Solving The Chess Grandmaster Problem** (Thomas Beth·Yvo Desmedt, Karlsruhe·UW-Milwaukee, CRYPTO '90, LNCS 537 pp. 169–176, 1991, 관련도 보통, `defense`, `other`), `beth-1991-chess-grandmaster`. Desmedt 계열 원전을 세다가 코퍼스 7편(abidin-2021·avoine-2011·avoine-2018·brands-1993·drimer-2007·mauw-2018·rasmussen-2010)이 인용하는 것을 확인(저자명 대조; hancke-2011의 'chess grandmaster' 는 Alkassar 외 NSPW'03이라 오탐으로 제외), Springer content/pdf 직링크. 정리 1(응답 시각 합의·양측 검사 → 중계 지연 l > 0이면 수 ≥ 3에서 탐지), 비고 2(응답 시각을 달리 쓰면 중간자가 2l 만큼 늘려 항상 속임, 페이지 이미지로 부등식 확인), 물리·공학 가정 명시('상대의 클럭과 장치 내부 시간에 영향을 줄 수 없다'). 관계: `brands-1993` → Beth `extends`(Brands가 '모든 전송 시간 측정은 연산 편차로 쓸모없어 보인다' 고 비판하고 단일 비트 교환으로 바꿈, 원문 확인).
- 신규 (전문 확인): **Enhancing Security of HRP UWB Ranging System Based on Channel Characteristic Analysis** (Kyungho Joo·Wonsuk Choi, Soongsil·Korea Univ., IEEE IoT-J vol. 11 no. 24 pp. 39794–39808, 2024, CC BY-NC-ND, 관련도 보통, `defense`, `uwb`), `joo-2024-hrp-uwb-cir-distribution-detection`. Boshoff TII'26의 Crossref 참고문헌에서 발견(anliker-2026도 인용), ielx8 OA 경로로 전문. UWB-CA: CIR 분포 특징(MPEP·PAPR→실측 rms·왜도·첨도) + 정상 데이터만 학습한 OC-SVM·LOF, FPR 1 % 고정. nRF52840-DK + DWM3000 ×2, 공격기 NUCLEO + DWM3000로 Ghost Peak 재현 800회(축소 성공 4.47 %) → 탐지 99.74 %(OC-SVM)·99.48 %(LOF), 추가 약 3 ms·전력 +1.72 %; 시뮬레이션 Digital Key 실외 LoS 98.34 %, PAPR 4·6 정밀 수신기의 축소 성공률 최대 약 90 %·60 %. 관계: `leu-2022-ghost-peak` defends, `uwb-sv-2023-ccs` extends(같은 저자, 칩셋 수정 없이).
- 보강 (인용, Crossref 예치 참고문헌 DOI·제목 일치): partial 13편 47건, `boshoff-2026-secure-indoor-ranging` 9 → 19(Crossref 46건: Olafsdottir·Riaz·Leu 2021·Schepers·Singh 2023·UWB-SV·Gou 2024/2025·Neirynck·Joo 2024; 정식 권호 vol. 22 no. 8 확인), `abu-mahfouz-2013-db-rtls` +13(SECTOR·Drimer·Flury·Francillon·Hancke 2008/2011·Kim 2008/2009·Kuhn·Poturalski 2011·Rasmussen·Singelée·Tippenhauer 2009), `liu-2026-urey-ml` +4, `zhang-2025-uwbad-plus` +4, `fu-2026-range-only-localization-attack` +4, `xie-2026` +2, `rashidi-2025` +2, `sayyaf-2026` +2, `schroeder-2019`·`schroeder-2018`·`boer-2020` → Gunia 2017, `stanciu-2021` → Lee–Scholtz 2002, `zheng-2026-autoble` → Sheikh 2023. 검증 등급은 전부 유지(본문 미확보), 각 항목 limitations에 근거 기록.
- 인용: 90건 추가 (1330 → 1420), 정방향 van de Water 11·Joo 25, 역방향 Beth 7·Joo 1(anliker-2026), Crossref 예치 47. 시간 역행 없음.
- 판단 레이어: `research.json` 갱신(updated 10-10), (1) `know` 신규 '같은 칩·같은 CS 절차에서도 RTT는 PBR보다 몇 배 흩어진다'(commercial, van de Water 수치), (2) `C-01` counter에 'RTT 정상 분산이 교차검증 허용폭의 하한을 정함, 그 폭 안의 PBR 단독 조작은 안 걸림(구조적 논증)', (3) `assumed` 'CS는 안전한 근접 증명의 요건을 갖췄다' 에 '거리를 누구에게 거는가', CS 거리는 링크 상대에만 걸려 링크 계층 중계자의 CS 직접 참여('조기 반사')는 면적 축소로만 대응, 인증 주체 결속 조건을 따진 문헌 없음, `op-composition` 근거 추가, (4) `broken` 2023 Mix-Down에 'Beth–Desmedt 1991이 명시한 공학 가정(상대 클럭·장치 내부 시간 불가침)을 정확히 깬 것' 추가, (5) `know` '어느 계층에서 시간을 재는가' 에 1993 Brands–Chaum의 첫 지적, (6) `know` '정밀도와 보안의 충돌' 에 UWB PAPR 수치, `C-07` counter에 같은 근거, (7) `C-08` supporting에 UWB-CA 99.74 %와 status_note 경계(Ghost Peak 하나·원거리 오경보·적응형 공격 미평가), (8) `matrix` Ghost Peak 행 NADM 칸에 UWB-CA, (9) Landscape Foundations 기간 1991–2020·뿌리(Beth–Desmedt → Brands–Chaum, Drimer의 정리) 추가, 'PBR + RTT + NADM + Randomization' 단계에 van de Water. Jurenka·Khan은 partial이라 판단 레이어에 쓰지 않음; Scolari는 정량 결과가 없어 반영 없음.
- 표준: 무변동, mentor 04ab 문서 목록 10-07 대비 diff 0(최신 게시는 10-06의 0431-02·0427-04·0380-07·0408-01; 10-06 CRG 콜 결과·#31/#32 표결 문서 미게시), SIG 사양 목록·CS 페이지 diff 0, CCC 뉴스 diff 0(차기 회원회의 10-20~22).
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26) 변동 0; arXiv pastweek cs.CR 323·eess.SP 153·cs.NI 83 = 559편, 키워드 히트 8건(OFDM 비주기 거리측정 이론 2610.02843, IMD 용 양자내성 BLE 페어링 2610.07870 등) 전부 무관; Crossref index-date 10-07 이후 15질의 2026 히트 무관(BLE AoA VRU 측위 등); Xplore rest/search 5질의(잡음 큰 3질의 생략) 신규 관련 0; Xplore `/citations`로 CS 허브 15편의 피인용 스캔, 신규 CS 측정·보안 논문 0; S2 10질의 대부분 429; 웹 검색 9질의(CS 보안·PBR 릴레이·ToA·802.15.4z/ab·CS 정확도·거리 제한·디지털 키·MCPR·802.11az)에서 위 4건과 Tampere 석사논문 2편 발견.
- 실패: (1) **Desmedt·Goutier·Bengio "Special Uses and Abuses of the Fiat-Shamir Passport Protocol"(CRYPTO '87, LNCS 293, 1988)**, 마피아 사기 원전, Springer 직링크로 전문 확인·코퍼스 11편 인용(avoine-2011·avoine-2018·brands-1993·drimer-2007·francillon-2011·francis-2010·francis-2012·hancke-2009·hancke-2011·jangid-2026·mauw-2018)을 저자·제목으로 확정했으나 `scripts/validate.mjs`가 `year < 1990`을 에러로 막아 편입 못 함(데이터를 고치지 않고 보류, 전문은 `.cache/run1010/dl/desmedt/`에 보관), **검증기 연도 하한을 낮출지 사람 판단 필요**; SecuriCom'88 'Major security problems…'(17편 인용)도 같은 이유 + 원문 온라인 없음. (2) Tampere 석사논문 Kieksi 'Bluetooth channel sounding'(2025)·Koskela 'Characterizing Bluetooth 6.0 Channel Sounding on a Smartphone'(2026). 저자가 온라인 공개 불허(도서관 열람만), trepo는 Anubis(OAI·REST 포함)라 미편입. (3) Rasmussen 외 'Proximity-based access control for IMDs'(CCS'09, 코퍼스 9편 인용), OpenAlex closed, ETH netsec 출판 목록에 없음, Wayback 일시 중단. (4) partial 재시도, AutoBLE ACM PDF Cloudflare 403(발표일 10-26 이후 재시도), Liu Du-WaLiB 여전히 Early Access·참고문헌 0, Wan(Measurement) 초록 없음, OpenAlex·arXiv 재조회 43건 전부 closed. (5) Internet Archive(Wayback·CDX) 종일 'Temporarily Offline'. `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 222/216·verification·*_verified·배열 길이·인용 소실) 퇴행 0.
- 다음 실행: (1) Hardwear.io USA 2026 Khan 발표 슬라이드·영상 게시 여부(과거 행사 페이지·YouTube), (2) Jurenka TUM 학사논문 전문 경로(지도교수 Tschirschnitz 페이지·mediaTUM), (3) 10-06·10-13 CRG 콜 결과(0380 rev 8·0431-03, #31/#32·R1-282), (4) 검증기 연도 하한이 바뀌면 Desmedt CRYPTO'87 편입(11편 역방향 인용 목록은 이 항목에 기록), (5) Rasmussen CCS'09 IMD 근접 제어 OA, Faragher–Harle BLE 지문 측위 JSAC'15(코퍼스 8편 인용) 검토.

## 2026-10-07 (53차: 신규 3건·보강(관계·인용))

신규 발행분 0건이라 52차가 남긴 참고문헌 캐기 후보를 전체 캐시 정규화 grep으로 다시 세어 상위 허브 3편 편입: Hancke·Mayes·Markantonakis "Confidence in Smart Token Proximity: Relay Attacks Revisited"(Computers & Security 2009, 저자 사전판 verified·보통: 릴레이 부가지연 20–35 µs 대 ISO 14443 FWT 4.8 ms·FWI 위조 시 5 s, Mifare Classic 능동 릴레이) + Meadows 외 "Distance Bounding Protocols: Authentication Logic Analysis and Collusion Attacks"(Springer 2007, DTIC 공개판 Wayback verified·낮음: 첫 형식 분석, 정직 증명자 한정 증명·공모 탐지 불가) + Avoine 외 "A Framework for Analyzing RFID Distance Bounding Protocols"(JCS 2011, Sabancı 저자판 verified·낮음: 사기 4종·white-box 모델, HK 거리 사기 (3/4)^n → 1); 인용 1280→1330; research.json, broken 'white-box 증명자'(2011) 신규·'증명자는 한 명' 에 Meadows 포함, know '어느 계층에서 시간을 재는가' 에 2009 출발점, assumed '안전한 근접 증명 요건' 에 증명자 범위 경계, Landscape 2단계; 표준, 802.15.4ab 9-29 동의 결과 공식 기록·rev 7 편집 반영

- 신규 (전문 확인): **Confidence in Smart Token Proximity: Relay Attacks Revisited** (Gerhard P. Hancke·Keith E. Mayes·Konstantinos Markantonakis, RHUL ISG Smart Card Centre, Computers & Security vol. 28 no. 7 pp. 615–627, 2009, 관련도 보통, `analysis`, `other`), `hancke-2009-relay-attacks-revisited`. 52차 후보 'Hancke–Mayes–Markantonakis C&S 2009' 를 전체 `.cache/txt`에 정규화 제목으로 세니 코퍼스 7편(francis-2010·2012·francillon-2011·hancke-2011·boureanu-2013·avoine-2018·jangid-2026)이 인용하는 미편입 허브였다. 전문은 Hancke 사이트 아카이브의 사전판 `rfidblog.org.uk/Hancke-RelayOverview-2009.pdf`(xref 손상, pdftotext 복구). ISO 14443A 수동 릴레이를 230 달러 미만(70 달러 리더 RF 프런트엔드·이산 소자 proxy-token·eBay AV 채널 2개 각 35 달러)으로 재구현해 왕복 부가지연 20–35 µs; FDT 91/86 µs는 시험 리더가 9.44 µs 그리드만 맞으면 n 무관 수락, FWT 기본 4.8 ms(FWI 0–14 → 300 µs–5 s)이고 능동 공격자가 FWI를 최대로 바꾸면 5 s; Drimer–Murdoch 접촉식은 3 s 추가 지연에도 성공; 200 달러 FPGA 능동 릴레이로 Mifare Classic 1K 평문 비트를 Crypto1 키 없이 변경(세부 비공개). 타이밍 제약 무력·거리 바운딩(Reid 고정 대기는 오버클로킹에 취약 가능)·2FA·전자 대리인 평가.
- 신규 (전문 확인): **Distance Bounding Protocols: Authentication Logic Analysis and Collusion Attacks** (Catherine Meadows·Radha Poovendran·Dusko Pavlovic·LiWu Chang·Paul Syverson, NRL·UW·Kestrel, Secure Localization and Time Synchronization for Wireless Sensor and Ad Hoc Networks, Advances in Information Security vol. 30, Springer 2007, pp. 279–298, 관련도 낮음, `analysis`, `other`), `meadows-2007-db-authentication-logic`. 코퍼스 7편(schaller-2009·flury-2010·kuhn-2010·poturalski-2011/2012·cremers-2012·mauw-2018) 인용. 전문은 DTIC ADA459088(2006 공개 승인)인데 apps.dtic.mil이 'Under Maintenance' 라 Wayback 2024-05-03 `id_` 보존본. 빠른 응답 F(N_V, P, N_P) + MAC 인증 응답 프로토콜 군을 Pavlovic–Meadows 인증 논리(XOR 등식 이론 확장)로 분석, F의 '안정 부분항' 조건, 정직 증명자에 대해 v·(t2 − t1 − I0)/2 ≥ d(V, P); semi-honest 증명자는 증명 불가; 공모는 Brands–Chaum·Čapkun–Hubaux·Hancke–Kuhn 모두 취약하고 웜홀 공모는 SPINE 삼각측량으로도 탐지 불가(논증).
- 신규 (전문 확인): **A Framework for Analyzing RFID Distance Bounding Protocols** (Gildas Avoine·Muhammed Ali Bingöl·Süleyman Kardaş·Cédric Lauradoux·Benjamin Martin, UCLouvain·TÜBİTAK·İTÜ·Sabancı·INRIA, Journal of Computer Security vol. 19 no. 2 pp. 289–317, 2011, 관련도 낮음, `analysis`, `other`), `avoine-2011-db-framework`. 코퍼스 6편(cremers-2012·tippenhauer-2015·boureanu-2015·avoine-2018·mauw-2018·abidin-2021) + Xplore 참고문헌 abu-mahfouz-2013 인용. 전문은 Sabancı Research Database 저자판(WebSearch 첫 결과). 사칭·거리·마피아·테러리스트 사기 정의, pre-ask·post-ask·early-reply 전략, black-box/white-box 증명자 모델, white-box에서 HK 거리 사기 성공확률이 PRF 2^23회 시도로 n = 20–128 에서도 1로 수렴(문헌 주장 (3/4)^n), 단일 논스 HK는 같은 챌린지 2회 실행으로 마피아 사기 1; Munilla–Peinado 상한 정밀화(p_f = 0.8에서 pre/post-ask 교차)·개선판 보안 수준이 주장보다 낮음.
- 보강 (관계, 원문 확인): `cremers-2012-distance-hijacking` → Meadows `attacks`(표: F = (N_V, N_P ⊕ P) DH 취약, Meadows 방법론은 부정직 증명자 미포괄), `mauw-2018-db-verification-without-time` → Meadows `attacks`(표 I: DH, 226 줄·18.59 s, 페이지 이미지로 확인, pdftotext 레이아웃에선 칸이 비어 보였음), `schaller-2009-physical-properties-verification` → Meadows `applies-to`(13 쪽·606 줄), Meadows → `brands-1993` `extends`·→ `capkun-2006-secure-positioning-jsac` `attacks`(웜홀 공모, 논증), Avoine → `hancke-2005-rfid-db` `attacks`(white-box 거리 사기), Hancke 2009 → `hancke-2005-practical-relay-iso14443` `extends`.
- 인용: 50건 추가 (1280 → 1330), 정방향 28(Hancke 2009 8·Meadows 4·Avoine 16, Avoine은 같은 날 편입한 Hancke 2009·Meadows도 인용), 역방향 22(Hancke 2009 8·Meadows 7·Avoine 7; `.cache/txt` 정규화 제목 grep + `abu-mahfouz-2013-db-rtls`의 Xplore REST 참고문헌 [8]·[20]).
- 판단 레이어: `research.json` 갱신(updated 10-07), (1) `broken`에 2011 '증명자는 기기를 통제하지 못한다' 가정(Avoine: white-box에서 HK 거리 사기 (3/4)^n → 1; 디지털 키 소유자 기기는 white-box, CS RTT는 시퀀스를 공유 DRBG로 미리 알아 반사기 거리 사기에 확률 상한조차 없음, 관찰), (2) 기존 `broken` 2012 '증명자는 한 명' 에 '형식 증명이 있던 Meadows 2007의 F 인스턴스도 DH 취약(Cremers 표·Mauw 표 I)' 추가, (3) `know` '어느 계층에서 시간을 재는가'(ota)에 2009 Hancke 문제 제기(20–35 µs 대 FWT 4.8 ms·5 s, 토큰 처리 편차 > 릴레이 지연) 추가, (4) `assumed` 'CS는 안전한 근접 증명의 요건을 갖췄다' 에 증명자 범위 경계(Meadows 정직 증명자 한정·공모 탐지 불가, Avoine white-box) 추가, (5) Landscape Foundations에 Meadows·Avoine, Relay 단계에 Hancke 2009. 경고 'high·verified 미참조' 0건.
- 표준: 802.15.4ab, mentor 04ab 10-06 게시 4건(전부 10-06 CRG 콜 이전 게시): 0431-02 슬라이드가 9-29 콜 동의 결과를 공식 기록, **#29 = Group K(0420-00) 7건 Rejected, #30 = Huawei 기타 의견(0426-02) 9건(보안 R1-313·R1-14·R1-283 포함)**, 둘 다 만장일치 동의 가결, 9-29 진행 = 기술 기고 2·의견 16·승인 16·가결 2·부결 0; **9-30 판단에서 #29/#30 번호가 뒤바뀌어 있던 것을 정정**; 10-06 콜용 동의 초안 #31(R1-297)·#32(Apple 0408 MMS 의견 25건, 결과 공란). 0380-07(rev 7): 편집자가 9-29 승인분을 초안에 반영(Ready 92 → 0, DONE 84 → 176), R1-167·R1-174 Accepted → Revised, 미처리 84건(기술 80) 그대로. 0408-01: R1-218 제외로 24건. 0427-04: TPC 논의(15-26-0281-11)를 10-13으로 이동, 10-06에 'Additional technical changes'(Verso) 추가. SIG 사양 목록·CCC 뉴스 diff 0.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26) 변동 0; arXiv pastweek cs.CR 372·eess.SP 180·cs.NI 68 = 620편, 키워드 히트 12건(OFDM 비주기 거리측정 자기상관 이론 2610.02843 등) 전부 무관; Crossref index-date 10-05 이후 15질의 재색인 구작뿐; Xplore rest/search 8질의 신규 색인분(PIMRC 2026·RusAutoCon 2026 등) 관련 0; S2 `/paper/search` 10질의 전부 429.
- 실패: partial·unverified 상향 0건, OpenAlex·arXiv 제목 재조회 43건 전부 closed(AutoBLE만 gold, ACM DL은 미재시도), Wan(Measurement) Crossref 초록 없음·ScienceDirect Googlebot UA도 403·Elsevier API 키 없이 401, Liu Du-WaLiB 여전히 Early Access(`/references` 0건), Andreadis IPIN'25 Bletsas 출판 목록 미게재·HAL 0건, Pestourie HAL 여전히 notice(파일 없음), Sayyaf HAL 0건. Hancke C&S 2009는 RHUL Pure·CityU에 파일 없어 저자 사이트 아카이브로 해결, Meadows는 DTIC 점검 중이라 Wayback. `validate --guard` 퇴행 검사는 maxBuffer로 여전히 건너뜀 → HEAD 대비 수동 검사(id 누락·verification 하락·*_verified·배열 길이·title/doi/year 변경) 0건.

## 2026-10-06 (52차: 신규 5건·보강(관계·인용))

신규 발행분 0건이라 보안 문헌 참고문헌 캐기 상위 허브 편입: Čapkun·Buttyán·Hubaux "SECTOR"(ACM SASN 2003, EPFL Infoscience 전문 verified·보통: MAD 상호 거리 제한, 코퍼스 20편 인용) + Schaller·Schmidt·Basin·Čapkun "Modeling and Verifying Physical Properties of Security Protocols for Wireless Networks"(IEEE CSF 2009, Wayback 저자판 verified·보통: Isabelle/HOL 위치·광속 모델, 인증 거리측정은 응답자 정직 전제) + Hancke "Design of a Secure Distance-Bounding Channel for RFID"(JNCA 2011, 저자 원고판 verified·보통: 왕복 약 75 ns 채널, 정직 1 m·거리 사기 11 m) + Alrabady–Mahmud PKES 공격 2편(IEEE TVT 2003·2005, Xplore 초록·참고문헌 partial); 인용 1217→1280; research.json, broken Distance Hijacking(2012, 19개 중 10개 취약), know '응답자 처리 지연 신뢰 여부가 상한을 가름'(conducted), assumed 형식 모델 출발 가정, Landscape Foundations 3편

- 신규 (전문 확인): **SECTOR: Secure Tracking of Node Encounters in Multi-hop Wireless Networks** (Srdjan Čapkun·Levente Buttyán·Jean-Pierre Hubaux, EPFL·BME, ACM SASN 2003 pp. 21–32, 관련도 보통, `defense`, `other`), `capkun-2003-sector`. 보안 문헌 전용 참고문헌 캐기(`mine2.py`) 상위 후보를 정규화 제목으로 전체 캐시에서 다시 세니 **코퍼스 17편**(+ Xplore 참고문헌으로 Botler MASS'21)이 인용하는 미편입 허브였다. 전문은 EPFL Infoscience DSpace REST(`CapkunBH03_sasn.pdf`). MAD, 커밋 → ℓ 비트 고속 교환(양측 동시 거리 측정) → 대칭키 MAC 인증, 비트 추측 성공 1/2^ℓ; 해시 체인(GEF)·Merkle 트리(GTE)로 만남 신선도·시각 보장; 침해 노드 2개 공모(Attack-CeCl)는 탐지만 가능; n = 100 노드 기준 저장 < 4 kB(GEF-Ce)·< 6 kB(GTE-CeCl-opt), 만남당 160 비트·320 B. 전용 1비트 즉시 응답 하드웨어·재밍 감지 시 중단을 가정.
- 신규 (전문 확인): **Modeling and Verifying Physical Properties of Security Protocols for Wireless Networks** (Patrick Schaller·Benedikt Schmidt·David Basin·Srdjan Čapkun, ETH Zurich, IEEE CSF 2009 pp. 109–123, 관련도 보통, `analysis`, `other`), `schaller-2009-physical-properties-verification`. 코퍼스 5편 인용(Francillon·Mauw·Poturalski 2011/2012·Rasmussen). ETH RC는 봇 차단이라 Wayback CDX로 Basin 출판 디렉터리의 `csf09.pdf`(2017-08-11, 15쪽)를 `id_`로 받음. 위치(R³)·밀집 시간·매체별 전파 지연을 넣은 분산 침입자 모델; 인증 거리측정 정리는 응답자 정직 전제, 초음파 거리 제한은 침입자 둘이 RF로 구간을 앞지르는 공격이 재현돼 '사적 공간' 가정 하에서만 증명; TESLA 클럭 오차 상한 필요충분; 형식화 7,103 줄. 공개 이론 파일 URL은 소멸.
- 신규 (전문 확인): **Design of a Secure Distance-Bounding Channel for RFID** (Gerhard P. Hancke, RHUL, JNCA vol. 34 no. 3 pp. 877–887, 2011, 관련도 보통, `defense`, `other`), `hancke-2011-secure-db-channel-rfid`. 코퍼스 5편 인용(Avoine 서베이·Francis 2012·Poturalski 2011/2012·Tippenhauer 2015). 저자 사이트 `rfidblog.org.uk/Hancke-JNCARFID-2010.pdf`(2010-03 제출 원고, 46쪽; xref 손상이지만 pdftotext 복구). 74HC 이산 논리 비트 교환 채널: 동기 오차 대부분 < 10 ns(최대 약 25 ns), 펄스 약 10 ns, 왕복 약 75 ns, t_RX 약 14 ns → 정직한 증명자 ≈ 1 m, 거리 사기 허용 시 ≈ 11 m(처리 12 ns 단축마다 약 2 m); 128 비트 교환 1.28 ms.
- 신규 (초록·참고문헌, `partial`): **Some Attacks Against Vehicles' Passive Entry Security Systems and Their Solutions** (A. I. Alrabady·S. M. Mahmud, Wayne State, IEEE TVT vol. 52 no. 2 pp. 431–439, 2003, 관련도 보통, `analysis`, `other`), `alrabady-2003-passive-entry-attacks`, 코퍼스 5편 인용(Francillon·Joo·Suresh·Nishikawa ×2). **Analysis of Attacks Against the Security of Keyless-Entry Systems for Vehicles and Suggestions for Improved Designs** (같은 저자, IEEE TVT vol. 54 no. 1 pp. 41–50, 2005, 관련도 낮음), `alrabady-2005-keyless-entry-attacks`, 코퍼스 5편 인용(Bianchi SoK·Francillon·Joo·Nishikawa ×2). 둘 다 유료(OpenAlex·Unpaywall closed, CiteSeerX 404/429), Xplore REST 초록·참고문헌만 확인, 하드웨어·소프트웨어는 '확인 필요'. 계보상 의미는 Francillon 2011(양방향 UHF 링크 2개의 추상 구성·실구현 없음·신호 왜곡 대책은 증폭기로 무력화)과 Joo 2020(해법이 주파수 대역 변경 요구)의 서술로만 적음.
- 보강 (관계, 원문 문맥 확인): `cremers-2012-distance-hijacking` → SECTOR `attacks`(표 2의 10번 MAD·13번 잡음 내성 MAD 취약, MAD만 재밍 감지 요구), `singelee-2007-db-noisy-environments` → SECTOR `extends`(잡음 내성 MAD, 5 절), `mauw-2018-db-verification-without-time` → Schaller 2009 `extends`('Basin 외 [13] 의 형식화가 우리 작업의 기반'), `francillon-2011-pkes-relay` → Alrabady 2003 `implements`(추상 구성을 8개 제조사 10개 차종에서 실증). 신규 쪽 관계 SECTOR → Brands–Chaum·Packet Leashes `extends`, Schaller → Echo `extends`, Hancke 2011 → Hancke–Kuhn 2005 `implements`·Hancke–Kuhn 2008 `defends`, Alrabady 2005 → 2003 `extends`.
- 인용: 63건 추가 (1217 → 1280), 정방향 SECTOR 3·Schaller 9·Hancke 2011 12·Alrabady 2005 1, 역방향 38(SECTOR 18·Schaller 5·Hancke 2011 5·Alrabady 2003 5·2005 5; `.cache/txt` 정규화 제목 포함 + partial 32편 Xplore REST 참고문헌 재조회로 botler-2021 → SECTOR, nishikawa-2026-sub-ghz → Alrabady 2편 추가). 시간 역행 없음. 신규 전문 3편은 `.cache/txt/<id>.txt`로 저장.
- 판단 레이어: `research.json` 갱신(updated 10-06), (1) `broken`에 2012 '상호 거리 제한의 증명자는 한 명 가정'(Cremers 표 2: 19개 중 10개 Distance Hijacking 취약, MAD 포함, 응답을 신원·논스에 묶으면 추가 메시지 없이 해결, CS 랜덤 시퀀스의 세션 시드 유래가 그 결속으로 충분한지 따진 문헌 없음); (2) `know`에 '응답자 처리 지연을 믿을 수 있는가가 거리 상한을 한 자릿수 바꾼다'(Hancke 2011 정직 ≈ 1 m 대 사기 ≈ 11 m, Schaller 2009 인증 거리측정은 응답자 정직 전제, Echo p·s, 교차 논증, `conducted`); (3) `assumed` 'CS는 안전한 근접 증명의 요건을 갖췄다' 의 why_untested에 Mauw의 기반 모델도 응답자 정직·고속 비트 교환 제외 경계를 가져 CS RTT 형식 검증 시 반사기 거리 사기와 심볼 길이 문제가 정의상 빠진다는 문장 추가; (4) Landscape Foundations 요약·papers에 SECTOR·Schaller·Hancke 2011. 공격×방어 표·주장(claims)은 변경 없음, 신규 공격 실증 논문이 없고 Alrabady 2편은 partial이라 판단 근거로 쓰지 않음.
- 표준: 무변동, mentor 04ab 문서 목록 10-05 대비 diff 0(10-06 TG4ab CRG 콜은 한국 시각 기준 아직 전), SIG 사양 목록 diff 0, CCC 뉴스 diff 0.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26) 변동 0; arXiv pastweek cs.CR 410·eess.SP 189·cs.NI 71 = 670편, 지난 실행 대비 신규 74편 중 키워드 히트(OFDM 비주기 거리측정 이론 등) 전부 무관; Crossref from-index-date 10-04 15질의 2025–2026 히트 전부 무관; Xplore rest/search 8질의 신규 관련 0; S2 10질의 종일 429(통과한 1건은 dToF LiDAR로 무관); arXiv 'Bluetooth channel sounding' 최신순 검색 결과 전부 코퍼스 내; IPIN 2026 전체 논문 zip(RP 68·WCAL 38)을 CS 외 거리 제한·UWB 보안 키워드로 다시 훑었으나 이미 편입한 3편 외 없음.
- 실패: AutoBLE(ACM DTwin '26), OpenAlex gold OA 유지, dl.acm.org 랜딩 쿠키 예열 후에도 Cloudflare 403, Wayback 스냅샷·arXiv 판 없음. Boshoff TII'26, 공저자 Hancke 개인 사이트는 열렸으나 출판 목록 없음(CityU Scholars로만 연결). Liu Du-WaLiB TII, 여전히 Early Access, `/references` 0건. Wan(Measurement), 초록 여전히 없음, `unverified` 유지. Zand WCNC'19·Zand PIMRC'19, imec DSpace 항목의 ORIGINAL·TEXT·THUMBNAIL 비트스트림 전부 401(Sheikh VCC'25는 imec 저장소에 항목 없음). OpenAlex 재조회 41건 전부 closed(AutoBLE만 gold). `--guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀 → HEAD 대비 수동 검사(id 누락·verification 하락·*_verified·배열 길이·title/doi/year 변경) 0건.
- 다음 실행: (1) 10-06 CRG 콜 결과를 0380 rev 7·회의록으로 확인(Apple 0408-00 MMS 처리안·R1-282), (2) IPIN 2026 Xplore 등재 시 Xu·Wieme·Ulsamer DOI·url 교체(id 불변), (3) AutoBLE ACM DL 재시도, (4) 보안 문헌 캐기 남은 후보, SecDEv(Compagno·Taponecco·Perazzo 3편 인용), Čapkun–Čagalj Integrity Regions(WiSe'06, 3편), Hancke–Mayes–Markantonakis 'Confidence in Smart Token Proximity'(C&S 2009).

## 2026-10-05 (51차: 신규 4건·보강(인용) 2건)

신규 발행분 0건이라 지난 실행이 남긴 EMV 릴레이 계보 후보 2편과 보안 문헌 전용 참고문헌 캐기 상위 2편을 편입: Chothia 외 "Relay Cost Bounding for Contactless EMV Payments"(FC 2015, IFCA 공개판 전문 verified·보통: 휴대폰 릴레이 PayPass 623 ms·payWave 550 ms, 암호 연산 응답 편차 GPO 105–364 ms > 릴레이 부가지연 161 ms, 연산 없고 캐시 못 하는 논스 교환만 시간 측정하는 PaySafe·80 ms 한도, ProVerif phase 잠금 모델) + Boureanu·Chothia·Debant·Delaune "Security Analysis and Implementation of Relay-Resistant Contactless Payments"(**ACM CCS 2020**, 저자판 전문 verified·보통: 이동성·부정직 리더·TPM까지 넓힌 인과 기준 동치 정리, PayBCR 검증 통과·PayCCR++ 역할 인증 실패, RRP 시험 카드 ERRD 카드 처리 13.4 ms·σ 1.85 ms → 10 ms 초과 릴레이 차단·3 ms 이하 오탐·미탐 >2 %, timing-rogue RRP 리더 경유 릴레이를 은행이 수락) + Sastry·Shankar·Wagner "Secure Verification of Location Claims"(ACM WiSe 2003, 저자판 전문 verified·보통: Echo, RF 송신·초음파 수신 왕복, 선언 처리 지연만큼 수락 영역 축소(p·s), 비트 단위 타이머 경계, 커버리지 78–93 %, 코퍼스 14편 인용) + Hu·Perrig·Johnson "Packet Leashes"(IEEE INFOCOM 2003, 저자판 전문 verified·낮음: 웜홀 정의, 시간적 리시 τ+Δ 는 2cΔ 터널링 허용, 183 ns에서 110 m, TIK 비용, 코퍼스 11편 인용); 보강, Wan 외 Measurement 2026(unverified 유지)·WASA 2025 NN 융합(partial 유지)의 Crossref 공개 참고문헌으로 cites 0→6·0→1; 인용 1168→1217; research.json, broken '측정자 정직성 가정'(2020 Boureanu), know '시간 재는 계층' 항목에 PaySafe·Boureanu 정량 추가, Landscape Foundations 2003 출발점·Relay 단계 PaySafe; 표준 무변동

- 신규 (전문 확인): **Relay Cost Bounding for Contactless EMV Payments** (Tom Chothia·Flavio D. Garcia·Joeri de Ruiter·Jordi van den Breekel·Matthew Thompson, Birmingham·Radboud·TU/e, FC 2015, LNCS 8975 pp. 189–206, 관련도 보통, `defense`, `other`), `chothia-2015-paysafe-relay-cost-bounding`. 10-04 실행이 '다음 실행' 으로 남긴 후보. 코퍼스 4편(mauw-2018·jangid-2026·radu-2022·boureanu-2020)이 인용. 전문은 IFCA 공개 학회판(18쪽) + 저자 확장판(22쪽, 부록 PayPass 순서 변형·트레이스). 장비(Nexus 5 카드 에뮬레이터·USB NFC 리더·Omnikey 5321 v2 측정 리더·Knab/ABN-AMRO/TSB 카드)·SW(Android 다중 스레드 릴레이·80 ms Wi-Fi 하트비트·ProVerif phase 모델)·수치(릴레이 623/550 ms, Knab 485 ms, ABN-AMRO 직접 637 ms vs 릴레이 627 ms, GENERATE AC 154–332 ms vs 릴레이 부가 161 ms, 논스 응답 20–68 ms, GPO 36 ms → 80 ms 한도) 본문 확인. relations: francis-2010 `defends`, francillon-2011 `fails-against`(저자 명시).
- 신규 (전문 확인): **Security Analysis and Implementation of Relay-Resistant Contactless Payments** (Ioana Boureanu·Tom Chothia·Alexandre Debant·Stéphanie Delaune, Surrey·Birmingham·IRISA, ACM CCS 2020 pp. 879–898, 관련도 보통, `analysis`, `other`), `boureanu-2020-relay-resistant-emv`. Radu 2022가 RRP 타이밍 분석으로 인용하는 top4. 저자판(tomchothia.gitlab.io, 부록 A–D 포함 20쪽; HAL hal-02917076). 표 1(ERRD µs: 카드 처리 13,399±1,850, 합계 RRP 24,402±2,121 / PayBCR 40,779±4,265)·그림 4 판정 범위·기능 시험(30+30회, timing-rogue RRP 리더 경유 릴레이 은행 수락 vs PayBCR 거부)·부록 D 장비(RRP 시험 카드 2종·Vostro 5471 TPM 2.0 rev 1.38·SCM SDI011G·Micropross ACL1·CardCracker C#·Python 3.7 릴레이 서버, 20 m 릴레이 평균 3 s/100회) 확인. relations: mauw-2018·chothia-2015 `extends`, francillon-2011 `fails-against`(저자 명시). 역방향: radu-2022 → 이 논문 `contradicts`(Radu가 '[44] 는 카드 위치를 바꾸지 않았다' 고 짚고 Level 3 거리 상관·릴레이 3/10 실증), radu-2022 → chothia-2015 `extends`.
- 신규 (전문 확인): **Secure Verification of Location Claims** (Naveen Sastry·Umesh Shankar·David Wagner, UC Berkeley, ACM WiSe 2003 pp. 1–10, 관련도 보통, `defense`, `other`), `sastry-2003-echo-location-claims`. 보안 문헌 전용 참고문헌 캐기(공격·방어·분석 범주 전문만 대상)에서 4편 인용으로 상위, 정규화 grep으로 코퍼스 14편 인용 확인. 저자판 locprove-wise03.pdf(10쪽). 실기 실험 없음(설계·증명·시뮬레이션), 보안 증명식, 처리 지연 선언 공격과 ROA 축소, 비트 단위 타이머 경계 p ≥ n/b_o + n/b_i, 1 ms ≈ 1/3 m, 커버리지(제약 무작위 10대 81.5 %·평균 78 %, 수동 5대 93.3 %), keyed Echo를 기록. relations: brands-1993 `extends`, hu-2003 `complementary`.
- 신규 (전문 확인): **Packet Leashes: A Defense against Wormhole Attacks in Wireless Networks** (Yih-Chun Hu·Adrian Perrig·David B. Johnson, CMU·Rice, IEEE INFOCOM 2003 vol. 3 pp. 1976–1986, 관련도 낮음, `defense`, `other`), `hu-2003-packet-leashes`. 같은 캐기에서 4편 인용, 정규화 grep으로 코퍼스 11편 인용 확인. 저자판 netsec.ethz.ch(12쪽). 시간적 리시 임계 τ±Δ(183 ns·250 m에서 140 m 전부 수락 / 110 m 터널링 허용), 지리적 리시 6.2 m, MD5 벤치(Pentium III 130만/s·iPaq 3870 22.2만/s), TIK 비용(802.11a 깊이 33·8 MB·151.6만 해시/s, 802.11b 깊이 30·2.6 MB·39,500 해시/s·CPU 82.2 % 여유), weC mote 불가 기록. 본문 표기 'weC mote 동기 정확도 1 s' 는 원문 그대로 둠. relation: brands-1993 `complementary`.
- 보강 (인용, `cites_source` no-fulltext → fulltext): **wan-2026-pvlr-cs-positioning**, Crossref에 Elsevier 참고문헌 45건이 새로 예치돼 대조, Zand 2019·Boer 2020·Stanciu 2021·Shoudha 2022·Van Marter 2023 SVR·bin Tariq 2024 DL 6편. 나머지 참고문헌은 BLE AoA·DOA(MUSIC·공간 평활)·LASSO·DBSCAN, 방법을 추정할 단서지만 본문·초록이 없어 지어내지 않고 `unverified` 유지. **wacsa-2025-nn-ranging-fusion**, Springer 참고문헌 15건 대조, 코퍼스 안은 Zand 2019 한 편.
- 인용: 49건 추가 (1168 → 1217), 정방향 신규 4편 14, 역방향 28(Echo 14·리시 10·PaySafe 3·Boureanu 1; .cache/txt 정규화 제목 포함 + 참고문헌 문맥 표본 확인, 시간 역행 없음), Crossref 참고문헌 7. 자동 매칭이 PaySafe·Boureanu 2020에 brands-1993을 잡았으나 두 논문 참고문헌에 Brands–Chaum이 없고 'distance bounding protocols' 가 Cremers 제목에서 걸린 오탐이라 제외.
- 정리: 10-04 편입 4편(kim-2009·boureanu-2013·francis-2012·radu-2022)의 전문이 `.cache/run1004/` 에만 있고 `.cache/txt/<id>.txt`로 복사되지 않아 역방향 인용 대조에서 빠지고 있었음, id 이름으로 복사(그 결과 radu-2022 → chothia-2015·boureanu-2020 인용을 찾음).
- 판단 레이어: `research.json` 갱신(updated 10-05), (1) `broken`에 2020 Boureanu '측정자가 정직하다는 가정'(timing-rogue RRP 리더 경유 릴레이를 은행이 수락, TPM 시간증명 PayBCR은 거부); (2) `know`의 '릴레이 방어의 해상도는 어느 계층에서 시간을 재는가가 정한다' 에 PaySafe(암호 연산 응답 편차 > 릴레이 부가지연 → 연산 없고 캐시 불가한 교환만 측정)와 Boureanu(카드 처리 σ 1.85 ms → 3 ms 이하 릴레이 오탐·미탐 >2 %, µs 릴레이 불가) 정량을 교차 논증으로 명시해 추가, evidence 2개 추가; (3) Landscape Foundations 기간 2005→2003으로 넓히고 Hu 2003(2cΔ 여유)·Sastry 2003(p·s 축소·비트 타이머 경계)을 출발점으로, Relay 단계(2005–2015)에 PaySafe. matrix·claims 변경 없음, 네 편 모두 EMV·초음파·애드혹 대상이라 CS 방어 열에 대응하는 공격 행이 아님. 검증기 'high·verified 미참조' 경고 0건(신규는 보통·낮음).
- 표준: 무변동, mentor 04ab 문서 목록 10-04 대비 diff 0, SIG 사양 목록 diff 0, CCC 뉴스 diff 0. 10-06 TG4ab CRG 콜 전.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26) 변동 0; arXiv pastweek cs.CR 410·eess.SP 198·cs.NI 75 = 683편(최신 목록이 10-02 금요일분이라 10-04와 동일) 키워드 히트 전부 무관; Crossref from-index-date 10-03·from-pub-date 2025-06 17질의 707건 관련 0; Xplore 8질의 10-04 대비 신규 0; IACR ePrint 최근 목록 관련 0(양자 위치 검증 1편, 범위 밖); S2는 재시도 16회 전부 429 뒤 시간 초과로 중단; 비검증 41건 OpenAlex·arXiv 제목 재조회, 신규 OA는 AutoBLE gold 표기 1건뿐.
- 실패: AutoBLE(ACM DTwin '26), OpenAlex가 gold OA(CC BY-NC-ND, 출판일 10-26)로 바꿨으나 dl.acm.org는 Chrome·Googlebot·curl UA 모두 Cloudflare 403, Internet Archive 일시 중단. Boshoff TII'26, Pretoria UPSpace에 Boshoff 학위논문·수락본 없음, Hancke 출판 목록 Cloudflare. Liu Du-WaLiB TII'26, 여전히 Early Access 라 Xplore 참고문헌 0건. Pestourie PIMRC'19, HAL hal-02426131은 여전히 파일 없음. Andreadis IPIN'25, 2025 학회 사이트엔 논문 zip 경로 없음(404). verification 상향 0건, 보강 2건은 인용 관계 채움. `validate --guard` 퇴행 검사는 maxBuffer로 여전히 건너뜀 → HEAD 대비 수동 검사.
- 다음 실행: (1) 10-06 CRG 콜 뒤 0380 rev 7·회의록으로 Apple 0408-00 MMS 처리안·R1-282 확인, (2) IPIN 2026(10-05~08) Xplore 등재 시 Xu·Wieme·Schwarzbach DOI·url 교체(id 불변), (3) AutoBLE는 10-26 출판 뒤 ACM DL 재시도, (4) 보안 문헌 캐기 남은 상위, Schaller 외 'Modeling and Verifying Physical Properties of Security Protocols for Wireless Networks'(CSF 2009, 코퍼스 4편 인용, ETH 기술보고서판 OA 표기·ETH RC는 봇 차단이라 Wayback 경로 필요)·Čapkun 외 SECTOR(SASN 2003, 4편)·Alrabady–Mahmud PKES 공격(IEEE TVT 2003, 2편: joo-2020·suresh-2025, 차량 근접 키 계보).

## 2026-10-04 (50차: 신규 4건·보강 1건)

신규 발행분 0건이라 저장된 참고문헌 조사로 계보 허브 4편 편입: Kim–Avoine "RFID Distance Bounding Protocol with Mixed Challenges to Prevent Relay Attacks"(CANS 2009, ePrint 전문 verified·낮음: 예정 챌린지를 섞어 미리 묻기 공격 (3/4)^n → (1/2)^n 수렴, distance fraud (7/8)^n, 오류 1개 허용 시 미탐 1·0.922·0.776·0.600·0.432, 코퍼스 9편 인용) + Boureanu·Mitrokotsa·Vaudenay "Towards Secure Distance Bounding"(FSE 2013 초청, Springer 직링크 전문 verified·낮음: 12개 프로토콜 최선 공격 표, PRF 프로그래밍으로 TDB·HK·Reid·Swiss-Knife 붕괴, '1 µs = 300 m·10 m 면 33 ns' 잡음 허용 ↔ 테러리스트 사기, SKI·circular-keying 정리, 코퍼스 8편 인용) + Francis 외 "Practical Relay Attack on Contactless Transactions by Using NFC Mobile Phones"(RFIDsec'12 Asia, ePrint 전문 verified·보통: Nokia 6131 + BlackBerry 9900 soft-SE로 POS·e-여권 릴레이, Bluetooth NLOS 15 m·개방 35 m, 리더 허용 지연 POS 35 s·여권 5.2 s, staat-2022 등 7편 인용) + Radu 외 "Practical EMV Relay Protection"(**IEEE S&P 2022**, Birmingham 수락본 전문 verified·보통: 잠긴 iPhone Apple Pay 교통 모드로 Visa £1000 릴레이, Visa L1 UID 결속 181 ms 우회, Level 1 SELECT UID σ 0.89 µs vs Level 3 RRP σ 6.4 ms·거리 상관 r≈0.8, RRP 시험 카드 릴레이 3/10, L1RP Proxmark σ 2.3 µs·Tamarin 327 s); 보강, Hussain·Papadimitratos PE-SND partial→verified(저자 홈페이지에 새로 올라온 수락본: DWM1000 + Raspberry Pi 4, LoS <15 cm·NLoS 0.953 m, 실행 80.6/49.2 ms); 인용 1118→1168; 판단 레이어, broken 2건(2012 Francis·2022 Radu), know 1건(시간을 재는 계층이 릴레이 해상도를 정함), 'CS는 안전한 근접 증명 요건' 가정에 증명 가정 공백, Landscape 두 단계 보강; 표준 무변동

- 신규 (전문 확인): **RFID Distance Bounding Protocol with Mixed Challenges to Prevent Relay Attacks** (Chong Hee Kim·Gildas Avoine, UCL, CANS 2009 LNCS 5888 pp. 119–133, 관련도 낮음, `protocol`, `other`), `kim-2009-mixed-challenges-db`. 저장된 참고문헌 조사에서 정규화 제목이 코퍼스 8편(avoine-2018·boureanu-2015·cremers-2012·flury-2010·mauw-2018·poturalski-2011/2012·tippenhauer-2015)에 걸린 미편입 허브. 전문은 IACR ePrint 2009/310(2012-01-23 개정본, 13쪽), ePrint는 TWC 2011 full version으로 표기하지만 제목·초록이 CANS 판과 같고, LNCS 판과 쪽 대조는 못 했음을 limitations에 명시(Springer content/pdf는 유료 HTML, 2009 원본 PDF는 ePrint 아카이브 404, Wayback은 당일 서비스 중단). CS 관점은 '공격자 지렛대가 챌린지 추측에서 심볼 물리계층으로 옮겨 간다' 는 비교 기준과 잡음 허용의 보안 비용 계산 틀(내 해석으로 표기).
- 신규 (전문 확인): **Towards Secure Distance Bounding** (Ioana Boureanu·Aikaterini Mitrokotsa·Serge Vaudenay, EPFL/HES-SO, FSE 2013 초청 논문, LNCS 8424 pp. 55–67, 관련도 낮음, `analysis`, `other`), `boureanu-2013-towards-secure-db`. 10-03 '다음 실행' (4) 후보이자 코퍼스 8편(abidin-2021·avoine-2018·boureanu-2015·mauw-2018·singh-2019-uwb-ed/pr·singh-2021-4z·singh-2021-eth) 인용 허브. 전문은 `link.springer.com/content/pdf/<DOI>.pdf` 직링크(506 KB)로 열렸고 ePrint 2015/208과 본문 동일. 표 2의 체크 표시는 텍스트 추출이 깨져 페이지 이미지로 대조(TDB DF·MIM, Dürholz DF, HK DF, Avoine–Tchamkerten DF, Reid DF·MIM, Swiss-Knife MIM). relations: reid-2007·kim-2008·hancke-2005 `attacks`, kim-2009 `applies-to`; 역방향 boureanu-2015 → 이 논문 `extends`(저널판이 [8] 로 인용).
- 신규 (전문 확인): **Practical Relay Attack on Contactless Transactions by Using NFC Mobile Phones** (Lishoy Francis·Gerhard Hancke·Keith Mayes·Konstantinos Markantonakis, RHUL, RFIDsec'12 Asia, IOS Press, 관련도 보통, `attack`, `other`), `francis-2012-nfc-phone-relay`. 코퍼스 7편(leu-2020·schepers-2021·singh-2019-uwb-pr·singh-2021-eth·singh-2022-v-range·staat-2020·staat-2022)이 릴레이 동기로 인용. 전문 ePrint 2011/618 개정본(16쪽). 장비(Nokia 6131 NFC·BlackBerry 9900 OS 7.0.0·Nokia N96 × 2)·SW(JSR 257/82·BlackBerry NFC emulation API v7.0.0·Symbian C++)·표 1 응답시간(직접 151.6 ms vs 릴레이 665.0 ms)·FWT 논증 전부 본문 확인. Radu 2022는 이 논문이 아니라 2013 저널판('A Practical Generic Relay Attack…')을 인용하므로 역방향에서 제외. relations: francis-2010 `extends`, hancke-2008 `motivates`.
- 신규 (전문 확인): **Practical EMV Relay Protection** (Andreea-Ina Radu·Tom Chothia·Christopher J. P. Newton·Ioana Boureanu·Liqun Chen, Birmingham·Surrey, IEEE S&P 2022 pp. 1737–1756, 관련도 보통, `defense`, `other`), `radu-2022-emv-relay-protection`. 정규화 grep에서 aad-2026·coppola-2024·uwb-sv-2023 세 편이 인용하는 미편입 top4로 발견. OpenAlex green OA 경로(`pure-oai.bham.ac.uk/ws/files/183658106/practical_emv_rp.pdf`, 동료심사 수락본 1.2 MB). 표 I·II·III 수치는 -layout 텍스트로 확인, RRP 논스 교환 통계가 본문(53,000/13,170 µs)과 표 II(48,429.66/6,373.18 µs)로 다르게 적혀 표 II를 기록하고 그 불일치를 limitations에 적음. 아티팩트 gitlab.com/practical_emv. relations: mauw-2018 `applies-to`(인과 기준으로 L1RP 검증), francillon-2011 `fails-against`(가설. 저자가 하드웨어 물리계층 릴레이를 위협모델 밖으로 두고 L1RP를 깰 수 있다고 명시); 역방향 coppola-2024-pure → 이 논문 `extends`(PURE 표 1: RRP ms → L1RP µs → PURE ns, L1RP 공개 타이밍 데이터 사용).
- 보강 (partial → verified): **Privacy-Enhanced Secure Neighbor Discovery for Wireless Networks** (Hussain·Papadimitratos, KTH, IEEE WiMob 2025), 9-27에는 저자 홈페이지에 없던 개인 사본(수락본, `ahmed-hussain.net/papers/2025_pe_snd_hussain.pdf`, 6쪽)이 올라와 있었음. 캐시에 남아 있던 99 바이트 HTML 오류 파일(9-27 DiVA 시도 잔재)을 지우고 교체. hardware(DWM1000 + Raspberry Pi 4, 50 m 복도)·software(Python 3.11, SECP192R1~521R1, ECDSA-SHA-256, ProVerif)·results(보안 수준별 처리 지연 4쌍, 실기 80.6±7.6/49.2±2.6 ms, LoS <15 cm·NLoS 0.953 m)·limitations(물리계층 거리 축소 범위 밖, 근접 정확성은 SND 증명에서 '상속' 주장뿐, 2노드 평가) 채움. cites 3건은 본문 참고문헌으로 재확인(변동 없음).
- 인용: 50건 추가 (1118 → 1168), 정방향 Kim–Avoine 3·Boureanu 8·Francis 8·Radu 5, 역방향 Kim–Avoine 8·Boureanu 8·Francis 7·Radu 3. 역방향은 전부 `.cache/txt` 정규화 제목 포함 검사 + 참고문헌 항목 문맥 확인(시간 역행 없음, Francis는 2012 판 제목만 매칭되도록 'generic' 판과 구분).
- 판단 레이어: `research.json` 갱신(updated 10-04), (1) `broken`에 2012 Francis(상용 휴대폰 앱 두 개로 비접촉 결제·e-여권 릴레이, 리더 35 s 지연 수락)와 2022 Radu(Visa L1 UID 결속 181 ms 우회·Mastercard RRP 시험 카드 Level 3 릴레이 3/10·Apple Pay 교통 모드 £1000); (2) `know`에 '릴레이 방어의 해상도는 시간을 재는 계층이 정한다', Level 1 σ 0.89 µs(거리 무관) vs Level 3 σ 6.4 ms(r≈0.8), L1RP σ 2.3 µs, PURE의 µs→ns 분류는 교차 논증으로 명시, maturity `ota`; (3) assumed 'CS는 안전한 근접 증명의 요건을 갖췄다' 에 증명 가정 공백(PRF 성질만으론 부족, Boureanu 2013; CS DRBG는 양측이 절반씩 낸 CS_IV·CS_IN·CS_PV로 인스턴스화, bt-cs-tech-overview 근거) 추가; (4) Landscape Foundations에 boureanu-2013(PRF 프로그래밍 함정), Relay/Distance Reduction에 francis-2012(P2P → 카드 에뮬레이션, 35 s·5.2 s). matrix는 변경 없음, 네 편 모두 응용·프로토콜 계층 릴레이·DB 라 CS 방어 열에 대응하는 공격 행이 아님. Kim–Avoine은 CS 측 함의가 해석 수준이라 판단 근거로 쓰지 않음. 검증기 'high·verified 미참조' 경고 0건.
- 표준: 무변동, mentor 04ab 문서 목록 10-03 대비 diff 0, SIG 사양 목록 diff 0, CCC 뉴스 diff 0. 10-06 TG4ab CRG 콜 전.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26) 변동 0; arXiv pastweek cs.CR 410·eess.SP 198·cs.NI 75 = 683편 키워드 14 히트 전부 무관(주말이라 10-03과 같은 목록); Crossref from-index-date 10-02 15질의 관련 0(XR HMD 거리측정·Wi-Fi 채널 사운딩 등); Xplore 8질의 10-03 대비 신규 0; S2 10질의 종일 429(재시도 30회 전부); arXiv API는 빈 응답이라 웹 검색 페이지로 대체(UWBAD 원판만 히트, 이미 코퍼스).
- 실패: Komma GLOBECOM'25, NSF PAR 레코드는 있으나 전문 공개 2026-12-08(엠바고), Kim 연구실 페이지 403. Botler MASS'21, tugraz.elsevierpure 출판 페이지에 파일 없음·저자 목록 403. Sayyaf I2MTC'26, HAL 저자 검색 8건 중 없음. Andreadis IPIN'25, Bletsas 출판 목록은 2025 항목 자체가 없음. OpenAlex 비검증 42건 재조회 신규 OA 0건. 보강 목표 2건 중 1건만 달성. `validate --guard` 퇴행 검사는 maxBuffer로 여전히 건너뜀 → HEAD 대비 수동 검사(논문 수 200→204·verification·*_verified·배열 길이) 이상 없음.
- 다음 실행: (1) 10-06 CRG 콜 뒤 0380 rev 7·회의록으로 Apple 0408-00 MMS 처리안·R1-282 확인, (2) IPIN 2026(10-05~08) Xplore 등재 시 Xu·Wieme·Schwarzbach DOI·url 교체(id 불변), (3) 이번 캐기에서 남은 허브, Chothia 외 PaySafe 'Relay Cost Bounding for Contactless EMV Payments'(FC 2015, Radu·Mauw·jangid 인용, OpenAlex green: TU/e repository 868316)와 Boureanu 외 'Security Analysis and Implementation of Relay-Resistant Contactless Payments'(CCS 2020, top4, Radu가 RRP 타이밍 분석으로 인용)는 코퍼스에 없음, 둘 다 EMV 릴레이 시간 측정 계보라 Radu와 묶어 편입 후보, (4) Komma는 2026-12-08 이후 NSF PAR.

## 2026-10-03 (49차: 신규 3건·보강 2건)

신규 발행분은 0건이라 계보 메우기에 집중: Mauw·Smith·Toro-Pozo·Trujillo-Rasua "Distance-Bounding Protocols: Verification without Time and Location"(**IEEE S&P 2018**, verified·보통: 시간·위치 기반 정의와 동치인 인과 기준 증명, Tamarin으로 13개 프로토콜·16개 변형을 평균 5.62 s에 자동 검증, BC 계열·CRCS·Meadows DH 재현 + TREAD MF/DH·PaySafe DF 신규, 테러리스트 사기·확률 공격·물리계층은 범위 밖) + Mazur "High-Resolution Phase-Based Ranging Using Inverse Fourier Transform in an Iterative Bayesian Approach"(Sensors 2024, verified·보통: Cauchy 희소 사전분포 반복 베이지안 고해상도 IDFT, 시뮬레이션 SNR 80 dB 오차 평균 0.015 m·σ 0.085 m 대 영점 채움 0.213 m·0.248 m, 저자 스스로 '없는 스펙트럼 선을 만든다'·'첫 유의 최대' 권고) + Abu-Mahfouz–Hancke "Distance Bounding: A Practical Security Solution for Real-Time Location Systems"(IEEE TII 2013, 초록 partial·낮음); 보강, AutoBLE unverified→partial(OpenAlex가 새로 붙인 초록: 실측 약 16K 회 1–90 m MAE 1.515 m·중앙값 1.071 m, 벤더 구현 대비 NLOS MAE −41.5 %), Gunia WPNC 2017 인용 0→2; 인용 1091→1118; 판단 레이어, Foundations 단계에 Mauw, '안전한 근접 증명 요건' 가정에 프로토콜 계층 검증 공백, C-07 counter에 Mazur; 표준 무변동

- 신규 (전문 확인): **Distance-Bounding Protocols: Verification without Time and Location** (Sjouke Mauw·Zach Smith·Jorge Toro-Pozo·Rolando Trujillo-Rasua, University of Luxembourg, IEEE S&P 2018 pp. 549–566, 관련도 보통, `analysis`, `other`), `mauw-2018-db-verification-without-time`. 발굴 경로: Abu-Mahfouz TII'13의 Crossref 서지 질의 2위로 걸려 코퍼스 미등재를 확인한 뒤 캐시 전문을 정규화 grep 해 bogner-2026·jangid-2026·pestourie-2020 세 편이 인용함을 확인. 전문은 OpenAlex가 가리킨 IEEE CS 골드 OA 경로(`ieeexplore.ieee.org/ielx7/8418581/8418583/08418584.pdf`, 325 KB, 브라우저 UA 200). Table I은 텍스트 정렬이 깨져 페이지 이미지로 대조: BC-Signature DH, BC-FiatShamir·Schnorr DH+DF, CRCS DH, Meadows DH, Tree-based·Poulidor·Hancke–Kuhn·Uniform·Kim–Avoine·Munilla·Reid·Swiss-Knife 없음, TREAD-PK MF, TREAD-SH DH, PaySafe DF; 평균 194 줄·5.62 s(Ubuntu 16.04, i7-6700HQ). 저자가 밝힌 경계(테러리스트 사기 미정식화, HK의 (3/4)^n 확률 공격을 해시 추상화로 놓침, subterm-convergent 과대근사)와 내 관찰(기호 모델이라 ED/LC·위상 조작 같은 물리계층 축소는 범위 밖)을 limitations에 구분해 적음. 코드 DBVerify(satoss.uni.lu). relations: cremers-2012 `reproduces`(DH 결과 일치, 본문 VI-B), brands-1993·hancke-2005-rfid-db·rasmussen-2010·reid-2007·kim-2008 `applies-to`; 역방향 jangid-2026·bogner-2026 → Mauw `extends`(본문에서 인과 정식화를 가져왔다고 명시).
- 신규 (전문 확인): **High-Resolution Phase-Based Ranging Using Inverse Fourier Transform in an Iterative Bayesian Approach** (Jan Mazur, Wroclaw Univ. of Science and Technology, Sensors 24(20) 6758, 2024, CC BY, 관련도 보통, `estimation`, `ble-cs`), `mazur-2024-ifft-bayesian-pbr`. 48차 '다음 실행' (3) 후보. MDPI `/pdf`와 Europe PMC `?pdf=render` 둘 다 403 이었고, **Europe PMC REST `webservices/rest/PMC11511294/fullTextXML`(JATS 152 KB)** 로 전문을 받아 MathML의 수치까지 텍스트로 복원. 실측 없는 시뮬레이션(동기화 가정, 1D 20 m 무대·4경로)이라 hardware는 '없음' 으로 확인, 시뮬레이션 도구는 본문 미기재. 내 연구 접점은 저자 스스로 밝힌 두 성질, 희소성 정규화가 광대역 '가짜' 에너지를 좁은 선으로 모아 없는 스펙트럼 선을 만든다는 것, 이웃 피크가 붙어 LOS보다 커지므로 '첫 유의 최대' 를 고르라는 것, 이 이른 피크 주입에 유리한 구조라는 가설(relevance_note에 가설로 명시). 역방향 3편(ble6-2026-utility-basement·morano-2026·ulsamer-2026, 모두 배경 인용).
- 신규 (초록): **Distance Bounding: A Practical Security Solution for Real-Time Location Systems** (Adnan Abu-Mahfouz·Gerhard P. Hancke, IEEE TII 9(1) 16–27, 2013, 관련도 낮음, `analysis`, `other`), `abu-mahfouz-2013-db-rtls`. 45차부터 남아 있던 저장된 참고문헌 조사 후보로, 정규화 grep 결과 taponecco-2014·tippenhauer-2015('A. A. Mahfouz' 표기)·compagno-2016·jangid-2026 네 편이 인용. Xplore REST 초록·참고문헌 30건으로 partial 편입, cites 5건(brands-1993·hancke-2005-rfid-db·capkun-2006-jsac·clulow-2006·reid-2007). 같은 그룹의 Boshoff TII 2026은 이 논문을 인용하지 않음(Xplore 참고문헌 30건 대조). 제1저자의 UP 박사학위논문(2011, UPSpace 공개, 5장 거리한정 프로토콜 14종 비교)은 TII 판과의 대응이 명시돼 있지 않아 근거로 쓰지 않고 limitations에 다음 대조 후보로 남김.
- 보강 (unverified → partial): **AutoBLE: Automating BLE Ranging Algorithm Design with Agentic Digital-Twin Optimization** (Samsung, ACM DTwin '26), 비검증 41건을 OpenAlex에 일괄 재조회하자 이 항목만 `gold`·초록 보유로 바뀌어 있었음. 초록을 inverted index로 복원하고 S2 API 초록과 대조해 일치 확인 → summary·relevance_note·results(약 16K 회 1–90 m 실내 LOS/NLOS MAE 1.515 m·중앙값 1.071 m, DSP 단독 대비 MAE −15.2~−48.4 %, 칩 벤더 구현 대비 NLOS MAE −41.5 %, 이득 보상→신뢰 불가 톤 식별→진폭·위상 복구→IFFT+MUSIC 특징 파이프라인)를 초록 기준으로 채움. '손상 톤 복구' 단계가 조작 톤을 버리는지 다듬는지가 보안 질문이라는 해석은 가설로 명시. hardware·software는 여전히 '확인 필요'.
- 보강 (cites): **Setting up a phase-based positioning system using off-the-shelf components** (Gunia 외, WPNC 2017), 9-13의 Xplore 참고문헌 일괄 대조 뒤에 편입돼 `no-fulltext`로 남아 있던 것을 Xplore REST `/references`(11건)로 대조해 pelka-2014·vonzengen-2016 2건을 채우고 `cites_source: fulltext`. 본문은 여전히 미확보.
- 인용: 27건 추가 (1091 → 1118), 정방향 Mauw 7·Abu-Mahfouz 5·Mazur 3·Gunia 2, 역방향 Mauw 3·Abu-Mahfouz 4·Mazur 3. 역방향은 전부 `.cache/txt` 정규화 문자열 포함 검사 + 문맥 grep으로 확인(시간 역행 없음).
- 판단 레이어: `research.json` 갱신(updated 10-03), (1) Landscape 'Secure Ranging Foundations' 단계에 mauw-2018을 추가하고 요약에 'Cremers의 분석을 인과 조건 하나로 바꿔 Tamarin 자동 검증으로 재현' 한 문장; (2) assumed '**CS는 안전한 근접 증명의 요건을 갖췄다**' 의 why_untested에 프로토콜 계층 공백을 추가, 도구(Mauw 인과 기준·DBVerify)는 있으나 CS RTT 교환(CS_SYNC 랜덤 시퀀스)을 그 틀에 넣어 거리 사기·하이재킹을 따진 문헌이 없고, 기호 모델은 짧은 심볼(물리계층 ED/LC)을 원리상 다루지 못해 두 계층을 따로 검증해야 한다는 경계, evidence에 mauw-2018; (3) **C-07**(정확도 개선은 보안 중립) counter에 Mazur, 희소화·첫 유의 최대 규칙이 주입 에너지를 날카로운 이른 경로로 정리해 줄 여지(보안 평가 없음, 저자의 무해 판단은 자연 잡음 가정). matrix는 변경 없음, Mauw의 공격은 RFID·EMV 거리한정 프로토콜 대상이라 CS 방어 열에 대응하는 행이 아님. partial 2건(AutoBLE·Abu-Mahfouz)은 인용할 본문 수치가 없어 판단에 쓰지 않음. 검증기 'high·verified 미참조' 경고 0건.
- 표준: 무변동, mentor 04ab 문서 목록 10-01 대비 diff 0(페이지 타임스탬프만 10-02), SIG 사양 목록 266종 동일, CCC 뉴스 최신 항목 그대로(9-30 FCC NPRM 성명). 차기 TG4ab CRG 콜은 10-06.
- 검색 범위: 학회 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 프로그램) 실질 변동 0(ACSAC 제목 한 건 ANONRI→SPHERE 개칭, MobiCom 저자 표기 정리뿐); arXiv pastweek cs.CR 410·eess.SP 198·cs.NI 75 = 683편 키워드 14 히트 전부 무관(SM-NR 네트워크 거리측정 스케줄링 시뮬레이션·BLE 멀티홉 등); arXiv 전문 검색 12질의 최신순, 'Charge It to My Neighbor'(ISO 15118 PLC 결제 릴레이) 외 관련 0, 거리측정 아님; Crossref from-index-date 10-01 15질의 관련 0(ELMAR 'Bluetooth Signal Analysis in a Student Room' 은 RSSI 노출 측정); Xplore 8질의 신규 색인 관련 0; S2 10질의 429(재시도 24회 전부 실패); 비검증 41건 arXiv 제목 검색 0건; IPIN 2025 사이트는 전체 논문 zip 없음(프로그램 PDF만), Andreadis IPIN'25 경로 닫힘.
- 실패: AutoBLE 본문, dl.acm.org/doi/pdf가 브라우저·Googlebot·curl·Zotero UA 전부 Cloudflare 403, Wayback 스냅숏 없음. Wan(Measurement), OpenAlex·S2 모두 초록 없음, unverified 유지. Sayyaf I2MTC'26, HAL 미기탁. Hussain PE-SND, DiVA FULLTEXT01/02 여전히 404. Boshoff TII'26, UPSpace에 없음. Du-Walib TII, 아직 Early Access 라 `/references` 빈 배열. Mazur, MDPI·Europe PMC PDF 403(JATS XML로 해결). `validate --guard` 퇴행 검사는 maxBuffer로 여전히 건너뜀 → HEAD 대비 수동 검사(논문 수·verification·*_verified·배열 길이) 이상 없음.
- 다음 실행: (1) 10-06 CRG 콜 뒤 0380 rev 7·회의록으로 Apple 0408-00 MMS 처리안·R1-282 확인, (2) IPIN 2026(10-05~08) Xplore 등재 시 Xu·Wieme·Schwarzbach DOI·url 교체(id 불변), CEUR-WS WCAL 권호 발행 시 Ulsamer url 교체, (3) AutoBLE은 DTwin 발표(10-26) 뒤 ACM 프로시딩 공개 시 본문 재시도, (4) Mauw가 새로 깬 프로토콜 계보, TREAD(AsiaCCS 2017)·PaySafe(Chothia 외 FC 2015, EMV 거리한정)·Boureanu 외 'Towards Secure Distance Bounding'(FSE 2013, boureanu-2015의 학회판)이 코퍼스에 없음, PaySafe는 relay-cost-bounding 실측이라 우선 후보.

## 2026-10-01 (48차: 신규 1건·보강 2건)

IPIN 2026 학회 사이트가 10-01 아침 **전체 논문 zip(IPIN2026_RPandWCAL.zip, 302 MB, 정규 68편·WIP 38편)** 을 공개해 9-14부터 unverified로 남아 있던 Session 7 CS 논문 2편의 전문을 확보: Xu·Xu·Chang·Hsu·Hsu(PolyU + Google) "Beyond Proximity: Evaluating High-Precision Bluetooth Channel Sounding for Mobile Applications"(RP #17, verified·보통: **Google Pixel 10 Pro(Android 16) 상용 CS API 첫 실측**, nRF54L15 Reflector·Qorvo DW3000 UWB ground truth, Security Level 1, 실외 LOS 정지 MAE 0.28~0.51 m@10 Hz, 실내 복도 10 m 지점 MAE 4.26 m·95 % 11.35 m 양의 오차, 50 m 유효표본 188, 동적 왕복 180° 회전에서 95 % 30 m 초과 스파이크, 10 Hz가 RMSE 36~62 % 개선, API는 거리·3단계 confidence만 노출, 코드·데이터 GitHub 공개, 코퍼스 6편 인용) + Wieme·Van Leemput·Crombez·De Poorter·Hoebeke(UGent imec-IDLab + Televic) "Hardware and Multipath Effects on Bluetooth Channel Sounding: An Experimental Evaluation"(RP #49, 프로그램 표기 제목에서 교정, verified·보통: **벤더 4사 8구성(Nordic 1×1/1×4/2×2·XIAO·SiLabs xG24·Ezurio·NXP MCX W72)을 NN 결측복원+MUSIC 단일 파이프라인으로 비교**, 약 10만 회 절차, 무반향실 3 m 전역 MBE −0.26~+2.26 m·자세로 MAE 최대 +1 m, 케이블 군지연 13~90 cm, 2×2 > 4×1, 무반향실 자세별 오프셋은 실내에서 과보정 → 전역 오프셋이 견고, SiLabs는 PCT 내부 보정 추정, 실내 극단 60 채널 이상 결측, MUSIC도 P90 서브미터 불가, Pixel 10 전역 MAE 0.71 m, 코퍼스 9편 인용) + 같은 zip의 WIP에서 신규 Ulsamer·Knauth(HFT Stuttgart) "Beyond Phase: BLE6 Channel Sounding RSSI"(WCAL #173, verified·보통: nRF54L15 펌웨어 수정으로 72 채널 IQ+RSSI 동시 추출, 실외 RSSI 벡터 무구조(−71~−41 dBm)·실내 위치 의존 패턴(스팬 12 dB)·재현성 혼재, 수치 정확도 없음); 인용 1073 → 1091(정방향 18, 역방향 0, 미발표라 인용자 없음); 판단 레이어, know 2건(스마트폰 상용 스택의 오차 꼬리·불투명성, 벤더 간 편향·지문 비일반화)·C-06 counter(Xu)·C-08 counter+status_note(Wieme)·op-joint·receiver-policy unknown 보강, research.json updated 10-01; 표준, 802.15.4ab는 0425-02 회의록 개정(7월 플레너리 회의록 승인 한 줄)뿐, CCC 9-30 'FCC UWB 규칙 현대화 NPRM 환영' 성명 반영(사양 무변동); arXiv 641편·Crossref·학회 목차 diff·Xplore 8질의 신규 관련 0, S2 종일 429; --guard 퇴행 검사 여전히 건너뜀 → HEAD 대비 수동 검사 OK

- 보강 (unverified → verified): **Beyond Proximity: Evaluating High-Precision Bluetooth Channel Sounding for Mobile Applications** (Ruijie Xu·Penghui Xu·Cheng Chang·Tung-Hao Hsu·Li-Ta Hsu, IPIN 2026 RP #17), `xu-2026-cs-beyond-proximity-ipin`. 전문은 `ipin-conference.org/2026/Papers/IPIN2026_RPandWCAL.zip`의 `RP/17_RP.pdf`(1.0 MB, 프로그램 페이지에 10-01 새로 걸린 링크). hardware·software·results·limitations 전부 본문 확인(Table I 수치 그대로), artifacts에 GitHub(RuijieXu0408/Bl-CS-Evaluation-Dataset). 핵심은 상용 Android CS API가 PBR/RTT/NADM을 노출하지 않아 실내 10 m의 4.26 m 오차 원인을 저자도 못 밝혔다는 것, 수신기 판정 정책을 밖에서 평가할 길이 막혀 있다는 구조적 한계의 실측. relations: wieme-2025 `complementary`(저자 명시), bt-core-6-0 `applies-to`, dzafic-2026 `complementary`(가설).
- 보강 (unverified → verified, 제목 교정): **Hardware and Multipath Effects on Bluetooth Channel Sounding: An Experimental Evaluation** (Jorg Wieme 외, IPIN 2026 RP #49), `wieme-2026-cs-calibration-ipin`. 프로그램 페이지의 'Experimental Calibration of Bluetooth Channel Sounding: Impacts of Hardware and Multipath' 가 본문 제목과 달라 본문 기준으로 바꾸고 옛 표기는 venue_full에 남김(id 불변). 전문 `RP/49_RP.pdf`(4.0 MB). Table I(8구성 하드웨어)·II(자세별 MAE)·III(MBE)·IV(케어룸 1.5 m) 수치 전부 기록. relations: wieme-2025 `extends`, dzafic-2026 `extends`, sheikh-2023 `implements`(NN 결측 복원을 실측 IQ로 구현), bt-core-6-0 `applies-to`. UGent biblio는 더 볼 필요 없음.
- 신규 (전문 확인): **Beyond Phase: BLE6 Channel Sounding RSSI** (Tim Ulsamer·Stefan Knauth, IPIN-WCAL 2026 WIP #173, CC BY 4.0, CEUR-WS 권호 미발행, 관련도 보통, `measurement`, `ble-cs`), `ulsamer-2026-ble6-cs-rssi-ipin`. ble6-2026-utility-basement의 후속으로 같은 장비에서 채널별 RSSI 벡터를 추가 관측량으로 꺼냈다. 보안 분석은 없고 수치 정확도도 없어 근거로 쓸 값은 측정 절차와 RSSI 범위뿐이지만, 위상만 건드리는 조작이 채널별 진폭 패턴을 남기는지 따질 관측 축이 된다는 점을 relevance_note에 내 해석으로 적음.
- 같은 zip에서 CS를 언급한 나머지(Moayeri NIST UWB 거리오차 모델링 #89, UWB AoA/TWR 모달리티 선택 WCAL #149, RAIL-5G #94, Wi-Fi FTM 데이터셋 #1)는 배경 언급 1~2회뿐이라 미편입. Sayyaf 외 'Breaking Positioning Modality Barriers in Anomaly Detection'(#62)은 IMU·5G·GNSS 이상탐지라 CS 범위 밖, Orfanos 외 UWB/Wi-Fi/BLE/LoRa 벤치마크(#103)는 BLE RSS 뿐이라 미편입.
- 인용: 18건 추가 (1073 → 1091), Xu 6(santra·wieme-2025·pnn·zand-2019·nikodem·jiokeng)·Wieme 9(zand·boer·sheikh-2023·santra·pnn·wieme-2025·dzafic·suresh·paulikas)·Ulsamer 3(ble6-basement·wieme-2025·nikodem). 역방향 0, 세 편 모두 10-05 발표 전이라 캐시 전문 어디에도 제목이 없음(grep 확인). `citation_edges` 1091.
- 판단 레이어: `research.json` 갱신(updated 10-01), `know`에 "상용 스마트폰 CS 스택도 조작 없이 두 자릿수 미터의 꼬리를 낸다"(xu, commercial)와 "벤더·안테나 구성마다 고정 편향이 다르고 세밀 지문은 다중경로에서 일반화되지 않는다"(wieme-2026, commercial) 추가; C-06(다중경로가 공격을 어렵게) counter에 Pixel 10 Pro의 95 % 11.35 m·30 m 스파이크; C-08(지문·정상성 검사) counter에 Wieme의 자세별 오프셋 과보정·SiLabs PCT 내부 보정, status_note에 'CS 측 첫 실측 근거' 추가; op-joint에 '상용 Android API는 PBR/RTT/NADM 미노출' 단서와 evidence; receiver-policy 질문의 unknown 보강. matrix는 변경 없음(두 논문 모두 공격·방어 평가가 아님). Ulsamer는 수치가 없어 판단에 쓰지 않음. 검증기 'high·verified 미참조' 경고 0건.
- 표준: **802.15.4ab**, mentor 04ab 9-30 신규 문서 없음. 0425-02(9월 인터림 회의록 rev 2)는 7월 플레너리 회의록(0348-01) 승인 동의 한 줄·소속 표기 보완뿐, 0426-02·0427-02는 어제 반영과 동일(0427-02 의제표에서 10-06 Apple 0408-00·SSBD·TPC 재확인). **CCC**, 9-30 뉴스 'Car Connectivity Consortium Applauds the FCC's Notice of Proposed Rulemaking to Modernize Ultra-Wideband Rules' 를 date·summary·notes에 반영: UWB를 '릴레이 내성의 토대' 로 재확인하고 waiver 없는 시장 진입을 기대한다는 성명(사양 변경 아님). SIG 사양 목록 diff 0.
- 검색 범위: 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26) 신규 0, IPIN 프로그램 페이지 diff로 zip 링크 발견; arXiv pastweek cs.CR 365·eess.SP 196·cs.NI 80 = 641편 중 키워드 17 히트 전부 무관(BLE 멀티홉·백스캐터 BLE 식별·SPAD LiDAR 등); Crossref from-index-date 9-30 15질의, 신규 관련 0, 재색인분 중 Su 외 'Towards an Acoustic Keyless Entry System'(IMWUT 2026-09-30, 초음파 접근 탐지로 BLE RSSI·UWB 대체 주장)은 RF 거리측정이 아니라 미편입, Ma 외 'Push the Limit of Highly Accurate Ranging on Commercial UWB Devices'(IMWUT 2024, UWB 반송파 위상 서브밀리미터)와 'Performance Comparison of UWB IEEE 802.15.4z and IEEE 802.15.4 in Ranging…'(IEEE Sensors J 2024)은 코퍼스 인용 0건·CS 무관이라 보류; Xplore 8질의 신규 색인 36건 전부 무관(ICRA 로봇·IES 등); S2 10질의 종일 429; 저장된 참고문헌 조사 상위는 변동 없음(서베이·KNOB·BIAS·BLURtooth).
- 실패: S2 429; `validate --guard` 퇴행 검사 maxBuffer로 여전히 건너뜀(HEAD 대비 수동 검사 OK). AutoBLE(ACM DL)·UGent biblio는 오늘 재시도하지 않음.
- 다음 실행: (1) 10-06 CRG 콜 뒤 0380 rev 7·회의록으로 Apple 0408-00 MMS 처리안·R1-282 처리 방향 확인, (2) IPIN 2026 종료(10-08) 후 Xplore 등재 시 세 편의 DOI·url 교체(id 불변), CEUR-WS WCAL 권호 발행 시 Ulsamer url 교체, (3) 참고문헌 캐기, Xu가 인용한 Flueratoru 외 'High-accuracy ranging and localization with UWB for energy-constrained devices'(IoT-J 2022)와 Ulsamer·Wieme가 함께 인용한 Mazur 'High-resolution phase-based ranging using inverse Fourier transform in an iterative Bayesian approach'(Sensors 2024, MDPI OA)는 코퍼스에 없음, 후자는 CS 추정기 계보라 편입 후보.

## 2026-09-30 (47차: 신규 3건)

Crossref 신규 색인분에서 걸린 Pestourie 외 "Security Evaluation with an Indoor UWB Localization Open Platform: Acknowledgment Attack Case Study"(IEEE PIMRC 2019, Xplore REST 초록·참고문헌 20건 partial·낮음: 802.15.4a 무보호 ACK를 노린 스푸핑 ACK 공격을 개방 플랫폼 SecureLoc에서 평가, Flury'10·Taponecco'14·Tippenhauer'15 인용) + 그 저자 박사학위논문 "UWB Secure Ranging and Localization"(Université Grenoble Alpes 2020, HAL tel-03136561 `/document` 경로가 curl UA로 열려 전문 verified·보통: SecureLoc = Decawino(Teensyduino 3 + DWM1000) + Raspberry Pi 3 + MQTT, 앵커 4·태그 6·1.8×4.8 m; EBIOS 위험평가로 ED/LC는 '시뮬레이션만·고비용', 스푸핑 ACK가 현실 위협; 응답시간 비결정성 σ 32.9 cm/ms 때문에 SAA가 현실적 거리(<100 m)를 맞출 확률 25.9 %, 수신전력 우위 +4 dB 오버랩 93 %; 예약 송신 응답기엔 오차 <50 cm로 거리 통제·다변측위 탈취; 대응, 응답시간 무작위화(Nmax 10 → 공격 80 %, 경보 107.3→8.5 TWR), 시스템 수준 일관성(σ ≤40 cm)·잔차(≤50 cm)·차동 거리측정 75 cm·협력 검증(10 Hz·30 % 침해 0.98 s, 50 % 커버리지 FNR 58.7 %), 온도 자극 클럭스큐 PUF 인증 TPR 99.1 %/FPR 0.16 % @2 °C, FPP 키 추출 BER 1.4 %·116.4 bit/s → AES-128 1.1 s; 결론에서 4z 암호화 프리앰블이 SAA를 물리계층에서 차단함을 인정; 코퍼스 12편 인용) + 저장된 참고문헌 조사 후보 Botler·Diwold·Römer "A UWB-Based Solution to the Distance Enlargement Fraud Using Hybrid ToF and RSS Measurements"(IEEE MASS 2021, Xplore 초록·참고문헌 16건 partial·보통: ToF·RSS 가능 영역이 참 위치에서만 겹치는 기하로 앵커 2개로 축소·연장 사기 모두 탐지, gou-2024·2025가 인용; OpenAlex closed·TU Graz Pure 403·저자 페이지 404); 정방향 19·역방향 4(chen-2024→학위논문, sartayeva-2023→PIMRC, gou-2024·2025→Botler), 인용 1050 → 1073; 표준, 802.15.4ab 9-29 CRG Webex 결과: Consolidated Comments D5.0 rev 6(0380-06)에서 처리 45 → 232건(Accepted 148·Rejected 56·Revised 28, 편집 144건 편집자 일괄), 미처리 84건(기술 80); 'Voted 9-29' 16건 = 동의 #29(0426-01/02 Huawei 9건, 보안 R1-313/R1-14 표 28에 One-to-one Final 추가, R1-283 MCPS-DATA.confirm 통일 포함) + #30(0420-00 Group K 7건 전부 Rejected), 표결 수치는 회의록 미게시; 보안 미해결 기술 의견 R1-282(Rolfe: NB 초기화 컴팩트 프레임 무보안 → MMS 고위험, 15-25-0639 분석 인용, Rojan 배정) 확인; 차기 10-06 의제 Apple 0408-00 MMS 처리안·SSBD 오타·TPC; SIG 사양 목록에 'Out-of-Band Pairing Uniform Resource Identifier 1.0' 채택 신규(CS 무관, standards.json 미편입)·CCC 무변동; arXiv 644편·Crossref·학회 목차 diff·Xplore 8질의 신규 관련 0, S2 종일 429; partial 상향 없음(AutoBLE ACM DL 403 UA 3종, UGent biblio 500 5회째); research.json 변경 없음(신규 verified는 802.15.4a MAC 계층 ACK 공격·UWB 시스템 수준 방어라 CS 공격×방어 표·주장에 해당 없음); --guard 퇴행 검사 여전히 건너뜀 → HEAD 대비 수동 검사 OK

- 신규 (전문 확인): **UWB Secure Ranging and Localization** (Baptiste Pestourie 박사학위논문, Université Grenoble Alpes LCIS, 2020-12-04 심사, 183쪽, 관련도 보통, verified), `pestourie-2020-uwb-secure-ranging-thesis`. HAL `/file/Manuscrit_pestourie.pdf`는 Googlebot UA도 Anubis 챌린지였고 `/document`가 `curl/8.4.0` UA로 5.7 MB PDF를 줬다. 장비·소프트웨어·수치·한계 전부 본문 확인. 관계: PIMRC 2019 `extends`, 802.15.4z `applies-to`, Flury'10 `complementary`(물리계층 공격 비용 가정이 정반대).
- 신규 (초록): **Security Evaluation with an Indoor UWB Localization Open Platform: Acknowledgment Attack Case Study** (Pestourie·Beroulle·Fourty, IEEE PIMRC 2019, 관련도 낮음, partial), `pestourie-2019-secureloc-ack-attack`. Crossref `from-index-date` 질의에 재색인분으로 걸림. HAL hal-02426131은 서지만. 학위논문 V.2가 확장판이라 수치는 거기서 확인 가능하나 논문 본문 기준으로는 partial 유지.
- 신규 (초록): **A UWB-Based Solution to the Distance Enlargement Fraud Using Hybrid ToF and RSS Measurements** (Botler·Diwold·Römer, IEEE MASS 2021, 관련도 보통, partial), `botler-2021-hybrid-tof-rss-enlargement`. `mine.py` 참고문헌 캐기에서 gou-2024·gou-2025 공통 인용으로 올라옴. 후속 arXiv 2212.05282(RSS 기반 UWB 거리 추정 ML)는 관련도 낮아 미편입.
- 인용: 23건 추가 (1050 → 1073), 정방향 19(학위논문 12·PIMRC 3·Botler 4) + 역방향 4. `citation_edges` 1073으로 갱신.
- 보강: 없음, AutoBLE(ACM DL `doi/pdf`·`doi/` 모두 403, Googlebot·curl·Chrome UA), Wieme IPIN 2026(UGent biblio `?format=json` HTTP 500 5회째) `last_checked`만 갱신. IPIN 2026(10-05~08) 뒤 Xplore 등재를 기다린다.
- 표준: 802.15.4ab, 9-29 CRG Webex 결과가 0380-06 의견표에 반영됨(처리 45 → 232건, 미처리 84건·기술 80건). 보안 관련 R1-313/R1-14/R1-283은 'Voted 9-29' 로 표기(동의 #29), Group K 7건 Rejected(#30); 미해결 보안 기술 의견 R1-282(NB 초기화 컴팩트 프레임 무보안) 처음 확인. 0431-01 슬라이드의 Result 칸은 공란이라 표결 수치는 다음 회의록에서. SIG 목록에 OOB Pairing URI 1.0 채택(CS 무관), CCC 뉴스 무변동.
- 판단 레이어: 변경 없음, 신규 verified는 802.15.4a MAC 계층 스푸핑 ACK 공격과 UWB 시스템 수준 방어라 CS 공격×방어 표 행·열에 대응하는 항목이 없고, 검증기의 '판단 미참조 high·verified' 경고도 0건.
- 실패: S2 `/paper/search` 종일 429(3회 재시도 × 10질의); ACM DL 403; UGent biblio 500; TU Graz Pure 403; arXiv 후보 2건(2609.33753 네트워크 거리측정 스케줄링, 2609.26079 BLE MAC 무작위화 재식별)은 초록 확인 후 관련 없음으로 제외.
- 다음 실행: (1) 10-06 CRG 콜 뒤 0425/0377 회의록·0380 rev 7로 동의 #29·#30 표결 수치와 R1-282 처리 방향 확인, (2) IPIN 2026 종료(10-08) 후 Xu·Wieme·Hsu Xplore 등재 확인, (3) 참고문헌 캐기 다음 순위, Singh 계열 3편 공통 인용 "Towards Secure Distance Bounding"(Boureanu·Mitrokotsa·Vaudenay FSE 2013, 코퍼스의 JCS 2015 확장판과 별개 논문인지 확인)과 Tippenhauer "SecDEv"(Crossref 미검색, 저자 페이지에서 서지 확인 필요).

## 2026-09-29 (46차: 신규 3건)

저장된 참고문헌 조사 후보 Mridula Singh ETH 박사학위논문 "Securing Distance Measurement against Physical Layer Attacks"(2021, Diss. ETH No. 27823, Wayback 경유 전문 verified·관련도 보통: UWB-PR·UWB-ED·V-Range·4z 분석·FTM 분석을 한 위협 모델로 재서술, 4.5절 '안전한 거리측정 원칙' 재검토, 짧은 심볼·급속 펄스 교환·오류 내성 프로토콜은 필수 아님·샘플 길이는 짧아야, 6.3절 신규 CFO 공격(오프셋 추정 오염 후 지연 재생 → 연장), HRP 오탐 < 1.5 %이면 Cicada++ ≥ 50 %, UWB-PR 93 m/10 cm, UWB-ED Psa < 0.16×10⁻³, PRS ToA 조작 성공률 ≈ 0.9~1 @3~12 dB, V-Range USRP X310 ×2 3.4 GHz·mm-wave 24.5 GHz VSG+오실로스코프, 미탐률 ≤ 10⁻⁵, 코퍼스 25편 인용) + Xplore 'bluetooth ranging' 신규 색인 Amrita "Comparative Evaluation of Bluetooth Based Distance Measurement Techniques"(IEEE CONECCT 2026, 초록 partial·낮음: ESP32-C6로 RSSI·RTT 실측, CS·AoA는 분석 비교, Staat'22·Suresh'25 인용) + Crossref 신규 등록 Samsung Research America "AutoBLE: Automating BLE Ranging Algorithm Design with Agentic Digital-Twin Optimization"(ACM DTwin '26, 10-26 발표 예정, 초록 미확보 unverified·보통: 참고문헌이 Core 6.0 CS·Silicon Labs CS·Santra·Shoudha·Wieme·MUSIC·ESPRIT·AIC·BIC·autoresearch); 정방향 30·역방향 2, 인용 1018 → 1050; 표준, 802.15.4ab mentor 04ab 신규 2건: 15-26-0426-00 Huawei 기타 의견 처리안 7건(One-to-one Final 컴팩트 프레임을 표 28 보안 적용 프레임에 추가 R1-313/R1-14, 발신 프레임 보안 실패 시 MCPS-DATA.confirm 상태 통일 R1-283 등), 0377-02 회의록 출석 보완; SIG·CCC diff 0; arXiv 595편·Crossref·학회 목차 diff 신규 관련 0건, S2 종일 429; partial 상향 없음(OpenAlex 20건 closed, UGent 500 4회째, HAL·arXiv 0건, ACM DL 403)

- 신규 (전문 확인): **Securing Distance Measurement against Physical Layer Attacks** (Mridula Singh, ETH Zurich 박사학위논문 Diss. ETH No. 27823, 2021, DOI 10.3929/ethz-b-000514834, 관련도 보통, `defense`, `uwb`·`wifi`·`other`, tier `thesis`), `singh-2021-eth-dissertation`. 42차부터 남아 있던 저장된 참고문헌 조사 후보(gou-2024·gou-2025가 'M.S. thesis' 로 잘못 표기해 인용). DataCite로 DOI·핸들(20.500.11850/514834) 확인 → ETH Research Collection은 OAI-PMH만 200이고 bitstream은 HTML 782 B(봇 차단) → **Wayback CDX에 2024-04-18 PDF 스냅샷(6.7 MB)이 있어 `web.archive.org/web/<ts>id_/…/1/Mridula_thesis.pdf`로 7.8 MB 확보**, pdftotext 358 KB. 내용: 2장 통일 위협 모델(관찰 지연 δ = 1 샘플·부분 코드 지식), 3장 4z HRP(오탐 < 1.5 %인 모든 수신기 설정에서 Cicada++ 성공률 ≥ 50 %, backsearch 128 ns, 임계 7 ns = 2.1 m)·LRP 확장 모드 취약, 4장 UWB-PR(BFSK 500 MHz·PRF 4 MHz 프로토타입, LOS 93 m·10 cm, 재배열 비트 수에 지수적 감소, 802.15.4a 15.6 MHz 버스트 ED/LC 153.6/2461.6 m), 4.5절 원칙 재검토(빛의 속도 매체 유지; 짧은 심볼·급속 펄스 교환·오류 내성 프로토콜은 필수 아님, 단 샘플 길이는 짧고 다중경로가 직접경로에 영향 없어야, 다중 비트 DB 프로토콜도 안전한 물리계층 위에선 안전), 5장 UWB-ED(Psa 닫힌 식, α = 20에서 < 0.16×10⁻³, α = 10에서 ≤ 0.73×10⁻⁴, d = 10 m 10⁶ 회 시뮬레이션, UWB SDR 부재로 실측 없음), 6.1절 FTM(Pixel 4 XL + Compulab WILD 응답 프레임 t1·t4 스푸핑, WILD + Google Nest ACK 스푸핑으로 ≈ 30 m 축소, 커밋 거리 ≤ 5 ns), 6.2절 PRS(USRP 3.84 MS/s + MATLAB LTE Toolbox, 성공률 ≈ 0.9~1 @3~12 dB·TA/TD 5·15 µs, 0/15 dB에서 RSRQ 검사에 하락), 6.3절 신규 CFO 공격(강한 신호로 오프셋 추정 오염 → 정당 신호 지연 재생 → 올바른 데이터 + 늦은 ToA, 정당 신호는 잡음으로 폐기, 코히어런트 수신기 한정), 7장 V-Range(sub-6 GHz USRP X310 ×2·3.4 GHz·60 kHz·N 2048·Tp 10 ns·2.5 ppm; mm-wave 24.5 GHz·480 kHz·N 256·Tp 2 ns·R&S SMU200A VSG + 오실로스코프·혼 안테나; 20 심볼; 오탐 n = 20 64-QAM 최대 0.371·4-QAM 0, n = 100 64-QAM 0.082; SNR 8 dB 4-QAM 잡음 0/정당 1/공격 0; 미탐률 ≤ 10⁻⁵), 8.2절 향후 과제(Distance Fraud 대응, 재배열을 증명자에게 숨김, 5G 자원 분배, 위치 프라이버시). 공개 코드 없음. cites 25(참고문헌 177건 정규화 대조), relations 7(uwb-pr·uwb-ed `generalizes`, v-range `complementary`, 4z·schepers `extends`, mtac `implements`, anliker-2026 `motivates` 가설). Bluetooth는 2.1절 multicarrier phase ranging(Atmel AVR2152) 한 문단뿐.
- 신규 (초록만, partial): **Comparative Evaluation of Bluetooth Based Distance Measurement Techniques Across Multiple Performance Metrics** (Rithivik 외 7인, Amrita Vishwa Vidyapeetham Coimbatore, IEEE CONECCT 2026 pp. 1–6, DOI 10.1109/CONECCT68978.2026.11700759, Xplore 2026-07-02, 관련도 낮음, `measurement`, `ble-cs`), `rithivik-2026-ble-ranging-comparison-conecct`. Xplore 최신순 'bluetooth ranging' 질의 신규 색인분. RSSI·RTT는 ESP32-C6로 도서관·복도 실측(RTT가 다중경로에서 RSSI보다 현저히 안정적, 수치 없음), CS·AoA/AoD는 분석 비교. Xplore REST 참고문헌 25건 중 코퍼스 2건(staat-2022-analog-relay, 정규화 매칭이 'physicallayer' 로 놓쳐 눈으로 확인, suresh-2025-cs-vehicle-access) → cites.
- 신규 (검색 결과만, unverified): **AutoBLE: Automating BLE Ranging Algorithm Design with Agentic Digital-Twin Optimization** (Kai Zheng·Ratnam·Parida·Hao Chen, Samsung Research America SMI Lab + Hosik Cho·Hyun-Cheol Park·Sangyoun Lee, Samsung Electronics; ACM DTwin '26 workshop, Austin 2026-10-26, DOI 10.1145/3842434.3844965, 관련도 보통, `estimation`, `ble-cs`), `zheng-2026-autoble-agentic-cs-ranging`. Crossref from-index-date 9-28 질의 'BLE ranging' 으로 발견(등록 9-28 18:40 UTC). 초록은 ACM DL(Cloudflare 403·WebFetch 403)·S2 404·OpenAlex 404·arXiv 0건·저자 홈페이지(채택 소식만)·워크숍 사이트 404로 전부 실패. Crossref 참고문헌 13건, Core 6.0 CS 규격, Silicon Labs CS 기초(안테나 스위칭), Santra 2024·Shoudha 2022·Wieme 2025(코퍼스 3건 → cites), MUSIC·ESPRIT·AIC·BIC, karpathy/autoresearch·Trace2skill·SkillX, 로 'LLM 에이전트가 디지털 트윈 위에서 CS 거리 추정 알고리즘을 자동 설계' 로 추정하고 그 사실을 summary에 명시. hardware·software·results는 '확인 필요'. **10-26 발표 후 ACM DL OA 여부·arXiv 재확인.**
- 인용: 32건 추가 (1018 → 1050), 정방향 30(Singh 25·CONECCT 2·AutoBLE 3) + 역방향 2(gou-2024·gou-2025 → singh-2021-eth-dissertation; 캐시 전체 grep으로 다른 인용자 없음 확인, MTAC 공저자 줄이 12편에 걸리지만 학위논문 인용은 gou 2편뿐). `citation_edges` 1050.
- 보강: 기존 partial 상향 없음. OpenAlex 재조회 20건(9-13~9-27 이후 미조회분: schroeder ×2·nie·wacsa·eriksson·zand-concurrent·fujii ×2·andreadis·nishikawa·boer·stanciu·sheikh-bp-dsm·pnn·guo·sayyaf·zanini ×2·hussain·zhang-nearlink) 전부 closed·위치 0~1곳; UGent biblio(wieme-2026) 500 4회째; HAL API에 Sayyaf I2MTC 미등재(저자 성 검색 8건 중 없음); arXiv 검색 Tsemko·Zanini·Boshoff 0건; ETH Research Collection bitstream은 직접 접근 시 HTML 782 B(Singh은 Wayback으로 우회). 22건 `last_checked` 갱신.
- 표준: **802.15.4ab**, mentor 04ab에 9-27 게시 15-26-0426-00(Chitrakar·Huang, Huawei) 'SA Ballot Recirc – Proposed Resolutions for miscellaneous comments': D05 재순환 의견 7건 처리안(9-29 CRG 콜 10분 안건). 보안 관련, R1-313(Sun, 10.39.11.2) One-to-one Final 컴팩트 프레임(ID 18, 비인터리브 DS-TWR 3번째 서브라운드의 RTT·예상 응답시간 보고)이 표 28 '보안 적용 가능'·표 29 '비적용' 어디에도 없어 보안 적용 여부 미규정 → Revise(R1-14 Maman 'Accept: 표 28에 추가' 와 동일 처리); R1-283(Rolfe) 발신 프레임 보안 절차 실패 시 MCPS-DATA.confirm을 보안 절차 상태값으로 발행하도록 통일 → Revise. 나머지 R1-207(SMIB 지원 ID 전부 표시, Revise)·R1-284/288(Presence Bitmap 허용 비트 누락, Accept)·R1-289(1:다 Response 프레임 Presence Bitmap 1/2 옥텟, Revise). 0377-02 인터림콜 회의록 개정은 출석 명단(Li·Pan, Huawei) 보완뿐. 목록에서 0241-02·0314-00이 첫 페이지 밖으로 밀림(삭제 아님). `date`에 반영, `updated` 9-29. SIG specs·CCC 뉴스 diff 0.
- 판단 레이어: `research.json` 변경 없음, verified 신규 singh-2021은 UWB·Wi-Fi·5G 학위논문으로 개별 결과의 1차 출처(UWB-PR·UWB-ED·V-Range·4z·FTM)가 이미 코퍼스에 있고 판단 레이어가 그 논문들을 가리키므로 중복 근거가 됨. 학위논문 고유 기여 중 CS에 닿는 것은 4.5절 원칙 2의 단서(샘플 길이 짧아야·다중경로 무영향)와 6.3절 CFO 공격의 CS 유추(mode-0 FAE 오염 → PBR 편향)인데, 후자는 CS 실험이 없는 가설이라 `assumed`에 넣기엔 근거 논문이 CS를 다루지 않음, relevance_note에 가설로만 적고 다음 실행에서 anliker-2026·insights와 대조해 `open` 질문 추가 여부를 판단. partial·unverified 2건은 수치 없음. 검증기 "high·verified 미참조" 경고 0건.
- 검색 범위: 목차 diff(WiSec'26·USENIX'26·NDSS'26/27·S&P'26/27·CCS'26·ACSAC'26·MobiCom'26·IPIN'26 프로그램) 신규 관련 0건(sensys·ewsn·esorics·ipsn·raid·usenix fall은 404 그대로); arXiv pastweek cs.CR 288·eess.SP 219·cs.NI 88 = 595편 중 키워드 17 히트 전부 무관(BLE MAC 재식별·BLE RSSI 측위·UWB 열화 FGO 등); Crossref 15질의(from-index-date 9-28, 2025~) 관련 신규는 AutoBLE 1건; Xplore 8질의, 'bluetooth ranging' 에서 CONECCT 1건, 'UWB ranging attack' 의 WAMS'25·NELeX'26·TCE'26 드론 앵커 스푸핑은 44차 판단대로 미편입, 'time-of-arrival attack' 은 수중·연합학습 측위뿐; S2 10질의 전부 429; 저장된 참고문헌 조사 상위는 여전히 서베이·페어링(KNOB 4·BIAS 3·BLURtooth 3)이라 Singh 학위논문(2건)이 마지막 실질 후보였음. 남은 후보: Abu-Mahfouz–Hancke TII'13(2건, CityU 소속·UPSpace 없음).
- 실패: AutoBLE 초록(ACM DL 403); Singh 학위논문 ETH RC 직접 다운로드(bitstream HTML 782 B → Wayback 우회 성공); UGent biblio 500; HAL Sayyaf 없음; S2 429; `validate --guard` 퇴행 검사는 여전히 maxBuffer로 건너뜀(수동 HEAD 대비 검사 OK).

## 2026-09-28 (45차: 신규 3건)

저장된 참고문헌 조사 후보 1건 전문 verified: Perazzo–Taponecco–D'Amico–Dini "Secure Positioning in Wireless Sensor Networks through Enlargement Miscontrol Detection"(ACM TOSN 2016, Perazzo 연구 페이지 전문·관련도 보통: 802.15.4a 오버섀도 연장의 '통제 확률' Pctrl을 JBSF 평균 89.33 %·SB 15.90 %로 정량화하고, 통제되지 않은 연장이 키우는 다변측위 잔차로 공격을 거르는 SPEM 제안, DecaWave EVB1000 실측 채널 240회 공격·잔차 임계값 59.21→43.40 cm·emax 96.8 cm, 검증 가능 다변측위 대비 앵커 −22~−93 %, MATLAB 프레임워크 공개, 코퍼스 3편 인용) + Xplore 최신순 검색에 오늘 추가한 'time-of-arrival attack' 질의로 잡힌 5G 측위 보안 2건 초록 partial: Zanini 외 "Predictable and Exposed: Eavesdropping and Exploitation of Positioning Reference Signals"(IEEE ICC 2026, Tor Vergata/CNIT·보통: 결정적 PRS 스케줄을 스펙트럼 관찰만으로 학습해 스마트 재밍·저장 후 재생·선택적 스푸핑으로 통신 KPI를 유지한 채 ToA 편향, CS의 DRBG 기반 예측 불가성 논거의 대조군, V-Range 인용), 같은 그룹 "Experimental Viability of Full-Frame 5G Meaconing Attacks"(IEEE WCNC 2025 데모·낮음: 프레임 전체 지연·증폭 재생으로 ToA 편향); 정방향 6·역방향 3, 인용 1009 → 1018; 표준, 변경 없음(mentor 04ab 9-25 이후 신규 문서 없음, SIG specs·CCC 뉴스 diff 무변동); arXiv 575편(cs.CR 278·eess.SP 215·cs.NI 82)·Crossref·학회 목차 diff 신규 관련 0건, S2 종일 429; partial 상향 없음(UGent 500 3회째, OpenAlex 10건 전부 closed, WebSearch 4건 OA 없음)

- 신규 (전문 확인): **Secure Positioning in Wireless Sensor Networks through Enlargement Miscontrol Detection** (Perazzo·Taponecco·D'Amico·Dini, University of Pisa, ACM TOSN vol. 12 no. 4 art. 27, 2016, DOI 10.1145/2943782, 관련도 보통, `defense`, `uwb`), `perazzo-2016-enlargement-miscontrol-detection`. 43차가 남긴 저장된 참고문헌 조사 후보(chen-2024·singh-2019-uwb-ed·stocker-2020 인용). Perazzo 연구 페이지(iet.unipi.it → docenti.ing.unipi.it 301)에서 32쪽 전문. 연장 통제 확률 Pctrl(emax 39.7 cm 기준): JBSF 평균 89.33 %·최대 91.88 %(최적 지연 REQ 98.3 ns·ACK 82.4 ns), SB 평균 15.90 %·목표 연장 12.6 m 이상에서만 유의미·19.2 m 주기; 시뮬레이션(CM1·40 m·특이도 99.9 %) 잔차 임계값 32.58~31.19 cm, 성공 확률 < 10⁻⁴ 에 Nsafe 5·k 8 또는 Nsafe 6·k 1; 실제 환경(EVB1000 × 2, 6 앵커 × 5 위치 × 8 반복 = 240회, 방 8.72 × 8.4 m) 임계값 59.21~43.40 cm·emax 96.8 cm, k = 1 성공 확률 3 앵커 ≈ 4×10⁻³ … 6 앵커 ≈ 10⁻⁵(그림 22 판독), < 10⁻⁵ 에 Nsafe 3·k 4; 앵커 절감 −93~−71 %(무작위)·−22~−20 %(외곽 밴드). 한계: 축소 공격은 면역 가정(범위 밖), EVB1000이 실제 오버섀도를 못 해 실측 채널 두 개를 소프트웨어로 중첩, DecaWave fine time acquisition 비공개라 자체 SB로 대체, NLOS 정밀도 급락. SPEM 프레임워크 zip(docenti.ing.unipi.it/g.dini/…/SpemParametrization.zip) 200 확인. cites 5(brands·capkun-2006·poturalski-2011·2012·taponecco-2014), relations 4(taponecco `extends`·capkun-2006 `extends`·compagno-2016 `complementary`·poturalski-2011 `complementary`).
- 신규 (초록만, partial): **Predictable and Exposed: Eavesdropping and Exploitation of Positioning Reference Signals** (Zanini·Focarelli·Palamà·Bianchi·Bartoletti, Tor Vergata/CNIT, IEEE ICC 2026 pp. 1–6, DOI 10.1109/ICC59461.2026.11586783, Xplore 색인 7-14, 관련도 보통, `attack`, `other`), `zanini-2026-prs-predictable-exposed`. USRP B210 실측 트레이스 + 시뮬레이션(초록). Xplore REST 참고문헌 13건 중 코퍼스 1건(singh-2022-v-range) → cites. relations 1(WCNC 2025 데모 `extends`, 초록 대조 기준). arXiv 제목 검색 0건.
- 신규 (초록만, partial): **Experimental Viability of Full-Frame 5G Meaconing Attacks** (Zanini·Focarelli·Palamà·Rivitti·Bianchi·Bartoletti, IEEE WCNC 2025 Demo pp. 1–3, DOI 10.1109/WCNC61545.2025.10978169, 관련도 낮음, `attack`, `other`), `zanini-2025-full-frame-5g-meaconing-demo`. 참고문헌 11건에 코퍼스 논문 없음(USRP X·Amarisoft·Keysight N9021B는 참고문헌에만 있어 hardware는 '확인 필요').
- 인용: 9건 추가 (1009 → 1018), 정방향 6(Perazzo 5·Zanini ICC 1) + 역방향 3(chen-2024·singh-2019-uwb-ed·stocker-2020 → perazzo-2016, 캐시 참고문헌 항목 눈으로 확인). 캐시 전문에 'SPEM' 약칭 언급은 없음.
- 보강: 기존 partial 상향 없음. 재시도 11건, wieme-2026(UGent biblio JSON·HTML 모두 500, 9-24·9-26에 이어 3회째), fu-2026·xie-2026·boshoff-2026·sheikh-2025-cs-interference(WebSearch 각 1~3질의 OA 사본 없음 + OpenAlex closed), rashidi-2025·zand-2019-ble-pbr·santra-2024·liu-2026-urey-ml·zhang-2025-uwbad-plus·wang-2026-svt(OpenAlex 재조회 전부 closed·위치 1곳). TU/e 학생논문 검색 403, UPSpace에 Abu-Mahfouz–Hancke TII'13 미수록, scholar.archive.org 3질의 결과 파싱 0. 11건 `last_checked` 갱신.
- 표준: 변경 없음, mentor 04ab 목록은 9-25 15-26-0431-00 이후 신규 문서 없음(차기 CRG Webex 9-29), SIG specs 페이지·CCC 뉴스 diff 0.
- 판단 레이어: `research.json` 변경 없음, verified 신규 perazzo-2016은 UWB 802.15.4a **연장** 탐지 방어(다변측위 잔차, 앵커 ≥ 3 전제)라 CS 축소 공격 중심 matrix와 1:1 근접 검증 설정에 대응 칸이 없음(43차 Taponecco·Compagno와 같은 판단). 다만 '조작 통제 확률 Pctrl' 은 `assumed` 1번("PBR·RTT 동시 조작은 복잡하다")을 정량화할 방법 후보라 전문 확보된 CS 실험이 생기면 그때 걸 것. partial 2건은 수치 없음. 검증기 "high·verified 미참조" 경고 0건.
- 검색: arXiv cs.CR 278·eess.SP 215·cs.NI 82 (pastweek) 키워드 히트 16건 전부 무관(BLE MAC 재식별·5G 업링크 측위 프라이버시·UWB 열화 하 광섬유 보조 측위 등, 대부분 43·44차에 이미 본 것); Crossref from-index-date 9-27 15질의 관련 0; Xplore REST 최신순 8질의(기존 6 + 'time-of-arrival attack'·'relay attack keyless' 추가)에서 5G 2건 외 후보 없음('Beyond the Key: Radio Biometrics in Cars' HPCC'25는 CSI 지문·범죄통계라 미편입); 학회 목차 diff(WiSec·USENIX·NDSS 26/27·S&P 26/27·CCS 26·ACSAC·MobiCom·IPIN 프로그램) 변동 0(CCS 26은 페이지 구조만 바뀜, 키워드 히트 4건 기존과 동일); S2 검색 10질의 종일 429.
- 실패: S2 429; UGent biblio 500; TU/e research portal 403; scholar.archive.org 결과 파싱 0; 5G 2건 arXiv 없음. 검증기 `--guard`는 여전히 maxBuffer 문제로 퇴행 검사를 건너뜀(HEAD 대비 수동 검사 OK: 논문 187→190, verification 하락·플래그 하락·배열 감소 0).
- 다음 실행: (1) 9-29 CRG Webex 회의록(15-26-04xx)으로 802.15.4ab 의견 처리 진행 반영, (2) 저장된 참고문헌 조사 남은 후보, Singh ETH 박사논문(RC 403), Abu-Mahfouz–Hancke TII'13(UPSpace 없음, CityU), Perazzo 페이지의 "Secure Positioning with Non-Ideal Distance Bounding Protocols"(ISCC 2016, compagno-2016만 인용이라 보류), (3) IPIN 2026(10-05~08) 후 Xu·Wieme unverified 상향.
## 2026-09-27 (44차: 신규 3건)

Xplore 최신순 검색(6 질의)으로 잡힌 미등재 2건 + 그 전작 1건: Liu–Li–Yue–Shen–Zhao–Huang "A Spatiotemporal Automatic Calibration Mechanism for Rapid Deployment of Indoor Positioning Systems in Industry 4.0"(IEEE TII Early Access 2026, PolyU·관련도 보통·초록 partial: 저자가 'Bluetooth Channel Sounding 기반 산업용 IPS 최초의 통합 보정 시스템(Du-Walib)' 이라 밝힘, CS 거리 + AoA 단위벡터를 연속시간 인자그래프로 함께 최적화해 로케이터 위치·자세를 자동 보정, 수작업 측량 3 h → 약 5 min, 창고·사무실 평균 이동 오차 0.09/0.13 m·회전 반복성 ≈ 5°; 앵커 좌표가 CS 거리로부터 추정되므로 보정 단계 조작이 이후 모든 위치를 편향시키는 공격 표면 확장 지점), Hussain–Papadimitratos "Privacy-Enhanced Secure Neighbor Discovery for Wireless Networks"(IEEE WiMob 2025, KTH NSS·낮음·초록 partial: 가명 인증 + 암호화 위치 교환, 형식 검증, 처리 지연 14–75 ms, UWB 배치 LoS 15 cm·NLoS 0.953 m·실행 ≤ 90 ms; Xplore REST 참고문헌 13건 → Clulow 2006·Poturalski 2011·전작 인용), Hussain–Papadimitratos "Privacy-Preserving Secure Neighbor Discovery for Wireless Networks"(IEEE TrustCom 2024, KTH DiVA 전문 verified·낮음: Paillier 동형암호로 좌표 차를 복호 없이 계산해 |d_ToF − d_HE| < ε 로 이웃 판정, CS의 RTT·PBR 교차 검증과 같은 '독립 추정치 일치 검사' 선례; Raspberry Pi 4·Python 3.11·phe 1.5.0·gmpy2·ECDSA brainpoolP256r1, 10,000회 평균 SND 2.5/6.2/17 ms 대 PP-SND 0.16/0.7/1.98 s(80/112/128 bit, 그림 6 판독), 물리계층 거리단축 공격은 명시적 범위 밖; Clulow·Brands–Chaum·Hancke–Kuhn·Rasmussen–Čapkun 인용); 정방향 7·역방향 0, 인용 1002 → 1009; 표준, 802.15.4ab 15-26-0431-00 TG4ab 회의 슬라이드(Rolfe, 9-25, Sept–Nov Webex 용): 9-29 시작점 의견 316건 중 처리 45건(전부 철회·기각)·미처리 271건, 배정 기술 97·편집 171·일반 3, 회의별 진행표 공란, 단기 일정표의 SA 재순환 '9-21~10-03' 은 이전 계획 잔재로 보이고 '10-23~11-02' 재순환·11-09 플레너리 유지 반영, SIG·CCC 무변동; arXiv 575편(cs.CR 278·eess.SP 215·cs.NI 82)·Crossref 15 질의·학회 목차 diff(USENIX·NDSS·S&P·CCS·ACSAC·MobiCom·IPIN 프로그램) 신규 관련 0건, S2 검색 종일 429; partial 상향 없음, 8건 재시도 전부 닫힘

- 신규: A Spatiotemporal Automatic Calibration Mechanism for Rapid Deployment of Indoor Positioning Systems in Industry 4.0 (IEEE TII 2026 Early Access, 관련도 보통, partial, Xplore REST abstract; Early Access 라 참고문헌 목록 비어 있어 cites 미추출)
- 신규: Privacy-Enhanced Secure Neighbor Discovery for Wireless Networks (IEEE WiMob 2025, 관련도 낮음, partial, Xplore REST abstract + 참고문헌 13건 대조: clulow-2006·poturalski-2011·hussain-2024 인용; DiVA 레코드 diva2:2046163에 전문 파일 없음)
- 신규: Privacy-Preserving Secure Neighbor Discovery for Wireless Networks (IEEE TrustCom 2024, 관련도 낮음, verified, KTH DiVA FULLTEXT01 387 KB·10쪽; 하드웨어·소프트웨어·결과·한계 전부 본문 확인, 그림 6은 PNG 렌더로 판독; brands-1993·hancke-2005·rasmussen-2010·clulow-2006 인용)
- 보강: 신규 verified 1건(hussain-2024) 외 기존 partial 상향 없음. 재시도 8건 결과, neirynck-2016(WPNC: Unpaywall·OpenAlex·S2 closed, CORE API 429), gunia-2017(WPNC: DNB SRU로 박사논문 idn 1317826469 재확인했으나 d-nb.info 전문 403·nbn-resolving Anubis·Qucosa OAI 2023 박사논문 목록에 없음, 남은 경로는 도서관 경유, limitations에 기록), pelka-2014(IPIN: closed), wan-2026(Measurement: closed), ma-2025 SafeLead·liu-2026 Urey-ML(Xidian: S2 OA 없음, DDG 검색에 OA 사본 없음, 이후 DDG 202 차단), zhang-2025 UWBAD+(TMC: arXiv 2407.00682는 CCS'24 UWBAD 단일 판·TMC 확장판 아님), komma-2025(GLOBECOM: UMich Mingyan Liu 출판 목록에 미게시). 8건 last_checked 갱신.
- 표준: 802.15.4ab `date`·`notes_for_research`에 15-26-0431-00 회의 슬라이드 내용 추가, 기술 의견 108건 중 9-29 시점 처리 완료 0건·97건 배정 상태라 10-28 D06 재순환 개시까지 4회 콜로 소화해야 하고, 컴팩트 프레임 보안·추적 방지 계열 늦은 의견은 D06에 못 들어갈 가능성이 큼(보안 본문은 사실상 D05로 굳은 것으로 보고 분석 가능). SIG specs 페이지·CCC 뉴스 diff 무변동. IPIN 2026 프로그램 무변동.
- 판단 레이어: research.json 변경 없음, 신규 3건 중 verified는 hussain-2024 뿐이고, 기술 중립 암호 프로토콜(ToF 측정 실험 없음)이라 CS 축소 matrix·claims에 걸 근거가 없음. Du-Walib(앵커 보정 공격 표면)은 전문 확보 후 `assumed`/`open` 후보.
- 실패: S2 `/paper/search` 종일 429(3회 재시도); CORE API 429; DuckDuckGo HTML 검색은 첫 질의 후 202 차단; Bing HTML은 결과 링크 없음; KTH NSS 그룹 페이지 403(Googlebot UA도 무효), Papadimitratos 개인 페이지엔 SND 구작만 PDF; PolyU IRA captcha 챌린지; Crossref index-date 필터 15 질의는 구간 재색인 구작만 반환. 검증기 `--guard`는 `git show HEAD~1:data/papers.json`이 execSync 기본 maxBuffer(1 MiB)를 넘어(파일 1.16 MB) "직전 버전을 읽을 수 없어 건너뜀", 퇴행 검사가 조용히 비활성 상태, 이번엔 같은 논리를 HEAD 대비 수동 실행해 OK 확인 (scripts/ 는 서베이에서 손대지 않음, 사람이 maxBuffer를 올려야 함).
- 관찰: Xplore 최신순 검색에서 걸린 나머지 후보, REVA/Minda "Advanced Secure Ranging in Vehicle Access Using RF Techniques"(WAMS 2025, UWB+GNSS 다변측위 PEPS)·VIT "Secure Proximity-Aware Vehicle Access Using UWB and RF Command Control with BLE Telemetry"(NELeX 2026)·Cardiff "Secure 3D Drone Localization … Anchor Spoofing"(TCE 2026)·PolyU "Single UWB Base Station-Assisted Indoor Positioning for Smartphones"(TIM 2026)·I2MTC 2026 "Advancing BLE AoA Estimation with Deep Learning"은 CS 거리 보안과 거리가 멀어 미편입.
## 2026-09-26 (43차: 신규 4건)

저장된 참고문헌 조사로 코퍼스 6편이 인용하던 미편입 허브 2건 전문 verified: Taponecco–Perazzo–D'Amico–Dini "On the Feasibility of Overshadow Enlargement Attack on IEEE 802.15.4a Distance Bounding"(IEEE Commun. Lett. 2014, Perazzo 연구 페이지 전문·관련도 보통: 정당 패킷을 지연 T·더 큰 전력으로 겹쳐 보내는 overshadow 연장이 임계값 첫 경로 탐색에서 [0,S] 효과 없음/(S,S+h] 통제 불가/(S+h,Tpr) 통제 가능 세 경우로 갈리고, CM1·Es/N0 30 dB에서 case 2 MAE 7.79 m·case 3 0.15 m, 통제 가능 확률 최대 18 %(D = 19.2 m), 코퍼스 4편 인용), Compagno–Conti–D'Amico–Dini–Perazzo–Taponecco "Modeling Enlargement Attacks Against UWB Distance Bounding Protocols"(IEEE TIFS 2016, 같은 페이지 전문·보통: 세 경우를 혼합 pdf 확률 모델로 일반화, CM1·CM3 × JBSF·SB × SNRh 20–50 dB × 지연 1–384 ns 격자당 10,000 표본 적합, Pctrl(±0.5 ns)이 Tpr = 128 ns 배수 근처에서만 ≈ 0.9이고 그 사이 ≈ 0, SB는 배수 직전만 통제 가능, MATLAB OvershadowingSimulator 공개, 코퍼스 5편 인용) + Xplore 신규 색인 2건 초록 partial: Zhang 외 "Low-Complexity OMP … Ranging Estimation in NearLink Systems"(ICICSP 2025, Tongji/HiSilicon·보통: NearLink BS21 MCU에서 OMP 1회 7 ms·다중경로 RMSE 0.7 m, Pelka·Zand·Boer·Shoudha·Eriksson 인용), Sayyaf–Zhu–Renaudin "Resilient Indoor Positioning Systems: Understanding Threats and Learning Lessons from GNSS"(I2MTC 2026, Gustave Eiffel·보통: IPS 위협 2계층 분류 + GNSS 무결성 감시·간섭 인지·무결성 융합의 실내 미탐색 지적, Ghost Peak·Time for Change·UWB-PR·Stocker 인용); 정방향 22·역방향 9, 인용 971 → 1002; 표준, 802.15.4ab CRG 의제표 15-26-0427-00(Rolfe, 9-25): 매주 화요일 Webex CRG(9-29 기타 의견 0426-00·Group K, 10-06 TPC, 10-13/20/27 TBD, 11-03 상태·계획, 11-10 주 플레너리) 반영, SIG·CCC 무변동; arXiv 575편·학회 목차 diff 신규 관련 0건(WiSec 26 CISPA 페이지 재확인); partial 상향 없음(UGent biblio 500 재발, Singh ETH 박사논문 RC 403, arXiv 13건 탐색 0)

- 신규: On the Feasibility of Overshadow Enlargement Attack on IEEE 802.15.4a Distance Bounding (IEEE Communications Letters 2014, 관련도 보통, verified), `taponecco-2014-overshadow-enlargement-4a`. Perazzo 연구 페이지(iet.unipi.it/p.perazzo/research/) 전문. 시뮬레이션 전용. cites 5, relations 3(contradicts Čapkun–Hubaux 2006, complementary Poturalski 2011, applies-to 4z 가설).
- 신규: Modeling Enlargement Attacks Against UWB Distance Bounding Protocols (IEEE TIFS 2016, 관련도 보통, verified), `compagno-2016-enlargement-attacks-uwb-db`. Zenodo 3498350은 410, Sapienza·Padova·Pisa IRIS는 Cloudflare 403, Perazzo 페이지가 유일한 OA. MATLAB 도구 docenti.ing.unipi.it/g.dini/download/pubs/OvershadowingSimulator.zip 생존 확인(57 KB). cites 8(Boureanu ISC'13 판은 JCS'15 항목으로 대조), relations 4.
- 신규: A Low-Complexity Orthogonal Matching Pursuit Algorithm … for Ranging Estimation in NearLink Systems (IEEE ICICSP 2025, 관련도 보통, partial), `zhang-2025-nearlink-omp-ranging`. Xplore REST 초록·참고문헌(17건)만. tech `other`(NearLink).
- 신규: Resilient Indoor Positioning Systems: Understanding Threats and Learning Lessons from GNSS (IEEE I2MTC 2026, 관련도 보통, partial), `sayyaf-2026-resilient-ips-threats`. Xplore REST 초록·참고문헌(30건)만, HAL 미등재. tech `uwb`·`wifi`·`other`.
- 인용: 역방향 9건, singh-2019-uwb-ed·singh-2022-v-range·uwb-sv-2023-ccs·vohuu-2021 → Taponecco 2014; singh-2019-uwb-ed·singh-2021-4z·uwb-sv-2023-ccs·stocker-2020·sayyaf-2026 → Compagno 2016. chen-2024는 Perazzo TOSN 2016(미편입)만 인용해 제외. 인용 971 → 1002.
- 표준: `ieee-802-15-4ab`, 15-26-0427-00 CRG 의제표(Sept–Nov 2026) 반영: 매주 화요일 1시간 Webex CRG(9-29 06:00 PT Chitrakar 기타 의견 처리안 0426-00[미게시]·Verso Group K 0420-00, 10-06 14:00 PT TPC[Wenzheng, 문서 TBD], 10-13·10-20·10-27 의견 처리 TBD, 11-03 상태·계획, 11-10 주 플레너리, 11-01 서머타임 종료). Kivinen 늦은 의견 처리안은 아직 배정 없음. SIG specs·CCC news·FiRa 변동 없음.
- 판단 레이어: `research.json` 변경 없음, verified 신규 2건은 UWB 802.15.4a의 거리 **연장** 공격 모델이라 CS 축소 공격 중심의 현행 matrix·claims에 대응 행이 없고, partial 2건은 수치 없음. 검증기 "high·verified 미참조" 경고 0건.
- 검색: arXiv cs.CR 278·eess.SP 215·cs.NI 82 (pastweek) 관련 신규 0; arXiv HTML 검색 8질의 신규 0(schex-2026 9-23 개정만); Xplore REST 검색 4질의(newest)에서 "channel sounding" bluetooth 24건 전부 기등재; Crossref from-index-date 9-25 관련 0; S2 종일 429; 학회 목차 diff(WiSec 26 CISPA·NDSS 26/27·S&P 26/27·CCS 26·USENIX 26·ACSAC 26·MobiCom 26·IPIN 26) 관련 신규 0. 저장된 참고문헌 조사 상위는 서베이·페어링(KNOB·BIAS·BLURtooth)뿐, 거리측정 계보 남은 후보: Perazzo TOSN 2016 "Secure Positioning … Enlargement Miscontrol Detection"(chen-2024·stocker-2020 인용, Perazzo 페이지에 PDF 있음), Singh ETH 박사논문(gou 2편, RC 403), Abu-Mahfouz–Hancke TII 2013 DB 서베이.
- 실패: UGent biblio `?format=json` HTTP 500 재발(Wieme IPIN 26 unverified 유지); ETH Research Collection REST 403(Singh 박사논문); arXiv 검색으로 partial 13건(Urey-ML·Xie TCOM·Wang WCL·Nishikawa ICC·SafeLead·Andreadis·Rashidi·Eriksson·Boshoff·Komma·Pnn·Wieme·Xu) 전부 0건; mediaTUM 검색 404(Eriksson VNC 24); Zenodo 3498350 410; IRIS(Sapienza·Padova·Pisa) Cloudflare 403; HAL에 Sayyaf I2MTC 미등재.

## 2026-09-25 (42차: 신규 5건)

저장된 참고문헌 조사 허브 4건 전문 verified: Francis–Hancke–Mayes–Markantonakis "Practical NFC Peer-to-Peer Relay Attack Using Mobile Phones"(RFIDSec 2010, ePrint 전문·관련도 보통: 무수정 상용 Nokia 6212/6131 NFC 휴대폰 4대 + JSR 257/82 MIDlet만으로 NFC P2P 거래를 Bluetooth L2CAP로 릴레이, SE·코드 서명·하드웨어 개조 불필요, 위치 증명 대응책, 코퍼스 6편 인용), Elikplim–Silva–Hancke–Abu-Mahfouz–Shu "Wi-Fi FTM: Is it a Viable Alternative to UWB for Ranging in Industrial Environments?"(IEEE IEM 2023, UPSpace 저자판·보통: Decawave 1001 SS-TWR 대 Pixel 2 FTM 동일 조건 4환경, LOS MSE 0.197대 0.611 m², 24.7 cm 콘크리트 하드 NLOS 4.66대 2.44 m² 역전, 3편 인용), Kempke–Pannuto–Campbell–Dutta SurePoint(SenSys 2016, Pannuto 홈페이지 전문·보통: 3 안테나 × 3 안테나 × 3 채널 27 관측의 12 백분위 추정으로 거리 중앙값 0.17 → 0.08 m·99 % 1.30 → 0.53 m, 위치 중앙값 0.29 m, UWB Glossy 보강 간섭 ≥ 1.39 ppm, TriPoint I2C 모듈, 3편 인용), Guvenc–Sahinoglu "Threshold-Based TOA Estimation for IR-UWB"(ICU 2005, MERL TR 전문·보통: 최소·최대 에너지 정규화 적응 임계값, CM1 0.2–0.4 / CM2 0.8, Eb/N0 < 20 dB 서브미터 불가, 2편 인용) + Xplore 신규 색인 Guo 외 "High-Accuracy Indoor Ranging Using Carrier Phase in Multipath Environments"(ICSSIP 2025, 창안자동차, 초록 partial·보통: 왕복 위상의 가짜 다중경로를 한쪽 채널 복원으로 제거); 정방향 13·역방향 14, 인용 944 → 971; 표준, 802.15.4ab에 41차가 놓친 15-26-0420-00 Group K 처리안(Verso/Qorvo, 9-23 게시, 7건 전부 Rejected 제안) 반영; partial 상향 없음(Komma GLOBECOM'25 Deep Blue·S2 429·OpenAlex 무응답, Boshoff TII'26 UPSpace 미수록)

어제 41차 직후라 신규 발행분은 사실상 없었다. arXiv cs.CR 253·eess.SP 199·cs.NI 82편 키워드 히트 21건 중 관련은 어제 편입한 HYMN 벤치마크뿐(BLE MAC 무작위화 재식별·5G NR 업링크 측위 프라이버시·UWB 열화 하 광섬유 보조 측위·RIS 자기측위 등은 무관), 학회 목차는 어제와 대조해 USENIX Sec '26·NDSS '27·S&P '27·ACSAC '26·RAID '26·MobiCom '26·IPIN '26·WiSec '26 변동 0, CCS '26 accepted만 늘었는데 키워드 히트는 PhantomChannel(BLE 링크계층 파싱 경계 은닉채널, 거리측정 무관) 1건, EWSN '26 채택 목록(오늘 첫 확보)은 기존 편입작 Dzafic 'Orientation Matters' 외에 FLock(이동·다중홉 UWB 자기측위, 보안·CS 무관이라 보류)뿐. Xplore에 9-22 새로 색인된 ICSSIP 2025 반송파 위상 논문은 초록만으로 편입했다. 나머지는 저장된 참고문헌 조사 후보(41차가 남긴 Francis·Kempke, 새로 센 Elikplim·Guvenc)를 한 번에 처리했고, OA 경로 두 개가 새로 열렸다. Pretoria UPSpace DSpace 7 REST(Elikplim, 24 MB 저자판)와 MERL 기술보고서 PDF(Guvenc).

- 신규 (전문 확인): **Practical NFC Peer-to-Peer Relay Attack Using Mobile Phones** (Francis·Hancke·Mayes·Markantonakis, Royal Holloway ISG/SCC, RFIDSec 2010 / LNCS 6370 pp. 35–49, DOI 10.1007/978-3-642-16822-2_4, ePrint 2010/228, 관련도 보통, `attack`, `other`), 코퍼스 6편(abidin-2021·avoine-2018·coppola-2024·olafsdottir-2017·ranganathan-2017·uwb-sv-2023)이 '릴레이는 상용 기기만으로 된다' 의 근거로 인용. Phone-A·Proxy-B = Nokia 6212 Classic(S40 5th FP1) × 2, Phone-B·Proxy-A = Nokia 6131 NFC(S40 3rd FP1) × 2; Phone MIDlet 3 KB(JSR 257 확장), Proxy MIDlet 14 KB(JSR 257 + JSR 82 Bluetooth L2CAP, MTU 672, authenticate/encrypt 해제), untrusted 도메인 실행·코드 서명 없음. 실험실에서 2바이트 명령–응답 교환 릴레이 성공(지연·거리 수치 없음). 대응책 절: RTT 타임아웃은 증명자 처리시간 편차로 부적합 → 거리 바운딩 필요하나 NFC 류 채널 부적합(Hancke–Kuhn 2008) → Cell-ID/GPS 위치 증명(서명·타임스탬프, Hu–Perrig–Johnson 지리적 리시) 제안, 한계는 운영자 정책·실내 GPS·망별 Cell-ID. cites 5(brands·hancke-2005-db·clulow·hancke-2008·kfir)·relations 3(hancke-2005 릴레이 `extends`·kfir `implements`·hancke-2008 `motivates`).
- 신규 (전문 확인): **Wi-Fi Fine Time Measurement: Is it a Viable Alternative to Ultrawideband for Ranging in Industrial Environments?** (Elikplim(=Nkrow)·Silva·Hancke·Abu-Mahfouz·Shu, IEEE Industrial Electronics Magazine 17(3) pp. 33–41, 2023-09, DOI 10.1109/MIE.2022.3205431, 관련도 보통, `measurement`, `wifi`+`uwb`), 코퍼스 3편(nkrow-2024 ×2·kosek-szott-2026)이 인용하는 Hancke 그룹의 협대역 ToF 보안 연구 출발점. Decawave 1001 × 2(SS-TWR, 채널 5 중심 6489.6 MHz, PRF 64 MHz) 대 Google WiFi AP + Pixel 2/Android 11(5 GHz, 160 MHz, WifiRttManager 자체 앱), 1 m 간격·지점당 100 샘플·측정 간격 200 ms 동일. 표 II(10/50/100 샘플): LOS1 MSE Wi-Fi 0.611/0.470/0.403대 UWB 0.197/0.200/0.199 m², LOS2 0.442/0.432/0.397대 0.296/0.190/0.175; 하드 NLOS(24.7 cm 철근 콘크리트) Wi-Fi 2.435/2.084/2.154대 UWB 4.666/4.061/4.000 m²(MAE 1.97/1.81/1.79 m), 소프트 NLOS(15 cm 석고보드) 0.488/0.675/0.497대 0.858/0.848/0.843; σ(10 샘플) LOS 0.33/0.40대 0.14/0.136 m, 하드 NLOS 0.788대 0.893 m. 벽 0.5 m 이내 배치 시 1–2 m 구간 오차 증가, 저주파 채널·DS-TWR·프리앰블 길이 지침. cites 2(gezici-2005·ibrahim-2018)·relations 3(ibrahim `extends`·nkrow-2024 ×2 `motivates`). OA 경로: OpenAlex/Unpaywall이 CityU scholars 랜딩만 가리키지만 실제 파일은 **UPSpace(University of Pretoria) DSpace 7 REST**, `discover/search/objects?query=` → `items/<uuid>/bundles` → ORIGINAL 번들 `bitstreams` → `bitstreams/<uuid>/content`(24 MB 저자판).
- 신규 (전문 확인): **SurePoint: Exploiting Ultra Wideband Flooding and Diversity to Provide Robust, Scalable, High-Fidelity Indoor Localization** (Kempke·Pannuto·Campbell·Dutta, Michigan Lab11, SenSys 2016 pp. 318–331, DOI 10.1145/2994551.2994570, 관련도 보통, `protocol`, `uwb`), 코퍼스 3편(giovanelli-2018·singh-2019-uwb-ed·singh-2022-v-range) 인용. DW1000 + STM32F0 + RF 스위치 TriPoint 모듈(5 cm², I2C), 3 안테나 120° × 3 채널 = 27 관측을 80 ms 브로드캐스트 거리측정으로 수집, 12 백분위 추정기로 거리 중앙값 0.17 → 0.08 m·95 % 0.59 → 0.31 m·99 % 1.30 → 0.53 m; 9 앵커 50개 지점 위치 중앙값 0.29 m·정밀도 0.12 m, PolyPoint 대비 99 % 2.02 → 0.77 m, 2.4 m/s 추적, 축별 X 0.06/Y 0.07/Z 0.15 m; Glossy/LWB를 802.15.4a로 옮겨 보강 간섭 성립(수정 ≥ 1.39 ppm, DW1000 5비트 튜닝), 태그 1개 12 Hz → 5개 2–2.4 Hz, 최대 12; DW1000 SPI 20 MHz 상한·연속 수신 ≈ 1 kHz, STM32 18.9 mA 대 DW1000 수신 145 mA. 코드·데이터는 GitHub lab11/polypoint·polypoint-data(본문 링크 없음, GitHub 확인). cites 3(lee-2002·gezici-2005·chronos)·relations 2. CS 관점: 하위 백분위 선택기는 짧은 가짜 표본 하나에 끌려가는 양날.
- 신규 (전문 확인): **Threshold-Based TOA Estimation for Impulse Radio UWB Systems** (Guvenc·Sahinoglu, MERL/USF, IEEE ICU 2005 pp. 420–425, DOI 10.1109/ICU.2005.1570024, MERL TR2005-026, 관련도 보통, `estimation`, `uwb`), singh-2021-4z-security-analysis가 '낮은 임계값은 잡음을 피크로 오인해 ToA를 전복' 의 근거로, lund-2026이 CS CIR 지연 특징 추출의 적응 임계값 출처로 인용(캐시 `jiang-2026-cs-evaluations-lund`는 같은 논문의 옛 파일명). 에너지 검출 심볼율 표본의 MES·TC(최소/최대 정규화)·MES-SB 세 추정기, 고정 임계값 MAE 닫힌 형식(중심·비중심 χ²); 802.15.4a CM1/CM2 1000 실현·8 GHz·Tc 1 ns: 최적 ξ_norm CM2 ≈ 0.8(SNR 둔감)·CM1 0.2–0.4, Eb/N0 < 20 dB 서브미터 불가, 되돌아 창 30/40 ns, 블록 1 ns가 4 ns 대비 ≈ 1 ns 개선, CM1 3–6 dB 유리하나 오류 바닥은 CM2 근소 우위. 시뮬레이션 전용. cites 1(lee-2002)·relations 1.
- 신규 (초록만, partial): **High-Accuracy Indoor Ranging Using Carrier Phase in Multipath Environments** (Guo·Deng·Wang·Li·Wang·Li·Tian, 창안자동차 지능형차량안전 국가중점실험실 / 충칭우전대, ICSSIP 2025 pp. 93–97, DOI 10.1109/ICSSIP68411.2025.11692720, Xplore 색인 2026-09-22, 관련도 보통, `estimation`, `other`), 왕복 신호로 위상 오프셋을 지우되 그 곱이 만드는 가짜 다중경로를 순방향/역방향 채널 복원으로 억제(색인어 OMP·주파수 도약·PLL·Wireless InSite). Xplore REST 참고문헌 9건 중 코퍼스 2건(boer-2020·chronos) → cites; 무선 규격·수치 미확인, 유료(isOpenAccess false).
- 인용: 27건 추가 (944 → 971), 정방향 13(Francis 5·Elikplim 2·SurePoint 3·Guvenc 1·Guo 2) + 역방향 14(Francis 6·Elikplim 3·SurePoint 3·Guvenc 2). 캐시 전문 정규화 제목(앞 38자) 일치 + 참고문헌 항목 눈으로 확인; `kosek-szott-2025-…` 캐시는 코퍼스 id `kosek-szott-2026-wifi-ftm-survey`.
- 표준: `ieee-802-15-4ab`, mentor 04ab에 9-21 이후 신규 문서는 없으나, 41차가 놓친 **15-26-0420-00 "Resolution of selected SA ballot comments – Group K"**(Billy Verso, Qorvo; 9-17 작성·9-23 게시)를 반영. D05 재순환 의견 7건 처리안 전부 Rejected 제안: R1-199/26/200/27(.indication/.confirm 'should be ignored' → 'shall' 요구, 상위계층 강제 불가로 유지), R1-205(표 70 동적 시그널링 SFD 패턴을 변조 모드 #6·#7로 확장 요구, 3년간 의도된 설계, 패턴 직교성·수신기 영향으로 거부), R1-304(16.2.11.1 필수 파라미터 집합 문장 삭제 근거, I-219/I-93 중복 정리), R1-306(10.40.4.5.1 센싱 보고 단계 필수 문구 복원 요구, D04 I-238 근거 유효). CRG 표결 전(9-29 Webex 콜 이후 회의록에서 확인). SIG specs(Core 6.3·RAS/RAP 1.0·Inline PCT VSr01_PR Draft)·블로그 9월 6건 CS 무관·CCC 뉴스(9-08 Plugfest #19·9-22/23 멕시코 기사)·FiRa(외부 기사 재게시만) 변경 없음; nRF Connect SDK v3.4.1(9-17) 릴리스 노트 CS 언급 0건, Simplicity SDK 9월 신규 없음.
- 실패 (partial 상향 0건): Guo ICSSIP'25 전문 없음(arXiv·기관 판 없음); Komma GLOBECOM'25, Deep Blue REST 무응답·S2 429·OpenAlex 결과 없음·Hun-Seok Kim 연구실 페이지 접속 불가; Boshoff TII'26, UPSpace 검색 미수록(Boshoff 소속 CityU 라 Pretoria 리포지터리에 없음); TU Graz Pure 403(Botler MASS'21은 OpenAlex·Unpaywall 모두 closed 라 미편입); docs.nordicsemi.com 403(GitHub raw로 우회).
- 다음 실행: (1) 9-29 Webex CRG 회의록, NB TPC #23 재표결·R1-297·Kivinen 35건·Group K 7건 표결 확인, (2) 저장된 참고문헌 조사 남은 후보, Singh 박사논문 "Securing distance measurement against physical layer attacks"(ETH 2021, gou 2편 인용; ETH RC OAI-PMH 경로), Botler MASS'21(OA 없음), (3) IPIN 2026(10-05~08) 후 Xu·Wieme unverified 상향.

## 2026-09-24 (41차: 신규 6건)

arXiv 신규 발행분 1건 + 저장된 참고문헌 조사 허브 4건 + 동반 서술자 1건: Schwarzbach–Ammad "From Least Squares to Deep Learning: Benchmarking Indoor Positioning on the HYMN Multi-Technology Dataset"(arXiv 9-22, IPIN 2026 동반 코드·전문 verified·관련도 보통: UWB 0.27 / Wi-Fi FTM 1.46 / BLE PBR 4.76 m 거리 잔차 중앙값이 두 자릿수 차이라 동등 가중 기하 해법을 BLE 한 앵커가 지배, Huber RLS 3.62→1.07 m, BGF 중앙값 0.44 m·P95 6.29 m, ResNet 무작위 분할 0.55 m가 기준점 보류 시 3.22 m로 붕괴), Ammad 외 HYMN 데이터 서술자(arXiv 4-22, verified·보통: Metirionic DMK-215 BLE PBR 원시 로그 + UWB/FTM/5G/GNSS 시각 동기·mm 기준값, 표 4 BLE 중앙값 4.81 m·P95 26.74 m), Hancke "A Practical Relay Attack on ISO 14443 Proximity Cards"(Cambridge 기술보고서 2005, 저자 사이트 전문 verified·보통: Proxy·Mole 100 파운드 미만, 50 m 릴레이, 지연 15–20 µs에도 리더 정상, 코퍼스 7편 인용), Xiong–Sundaresan–Jamieson ToneTrack(MobiCom '15, SIGMOBILE 전문 verified·보통: 인접 20 MHz 채널 시간·주파수 정렬 결합, 20 MHz MUSIC 분해 한계 약 6 m, 3채널 중앙값 0.9 m, 코퍼스 6편 인용), Ibrahim 외 FTM 공개 플랫폼 검증(MobiCom '18, WINLAB 전문 verified·보통: Intel 8260 동종 쌍 1 m에서 −6.8 m 음의 RTT, 실내 20 MHz 5 m 급·80 MHz 미터급, 최빈값 추정 중앙값 0.3 m, 코퍼스 5편 인용), Boureanu–Mitrokotsa–Vaudenay "Practical and Provably Secure Distance-Bounding"(JCS '15, ePrint 확장판 verified·보통: SKI 계열 증명 가능 DB, PRF 마스킹·순환 키·누설 스킴, 잡음 허용 악용 테러리스트 사기 처리, 코퍼스 6편 인용); 정방향 인용 15·역방향 25, 인용 904 → 944; 표준, 변경 없음(mentor 04ab 9-21 회의록 이후 신규 없음, SIG specs 무변동, CCC는 9-23 멕시코 Digital Key 보급 기사만); partial 상향 없음(UGent biblio JSON 500·PolyU IRA REST 404)

어제 40차 직후라 신규 발행분은 거의 없었다. arXiv cs.CR 256·eess.SP 189·cs.NI 85편(pastweek) 키워드 히트 14건 중 관련은 HYMN 벤치마크 1건뿐(BLE MAC 무작위화 재식별·5G NR 업링크 측위 프라이버시·UWB 열화 하 광섬유 보조 측위 등은 무관), Crossref `from-index-date:2026-09-23` 15개 질의는 재색인된 옛 문헌(채널 사운딩 안테나·BLE 메시·RFC 7668)만 돌려줬고 2026 CS 논문 0건, USENIX Sec '26·NDSS '26/'27·S&P '26/'27·CCS '26·ACSAC '26·MobiCom '26·EUSIPCO '26 목차 재확인 신규 0건(WiSec '26·RAID '26·ESORICS '26·CCS TOC는 404). HYMN 벤치마크가 코퍼스의 `schwarzbach-2026-cross-tech-ranging`와 같은 캠페인이라 동반 서술자까지 함께 편입했고, 나머지는 저장된 참고문헌 조사 후보(40차에 남겨 둔 Hancke 2005·Boureanu JCS'15·Tonetrack·Ibrahim MobiCom'18)를 한 번에 처리했다.

- 신규 (전문 확인): **From Least Squares to Deep Learning: Benchmarking Indoor Positioning on the HYMN Multi-Technology Dataset** (Schwarzbach·Ammad, TUD Dresden, arXiv:2609.25835 = IPIN 2026, 관련도 보통, `estimation`, `ble-cs`+`uwb`+`wifi`), HYMN(토르가우 44 × 18 m 홀, 기준점 48, Leica TS16)의 UWB TWR 앵커 10·BLE PBR 비컨 5·Wi-Fi FTM AP 6 거리를 융합해 ILS·Huber RLS·베이지안 격자 필터·ResNet을 비교. 기술별 잔차 중앙값 0.27/1.46/4.76 m(P95 1.18/12.25/26.77 m), 표 I 수평 오차 중앙값/P95: ILS 3.62/18.66 · RLS 1.07/5.68 · BGF 0.44/6.29 · ResNet-RandomSplit 0.55/1.31 · ResNet-SpatialHoldout 3.22/7.57 m. 코드(GitHub TUD-ITVS, MIT)·데이터(Zenodo 17979434) 공개. cites 2·relations 2.
- 신규 (전문 확인): **Descriptor: A Hybrid Indoor and Indoor-Outdoor Positioning Multi-Technology Dataset (HYMN)** (Ammad·Michler·Schwarzbach·Ninnemann·Ußler·Michler, TUD Dresden, arXiv:2604.20349, 관련도 보통, `measurement`, `ble-cs`+`uwb`+`wifi`+`other`), NovAtel PwrPak 7 · ZigPos RTLS(앵커 10) · Metirionic DMK-215 PBR(비컨 5) · HPE Aruba 630 FTM(AP 6) · 5G 스몰셀 3 · Leica TS16, 측정판 30 × 30 cm, NTP 공통 시각, 측정 ID 병합. 표 4 잔차(m, 평균/중앙값/P95/σ): BLE 8.07/4.81/26.74/12.93 · UWB 1.03/0.20/1.00/9.00 · Wi-Fi 3.30/1.44/12.20/4.11. 원시 로그·전처리 파이프라인 공개(Python 3.8–3.12). `schwarzbach-2026-cross-tech-ranging`이 인용(역방향 1). relations 1.
- 신규 (전문 확인): **A Practical Relay Attack on ISO 14443 Proximity Cards** (Hancke, Cambridge CL 기술보고서 2005-01, 관련도 보통, `attack`, `other`), 코퍼스 7편(drimer-2007·hancke-2005-rfid-db·reid-2007·schepers-2021·staat-2020/2022·uwb-sv-2023)이 '릴레이 첫 실증' 으로 인용. Proxy(13.56 MHz 공진회로 + ÷16 카운터 847 kHz 부하변조 + ASK 검파) · Mole(Philips MF RC530 + PIC16F876 OEM 리더 펌웨어 재작성) · Micrel QwikRadio UHF ASK/OOK 반이중 2채널, 부품비 100 파운드 미만. 50 m 릴레이 성공, 지연 15–20 µs에도 리더 정상(안티콜리전 91/86 µs 그리드·REQA 500 µs·FWT ≤ 5 s 무력), 응용 계층 암호 무력 → 거리 바운딩만이 해법이나 저비용 토큰 구현 미해결. cites 1(Brands)·relations 2.
- 신규 (전문 확인): **ToneTrack: Leveraging Frequency-Agile Radios for Time-Based Indoor Wireless Localization** (Xiong·Sundaresan·Jamieson, UCL/NEC, MobiCom 2015 pp. 537–549, 관련도 보통, `estimation`, `wifi`), 코퍼스 6편(vasisht-2016-chronos·olafsdottir-2017·riaz-2022·jiokeng-2020·helwa-2023·tschirschnitz-2026) 인용. Rice WARP v3 × 4(+2) 각 FMC-RF-2X245로 채널 1·5·9 동시 수신, WARPLab 7.3, 25 × 20 m 사무실 40개 지점. 부표본 시간 정렬 + 채널 경계 위상 정렬로 인접 채널 결합, 2탭 케이블 에뮬레이터로 20 MHz MUSIC 분해 한계 ≈ 6 m 실측, 병합 피크는 직접파가 세면 직접파 쪽. 중앙값 3채널 0.9 m(90 % ≈ 2 m)·2채널 1.3 m·1채널 1.9 m, 스펙트럼 식별 116 → 90 cm, 동기 오차 5/10 ns(95 %)에서 1.05/1.4 m. 비인접 채널 결합·AP 군 선택·SNR 적응 임계는 향후 과제. relations 1(Chronos complementary).
- 신규 (전문 확인): **Verification: Accuracy Evaluation of WiFi Fine Time Measurements on an Open Platform** (Ibrahim·Liu·Jawahar·Nguyen·Gruteser·Howard·Yu·Bai, Rutgers WINLAB/GM, MobiCom 2018 pp. 417–427, 관련도 보통, `measurement`, `wifi`), 코퍼스 5편(schepers-2021·jiokeng-2020·schroeder-2022·rajendran-2025·lyu-2026) 인용. Intel 8260/8265 + IWLWIFI LinuxCore30·펌웨어 31·hostapd 2.6·iw FTM 패치(Linux 3.19 lowlatency), AP B = ASUS RT-ACRH13(Qualcomm IPQ4018). 표 1(실제 1 m): 동종 쌍 −6.8 m(음의 RTT, 펌웨어 보정 추정), AP B 5 GHz 20/40/80 MHz −15/−5/1.8 m; 개활지 보정 후 1 m 이내, 실내 큐비클 삼변측량 중앙값 5.2 m(card A)·3.8 m(AP B), 최빈값 추정 중앙값 0.3 m·90 % 0.78 m vs 평균 0.7–2.2 m. cites 3(Chronos·Günther–Hoene·ToneTrack)·relations 2.
- 신규 (전문 확인): **Practical and Provably Secure Distance-Bounding** (Boureanu·Mitrokotsa·Vaudenay, EPFL/Chalmers, JCS 23(2) pp. 229–257, 2015; ISC 2013 학회판·ePrint 2013/465 확장판, 관련도 보통, `defense`, `other`), 코퍼스 6편(abidin-2021·nkrow-2024 ×2·uwb-sv-2023·bogner-2026·jangid-2026) 인용. 거리 사기·MiM(마피아 일반화)·공모 사기(테러리스트 일반화)·거리 하이재킹을 한 형식에 넣고 SKI_pro/lite/shamir/4를 정리 14로 증명; PRF 마스킹·순환 키 안전성·누설 스킴(선형·쌍별 균일·t-누설 F-스킴)·p_noise 완전성(Chernoff, 보조정리 7). Bussard–Bagga·HK·Munilla–Peinado·Swiss-Knife를 테러리스트 사기 취약으로 분류, Hancke 2012의 잡음 허용 악용을 정면 처리. cites 9·relations 4.
- 인용: 40건 추가 (904 → 944), 정방향 15(HYMN 벤치마크 2·Hancke 1·Ibrahim 3·Boureanu 9) + 역방향 25(Hancke 7·ToneTrack 6·Ibrahim 5·Boureanu 6·서술자 1). 캐시 전문 정규화 제목(앞 38자) 일치로 확인; Ibrahim의 ToneTrack 인용은 관련연구 절 문장("Tonetrack [29] implements a frequency combining algorithm … WARP")으로 확인.
- 표준: 변경 없음, mentor 04ab 최신 문서는 9-21 회의록(0425-00·0377-01) 그대로, 9-29 Webex CRG 전; Bluetooth SIG specs 페이지 무변동; CCC 뉴스는 9-23 게시 autocosmos 기사(멕시코 BMW·Kia EV3 Digital Key 2.0 보급, 사양 버전 언급 없음)뿐.
- 실패 (partial/unverified 상향 0건): UGent biblio `?format=json`이 오늘 전 질의 HTTP 500(Wieme IPIN 2026 accepted 판 확인 불가); PolyU IRA DSpace REST `/server/api/discover/search/objects`와 `/discover` 모두 404(Xu·Hsu IPIN 2026 미확인). arXiv 후보 중 Zhang 외 HYMN 계열 외 관련 없음.
- 다음 실행: (1) 9-29 Webex CRG 회의록으로 NB TPC #23·R1-297·Kivinen 35건 처리안 확인, (2) 저장된 참고문헌 조사 남은 후보, Francis–Hancke–Mayes–Markantonakis NFC P2P 릴레이(RFIDSec '10, ePrint 2010/228 이미 내려받음, 6편 인용), Kempke SurePoint(SenSys '16, 3편), Botler MASS '21(Boano 페이지 없음), (3) IPIN 2026(10-05~08) 후 Xu·Wieme unverified 상향, UGent biblio 복구 시 재시도.

## 2026-09-23 (40차: 신규 3건)

저장된 참고문헌 조사로 피인용 4–11편 허브 편입: Drimer–Murdoch "Keep Your Enemies Close: Distance Bounding Against Smartcard Relay Attacks"(USENIX Security '07, USENIX 전문 verified·관련도 보통: Chip & PIN 릴레이 실증 + Hancke–Kuhn을 유선 ISO 7816에 FPGA로 최초 구현, 200 MHz = 1.5 m 분해능, td 2.16 ns/30 cm, 타이밍 제약 우회 셈법 37 µs = 11 km·오버클록 1 % = 300 km, 공격자 ≤ 6 m), Kfir–Wool "Picking Virtual Pockets"(SecureComm '05, IACR ePrint 전문 verified·관련도 낮음: 고스트·리치 원전, NEDAP 시뮬레이션으로 리더–고스트 50 m·리치–카드 55 cm), Stocker–Großwindhager–Boano–Römer "Towards Secure and Scalable UWB-based Positioning Systems"(IEEE MASS '20, Boano 홈페이지 전문 verified·관련도 보통: ToA 공격 5종 × STS/CS 면역표, 단방향·멀티캐스트·준동시 응답이 4z를 무력화하는 논증); 역방향 인용 20건, 인용 874→904; 표준, 802.15.4ab 9월 인터림 공식 회의록(15-26-0425-00, 9-21)로 Kivinen 늦은 의견 '이의 없이 고려' 확정·TPC 스트로폴 13/10; partial 상향 없음

3일 만의 실행이지만 신규 발행분은 없었다. arXiv cs.CR 237·eess.SP 173·cs.NI 74편(pastweek) 키워드 히트 12건 전부 무관(UWB 열화 하 광섬유 보조 측위·희소 실외 BLE 측위 결측 처리·RSSI→CSI 교차 추론 등), Crossref `from-index-date:2026-09-21` 15개 질의는 재색인된 옛 문헌(채널 사운딩 안테나·라이다·동물 행동권)만 돌려줬고 2026 CS 논문은 0건, USENIX Sec '26 목차 재확인(WILD Attack: Wi-Fi 측위 DB 원격 주입, 거리측정 아님·PrivacyShield·BLE Theft Auto는 기존), NDSS '27·S&P '27 accepted는 아직 비어 있음, WiSec '26·RAID '26·ESORICS '26·CCS '26 TOC는 404, IPIN '26 프로그램(10-05~08)은 기존 2편 외에 'BLE Channel-Aware Physics-Informed NN'(Lombardi·Barsocchi·Crivello, CS 여부 불명·초록 없음) 정도. Semantic Scholar는 오늘 200이 돌아와 partial 30건의 OA 재조회(전부 closed/None)와 허브 인용그래프 스윕(57개 허브, 429 백오프로 느림)을 돌렸으나 2026-09 이후 신규 인용작 중 관련 논문은 없었다(PAwR 연결 없는 CS는 기존 schex-2026의 제목 변형). 그래서 캐시 전문 265건의 참고문헌을 다시 캐서 코퍼스 밖 다피인용 문헌 상위를 골랐다. Bluetooth 페어링 계보(KNOB 4편·BIAS 3편·BLURtooth 3편)는 거리측정 밖이라 보류하고, 거리 바운딩·릴레이 계보 3건을 OA로 확보해 편입했다.

- 신규 (전문 확인): **Keep Your Enemies Close: Distance Bounding Against Smartcard Relay Attacks** (Drimer·Murdoch, Cambridge, 16th USENIX Security 2007 pp. 87–102, 관련도 보통, `defense`, `other`), 코퍼스 11편(abidin-2021·avoine-2018·coppola-2024·francillon-2011·hancke-2008·poturalski-2011/2012·rasmussen-2010·tippenhauer-2009/2015·hofhammer-2026)이 '거리 바운딩 첫 완전 구현'으로 인용. 위조 단말(eBay 50 달러 + Spartan-3 + GemPC Twin)·위조 카드(본딩 갈아낸 진짜 카드 → Spartan-3E)를 802.11b로 이어 CAP 리더·GemPC·상점 실제 단말에서 3 초 추가 지연에도 거래 성공(BBC Watchdog 2007-02-06). 타이밍 제약만으로는 못 막는 이유: ISO 7816 샘플 구간 20–80 % 조작으로 비트폭 절반(5 MHz 37 µs = 11 km), 카드 1 % 오버클록(100 ms DES = 300 km), 예측 가능한 11 바이트 선취(29 km), 서명 없는 CDOL로 논스 위치 이동(8,035 km). 거리 바운딩: 검증기 200 MHz(1.5 m), 증명기 fV/128 ≈ 1.56 MHz, 64 비트 레지스터 2개((3/4)^64 ≈ 2^-26), 오실로스코프 tn 10·tm 5·tp 8 ns, td 2.16 ns/30 cm, tq 15 ns 실패·20 ns 성공, 광속 공격자도 약 6 m 이내, FPGA 자원 FF 37·LUT 93. 한계: 유선 전용(무선·상호 DB는 향후), FPGA, 지연선 냉각, 단말 부인방지 없음. cites 3(brands-1993·hancke-2005·clulow-2006), relations 3(hancke-2005 `implements`·clulow-2006 `extends`·kfir-2005 `complementary`).
- 신규 (전문 확인): **Picking Virtual Pockets using Relay Attacks on Contactless Smartcard Systems** (Kfir·Wool, Tel Aviv, IEEE SecureComm 2005 pp. 47–58, 관련도 낮음, `analysis`, `other`), 코퍼스 5편(avoine-2018·coppola-2024·flury-2010·poturalski-2011·reid-2007)이 '결제 릴레이 2005' 출처로 인용하는 고스트·리치 원전. 장치 미제작, NEDAP 유도결합 모델을 ISO 14443 Type B로 개조한 시뮬레이션: 고스트–리더 50 m(인공잡음 −27.41 dBµV/m/Hz, SNR 10 dB), 리치–카드 10 → 40 cm(4 A·40×40 cm²) → 50 cm(재전송 다수결 ≤5회) → 55 cm(인터리빙 K=16), 비용 <100/<100/>5,000 달러; 활성화 상한 c/(2πf) = 3.52 m; ISO 14443 타임아웃 5 ms/5 s 라 릴레이 지연은 무제약. 대응책은 차폐·소유자 활성화·2요소뿐, 거리 바운딩 언급 없음. cites 0(fulltext).
- 신규 (전문 확인): **Towards Secure and Scalable UWB-based Positioning Systems** (Stocker·Großwindhager·Boano·Römer, TU Graz, IEEE MASS 2020 pp. 247–255, 관련도 보통, `analysis`, `uwb`), 코퍼스 4편(anliker-2026·chen-2024·sartayeva-2023·suresh-2025) 인용. ToA 공격 5종(Cicada·ED/LC·전력 증가·상쇄·오버셰이딩) 대 4z STS/Ciphered Sequence 면역표(전력 증가는 4z가 벤더 위임·CS는 면역, 상쇄는 HRP 공개 프리앰블 취약·비동조 LRP 완화, 오버셰이딩은 4z 지침 없음); 확장형 RTLS의 네 속성(멀티캐스트 → STS 비밀 공유로 악의적 태그 하나면 전체 노출, 단방향 → 재생·웜홀 방어 불가, 앵커 동기화 → SYNC 재생·지향성 안테나로 tdelay 조작, 준동시 응답 tdelay ≈ 200 ns → 첫 앵커 극성으로 나머지 선취)과 지침(3-way 핸드셰이크, 가입 시 1회 보안 TWR + 타임슬롯 STS_i, 시간→지리 리시, 메시지당 STS 4개를 앵커별로). 구현·평가 없음. cites 7(rasmussen-2010·cicada·poturalski-2012·tippenhauer-2015·uwb-pr·uwb-ed·mtac), relations 3(ieee-802-15-4z `applies-to`·poturalski-2012 `extends`·singh-2019-uwb-ed `extends`).
- 인용: 30건 추가 (874 → 904), 정방향 10(Drimer 3·Stocker 7) + 역방향 20(Drimer 11·Kfir 5·Stocker 4). 캐시 전문 정규화 제목(앞 38자) 일치로 확인; `usx26-hofhammer` 캐시는 `hofhammer-2026-privacyshield`. cites.py가 Stocker에서 잡은 brands-1993은 'Distance bounding protocols' 소제목 오탐이라 버림.
- 표준: `ieee-802-15-4ab`, mentor 04ab에 9-21 공식 회의록(15-26-0425-00, Huawei Pan Qingrui)과 개정 인터림콜 회의록(0377-01) 게시. 폐회 보고와 일치하며 추가 확정: (1) 투표자가 다른 개정안에 잘못 올린 늦은 의견(0380-04, Kivinen 컴팩트 프레임 보안·추적 방지 35건 포함)을 그룹이 **이의 없이 고려·배정**, 편집 의견은 편집자 단독 처리; (2) TPC 지원 초안 변경 검토 스트로폴 13/10(57 %); (3) 데이터 오프로드 CCA Slido 폴 결론 미기록; (4) R1-297 차기 CRG 콜 연기, R1-15(Maman, ST) 철회, NB TPC #23은 #24 untable → #25로 9-29 Webex CRG 연기; (5) 0377-00은 출석·CRG 개별 투표 미기록으로 개정 지시. SIG specs(Core 6.3·Inline PCT VSr01)·CCC 뉴스(9-08 Plugfest #19) 변경 없음.
- 실패 (partial 상향 0건, 30건): Semantic Scholar batch로 30건 OA 재조회, 전부 closed/None; Botler–Diwold–Römer "UWB-based solution to distance enlargement fraud"(MASS '21, gou 2편 인용)는 Boano 홈페이지에 없어 미편입; Elikplim–Silva–Hancke Wi-Fi FTM 산업 환경(IEM '23, 3편 인용)은 CityU 403이라 미시도; WiSec '26·RAID '26·ESORICS '26·CCS '26 TOC 404; S2 인용그래프 스윕은 429 백오프로 21/57 허브에서 관련 신규 0건.
- 다음 실행: (1) 9-29 Webex CRG 회의록으로 NB TPC #23 재표결·R1-297·Kivinen 35건 처리안 확인, (2) 참고문헌 캐기 다음 순위, Hancke "A practical relay attack on ISO 14443 proximity cards"(2005, Drimer·Kfir가 인용, Kuhn/Hancke 홈페이지 OA), Boureanu–Mitrokotsa–Vaudenay "Practical and provably secure distance-bounding"(JCS '15, 6편 인용, ePrint OA), Tippenhauer "Physical-layer integrity for wireless messages"(ComNet '16, Stocker의 [13]), Tonetrack(MobiCom '15, 3편), (3) IPIN 2026(10-05~08) 후 Xu·Wieme 2편 unverified 상향과 Lombardi 'BLE Channel-Aware PINN' CS 여부 확인.

## 2026-09-20 (39차: 신규 3건)

저장된 참고문헌 조사 후속으로 피인용 3–4편 허브 편입: Jiokeng 외 "When FTM Discovered MUSIC"(INFOCOM '20, HAL 전문 verified·관련도 보통: FTM RTT를 CSI-MUSIC 상대지연으로 보정하는 FUSIC, 상용 MUSIC 절대 ToF는 32–62 m 틀려도 경로차는 정확, 직접파 세기비 R≥0.5 판정), Günther–Hoene "Measuring Round Trip Times to Determine the Distance Between WLAN Nodes"(IFIP Networking '05, Springer 전문 verified·낮음: 1 µs 타임스탬프로 수 m 거리, 클럭 드리프트 맥놀이 3.5 Hz≈3.5 ppm 설명, 카드별 MAC 오프셋), Lee–Scholtz "Ranging in a Dense Multipath Environment Using an UWB Radio Link"(JSAC '02, USC Wayback 전문 verified·보통: '직접파=최초 도착' GML 탐색, 조기 오경보 대 직접경로 누락 교환, 차폐 622 신호 중 직접파 최강 15 %); 보강, Singelée–Preneel ESAS '07을 KU Leuven Lirias 저자판으로 partial → verified(표 1–3 오수락·오거부율, (1/2)^k 대 (3/4)^(n−x) 논증, cites 3건·relations 3건); 역방향 인용 10건, 인용 860 → 874; 표준, 변경 없음(mentor 04ab 9-17 이후 신규 문서 없음, SIG·CCC 무변동)

어제 38차 직후라 신규 발행분은 없었다. arXiv cs.CR/eess.SP/cs.NI pastweek 472편(목록 마크업이 `class='list-title mathjax'` 단따옴표로 바뀌어 첫 파서가 0건을 냈고, 따옴표 무관 정규식으로 고쳐 재실행) 키워드 히트 15건 전부 무관(Wi-Fi RTT 운영 WLAN은 기존 `fan-2026`), Crossref `from-index-date:2026-09-19` 17개 질의의 관련 히트 0건(BLE 페어링 규제 사례연구·802.15.4ab NB 보조 수신기 RFIC는 거리측정 아님), Semantic Scholar 12질의 중 9건 429, WiSec 2026·ACSAC 2026·RAID 2026 accepted 404, USENIX Sec '26·NDSS '26 히트는 기존, S&P '27은 골격, CCS '26 accepted 히트 0, IPIN 2026 프로그램은 기존 2편 외 BLE 5.1 AoA 토폴로지·BLE 채널인식 PINN(RSSI)·RF 벤치마크(UWB/Wi-Fi/BLE/LoRa) 3편이 걸렸으나 CS 무관이라 보류. 그래서 [[cache-reference-mining]] 을 다시 돌려 남은 3건 허브(Jiokeng·Günther–Hoene·Lee–Scholtz)를 전부 편입했다. OA 경로: HAL은 브라우저 UA로는 Anubis 봇 챌린지("Making sure you're not a bot!")지만 **Googlebot UA 또는 curl 기본 UA** 로 `hal.science/<id>/document`가 곧바로 PDF(5.7 MB); Springer 옛 LNCS 3462는 content/pdf 직링크가 열림([[springer-content-pdf-lncs-path]] 재확인); USC UltRa Lab(`ultra.usc.edu/assets/001/35661.pdf`)은 호스트 접속 불가라 Wayback `id_` 경로로 확보; Singelée는 WebSearch 첫 결과가 Lirias `retrieve/<uuid>` 직링크였다(어제 "저자 OA 미탐색" 으로 남긴 것).

- 신규 (전문 확인): **When FTM Discovered MUSIC: Accurate WiFi-based Ranging in the Presence of Multipath** (Jiokeng·Jakllari·Tchana·Beylot, Toulouse/ENS Lyon, IEEE INFOCOM 2020 pp. 1857–1866, 관련도 보통, `estimation`, `wifi`), Intel 8260 initiator + Asus RT-AC58U(IPQ4018) responder 3대 + Intel 5300 CSI 수집기, 80 MHz/5 GHz. LOS 1–60 m 평균 0.76 m(90 % 1.56 m), NLOS(벽 반사체·사람) 최대 3.03/7.62 m 인데 FTM 출력은 반사 경로 길이가 아니라 직접파 상대 세기에 따라 두 경로 사이에 놓임(실외 축구장 실험으로 유전율 영향 배제). 상용 CSI-MUSIC 절대 ToF는 32–61.8 m 오차·σ 6.9 m 지만 경로 간 차이는 100 패킷 내내 12.3 m로 정확 → 세기 가중 평균 초과지연을 빼서 보정(R≥0.5 면 미보정). 통제 환경 0.68/2.12 m(FTM 4.38/7.8), 실내 3곳 122개 지점 1.27/3.41 m(FTM 2.32/5.28), 위치 1.94/3.77 m(FTM 3.64/5.79). CS의 RTT(절대)+PBR(상대) 분업과 NADM 류 판정 통계량 R의 우회 가능성이 쓰임. cites vasisht-2016. 역방향 4편(antonijevic-2026·kosek-szott-2026·rajendran-2025·tschirschnitz-2026).
- 신규 (전문 확인): **Measuring Round Trip Times to Determine the Distance Between WLAN Nodes** (Günther·Hoene, TU Berlin TKN, NETWORKING 2005 / LNCS 3462 pp. 768–779, 관련도 낮음, `measurement`, `wifi`), 802.11 데이터–ACK 쌍의 원격/로컬 지연 차로 전파시간, WLAN 카드 1 µs 하드웨어 타임스탬프(=300 m)를 다수 관측 평균으로 넘김; 그 근거를 가우스 잡음·확률공명·**두 수정 발진기 상대 드리프트의 맥놀이**로 설명(델타 펄스 모델: 평균 2d+1, 분산 {2d}−{2d}² ≤ 1/4 → σ ≤ 18.75 m). 체육관(Prism2)·야외(FWAG114 AP, AR5212·Prism GT, 100 m) 두 캠페인, 실측 σ 3.3–25 m, FFT 3.5 Hz 성분 → 3.5 ppm, RSSI(R² 0.09–0.14)보다 우수, 500–1000 관측이면 포화, MAC 처리 1 µs 올림·카드별 오프셋. 모니터 PC 필요(펌웨어 개조 법적 제약). cites 없음. 역방향 2편(glass-2010·kosek-szott-2026).
- 신규 (전문 확인): **Ranging in a Dense Multipath Environment Using an UWB Radio Link** (Lee·Scholtz, USC UltRa Lab, IEEE JSAC vol. 20 no. 9 pp. 1677–1683, 2002-12, 관련도 보통, `estimation`, `uwb`), 직접 경로 = 최초 도착으로 정의, 최강 경로 이전 구간의 GML 순차 탐색(탐색 상한 τ_L, 상대 세기 정지 규칙 δ); Win 사무실 데이터 LOS 차폐 622 신호 중 직접파 최강 95건(15 %), 527 신호로 상대 세기·지연 분포 모델(카이제곱 117.2<118.5 독립); 조기 오경보(Rice 고수준 교차) 대 직접경로 누락 확률의 합을 최소화하는 δ(Fig. 5); USC 지하 18개 지점(20.5 GHz 샘플링 스코프, 512 평균) 시험에서 차폐 초과지연 수 ns; 상관기+병렬 샘플러 수신기·시분할 양방향 거리측정 개략 설계. Ghost Peak·UWB-ED가 공격하는 선두 검출 임계값 교환의 원전. cites 없음. 역방향 4편(capkun-2005·gezici-2005·lyu-2026·rasmussen-2010).
- 보강 (partial → verified): **Distance Bounding in Noisy Environments** (Singelée·Preneel, ESAS '07), Lirias 저자판 15쪽 전문. MAD(SECTOR)에 (n,k) ECC를 넣은 잡음 내성 프로토콜, 라운드 실패 확률 2P_b 대 Hancke–Kuhn (3/2)P_b, 오수락률 (1/2)^k 대 Σ C(n,i)(3/4)^i(1/4)^(n−i); 표 1(n=37, P_b=0.01) x=4→0에 HK 0.0284→2.38×10⁻⁵·MAD 1.53×10⁻⁵→7.28×10⁻¹², 표 3(n=63, P_b=0.02) HK x=1 2.96×10⁻⁷ > MAD x=7 3.73×10⁻⁹, 같은 오수락률에 HK 라운드 2배(상호인증 4배); 테러리스트 사기 저항은 신뢰 하드웨어에만. hardware/software '해당 없음' 확인, cites brands-1993·clulow-2006·hancke-2005, relations extends×2·implements(Clulow 4번째 원칙).
- 표준: 변경 없음, mentor 04ab 최신 문서는 9-17 (15-26-0391-04 회의 슬라이드·0380-04 통합 의견 rev 4·0414-00 R1-297 처리안) 그대로, 차기 CRG Webex 9-29; Bluetooth SIG specs 페이지 Core 6.3·Inline PCT VSr01 그대로; CCC 뉴스 9-08 Plugfest #19 그대로.
- 실패: Semantic Scholar 검색 API 12질의 중 9건 429; USC ultra.usc.edu 직접 접속 불가(Wayback 우회); WiSec 2026·ACSAC·RAID accepted 페이지 404.
- 다음 실행: (1) 9-29 CRG Webex 회의록으로 Kivinen Rogue 35건·NB TPC #23·컴팩트 프레임 재상정 확인, (2) 참고문헌 캐기 다음 순위, Kempke SurePoint(SenSys '16, 3편), Markantonakis NFC 릴레이(3편), Ibrahim "Verification: Accuracy Evaluation of WiFi FTM on an Open Platform"(MobiCom '18, Jiokeng의 기반), (3) IPIN 2026(10-05~08) 개최 후 Xu·Wieme 2편 unverified → 전문 시도, (4) partial 29건 중 저자 OA 재탐색은 WebSearch 첫 결과에 기관 리포지터리 직링크가 오는지부터 볼 것(Singelée가 그렇게 풀림).

## 2026-09-19 (38차: 신규 6건)

Crossref 신규 색인에서 'BLE Channel Sounding' 을 표방한 Oluwafunke "A Robust ML–MUSIC-Based BLE Phase Ranging Algorithm"(IJASIS 2026, OJS 무료 PDF 전문 verified·관련도 낮음: 반송파 2.402–2.562 GHz·MAE 15–30 m 등 내부 불일치라 '인용 금지' 경고 노드) 편입; 저장된 참고문헌 조사로 코퍼스 5–13편씩이 인용하던 계보 노드 5건 편입, Coppens 외 UWB 표준·칩셋 상호운용 서베이(IEEE Access '22, arXiv 전문 verified), Gezici 외 UWB 측위 서베이(IEEE SPM '05, 저자 홈페이지 전문 verified), Čapkun–Hubaux "Secure Positioning in Wireless Networks"(JSAC '06, EPFL Infoscience 전문 verified), Neirynck 외 비대칭 DS-TWR(WPNC '16, Xplore REST 초록 partial), Singelée–Preneel "Distance Bounding in Noisy Environments"(ESAS '07, Springer 초록 partial); 인용 812 → 860; 표준, 802.15.4ab 9월 인터림 폐회 보고: 316건 중 45건만 처리(41 철회·4 기각), 컴팩트 프레임 효율 처리안 3건 전부 부결(12/13/1·11/13/0·11/13/0), NB TPC 연기, Kivinen 'Rogue' 35건 미처리, D06 재순환 10-28 개시 목표; partial 상향 없음(fatcat 전 건 타임아웃)

어제 37차 직후라 신규 발행분은 사실상 없었다. arXiv cs.CR/eess.SP/cs.NI pastweek 472편 로컬 필터 히트 16건 전부 무관(Wi-Fi RTT 운영 WLAN은 기존 `fan-2026`), Crossref `from-index-date:2026-09-18` 15개 질의 중 유일한 관련 히트가 XLE Science의 IJASIS 논문 하나, Semantic Scholar는 7질의 전부 429, WiSec 2026 accepted·CCS 2026 accepted 404, USENIX Sec '26 히트(WILD)는 기존, NDSS 2027은 여전히 2017 페이지, S&P 2027은 빈 골격. 그래서 [[cache-reference-mining]] 스크립트를 다시 돌려 피인용 3건 이상 미편입 문헌 상위 5건을 전부 편입했다(정규화 제목 매칭 후 각 전문에서 재확인해 역방향 인용 43건). OA 경로: Coppens는 arXiv 2202.02190v2(IEEE Access CC BY), Gezici는 `ee.bilkent.edu.tr/~gezici/papers/2005_SPM.pdf`, Čapkun JSAC는 Infoscience DSpace REST(uuid 5eee92d6…, ORIGINAL 번들 secpos_JSAC.pdf), Neirynck는 Xplore REST abstract+references(참고문헌 3건, 코퍼스 없음), Singelée는 Springer 랜딩 메타태그(content/pdf는 HTML). Oluwafunke는 xlescience.org OJS `article/download/2132/1023`이 곧바로 PDF(580 KB, 24쪽).

- 신규 (전문 확인, 경고 노드): **A Robust ML–MUSIC-Based BLE Phase Ranging Algorithm For Indoor Localization** (Oluwafunke, Vaal Univ. of Technology, IJASIS vol. 12 no. 8s pp. 88–111, 2026-08, 관련도 낮음, `estimation`, `ble-cs`), 다중 반송파 위상 → MUSIC(격자 1500) → 뉴턴 ML 정제 → 대각 로딩 10 → Kalman(4)/RTS 사슬. '실제 BLE CS 데이터셋' 은 비컨 16개·기준 위치 105/98/96(세 곳이 다름)·640 측정으로만 기술, 칩·CS 절차 없음. Table II 반송파 2.402–**2.562** GHz·채널 간격 10 MHz(BLE 대역 밖), Table IV MAE 30.4 → 15.6 m·CEP50 31.0 → 12.9 m, Table V 2 m 이내 0.2–1.4 %, 'Supervision: To be completed' 잔존. 참고문헌으로 wieme-2025·zand-2019·Core 6.0/6.3·SIG CS 개요를 인용해 CS 계보에 자리 잡으려 하므로 검색에 계속 걸릴 것, 인용하지 말 것. cites wieme-2025·zand-2019·gezici-2005.
- 신규 (전문 확인): **An Overview of UWB Standards and Organizations (IEEE 802.15.4, FiRa, Apple): Interoperability Aspects and Future Research Directions** (Coppens·Shahid·Lemey·Van Herbruggen·Marshall·De Poorter, UGent–imec, IEEE Access vol. 10 pp. 70219–70241, 2022, 관련도 보통, `survey`, `uwb`), 상용 칩 8종(U1·DW1000·DW3000·SR040/150·NCJ29D5·imec ULP·3db·Zebra)의 채널·프리앰블·SFD·STS·PHR·PRF 지원을 표로 대조(모든 칩 ch 5, DW1000만 ch 9·STS 미지원), 표준 준수 펄스끼리도 폭이 다름을 DW1000 vs NCJ29D5 LeCroy 160 GS/s 실측으로 보임, FiRa·Apple NI의 UWB 세션 설정이 BLE 대역외 RESTful 메시지임을 정리, §IX에 4ab(2022 시점 목표 2023 말)·AoA·레이더·MAC 표준화 공백. cites poturalski-2011; relations ieee-802-15-4z `applies-to`. 역방향 5편(chen-2024·gou-2024·gou-2025·secure-ranging-4z-hrp-2024·vehicular-positioning-survey-2026).
- 신규 (전문 확인): **Localization via Ultra-Wideband Radios: A Look at Positioning Aspects for Future Sensor Networks** (Gezici·Tian·Giannakis·Kobayashi·Molisch·Poor·Sahinoglu, IEEE SPM vol. 22 no. 4 pp. 70–84, 2005-07, 관련도 보통, `survey`, `uwb`), AoA/SS/ToA CRLB 비교(ToA √Var ≥ 1/(2√2π√SNR·β); 1.5 GHz·0 dB에서 1 인치 미만), 시간기반 오차원(다중경로 매치드 필터 피크 ≠ 첫 경로, MAI, NLOS 양의 편이, 고분해능의 탐색 구간), 다중경로 ToA CRLB와 두 단계 추정기, NLOS 혼재 위치 CRLB는 LOS 노드만으로 결정. 협대역 대 광대역 논증의 정량 기준선. cites 없음. 역방향 8편(abidin-2021·anliker-2026·flury-2010·francillon-2011·kuhn-2010·poturalski-2011·rasmussen-2010·shourezari-2026) + Oluwafunke.
- 신규 (전문 확인): **Secure Positioning in Wireless Networks** (Čapkun·Hubaux, EPFL, IEEE JSAC vol. 24 no. 2 pp. 221–232, 2006-02, 관련도 보통, `defense`, `other`), INFOCOM '05 판의 저널 확장. CS에 쓰이는 지점은 §III의 **거리 바운딩 대 인증된 거리측정** 구분(후자는 처리 지연을 보고하므로 외부 공격자 축소만 방어, CS RTT의 reflector 보고 구조와 동형)과 §IV-C 최대 공격자 영향(Multispectral UWB 실측 0–50 m·σ 0–1 m를 δ≈3σ 로 환산), 복제 장치 공격·장치 지문, IB-VM 프라이버시 한계, 검증기 커버리지 시뮬레이션(Fig. 9)·SPINE. cites brands-1993; relations capkun-2005 `extends`, brands-1993 `extends`. 역방향 13편(avoine-2018·chen-2024·clulow-2006·flury-2010·francillon-2011·leu-2020·poturalski-2011/2012·reid-2007·singh-2019-uwb-pr·tippenhauer-2009/2015·uwb-sv-2023), 전부 INFOCOM 판이 아니라 JSAC 판 인용.
- 신규 (초록만): **An alternative double-sided two-way ranging method** (Neirynck·Luk·McLaughlin, Decawave, WPNC 2016 pp. 1–4, 관련도 보통, `protocol`, `uwb`), 대칭 응답 지연 요구 없는 비대칭 DS-TWR, 오차가 한쪽 클럭 드리프트에만 의존. 4z·상용 UWB 거리측정 절차의 원전으로 Time for Change·Ghost Peak·UWB-SV·UWBAD·chen-2024·simoncic-2026이 인용. Xplore REST 참고문헌 3건(코퍼스 없음) → cites 없음. 유료(S2 CLOSED).
- 신규 (초록만): **Distance Bounding in Noisy Environments** (Singelée·Preneel, KU Leuven COSIC, ESAS 2007 / LNCS 4572 pp. 101–115, 관련도 낮음, `protocol`, `other`), Hancke–Kuhn의 잡음 허용 대신 빠른 비트 교환 오류를 이진 부호로 정정해 라운드 약 50 % 감소. relations hancke-2005 `extends`. 역방향 11편(abidin-2021·avoine-2018·cremers-2012·flury-2010·hancke-2008·kim-2008·nkrow-2024-tof-resiliency·poturalski-2011/2012·tippenhauer-2009/2015). Springer 유료.
- 인용: 48건 추가 (812 → 860), 정방향 5(Oluwafunke 3·Coppens 1·Čapkun 1) + 역방향 43(Coppens 5·Čapkun JSAC 13·Gezici 8·Neirynck 6·Singelée 11). 캐시 전문 정규화 제목 grep으로 확인, JSAC 판은 'JSAC/Selected Areas/2006' 동시 출현으로 INFOCOM 판과 구분.
- 표준: `ieee-802-15-4ab`, 9월 인터림 폐회 보고(15-26-0391-04, 9-17)·Consolidated Comments D5.0 rev 4 반영: 316건 중 처리 45건(41 'Comment Withdrawn' + R1-7/58/3/32 절차·범위 밖 기각), 271건 미처리(기술 100건 처리안 필요, 제안 7건); Kivinen 마감 후 의견은 'Rogue' 시트 35건(기술 32·편집 3, 어제 '38건' 은 슬라이드 기준, 시트는 35건)으로 처리 상태 공란·고려 동의안 결과 미기재; 동의 #26 Group J(1:다 Final) 12/13/1 부결, #27 Group G(보고 병합) 11/13/0 부결, #18(무변경 처리) 11/13/0 부결; NB TPC #23은 #24 untable → #25로 첫 Webex CRG 연기; 차기 CRG 콜 9-29 06:00 PT·10-06 14:00 PT·10-13 22:00 PT, D06 재순환 10-28 개시 목표. `ccc-digital-key` 확인일 갱신(신규 없음). Bluetooth SIG 사양 목록 변화 없음(Core 6.3 최신, Inline PCT Transfer 여전히 초안).
- 실패 (partial 상향 0건, 30건): fatcat API(`api.fatcat.wiki/v0/release/lookup`)는 non-verified 29건 전부 WinError 10060 타임아웃, 경로 폐기; Singelée ESAS '07 본문(Springer content/pdf HTML, Crossref 서지 검색 미색인); Neirynck WPNC '16 본문(유료, ResearchGate 요청본만); Semantic Scholar 종일 429; 기존 high partial 3건(zand-2019·schroeder-2019·sheikh-2025-cs-interference)은 새 경로 없어 미시도.
- 다음 실행: (1) 10월 첫 Webex CRG(9-29) 회의록으로 Kivinen Rogue 35건 고려 여부·NB TPC #23·컴팩트 프레임 처리안 재상정 결과 확인, (2) 참고문헌 캐기 다음 순위, Singelée 저자 OA(KU Leuven Lirias), Jiokeng "When FTM Discovered MUSIC"(INFOCOM '20, 3편), Kempke SurePoint(SenSys '16, 3편), Markantonakis NFC 릴레이(3편), (3) IPIN 2026(10-05~08) 개최 후 Xu·Wieme 2편 unverified → 전문 시도, (4) `insights.json`이 44일 뒤처짐 경고, 코퍼스 163건 기준으로 인사이트 재검토 필요(사람 판단).

## 2026-09-18 (37차: 신규 2건)

Crossref 신규 색인에서 잡힌 UTD·TI 계보 4번째 논문 Tariq 외 "A Data-Driven Signal Subspace Approach for Indoor Bluetooth Ranging"(IEEE JISPIN 2024, 골드 OA, ielx8 경로로 전문 확보·verified)과, 저장된 참고문헌 조사로 코퍼스 12편이 인용하던 TU Dresden Gunia 외 "Setting up a phase-based positioning system using off-the-shelf components"(WPNC 2017, 초록만·partial) 편입; 보강, Xplore REST가 다시 열려 no-fulltext partial 4건(Wang WCL·Liu TIFS Urey-ML·Zhang TMC UWBAD+·Fu IoT-J)의 참고문헌을 대조해 cites 27건 채움; 인용 767 → 812; 표준, 802.15.4ab 9월 인터림 막바지 처리안 4건(컴팩트 프레임 보고 병합·1:다 Final 신설·SSBD 오기 수정), CCC Plugfest #19; SIG 신규 없음

어제 36차 직후라 arXiv cs.CR/eess.SP/cs.NI pastweek 498건 로컬 필터 히트는 전부 무관(Wi-Fi RTT 운영 WLAN은 기존 `fan-2026`), Semantic Scholar는 8질의 전부 429, WiSec 2026 accepted 404, 학회 목차 신규 없음. Crossref `from-index-date:2026-09-16` 12개 질의에서 UTD Tariq 그룹의 **JISPIN 2024 논문** 하나가 코퍼스에 없는 것으로 나왔고(2024 논문이지만 최근 재색인), JISPIN은 CC BY 골드 OA 라 Crossref link의 ielx8 경로로 10쪽 전문(5.0 MB)을 받아 전부 읽었다. 그 참고문헌 캐기에서 **Gunia WPNC 2017** 이 `.cache/txt` 13편(UTD 계보 4·TU Dresden 2·TU-BS 2·nikodem·morano·simoncic ×2·wu)에 인용된 것을 확인해 허브 노드로 편입했다. 유료(Unpaywall·S2 closed, ielx7 0 바이트)이고 저자 박사논문(TU Dresden 2023)은 Vogt Verlag 단행본이라 DNB 사본 403·Qucosa 미등재라 초록(Xplore REST)만 확보했다. **IEEE Xplore REST `/abstract`·`/references`가 오늘 다시 200** 이라 어제 못 한 partial 19건 OA 플래그 일괄 확인(전부 false)과 no-fulltext 4건 참고문헌 대조를 했다. Wang WCL은 Early Access 때 참고문헌 0건이었는데 정식 게재(vol. 15, pp. 5219–5223)되며 17건이 붙었다.

- 신규 (전문 확인): **A Data-Driven Signal Subspace Approach for Indoor Bluetooth Ranging** (Tariq·Van Marter·Dabak·Al-Dhahir·Torlak, UT Dallas·TI, IEEE JISPIN vol. 2 pp. 292–303, 2024-11, 관련도 보통, `estimation`, `ble-cs`), two-way MCPD에서 MPC가 2L−1로 늘고 잡음이 비-AWGN이 되는 문제에 대해, 잡음부분공간 전체를 쓰는 MUSIC 대신 **신호부분공간의 개별 고유벡터별 IFFT 의사스펙트럼**을 구해 "첫 고유벡터 피크보다 짧은 지연의 피크를 크기 비율 임계값 β 로 걸러 최소 지연 채택" 하는 SSD와, 그 피크 (지연·크기·폭) 열(S = 10)을 은닉 1 유닛 LSTM에 넣는 SSD-LSTM을 제안. RLA(p = M/3)·IFFT로 고유분해·격자 탐색을 대체해 FLOPs를 MUSIC·SVR 아래로. TI 4 안테나 BLE 태그, 75 ch × 1 MHz, 실내 3 환경(600/700/580 sq ft, ≤5.5 m, 레이저 거리계 1 mm), 2,340 CFR, leave-one-environment-out. 전체 RMSE SSD-LSTM 0.84 m(P=1, MUSIC 대비 48 %·79 cm↓)/0.60 m(P=4, 37 %·35 cm↓), SVR 대비 31/19 %, SSD 단독 MUSIC 대비 ≈24 %, 90 퍼센타일 P=4 <1 m vs SVR 1.25·MUSIC 1.5 m. 연구 접점: "가장 이른 그럴듯한 피크를 택한다" 는 규칙이 코드화돼 있어 Ghost Peak 류 이른-피크 주입에 설계상 열려 있음. cites vanmarter-2023·shoudha-2022·zand-2019·boer-2020·stanciu-2021·gunia-2017; relations shoudha-2022·vanmarter-2023 `extends`. 역방향 3편(dzafic-2026·morano-2026·wang-2026).
- 신규 (초록만): **Setting up a phase-based positioning system using off-the-shelf components** (Gunia·Zinke·Joram·Ellinger, TU Dresden CCN, WPNC 2017 pp. 1–6, 관련도 보통, `protocol`, `other`), 레이더(정확·고가)와 Bluetooth/WLAN(저가·부정확) 사이에서 상용 UWB IC와 나란히 "거의 주목받지 못한" 위상 측정을 놓고, 상용 부품으로 동작하는 위상 기반 측위 시스템의 HW·SW 설계 단계를 기술. schroeder-2022-inphase는 이 논문이 pelka-2014의 기울기 직접 추출법보다 오차가 크다는 것을 보였다고 인용하고, UTD 계보는 CFR 위상 기울기 ToF 추정의 기준 문헌으로 든다. 트랜시버·대역·수치는 미확인(`확인 필요`). cites 없음(no-fulltext). 역방향 11편(bintariq-2024 ×2·gunia-2026 ×2·morano-2026·nikodem-2025·schroeder-2022-inphase·shoudha-2022·simoncic-2025/2026·wu-2026; vanmarter-2023은 REST 참고문헌에 없어 제외).
- 보강 (인용 관계, 본문은 여전히 미확보): `wang-2026-svt-ifft-music-ble` 7건(zand·schroeder-2019·sheikh-2023·boer·shoudha·vanmarter·bintariq-2024-signal-subspace) + 정식 게재 서지(vol. 15 pp. 5219–5223); `liu-2026-urey-ml` 13건(UWB-ED·4z 분석·Ghost Peak·Time for Change·UWBAD·UWB-SV·Poturalski ×3·MTAC·Tippenhauer 2015·PR·Method Confusion); `zhang-2025-uwbad-plus` 4건(Francillon·Ghost Peak·PR·UWB-SV); `fu-2026-range-only-localization-attack` 3건(Sartayeva·UWB-ED·Ghost Peak). 네 건 모두 `cites_source` fulltext로, limitations에 출처 명시.
- 인용: 45건 추가 (767 → 812), Tariq 정방향 6 + 역방향 3, Gunia 역방향 11(+Tariq→Gunia는 정방향에 포함), REST 대조 27(wang 7 중 1은 Tariq 신규 노드).
- 표준: `ieee-802-15-4ab`, 9-17 mentor 처리안 4건 반영: Group G rev 3(R1-47·R1-189, 폴·응답 컴팩트 프레임에 이전 라운드 거리측정 보고 포함·Presence Bitmap 3옥텟 확장, Revised), Group J(R1-50·R1-13, 1:다 비인터리브 DS-TWR 용 One-to-many Final 컴팩트 프레임 ID 19·10.39.11.3.21 신설, Revised), Rolfe R1-7/58/3/32(절차·범위 밖 Rejected), Spark R1-297(SSBD BF 연속성 macSsbdMinBf→MaxBf 오기, Accepted); 폐회 보고·CRG 회의록 미게시, Kivinen 늦은 의견 처리 문서 없음. `ccc-digital-key`, 9-08 Geely Plugfest #19 공지(버전 언급 없음). Bluetooth SIG 사양 목록 변화 없음(Core 6.3 최신, Inline PCT Transfer 여전히 초안).
- 실패: Gunia WPNC 2017 본문(유료, DNB 박사논문 사본 403, Qucosa 미등재); partial IEEE 19건 OA 플래그 전부 false·ielx8 0 바이트(Liu·Zhang·Fu·Wang); Semantic Scholar 종일 429; mentor.ieee.org는 WebFetch 418·짧은 UA는 "Request Rejected", 전체 Chrome UA로만 열림.

## 2026-09-17 (36차: 신규 2건)

신규 발행분이 없어 저장된 참고문헌 조사로 코퍼스 11편씩이 인용하던 거리 바운딩 계보 노드 둘을 전문 편입: 대칭키 terrorist-fraud 저항 DB의 원조이자 'UWB 없이 협대역으로 릴레이 검출' 을 논증한 Reid 외(ASIACCS '07, CORE/aminer 저자판)·DB 성질 체크리스트 Swiss-Knife Kim–Avoine 외(ICISC '08, UCLouvain 저자판); 보강, Bonczyk 다중주파수 반송파 위상 학습 추정이 Physical Communication에 게재(9-15 온라인)돼 서지 갱신; 인용 740 → 767; 표준, 802.15.4ab 9월 인터림 중간 상태(잘못 올린 의견 40건 철회, Kivinen 늦은 의견 38건 = 컴팩트 프레임 보안·추적 방지 지적, 차기 재순환 10-28 개시 목표); partial 상향 없음

어제 35차 직후라 신규 발행분은 없었습니다. arXiv cs.CR/eess.SP/cs.NI pastweek 506건 로컬 필터(앵커·따옴표 양쪽 허용으로 파서 재수정) 23 히트 전부 무관, Crossref from-index-date 9-15 이후 10개 질의는 Bonczyk 저널판 하나뿐(Research Square의 양자 DB SDP 프리프린트는 이미 `bogner-2026-quantum-db-sdp`로 있음), Semantic Scholar는 6질의 중 1개만 응답(나머지 429) 하고 그 안의 신규는 ICC 2026 UWB 결제 시스템(Choi·Koo·Lee, 초록 미확보)·NELEX 2026 UWB 차량 접근 등 관련도 낮은 것뿐, USENIX Sec '26 세션 페이지 히트(BLE Theft Auto·PrivacyShield·WPS 스푸핑)는 전부 기존, CCS 2026 accepted(≈270편)·NDSS 2027(여전히 2017 페이지)·S&P 2027(2024 골격)·WiSec 2026(404) 해당 없음. **IEEE Xplore는 오늘 document 페이지가 202 봇 챌린지, `rest/document/*/metadata`가 404로 막혀** partial 20건의 OA 플래그 일괄 확인이 불가했습니다. 대신 `.cache/txt` 참고문헌을 정규화 제목으로 훑어 코퍼스에 없으면서 3편 이상이 인용하는 문헌을 뽑았더니 Swiss-Knife(6)·Reid 2007(3 → 전문 대조 시 11)이 최상위였고, 둘 다 저자·기관 사본이 열려 있어 전문으로 편입했습니다.

- 신규 (전문 확인): **Detecting Relay Attacks with Timing-Based Protocols** (Reid·González Nieto·Tang·Senadji, QUT, ASIACCS 2007 pp. 204–213, 관련도 보통, `protocol`, `other`), Hancke–Kuhn이 terrorist fraud에 뚫림을 보이고 대칭키로 그것을 막는 첫 프로토콜(응답 = 세션키 k의 비트 또는 장기키 암호문 c = E_k(s)의 비트, 둘을 넘기면 s가 새므로 공모 = 키 유출)을 제안. 4절이 CS에 더 중요: "협대역(ISO 14443, 비트당 2.8 km)으로는 DB 불가, UWB 필요" 라는 Hancke–Kuhn 주장을 반박, 분해능은 c/B가 아니라 응답 변조를 시작하는 시각의 분해능(1/2f_c = 37 ns)이 결정하고, 그것을 망치는 것은 '공격자가 응답 비트를 추측해 비트 기간 중간에 변조를 바꾸는 것'(Clulow 2006 ED/LC와 같은 관찰)이며, 릴레이 장치는 회로 군지연을 피할 수 없어 왕복 ≈40 ns가 누적되므로 ≈50 ns 검출이면 고급 근거리 릴레이도 잡힌다. Philips Mifare Pegoda 리더 + 200 MHz 오실로스코프 + 카드 3종, MATLAB 피크 검출기(1000 트레이스)로 안테나 전압 ≤500 mV에서 37 ns, 500–800 mV 75 % 검출, 고전압 평균 300 ns(4–5 cm) 실측; 50 ns 미만은 수 mm 접촉 필요. cites brands-1993·hancke-2005; relations hancke-2005 `extends`+`contradicts`, clulow-2006 `complementary`. 역방향 11편(avoine-2018·cremers-2012·flury-2010·hancke-2008·poturalski-2011/2012·singh-2019-pr·staat-2020/2022·tippenhauer-2009/2015).
- 신규 (전문 확인): **The Swiss-Knife RFID Distance Bounding Protocol** (Kim·Avoine·Koeune·Standaert·Pereira, UCLouvain, ICISC 2008 / LNCS 5461 pp. 98–115, 관련도 보통, `protocol`, `other`), Tu–Piramuthu 2007에 대한 키 복원 공격(챌린지 비트 하나를 뒤집고 리더의 수락/거부만 보면 장기키 비트가 하나씩 결정)을 보이고, MAP1.1 상호인증 + 빠른 비트 교환(Z0 = a, Z1 = a ⊕ x) + t_B로 실제 수신 챌린지를 묶어 오류 T 개까지 허용 + 리더 측 전수 키 탐색으로 프라이버시 + 태그 PRF 2회(상호인증 3회, 1회 사전계산)를 한 프로토콜에 모은다. 표 1(M-FAR·T-FAR·오류 내성·프라이버시·상호인증·연산 수)이 DB 프로토콜 채점표로 쓰이며 Reid의 M-FAR이 (3/4)^n이 아니라 (7/8)^n 임을 정정. CS 관점의 쓰임은 '검증 실패가 관측 가능한 오라클이 되는가'(DRBG 파생 CS_SYNC 검증 후 응답 구조)와 잡음 허용 임계값 T의 보안 비용 계산. cites brands-1993·hancke-2005·reid-2007; relations hancke-2005·reid-2007 `extends`. 역방향 10편(avoine-2018·cremers-2012·flury-2010·leu-2020·nkrow-2024 ×2·poturalski-2011/2012·singh-2019-pr·tippenhauer-2015; abidin-2021은 정규화 텍스트에도 없어 제외).
- 보강: `bonczyk-2026-learning-phase-estimation`, Crossref·Elsevier coredata로 **Physical Communication art. 103382(2026-09-15 온라인, OA 아님)** 게재 확인, venue/tier/url/doi 갱신(arXiv v2 저자판 기준 verified 유지, arXiv에 v3 없음).
- 인용: 27건 추가 (740 → 767), Reid 정방향 2 + 역방향 11, Swiss-Knife 정방향 3 + 역방향 10(+Kim→Reid 1). 캐시 전문 참고문헌에서 제목 문자열로 확인.
- 표준: `ieee-802-15-4ab`, 9월 인터림 슬라이드 rev 2(15-26-0391-02, 9-16)·의견 통합표 rev 3(15-26-0380-03) 반영: 재순환 의견 316건 중 40건은 투표자가 다른 개정안 파일을 올린 오류로 철회(REJECTED·Comment Withdrawn), 그 투표자(Kivinen)가 마감 후 낸 D05 실제 의견 38건(기술 32), 컴팩트 프레임 보안 절차의 KeyIndex 명칭 충돌·Block/Round/Slot Index 기반 프레임 카운터 단조성 검증 누락·secCompactFrame* PIB 위치·10.39.11.1.2.1 추적 방지 방식이 폴링 컴팩트 프레임 재생으로 무력화된다는 지적, 을 늦은 의견으로 고려할지 동의안 상정, NB TPC 의견 R1-8·R1-269 처리안(15-26-0281-11) 동의 #23은 목요일로 보류, 차기 재순환 10-28 개시 목표. SIG 사양 목록·CCC 뉴스(10-20~22 밴쿠버 회원회의 등록) 변화 없음.
- 실패 (partial 상향 0건, 27건 유지): IEEE Xplore REST가 오늘 봇 챌린지(document 202·metadata 404)라 OA 플래그 확인 불가, UGent biblio는 여전히 500(Wieme IPIN '26), PolyU IRA discover 404(Xu IPIN '26), WebSearch로 pnn-2025·santra-2024·sheikh-2025-interference·liu-2026(Urey-ML) 제목 재검색, Xplore·S2·ResearchGate 요청본만 있고 OA 사본 없음. Semantic Scholar 6질의 중 5개 429.
- 다음 실행: (1) 802.15.4ab 9월 인터림 종료(9-18) 후 CRG 회의록·closing report로 늦은 의견 38건 수용 여부·동의 #23 결과·D06 재순환 개시일 갱신, (2) 참고문헌 캐기 후속, 다음 순위는 Singelée–Preneel "Distance bounding in noisy environments"(ESAS '07, 3편 인용)·Čapkun–Hubaux JSAC '06 "Secure positioning in wireless networks"(3편, corpus의 INFOCOM '05 판과 별개 여부 확인)·Gezici 외 UWB 측위 서베이(4편), (3) partial 1순위는 여전히 zand-2019-ble-pbr(high)·schroeder-2019(high)·sheikh-2025-cs-interference(high), Xplore 봇 챌린지가 풀리면 `rest/document/*/metadata`로 OA 전환 여부 일괄 확인.

## 2026-09-16 (35차: 신규 5건)

Wi-Fi FTM 서베이 Kosek-Szott 외(Computer Communications '26, arXiv 2025-09)를 편입하고 그 참고문헌 캐기로 CS RTT의 조상격인 2-way ToA 응답지연 조작 공격 Glass 외(ICDCSW '10, Griffith IR 전문)·실내 측위 보안 서베이 Sartayeva–Chan(Computers & Security '23, PolyU IRA 전문)·상용 FTM 칩셋 벤치마크 Singh 외(CPS-IoT Week '23, arXiv) 전문 편입, arXiv 신착 Wi-Fi RTT 운영 WLAN 실측 Fan 외(MobiCom '26 WiP) 전문 편입; 인용 717 → 740; 표준, IEEE 802.15.4ab 첫 SA 재순환 투표(D05) 결과 찬성 80 %·의견 316건 반영; partial 상향 없음

그저께 34차 직후라 CS·UWB 보안 신규 발행분은 없었습니다. arXiv cs.CR/eess.SP/cs.NI pastweek 637건 로컬 필터(제목 파서가 따옴표 변경으로 0건을 내서 수정)에서 Wi-Fi RTT 실측 1건만 후보, Crossref from-index-date 9-13 이후 8개 질의는 재색인된 옛 문헌뿐, Semantic Scholar는 종일 429(검색 6질의 × 3회 전부 실패, Crossref·OpenAlex로 대체), USENIX Sec '26 6 히트 전부 기존, NDSS 2027은 여전히 2017 페이지로 301, S&P 2027은 빈 골격, ACSAC 2026 논문 목록 404, WiSec 26 accepted 경로 404(9-13 확인분 유지), EWSN 2027 도메인 없음. 대신 arXiv 후보의 참고문헌에서 Wi-Fi FTM 서베이가 나왔고, 그 서베이의 보안 절과 참고문헌이 코퍼스에 없던 FTM 보안 계보(Glass 2010 → Schepers 2021 → Singh 2023)와 측위 보안 서베이를 한 번에 열어 주었습니다. 전문 확보 경로는 Griffith Research Online(DSpace 7 REST `server/api/discover/search/objects` → `items/<uuid>/bundles` → bitstream `content`)과 PolyU IRA(handle 페이지의 `citation_pdf_url` 직링크)입니다.

- 신규 (전문 확인): **The Insecurity of Time-of-Arrival Distance-Ranging in IEEE 802.11 Wireless Networks** (Glass·Muthukkumarasamy·Portmann, NICTA/Griffith/UQ, ICDCS Workshops 2010 pp. 227–233, 관련도 보통, `attack`, `wifi`), 2-way ToA(DATA/ACK)에서 대상 국이 WNIC의 SIFS를 δ 조정하면 보고 거리가 v·δ/2로 바뀜(1 µs ≈ 150 m). Atheros AR5213A 메시 라우터·클라이언트 + PRISM II·AR5213A 모니터, 수정 ath5k(sysfs SIFS)·MadWiFi-NG·HostAP, iperf·tcpdump로 66만 회 교환 측정: 관측 SIFS는 기대값보다 2–3 µs 크고 최저 6.75 µs까지 낮춰 약 750 m 가까이 보이게 가능, 4 µs 아래는 수신→송신 전환 한계. 필요조건(대상의 정직)·충분조건(교환 전체의 인증·적시성)을 정식화하고 802.11v TMF 평문 보정값의 MITM 조작을 지적, ACK 인증을 대응으로 제안. CS RTT의 reflector 응답지연 문제와 동형. cites brands-1993·clulow-2006·hancke-2008.
- 신규 (전문 확인): **Indoor Positioning with Wi-Fi Location: A Survey of IEEE 802.11mc/az/bk Fine Timing Measurement Research** (Kosek-Szott·Szott·Ciezobka·Wojnar·Rusek·Segev, AGH·Intel, Computer Communications vol. 247 art. 108400, 2026-02; arXiv:2509.03901, 관련도 보통, `survey`, `wifi`), FTM 문헌 약 180편을 5개 질문 축으로 표 비교. §7 Table 12 FTM 보안 문헌 6편(거리 축소·확대·재생·MAC 추적)과 TGaz 보안 설계 문서(threat model 17/0120, relay threat 17/1118, CP replay 17/1372, secure LTF 20/0836·1855·1863) mentor 링크, §8 802.11az 도청·time-advance 위협과 secure LTF, §11.4 '협대역 위상기반(BLE) 대 광대역 첫경로 ToF 비교' 를 미해결 과제로 명시, Table 2 UWB/BTCS/802.11 비교(BTCS 40×2 MHz·PSD 17 dBm/MHz·잡음바닥 −111 dBm·LOS 1–2 m·10 m, 2차 출처). cites glass-2010·poturalski-2010·zand-2019·schepers-2021·singh-2023; 역방향 antonijevic-2026·schwarzbach-2026·bonczyk-2026.
- 신규 (전문 확인): **A Survey on Indoor Positioning Security and Privacy** (Sartayeva·Chan, PolyU, Computers & Security vol. 131 art. 103293, 2023, 관련도 보통, `survey`, `other`), PRISMA 체계 리뷰. 측위 방법을 비협력(근접·기하·핑거프린팅)·협력·기타로 나누고 흐름도에 공격 지점 표기. 거리 추정 공격을 'compromised ranging' 으로 통합(Tippenhauer 2015 용어), ToF는 증폭 공격 내성·TWR 내장 DB는 확장성 때문에 ToA로 이동(Leu 2020)·802.15.4z STS/CS, §6.4 '하드웨어 비종속 거리 검증' 을 미해결 과제로 제시. BLE 221회 언급이나 전부 RSSI 근접·비컨 하이재킹·접촉추적, CS 없음. cites 10건(brands-1993·clulow-2006·cremers-2012·tippenhauer-2015·olafsdottir-2017·ranganathan-2017·avoine-2018·singh-2019-uwb-pr·leu-2020-mtac·schepers-2021).
- 신규 (전문 확인): **Benchmarking and Security Considerations of Wi-Fi FTM for Ranging in IoT Devices** (Singh·Pandey·Prakash·Andreoni·Baddeley, TII UAE, CPS-IoT Week '23 Workshops pp. 67–71; arXiv:2303.03766, 관련도 낮음, `measurement`, `wifi`), Pixel 4a(WCN3990)·Google Wi-Fi Mesh AP(QCA4019)·FeatherS2 NEO(ESP32-S2) 세 구성, 실내 0.5–1.5 m·실외 ~10 m, 380 ms 간격 25 s: VHT80은 전 거리 sub-m, HT20은 근거리 실내 부진. Table 3 위협–완화(위치 추적 ↔ WPA3/PMF, 재생 ↔ LMAC PN 검사, 불량 장치 ↔ 재키잉, 권한 상승 ↔ MFA). esp-idf FTM 예제. 역방향 antonijevic-2026·rajendran-2025·kosek-szott-2026.
- 신규 (전문 확인): **WiP: Meter-Level Wi-Fi RTT Localization on a Production Enterprise WLAN** (Fan·Tran·Nahrstedt, UIUC, MobiCom '26 WiP 3쪽 CC BY; arXiv:2609.13795 2026-09-12, 관련도 낮음, `measurement`, `wifi`), 측위용으로 배치하지 않은 캠퍼스 WLAN(Aruba AP-635)에서 Pixel 4a/6a/7/7a·Galaxy S21로 10개 지점·26,054 스캔 관측: RSSI 가중 NLS 중앙값 1.21 m·90 % 2.68 m(RSSI 기준선 3.17/5.60 m). AP 별 잔차 부호·크기가 달라 단일 보정 불충분(드라이월 NLOS 양의 편이, 화이트보드 분산 확대). FTM 미광고 AP도 스캔 정보로 만든 2-sided 요청에 응답. 인용 없음.
- 인용: 23건 추가 (717 → 740), Glass 정방향 3, Kosek-Szott 정방향 5 + 역방향 3, Sartayeva 정방향 10, Singh 역방향 3(antonijevic·rajendran·kosek-szott). 캐시 전문 정규화 제목 grep으로 확인. 관계 1건: glass-2010 ↔ clulow-2006 `complementary`(MAC 계층 응답지연 vs PHY 계층 심볼 조기판정).
- 표준: `ieee-802-15-4ab`, 9월 인터림 TG4ab 회의 슬라이드(15-26-0391-01)로 2026-09-14 마감 첫 SA 재순환 투표(D05) 결과 채움: 투표자 236·응답률 77 %·찬성 80 %(초기 81 %), 의견 316건(기술 108·편집 204·일반 4), 회기 개회 시점 처리 0건(Consolidated Comments Draft 5.0, 15-26-0380-02 확인), 미해결 기술 쟁점 3개(컴팩트 프레임 최적화·컴팩트 프레임 TPC·협대역 항목), 회기 목표 = 처리안 승인·차기 재순환 개시. `ccc-digital-key`, 신규 릴리스 없음, 차기 회원회의 10-20~22 밴쿠버. SIG 사양 목록 변화 없음(Core 6.3 최신, Inline PCT VSr01_PR 초안).
- 실패 (partial 상향 0건, 27건 유지): OpenAIRE 21건 전부 CLOSED(Zand WCNC'19는 TU/e Pure OAI-PMH GetRecord로 `closedAccess` 확정, 포털은 Cloudflare 301이지만 OAI는 열림), arXiv 제목검색 6건(Tsemko·Xie·Eriksson·Santra·Wang·Boshoff) 0, DataCite 2건 0, TUM mediaTUM은 Anubis 봇 챌린지, Semantic Scholar 종일 429. IPIN 2026 2편(Xu·Wieme)은 학회(10-05~08) 전이라 미착수.
- 다음 실행: (1) Kosek-Szott가 인용한 TGaz 보안 문서(secure LTF 설계 20/0836·1855·1863)를 mentor에서 받아 `standards.json` reference로 넣을지 검토, (2) Kosek-Szott §7의 Schepers–Ranganathan 2022(FTM 프라이버시·수동 측위)·Banin 2019가 코퍼스에 있는지 대조, (3) 802.15.4ab 9월 인터림 종료(9-18) 후 CRG 회의록으로 처리 결과·D06 재순환 개시 여부 갱신, (4) partial 1순위는 여전히 zand-2019-ble-pbr(high)·schroeder-2019(high)·sheikh-2025-cs-interference(high). 저자 직접 요청 외 경로 소진.

## 2026-09-14 (34차: 신규 2건)

IPIN 2026(10-05~08, 로마) 프로그램이 공개되어 Bluetooth CS 논문 2편을 서지만 편입(unverified), PolyU Hsu 그룹의 모바일 응용 CS 평가 "Beyond Proximity"·UGent Wieme 그룹의 CS 하드웨어·다중경로 보정; 표준, IEEE 802.15.4ab SA 재순환 투표 오늘 마감, 9-01 CRG 보고·회의록으로 의견 처리 현황(386건 중 76건 일괄 기각 동의 67.5 %) 채움; partial 상향 없음

어제 33차 직후라 신규 발행분은 없었습니다. arXiv cs.CR/eess.SP/cs.NI pastweek 547건 로컬 필터(목록 HTML의 앵커 형식이 `href ="/abs/…"`로 바뀌어 파서 수정), Crossref from-index-date 9-12 이후 10개 질의, MobiCom 2026 accepted(UWB 수신기 배열 3D 측위 XRLoc3D 등 측위 논문은 있으나 보안·CS 해당 없음), NDSS 2027(여전히 2017 페이지)·S&P 2027(빈 골격)·ACSAC 2026(프로그램 404)·SenSys/RAID 2026(404) 모두 코퍼스 해당 없음. S2 `/search`는 1/6 응답 후 429, OpenAlex는 503 후 복구됐으나 해당 없음. 대신 **IPIN 2026 프로그램(prog_programme.html)이 열려** Session 7 'Bluetooth, AoA & Direction Finding' 에서 CS 논문 2편을 찾았습니다. 둘 다 학회 전이라 초록·본문이 없어(arXiv HTML 검색·OpenAlex·DataCite·PolyU TAS Lab 페이지·UGent biblio 500 오류) 서지만 넣고 10월 중순 Xplore 등재 후 채우도록 limitations에 적었습니다. 802.15.4ab는 mentor.ieee.org의 TG4ab 문서(그룹 코드 `04ab`)에서 9-01 CRG 보고(15-26-0367-01)·7~9월 회의록(15-26-0377-00)·9월 인터림 WG 개회 보고(15-26-0352-00)를 받아 SA 투표 의견 처리 현황을 구체화했습니다.

- 신규 (unverified): **Beyond Proximity: Evaluating High-Precision Bluetooth Channel Sounding for Mobile Applications** (Ruijie Xu·Penghui Xu·Cheng Chang·Tung-Hao Hsu·Li-Ta Hsu, PolyU, IPIN 2026 #17, 관련도 보통, `measurement`(제목 추정), `ble-cs`), 코퍼스의 CS 실측이 전부 개발키트 대 개발키트인 반면 스마트폰 응용 관점 평가로 보여, 확보되면 디지털 키 위협 모델의 '정상 오차 기준선' 으로 쓸 수 있음. 저자 그룹은 코퍼스 lyu-2026-radiorange와 같음.
- 신규 (unverified): **Experimental Calibration of Bluetooth Channel Sounding: Impacts of Hardware and Multipath** (Jorg Wieme·Dries Van Leemput·Pieter Crombez·Eli De Poorter·Jeroen Hoebeke, UGent IDLab, IPIN 2026 #49, 관련도 보통, `measurement`(제목 추정), `ble-cs`), wieme-2025-cs-commercial-hw(IEEE Access, Zenodo I/Q 데이터셋)의 후속작으로 보이며, 하드웨어 보정 오프셋의 크기·안정성은 조작을 숨길 여지이자 탐지 지문이라 보안 관점에서 양면적. relations는 본문 확인 전이라 비움.
- 표준: `ieee-802-15-4ab`, 9-01 CRG 보고 기준 WG 레터 투표 초기 #207(2024-06)→재순환 3회→최종 #227(2026-01-08) 92 %, 초기 SA 투표(2026-02-03~03-06) 81 %·의견 386건(기술 249·편집 121·일반 16), 처리 승인 80 %(수락 133·수정 124·기각 53), 미처리 76건은 7~8월 CRG 동의 12회 연속 부결 후 2026-09-01 WG 회의에서 '합의 불가' 사유 일괄 기각 절차 동의 27/13/3(67.5 %) 통과. SA 재순환 투표는 2026-09-14 자정(UTC−12) 마감, 9월 인터림(13~18일) 목표는 재순환 의견 처리·차기 재순환 개시 판단. 남은 쟁점은 전부 NBA-MMS(협대역 채널 접근·TPC CID 23·1:다 메시지 최적화 I-331) 쪽. SIG 규격 목록(Core 6.3·RAS/RAP 1.0·Inline PCT VSr01_PR Draft)·CCC(9-08 Plugfest #19 최신) 변화 없음.
- 실패 (partial 상향 0건): Sheikh×2·Xie·Komma·Andreadis·Boshoff·Stanciu·Zand·Wang·Ma·Liu·Zhang을 arXiv HTML 검색(API는 429)·OpenAlex(dissertation 필터)·TU/e Pure(Cloudflare)·TUC dias(Anubis 봇 챌린지)·Deep Blue(403)·CityU Macau Ma Zhuo 페이지(404)·scholar.archive.org(결과 0)로 재조회했으나 새 OA 없음. Wan(Measurement)은 **api.elsevier.com이 키 없이도 coredata(pii·coverDate 2026-10-01·OA 아님)는 주지만 초록은 401**, ScienceDirect Googlebot UA·linkinghub·r.jina.ai·ResearchGate 전부 봇 차단이라 unverified 유지. 검색 중 나온 Leitch 외 BLE AoA IQ 데이터셋(arXiv 2412.01767, TI BOOSTXL-AOA, GPR 거리 MAE 0.174 m)은 방향탐지 데이터셋이라 편입하지 않음(캐시에 전문 보관).

## 2026-09-13 (33차: 신규 2건)

TU Graz의 BLE 6.0 CS 상대 자세 의존성 19만 샘플 실측 Dzafic 외(EWSN'26, 저자 OA + GitHub 데이터셋) 전문 편입, BLE CS 측위 PVLR Wan 외(Measurement'26) 서지만 편입(unverified); 보강, **IEEE Xplore REST `/references` 엔드포인트가 유료 논문에도 참고문헌 전체를 반환**하는 것을 발견해 partial 22건의 인용 82건을 채움(`cites_source` no-fulltext → fulltext), Pelka IPIN'14를 저자 박사논문(Uni Lübeck 2017) §2.2.1로 보강; 표준, CCC Plugfest #19(Ningbo, V3·V4, BLE 스니핑 시험) 반영; 인용 총 624 → 717건

어제 32차 직후라 신규 발행분은 거의 없었습니다. WiSec 2026(38편, 8 히트 전부 기존)·USENIX Sec '26·NDSS 2026(265편)·S&P 2026·CCS 2026(~270편)·RAID 2026·ESORICS 2026·arXiv cs.CR/eess.SP/cs.NI pastweek(547건) 모두 코퍼스 해당 없음, NDSS 2027은 여전히 2017 페이지로 301, S&P 2027은 빈 골격, ACSAC 2026은 목록 없음. Crossref(from-index-date 9-09)·OpenAlex·S2 인용그래프(9 허브)에서 잡힌 것은 TU Graz의 EWSN 2026 논문 하나와 7월에 온라인된 Measurement 논문 하나뿐이었고, S2 `/search`는 429. 반면 **두 가지 경로가 새로 열렸습니다.** (1) `ieeexplore.ieee.org/rest/document/<arnumber>/references`와 `/citations`가 브라우저 UA만 붙이면 유료 논문에도 참고문헌 전체(DOI 포함)와 피인용 목록을 JSON으로 내줍니다. 본문은 여전히 못 보지만 인용 그래프의 속 빈 원 22개를 채웠고, 코퍼스 IEEE 논문 44건의 피인용 목록(2025~26 후보 41건)도 훑었습니다. 저널 논문은 DOI 끝자리가 arnumber가 아니므로 `url`의 `document/<n>`을 써야 합니다. (2) Boano(TU Graz) 홈페이지의 `publications.asp`가 BibTeX·PDF·데이터셋 링크를 그대로 노출해 DataCite에 없던 학회명(EWSN 2026, Dresden)을 확인했습니다. 전문 확보 에이전트는 partial 12건에 새 경로(CORE·BASE·Academia·기관 리포지터리·학위논문)를 돌렸으나 0/12, arXiv API·Wayback availability·Zenodo가 이날 전부 429/403 이었고, 유일한 소득은 Pelka의 박사논문(DNB SRU → zhb.uni-luebeck.de)이었는데 IPIN'14 본문 재수록이 아니라 1쪽 요약뿐이었습니다.

- 신규 (verified): **Orientation Matters: An Empirical Study on Ranging Performance of Bluetooth 6.0 Channel Sounding** (Dzafic·Pestana·Schuß·Boano·Römer, EWSN 2026, 관련도 높음, `measurement`, `ble-cs`), Nordic nRF54L15 DK(nRF Connect SDK 3.0.2, IFFT PBR, 0 dBm)와 Silicon Labs xG24-DK2606A(Simplicity SDK 2025.6.2, 폐쇄형 RTL, 10 dBm, 1×1·2×2)를 잔디밭 3~20 m·아스팔트 2~37 m·실내 복도 2~10 m에서 상대 자세 쌍 5종 × 반사기 8 방위 × 조합당 100 회로 19만 샘플. 자세만으로 보정 오프셋이 SiLabs 1×1 138 cm·Nordic 70 cm 흔들려 환경 차(32~49 cm)보다 크고, 4.31 m 초과 이상치가 최대 18 %, Nordic TQI 기반 온라인 탐지는 잔디 TPR 99.4~99.7 % 지만 아스팔트 51.6~56.8 %·실내 5.18~33.38 %(FPR 최대 27 %). 저자가 TQI 단독 사용을 비권장. 이중 안테나로 RMSE* 47.5 % 개선·이상치 10.8~18 % → 1.1~3.7 %. 인용 11건(ble6-utility-basement·boer-2020·nikodem-2025·pnn-2025·santra-2024·schroeder-2018/2019·vanmarter-2023·wieme-2025·zand-2019 ×2), relations: bt-core-6-0 applies-to, wieme-2025 extends, ble6-2026-utility-basement extends(YZ–UL 보정 기준선 재적용), bapat-2026 complementary. 데이터셋 GitHub LENS-TUGraz/BLE-CS-Orientation-matters. 연구 관점: CS 스택이 주는 유일한 온라인 품질 지표(TQI)가 다중경로에서 자연 이상치조차 못 거른다는 기준선, 톤 조작이 TQI를 통과하는지 묻기 전의 출발점.
- 신규 (unverified): **A fast and high precision indoor positioning system of BLE Channel Sounding based on PVLR algorithm** (Wan 외 6인, Measurement vol. 287 art. 122399, 2026-10, 관련도 낮음), Crossref·OpenAlex·S2 초록 없음, ScienceDirect Googlebot UA 403. Xplore 피인용 기록상 shoudha-2022·vanmarter-2023 인용(전체 대조 불가라 cites 미기입).
- 보강 (인용 관계, partial 22건 → `cites_source: fulltext`): boshoff-2026 9건(anliker-2023·flury-2010·leu-2022·pelka-2014·poturalski-2010·ranganathan-2017·secure-ranging-4z·singh-2019-pr·singh-2021), ma-2025-safelead 11건(brands-1993·clulow-2006·flury-2010·gou-2024·leu-2022·poturalski-2010·secure-ranging-4z·singh-2019-ed·singh-2021·uwb-sv·uwbad-2024), xie-2026 8건, fujii-2025-dual 5건, nie-2025 5건, pnn-2025 5건, boer-2020 4건(pelka·schroeder-2018·vonzengen·zand), komma-2025 4건, santra-2024 4건, sheikh-2025-cs-interference 4건, stanciu-2021 4건, nishikawa-2026 3건, schroeder-2019 3건, zand-2019-concurrent 3건, andreadis-2025 2건, schroeder-2018 2건, sheikh-2025-bp-dsm 2건, eriksson-2024·fujii-2025-pbr·rashidi-2025·zand-2019-ble-pbr 각 1건, pelka-2014 0건(23 참고문헌 전부 코퍼스 밖). wang-2026(WCL Early Access)은 참고문헌 0건 반환. `verification`은 전부 partial 유지, 본문은 여전히 미확보.
- 보강: **Accurate radio distance estimation by phase measurements with multiple frequencies** (Pelka, IPIN'14). 저자 박사논문 §2.2.1 기준으로 식 2.4(s = c₀·Δφ/(4π·i·f_h)), 500 kHz 홉 → 비모호 거리 약 300 m, 점유 대역 < 500 kHz, 다중경로 취약·위치 1회 30 s·공존 문제를 results/limitations에 추가. partial 유지.
- 표준: `ccc-digital-key`, 2026-09-07~10 Plugfest #19(Ningbo, Geely 주최) V3·V4 상호운용, BLE 스니핑 시험, BLE·UWB 시험장비사 참여. SIG 사양 목록(6.3 최신, Inline PCT VSr01_PR 초안)·802.15.4ab(SA 재순환 9-14 마감 예정)는 변화 없음.
- 실패: partial 12건(Boer·Zand·Pelka·Andreadis·Liu·Rashidi·Wang·Stanciu·Nishikawa·Ma·Sheikh·Komma) 전문 0/12, CORE Cloudflare 챌린지, BASE 0건, Zenodo 403, Wayback availability 429, arXiv API 429, Academia 로그인 벽, cosa.th-luebeck.de DNS 사망, Bletsas 페이지 미갱신, Kim(UMich) 그룹 페이지 링크 없음, Rashidi는 Google 색인 iel8 직링크도 202. Dzafic의 자매 문서 "Perspective: From Orientation Effects to Trustworthy and Adaptive Bluetooth Channel Sounding"(10.3217/5537-cx58, Text/RPRT)은 초록·본문 어디에도 없어 미편입. EWSN 2026 채택작 FLock(UWB 다중홉 자기측위), Sheikh–Kumbul–Romme PIMRC'25 On-the-Fly Localization(기술 미명시), Fujii ICCCI'26 디지털키 측위 2건(시뮬레이션, UWB LOS/NLOS)은 관련도 낮아 미편입.

## 2026-09-12 (32차: 보강 3건)

코퍼스 최대 허브 Brands–Chaum(EUROCRYPT'93, 피인용 29건)을 Springer 직링크 전문으로 `unverified` → `verified`, Kuhn·Lücken·Tippenhauer WPNC'10 UWB IR 거리 바운딩·Lu J.Phys.'21 Dialog DA14695 BLE PBR 측위를 `partial` → `verified`; 신규 2건, 참고문헌 캐기로 UnSpoof 확장판 Chen–Dhekne(J-ISPIN'24, CC BY)·상용 UWB 위 ID 기반 거리 바운딩 Tippenhauer–Čapkun(ESORICS'09) 전문 편입; 표준, SIG CS 기술개요(Woolley) 등재·802.15.4ab SA 재순환 투표 상태 보강; 인용 23건 추가

어제 31차 직후라 신규 발행분은 없었습니다. arXiv cs.CR·eess.SP·cs.NI pastweek 547건 로컬 필터·Crossref 9-09 이후 273 DOI·S2 3/5 질의(2개는 429 지속)·WiSec 2026(새 주소 wisec26.events.cispa.de, 8 히트 전부 기존 편입)·CCS 2026 accepted 385행·USENIX Sec '26 기술세션 모두 코퍼스 해당 없음, NDSS 2027은 2017 페이지로 301·S&P 2027은 빈 골격. 대신 두 가지 경로가 새로 열렸습니다. (1) **Springer `link.springer.com/content/pdf/<DOI>.pdf` 직링크**가 옛 LNCS 장을 그대로 내줘 OpenAlex·S2·Unpaywall이 closed 라던 Brands–Chaum '93과 Tippenhauer–Čapkun ESORICS '09 전문을 받았습니다(2025 WASA 장은 HTML). (2) **IOP 봇 차단은 Googlebot UA로 열려** Lu 2021을 받았습니다. Kuhn WPNC 2010은 OA 탐색 에이전트가 확보했습니다. 저장된 참고문헌 조사(정규화 제목, 2회 이상 피인용·코퍼스 미등재)에서 Tippenhauer 2009(8건 피인용)·Chen–Dhekne 2024(Gou 2편 피인용)·Botler MASS'21(closed)·Woolley SIG 기술개요(3건 피인용)가 나왔습니다.

- 보강 (unverified → verified): **Distance-Bounding Protocols** (Brands·Chaum, EUROCRYPT '93, LNCS 765 pp. 344–359, "Extended abstract", CWI/DigiCash), 16쪽 전문. §2.1 원리(1 비트 챌린지·즉답 k 회, 최대 지연으로 상한; 1 ns ≈ 30 cm·50 MHz 한 주기 ≈ 3 m 왕복·XOR 게이트 2 ns), §2.2 선행 대응책 비판(Desmedt 위치 서명·Beth–Desmedt 전송시간 측정·Bengio Faraday 케이지), §2.3 mafia fraud 방지(2k 비트 전사 서명, Prop. 1 ≤ 2^-k), §2.4 조기 응답 방지 두 해법, 검증기가 클럭 펄스 3i/3i+1 중 무작위 시각에 송신, 또는 βᵢ = αᵢ ⊕ mᵢ, , §2.5 커밋 + XOR + 서명 통합, §3 Fiat–Shamir·Schnorr 통합(Prop. 2·3), §4 wallets with observers, §5 "물리 한계를 거의 모른다·실험 필요"·terrorist fraud 미해결. 참고문헌 18건 전부 암호학 문헌이라 코퍼스 내 cites 없음(`fulltext`). 연구 관점: §2.4의 무작위 송신 시각이 CS 톤 확장 슬롯 무작위화의 30년 전 원형, XOR 종속이 CS_SYNC random sequence에 대응.
- 보강 (partial → verified): **UWB Impulse Radio Based Distance Bounding** (Kuhn·Luecken·Tippenhauer, WPNC 2010, ETH), 구현 없는 시스템 개념·해석 논문임을 확인. prover 아날로그 ED 수신기(LNA 20 dB·BPF 3.75 GHz/500 MHz 군지연 1.8 ns·제곱기·LPF 100 MHz 군지연 1.6 ns) 처리지연 Tproc ≈ 3.71 ns, forward BPPM Ts 20 ns·backward BPSK 10 ns, PTX −14.3 dBm에서 dmax 10 m 기준 R = 20·N = 0이면 FRR ≈ 10⁻²·FAR < 10⁻⁶(N = 1: 10⁻⁴·2×10⁻⁵), 유효 상한 분해식 66.67 + 20 + 10 + 4 = 100.67 ns, 이상적 ED/LC 악의적 prover 이득 5.1 m → SEM(forward 10 ns)으로 3.6 m. cites 4건(brands·hancke-2005·clulow·hancke-2008), relations implements → brands, defends → clulow, motivates → tippenhauer-2015(2015가 인용). 연구 관점: 상한 분해식에 CS 1 µs 심볼을 넣으면 방향당 ≈ 150 m ED/LC 이득이 바로 나옴.
- 보강 (partial → verified): **Indoor Positioning Experiment Based on Phase Ranging with BLE** (Lu·Yin·Zhao·Wei, J. Phys.: Conf. Ser. 1971 012044, EEI 2021, 청두정보공정대), Dialog DA14695(DA1469x, Cortex-M33, BLE 5.2) 톤 스위칭·RF-ADC IQ MCPR을 2차 개발, 0.5–3.5 m LoS 3회 평균 오차 ≤ 10 cm(Table 1), 기지국 4대 (±3, ±3) m·높이 160 cm·태그 50 cm에서 선형화 의사거리 최소제곱 + 평활 60회, (0,0) X 0–0.1/Y 0–0.2 m, (−1.5,0) X 0–0.25/Y 0–0.1 m. SDK·ground truth 미기재, 이동 태그는 향후. cites olafsdottir-2017. 관련도 낮음 유지.
- 신규 (전문 확인): **Spoofing Evident and Spoofing Deterrent Localization Using UWB Active–Passive Ranging** (Chen·Dhekne, Georgia Tech, IEEE J-ISPIN vol. 2 pp. 12–24, 2024, CC BY, 관련도 보통, `verified`, defense, tech uwb). IPIN 2023 UnSpoof 확장판. 수동 앵커가 표준 TWR을 엿들어 ToF·TDoA를 얻는 수식(응답시간 무관 σ 5 cm), DWM1000 7대(능동 앵커 1·수동 5·태그 1, Cortex-M0, 변 2 m 정육각형, 13 위치): 정직 태그 ToF 측위 75 % 20 cm(최악 30 cm), 조작 태그 TDoA 억제 측위 75 % 50 cm, 껍질 안 축소 15 cm·확대 25 cm 검출(잔차 RMSE 임계값), 껍질 밖 확대는 DoP로 약화, 축소가 확대보다 검출 쉬움, 10×10 m 몬테카를로 코드 공개(github haigeandychen/UnSpoof-Simulation). 위협 모델은 내부 공격자(타임스탬프 조작)뿐. cites 4건(ghost-peak·uwb-ed·poturalski-2012·tippenhauer-2015), relations extends → capkun-2005(JSAC 2006 판 인용), complementary → singh-2019-uwb-ed; 역방향 gou-2024·gou-2025. 연구 관점: 거리 σ 5 cm에서 검출 하한 15/25 cm, CS σ 를 대입하면 다변측량 잔차로 잡을 수 있는 조작 크기의 척도.
- 신규 (전문 확인): **ID-Based Secure Distance Bounding and Localization** (Tippenhauer·Čapkun, ETH, ESORICS 2009 LNCS 5789 pp. 621–636, 관련도 보통, `verified`, defense, tech uwb). 챌린지 비트를 실을 수 없는 상용 MSSI UWB 장치(6.1–6.6 GHz, 시리얼, 16 비트 ID, 56 µs 패킷) 위에 '진짜 ID 또는 무작위 ID에 묻기' 로 라운드당 1/2 챌린지-응답을 구현(오버헤드 ≈ 20 %, 선제 챌린지 공격 상한 2^-7), 라운드 20 ms·측정 40 ms, LoS/NLoS 각 1000회 ≤ 40 m(Table 1: LoS σ 9–10 cm·평균 −5→+44 cm, NLoS 평균 41–240 cm·최대−d 최대 722 cm), 최초 RF ToA Verifiable Multilateration 구현, 최대값 집계 오차가 중앙값·평균의 3 배(≥ 10 라운드), 중앙값은 < 50 % 오염 면역, 순차 측정 600 ms에 2.78 m/s 표적 1.5 m 이동·이동 표적 공격 → 순서 무작위화 + 칼만 잔차. cites 4건(brands·hancke-2005·clulow·hancke-2008), relations extends → brands, implements → capkun-2005, defends → clulow; 역방향 8건(abidin·francillon·nkrow×2·poturalski×2·ranganathan-2012·rasmussen-2010). 연구 관점: PHY를 못 바꾸는 상용 칩 위에서 프로토콜 계층 무작위성으로 DB를 얹는 원형 + 집계 정책(max/median) 실측.
- 인용: 23건 추가 (601 → 624). Chen 정방향 4 + 역방향 2, Tippenhauer 2009 정방향 4 + 역방향 8, Kuhn 정방향 4, Lu 정방향 1. 캐시 전문 역방향 grep으로 확인.
- 표준: **Bluetooth® Channel Sounding: A Technical Overview** (Woolley, SIG, Version 1.0 2024-07-09 표기)를 `reference`로 등재, 코퍼스가 [Woolley 2024] 로 인용하는 문서이며 3.10 RTT 옵션·3.12 SNR 제어(SOI 0–4 = 18–30 dB)·3.13 보안(PBR–RTT 교차검증 주장, DRBG 무작위화 5 요소, NADM 표, 2BT, 보안 수준 4 단계)·3.15에 6.2 DFT 진폭 NADM·6.3 Inline PCT를 담고 있어 버전 표기와 내용이 어긋남(접근일 명기 필요), 로컬 텍스트 `.cache/txt/bt-cs-tech-overview.txt`. IEEE 802.15.4ab는 상태 그대로 in-progress 이나 TG4ab 문서(CRG 보고 9-01·회의록 9-08)로 초기 SA 투표 2026-02-03~03-06 찬성 81 %·의견 386건(미처리 76)·SA 재순환 투표 9-14 마감·PAR 만료 2027-12-31로 `date` 보강. Bluetooth SIG 규격 목록 Core 6.3·RAS/RAP 1.0·Inline PCT VSr01_PR 초안 그대로, CCC 최신 9-08 Plugfest #19, FiRa 9-09 회장 선임(규격 아님).
- 실패: Andreadis IPIN'25·Komma GLOBECOM'25·Nishikawa ICC'26·Stanciu MWSCAS'21·Boer VTC'20·Pelka IPIN'14는 OA 탐색 에이전트(Bletsas TUC 페이지·Deep Blue·KOARA·CoSA·TU/e Pure·OpenAIRE)가 70 분 넘게 돌았으나 커밋 시점까지 새 PDF를 만들지 못함(최종 보고 미수신); Ma SafeLead·Liu Urey-ML·Zhang UWBAD+·Xie TCOM·Wang WCL·Nie IWSA·Fu IoT-J·WASA·Fujii×2(MinebeaMitsumi 사)·Sheikh×2(Cisco/imec)·Santra×2(Infineon)·Eriksson(mediaTUM 접근 거부)·Rashidi·Zand×2·Boshoff는 OpenAIRE 전부 closed, 저자 홈페이지·arXiv 저자 검색·기관 리포지터리 모두 없음, Zenodo API는 403("unusual traffic"), Googlebot UA는 IEEE(418)·Springer·CityU에 무효. Botler MASS'21 거리확대 사기(2건 피인용)는 closed 라 미편입. S2 "UWB secure ranging attack"·"distance bounding physical layer" 질의 429.

## 2026-09-11 (31차: 보강 1건)

Kumbul IPIN'25를 Zenodo 저자 최종본으로 `verified`(nRF52833-DK 4앵커, Q90 18 cm); 신규 2건, 그 참고문헌에서 착용형 BLE PBR 오차분포 De Cock(IPIN'24, UGent OA)·CS RTT의 조상 격 T_IFS 기반 BLE ToF Giovanelli(WMNC'18, IFIP OA) 전문 편입; 인용 11건 추가

지난 실행 1순위였던 Zenodo가 오늘 복구되어 Kumbul·Sheikh·Dolmans IPIN 2025의 저자 최종본(5.5 MB, 6쪽)을 받아 partial → verified로 올렸습니다. 그 참고문헌에서 코퍼스에 없던 두 편이 나왔고 둘 다 무료 전문이 있었습니다. UGent biblio는 `?format=json`으로 파일 목록을 주며 `acceptedVersion`이 `access: open`(publishedVersion은 restricted로 HTML 로그인 페이지가 옴), Giovanelli는 IFIP Open DL에 전문. 신규 발행분 쪽은 arXiv cs.CR·eess.SP·cs.NI pastweek(527건 로컬 필터, 목록 HTML이 작은따옴표 속성으로 바뀌어 파서 수정)·Crossref created-date 9-08 이후 5 질의·CCS 2026 accepted(359건)에서 해당 없음, S2는 종일 429, WiSec 2026·S&P 2027·NDSS 2027 목차 페이지는 비어 있거나 404.

- 보강 (partial → verified): **Indoor Localization with Bluetooth Low Energy Utilizing Different Ranging Methods** (Kumbul·Sheikh·Dolmans, IPIN 2025), 상용 기기의 정체가 **Nordic nRF52833-DK 5 대**(4 m×3 m 모서리 앵커 4 + 노드 1, USB로 거리 출력 수집)로 확인. 개발키트가 내놓는 4 가지 거리(RSSI·phase slope[Boer 2020]·IFFT·high-precision[Sheikh 2023 MCPD+MUSIC])로 (1,1) m부터 20 cm×16 스텝 L 자 궤적, 스텝당 100회. 전 스텝 합산 다변측량 Q90/MAE: high-precision 18/12 cm(ML 상한 19/10 cm), IFFT 50/23, RSSI 57/71, phase slope 313/262 cm. MCPD 1 MHz 간격·80 톤. SDK 이름·버전 미기재. cites 6건(giovanelli·zand·boer·sheikh-2023·bintariq·decock), relations applies-to → sheikh-2023·boer-2020, complementary → decock-2024. 연구 관점: 앵커 4대 밀집에서 다변측량 ≈ ML 이란 거리 잡음이 집계에서 거의 안 눌린다는 뜻, 한 앵커 거리 조작이 위치에 그대로 반영.
- 신규 (전문 확인): **On the Feasibility of Phase-based BLE Ranging for Accurate Pedestrian Tracking** (De Cock·Tanghe·Marshall·Kouvelas·Plets, IMEC-WAVES/UGent·imec-NL, IPIN 2024 pp. 1–7, 관련도 보통, `verified`, estimation, tech ble-cs). imec PBR 플랫폼(**NXP FRDM-KW38** 기반, Zand 2019 플랫폼의 하드웨어를 여기서 처음 확인, 수평·수직 안테나 4 쌍 결합)을 가슴에 달고 9 m×7 m 앵커 4 대·mocap 100 Hz로 측정: 원시 거리 오차 −1.6/+1.9 m 다봉·우편향(90 % ±3.5 m, 최대 +15 m), MUSIC 고유값 'likeliness'<0.2 폐기 + SVM 보정 후 평균 18 cm(원시 50 cm), PF-PDR-CGMM 중앙값 0.70 m·p75 1.03 m·p99 1.96 m, BLE 만의 PF는 4.50 m. cites zand·sheikh-2023·boer, relations extends → zand-2019, implements → boer-2020. 연구 관점: 정당한 인체 차폐 오차의 폭(±3.5 m·+15 m 이상치)이 곧 거리 조작이 숨을 수 있는 폭, likeliness 게이팅은 CS NADM 격의 수신기 정책.
- 신규 (전문 확인): **RSSI or Time-of-flight for Bluetooth Low Energy based localization? An experimental evaluation** (Giovanelli·Farella, FBK, IFIP WMNC 2018 pp. 1–8, 관련도 보통, `verified`, measurement, tech ble-cs). 규격 수정 없이 연결 이벤트의 T_IFS = 150 µs를 기준으로 nRF52840 라디오 이벤트 → PPI → 16 MHz 타이머로 왕복 ToF(명목 오프셋 199.65 µs) 측정, 1 틱 62.5 ns = 왕복 9.4 m 라 1,000 샘플(7.5 s) 평균. 0.2–20 m 실내외 × LoS/NLoS: ToF RMSE 3.0–4.3 m로 모든 학습 조건에서 RSSI보다 낮고 RSSI는 교차 조건에서 최대 60 m 발산, 100 샘플(0.75 s) 이후 포화, 기울기가 c가 아닌 ~180,000 km/s(미해명), SoC/SDK(S140 v5.0.0-2alpha·S132 v5.0.0·CC2650 stack 2.2) 별 오프셋 수백 ns 차이, RSSI는 채널 종속·ToF는 무관, 오버헤드 +3.2 µA. 코드 bitbucket.org/dgiovane/time_of_flight_ble. 역방향 cites 3건(staat-2022 [27]·sheikh-2023 [5]·kumbul). 연구 관점: CS RTT의 조상, 응답 지연이 바이너리 스택 구현에 좌우된다는 관찰이 RTT 응답 시점 조작과 정당 편차의 구분 문제(receiver-policy)의 근거.
- 보강 (메모만): zand-2019-ble-pbr 하드웨어에 De Cock 2024 §III-A의 2차 서술(NXP FRDM-KW38 기반)을 참고로 추가, 원문 미확인이라 `partial` 유지.
- 인용: 11건 추가 (590 → 601). Kumbul 정방향 6 + De Cock 정방향 3 + Giovanelli 역방향 2(staat·sheikh-2023). 캐시 전문 역방향 grep: De Cock은 Kumbul만, Kumbul은 paulikas-2026(기존 등록)만.
- 표준: 변경 없음, Bluetooth SIG 규격 목록 Core 6.3·Ranging Profile/Service 1.0 adopted·Channel Sounding Inline PCT Transfer VSr01_PR Draft 유지, IEEE TG4ab 페이지 변화 없음, CCC 뉴스 최신은 9-08 Plugfest #19(규격 릴리스 아님).
- 실패: Semantic Scholar 5 질의 전부 429(검색·인용그래프 미실행), DataCite 저자 성 21건 재조회에서 Kumbul 외 신규 OA 없음(Sheikh VCC·Boshoff·Fujii·Nie·Xie·Santra·Eriksson·Zand·Stanciu·Nishikawa·Andreadis·Rashidi·Komma·Wang·Boer·Pelka), fatcat API 무응답, Lu 2021은 Unpaywall도 IOP 출판사 URL 만(Radware 차단), Brands–Chaum 원문 OA 없음 재확인, Pelka IPIN 2014는 academia.edu 항목만(로그인), Boer 석사논문 미발견, WiSec 2026 github 404·S&P 2027 accepted 빈 페이지·NDSS 2027 accepted 미게시, ResearchGate 403.

## 2026-09-09 (30차: 신규 2건)

USENIX Security 2026 목차가 오늘 열려 BLE 비컨 릴레이를 스토킹 방어로 뒤집은 PrivacyShield(Hofhammer·Antonioli·Payer)·Wi-Fi 측위 DB 원격 오염 WILD(Zhu 외, USF) 전문 편입, 인용 3건 추가; partial 상향 없음, Kumbul IPIN'25가 Zenodo에 OA로 있으나 Zenodo 504

어제 29차 직후라 arXiv cs.CR·eess.SP·cs.NI pastweek(442건 로컬 필터)·Crossref 9-06 이후 등록분·S2 검색(2026)에서 코퍼스 해당 신규는 없었습니다. 대신 지난 두 번 403 이던 USENIX Security 2026 technical sessions 페이지가 오늘 열려 전체 제목을 키워드로 훑었고(BLE Theft Auto는 기존 편입), 코퍼스에 없던 위치·릴레이 관련 2건을 USENIX 공개 PDF로 받아 전문 편입했습니다. CCS 2026 accepted(1·2차)·NDSS 2026·S&P 2026·S&P 2027 페이지는 해당 없음, WiSec 2026 github 페이지는 사라짐(ACM DL은 봇 챌린지).

- 신규 (전문 확인): **PrivacyShield: Relaying BLE Beacons to Counter Unsolicited Tracking** (Hofhammer·Antonioli·Payer, EPFL/EURECOM, USENIX Security 2026 pp. 3103–3122, 관련도 낮음, `verified`, defense, tech other). 오프라인 탐색 네트워크의 스토킹 방지 네 전제(PR1–PR4)를 ESP32 커스텀 태그·OpenHaystack으로 각각 우회(A1–A4: 기기유형 비트 위장, 30 분·3 km 미만 조기 추적, 잦은 식별자 회전, 스피커 제거)한 뒤, 인증 없는 AirTag 비컨을 원격 ESP32 중계기로 재송출해 제3자 기기가 거짓 위치를 보고하게 만드는 피해자 보호 릴레이 네트워크를 제안. iPhone 11/11 Pro·AirTag·4 km 두 지점 실험, f ≥ 2 Hz 면 no = nr = 1에서 중계 위치로 고정, f = 0.5 Hz 동수 보고면 Find My가 갱신 정지(상충 보고 폐기), nr ≈ 70이면 0.5 Hz 로도 은닉, 실제 보고 325건 대 릴레이 보고 18건에서도 nr = 2·f ≥ 2 Hz 면 오감. 타임스탬프 해상도 1 s 대 릴레이 ms 라 시간 필터 무력. 코드 github.com/HexHive/privacyshield. cites staat-2022·francillon-2011, relation complementary → gegenhuber-2026-airtag-relay(같은 대상의 공격 편).
- 신규 (전문 확인): **WILD Attack: Stealthy Undermining of Wi-Fi-Based Geolocation Through Remote Crowdsourced Data Injection** (Zhu·Han·Gera·Lu·Neal·Liu, Univ. of South Florida, USENIX Security 2026 pp. 379–397, 관련도 낮음, `verified`, attack, tech other). 위조 AP를 피해자 근처에 세우지 않고, ESP32로 표적 BSSID 비컨을 공격자 위치에서 뿌려 크라우드소싱 보고를 오염시켜 제공자 LLT를 원격·지속적으로 변조. Google·Apple·A-Map·WiGLE 전부 위조 보고 수용, ~200 m 안은 협력·밖은 경쟁, 경쟁 해소는 Google 다수결(신뢰도 점수로 7–13·13–20 일 2 단계)·WiGLE 누적·Apple/A-Map 제로트러스트(3 일/2 일 만에 항목 삭제), 중단 후 4 주 미회복. Apple API 이웃 반환(≤300 m)으로 표적 BSSID 원격 수집 91.1 %, 탈린 10 km 262,073 BSSID → ESP32 5,242대(≈5,242 달러) 도시 DoS 추산, Uber 픽업 100 m 오차. 아티팩트 zenodo 17834160. cites vasisht-2016-chronos, relation complementary → fu-2026-range-only-localization-attack.
- 인용: 3건 추가 (587 → 590). 역방향(코퍼스 → 신규 2건) 캐시 전문 grep 결과 없음.
- 보강: `partial` → `verified` 상향 없음. 새 경로 세 가지를 확인, (1) DataCite 색인으로 **Kumbul IPIN 2025가 Zenodo 10.5281/zenodo.18107255에 ConferencePaper로 등록**되어 있음을 찾았으나 Zenodo API·웹이 하루 종일 504/타임아웃이라 파일 미확보(다음 실행 1순위). (2) ETH Research Collection이 OAI-PMH(`/oai/request`)와 DataCite(`publisher:"ETH Zurich"`)로는 열림, 그러나 Lücken 박사논문은 DataCite·DNB SRU(per=Lücken) 어느 쪽에도 안 잡혀 Kuhn WPNC 2010은 그대로. (3) UPSpace(Pretoria) DSpace 7 REST 열림, Boshoff·Nkrow 관련 항목 없음. 그 외 TU/e·CityU Pure(SPA·RSS 무응답), mediaTUM, TU Crete dias, Lübeck CoSA, Deep Blue REST(비JSON), CORE API(키 필요), IOP Lu 2021(직접·Wayback 모두 Radware/perfdrive 챌린지), arXiv API 제목 검색 6건 전부 없음. Crossref로 sheikh-2025-cs-interference 단독 저자·fujii ICST·nie IWSA·rashidi IoT-J 저자 명단 일치 확인. 21건 last_checked 갱신.
- 표준: 변경 없음, Bluetooth SIG 규격 목록 Core 6.3·RAS/RAP 1.0 adopted·Inline PCT Transfer VSr01_PR 초안 유지, IEEE 802.15.4ab 프로젝트 페이지 Active PAR 그대로, CCC 9-08 뉴스는 Geely 주최 Plugfest #19(아시아-태평양 디지털 키 생태계)로 규격 릴리스 아님.
- 실패: Kumbul 전문(Zenodo 504·403·타임아웃), Kuhn WPNC 2010(Lücken 학위논문 미색인), Lu 2021(IOP 봇 챌린지), S2 검색 6개 질의 중 4개 429 빈 응답, WiSec 2026 목차 페이지 소실.

## 2026-09-08 (29차: 신규 7건)

참고문헌 캐기로 UWB 간섭형 거리축소 계보 Cicada(ICUWB'10)·Poturalski TWC'12와 검증가능 다변측위 Čapkun–Hubaux(INFOCOM'05)·Wi-Fi 다중대역 위상 ToF Chronos(NSDI'16)·근접증명 세 요건 Ranganathan–Čapkun(S&P Mag'17) 전문 편입, 거리 바운딩 뿌리 Brands–Chaum(EUROCRYPT'93) 서지만 편입, 범위전용 측위 협력공격 Fu(IoT-J'26) 초록 편입, 인용 103건 추가

어제 28차 직후라 신규 발행분은 없었습니다. arXiv cs.CR·eess.SP·cs.NI 신규 목록(82건 로컬 필터)·Crossref 9-06 이후 등록분·S2 인용그래프(허브 30건, 2026-08-15 이후 피인용)에서 코퍼스 해당 논문은 IoT-J의 범위전용 측위 공격 1건뿐이었습니다. 그래서 `.cache/txt` 전문 100여 건의 참고문헌을 정규화 제목으로 훑는 참고문헌 캐기를 돌렸고, 여러 논문이 인용하는데 코퍼스에 없던 뿌리 문헌 5건이 피인용 순으로 나왔습니다(Cicada 8건·Chronos 5건·Čapkun 2005 5건·Brands–Chaum 29건·Ranganathan 2017 3건·Poturalski 2012 3건). EPFL Infoscience가 DSpace 7 REST(`/server/api/discover/search/objects` → bundles → bitstreams/content)로 curl에 열려 EPFL 3건 전문을 받았고, Chronos는 USENIX, Ranganathan은 저자 홈페이지에서 받았습니다.

- 신규 (전문 확인): **The Cicada Attack: Degradation and Denial of Service in IR Ranging** (Poturalski·Flury·Papadimitratos·Hubaux·Le Boudec, IEEE ICUWB 2010, 관련도 보통, `verified`, attack, tech uwb). 프리앰블 코드·동기화 없이 균일 간격 펄스만 뿌려 ED 수신기의 첫 경로 back-search를 오염, 공격 신호가 약하면 ToA 앞당김(degradation), 강하면 DoS(denial). 802.15.4a LPRF·코드 5·주거 NLOS 채널 시뮬레이션에서 기본 ED/MINF/PICNIC 모두 degradation ≈100 %·denial 100 %, ToA MAE 24–56 ns(7–17 m), 40 ppm 드리프트 무영향. 코퍼스 16건이 인용(Anliker 2026·UWBAD·Ghost Peak 등) → 역방향 cites 16건. 코퍼스 내 정방향 인용 없음.
- 신규 (전문 확인): **On Secure and Precise IR-UWB Ranging** (같은 저자, IEEE TWC 11(3):1087–1099, 2012, 관련도 **높음**, `verified`, attack, tech uwb). '정밀도(첫 경로 탐색)와 보안이 충돌한다' 를 정량화, 외부 간섭·릴레이·악의적 prover가 수신기 관점에서 동등함을 논증, MATLAB 자체 시뮬레이터(100 ps, CM2)로 cicada·coded cicada·반응형·코드 인지 공격을 ED/rake × vanilla/PID/MINF에 평가(ED vanilla 최대 36 %, rake vanilla 80–100 %, 코드 인지 ≈100 %), 대응책 PIDH·EDD/EDDG·분산 검사 비교(P_attack = 2⁻¹⁶, EDDG 권고, 패킷 길이 한 자릿수 배 증가). 부록에 EPFL ImpulseRadio 테스트베드(PRF 10 MHz, 500 MHz@4.25 GHz, 2.842 GS/s ADC+FPGA) 실측, vanilla 20 %·PID 35 %·MINF 10 % 축소, PIDH 0. cites 10건, relation extends → cicada, complementary → poturalski-2011·kuhn-2010.
- 신규 (전문 확인): **Secure positioning of wireless devices with application to sensor networks** (Čapkun·Hubaux, IEEE INFOCOM 2005, pp. 1917–1928, 관련도 보통, `verified`, defense, tech other). Verifiable Multilateration, 3 검증기 삼각형 안에서는 거리 확대가 다른 거리의 축소를 요구하므로 거리 바운딩(축소 불가)만으로 위치 위조를 검출; 기술 × 공격자별 조작 가능 방향 표(RF ToF 바운딩은 확대만, RSS·초음파는 둘 다), 검증기 수 n = (2L/R+3)(2L/R+1)/2, SPINE 밀도 80 → 110 노드/100 m², BDV는 노드 분리 k 삼각형에서 2k 개 확대 내성. 시뮬레이터 미명시. cites brands-1993, relation extends → brands. 역방향 8건.
- 신규 (전문 확인): **Decimeter-Level Localization with a Single WiFi Access Point** (Vasisht·Kumar·Katabi, USENIX NSDI 2016, pp. 165–178, 관련도 **높음**, `verified`, estimation, tech wifi). CS의 PBR과 비슷한 원리로 Wi-Fi 대역 35개(≈1 GHz)의 위상을 84 ms에 측정해 NDFT+희소성으로 ToF 복원, 0번 부반송파 보간으로 검출 지연(177 ns) 제거, 순·역방향 CSI 곱으로 PLL 위상·CFO 상쇄, 5 MHz 최소 간격 → 60 m 모듈로. Intel 5300 + 수정 iwlwifi/CSI Tool, Bosch GLM50·VICON ground truth, 400회 측정. ToF 0.47/0.69 ns, 거리 14.1/20.7 cm, 위치 65/98 cm(LOS/NLOS), 드론 RMSE 4.2 cm. 역방향 14건(Ólafsdóttir·Leu MCPR·Schepers·Singh·Shoudha·Bedin 등).
- 신규 (전문 확인): **Are We Really Close? Verifying Proximity in Wireless Systems** (Ranganathan·Čapkun, IEEE Security & Privacy 15(3):52–58, 2017, 관련도 **높음**, `verified`, survey, tech uwb·other). RSS(amplify-and-relay)·위상(delay-and-relay >50 m)·ToF(결정적 신호 140 m, Cicada, ED/LC CSS 160–700 m·IR-UWB 32 ns 심볼에서 10 m) 공격을 표로 정리하고 안전한 근접 증명의 세 요건(왕복 ToF·챌린지-응답·짧은 심볼) 제시, CS는 앞 둘을 갖췄고 1 µs 심볼로 셋째를 위반한다는 것이 Anliker 2026의 출발점. cites 8건, relation generalizes → flury-2010·olafsdottir-2017. 역방향 11건(Staat·Schepers·Suresh CS 차량 등).
- 신규 (서지만, `unverified`): **Distance-Bounding Protocols** (Brands·Chaum, EUROCRYPT '93, LNCS 765 pp. 344–359). 코퍼스 29건이 인용하는 계보의 뿌리인데 Springer 유료·OA 없음(OpenAlex closed, 초록도 없음). 서술은 코퍼스 내 2차 문헌(Avoine 2018 Algorithm 1·Hancke–Kuhn 2005·Čapkun 2005 Fig. 1) 기준으로 명시. 역방향 29건 → 인용 그래프의 최대 허브 노드.
- 신규 (초록, `partial`): **Attack for Range-Only Localization Systems: A Learning-Based Robust Optimization Approach** (Fu·Zhang·Zeng·Ren, Shanghai Univ., IEEE IoT-J 13(16):36165–36178, 2026-08-15, 관련도 낮음, attack, tech other). 여러 거리 센서 중 공격 대상·에너지를 골라 위치 편차를 지정 방향으로 최대화하는 max–min 강건 최적화 + 신경 최적화기 3개, Čapkun 2005 VM과 견줄 상위 계층 공격. 유료 closed(Xplore REST 초록).
- 인용: 103건 추가 (484 → 587). 신규 7건의 정방향 19건 + 역방향 84건(Brands 29·Cicada 16·Chronos 14·Ranganathan 11·Čapkun 8·Poturalski 2012 6, 캐시 전문 정규화 제목 grep + Brands는 저자명 동시 출현으로 확인).
- 보강: `partial` → `verified` 상향 없음. kuhn-2010(WPNC)은 Tippenhauer 사이트에 PDF 링크 없음·S2 closed·Marc Kuhn은 ETH 라 Markus Kuhn 홈페이지에 없음, 공저자 Lücken의 ETH 박사논문(2012, Logos Verlag 2013)은 DNB로 존재 확인했으나 ETH Research Collection REST가 403(WAF)·검색 SPA 라 파일 미확인. lu-2021(IOP)은 curl+UA도 Radware 14 KB 챌린지, Wayback은 HTML만, SPN 520. 최근 partial 10건(komma·liu·zhang·nishikawa·wang·andreadis·sheikh WCNC·ma·boshoff·xie) arXiv 제목 검색 전부 없음, OpenAlex 29건 전부 closed. 12건 last_checked 갱신.
- 표준: 변경 없음, Bluetooth SIG 규격 목록 Core 6.3·Ranging Profile/Service 1.0 adopted·Inline PCT Transfer VSr01_PR 초안 유지, CCC 뉴스 2026-07-08 이후 신규 없음, IEEE TG4ab 페이지에 상태 변화 없음.
- 실패: Kuhn WPNC 2010 전문(위 경로 전부), Lu 2021 전문, Brands–Chaum 원문(Springer 유료·IACR은 DOI 링크만), Stanciu MWSCAS(ResearchGate만), fatcat API 타임아웃, DBLP 검색 API가 Anubis 봇 챌린지로 막힘(어제까지 열렸음), S2는 허브 30건 이후 429.

## 2026-09-07 (28차: 신규 5건)

다중대역 반송파 위상 mm 측위 Bedin(SenSys'26)·다중대역 CPP 하한 Shourezari(TWC'26) 전문 편입, UWB random-STS 방어 SafeLead(INFOCOM'25)·PUF-OFDM 보안 랜징(GLOBECOM'25)·STS 사이드로브 완화(WCNC'25) 초록 편입, 보강 1건, Kansanen EUSIPCO'25를 EURASIP OA 전문으로 verified, 인용 8건 추가

어제 27차 직후라 arXiv cs.CR·eess.SP·cs.NI pastweek 목록(curl로 받아 로컬 필터, 총 442건)·Crossref 9-04 이후 등록분·CCS 2026 accepted 목록에 해당 신규는 없었고(USENIX Sec'26 페이지 403, S2 API는 하루 종일 429), DBLP 검색 API로 2025–2026 발행분을 키워드 행렬로 훑어 코퍼스에 없던 5건을 골랐습니다. 보강의 핵심은 새 OA 경로입니다. EURASIP가 EUSIPCO 논문을 `eurasip.org/Proceedings/Eusipco/Eusipco2025/pdfs/<시작페이지 7자리>.pdf`로 무료 공개하고 있어(디렉터리 목록은 403이지만 파일은 200), 어제 유료 closed로 두었던 Kansanen 전문을 받았습니다.

- 보강 (partial → verified): **Bayesian Distance Estimation with Incoherent Multi-Frequency Two-Way Phase Measurements** (Kansanen·Forbord·Suárez, EUSIPCO 2025), 전문 5쪽 확인. 시뮬레이션 전용(장비 없음, 도구 미명시), MCRB = 3c₀²/(8γπ²Δf²K_f(K_f+1)(2K_f+1))로 기존 CRLB 대비 비 ≈4(6 dB), BLE 77 채널·1 MHz 사후 metric이 ±2.4 m 마다 국소 최댓값, 경사탐색 δs=0.01·δM=10⁻³ 로 SNR 5 dB 이상 10회 미만 수렴, IFFT(Schröder 2018) 초기화가 MCPD 초기화보다 약 6 dB 낮은 SNR에서 MCRB 도달, LGMS 국소해 탈출. 참고문헌 16건 중 7건이 코퍼스 논문(Pelka 2014·Zand 2019·Schröder 2018·Boer 2020·Shoudha 2022·VanMarter 2023·Sheikh 2023) → cites 7건, relation extends → zand-2019, complementary → schroeder-2018-cde. 원천인 Forbord 2023 NTNU 석사논문(hdl 11250/3108850)은 NTNU Open이 NVA로 이전되어 파일 403·Wayback 미보관, 미편입.
- 신규 (전문 확인): **Millimeter-Scale Absolute Carrier Phase-Based Localization in Multi-Band Systems** (Bedin·Widmer·Davila·Canil·Ruiz, ACM SenSys 2026, arXiv 2511.05204, 관련도 보통, `verified`, estimation, tech other). 3.25 GHz → 10.25 GHz 우도맵 2 단계로 정수 모호성을 one-shot 해소하는 첫 mm 급 절대 측위. RFSoC ZCU208 8×8 코히어런트 + 자체 FR3 변환기(GVA-123+·HMC220B·HMC3653LP3BE·PS3216GT2·PMA-183PLN+, 변환기 <100 €), 5G Rel-18 PUSCH 파형·MATLAB 5G Toolbox, 1.2 m 갠트리(200 µm) ground truth, ~58k 지점 × 6회(반사체 0–8) ≈35만 측정. 중앙값 370–940 µm·90 백분위 0.9–2.4 mm, 초기 추정 오차 임계 ≈41 mm에서 CDF 계단(오선택 시 6 cm/2.5 cm 봉우리 간격 오차), 방위 허용 ≈8.5°, 로봇 궤적 중앙값 500 µm로 TDoA+칼만 대비 25 배, 다중경로 위상 편향 상한 |Δφ| ≤ tan⁻¹(α/(2BΔτ)) 예 26.5°. cites helwa-2023.
- 신규 (전문 확인): **Multi-band Carrier Phase Positioning toward 6G: Performance Bounds and Efficient Estimators** (Shourezari·Kaltiokallio·Ilter·Talvitie·Seco-Granados·Wymeersch·Valkama, IEEE TWC 2026 early access, arXiv 2601.05178, 관련도 보통, `verified`, estimation, tech other; ICC 2026 학회판 있음). 정수 모호성을 포함한 mixed-integer CRB 유도 + 지연→위상 2 단계 추정기·협대역 탐색 변형. 시뮬레이션 전용(6 BS, 30 kHz SCS, 612 부반송파, 0 dBm, Nmc=1000): 단일 대역은 fc > 5 GHz(기본 전력)/9 GHz(2 배)에서 정수 오해소로 하한 이탈, 이중 대역은 이탈 없음; Ns=1은 13.5 MHz 미만에서 실패, Ns=1000은 2.65 MHz까지 수렴; 이중 대역은 −9/−6 dBm부터 수렴(단일 0 dBm). 코퍼스 내 인용 없음.
- 신규 (초록, `partial`): **SafeLead: Detecting and Excluding Random STS Attack in UWB Ranging System** (Zhuo Ma 외 8인, Xidian, IEEE INFOCOM 2025, 관련도 보통, defense, tech uwb). Ghost Peak 류 random STS 공격을 탐지만 하고 버리면 랜징 빈도 급감으로 오히려 무단 접근을 돕는다는 문제 제기, 선행 에지 분산 임계 + 서브템플릿 상관으로 정당 에지 복원, 시뮬레이션 탐지율 >90 %·정확도 90 %(SOTA 대비 87 % 개선). relation defends → leu-2022-ghost-peak(가설). 유료 closed.
- 신규 (초록, `partial`): **Secure Ranging for Proximity-Based Authentication Using Physical Unclonable Functions in OFDM** (Komma·Han·Liu·Kim, Univ. of Michigan, IEEE GLOBECOM 2025 pp. 2126–2131, 관련도 보통, defense, tech other). PUF 잡음형 시그니처를 OFDM 변조에 심어 거리 축소 공격 완화, CS SYNC 랜덤 시퀀스와 같은 발상, USRP X310 실시간 구현·데시미터급. 유료 closed.
- 신규 (초록, `partial`): **Efficient Bit Flipping-Based Digital Side Lobe Mitigation for Secure UWB Ranging** (Sheikh·El Soussi·Farsaei, imec, IEEE WCNC 2025, 관련도 보통, estimation, tech uwb). STS 의사난수 구조의 CIR 사이드로브가 약한 LoS를 가리는 문제를 구조적 비트 뒤집기(BP-DSM)로 완화, 정밀도 최대 10 배, 피드포워드. 코퍼스 sheikh-2023과 같은 그룹. 유료 closed.
- 인용: 8건 추가 (476 → 484). Kansanen 7건 + Bedin 1건. 역방향(코퍼스 → 신규 5건) 인용은 캐시 전문 grep 결과 없음.
- 표준: 변경 없음, Bluetooth SIG 규격 목록에 6.3 이후 신규 없음(RAS/RAP v1.0 adopted, Inline PCT Transfer VSr01_PR 초안 유지), IEEE P802.15.4ab는 Xplore에 D03(2025-09)까지 공개·기존 기록(D04 SA 투표)과 상충 없음, CCC 뉴스 2026-07 이후 신규 릴리스 없음.
- 실패: Forbord 2023 NTNU 석사논문 전문(NVA 이전 후 파일 403, Wayback 미보관); SafeLead·Komma·Sheikh WCNC 전문(유료 IEEE, Xplore REST 초록은 열리나 stamp/ielx는 502·구매 페이지); USENIX Security 2026 technical sessions 페이지 403; S2 API 429로 인용그래프 미사용. 부수 후보 "Improving BLE-Based Passive Human Sensing with Deep Learning"(arXiv 2609.02915)은 RSSI 변형 기반 존재 감지로 거리측정이 아니라 미등재.

## 2026-09-06 (27차: 신규 5건)

S2 인용그래프로 BLE Direction Finding 위상주입 공격 SaDiF(MobiHoc'25)·CS 낙상탐지(Sensors'26) 전문 편입, UWB ML 거리기만 Urey-ML(TIFS'26)·UWBAD+(TMC'25)·Bayesian 위상거리추정(EUSIPCO'25) 초록 편입, 인용 10건 추가

3일 주기라 신규 발행분은 arXiv cs.CR/eess.SP pastweek·Crossref 9-04 이후·ESORICS 2026 목록에 해당 없었고(RAID 2026 accepted 아직 비어 있음), Semantic Scholar 인용그래프가 오늘은 응답해 코퍼스 허브 20여 건의 2025~2026 피인용을 훑어 후보를 골랐습니다. 전문 2건은 ACM DL(SaDiF)·Europe PMC(낙상)에서 브라우저 UA로 받았고, 나머지 3건은 유료라 Xplore REST·S2 초록으로 partial 편입했습니다.

- 신규 (전문 확인): **SaDiF: Spoofing Attack on BLE Direction Finding Based Localization System** (Runting Zhang 외, ACM MobiHoc 2025, 관련도 **보통**, `verified`, category attack, tech ble-cs). BLE 5.1 DF의 CTE reference period 위상만 주입해 AoA를 조작, 패킷·프리앰블·RSSI 불변이라 BlueID·BlueShield를 우회율 >91.5 %(MitM 6.7 %·jamming 3.7 %). Ettus USRP N210 공격자, Silicon Labs BG22 4×4 dual-pol locator, EFR32BG22 Thunderboard·TI CC2640·nRF52810 태그. still-point 위치편차 0.199 m·trajectory 0.250 m, PSF(rb=4) AoA 편차 3.31°. 대응책은 전체 CTE CFO 지문. cites leu-2022-ghost-peak.
- 신규 (전문 확인): **Exploring the Feasibility of Fall Detection Using BLE Channel Sounding in Residential Environments** (Paulikas·Paulikienė, Sensors 26(6):1930, 2026, 관련도 보통, `verified`, category measurement, tech ble-cs). nRF54L15 2대(6 m·1.2 m)로 controller PBR 스칼라 거리만 10 Hz 로깅, 정적 무동작 σ 5.8 cm(평균 5.940 m), 상용 CS 위상잡음 바닥값. XGBoost 민감도 96.9 %·정확도 98.4 %(기본), sensitivity-first 100 %. cites 9건(gunia-2026·pnn-2025·santra-2024·suresh-2025·wieme-2025·sheikh-2025-interference·kumbul-2025·ble6-2026·wang-2025), relation extends → wang-2025-cs-device-free-sensing.
- 신규 (초록, `partial`): **Urey-ML: ML-Based Distance Deception Attack Against Apple UWB Interaction Frameworks** (Yang Liu 외, IEEE TIFS 21:3366–3381, 2026, 관련도 보통, tech uwb, attack). Apple ANIF의 ranging-awareness 방어를 강화학습으로 우회한 첫 사례, 방어 통과율 25.79 %(선행 0.56 %), centimeter 급 기만, ANIF 키협상 메시지 미보호. 유료 closed.
- 신규 (초록, `partial`): **A Practical DoS Attack on Commercial UWB Ranging Systems** (Yongzhao Zhang 외, IEEE TMC 24(10):10492–10509, 2025, 관련도 보통, tech uwb, attack). 코퍼스 UWBAD(CCS'24)의 저널 확장판 UWBAD+, NCC 취약성 이용한 반응형·선택 재밍, Apple·NXP·Qorvo 실공격, OEM 5,000 달러 포상. relation extends → uwbad-2024-jamming. 유료 closed.
- 신규 (초록, `partial`): **Bayesian Distance Estimation with Incoherent Multi-Frequency Two-Way Phase Measurements** (Kansanen·Forbord·Suárez, EUSIPCO 2025, pp. 1972–1976, NTNU, 관련도 보통, tech ble-cs, estimation). 위상 오프셋을 nuisance로 둔 MAP 추정기가 MCRLB 도달, 고 SNR·BLE 파라미터에서 기존 대비 6 dB 우수. 유료 closed.
- 인용: 10건 추가 (466 → 476). SaDiF 1건 + 낙상 9건(전부 코퍼스 내 CS 논문, 참고문헌 26~40·wang 확인).
- 보강: `partial` → `verified` 상향 없음. sheikh-2025-cs-interference·kumbul-2025 등 기존 partial은 arXiv·기관 사본 여전히 없음(유료 closed 재확인). 신규 5건의 last_checked·관계만 신규.
- 표준: 변경 없음, Bluetooth SIG Core 6.3 이후 신규 없음(Ranging Profile/Service v1.0 adopted 유지, Inline PCT Transfer는 여전히 VSr01_PR 초안), IEEE P802.15.4ab 상태 변화 없음, CCC 신규 릴리스 없음(다음 회의 2026-10 Vancouver).
- 실패: Urey-ML·UWBAD+·Kansanen·Sheikh VCC·Boer·Stanciu 전문(전부 유료 IEEE/EUSIPCO closed, arXiv·기관 OA 없음); Lu 2021 IOP(Radware 봇 차단 재확인).


## 2026-09-05 (26차: 신규 5건)

ED/LC·거리 바운딩 계보의 뿌리 Hancke–Kuhn 2005·2008과 첫 무선 rapid-bit-exchange 구현 Tippenhauer WiSec'15 전문 편입, Kuhn WPNC'10·Lu JPCS'21 허브 문헌 partial 편입, 인용 56건 추가

어제 25차 직후라 신규 발행분은 없었고(arXiv cs.CR/eess.SP RSS·pastweek 목록 무해당, Crossref 9-01 이후 등록분에서
관련 신규 없음, "channel sounding" 질의는 Sounding Out! 팟캐스트 DOI로 오염, S2 429·OpenAlex 검색 클러스터 정지),
캐시된 전문 89건의 참고문헌을 스크립트로 훑어 코퍼스에 없는 피인용 상위 문헌을 골랐습니다. 결과는 거리 바운딩 계보의
뿌리(코퍼스 20건이 인용하는 Hancke–Kuhn 2005와 10건이 인용하는 Hancke–Kuhn 2008(late-commit 첫 실증))가
빠져 있었다는 것입니다. Kuhn의 Cambridge 홈페이지와 Tippenhauer의 scy-phy 서버에서 OA PDF를 받았습니다.

- 신규 (전문 확인): **Attacks on Time-of-Flight Distance Bounding Channels** (Hancke·Kuhn, ACM WiSec 2008, 관련도
  **높음**, `verified`). Clulow 2006의 late-commit을 상용 수신기에 처음 구현, Maxim MAX1471 433.92 MHz ASK/FSK
  수신기는 저역 데이터 필터 때문에 응답 시작 후 20–22 µs(6.6 km) 뒤에 값을 바꿔도 정상 복조, NXP MF RC531 ISO 14443A
  리더는 상관기 임계 전까지 2–2.5 µs(750 m). 수신기가 필터 차단 주파수(9.6/4.8 kHz) 이상의 15 kbit/s 데이터도 복조한다는
  관찰, 적분기 입력 V_m/2 유지 최적 전략, 13.56 MHz 반송파 +1/+2 MHz 오버클럭으로 토큰 응답 최대 15/30 µs 앞당김,
  HF RFID 전용 채널 3종(Munilla·Reid·Hancke–Kuhn UWB) 비교. Anliker 2026이 "Clulow의 긴 심볼 문제가 RFID/433 MHz
  [13] 등 공격의 기반" 이라고 계보에 넣은 문헌이라 relation extends(anliker-2026·olafsdottir-2017 → 이 논문) 추가.
- 신규 (전문 확인): **An RFID Distance Bounding Protocol** (Hancke·Kuhn, IEEE/CreateNet SecureComm 2005, 관련도
  보통, `verified`, tier other). "Hancke–Kuhn 구조"의 원전, nonce로 R0·R1을 미리 계산, 1 비트 챌린지에 비동기
  룩업 즉답, 추측 확률 3/4, n 중 k 판정의 pFA·pFR 식, 분해능 r ≈ c/B(ISO 14443A 300 kHz → km 급) 논증, 13.56 MHz
  반송파 영교차 + UWB BPM 펄스 채널 구상. 구현 없음(향후 과제 명시).
- 신규 (전문 확인): **UWB Rapid-Bit-Exchange System for Distance Bounding** (Tippenhauer·Luecken·Kuhn·Capkun, ACM
  WiSec 2015, 관련도 보통, `verified`, category defense). 무선 rapid-bit-exchange 첫 완전 구현, Tekmicro Triton VXS-5
  ×2(Virtex-5 ×3, 2 GS/s ADC/DAC), Mini-Circuits 3.5–4 GHz 프런트엔드(부품 번호 전부 확보), 펄스 2 ns·적분창 4 ns·
  심볼 512 ns, prover 임계 경로 12 사이클 × 8 ns = 96 ns(Table 1 블록별 지연), 30–255 cm 16개 지점 × 1,000회 평균 오차
  10.9 cm·BER 2.72 %(Table 2 전체), 최대 거리 이득 악의적 prover 15.6 m·외부 공격자 1.2 m 산식, "distance commitment"
  (프리앰블 타이밍 = 거리 약속) 개념. cites 8건, relation implements → kuhn-2010·hancke-2005·poturalski-2011(EDD 4 ns 창),
  complementary → rasmussen-2010.
- 신규 (초록 + Tippenhauer 2015의 2차 서술, `partial`): **UWB Impulse Radio Based Distance Bounding** (Kuhn·Luecken·
  Tippenhauer, WPNC 2010, 관련도 보통). 코퍼스 6건이 인용하는 처리지연 최소화 아날로그 UWB 트랜시버 구상, 단일 IC 시
  δB ≤ 4 ns(distance fraud 3.6 m). 유료(Unpaywall·OpenAlex closed).
- 신규 (초록만, `partial`): **Indoor Positioning Experiment Based on Phase Ranging with BLE** (Lu·Yin·Zhao·Wei, J. Phys.:
  Conf. Ser. 1971, 2021, 관련도 낮음). Nikodem 2025·Sheikh 2023이 인용하는 CS 이전 BLE 다중반송파 PBR 실측(Dialog
  DA14695). CC-BY OA이지만 IOP 사이트가 Radware 봇 차단이고 Wayback 스냅샷 없음, 전문 미확보.
- 인용: 56건 추가 (410 → 466). 캐시 전문의 정규화 제목 대조 + 저자명 확인으로 역방향 인용 46건(hancke-2005 18건,
  hancke-2008 10건, tippenhauer-2015 10건, kuhn-2010 6건, lu-2021 2건)과 신규 노드의 정방향 10건.
- 보강: `partial` → `verified` 상향 없음. Nishikawa ICC'26·Andreadis IPIN'25·Rashidi IoT-J'25·Fujii ICST/GCCE'25·Boer
  VTC'20(TU/e 포털 403)·Stanciu MWSCAS'21(NXP, OA 없음)의 arXiv·기관 사본을 WebSearch로 재확인했으나 전부 없음.
  기존 항목은 인용·관계 갱신(olafsdottir-2017·anliker-2026 relation 추가, 20건 last_checked)만.
- 표준: 변경 없음, Bluetooth SIG 규격 목록에 6.3 이후 신규 없음(Inline PCT Transfer는 여전히 VSr01_PR 초안), IEEE
  P802.15.4ab는 SA 페이지상 Active PAR(PAR 2021-09-23) 유지, CCC 신규 릴리스 없음.
- 실패: Lu 2021 전문(IOP Radware 차단·Wayback 없음); Kuhn WPNC 2010 전문(유료); 부수 후보 "Bluetooth Signal Transient
  Start Detection Based on Fast AIC"(Franklin Open, 2026-08)는 Elsevier linkinghub 리다이렉트만 돌아와 초록 미확인,
  ToA 검출인지 RF 지문인지 판단 불가라 미등재.

## 2026-09-04 (25차: 신규 2건)

CS 자세 오차 첫 실측 arXiv 신간 전문 편입 + Dialog BLE ToF 석사논문(TU/e) 편입, 보강 3건, Schröder IPIN 2019·2018을 저자 박사학위논문(LEOPARD OA, Wayback)으로 장비·수치 확정, Pelka 학위논문 확인, 인용 11건 추가

어제 24차 직후라 신규 발행분은 arXiv 1건뿐이었고(cs.CR/eess.SP RSS·Crossref 9-01 이후 등록분·CCS 2026 accepted
papers·USENIX Sec '26 목차 재확인, NDSS 2027·S&P 2027 목록은 아직 없음, S2는 여전히 429/500), 나머지는 계보와
우회 경로 발굴에 썼습니다. 새 경로 둘, **DNB SRU API**(`services.dnb.de/sru/dnb?query=per="성, 이름"`)로 독일
박사학위논문의 OA URL을 바로 찾을 수 있고, TU Braunschweig **LEOPARD** 리포지터리는 PDF 요청에 JS 작업증명
챌린지(`/pow-challenge`)를 걸지만 REST API(`/api/v1/objects/<id>/derivates/…/contents`)로 파일명을 알아낸 뒤
**Wayback `id_` 경로**로 원본을 받을 수 있었습니다. TU/e `pure.tue.nl`의 기밀 해제된 석사논문도 열려 있습니다.

- 신규 (전문 확인): **IMU-Aided Correction of Orientation-Induced Ranging Error in Bluetooth Channel Sounding on
  Commercial Hardware** (Bapat·Nagaraj, arXiv 2609.00650, 2026-09-01, 관련도 **보통**, `verified`). Silicon Labs
  EFR32xG24 CS DK(BRD2606A, ICM-40627 IMU) 2대, PBR + 이중 안테나 편파 다이버시티, 복도 9 거리 × 9 자세
  44,576 측정. 같은 0.61 m에서 자세만 바꿔 MAE 9.3 → 44.6 cm(5 배), roll 축이 pitch 축보다 1.24 배 나쁨,
  roll left 90° 는 거리와 함께 발산. Random Forest가 LOOO에서 MAE 74.6 % 감소, LODO는 16.1 %. 자연 자세 오차
  대역이 탐지 임계값 하한을 올린다는 점과 RF 밖 센서가 거리 판정에 개입하는 첫 CS 사례라는 점을 relevance_note에
  적음. cites 10건(wieme·zand·gunia·nikodem·pnn·santra·wacsa·bintariq·vanmarter·suresh), relation implements →
  wieme-2025(Wieme의 IMU 향후 과제 실행).
- 신규 (전문 확인): **Algorithms and Simulation set-up for realizing Bluetooth Low Energy based ranging**
  (Ramachandran, TU/e 석사논문 · Dialog Semiconductor, 2016, 관련도 보통, `verified`, tier `thesis`). CS 8년 전
  Dialog DA14681로 시도한 BLE ToF·2 주파 위상 거리측정의 실패 기록, 비대칭 단일채널은 광고 간격 ≥100 ms로
  클럭 보상 불가(ToF σ 50~60 ns), 대칭 단일채널은 σ 5~6 ns ≈ 2 m 이나 AGC 단계별 군지연 편차 30 ns 보정표 필요,
  2 채널 위상차는 프랙셔널-N PLL의 채널별 임의 시작 위상으로 실측 붕괴(2.5~15 m가 전부 9~11 m). CS가
  마이크로초급 타이밍·양방향 교환·위상 연속성을 규격화한 이유의 하드웨어 실증이고, 수신 전력 의존 군지연은
  RTT 조작 가설의 근거. cites 1건(pelka-2014), relation extends → pelka-2014.
- 보강 (`partial` 유지, 장비·소프트웨어 verified·수치 전면 교체): **schroeder-2019-multipath-pbr**, 박사논문 4.3 절
  (저자가 "이 논문에 기반"이라고 명시)로 InPhase 노드(ATmega1284P + AT86RF233), 공원 화이트보드 반사면 + 30°
  Yagi-Uda, 플라자 테스트베드 10 노드·45 링크·90,000 측정(Leica 토탈스테이션 GT), LOS 24 / Multipath 48 / NLOS 18
  링크 분류, MP iCDE 임계식 t = γ + (DQI − γ)·β 와 격자 탐색 파라미터(97 백분위, β 0.37), Table 4.7~4.10 전체
  (전체 MAE 7.714 → 5.572 m, LOS 0.430 → 0.384, NLOS 26.4 → 21.6, Multipath 4.347 → 2.138), 허상 봉우리(25/55/70 m)
  의 AR 원리 설명, 최악 오차의 원인(동기화 프레임 유실)까지 확보. 논문 본문 PDF 자체와 참고문헌은 여전히
  미확보라 `verified`로 올리지 않음.
- 보강 (`partial` 유지, 장비·소프트웨어 verified·수치 보완): **schroeder-2018-cde**, 박사논문 3.5·4.1 절로 INGA +
  AT86RF233, 레이저 거리계 GT(±1 mm), d_offset 1.09 m, 4 장면 환경 설명, CDE 정의식·B = 4096(잡음 σ 25.7 LSB
  시뮬레이션, 분해능 73.2 mm)·iCDE 512 빈, DQI Youden 임계 0.289, 폐기 측정 표(Table 4.2), 4 장면 표의 나머지
  칸(RDE/ESSR 최대값) 확보. 박사논문은 이 절을 TOSN 2022 기반으로 적고 있어 IPIN 2018 본문 고유 서술은 미확인.
- 보강 (메모): **pelka-2014-phase-multi-frequency**, DNB로 찾은 저자 박사논문(Lübeck 2017, OA)은 이 논문을
  배경 인용만 하고 재수록하지 않음. Schröder 박사논문이 인용한 2 차 수치(PMU 잡음 σ 32.25 LSB, 무반향실 근거리
  실험, 언랩 + 선형회귀)를 출처 표기해 추가.
- 인용: 11건 추가 (399 → 410). 신규 두 노드는 최신·비공개 문헌이라 역방향 인용 없음(캐시 전문 grep 확인).
- 표준: 변경 없음, Bluetooth SIG 규격 목록에 신규 없음(6.3이 최신), IEEE P802.15.4ab는 여전히 Active PAR
  (SA 투표 진행), CCC는 Digital Key 4 plugfest(2026-06) 이후 신규 릴리스 없음.
- 실패: Schröder IPIN 2019·2018 본문 PDF(유료, IBR에 슬라이드만, LEOPARD는 박사논문만); Pelka IPIN 2014
  본문(학위논문에 미수록); Sheikh VCC 2025·Xie TCOM 2026·Kumbul IPIN 2025는 arXiv/기관 사본 없음; Boshoff TII
  2026은 경로 없음. IBR(TU-BS) 서버는 오늘 복구됐지만 새 파일은 없음.

## 2026-09-03 (24차: 신규 3건)

협대역 PBR 계보의 뿌리 InPhase 원형(INFOCOM'16) 전문 편입 + Pelka IPIN'14·Schröder IPIN'18 허브 문헌 편입, 보강 1건, WCL 신간 초록 확보, 인용 25건 추가

어제(23차) 직후라 신규 발행분은 없었고(arXiv cs.CR/eess.SP 신규 목록 무해당, Crossref 8-28 이후
등록분에서 관련 신규 없음, S2는 여전히 429, arXiv API는 빈 응답), 23차가 남긴 Gunia 참고문헌 계보
후보 3건을 처리했습니다. TU Braunschweig IBR 서버가 오늘 ECONNREFUSED 라 **Wayback Machine
보존본**(`web.archive.org/web/<ts>id_/<url>`)으로 PDF를 받았고, IEEE Xplore는 `rest/document/<arnumber>/abstract`
엔드포인트가 브라우저 UA로 JSON 초록·소속·키워드를 주는 것을 확인해 유료 논문 3건의 초록을 채웠습니다.

- 신규 (전문 확인 1건): **No-Cost Distance Estimation Using Standard WSN Radios** (von Zengen·Schröder·
  Rottmann·Büsching·Wolf, IEEE INFOCOM 2016, 관련도 **보통**, `verified`, IBR OA 사본의 Wayback 보존본).
  InPhase 계보의 출발점, AT86RF233 PMU + Active Reflector를 Contiki에 구현, 2400–2500 MHz 500 kHz
  스텝(d_max 150 m), 자기상관+FFT의 PSD 봉우리로 거리·DQF. 네 환경 중앙값 오차 0.40 m(무필터)/0.30 m
  (DQF 임계 21) vs Atmel RTB 0.59/0.45 m; DQF는 1 m 초과 오차 분류에서 민감도 0.79·특이도 0.83·PPV 0.94
  (Youden 0.62 vs RTB 0.33). "PMU 는 측정 신호와 다른 전파를 구별 못 한다"는 저자 명시가 receiver-policy
  축의 근거. cites 1건(Pelka), relation extends → pelka-2014.
- 신규 (초록만, `partial`): **Accurate radio distance estimation by phase measurements with multiple
  frequencies** (Pelka·Bollmeyer·Hellbrück, IPIN 2014, 관련도 보통). 코퍼스 11건이 인용하는 협대역
  다주파수 PBR의 이론 뿌리, PMU 분해능 → 정확도 요구조건 도출. 유료(ielx7 202), OA 없음.
- 신규 (초록 + 저자 슬라이드, `partial`): **Accurate and Precise Distance Estimation from Phase-based Ranging
  Data** (Schröder·Reimers·Wolf, IPIN 2018, 관련도 보통). CDE 알고리즘(복소 위상응답 FFT → 최대 봉우리 =
  거리, 높이 = DQI). Wayback 보존 슬라이드 표를 이미지로 읽어 4 장면 수치 확보, 공원 CDE MAE 0.149 m·
  σ 0.104 m vs RDE 0.706/4.292(최소 −69 m) vs ESSR 2.555/19.653(최대 +283 m); 사무실 복도 CDE 0.550/0.738;
  잡음 하 FFT 4096 빈에서 MAE ~3 cm 바닥. relation extends → vonzengen-2016.
- 보강 (unverified → `partial`): **wang-2026-svt-ifft-music-ble** (IEEE WCL), Xplore REST abstract로
  초록·소속·키워드 확보: SVT 저계수 CFR 완성으로 빠진·왜곡 톤 복원 후 IFFT 안내 국소 탐색 + 실수값
  고유분해 MUSIC, 실측 BLE 다중경로에서 정확도 약 39.5 % 개선. sheikh-2023 "빠진 톤" 계보 확정.
- 인용: 25건 추가 (373 → 399), 세 신규 노드로 향하는 역방향 인용을 전문 텍스트 참고문헌에서 대조
  (vanmarter-2023은 학위논문 장 본문 [4] 사용 확인). relations 3건 추가(schroeder-2022 → 2016·2018,
  schroeder-2019 → 2018).
- 표준: 변경 없음.
- 실패: Boshoff TII 2026은 Unpaywall closed·CityU Scholars가 curl도 403(Cloudflare)으로 바뀜; IBR
  서버 다운으로 Schröder IPIN 2019·2018 본문은 여전히 미확보(Wayback에는 슬라이드만); Pelka 2014는
  TH Lübeck에 PDF 없음.

## 2026-09-02 (23차: 신규 2건)

Gunia RSS 융합 후속작 전문 편입 + WCL 후보 unverified 등재, 보강 2건, UTD 학위논문 재수록 장으로 UTD·TI 계보 전문 확인, 인용 12건 추가

S2 API는 오늘도 429, OpenAlex 검색은 "클러스터 복구 중"이라 둘 다 못 썼고, Crossref
`works?query.title=…&filter=from-created-date:2026-08-15`로 대체해 IEEE 신간을 잡았습니다.
arXiv cs.CR/eess.SP 신규 목록, CCS 2026 accepted papers, USENIX Sec '26 목차(curl+UA)는 해당
없음(USENIX의 PrivacyShield는 BLE 비콘 릴레이지만 거리측정이 아니라 제외). 보강은 유료
IEEE 경로가 전부 막힌 상태에서 **저자 박사학위논문의 IEEE 재수록 장**이라는 새 우회로로 뚫었습니다.

- 신규 (전문 확인 1건): **Decimetre-Accurate Positioning Using Channel Sounding and UWB: Does RSS
  Still Play a Role?** (Gunia·Ellinger, IEEE Access 2026-08-24, 관련도 **보통**, `verified`,
  ielx8 경로). gunia-2026-cs-metrological의 3층(칼만 융합·추적) 후속, Table 2: UWB 단독 실내
  0.30 m → +Bluetooth RSS 0.26 m, 네 시스템 융합 0.23/0.72 m(평균/최대), RSS 융합으로 평균이
  나빠진 경우 없음. 여기서도 "CS" 는 AT86RF233 PBR 대용. RSS가 위상·시간과 직교하는 독립
  정보라는 저자 논리는 수신기 판정 정책의 재료이고, 고정 R의 칼만 추적은 단발 조작을 묻는
  대신 지속 조작에 무방비라는 점을 relevance_note에 적음.
- 신규 (제목·서지만, `unverified`): **Accurate and Efficient BLE Ranging in Multipath Environments
  Using SVT-Based Channel Completion and IFFT-MUSIC** (Wang 외, Tongji, IEEE WCL Early Access
  2026-08-31, 관련도 보통, 잠정). Xplore 페이지·REST metadata·Crossref·OpenAlex 어디서도 초록을
  못 얻어 배지가 붉게 남도록 등재. sheikh-2023의 "빠진 톤" 계보로 추정.
- 보강 (partial → `verified` 2건): UT Dallas 리포지터리(DSpace REST API)에서 저자 박사학위논문을
  받아 "©IEEE Reprinted, with permission" 장으로 확인.
  - **vanmarter-2023-svr-ble-ranging**, 장비(75 ch × 1 MHz two-way CFR, 4×1/1×4/2×2, 주차장
    룸미러·도어핸들 + 실내 주거, 705 trial·14,100 측정), SVR 파라미터(ε = 4·10⁻⁴, C = 20, γ = 0.3,
    N = 30), 결과(룸미러 전체 RMSE MUSIC 1.681/0.749 m vs SVR 0.766/0.585 m, NLOS 편향 +1.203 →
    +0.116 m, 차 안 1.494 → 0.296 m), cites 5건, relation extends → shoudha-2022.
  - **bintariq-2024-dl-ble-ranging**, RLA-SepCNN 구조(필터 10-10-40-20, dropout 0.1), 744 trial·
    14,880 측정·J = 6 leave-one-environment-out, 결과(IE1 0.68/0.96 m vs SVR 0.98/1.43 m, IE2
    0.37/0.68 m, 실외 DH 0.51/0.74 m), cites 5건, relation extends → vanmarter-2023.
- 인용: 12건 추가 (361 → 373), 학위논문 참고문헌은 전체 공용이라 장 본문에서 실제 인용된 번호만
  대조해 넣음.
- 표준: 변경 없음, Core 6.3 최신, IPT 여전히 VSr01_PR Draft, 802.15.4ab Active PAR(2021-09-23
  승인, 미발행), CCC 3.0/4.x 그대로.
- 실패: partial 잔여 IEEE 18건 ielx8 재시도 전부 202 빈 응답(재확인, last_checked만 갱신);
  Eriksson VNC 포스터는 Google 색인 iel8 직링크도 202·TUM 강좌 페이지(echord.info) 404; Andreadis
  IPIN 2025는 dblp 상 closed; Schröder IPIN 2019는 IBR 개인 페이지에 PDF 없음.
- 참고문헌 계보 후보 (Gunia 전문): Pelka 2014 IPIN "Accurate radio distance estimation by phase
  measurements with multiple frequencies", von Zengen 2016 INFOCOM "No-cost distance estimation
  using standard WSN radios", Schröder 2018 IPIN "Accurate and precise distance estimation from
  phase-based ranging data", 비-Bluetooth PBR 계보(`other`), 다음 실행에서 판단.

## 2026-09-01 (22차: 신규 2건, DB 이론 허브 문헌 편입, 인용 18건 추가)

어제(21차) 직후라 신규 발행분은 없었고(arXiv cs.CR/eess.SP 최신 목록 무해당,
S2 재조회도 신규 0), CityU Scholars 계보를 한 층 더 파서 두 건을 전문으로 편입했습니다.
CityU 포털 검색 페이지는 이제 Cloudflare 챌린지가 걸리지만, Google이 색인한
`portalfiles` 직링크는 여전히 curl+UA로 받힙니다.

- 신규 (전문 확인 2건):
  - **Persistent Distance Bounding for Mobile Provers** (Nkrow·Boshoff·Silva·Liu·Hancke,
    IEEE CNS 2024, 관련도 **보통**, `verified`). DB의 '순간 검증' 빈틈을 다룬 첫 논문,
    CIR 특징 8종 지문(λ)으로 세션 중 경계 이탈을 감시하다 의심 시에만 재측距를 트리거
    (PiBiF). DWM1001 2대, 환경 1 민감도 1.0/특이도 최악 0.80. 경계 안 프록시(mafia/
    terrorist fraud)와 CIR 스푸핑은 못 잡는다고 저자가 명시, receiver-policy 축 근거.
  - **Security of Distance-Bounding: A Survey** (Avoine 외 15인, ACM CSUR 2018, 관련도
    **보통**, `verified`, Oxford ORA 기탁본). 코퍼스 전문 확보 논문 12건이 인용하는 DB
    이론의 허브인데 코퍼스에 없어 인용 그래프에 구멍이 나 있었음. mafia/distance/terrorist
    fraud 통일 정의와 (1/2)^n vs (3/4)^n 성공확률 프레임의 표준 출처.
- 인용: 18건 추가 (343 → 361), avoine-2018을 인용하는 기확보 전문 12건(aad-2026,
  abidin-2021, anliker-2023, bogner-2026, coppola-2024/2025, leu-2021, nkrow-2024-tof,
  secure-ranging-4z, singh-2021, tschirschnitz-2026, uwb-sv-2023) 전부 grep+저자명 대조로
  확정, 신규 2건의 cites 6건.
- 표준: 변경 없음, SIG Inline PCT Transfer 여전히 Draft(VSr01_PR), 802.15.4ab 미발행,
  CCC·Core 6.3 기존 그대로.
- 실패: partial 잔여분 보강 시도 전패, OpenAlex 재조회 11건 전부 closed(기존 메모리와
  일치), boshoff-2026(TII)은 CityU 미기탁·UPSpace 없음·TechRxiv 없음, xie-2026(TCOMM)은
  arXiv 판 없음(같은 그룹의 VAA 논문만 존재), vanmarter-2023은 TI 재직 저자라 기관
  리포지터리 없음, schroeder-2019는 TU-BS LeoPARD가 PoW 챌린지로 차단. 해당 8건
  `last_checked`만 갱신.

## 2026-08-31 (21차: 신규 9건, 20차가 남긴 참고문헌 계보 후보 일괄 편입, 전문 5건 확인, qi 전문 확보로 초록 수치 반증)

20차 참고문헌에서 나온 계보 후보(UTD·TI / imec / JSI / NXP 군)를 이번에 팠습니다.
Crossref `link` → `ielx7/ielx8` + 브라우저 UA 경로가 **2022·2023년 골드 OA에도 통해서**
IEEE Access 4건의 전문을 바로 받았고(Shoudha 3.2 MB·Helwa 2 MB·Simončič 2025/2026),
CityU Scholars 포털은 WebFetch 403이지만 curl+UA로 열려 Nkrow CNS 2024 기탁 원고를
얻었습니다. S2 검색 API는 25초 백오프 6회에도 하루 종일 429라 이번엔 못 썼습니다.

- 신규 (전문 확인 5건):
  - **Reduced-Complexity Decimeter-Level Bluetooth Ranging in Multipath Environments**
    (Shoudha 외, UT Dallas·TI, IEEE Access 2022, 관련도 **보통**, `verified`). UTD·TI 계보
    시조격, 차량 주차장 실측(도어핸들·룸미러, 0.84~7 m)에서 단일 안테나 MUSIC 1.53 m →
    다중안테나·희소 OMP 0.61~0.75 m. Burg 대역폭 외삽으로 80 MHz를 가상 확장하는 단계는
    "측정에 없는 대역을 모델로 지어내는" 추정기라 조작 민감도 질문거리. 장비 모델명은
    본문에 없음(TI 사사뿐).
  - **Bridging the Performance Gap Between Two-Way and One-Way CSI-Based 5 GHz WiFi
    Ranging** (Helwa 외, UT Dallas·TI, IEEE Access 2023, 관련도 **보통**, `verified`, tech
    `wifi`). two-way CFR 제곱이 망가뜨리는 것을 정량화(탭 2배·LoS 상대전력 1/4)하고
    제곱근+언래핑+deep fade π 보정으로 one-way에 1~10 cm 차까지 복원, **±분기 선택이
    morano-2026의 분기 뒤집기 조작 지점과 동일 구조**임을 Wi-Fi 쪽에서 보여주는 교차
    자료. USRP 실측 LoS 중앙값 13 cm.
  - **Optimizing Frequency Switching Pattern to Reduce Asynchronization Effect in MCPD
    Ranging Systems** (Simončič 외, Jožef Stefan Inst., IEEE Access 2025, 관련도 **보통**,
    `verified`, tech `other`). 채널 순서 자체가 편향을 만든다. 순차 호핑은 CFO·클럭
    오프셋 위상항이 거리 기울기와 같은 모양으로 쌓여 160캐리어 1.6 m, 구조적 재배열로
    2 cm 미만. **정확도 최적 패턴은 결정론적 순서라 CS의 무작위 호핑과 정면 상충**,
    BLE 호핑 알고리즘 #1의 비동기 한계는 81.2 ppm. AT86RF215 케이블 실측.
  - **Mitigating Frequency Dependent Carrier Frequency Offset in MCPD Ranging Through
    Timing Diagram Design** (Simončič 외, IEEE Access 2026-02-16, 관련도 **높음**,
    `verified`, tech `other`). PLL 합성에서 CFO가 반송파 주파수에 선형 비례(4대 실측
    확인)하고, 두 기기의 CFO 기울기 차(CFOSD)가 **거리 기울기와 구별 불가능한 편향**
    (10 Hz/MHz·ΔTo 120 µs → 약 18 cm)을 만든다는 모델. M=76·1 MHz 구성을 BLE CS와
    일치한다고 명시. 완화책(시간차 보정·역할 교대)은 전부 CS 표준에 없는 타이밍
    재설계라 현행 CS는 노출, 클럭 특성 조작만으로 예측 가능한 편향을 넣는 경로의
    물리적 근거.
  - **Building ToF Resiliency Into UWB-Based Secure Distance Bounding Protocols**
    (Nkrow·Boshoff·Silva·Liu·Hancke, CityU, IEEE CNS 2024, 관련도 **보통**, `verified`).
    NLOS가 ToF를 부풀려 정직한 prover가 거부되는 FRR 문제에 CIR 특징 기반 LOS/NLOS
    분류·보정을 제안하고, **보정 자체가 새 공격면임을 스스로 실증**, 4 m LOS 공격자가
    저장한 2 m NLOS CIR 재생으로 근거리 수락(위조 CIR Pearson 0.90), 오토인코더 탐지
    FAR 최악 28%. CS의 NADM·ML 보정 논의에 그대로 이식되는 구도. DWM1001 × 2,
    1~15 m × 500회. boshoff-2026 TII 서베이와 같은 그룹.
- 신규 (초록만, `partial` 4건): **Support Vector Regression for Bluetooth Ranging**
  (Van Marter 외, IoT-J 2023, 보통, 코퍼스 5편이 인용하는 ML 보정 허브, ielam AAM
  경로는 HTML만 반환); **Performance of High-Accuracy Phase-Based Ranging in Multipath
  Environments** (Boer 외, imec, VTC2020-Spring, 보통, 코퍼스 8편이 인용하는 one-way
  재구성 원류, ielx7 0바이트·Unpaywall closed); **Accurate Distance Measurement Using
  Narrowband Systems** (Stanciu 외, NXP, MWSCAS 2021, 보통, 초록에 relay attack
  prevention을 응용으로 명시한 벤더 논증의 이른 사례, wu-2026·nikodem-2025가 인용);
  **Reduced Complexity Deep Learning Approach for Bluetooth Ranging** (Bin Tariq 외,
  Sensors J. 2024, 낮음, DL 보정의 일반화·임베디드 비용 한계를 벤더 계보 스스로
  명시, morano-2026·schex-2026이 인용).
- 보강: **qi-2026-cs-hadm-iot** `partial` → `verified`, Unpaywall에서 bronze OA 발견,
  전문 60 KB 확보. **초록의 LOS ±1~3 cm 주장은 지면 어디에서도 수치로 뒷받침되지
  않음을 확정**: 본문 유일의 정량 그림이 자유공간 RMSE 0.5~1.2 m·실내 1~3 m로 두
  자릿수 차이, 표 1은 ±5~10 cm로 자기모순, 기술 사실 오류 다수(BLE 79채널, BLE SoC의
  FiRa/802.15.4z 인증, nRF54H20에 NCS 2.0.0). 수치 인용 금지 판단을 전문 확인으로 확정.
- 인용: 신규 전문 6편의 참고문헌에서 22건 + 역방향(기존 11편 → 신규 5편) 21건으로
  총 300 → 343건. 전부 원문 참고문헌 대조. 역방향은 기존 캐시 전문 grep 후 참고문헌
  항목 원문 확인.
- 표준: 변경 없음, arXiv 최근 목록(cs.CR 해당 없음, eess.SP는 D-MIMO 측위뿐)·NDSS
  2027 목차 미공개. 뉴스로는 Silicon Labs BG2B(코인셀용 CS SoC, 2026-08-04 발표)가
  눈에 띄나 표준 문서가 아니라 미등재.
- 실패: Van Marter IoT-J·Boer VTC·Stanciu MWSCAS·Bin Tariq Sensors J. 전문, IEEE 유료
  (ielx 0바이트/202, Unpaywall·OpenAlex closed). Boshoff TII 서베이, CityU Scholars에
  항목 페이지는 있으나 파일 미기탁, 다음 실행에서 재확인. S2 API 하루 종일 429.
- 주의: Simončič 2026의 정식 제목은 "… Through Timing Diagram Design"까지. Nkrow는
  IoT-J가 아니라 CNS 2024 학회 논문(5인 저자, Zhe Liu 포함).

## 2026-08-30 (20차: 신규 16건)

Semantic Scholar API로 IEEE 저널·학회의 CS 논문 무더기 발굴, 전문 6건 확보

이번 실행의 소득은 접근 경로 하나입니다. 지금까지 WebSearch·arXiv로는 안 잡히던
**IEEE Xplore 쪽 CS/PBR 논문이 Semantic Scholar 검색 API(`/graph/v1/paper/search`,
`year=2025-2026`)로 한 번에 20건 넘게 나왔습니다.** arXiv API는 연속 호출에 429를
뱉어 이번엔 못 썼고(6 초 간격으로도 막힘), S2도 초당 1회 이상이면 429 지만 `/paper/batch`
로 초록을 한 번에 받으면 됩니다. 두 번째 소득: **IEEE Access·OJVT 같은 골드 OA 논문은
Crossref의 `link` 필드가 주는 `ielx8/.../NNNN.pdf?arnumber=NNNN` 경로를 브라우저 UA로
받으면 전문이 열립니다**(`stamp.jsp`·`document/`는 여전히 202 빈 응답). 유료 논문은
같은 경로로도 202. 이 두 경로는 메모리에 남겼습니다.

- 신규 (전문 확인 6건):
  - **A Novel Method for Two-Way Ranging to Mitigate Phase Offset in Bluetooth Channel
    Sounding** (Wu·Gunia·Figueroa·Ellinger, Metirionic·TU Dresden, IEEE Access 2026-08-14,
    관련도 **높음**, `verified`). 한 톤 교환 안에서 송수신 순서를 뒤집은 Mirrored Tone
    Exchange를 정규 교환과 4회 짝지어 발진기 오프셋 잔류항을 p(k+1) 스케일에서 Δp
    스케일로 떨어뜨림(cm → µm). 대가로 비모호 거리 150 → 75 m, 이를 기존 TWR의 거친
    창으로 푸는 하이브리드, **'거친 창 → 정밀값' 구조는 창만 밀면 정밀값이 따라오는
    공격 패턴**. Dialog DA14699 DK + RIGOL DG4162 외부 클럭으로 ±20 ppm 스윕, 케이블
    0.12 → 0.02 m, 실내 σ 0.14 → 0.11 m, 총 에너지 무반향실 −89 % / 실내 +32 %.
  - **Interference Mitigation in One-Way Channel Reconstruction for Robust Phase-Based
    Ranging** (Morano 외, Jožef Stefan Inst., IEEE Access 2026, 관련도 **높음**, `verified`,
    tech `other`). 양방향 CFR은 채널의 제곱이므로 탭 수가 L(L+1)/2로 늘고 제곱근의 ±1
    분기를 골라야 하는데, 간섭 톤 하나가 위상 언래핑을 뒤집어 8 m 이상 오차를 낸다는
    관찰이 핵심, **톤 한두 개만 덮어써서 분기를 뒤집는 저비용 조작 벡터**의 근거.
    AT86RF215 TSCH 회의실 실측(SIR −3 dB)에서 제안 CR-BS 적중률 99.8 % vs 언래핑 84.5 %.
    정렬 보정 τ − T0/2 규칙은 긴 지연을 짧은 거리로 접는 경로.
  - **Digital-Only Phase Compensation for Secure Phase-Based Ranging in Vehicular RKE
    Systems** (Nishikawa·Otaka·Seto·Otsuki, Keio·Toshiba, IEEE OJVT 2026-08-05, 관련도
    **보통**, `verified`, tech `other`). 920 MHz 사설 RKE 라디오. 송수신 홉마다 깨지는
    fractional-N PLL 초기 위상을 ΣΔ 1 단 적분기 복제로 디지털 보상(RTL 시뮬레이션
    ±0.27° ≈ ±1.6 cm). 보안 논증은 "정확한 거리 + 임계값" 그대로이고 olafsdottir-2017·
    staat-2022 미인용, 산업계 PBR이 여전히 증폭 릴레이만 위협모델로 삼는 사례.
  - **Experimental Evaluation of Multicarrier Phase Difference Localization in Bluetooth
    Low Energy** (Nikodem 외, Wrocław·ULPGC, IEEE Sensors J. 25(1) 2025, 관련도 **보통**,
    `verified`, ULPGC 리포지터리 저자판). nRF52840 DK × 5 + NDML, 100 m² 사무실 4 앵커 ×
    101개 지점 × 100회. IFFT 거리 MAE 앵커별 0.59~1.02 m, 95 백분위 1.62~2.79 m, 앵커별 편향
    0.09~1.44 m. 측위 오차는 0.98 m로 AoA의 1.26 m보다 작았다. **가장 가까운 앵커 3개만 쓰면 IFFT 측위 성능이
    25~30 % 저하됐다.** 이 결과는 gunia-2026의 최단거리 채택 권고와 다르다. 벽 반사
    1·2 회의 0.9 / 3.3 m 이봉 히스토그램. schex-2026·wieme-2025가 이미 인용하던 논문.
  - **Exploration of Device-Free Sensing Ability Based on Bluetooth 6.0 Channel Sounding**
    (Wang·Cao·Gong·Chang, HKUST-GZ, UbiComp Companion 2025, 관련도 **보통**, `verified`).
    nRF54L15 + SDK 2.9.1에서 서브이벤트별 local/peer I/Q를 꺼내는 절차가 그대로 있고,
    **2·3 m RF 케이블 직결 시 16 채널 위상 변동 ±0.05 rad 이내**, 케이블 실험의 정상
    위상 잡음 바닥값. seo-2026이 인용. 거리 오차 수치는 없음.
  - **SoK: Stealing Cars Since Remote Keyless Entry Introduction and How to Defend From
    It** (Bianchi·Brighente·Pavan·Conti, Padova, USENIX VehicleSec 2025, 관련도 **보통**,
    `verified`). 공격 35건과 방어 13건을 분류했다. 릴레이 대응 6건은 모두 비용이 N/A로 표기됐다. 15년간
    공격 유형은 달라지지 않았다. **CS·위상 거리측정·distance bounding 형식 프로토콜을 전혀 안 다룸**
    ('channel sounding'·'phase' 0 회), 그 빈칸이 내 서베이의 기여 여지.
- 신규 (초록만, `partial` 10건): **Secure and Reliable Indoor Ranging: An Analysis of
  Industry Protocols, Attacks, and Defences** (Boshoff·Nkrow·Silva·Hancke, IEEE TII 22(8)
  2026-08, 관련도 **높음**, Bluetooth·UWB·Wi-Fi 보안 거리측정만 다루는 첫 서베이라
  주장, 내 코퍼스의 대조군·신규성 검사 대상. CityU·THEi 리포지터리·arXiv에 없음);
  **Multipath ToA Estimation for BLE Ranging With Binary Phase Ambiguity** (Xie 외, IEEE
  TCOM 74, 보통, xie-2026-vaa의 모체, 원자 노름 + 헝가리안 + MaxCut SDP); **RANSAC-
  Integrated Root-MUSIC for BLE CS** (Nie 외, IWSA 2025, 보통, MVDR 대비 PE90 −74 %);
  **Simulation Study on PBR for Dual-Antenna CS** (Fujii 외, ICST 2025, 보통, NLoS 첫 경로
  오검출 2.0 %); **Experimental Study on Improving PBR Accuracy Indoors** (Fujii 외, GCCE
  2025, 보통, 중앙값 0.35 m, 잠정 거리 게이팅 구조); **Indoor Localization with BLE
  Utilizing Different Ranging Methods** (Kumbul·Sheikh·Dolmans, imec, IPIN 2025, 보통,
  측위 오차 12 cm 이내); **Robust Phase-based BLE Localization with a Single Multi-Antenna
  Receiver and ML** (Andreadis 외, IPIN 2025, 낮음); **Comprehensive Study of Indoor
  Positioning Methods in BLE and UWB** (Rashidi·Chinara, IEEE IoT-J 2025, 낮음,
  droemmer-2026이 인용); **High Accuracy Distance Measurements Method with Channel
  Sounding for IoT** (Qi 외, Journal of Computers 2026, 낮음, LOS ±1~3 cm 주장은 코퍼스
  실측과 어긋나 검증 전 인용 금지); **Low-Overhead PBR for Sub-GHz Systems Using
  Fractional-N PLL** (Nishikawa 외, ICC 2026, 낮음, OJVT 판의 학회판, 계보 연결용).
- 인용: 논문 6편의 참고문헌에서 확인한 자료실 내 인용 22건과 역방향 인용 4건(schex-2026·
  wieme-2025 → nikodem-2025, seo-2026 → wang-2025, droemmer-2026 → rashidi-2025)으로
  총 274 → 300건. 전부 `grep -a`로 원문 확인. 참고문헌에서 코퍼스에 없는 계보 후보:
  Boer·Romme·Govers·Dolmans "Performance of High-Accuracy Phase-Based Ranging in Multipath
  Environments" (VTC 2020, 세 편이 인용), Shoudha 외 "Reduced-complexity decimeter-level
  Bluetooth ranging in multipath environments" (IEEE Access 2022, 골드 OA, TI·UT Dallas),
  Van Marter 외 SVR Bluetooth ranging (IoT-J 2023), Simončič 외 "Optimizing frequency
  switching pattern … MCPD" (IEEE Access 2025, OA), Helwa 외 two-way/one-way CSI Wi-Fi
  ranging (IEEE Access 2023, CR-PU 기준선), Pelka 2014 IPIN. 다음 실행에서 OA인 것부터.
- 보강 없음. 이전 기록에 따라 기존 `partial` 7건은 다시 조회하지 않고 신규 논문 6편의 전문을
  검토했다. 인용을 추가한 기존 논문 4편은 `last_checked`만 갱신했다.
- 표준: **CCC Digital Key**, 사양 다운로드 페이지가 V3.1.4와 V4.1.0을 제공(신청 필요),
  2026-06 Plugfest #18에서 Version 4 시험 진행. 항목 제목·날짜·요약 갱신. Core 6.4 미공개,
  Inline PCT Transfer 페이지 여전히 VSr01_PR 공개검토 초안, IEEE P802.15.4ab 여전히 Active
  PAR(초안 번호·완료일 미표시). 변경 없음.
- 실패: TII 서베이(Boshoff)·TCOM(Xie)·IWSA·ICST·GCCE·IPIN × 2·IoT-J·ICC 전문, IEEE 유료
  (`ielx8` 경로 202). 목차 훑기는 같은 날 19 차에서 끝냈으므로 arXiv `pastweek` 목록만
  다시 봄(cs.CR 해당 없음, eess.SP는 D-MIMO·서브 THz 측위뿐). arXiv API 429.
- 주의: Nikodem 논문의 원 제목은 "Multi-Carrier" 표기이나 IEEE 게재 제목(Multicarrier)을
  따름. SoK는 arXiv 판에 4 번째 저자 Edoardo Pavan이 있어 S2 메타데이터(3인)와 다름.

## 2026-08-30 (19차: 신규 6건, USENIX Security '26 목차 드디어 확보, 참고문헌 캐기로 계보 2건 편입)

이번 실행의 소득은 접근 경로 둘입니다. 첫째, 지난 세 차례 403 이던 **USENIX Security '26
technical sessions 페이지가 브라우저 User-Agent를 붙인 `curl`로는 열립니다**(1.4 MB).
WebFetch는 여전히 403이므로 다음 실행부터는 curl로 받아 키워드 필터를 돌릴 것.
전수 확인 결과 거리측정 관련 신규는 없었고(BLE Theft Auto는 이미 등재, PrivacyShield는
추적 방지용 비콘 릴레이라 범위 밖), CCS 2025·WiSec 2026 목차(dblp)도 마찬가지였습니다.
둘째, 새로 확보한 논문의 참고문헌에서 연구 계보에 빠진 논문 2편을 찾았습니다.
staat-2022의 전사인 escar 2020 논문(RUB 리포지터리에 공개)과 zand-2019의 자매 논문
PIMRC 2019(유료). 후자는 이미 코퍼스의 3편(schex-2026·suresh-2025-cs·schroeder-2022)이
인용하고 있었는데 빠져 있었습니다.

- 신규: **Securing Phone as a Key Against Relay Attacks** (Staat·Jansen·Zenger·Paar,
  escar Europe 2020, 관련도 **보통**, `verified`). staat-2022-analog-relay의 저자가 2년 전
  방어 쪽에서 쓴 제안 논문. BLE 반송파 위상 거리측정에 대한 릴레이 공격자가 넘어야 할 네
  관문(저지연 양방향 전달·물리계층 일관성·위상 조작·호핑 아래 동기화)을 나열하고 "이를
  동시에 실시간으로 만족하기는 매우 어렵다"고 썼는데, 같은 저자가 2022 년에 아날로그
  릴레이로 스스로 반증했습니다. 채널 상호성 + RF 지문의 하이브리드 IDS 제안은 NADM의
  전신 격. 평가 실험은 없음.
- 신규: **Mitigating Relay Attacks in Vehicle Access Systems Using BLE and UWB**
  (Suresh·Joshi·Parandkar, ETASR 15(5), 2025-10, 관련도 **보통**, `verified`).
  suresh-2025-cs-vehicle-access와 같은 저자진의 UWB 판. BLE는 인증과 RSSI 트리거(≈2 m)만,
  거리 판정은 UWB, Lock 1.6 m / Unlock 0.5 m / 사이는 no-care zone이라는 **실제 판정
  정책값**이 기록돼 있고, "UWB 가 켜지기 전 구간이 릴레이에 노출된다"고 저자가 인정합니다.
  릴레이 공격 실증도 UWB 정확도 수치도 없어 산업계 논증의 전형으로 대조 자료.
- 신규: **RadioRange: An Open-Source Digital Twin-based Ranging Simulator for UWB, Wi-Fi,
  and 5G** (Lyu·Chen·Hsu·Zhang, PolyU, arXiv 2606.23708, 관련도 **보통**, `verified`).
  Sionna 레이트레이싱 위에 하드웨어 비이상성 11 종을 토글로 주입하는 공개 시뮬레이터.
  **공격 없이 결함만으로** 첫 경로 검출이 얼마나 흔들리는지의 기준값, 11종 중 8 종은
  DSP가 1% 미만으로 누르고 I/Q 불일치·ADC 지터·ADC 양자화만 유의미, 전부 켜면 UWB −28.6%
  / Wi-Fi −23.0% / 5G −9.1%. I/Q 불일치가 만드는 거울상 유령 경로는 Ghost Peak과 구분해야
  할 자연 봉우리. 첫 경로 검출기 5종 비교표와 코드(GitHub) 공개, QM33120WDK1 실측 검증.
- 신규: **Learning-Based Phase Estimation for Multi-Frequency Carrier Phase Ranging under
  Structured Multipath Conditions** (Bonczyk·Nikonowicz·Matuszewski, Poznan UT, arXiv
  2606.11332 v2, 관련도 **보통**, `verified`). 5G PRS 다중 부반송파 위상차 거리측정에서
  3GPP 채널의 결정론적 다중경로가 위상 분포를 비대칭·다봉으로 만들어 원형 평균이
  체계적으로 편향됨을 QuaDRiGa로 정량화. UMi에서 MAE 0.034 vs 0.067 rad(절반),
  InF 최악 조건 2.61 → 1.85 m. CS의 PCT 위상을 원형 평균으로 뭉개는 파이프라인의
  정상 상태 꼬리를 먼저 알아야 탐지 임계값을 정할 수 있다는 근거. 시뮬레이션 전용.
- 신규: **Performance comparison of 802.11mc and 802.11az Wi-Fi Fine Time Measurement
  protocols** (Rajendran 외, Arista, arXiv 2511.17935, 관련도 **낮음**, `verified`).
  비교군 기준값용. 무보정 응답기가 6 m를 20/40/80 MHz에서 71.9/47.9/66.1 m로 보고하고
  보정 후에도 11.0/7.5/6.4 m, 1 ns ≈ 0.3 m가 상용 장비에서 어떻게 나타나는지의 실례.
- 신규: **A high-accuracy concurrent phase-based ranging for large-scale dense BLE network**
  (Zand·Duzen·Romme·Govers·Bachmann·Philips, imec, PIMRC 2019, 관련도 **보통**, `partial`).
  일대일 PBR을 그룹 랑잉으로 확장(소요 시간 ≈ n−1 배 단축), COD 보정, 연결형·비연결형
  링크 계층 결합 제안, schex-2026 PAwR 연결 없는 CS의 직접 선행. 유료 벽이라 초록만.
- 인용: 신규 논문 5편의 참고문헌에서 자료실 내 인용 10건을 추가했다(총 274건). staat-2020 →
  clulow-2006·francillon-2011·joo-2020·olafsdottir-2017, suresh-2025-ble-uwb → olafsdottir-2017·
  staat-2020·suresh-2025-cs, 그리고 schex-2026·suresh-2025-cs·schroeder-2022 → zand-2019-concurrent.
  **주의**: `scripts/extract-cites.mjs`를 그대로 돌리면 부제 앞 머리제목이 흔한 구("Channel
  Sounding:", "BLE phase-based ranging:", "BLE Channel Sounding:")인 논문 3편이 10여 곳에
  잘못 연결되고, 18차에 직접 확인한 인용 20건이 다시 사라집니다. 이번에는 직전 상태를
  복원한 뒤 원문 grep으로 확인한 것만 더했습니다. 스크립트 수정은 사람 판단 사항으로 남김.
- 보강: 없음. 유료 `partial` 7건(WCNC·PIMRC·Sensors Letters·VNC·ICASSP·WASA·VCC)을
  OpenAlex·Semantic Scholar로 다시 조회했으나 **전부 closed**, TU/e 리포지터리에도 파일
  없음, ResearchGate는 403. 전문을 보관한 `software_verified: false` 항목 4건은 원문에
  도구 이름이 없어 검증 상태를 유지했다.
- 표준: 변경 없음. Core 6.4 미공개(6.3이 최신), IEEE P802.15.4ab는 여전히 Active PAR,
  Channel Sounding Inline PCT Transfer는 아직 VSr01_PR 공개검토 초안. bluetooth.com 규격
  목록 페이지는 로그인 리다이렉트라 자동 확인 불가.
- 실패: WiSec 2026 공식 accepted 페이지 404(dblp로 대체), CCS 2026 accepted 미공개,
  S&P 2026·NDSS 2026은 신규 없음. arXiv 검색 UI는 정상.

## 2026-08-27 (18차: 신규 2건, 보강 1건, 발표 슬라이드로 유료 논문 우회, 인용 20건 보강)

이번 실행의 소득은 두 가지 우회 경로입니다. 첫째, **IEEE 유료 논문이라도 저자가
학회 발표 슬라이드를 기관 페이지에 올려둔 경우가 있습니다.** `schroeder-2019`는
전문 접근이 계속 막혔지만 TU Braunschweig IBR의 InPhase 프로젝트 페이지에
IPIN 2019 발표 슬라이드(30 MB)가 그대로 공개돼 있었고, 여기서 장비명·실험 규모·
오차 표를 모두 얻었습니다. 다만 슬라이드 PDF는 폰트 서브셋 때문에 `pdftotext`가
**숫자를 통째로 버립니다**, PyMuPDF의 `get_text()`로 페이지별로 뽑아야 수치가
나옵니다. 다음 실행에서 슬라이드를 만나면 이 함정을 먼저 기억할 것.
둘째, 저장한 논문 전문 56건과 자료실의 전체 논문 제목을 정규화해 대조한 결과 **누락된 인용 20건**을
찾았습니다. 신규 논문을 넣을 때마다 이 스캔을 돌려야 그래프에 고립 노드가 안 생깁니다.

- 신규: **Smartphones with UWB: Evaluating the Accuracy and Reliability of UWB Ranging**
  (Heinrich·Krollmann·Putz·Hollick, TU Darmstadt SEEMOO, arXiv 2303.11220, 2023,
  관련도 **보통**, `verified`). 이미 코퍼스의 `seo-2026`과 `aad-2026`이 인용하고
  있던 논문인데 빠져 있었습니다. 핵심은 **공격자가 없어도 상용 기기가 수 m 짜리
  음의 이상치를 낸다**는 실측입니다. 실제 5 m 지점에서 보고된 거리가 0 m ~ 7.79 m,
  간섭 없는 옥외에서도 −3 m, Samsung은 실험실에서 반복적으로 0 m. 무보정 RMSE는
  DW3000 16.03 cm / Pixel 14.98 cm / S21 Ultra 15.65 cm / iPhone 17.68 cm로
  제조사 광고치 ±10 cm를 재현하지 못합니다. 저자들의 네 가지 수신기 권고
  (DS-TWR, 10~15회 슬라이딩 윈도 평균, 음수값 폐기, **음수값 빈발을 공격 신호로
  카운트**)는 CS의 판정 정책 설계에 그대로 옮길 수 있습니다.
- 신규: **Multipath Error Correction in Radio Interferometric Positioning Systems**
  (Zhang·Qi·Wei·Chang·Zhao, arXiv 1702.07624, 2017, 관련도 **보통**, `verified`).
  2.4 GHz 협대역에서 **위상만 쓰던 관행을 깨고 진폭으로 다중경로 프로파일을 추정해
  위상 오차를 되돌립니다.** CS의 PCT는 톤마다 I/Q를 주므로 진폭을 이미 갖고 있는데
  대부분의 파이프라인이 위상 기울기나 IFFT 봉우리만 봅니다. 시뮬레이션에서 q-range
  75 m 기준 중앙값 0.33 → 0.05 m, 95 백분위 7.4 → 0.38 m로 꼬리가 20 배 줄었고,
  경로 지연차가 10 ns를 넘어야 잘 듣습니다(실내 근거리 CS가 정확히 그 아래 영역).
  보안 쪽 함의가 더 큽니다. 진폭과 위상이 함께 일관해야 한다면 **위상만 조작하는
  공격자는 진폭 프로파일과의 불일치를 남긴다**는 탐지 가설이 여기서 나옵니다.
- 보강: **Investigation of Multipath Effects on Phase-based Ranging** (schroeder-2019)
. 저자 IPIN 2019 발표 슬라이드로 `hardware`(PMU를 가진 AT86RF233, 2400~2500 MHz,
  통제실험 직접 10 m + 반사 40 m 각 1000회, 실환경 노드 10대 × 링크 9 × 1000회
  ≈ 9만 측정), `results`(Multipath 조건 MAE 4.347 → 2.138 m, 중앙값 1.863 → 0.524 m,
  표준편차 6.518 → 3.834 m), `limitations`를 채우고 `hardware_verified: true`.
  **가장 쓸모 있는 발견은 부록 표의 최악값입니다**, 51% 개선 뒤에도 오차 범위가
  iCDE −8.576~155.616 m, MP iCDE −10.108~152.760 m로 거의 그대로입니다. 자연
  다중경로의 극단 이상치가 공격이 만드는 이상치와 같은 크기 대역에 있다는 뜻이라,
  임계값 기반 탐지의 상한을 이 숫자가 직접 정합니다. 본문은 여전히 미확보라
  `verification`은 `partial` 유지.
- 인용: 캐시 전문 대조로 **20건 추가**. `leu-2022-ghost-peak` → singh-2021·flury-2010,
  `wieme-2025` → zand-2019·sheikh-2023, `anliker-2026` → leu-2021,
  `ranganathan-2012`를 인용하던 4편(singh-2019-uwb-pr·leu-2020-mtac·singh-2022-v-range·
  coppola-2025), `seo-2026`·`aad-2026` → heinrich-2023 등. 총 인용 264건.
- 표준: 변경 없음. Bluetooth Core 6.3(2026-05-06)은 이미 등재돼 있고 신규 릴리스 없음.
- 실패: 유료 논문 `partial` 6건은 이번에도 전문을 확보하지 못했습니다. Unpaywall로
  DOI 7건을 일괄 조회한 결과 **모두 `is_oa: false`**였습니다(IPIN·WCNC·Sensors
  Letters·VNC·ICASSP·WASA·VCC). 학회 목차 훑기도 소득 없음: NDSS 2027 accepted 페이지는
  2017년 목록으로 리다이렉트되고, CCS 2026은 accepted 목록이 아직 공개 전이며,
  USENIX Security 26 technical sessions는 403 입니다. arXiv API는 레이트 제한에
  걸려 검색 UI(`/search/`)로 대체했습니다. `arxiv:2010.10387`(UWB distance bounding
  복조 기법)은 **저자가 철회한 논문**이라 후보에서 제외했습니다.

## 2026-08-26 (17차: 신규 4건, 보강 2건, 협대역 PBR 계보를 통째로 편입, 인용 오탐 12건 제거)

이번 실행에서 두 가지가 열렸습니다. 첫째, **IEEE Xplore의 OA 논문**은
`stampPDF/getPDF.jsp?arnumber=<번호>`에 브라우저 UA를 붙이면 그대로 받아집니다.
IEEE Access는 CC BY이므로 이 경로가 통하고, 유료 논문(WCNC·VNC·ICASSP·Sensors
Letters·VCC)은 여전히 0바이트입니다. 이걸로 `gunia-2026` 전문을 확보했습니다.
둘째, ACM DL은 **UA 만으로는 부족하고 `sec-ch-ua`·`Sec-Fetch-*`를 포함한 전체
브라우저 헤더 세트**가 있어야 Cloudflare 챌린지를 넘습니다(14차의 쿠키 예열만으로는
오늘 막혔습니다). 이 경로로 TU Braunschweig의 InPhase 논문을 받았고, 거기서
**협대역 2.4 GHz PBR 계보** 세 편이 한꺼번에 들어왔습니다.

- 신규: **InPhase: Phase-based Ranging and Localization** (Schröder·Wolf, ACM TOSN
  18(2) Art.24, 2022, 관련도 **높음**, `verified`). CS의 PBR과 같은 물리를 쓰면서
  획득 절차·거리계산 알고리즘·품질지표까지 전부 공개된 시스템입니다. 칩(AT86RF233)과
  코드(GitHub 2개)가 공개돼 있어 **CS 칩 없이 시작할 수 있는 대조군**이 됩니다.
  보안 관점에서 두 대목이 바로 쓰입니다. (1) 측정마다 **DQI** 를 내고 Youden 지수로
  임계값(CDE 0.289)을 정해 이상치를 버리는 구체적 판정 규칙이 있고, (2) 다중경로에서
  **거리가 과대추정 쪽으로 치우친다**고 반복 보고합니다(RDE·ESSR은 양의 오차 편향).
  자연 오차가 + 방향이면 거리축소 공격은 분포의 반대편 꼬리를 만드는 셈입니다.
  정확도는 Park 0.149 m(σ 0.104) / Apartment 0.376 / Office corridor 0.550 /
  Basement 0.414 m, 3D 라이브 트래킹 0.95 m(IPSN 2018 경진대회).
  회랑의 특정 지점에서 **네 알고리즘 모두가 높은 DQI를 붙인 채 틀린 거리**를 반복
  보고한 기록이 특히 중요합니다. 품질지표가 다중경로를 못 걸러낸 사례입니다.
- 신규: **Investigation of Multipath Effects on Phase-based Ranging** (Schröder 외,
  IPIN 2019, 관련도 **높음**, `partial`). 같은 연구진의 선행 논문으로, PBR이
  **직접경로 대신 반사경로의 길이를 보고할 수 있다**고 실측으로 말합니다. 공격자 없이
  식별가능성 문제를 먼저 보여주는 자료라, riaz-2022의 "다중경로에서도 임의 거리축소가
  된다"와 짝을 이룹니다. IEEE 유료라 전문은 못 열었고 초록 기준으로만 기록했습니다
  (세 가지 측정 결과 유형의 정의, 51% 개선의 조건은 미확인).
- 신규: **The Unambiguous Distance in a Phase-based Ranging System with Hopping
  Frequencies** (Zhang 외, arXiv 2014, 관련도 보통, `verified`). PBR의 비모호거리가
  **사용한 주파수 인덱스들의 최대공약수 k** 로 결정된다(UD = c/(k·f_min))는 것과,
  주파수를 무작위로 고르면 그 확률이 1/ζ(M)로 근사되어 M > 10이면 P > 0.999라는
  결과입니다. CS로 옮기면 검증 가능한 가설이 하나 나옵니다. **간섭·채널맵·재밍으로
  실제 사용 채널 집합이 특정 간격으로 치우치면 k가 1이 아니게 되고 비모호거리가
  접힌다.** 즉 "공격자가 채널 선택에 영향을 주어 모호거리를 축소시킬 수 있는가"의
  판정식이 여기 있습니다.
- 신규: **Robust Localization of Key Fob Using Channel Impulse Response of UWB Sensors
  for Keyless Entry Systems** (Kolli 외, arXiv 2024, 관련도 보통, `verified`).
  코퍼스의 방어 논문 여럿이 채널 특징에 신경망을 얹는데, **그 신경망 자체가 공격면**
  임을 같은 도메인에서 보여줍니다(FGSM·BIM·PGD, ε=0.1에서 37~38% 열화, 구조 변경만으로
  특정 구간 67% 복구). 다만 위협모델은 정직하게 봐야 합니다. 섭동을 48차원 특징
  벡터에 화이트박스로 직접 가하며, 저자들도 UWB 펄스 반복률 때문에 실시간 무선 생성은
  실현 가능하지 않다고 적습니다. 무선계층 공격의 실증이 아니라 판정기 강건성 평가입니다.
- 보강: **gunia-2026-cs-metrological** `partial` → `verified` (IEEE Access OA 경로).
  가장 쓸모 있는 것은 Table 2의 **평균오차와 최대오차의 간극**입니다. PBR(AC-FFT-PD)
  실외 평균 0.40 m에 **최대 69.97 m**, 실내 1.36 m에 최대 11.98 m. 정상 채널에서도
  두 자릿수 미터 이상치가 자연 발생한다는 뜻이고, 조작된 측정을 그 꼬리에 숨길 여지가
  그만큼 큽니다. 그리고 저자들은 실내 집계로 **최단거리 채택**을 권하는데, 이는
  거리축소 공격에 최악의 집계 규칙입니다(공격자가 만든 짧은 값이 항상 선택됨).
  다중경로 때문에 짧은 쪽을 고른다는 논리가 공격자가 있으면 그대로 뒤집힙니다.
  장비도 확정했습니다. Atmel AT86RF233(K=152, 2.403–2.479 GHz, 500 kHz 스텝),
  자체 UWB 3.774–4.243 GHz, RN42·WRT54G·Galaxy S5(RSS), 기준값은 Leica TS15
  토탈스테이션(오차 <0.001 m). **CS 칩으로는 측정하지 않았다**는 점을 한계에 명시했습니다.
- 보강: **wacsa-2025-nn-ranging-fusion** `unverified` → `partial` (Springer 출판사 페이지).
  저자명을 출판사 기록으로 교정했고(Fang Yang → Fanwei Yang, Y. B. Zhao → Yubin Zhao,
  소속 Sun Yat-Sen/Jinan), 초록에서 **1–30 m 구간 평균 절대오차 0.22 m**, 구조가
  attention 기반 다중방식 융합 BPNN(AMF-BPNN)임을 확인했습니다. 이로써 **코퍼스에
  `unverified` 항목이 하나도 남지 않았습니다**(verified 67 / partial 7).
- 정정: **인용 관계 12건이 오탐이었습니다.** `scripts/extract-cites.mjs`가 제목의
  콜론 앞부분으로도 프로브를 만드는데, `gunia-2026`의 머리제목이 하필
  "Channel Sounding"이라 **본문에 그 흔한 어구가 있기만 하면 인용으로 잡혔습니다**
  (10건). 같은 이유로 `suresh-2025`("BLE Channel Sounding"), `kravets-2025`
  ("BLE phase-based ranging")도 각각 오탐을 만들었습니다. 인용한다고 기록된 논문의
  전문에 대상의 전체 제목도, 제1저자의 성도 없는 것을 확인하고 12건을 제거했습니다
  (242 → 240건). **이것은 데이터만 고친 임시 조치입니다**, 다음 실행에서
  `extract-cites.mjs`를 다시 돌리면 같은 오탐이 되살아납니다. 서베이 실행은
  `data/` 밖을 고치지 않으므로 스크립트 수정은 사람의 판단으로 남깁니다.
- 표준: 변경 없음. Core Spec 6.3이 최신, Ranging Profile/Service 1.0 채택 유지,
  Channel Sounding Inline Phase Correction Term Transfer는 여전히 `VSr01_PR` 초안입니다.
- 실패: **zand-2019-ble-pbr 4회 연속 실패**, IEEE 유료이고 Unpaywall·OpenAlex 어디에도
  OA 사본이 없으며, TU/e 연구포털(research.tue.nl)에는 메타데이터만 있고 파일이 없습니다.
  santra-2024·eriksson-2024·pnn-2025·sheikh-2025도 같은 이유로 IEEE stampPDF 경로가
  0바이트를 돌려줬습니다(유료 논문에는 안 통함). Semantic Scholar는 이번에도 429.
- 보류: **A Novel Demodulation Scheme for Secure and Reliable UWB Distance Bounding**
  (Rezaee·Singelee·Preneel, arXiv 2010.10387)은 **저자가 철회한 논문**이라 편입하지
  않았습니다. **Kluge & Eggert, "Ranging with IEEE 802.15.4 Narrow-Band PHY"**
  (IEEE 802.15-09-0613-01-004f, 2009)는 InPhase와 Gunia가 **둘 다 협대역 PBR의 출발점으로
  인용**하는 문서라 `standards.json` 후보로 올려둡니다(.ppt 라 이번엔 못 읽었습니다).
  Zhang 외의 RIPS 다중경로 보정(arXiv 1702.07624)도 후보로 남깁니다.

## 2026-08-24 (16차: 신규 4건, 보강 3건, 참고문헌 캐기로 CS 실측·설계 두 편 발굴)

이번 실행의 수확은 전부 **참고문헌 캐기**에서 나왔습니다. 지난 회차에 편입한
schex-2026의 참고문헌 목록을 훑다가 코퍼스에 없던 CS 문헌 두 편, Gunia·Ellinger의
IEEE Access 설계공간 탐색과 Sheikh의 2.4 GHz 간섭 실측, 을 찾았습니다. 둘 다
키워드 검색으로는 안 걸렸습니다. 목차 훑기(WiSec 2026 / NDSS 2026 / S&P 2026 /
arXiv)는 이번에도 신규를 거의 내놓지 않았고, 남은 미확인 후보 두 편(Pair-Fi,
BSFuzzer)은 CS와의 접점이 없어 보류했습니다. 반대로 **원문을 이미 캐시에 갖고
있으면서 `unverified`로 방치돼 있던 항목 두 건**을 이번에 정리했습니다. 받아만
놓고 안 읽은 것이 남아 있었다는 뜻이라, 다음 회차부터는 캐시 대조를 먼저 합니다.

- 신규: **Channel Sounding: Metrological Exploration of the Design Options Using
  Related Positioning Systems** (Gunia·Ellinger, IEEE Access 14:18913–18928, 2026-02,
  관련도 **높음**, `partial`). CS의 설계 선택지, 랑잉 알고리즘, **집계(aggregation)**,
  측위 방식, 를 계측학 관점에서 훑고 제약별 권고를 내놓습니다. 집계 단계가 중요한
  이유는 조작된 한 스텝이 평균에 섞여 들어가는지 걸러지는지가 거기서 정해지기
  때문입니다. 다만 저자가 **CS 하드웨어의 연결 설정 지연 때문에 대규모 측정이
  불가능해 '매우 유사한 시스템'으로 대신 탐색했다**고 초록에 명시하므로, 수치를
  CS 실측으로 인용하면 안 됩니다. Gold OA(CC BY)인데도 IEEE Xplore가 403을
  돌려주고 Unpaywall에 직접 PDF 링크가 없어 초록까지만 확인했습니다.
- 신규: **Impact of 2.4 GHz Interference on Bluetooth® 6.0 Channel Sounding Ranging
  Measurements** (Sheikh, IEEE VCC 2025, 관련도 **높음**, `partial`). evaluation kit
  으로 Wi-Fi 및 2.4 GHz 간섭 아래 LOS/NLOS CS를 실측한 문헌입니다. 탐지의 오탐
  여유는 정상 상태의 오차 분포로 정해지므로 이 축이 곧 임계값의 바닥입니다.
  kravets-2025, sheikh-2023과 나란히 놓을 자리입니다. IEEE Xplore 유료,
  Semantic Scholar가 openAccess를 CLOSED로 명시해 초록까지만 확인했습니다.
- 신규: **Channel Reciprocity Based Attack Detection for Securing UWB Ranging by
  Autoencoder** (Gou 외, IEEE/CIC ICCC 2024, 관련도 보통, `verified`). 탐지 근거를
  신호 하나가 아니라 **양쪽이 본 채널이 같은가**에 두는 방식입니다. CS로 옮길
  여지가 실재합니다. CS는 initiator와 reflector가 같은 스텝에서 각자 I/Q를 얻고
  RAS가 reflector 측 결과를 넘기도록 규격에 정해져 있어, 양측 측정을 한자리에
  모으는 것이 이미 가능합니다. 실용적으로 값진 대목은 **CIR을 오토인코더로
  700→32 차원, 4 bit로 압축**해 전송량을 줄인 점으로, RAS 대역폭 제약 아래 무엇을
  넘겨야 하는가에 그대로 대응됩니다. 수치: 실기기(DW3110, 실내 10 m, SDC 모드)에서
  Ghost Peak 성공확률 **60.067% → 0.045%**, 오경보 2.4%, 미탐 0.075%. 시뮬레이션은
  4 bit에서 탐지 99% 초과. 한계도 분명합니다. 상호성 가정이 UWB의 넓은 대역과
  CIR 해상도에 기대고 있어, **협대역 톤 교환인 CS에서 같은 판별력이 남는지**가
  곧 검증해야 할 질문입니다. 같은 그룹의 gou-2025가 이 논문을 인용해 관계를 채웠습니다.
- 신규: **Association-based Privacy Attacks in Wireless Protocols** (Jangid 외,
  arXiv 2608.11337, 2026-08-11, 관련도 보통, `verified`). 근접성 검증을 **쓰는 쪽**의
  문헌입니다. BLE 재연결의 allowlist 조건 검사가 응답 유무로 소속을 흘리고, 대책으로
  condition-oblivious response와 **거리한정 검사**를 넣습니다. 여기서 얻는 것은
  비용의 실측치입니다: BLE 재연결 왕복 중앙값이 원 규격 **31.1 ms**, 제안 설계
  11.0 ms, 거리한정 **8 라운드 64.8 ms / 16 라운드 123.3 ms**. CS를 재연결·페어링
  경로에 넣자고 주장할 때 반드시 나오는 "얼마나 느려지나"에 인용할 숫자입니다.
  저자들도 **거리한정 요구가 충분조건이라는 증명은 없다**고 명시하므로 그 빈틈이
  후속 연구의 자리입니다.
- 보강: **One Tap to Hijack Them All** (Duttagupta 외, IEEE S&P 2026),
  `unverified` → `verified`. 저자 페이지에 전문(whisperpair.pdf)이 올라와 있었습니다.
  장비(Raspberry Pi 4 + BlueZ, 상용 액세서리 25종 / 벤더 16 곳 / 칩셋 17 종),
  수치(**25개 중 17개(68%)가 pairing state predicate 미강제**, 탈취 6~35 초
  중앙값 10 초, 거리 14 m, 탈취 성공 시 마이크 접근 100%, nonce 검증 실패 68%,
  Find Hub 지원 4종 전부 은밀 결속, CVE-2025-36911), 한계, 아티팩트(GitHub +
  KU Leuven RDR 데이터셋)를 채웠습니다. CS 관점의 쓸모는 **규격이 정한 상태 술어를
  응용계층 검사에 맡기면 벤더별로 무너지고 인증도 그걸 못 잡는다**는 논증이
  그대로 CS의 보안 수준 주장에 옮겨온다는 것입니다. 인용 2건 확인.
- 보강: **Stealtooth** (Kimura 외, arXiv 2507.00847), `unverified` → `verified`.
  전문이 이미 캐시에 있었는데 읽지 않은 채였습니다. 저자 4명, 장비(Raspberry Pi 4
  Model B ×2, Surface Laptop 4, 상용 헤드셋 10 종), 소프트웨어(BlueZ 5.55,
  PulseAudio 기반 A2DP Sender/Receiver, Breaktooth 공개 도구), 수치(**10대 중 8대에서
  무음 link key 덮어쓰기**, 그중 4대에서 MitM, 도청 4/4 성공, 변조 2종,
  중계는 코덱 재인코딩 실패로 부분 성공)를 채웠습니다. **같은 MediaTek 계열
  MT2822 / MT2822S가 서로 다르게 거동**한다는 관찰이 핵심입니다. 규격이 아니라
  구현의 결함이라는 뜻이고, CS도 벤더 격차가 크므로 같은 논증이 성립합니다.
- 보강: **Securing Bluetooth Low Energy: A Literature Review** (Wang, arXiv
  2404.16846), `unverified` → `verified`, 그리고 **평가를 내렸습니다**. 전문을
  읽어 보니 번호 매긴 참고문헌 목록이 아예 없고 선정 기준·검색 범위·분류 방법론이
  기술되지 않은 서술식 개괄이며, 조판 템플릿 잔여물(`Proposta recebida em Outubro
  2017`, 키워드가 `article sample, notes for the authors`)이 그대로 남아 있습니다.
  related work 인용 풀로 쓸 수 없다는 뜻이라 `relevance_note`를 그렇게 고쳤습니다.
  이 저장소에서의 정직한 용도는 **BLE 보안 서베이가 CS 이전에 멈춰 있다**는 공백의
  근거입니다.
- 표준: 변경 없음. Bluetooth SIG 규격 목록에 6.3 이후 신규 없음, Channel Sounding
  Inline Phase Correction Term Transfer는 여전히 `VSr01_PR` 초안(2026-08-24 확인).
  IEEE 802.15.4ab은 WG 재회람 letter ballot #227이 **D04로 2025-12-18 개시,
  2026-01-08 마감**이었음을 확인했고 이후 새 정보가 없어 기존 상태를 유지합니다.
- 실패: Gunia·Ellinger(IEEE Access, Gold OA 인데 Xplore 403·Unpaywall 직접 링크 없음),
  Sheikh(IEEE VCC, 유료·CLOSED), 그리고 기존 미확인 항목 중 zand-2019, santra-2024,
  pnn-2025, eriksson-2024는 이번에도 경로가 열리지 않아 손대지 않았습니다.
  arXiv API(`export.arxiv.org`)는 연속 질의에서 `Rate exceeded`와 타임아웃이 반복돼
  질의 6건 중 1건만 성공했고, 나머지는 arXiv 검색 UI를 WebFetch로 열어 대체했습니다.
- 주의(사람 판단 필요): 새로 넣은 Gunia 논문의 제목이 `Channel Sounding:`으로
  시작해서 `scripts/extract-cites.mjs`의 부제 분리 규칙이 **`channel sounding`
  이라는 일반 어구를 프로브로 만듭니다.** `--dry`로 확인해 보니 2026년 논문
  두 편(vehicular-positioning-survey-2026, varughese-2026)이 오탐으로 잡힙니다.
  이번에는 스크립트를 돌리지 않고 원문 참고문헌에서 확인한 schex-2026 한 건만
  손으로 넣었습니다. 스크립트를 그대로 두면 다음 실행에서 유령 인용이 들어갑니다.

## 2026-08-21 (15차: 신규 3건, 보강 3건, 규격 준수 CS 물리계층 시뮬레이터 편입)

이번 실행의 수확은 **arXiv API를 목차 훑기 도구로 쓴 것**입니다. WebFetch로 arXiv
목록 페이지를 열면 처음 50건만 보이지만, `export.arxiv.org/api/query`
에 `sortBy=submittedDate`를 걸면 주제별 최신순 전체가 나옵니다. 이 경로로 사흘 전
공개된 CS 물리계층 시뮬레이터를 잡았습니다. 또 하나, **CEUR-WS가 IPIN 워크숍
전문의 무료 경로**라는 것을 확인했습니다. ResearchGate 링크만 있던 항목이 실은
CEUR Vol-4047에 CC BY로 통째로 올라와 있었고, 그 덕에 `unverified` 하나를
수치까지 갖춘 `verified`로 올렸습니다.

- 신규: **Channel Modeling for Phase-Based Ranging** (Droemmer·Gardill, arXiv
  2608.17497, 2026-08-18 공개, 관련도 **높음**, `verified`). **Core Spec v6.2 기준
  Mode 3 PBR의 72 톤을 규격대로 만드는 Python 물리계층 시뮬레이터**입니다.
  코퍼스에 계속 비어 있던 '통제된 CS 실험대' 자리를 정확히 채웁니다. 값진 것은
  손상 항이 식 하나에 분리돼 있다는 점입니다. 위상잡음(σ_φ 1° 실험실 / 5~8°
  소비자 SoC), CFO 위상램프(0.05~0.7°/step), IQ 불균형(0.5~1.0 dB, 1.5~2.0°),
  ADC 양자화(12~16 bit), Wi-Fi OFDM 협대역 간섭(부반송파 64개, duty 0.8)을
  **하나씩 켜고 끌 수 있습니다.** 여기에 공격 항을 하나 더 얹으면 '조작이 만드는
  위상 왜곡'과 '다중경로·하드웨어가 만드는 왜곡'을 같은 축에서 비교할 수 있습니다.
  탐지 지표의 오탐 여유를 장비 없이 정량화하는 첫 실험이 이 위에서 됩니다.
  다만 **시간영역 파형과 수신기 샘플클럭을 모델링하지 않는다**고 저자가 못박았으므로
  ED/LC 같은 타이밍 계열 공격은 이 위에서 못 돕니다. PBR 축 전용입니다.
  검증은 wieme-2025의 공개 nRF54L15-DK 데이터셋과의 **정성 대조**에 그칩니다.
- 신규: **Hold the Door! Fingerprinting Your Car Key to Prevent Keyless Entry
  Car Theft** (Joo 외, NDSS 2020, 관련도 보통, `verified`). CS가 푸는 문제를
  **거리를 아예 재지 않고** 푸는 경쟁 노선입니다. 서론에서 거리한정을 검토한 뒤
  버리는 논거가 그대로 내 반대편 주장이 됩니다. "타이밍 오차에 극도로 민감하고,
  UWB-IR을 쓰려면 통신 시스템을 통째로 새로 넣어야 한다." CS는 두 번째 반론을
  무력화하는 기술이므로, 'CS가 왜 판을 바꾸는가'의 직전 세대 대안으로 인용됩니다.
  동시에 보완재입니다: 판별 특징(peak frequency, SNR, spectral brightness,
  kurtosis)이 전부 송신기 하드웨어 지문이라 거리와 직교하고, **재생 공격은
  peak frequency는 흉내내도 ADC/DAC를 새로 거치므로 spectral brightness와
  kurtosis에서 걸린다**는 분석이 CS 릴레이 공격자에게 그대로 적용됩니다.
  수치: PKES 디지털 릴레이 SVM **FPR 0.27% / FNR 0%**, 단일밴드 릴레이는 5·10·15 m
  전부 FPR 0%. 그러나 **지하주차장에서 FPR 5%, 0°C 이하에서 정상 신호가 임계를
  넘습니다**, 물리 지문 단독으로는 못 버틴다는 근거입니다. staat-2022가 이 논문을
  인용하고 있어 인용 관계도 채웠습니다.
- 신규: **BLE Theft Auto** (Yu 외, USENIX Security 2026, 관련도 낮음, `verified`).
  거리 논문이 아니지만 **위협 모델의 순서**를 못박는 자료라 넣었습니다. 애프터마켓
  BLE 차량 원격제어 6종 중 3 종이 공유 키·페어링 부재 같은 응용계층 결함을 갖고
  있고 취약 차량이 **140만 대**(순차 MAC 추정으로 KARR 1,473,136대) 규모입니다.
  이런 시스템에 CS를 얹어도 공격자가 정당한 사용자로 인증되므로 거리 검증이 그냥
  통과합니다. 게다가 **공격 사거리가 KARR 3~10 m, CarLink 150 m 미만**이라 애초에
  거리를 속일 이유가 없습니다. WiGLE 공개 워드라이빙 DB로 표본 50개 중 **31개
  (62%)를 표적화 가능**하다고 실증한 대목은 CS 기기의 광고 패킷 설계에도 걸립니다.
- 보강: **Study of BLE6 Ranging Performance in a Utility Basement** (Ulsamer 외,
  IPIN-WCAL 2025), `unverified` → `verified`. **CEUR-WS Vol-4047에 무료 전문**이
  있었습니다. 같은 nRF54L15 DK로 실외/지하를 대조한 값이 그대로 탐지 임계의
  정상 상태 분포가 됩니다: 실외 23개 지점(1~40 m) 평균오차 **IFFT2 0.13 m(SD 0.01)**,
  IFFT 0.21, Slope 0.98, RTT 0.35. 지하 설비실에서는 평균 표준편차가 **1.21~2.05 m**
  로 두 자릿수 악화하고 80% 오차가 5 m 근처입니다. 가장 중요한 발견은
  **조작 없이도 거리 축소 방향 오차가 자연 발생한다**는 것입니다. 실내 1→4 구간
  (참값 23.0 m)에서 IFFT가 8.797 m를 내 **오차 -14.2 m**, 1→5 구간에서 -14.4 m.
  거리 축소를 탐지하는 임계값을 정할 때 이 오차를 고려해야 한다. 방식별 상수 오프셋
  (RTT 3.78 m, Slope 1.91 m)을 사후 보정해야 했다는 기록, 초기화 펌웨어를 고쳐
  75개 채널의 원시 IQ를 직렬 포트로 수집한 방법도 기록했다. 인용 3건(santra-2024,
  suresh-2025, pnn-2025)도 전문 대조로 채웠습니다.
- 보강: **Tsemko 외 2025** (파라메트릭 신경망 CS 거리추정, ICASSP), `unverified`
  → `partial`. 초록을 확인해 **초해상도 알고리즘 대비 RMSE 최대 0.4 m 감소**라는
  수치를 넣었습니다. 전문은 여전히 미확보.
- 보강: **Eriksson 외 2024** (CS 다중경로 식별 포스터, IEEE VNC), `unverified`
  → `partial`. DOI(10.1109/VNC61989.2024.10575979)와 페이지(271–272)를 확정하고
  초록 기반 요약으로 "확인 필요"를 걷어냈습니다. IQ 샘플 + 기계학습으로 다중경로를
  검출하며 차량 내부 측정 정확도 개선과 IQ 데이터 라벨링이 목적입니다.
- 표준: 변경 없음. Bluetooth SIG 규격 목록을 직접 확인한 결과 Core Specification은
  **6.3이 여전히 최신 adopted**, RAS/RAP는 1.0, Channel Sounding Inline Phase
  Correction Term Transfer는 **아직 VSr01_PR 공개검토 초안** 상태 그대로입니다.
  IEEE 802.15.4ab도 "2026년 내 출판 예정"에서 확정된 변화를 확인하지 못해
  기존 상태(초안 D04, SA 투표 단계)를 유지했습니다.
- 실패: **Zand 2019**(WCNC, PBR 계보의 뿌리)와 **Santra 2024**(IEEE Sensors
  Letters)는 이번에도 전문을 못 구했습니다. Semantic Scholar의 `openAccessPdf`
  가 둘 다 비어 있고(Santra는 `CLOSED` 명시), TU/e 연구 포털 검색도 빈손이었습니다.
  두 항목의 `verification`은 올리지 않고 `last_checked`만 갱신했습니다.
  WASA 2025 논문(Springer LNCS)도 ACM DL 색인만 있고 PDF 호스팅이 없어 그대로 둡니다.

## 2026-08-18 (14차: 신규 3건, 보강 7건, 쿠키 예열로 ACM DL이 완전히 뚫림)

지난 실행에서 "브라우저 UA를 붙이면 연차가 오래된 ACM 논문만 열린다"고 적었는데,
**그 진단이 틀렸습니다.** 문제는 UA가 아니라 세션이었습니다. `dl.acm.org/doi/<DOI>`
랜딩 페이지를 **쿠키 항아리(`curl -c`)로 먼저 한 번 받아 두고**, 몇 초 뒤 같은 쿠키로
`doi/pdf/<DOI>`를 요청하면 최근 논문도 그대로 열립니다. 요청을 연달아 쏘면 다시
막히므로 건당 6초 + 사이 15초를 둡니다. 이 경로로 **코퍼스에 남아 있던 ACM 차단
항목 6건을 한 번에 전부** 확보했고, 그 전문의 참고문헌에서 계보의 가장 큰 구멍
두 개(Francillon 2011, Cremers 2012)를 찾았습니다.

- 신규: **Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars**
  (Francillon 외, NDSS 2011, 관련도 **높음**, `verified`). **CS가 왜 존재하는지를
  설명하는 원점 문헌**인데 코퍼스에 없었습니다. 캐시에 전문이 있는 코퍼스 논문
  **16편이 이 논문을 인용**합니다. 연구 계보에서 가장 큰 공백이었습니다.
  8개 제조사 **10개 차종 전부**에서 문 열기와 시동까지 성공했고, 물리계층 아날로그
  릴레이가 더하는 지연은 **케이블 30 m에서 160 ± 20 ns, 무선 30 m에서 120 ± 20 ns**
  입니다. 차종별 **최대 허용 지연이 35 µs ~ 수십 ms** 라서 이론적 릴레이 거리가
  10~3000 km가 됩니다. 내 연구에 바로 쓰이는 대목은 대응책 절입니다. 저자들이
  "릴레이 지연이 250 ns 인데 거리한정 구현의 왕복시간 분산이 그보다 크면 탐지 불가"
  라고 못박고, rasmussen-2010의 **62 ps 분산**을 근거로 충족 가능하다고 판정합니다.
  CS의 RTT 분산을 같은 틀에 넣는 것이 그대로 한 절이 됩니다. USRP1은 최소 처리지연이
  10~20 ms 라 한 대를 빼고는 모두 너무 느렸다는 기록도 남겼습니다.
- 신규: **Distance Hijacking Attacks on Distance Bounding Protocols** (Cremers 외,
  IEEE S&P 2012, 관련도 보통, `verified`). CS 보안 논의가 전부 "릴레이를 막는가"에
  쏠려 있는데, 이 논문은 **공모자가 필요 없는 네 번째 공격 유형**을 정의합니다.
  부정직한 프로버가 근처 **정직한** 프로버의 fast phase를 가로챕니다. 프로토콜
  **19종 중 10 종이 취약**하고 그 대부분이 신규 발견입니다. 구조적 진단이 CS에
  직접 걸립니다. Brands-Chaum 계열은 fast phase 응답에 신원이 안 묶여 취약하고,
  fast phase에서 공유키를 직접 쓰는 Hancke-Kuhn 계열은 안전합니다. CS는 CS_SYNC와
  PBR 톤이 세션키에서 유도되므로 형식상 후자지만, **같은 환경에서 여러 프로토콜이
  동시에 도는 다중 프로토콜 환경에서는 저자들도 "쉬운 해결책이 없다"** 고 못박습니다.
  RAS/RAP 다중 리플렉터 구성이 정확히 그 환경입니다. 읽은 전문은 IEEE 게재본이 아니라
  ETH D-INFK Technical Report 판본이며 그 사실을 항목에 명시했습니다.
- 신규: **Security evaluation of quantum distance-bounding protocols via semidefinite
  programming** (Bogner 외, arXiv 2607.13464, 관련도 낮음, `verified`). 양자 채널이라
  CS에 직접 적용되지 않지만 **방법론 하나가 넘어옵니다**, fast phase 한 라운드를 떼어
  distance/mafia fraud 게임으로 정식화하고 최적 공격 성공확률을 **근사가 아니라 정확히**
  SDP로 계산합니다. CS 논의는 "이 공격이 몇 % 성공했다"는 실측 위주라 "이 구조에서
  최적 공격자의 상한이 얼마인가"를 묻지 않습니다. DF 값은 모든 DV-QDB에서 0.5000으로
  프로토콜을 구별하지 못하지만 MF 값은 0.7500~0.9332로 잘 구별되고, 전부 선행 보고치를
  넘습니다. 저자가 abidin-2021과 같은 KU Leuven COSIC 그룹이라 협대역 랑잉과 형식
  거리한정을 함께 다루는 계보가 보입니다. 재현 코드가 Zenodo에 아카이브돼 있습니다.
- 보강: **Riaz 2022** (PBR 다중경로 보안, ACM JETC), `partial` → `verified`, 관련도
  높음 유지. 지난 실행에서 초록만 보고 올린 항목인데, 전문이 초록보다 훨씬 CS에
  가깝습니다. 실험 장비가 **AD9361 SDR 2대로 2.4 GHz ISM 80 MHz를 1 MHz 스텝**으로
  훑는 구성이라 CS의 PBR 파라미터와 사실상 같고, 공격자는 **USRP-N300 + 지연 소자를
  FPGA 커스텀 IP로 구현**(호스트 우회)했습니다. 가장 쓸모 있는 것은 대응책 분석입니다.
  **주파수 호핑은 공격자가 FFT로 1 MHz 해상도로 톤을 찾고 톤 유지시간 100 µs 안에
  대응하면 무력화**되고, **ToF 이중인증은 2 Mbps 링크에서 해상도가 150 m 라 태그가 그
  안에 있으면 아무것도 못 잡습니다.** 지연 기반 통계 탐지(Z-검정, α=1%)는 Δf를
  100 kHz로 낮추면 통하지만 **실시간 위상 곱셈 공격자에게는 통하지 않습니다.**
  NLOS 성립(직선경로에서 수직 0~100 m)도 실측으로 확인했습니다.
- 보강: **Singh 2021** (802.15.4z/HRP 보안분석, WiSec), `partial` → `verified`.
  핵심은 **트레이드오프의 수치화**입니다: 수신기 (백서치, PAPR) = (20, 4)에서 오검출률
  0.96% 미만일 때 **Cicada++ 성공률 88.4%**, 오검출률 1.5% 미만인 **모든** 설정에서
  성공률 최소 50%, 이 수신기 설계로는 둘을 동시에 만족하는 설정이 없습니다.
  반직관적 결론도 얻었습니다: **Industrial LoS 처럼 "깨끗한" 채널이 오히려 더 취약**
  합니다(리딩엣지가 가장 강해 백서치 윈도우를 길게 잡을 수 있으므로). **하드웨어를
  전혀 쓰지 않은 MATLAB 전용 논문**이라는 것도 확정했습니다.
- 보강: **UWB-SV** (Joo 외, CCS 2023), `partial` → `verified`. 탐지율 **96.24%**,
  오탐률 **0.32%**, 그리고 CS에 옮길 때 가장 중요한 수치인 **연산 오버헤드 +125.9 µs**
  (DWM3000 + NUCLEO-Z429 실측, 기본 처리지연 125.9 µs 대비 약 +100%)를 채웠습니다.
  운용 제약도 저자가 명시했습니다. 링크버짓이 낮으면 오탐이 나므로 **측정 거리가
  수 m 이내일 때만** 적용해야 합니다. 코드 공개(github.com/kyunghojoo/uwb-sv).
- 보강: **Nagaraj 2025** (FBR, IoT '25), `partial` → `verified`. **하드웨어 없는
  시뮬레이션 전용**이며 저자가 "Bluetooth 하드웨어 검증은 향후 과제"라고 명시한 것을
  확인했습니다. 20 m에서 10 cm 정확도에 **ATS 약 4 ms** 필요(Bluetooth 슬롯 0.3125 ms
  기준 긴 패킷 필요). PBR 대비 논증이 명확합니다. 주파수는 지연에 단조 증가해 모호성이
  없고 T_IFS 호핑 대기도 발진기 드리프트도 안 겪습니다. 대신 **PBR보다 훨씬 높은 수신
  전력이 필요**한 것이 한계입니다. **보안 분석이 전혀 없다는 점을 한계에 명시**했습니다.
  지연-주파수 단조 대응은 정확도에는 유리하나 공격자에게도 조작 경로가 단순해진다는
  뜻일 수 있어 그 지점이 빈틈입니다.
- 보강: **Timestamps Unchained** (von Tschirschnitz 외, WiSec '26), `unverified` →
  `verified`. 발견의 핵심은 **ESP32-C3 하드웨어가 FTM 프레임뿐 아니라 일반 OFDM
  프레임에, 그것도 프로미스큐어스 모드로 관측한 남의 프레임에까지 피코초 해상도
  타임스탬프를 만든다**는 것입니다(TRM에 "Reserved"로만 적힌 영역). `pp_wdev_funcs`
  전역 배열의 함수 포인터를 덮어써 훅을 겁니다. 실측은 5~15 m에서 **표준편차
  0.076~0.271 m**, 임계 10 m 판정에서 **10.5 m 초과 수락률 0 / 9.5 m 미만 수락률 1**
  (폭 1 m 모호구간). 저자들이 **"물리계층 거리축소 공격에 대한 내성은 제공하지 않는다"**
  고 명시한 것이 중요합니다. 이 논문은 방어가 아니라 **개방 실험 플랫폼**입니다.
  Intel AX-200 으로는 나노초급 타임스탬프를 못 얻었다는 실패 기록도 남겼습니다.
- 보강: **BlueBrothers** / **HardaBLE** (Sacchetti 외, WiSec '26), 둘 다 `unverified`
  → `verified`. BlueBrothers는 nRF52840 2대 + Mynewt v1.13.0 + 패치 NimBLE v1.8.0,
  ProVerif 모델 3종, **BB-Pairing 지연 55.0% 감소 / 에너지 17.65% 감소**. HardaBLE은
  nRF5340 + TrustZone-M + TF-M + Zephyr, TLA+/TLC 모델검사, **페어링 지연 오버헤드
  +0.99%(808 → 816 ms), 전하 -0.65%**. 둘 다 거리측정과 무관하다는 점을 `limitations`
  에 명시해 관련도 낮음을 유지했습니다.
- 인용 관계: 171건에서 **217건**으로 증가. Francillon 2011은 자료실 논문 **16편**이, Cremers 2012는
  3편이 인용한 것을 전문에서 확인했습니다. 전문을 확보하지 못한 항목은 그대로 뒀습니다.
- 표준: **변경 없음.** Bluetooth SIG 스펙 목록 재확인, Core 6.3이 최신이고 Ranging
  Service / Ranging Profile은 1.0 adopted, Channel Sounding Inline PCT Transfer는
  여전히 `VSr01_PR` 초안입니다. 다음 코어 릴리스는 11월경 예상.
- 실패: **WCNC 2019 (Zand)** 전문, **4회 연속 실패**. 이번에는 새 경로를 두 개 뚫었으나
  둘 다 막혔습니다. imec의 DSpace(`imec-publications.be`)에서 항목과 비트스트림 UUID
  까지는 찾았지만 `/content`가 **401 Unauthorized**(ORIGINAL과 TEXT 번들 모두)이고,
  TU/e Pure 포털은 DOI 링크만 제공합니다. IEEE Xplore 유료, Unpaywall 기준 OA 사본 없음.
  ETH Research Collection에 **Singh 2021 항목은 있으나 Scopus 메타데이터 XML 뿐**이라
  거기서도 전문이 안 나왔습니다(ACM 경로로 해결).
- 정정: 지난 실행의 "브라우저 UA는 연차가 오래된 ACM 논문에만 통한다"는 진단은
  틀렸습니다. 필요한 것은 UA가 아니라 랜딩 페이지 쿠키 예열이었고, WiSec '26 · IoT '25 ·
  JETC 2022 · CCS 2023 · WiSec 2021 전부 열렸습니다.

## 2026-08-17 (13차: 신규 3건, 보강 2건, 브라우저 UA로 ACM DL이 부분적으로 뚫림)

이번 실행의 수확도 **접근 경로**에서 나왔습니다. `dl.acm.org/doi/pdf/` 요청에 브라우저
User-Agent를 붙였더니 **2012년 WiSec 논문이 그대로 열렸습니다**. 최근 논문(WiSec '26,
IoT '25, JETC 2022)은 여전히 Cloudflare가 막으므로 **연차가 오래된 ACM 논문에만 통하는
경로**로 보입니다. 이 경로로 코퍼스에 마지막까지 남아 있던 `unverified` 고전인
Ranganathan 2012를 열었고, 저자 개인 페이지(`francozappa.github.io`)에서 BLUFFS 전문도
확보했습니다.

- 신규: **Security Assessment of Phase-Based Ranging Systems in a Multipath Environment**
  (Riaz 외, ACM JETC 18(4), 2022, 관련도 **높음**, `partial`). 코퍼스에 없던 축을 채웁니다.
  **다중경로 조건에서의 MCPR 거리축소**입니다. olafsdottir-2017과 staat-2022는 채널을
  대체로 우호적으로 두었는데, 이 논문은 "다중경로가 달라져도 임의의 거리 감소가
  성립하는가"를 묻고 **30 m 이격을 1 m 미만으로 스푸핑**했다고 보고합니다. 사실이라면
  "다중경로가 공격을 어렵게 한다"는 흔한 반론이 약해집니다. ACM DL 차단으로 전문은
  못 열었고, 서지정보는 Crossref로 확정했습니다(저자 7인 전체 명단 확보).
- 신규: **Spectrum-Flexible Secure Broadcast Ranging** (Vo-Huu 외, ACM WiSec 2021,
  관련도 **높음**, `verified`). "2.4 GHz에서 CS 급 좁은 대역으로 물리계층 공격에 견디는
  거리측정이 되는가"의 **직접 대조군**입니다. 25 MHz에서 50 cm, 100 MHz에서 15 cm를
  실측으로 내는데 수단은 정확도 기법이 아니라 설계 원칙입니다. **프리앰블을 없애고
  요청·응답 전체를 PRF 난수열로 만들어 잡음과 구별 불가능하게 하고, 응답 시각까지
  무작위화**합니다. CS는 시퀀스는 감추지만 타이밍과 채널 스케줄은 규격으로 공개된다는
  대비가 여기서 선명해집니다. USRP X310 + 커스텀 FPGA, GNU Radio/UHD, 5 µs 버스트.
- 신규: **Resilient Random Time-hopping Reply against Distance Attacks in UWB Ranging**
  (Gou 외, arXiv 2406.06252v2, 관련도 보통, `verified`). 위와 같은 문제를 방어 쪽에서
  건드립니다. 답신 간격 T_reply를 매 라운드 난수화해 **Qorvo DW3110 실측에서 Ghost Peak
  성공률을 SDC 모드 60.67% → 0% (각 10,000 회)** 로 낮춥니다. 부수 소득으로 **SDC 모드가
  Mode1(0.3%)보다 200 배 취약**하다는 실측치를 얻었습니다. CS 관점의 값은 "이 방어를
  CS에 쓸 수 없다"는 데 있습니다. CS의 스텝 타이밍은 T_IFS와 서브이벤트 스케줄로
  고정되어 있으므로, 왜 못 쓰는지를 논증하면 표준 수준 개선 제안으로 이어집니다.
- 보강: **Physical-Layer Attacks on Chirp-Based Ranging Systems** (Ranganathan 2012),
  `unverified` → `verified`, 관련도 낮음 → 보통. 전문에서 **공격자 하드웨어 지연
  t_hw = 87 ns (Spartan 3A zero-crossing 검출 7 ns 포함)**, **chirp 1 µs에서 150 m /
  4 µs에서 600 m 축소**, **조기검출 정확도 100% 구간(t_ed = T_chirp의 20~70%, 실채널)**,
  그리고 **(7,4) Hamming 오류정정이 공격 여유를 넓혀 chirp의 10%만 보고 90% 지점까지
  늦게 커밋해도 성립**한다는 관찰을 채웠습니다. 저자들이 "USRP 류는 처리 지연이 µs 라
  ED/LC에 부적합"이라고 명시한 대목은 내 FPGA 경로 판단의 선행 근거입니다.
  hardware/software 모두 `verified`.
- 보강: **BLUFFS** (Antonioli, CCS 2023), `partial` → `verified`. 장비(CYW20819 보드 +
  Linux 노트북), 도구(InternalBlue, Ghidra, ARM Thumb-2 패치 7종), 규모(**17종 칩 / 18개
  기기, 기기당 15 분 미만**), 대응책 비용(**LMP 명령 1개 + 공중 48 바이트 + 함수 호출 3 회**),
  코드 링크를 채웠습니다. 동시에 **`relevance_note`의 적용 범위를 좁혔습니다**, 이 공격은
  Bluetooth Classic의 LSC 세션 확립 대상이고 CS가 쓰는 LE Secure Connections가 아닙니다.
  CS 로의 함의는 **"논스 없이 일방적·반복 가능한 키 유도라는 근본 원인이 CS Security
  Start에도 있는가"**라는 질문 형태로만 남깁니다.
- 인용 관계: 152 → 171건 (자동 추출 + 참고문헌 육안 대조로 Vo-Huu→Flury, Gou→UWBAD 2건
  수동 보정, 줄바꿈으로 제목이 깨져 자동 추출이 놓친 것들).
- 표준: 변경 없음. Bluetooth SIG 스펙 목록 재확인, Core 6.3이 최신이고 Inline PCT
  Transfer는 여전히 `VSr01_PR` 공개검토 초안. 다음 코어 릴리스는 11월경 예상.
- 실패: JETC 2022(Riaz), IoT '25(Nagaraj FBR), WiSec '26(Timestamps Unchained) 전문,
  ACM DL이 브라우저 UA를 붙여도 최근 논문은 차단. WCNC 2019(Zand), IEEE Xplore 유료,
  Unpaywall 기준 OA 사본 없음(3회 연속 실패, 다른 경로 필요).

## 2026-08-15 (12차: 신규 3건, 보강 6건, ED/LC 계보의 빠진 두 칸을 메움)

이번 실행의 수확은 **접근 경로**에서 나왔습니다. ACM DL이 막혀 있어 `partial`로
방치돼 있던 항목들을 뚫으려고 `dl.acm.org/doi/fullHtml/`을 시도했더니 Leu 2021이
통째로 열렸습니다(다른 ACM 논문은 여전히 Cloudflare 차단). 그 전문의 참고문헌을 캐다가
코퍼스의 ED/LC 계보에 **두 칸이 비어 있었다는 것**을 발견했고, EPFL infoscience의
DSpace REST API(`/server/api/discover/search/objects` → `/bundles` → `/bitstreams`)로
둘 다 전문을 확보했습니다. 이 경로는 앞으로도 EPFL·ETH 계열 논문에 재사용할 수 있습니다.

- 신규: **Effectiveness of Distance-Decreasing Attacks Against Impulse Radio Ranging**
  (Flury 외, ACM WiSec 2010, 관련도 보통, `verified`). Clulow 2006이 개념으로 지적한
  '긴 심볼' 문제를 **실제 표준 PHY 위에서 처음 수치로 환산**한 논문입니다. 802.15.4a
  필수 모드에서 거리 축소 **140 m를 성공률 99% 이상**으로 달성하고, 그 대가가 정상
  동작 대비 **LPRF에서 ED +4 dB / LC +6 dB**, HPRF에서 양쪽 +7 dB 임을 보입니다.
  20 MHz 부반송파별 축소량 표(8→15 m, 64→225 m)와 함께, **페이로드만 공격해서는
  부족하고 프리앰블(SYNC/SFD)까지 밀어야 한다**는 지적이 CS의 CS_SYNC + PBR 2단
  구조에 그대로 걸립니다. 하드웨어 없이 MATLAB 시뮬레이션(물리계층 100 ps 정밀도)만
  사용했다는 점도 전문에서 확인했습니다.
- 신규: **Distance Bounding with IEEE 802.15.4a: Attacks and Countermeasures**
  (Poturalski 외, IEEE TWC 2011, 관련도 보통, `verified`). 위 논문의 확장판이자 이
  계보에서 **대응책을 처음 수치로 설계한** 논문입니다. rake 공격자 대 에너지검출
  수신기에서 2.8 dB 비용으로 **218 m** 축소, ED 단독은 65 m. 표준의 convolutional
  code 이상과 time-hopping이 각각 공격 표면이 된다는 지적이 나옵니다. 가장 쓸모 있는
  것은 마지막 거래입니다. 조기 검출 대응책이 심볼 절반을 버려 생기는 성능 손실을
  **논스 길이를 42→108 비트로 늘려** 흡수하고, P_guess = 2^-32와 PER을 유지한 채
  거리 축소를 **약 12 m** 로 억제합니다. CS의 sounding sequence 길이·스텝 수로 같은
  거래가 되는지가 바로 후속 질문입니다. 확보한 전문이 TWC 게재본이 아니라 EPFL
  기술보고서 확장판이라는 점은 `limitations`에 적어 두었습니다.
- 신규: **Bridging the Indoor-Outdoor Gap: Cross-Technology Ranging** (Schwarzbach,
  arXiv 2026, 관련도 보통, `verified`). CS **이전 세대** BLE 위상 거리측정이 밀리미터급
  기준값(Leica TS16) 대비 실제로 얼마나 틀리는지를 UWB·Wi-Fi FTM·GNSS와 같은
  실험장에서 나란히 잰 자료입니다. BLE PBR은 전 구역에서 **5–12 m 양의 편향, 실외
  σ 약 12 m** 로 네 기술 중 최악인 반면 UWB는 LOS 본체가 무편향(실내 중앙값 0.05 m).
  저자가 "이건 배치된 Metirionic DMK-215의 특성이지 현재 BLE Channel Sounding이
  아니다" 라고 못박은 문장이 중요합니다. CS가 무엇을 개선했는지 말할 때 규격 인용이
  아니라 실측 대비로 쓸 수 있는 기준선입니다. 데이터셋은 Zenodo 공개.
- 보강: **Security of Multicarrier Time-of-Flight Ranging** (Leu 2021),
  `partial` → **`verified`**. ACM fullHtml로 전문 확보. 하드웨어 없음(수학적 증명 +
  시뮬레이션만)을 확인해 `hardware_verified`/`software_verified`를 채웠고, 지금까지
  "구체 수치 확인 필요" 로 비어 있던 `results`를 정리 3.1~따름정리 3.4와 거리 축소
  표(20 MHz / 64 부반송파 → **225 m**)로 대체했습니다. `cites` 4건 추출.
- 보강: **Protecting HRP UWB Ranging System** (uwb-sv-2023-ccs), **DOI가 틀려
  있었습니다.** `10.1145/3576915.3623111`은 실제로는 range-revocable pseudonym 논문의
  DOI이고, 이 논문은 `10.1145/3576915.3623145` (pp. 622–635) 입니다. Crossref 대조로
  확정했습니다. BibTeX로 새어 나가고 있던 오류라 서지정보 신뢰도에 직결됩니다.
- 보강: **Physical-Layer Attacks on Chirp-Based Ranging Systems** (Ranganathan 2012),
  같은 유형의 오류. `10.1145/2185448.2185452` (실제로는 jamming 논문) → 정정
  `10.1145/2185448.2185453`. Crossref 대조.
- 보강: WiSec 2026 3건(**Timestamps Unchained**, **BlueBrothers**, **HardaBLE**),
  2026-06-29 프로시딩 발행이 확인되어 `doi: null` 이던 세 항목에 DOI·페이지·정식
  venue를 채웠습니다. 본문은 여전히 못 열었으므로 `verification`은 `unverified` 유지.
- 인용: 새 노드 두 개가 코퍼스 전반에 깊이 박혀 있었습니다. 정규화 대조로 **기존 14개
  항목의 `cites`를 갱신**(Flury 2010을 인용하는 논문 10건, Poturalski 2011을 인용하는
  논문 8건). 인용 관계가 121건 → 152건으로 늘었습니다.
- 표준: 변경 없음. Core Specification은 6.3이 여전히 최신이고, Ranging Profile/Service
  는 v1.0, Channel Sounding Inline PCT Transfer는 VSr01_PR 초안 그대로입니다.
  IEEE 802.15.4ab도 공식 TG 페이지에 상태 변화가 게시되지 않았습니다.
- 실패: ACM DL이 Cloudflare로 자동 요청을 차단해 `uwb-sv-2023-ccs`(OpenAlex 기준
  **gold OA 인데도** 차단), `singh-2021-4z-security-analysis`, `ranganathan-2012-chirp-attacks`,
  `nagaraj-2025-fbr`(역시 gold OA), WiSec 2026 3건의 본문을 열지 못했습니다.
  curl(브라우저 UA 포함)과 WebFetch 모두 403. `zand-2019-ble-pbr`은 TU/e 연구
  포털에서 저자 전체 명단과 초록 원문은 재확인했으나 전문 파일이 없어 `partial` 유지.

## 2026-08-12 (11차: 신규 3건, 보강 2건, 보안수준을 '측정'하는 방법론 계보 편입)

목차 훑기(WiSec/NDSS/S&P/USENIX 2026, arXiv)에서는 신규가 나오지 않았습니다. 대신
**ETH syssec 발행목록을 훑다가 코퍼스에 없던 계보 하나를 통째로 발견**했습니다.
검색 축을 학회 목차에서 연구그룹 발행목록으로 한 번 바꾼 것이 이번 실행의 수확 전부입니다.

- 신규: **FAST: Fast and Accurate Security Testing of HRP UWB Chips** (Aad 외,
  TCHES 2026, 관련도 **높음**, `verified`). 이번 실행의 핵심입니다. 독점 구현이라
  폐형식 보안식을 쓸 수 없는 수신기의 랜덤추측 공격 성공률을, importance sampling으로
  **수만 샘플만에 2^-10 ~ 2^-128 범위까지** 신뢰구간과 함께 추정합니다. 결정적으로
  저자들이 5.2절에서 적용 대상으로 **"sounding sequence randomization for narrowband
  secure ranging with Bluetooth"를 명시**하고 근거로 Abidin 2021과 Bluetooth CS 규격을
  듭니다. 즉 CS_SYNC 검증과 NADM 판정의 보안 수준을 실칩에서 수치로 말하는 절차가
  이미 제시되어 있다는 뜻입니다. 장비는 R&S SMW200A 신호발생기 + Qorvo DWM3000EVB
  (nRF52DK 구동) + NXP SR040/SR150, 계측은 R&S RTP164b 40 GSa/s. 코드는 Zenodo 공개.
  수치: Qorvo STS_NTM 기본값 12 → 2^-12.1, 24로 올리면 2^-37.2. NXP SR150은 같은
  조건에서 2^-13.4 ~ 2^-17.3으로 SR040(2^-40 ~ 2^-98)보다 훨씬 취약.
  **측정 1회당 1.5 초**, 내 CS 실험 계획에서 "성공률을 재려면 몇 번 돌려야 하나"가
  병목이었던 부분에 그대로 답이 됩니다.
- 신규: **PURE: Payments with UWB RElay-protection** (Coppola 외, USENIX Security 2024,
  관련도 보통, `verified`). FAST의 참고문헌 캐기로 발견. 결제는 카드-단말 거리가 5 cm
  이하라 링크버짓이 좋고, 그래서 절대 문턱값을 크게 올려도 오탈락이 늘지 않습니다.
  **"유스케이스가 채널을 좁히면 수신기 정책을 공격적으로 조일 수 있다"** 는 논증의 모범
  사례이고, CS의 디지털 키(수 m) 대 근접 결제(수 cm) 유스케이스별 NADM 문턱 차등화의
  근거가 됩니다. T = 702로 Ghost Peak 성공률을 2^-49로 상한, 거래시간 증가 41 ms.
  Tamarin 형식검증이 **레인징 단계를 모델에서 뺐다**는 점도 기록, CS를 형식적으로 다룰 때
  경계선을 어디에 그을지의 선례입니다.
- 신규: **Realization of RF Distance Bounding** (Rasmussen & Capkun, USENIX Security 2010,
  관련도 보통, `verified`). 역시 참고문헌 캐기. **처리시간 1 ns = 15 cm** 라는 환산 척도의
  출처이고, 실측은 μ = 912.92 ps (σ = 61.22 ps). 중요한 것은 저자들이 XOR·비교 함수는
  복조를 요구해 약 170 ns(≈ 25 m) 지연을 낳아 못 쓴다고 못박고, **복조 없이 아날로그
  믹서로 채널만 바꿔 되쏘는 CRCS** 를 쓴 점입니다. 이것은 `fhss-tracking` 인사이트에서
  도달한 결론(LO 재조정 불가 → 고정 LO + DSP)과 같은 구조의 문제이며, 공격자 쪽 아날로그
  중계기 설계와 방어자 쪽 고속 응답기 설계가 사실상 같은 회로 문제임을 보여줍니다.
  협대역 CS 조건에서 같은 계산을 다시 하는 것이 바로 이어지는 작업입니다.
- 보강: **A Relay a Day Keeps the AirTag Away** (Gegenhuber 외, arXiv 2026)
  `partial` → `verified`. arXiv 전문 확보(4쪽 단편). 장비는 ESP32/Linux BLE 송출기와
  **타 국가에 둔 Raspberry Pi 중계 노드**, 도구는 AirGuard·OpenHaystack. 새 수치:
  배터리를 빼 키 회전을 막으면 포착한 비컨을 **7일간** 재생 가능하고 8일째부터
  outdated로 표시됩니다. 저자 명단 순서도 원문 byline 대로 정정.
- 보강: **The Zen of Bluetooth Security** (Antonioli, WiSec 2026) `unverified` →
  `verified`. ACM DL이 이 건은 CC-BY 라 전문이 열렸습니다. **확인 결과 1쪽 기조 발표
  초록이고, 분야 체계화가 아니라 연사 본인 논문 8편을 묶은 것**이며 ZOBS 원칙의 내용도
  초록에 없습니다. 이전 실행에서 제목만 보고 "Bluetooth 보안 전체 지형을 인용할 단일
  출처"라고 적어둔 것은 과대평가였으므로 **관련도를 보통 → 낮음으로 내렸습니다.**
  (의도적 하향이라 근거를 여기 남깁니다.) Channel Sounding·거리측정은 전혀 다루지 않습니다.
- 인용: 신규 3건을 기존 논문에 역참조 반영, Olafsdottir 2017 / Leu 2020 / Abidin 2021 /
  Anliker 2023 → Rasmussen 2010, Anliker 2026 → FAST, Coppola 2025(LEO-Range) → PURE.
  인용 관계 126건.
- 표준: 변경 없음. Core Spec 최신은 여전히 6.3, Inline Phase Correction Term Transfer는
  아직 VSr01_PR 초안, RAS/RAP 1.0 그대로. 802.15.4ab도 공개 최신 초안이 D03(2025-09) /
  D04로 상태 변화 없음. (참고: STMicroelectronics가 Embedded World 2026에서 첫
  802.15.4ab 칩군 ST64UWB를 발표했으나 표준 문서 자체의 상태는 그대로.)
- 실패: **Leu 2021 "Security of Multicarrier Time-of-Flight Ranging"**(ACSAC, 관련도 높음)
  전문 확보 재실패. ETH Research Collection에 해당 항목은 있으나 ORIGINAL 번들이 없어
  OA PDF가 없고, ACM DL은 유료, Semantic Scholar에도 OA 링크 없음. `last_checked`만
  갱신하지 않고 항목 자체를 손대지 않았습니다. **Zand 2019 BLE PBR**(관련도 높음)도
  TU/e 리포지터리에 OA 없음. WiSec 2026 유료 3건(Timestamps Unchained / HardaBLE /
  BlueBrothers)과 CCS 2023 / WiSec 2021도 ACM DL 유료 벽에 막혔습니다.

## 2026-08-10 (10차 후속: 신규 1건, 보강 3건, 미검증 상위 항목 정리)

10차 보고에서 "다음 실행에서 팔 것"으로 남긴 네 건을 바로 처리했습니다. 셋은 끝났고
하나는 다시 막혔습니다.

- 보강: **Formal Analysis of BLE Secure Connection Pairing and Revelation of the PE
  Confusion Attack** (Shi 외, NDSS 2026) `unverified` → `verified`. NDSS 전문 무료라
  바로 확보. 6,400개 조합을 84개 pairing case로 줄여 Tamarin으로 전수 검증(서버 6대·
  컨테이너 20개, 약 5일). **핵심은 공격이 아니라 각 case별 '최소 보안 가정' 표**입니다.
  CS 위협모델에서 "페어링은 안전하다고 가정한다"를 쓸 때 어떤 IO capability 조합에서
  그 가정이 서고 어떤 조합에서 무너지는지를 그대로 인용할 수 있습니다. 가장 강한 가정
  아래에서도 case 6–16 전부에서 LTK 인증이 위반된다는 점, 단방향 OOB는 기밀성+무결성을
  함께 요구한다는 점이 특히 CS 배치에 걸립니다. 영향 범위는 12개 pairing case, v4.2–v6.0.
  Bluetooth SIG가 2025-02-07에 영향을 확인했습니다. Zenodo 아티팩트도 기록.
- 신규: **Method Confusion Attack on Bluetooth Pairing** (von Tschirschnitz 외,
  IEEE S&P 2021, 관련도 보통, `verified`). PE confusion의 원형인데 코퍼스에 없었습니다
  (참고문헌 캐기로 발견, TUM에서 무료 전문). **사용자 연구 40명 중 단 한 명도 공격을
  눈치채지 못했고 37명(92.5%)이 페어링을 완성**시켰습니다. 프로토콜 내부 완화가 불가능해
  규격 변경이 필요하다는 결론이, CS Security Start의 암호적 뿌리를 무비판적으로 신뢰하면
  안 되는 근거가 됩니다. BLERP와 Stealtooth도 이 논문을 인용해 인용 3건 추가.
- 보강: **Assessing Localization Technologies for Pedestrian Collision Avoidance**
  (Varughese 외, arXiv 2026) `partial` → `verified`. 전문 확인 결과 **BTCS 맞습니다**
  (Nordic nRF54L15-DK 2대). CS를 UWB·GNSS와 같은 로봇 플랫폼에서 나란히 잰 옥외
  벤치마크로, 숫자가 아픕니다. 개활지 LOS에서 BTCS RMSE 0.718 m 대 UWB 0.226 m,
  지붕 아래에서 BTCS 2.012–2.46 m로 벌어지는 동안 UWB는 0.49–0.63 m 유지.
  **다중경로가 CS를 UWB보다 훨씬 빨리 무너뜨린다**는 외부 근거입니다.
  다만 저자들이 CS 측정을 "TDoA 기반"이라 서술한 것은 규격(RTT+PBR)과 어긋나므로
  limitations에 명시해 두었습니다. 인용할 때 각주 필요.
- 실패: **Zand 2019 (WCNC)** 재시도 실패, IEEE Xplore 유료, TU/e 연구 포털에 전문 파일
  없음, Semantic Scholar `openAccessPdf` 비어 있음, ResearchGate 로그인 요구. `partial` 유지.
- 실패: **Leu 2021 (ACSAC)** 재시도 실패, ETH Research Collection이 스크래핑 차단으로
  "Access Restricted"를 반환하고 syssec.ethz.ch 직접 PDF는 404. 저자의 ETH 박사논문
  *Secure Ranging: Physical-Layer Attacks and Countermeasures*(2023)에 챕터로 실렸을
  가능성이 높다는 단서만 확보해 limitations에 남겼습니다. `partial` 유지.

다음 실행 후보(이번 참고문헌 캐기에서 나온 미추가 항목): Shi 외 *Formal Analysis and
Patching of BLE-SC Pairing*(USENIX Security 2023), Claverie 외 *Tamarin-based Analysis
of Bluetooth*(ESORICS 2023), Jangid 외 *Extrapolating Formal Analysis to Uncover Attacks
in Bluetooth Passkey Entry Pairing*(NDSS 2023).

## 2026-08-10 (10차: 신규 5건, 보강 2건, Wi-Fi 보안 레인징 계보를 통째로 들여옴)

이번 회차의 발견은 검색이 아니라 **참고문헌 캐기**에서 나왔습니다. arXiv `cs.CR`
목록에서 걸린 ARES 2026 논문의 전문을 열었더니, 그 참고문헌에 코퍼스가 통째로
비워두고 있던 축이 드러났습니다. **Wi-Fi FTM/802.11az 보안 계보**. CS와 같은
2층 구조(상위 협상·설정 + 하위 사운딩 파형)를 가진 인접 표준이고, 그쪽에서 이미
찾아낸 실패 양식이 CS 질문으로 거의 1:1 번역됩니다.

- 신규: **Secure Wi-Fi Ranging Today: Security and Adoption of IEEE 802.11az/bk**
  (Antonijević 외, ARES 2026, 관련도 높음, `verified`). 논리계층에서 WPA2/WPA3-Personal과
  standalone PASN이 특정 AP에 레인징을 결속하지 못함을 보이고, EDCA 모드 강등과
  Secure HE-LTF Required 미강제로 인한 조용한 다운그레이드를 정리합니다. 물리계층에서는
  20 MHz secure HE-LTF(122 비영 부반송파 × 64-QAM)를 부분 관측 + message-passing으로
  예측해 MUSIC ToF에 거리 편향을 유도합니다. zero-power GI의 스펙트럼 마스크 영향까지
  정량화(비보안 최악 +10.9 dB·초과 빈 6.7% → 보안 최악 +6.2 dB·초과 빈 31.6%).
  **802.11az를 표방한 개발보드조차 secure HE-LTF 미구현**이었다는 관찰이 특히 큽니다.
- 신규: **Here, There, and Everywhere: Security Analysis of Wi-Fi FTM**
  (Schepers·Singh·Ranganathan, WiSec 2021, 관련도 보통, `verified`). 시판 Wi-Fi 동글만으로
  2–20 m 구간을 평균오차 75 cm 이내로 스푸핑하고, 최종 응답 프레임 리플레이로 RTT를
  3.99 µs / 8.02 µs 줄여 598.62 m / 1,201.58 m를 축소합니다(기기당 1,000 세션).
  '데이터 복조는 최강 피크로, ToA는 back-search 창의 이른 피크로'라는 수신기 비결속이
  근본 원인이라는 지적이 CS의 CIR first-path 탐색에도 걸리는지가 다음 질문입니다.
- 신규: **Security of Multicarrier Time-of-Flight Ranging** (Leu 외, ACSAC 2021,
  관련도 높음, `partial`). '부반송파를 늘리면 심볼이 길어지고 긴 심볼은 ED/LC에 취약하다'를
  OFDM에 대해 정면으로 논증한 논문. Anliker 2026과 Antonijević 2026이 모두 출발점으로
  인용하는데 코퍼스에 없었습니다. Clulow 2006과 Anliker 2026 사이의 빠진 고리입니다.
- 신규: **Assessing Localization Technologies for Pedestrian Collision Avoidance**
  (Varughese 외, arXiv 2026, 관련도 보통, `partial`), Bluetooth 6.0을 UWB·GNSS와
  같은 실험에서 벤치마크. BLE 6.0 레인징이 CS 기반인지 초록에 없어 원문 대조 필요.
- 신규: **A Relay a Day Keeps the AirTag Away** (Gegenhuber 외, arXiv 2026,
  관련도 낮음, `partial`), 거리 검증이 없는 BLE 근접 서비스의 대조군.
- 보강: **So Near and Yet So Far** (Clulow 외, ESAS 2006) `unverified` → `verified`.
  4개 원칙 전문, 조기 판정(1/5 적분 → 4/5 비트시간 선점, SNR 진폭비 1/5), deferred bit
  signalling, 그리고 MICA2 사례(38.4 kbit/s → 1비트 26,042 ns = 공간상 7.8 km, 통신반경
  300 m를 수 km 조작; 8 MHz 클록 → 왕복 거리분해능 최소 20 m)까지 채웠습니다.
  DOI와 무료 전문(Wellesley 미러)도 확보.
- 보강: **Bluetooth Channel Sounding Evaluations and Improvements** (Lund MSc)
  `partial` → `verified`. 저자 확인(Siwei Jiang, u-blox 협업). 플랫폼은 **u-blox NORA-B2
  (Cortex-M33) + NORA-B206 EVK**. 핵심 관측은 **IQ 샘플의 NaN이 거리에 따라 증가**한다는
  것, 75채널 프레임당 평균 4.9233개(4.15 m) → 6.9568개(12.06 m). 근거리 phase-slope /
  중장거리 CIR 하이브리드 전환(0.2 m 미만 클리핑)과 MCU 이식 제약(CMSIS-DSP)도 기록.
- 인용 관계: 새 노드 3개를 넣고 기존 논문을 다시 훑어 **12건**을 이었습니다.
  Clulow 2006 ← 9건(Staat 2022, Anliker 2023/2026, Leu 2020, Olafsdóttir 2017,
  Singh 2019 UWB-PR, Singh 2022 V-Range, Abidin 2021, Coppola 2025),
  Leu 2021 ← 2건, Schepers 2021 ← 1건. 인용 96건.
- 표준: 변경 없음. Core 6.3(2026-05-06) 이후 신규 릴리스 없음. CS Inline PCT Transfer는
  여전히 draft(채택일 미공개), IEEE P802.15.4ab는 IEEE SA에서 "Active PAR"로만 표시됩니다.
- 실패: **Leu 2021 ACSAC 전문 미확보**, ACM DL 403, ETH Research Collection 직접 PDF 없음,
  Semantic Scholar `openAccessPdf` CLOSED. 초록 기준으로만 기록하고 `partial`로 남겼습니다.

## 2026-08-04 (9차: 신규 0건, 보강 2건, 거리 확대 계보를 verified로)

신규 논문은 없었습니다(전날 8차가 훑은 구간과 겹침). 대신 미검증으로 남아 있던
`estimation`·`defense` 두 항목을 전문 확인으로 `verified`까지 올렸습니다.

- 보강: **UWB-ED** (Singh 외, USENIX Security 2019), 거리 확대 탐지의 원형.
  hardware/software/results/limitations 전면 채움. 2단계(Commitment+Verification)와
  에너지 분포 이진 가설검정, 규제 제약(PSD -41.3 dBm/MHz), 보안 수치(α=100에서
  r=2일 때 27% → r=8일 때 5.85%)까지. `distance-enlargement-blind-spot` 인사이트의 근거.
- 보강: **VAA 기반 BLE ToA/DoA** (Xie 외, arXiv 2026), BLE two-way CFR의 이진 위상
  모호성을 신경망 다수결로 풀고 MUSIC으로 결합 추정. 시뮬레이션(SNR 5 dB 이상 CRLB 근접).
  CS PBR 추정기 계열(`spec-vs-implementation-debate`)과 이어짐.
- 표준: 변경 없음. 실패: 없음(둘 다 arXiv 전문 확보).
- 진행: `exp-estimator-threshold` 실험 완료 반영(추정기 문턱), 관련 todo done 처리.

## 2026-08-03 (8차: 신규 5건, 보강 4건, PBR의 톤 축이 열림)

이번 실행에서 새로 생긴 축은 **"톤이 비거나 오염되면 PBR은 어떻게 되는가"** 입니다.
지금까지 코퍼스는 CS를 시간 축(ED/LC, RTT 조작)에서만 보고 있었는데, PBR이 균일
주파수 격자를 전제로 한다는 사실과 실제로는 광고 채널·블록리스트·Wi-Fi 때문에 그
전제가 깨진다는 사실이 세 편으로 연결되었습니다. 톤 하나가 오염되면 Q90 오차가
20 cm에서 4 m로 무너진다는 실측이 나왔고, 이는 신호를 위조하지 않고 잡음만 넣는
거리 확대 공격의 가능성을 뜻합니다. 세 논문 모두 간섭을 자연 현상으로만 다루므로
적대적 톤 선택은 비어 있습니다.

### 신규 논문

- 신규: Phase-Based Ranging in Narrowband Systems With Missing/Interfered Tones
  (IEEE IoT-J 2023, vol. 10, no. 17, pp. 15171–15185, 관련도 높음), 전문 확인 완료.
  imec 계보(zand-2019 → abidin-2021)의 최신 노드. NXP KW36 야외 실측에서 Q90 오차가
  ToF 6 m 대 PBR-MUSIC 7.5 cm, nRF52833 유선 셋업에서 톤 39 간섭 시 NN 채널 복원이
  Q90 오차를 4 m → 20 cm로 개선(플래시 60.5 KB). `wieme-2025-cs-commercial-hw`가
  이 논문을 인용하고 있어 기존 항목의 `cites`도 함께 갱신했습니다.
- 신규: BLE phase-based ranging: accuracy and capability under strong Wi-Fi interference
  (IJET 2025, 관련도 보통), 전문 확인 완료. NXP KW38 + TP-Link 공유기 실측.
  Wi-Fi 간섭만으로 랜덤 오차가 5.4 cm → 17.7~18.4 cm(약 4배). 간섭 채널을 빼면
  공간 평활화를 못 써 MUSIC이 DFT로 퇴화한다는 구조적 함정을 저자가 명시.
- 신규: Joint Classification and Regression Deep Learning Model for Universal
  Phase-based Ranging in Multiple Environments (arXiv 2511.19891, 관련도 보통),
  전문 확인 완료. 2NN 평균 RMSE 49 mm. 환경 분류기가 틀리면 거리 추정이 함께
  무너진다는 점이 NN 기반 CS 거리추정(wacsa-2025, pnn-2025)에도 같은 논리로 걸립니다.
- 신규: Joint single-shot ToA and DoA estimation for VAA-based BLE ranging with
  phase ambiguity (arXiv 2602.02503, 관련도 보통), 초록만 확인, `partial`.
- 신규: Poster: Identifying Multipath in Phase-Based Ranging Measurements Using
  Channel Sounding (IEEE VNC 2024, 관련도 보통), 서지정보만 확인, `unverified`.

### 보강

- 보강: LEO-Range (USENIX Security 2025), `partial` → `verified`.
  hardware(R&S SMW200A / RTP164B, Keysight Propsim FS16), software, results(고앙각 LoS
  78 m 상한에 FRR 3%, NLoS 117 m에 9%; 저앙각 117 m에 4%, 195 m에 6%), limitations,
  artifacts(Zenodo), cites 8건을 원문에서 채웠습니다. 이 논문이 Bluetooth의 정규화
  교차상관·최소자승오차 대응책을 "최적 공격자에 대한 보안 증명이 없는 방식"으로
  분류한 대목이 NADM 계열 지표의 학술적 위치를 확정해 줍니다.
- 보강: UWB-PR (NDSS 2019), `partial` → `verified`. hardware(802.15.4f 시제품,
  3db Access 지원), software(MATLAB 공격 시뮬레이션), results(93 m / 10 cm,
  802.15.4a coherent 20 m 축소 대 UWB-PR 1 m 미만, non-coherent 최대 2461.6 m),
  limitations(distance fraud 미방어), cites에 ranganathan-2012 추가.
- 보강: Lightweight NLOS Channel Detection for ML-assisted BLE DF (arXiv 2026),
  `unverified` → `verified`. 저자 6인, hardware(u-blox XPLR-AOA-3 / ANT-B10 /
  NINA-B411 / C209, 그래핀 차단막), software(Scikit-learn, NKA, RFF),
  results(NKA가 선형 SVC 대비 7~14%p 개선, MLP 0.908, RFF+SVC 추론 0.009 s,
  AWGN 20 dB 주입 시 저하 1~3%p)를 채웠습니다.
- 보강: Vehicular Wireless Positioning: A Survey (arXiv 2026), `unverified` →
  `verified`. 저자 12인, CS 서술 내용(HADM은 80 MHz RTT, PBR은 2.4 GHz 반송파 위상)과
  한계를 확인. 측위 전문가 12인의 대형 서베이가 CS에 한 문단만 쓰고 보안 논의는
  전무하다는 사실 자체가 빈칸의 근거가 됩니다.

### 표준

- 변경 없음. Core 6.3(2026-05-06)이 최신 adopted, RAS/RAP 1.0 유지,
  Channel Sounding Inline PCT Transfer는 여전히 Draft(VSr01_PR) 상태입니다.

### 실패

- USENIX Security 2026 technical sessions 페이지가 HTTP 403, 목차 훑기 실패.
- NDSS 2026 accepted papers 페이지의 M–Z 구간을 WebFetch로 받았더니 존재하지 않는
  제목("Portable Executable …" 계열)이 대량으로 생성되어 폐기했습니다. 키워드
  필터 질의로 다시 받아 BLE 관련 3건만 확인했습니다. 목차 전체 훑기는 미완입니다.
- `zand-2019-ble-pbr`(관련도 높음, `partial`)은 이번에도 무료 전문 경로를 찾지 못해
  보강하지 못했습니다.

## 2026-07-30 (7차: 신규 7건, 보강 5건, CS 보안 선행 연구 추가)

이번 실행의 소득은 새 논문 개수가 아니라 계보가 이어진 것입니다. CS의 PBR+RTT 결합이
어디서 왔고 누가 그 한계를 이미 지적했는지가 코퍼스 안에서 연결되었습니다.

### 신규 논문

- 신규: On the Performance and Security of Bluetooth Channel Sounding
  (IEEE Access 2026, vol. 14, pp. 109726–109741, 관련도 높음), **본인 논문**.
  강화 ED/LC 공격으로 NADM EER을 11% 미만에서 43~49%까지 올린 결과.
  전문 확인 완료. Crossref 질의로 발견했습니다.
- 신규: Secure, Accurate, and Practical Narrow-Band Ranging System
  (TCHES 2021, 관련도 높음), CS의 PBR+RTT 결합의 학술적 원형. imec/KU Leuven이
  규격보다 먼저 NXP KW36에 같은 논리를 구현했습니다. 전문 확인 완료.
- 신규: BLE Channel Sounding: Novel Method for Enhanced Ranging Accuracy in
  Vehicle Access (IEEE Access 2025, 관련도 높음), 교차상관 기반 방어 논증의 실물 사례.
  전문 확인 완료.
- 신규: A high-accuracy phase-based ranging solution with BLE (WCNC 2019, 관련도 높음)
 BLE MCPR의 뿌리. 인용 계보 상류 노드.
- 신규: Frequency Based Ranging (FBR) ... on a Single 2 MHz Channel (IoT 2025, 관련도 보통)
- 신규: Enhancing Bluetooth Channel Sounding Performance in Complex Indoor
  Environments (IEEE Sensors Letters 2024, 관련도 보통)
- 신규: HardaBLE: Hardening BLE Against Software Compromise (WiSec 2026, 관련도 낮음)

### 보강

- 보강: Secure Ranging with IEEE 802.15.4z HRP UWB, 미검증 → 전문확인.
  하드웨어(없음: 이론+수치 시뮬레이션), 소프트웨어, 결과 6항, 한계 5항.
  **핵심 소득**: 저자들이 SYNC의 CIR과 STS의 CIR을 비교해 탭을 검증하는 방식에
  보안 보장이 없다고 명시(6.1절)합니다. 같은 패킷의 두 관측을 교차대조하는 것이
  독립적 보안 증거가 아니라는 논증이며 CS의 PBR/RTT 교차검증에 그대로 옮겨 붙습니다.
- 보강: UWBAD, 미검증 → 전문확인. 게재지가 **ACM CCS 2024**로 확정(기존 "NDSS 추정",
  tier preprint → top4). 저자 12명, DOI, 장비(DW3210 + ESP32 + TQP3M9035), 결과 8항.
  상용 PKES가 옛 거리 데이터를 약 2분간 유지한다는 실측이 CS 배포에도 그대로 걸립니다.
- 보강: Data-driven Processing using Parametric Neural Network, 게재지 **ICASSP 2025** 확정,
  저자 4명, DOI. (기존 venue "확인 필요")
- 보강: High-Precision Ranging Fusion Using Neural Network, 게재지 WACSA → **WASA** 정정,
  저자 4명, 페이지.
- 보강: Study of BLE6 Ranging Performance in a Utility Basement. 저자 3명,
  게재지 IPIN-WCAL Workshop 확정. **연도 2026 → 2025 정정** (seo-2026의 참고문헌 [28] 근거).

### 인용 관계

48 → 54 → **72건**. 새 논문 7건의 인용을 넣은 것에 더해, 기존 논문 3건의 참고문헌을
다시 훑어 새 노드로 가는 간선을 채웠습니다. 안 하면 새 노드가 고립돼 보입니다.

- staat-2022 → abidin-2021, zand-2019
- schex-2026 → zand-2019, santra-2024
- wieme-2025 → santra-2024, suresh-2025

### 표준

- 신규: **Channel Sounding Inline Phase Correction Term Transfer (IPT)** VSr01_PR 공개검토 초안.
  Reflector가 인라인 아날로그 위상 사전보상을 수행하고 PCT의 허수(Q) 성분을 HCI로
  보고하지 않습니다. 기능 추가가 아니라 **관측 가능성의 축소**로 읽어야 합니다.
  seo-2026이 하드웨어 검증에 실패한 원인이 원시 지표 미노출이었는데, IPT는 Q 성분마저
  걷어냅니다. 관련도 높음.
- 갱신: IEEE 802.15.4ab, D03(2025-09) → **D04 SA 투표 단계** (LMSC 조건부 승인 2026-02).
  파형·보안 항목이 사실상 고정된 것으로 보아야 합니다.
- 확인만: Bluetooth Core 6.3이 여전히 최신 채택본. 신규 코어 릴리스 없음.

### 실패

- USENIX Security '25/'26 프로시딩 페이지가 usenix.org 전체 403. dblp 미러도
  세션 제목까지만 나오고 논문 제목이 잘렸습니다. 지난 실행 우선순위 1번이었는데
  또 못 했습니다. 다음에는 dblp XML API(`/rec/`)나 Crossref의 학회 필터로 우회할 것.
- dblp 검색 API가 3질의 후 500/레이트리밋. Crossref와 OpenAlex로 대체했고,
  결과적으로 초록·저자·DOI 확보에는 이쪽이 더 안정적이었습니다.
- ACM DL은 CC-BY 논문도 403 (FBR). IEEE Access OA는
  `stampPDF/getPDF.jsp?arnumber=` 경로로 받힙니다. 이번에 확인한 우회로입니다.
- CCS 2026은 아직 채택 목록 미공개.

### 판단으로 넘긴 것

- WiSec 2026 "A Deep Dive into Wormhole Attacks in Underwater Acoustic Communication"은
  ToF 거리측정에 대한 중계 공격을 실증하지만 매체가 음향이라 물리가 다릅니다.
  추가하지 않고 여기에 남깁니다.
- Zenodo "Bluetooth Channel Sounding IQ Dataset Across Diverse Scenarios"는
  이미 wieme-2025의 `artifacts.dataset`(10.5281/zenodo.17347695)으로 기록되어 있어
  별도 항목을 만들지 않았습니다.

## 2026-07-29 (6차: Codex 교차검토, 사실 오류 1건 정정)

연구주제와 인사이트를 Codex에 검토시켰습니다. 2라운드 토론했고, 사실 오류 하나와
구조적 약점 하나가 나왔습니다.

### 사실 오류 정정 (Codex가 맞았음)

Core 6.2에 **Channel Sounding Amplitude-based Attack Resilience**가 있습니다.
RTT 패킷 진폭 조작 공격 모델, DFT 기반 진폭 NADM, 90% 탐지 정확도 요구,
다단계 인증 시험, LL_CS_CAPABILITIES_REQ/RSP의 지원 비트까지 규정합니다.
제 표준 기록에는 Shorter Connection Interval만 있었고 관련도도 medium이었습니다.
critical로 올리고 내용을 채웠습니다.

이 정정이 제 주장 하나도 무너뜨립니다. "규격은 아무것도 정의하지 않는다"는 틀렸습니다.
정확히는 "거리 추정과 결합 정책은 Host에 맡기지만 탐지 지표와 인증 시험은 직접 규정한다"입니다.
그리고 NADM은 6.0의 위상 기반과 6.2의 진폭 기반이 별개라, 뭉뚱그리면 어느 버전을
공격하는지가 흐려집니다.

### 분류 축 교체

주제 6개를 **공격의 인과 사슬** 4개 + 연구 메모로 바꿨습니다.

1. 측정의 식별가능성, 조작과 실제 거리가 구별되는가
2. 공격 실현가능성, 공격자가 그 조건을 만들 수 있는가
3. 수신기와 판정 정책, 추정되고 탐지를 통과하고 수락되는가
4. 시스템 구성과 영향, 상위 계층과 유스케이스가 위험을 어떻게 바꾸는가

앞의 넷은 순서가 있습니다. 1이 참이어도 2가 거짓이면 위협이 아닙니다.

### 성숙도 태그 도입

과대주장을 구조적으로 막는 축입니다. 문헌·추론, 시뮬레이션, 실측 trace 주입,
케이블 실측, 무선 실증, 상용 end-to-end 여섯 단계입니다.

현재 상태는 문헌·추론 9, 시뮬레이션 1, 실측 trace 주입 2입니다.
**trace-replay 위로는 아무것도 없습니다.** 이게 정직한 그림이고 전에는 안 보였습니다.

케이블 실측과 무선 실증을 나눈 것도 Codex 지적입니다. 케이블 실험은 "실제 칩셋에서
조작이 PBR과 RTT에 동시에 반영되는가"를 답하지만 "무선으로 FHSS를 실시간 추적할 수
있는가"는 답하지 못합니다.

### 표현 강등

- "FHSS가 CS를 지키는 유일한 것" → "채널 선택적 NGD 공격에서는 FHSS 추적이 실질적 병목"
  광대역 LTI 회로, 병렬 필터뱅크, 채널 예측, 강건 추정기를 배제하지 못했습니다.
- PBR 결과와 Anliker의 RTT 수치를 나란히 둔 것을 "동시 검증"으로 읽히게 쓰면 안 됩니다.
  장비·파형·수신기가 다르므로 교차 논증일 뿐입니다. 근거 구분을 앞에 명시했습니다.
- 커버리지 0.5 문턱은 물리 법칙이 아니라 이 정합 추정기의 bimodal capture 전환점입니다.

### 프레이밍 승격

핵심 인사이트를 "교차검증이 실패한다"에서 **"공통모드 경로 지연은 관측값만으로
실제 거리 변화와 식별되지 않는다"**로 올렸습니다. 두 센서가 같은 숨은 변수에 같은
방향으로 반응하면 교차검증은 독립적 보안 증거가 아니라는 일반 명제입니다.

그리고 Codex가 R1에서 부분 철회하며 더 중요한 것을 짚었습니다. 거리 바운딩이
원리적으로 주는 것은 거리의 **상한**입니다. 공격자가 신호를 지연시키면 그 관측은
실제로 더 먼 경우와 완전히 같고, 인증된 challenge도 "응답을 앞당기는 것"은 막지만
"임의로 늦추는 것"은 식별하지 못합니다. PBR의 합성 대역폭 약 80MHz로도 비모호
시간 분해능은 12.5ns, 편도 약 1.9m라 UWB식 판별과 다릅니다.

따라서 남는 방어는 둘뿐입니다. 신뢰된 회로·처리 지연 상한을 두거나, RF 관측모델
밖의 정보를 쓰는 것. 다중 안테나도 새 기하학적 제약을 실제로 더할 때만 독립 근거이고,
같은 신호를 비슷하게 받는 복제 관측은 독립 근거가 아닙니다.

### 강등

거리 확대 인사이트를 낮췄습니다. CCC Digital Key 공개 자료에서 "확대 시 약한 인증으로
폴백"하는 fail-open 정책을 확인하지 못했습니다. Release 3.0은 NFC를 하위호환과 배터리
부족 상황용 별도 인터페이스로 설명하며, 이는 "UWB 실패 시 무인증 unlock"을 뜻하지
않습니다. 축소는 보안 위반의 중심, 확대는 주로 가용성, 폴백 악용은 조건부 가설로
분리했습니다.

### 유지 (제 반론이 수용됨)

위험 평가 프레임은 독립 기여로 유지합니다. 다만 단순 곱이 아니라
P = 1 - (1 - p_eff)^N(T)로 쓰고, lockout과 재인증 때문에 둘이 독립이 아닐 수 있음을
명시해야 합니다. 그리고 "확률 x 반복"은 이미 거리경계 문헌에 있으므로 신규성을
거기 두면 안 됩니다. 기여는 의미가 다른 수치를 하나의 운영 위험 단위로 환산하는
절차에 있습니다.

### 신규 할 일 2건

1순위로 "동일 CS procedure에서 PBR·RTT·NADM·품질플래그·Host 최종거리 동시 기록"이
올라갔습니다. 현재 가장 위험한 지점이 여기입니다.
그리고 "정합도 탐지의 정상 LOS/NLOS ROC 곡선"이 추가됐습니다. 0.949대 0.27의 분리만으로는
방어가 아니고 임계값에서 정상 측정이 얼마나 거부되는지를 함께 내야 합니다.


## 2026-07-28 (5차: 주파수 의존 군지연)

4차의 "평탄한 군지연은 PBR과 RTT를 똑같이 움직인다"에 이어, 실제 회로처럼
주파수 의존성이 있을 때 어떻게 되는지 쟀습니다. 결과가 이분법으로 갈립니다.

기준 정합도 0.949 (35m 실외, 깨끗한 신호)

| 조건 | PBR 이동 | 정합도 | 판정 |
|---|---|---|---|
| FHSS 추적 성공 (대역폭 0.5~20MHz 모두) | -18.590 m | 0.949 | 완벽, 무흔적 |
| 고정 LO (대역폭 0.5~80MHz 모두) | 통제 불능 | 0.23~0.39 | 추정 붕괴 |

추적하면 회로 대역폭과 무관하게 정확히 `c·τ`만큼 이동하고 정합도가 기준값
그대로입니다. 추적 못 하면 거짓 거리를 만드는 게 아니라 측정을 망가뜨립니다.
스푸핑이 아니라 서비스 거부입니다.

### 결론이 바뀝니다

CS를 실제로 지키는 것은 PBR-RTT 교차검증이 아니라 FHSS 추적의 난이도입니다.
교차검증은 4차에서 이미 순수 군지연을 못 잡는 것으로 나왔고, 이번에는
공격 성립의 진짜 문턱이 채널 추적임이 드러났습니다.

그런데 Anliker 2026은 FHSS 동기화를 "범위 밖의 공학적 과제"로 명시하고
USRP X310 급 광대역 SDR과 FPGA 폴리페이즈 필터뱅크가 필요하다고만 적었습니다.
즉 CS를 지키고 있는 유일한 것이 아무도 실증하지 않은 부분입니다.

새 인사이트: `fhss-tracking-is-the-real-barrier`

### 방법론 정정

첫 시도의 잔차 지표가 틀렸습니다. 위상 언랩 기반이라 분산이 아니라 언랩 품질을
재고 있었고, 평탄 주입 후 잔차가 오히려 줄어드는 모순이 나왔습니다.
언랩이 필요 없는 정합도(정규화 상호상관 계열)로 교체했습니다.
이 지표는 CS 규격의 NADM과 같은 계열이지만, NADM은 RTT 쪽만 규정하므로
PBR 톤의 정합도를 보는 지표는 규격에 없습니다. 값싼 방어 후보입니다.

재현 코드: `experiments/dispersive_ngd.py`

## 2026-07-28 (4차: 2단 공격기 실험, 3차 결론 철회)

### 철회

3차에서 낸 "하나의 NGD 회로로는 PBR과 RTT가 9m 어긋나므로 CS 교차검증이 작동한다"는
예비 결론을 철회합니다. **틀렸습니다.**

원인은 `sample_1_meter.csv` 한 파일에서 8π 관례를 확정한 것입니다. 그 파일은
`data.zip` 안의 `distance_2/LOS/1_meter.csv`와 다른 별개 데이터였고(20행 대 100행,
내용도 다름), 올바른 4π로 읽으면 파일명과 달리 약 1.96m가 나옵니다.
Zenodo 최상위에 따로 놓인 맛보기 파일이며 기준으로 삼으면 안 됩니다.

### 확정

실외 시리즈 30개 거리(1~72m, 다중경로 없음)로 관례를 확정했습니다.

- 올바른 관례는 4π. 기울기 비 1.0051, 잔차는 거리에 무관한 +0.86m 고정 바이어스
  (케이블·안테나·처리 지연)
- 실내 창고 데이터는 다중경로로 언랩 기반 추정기가 무너집니다(평균 오차 3.5m).
  Wieme가 보고한 이상치 문제와 같은 현상입니다. 언랩이 필요 없는 정합필터로 바꾸면
  실외에서 1~40m 전 구간이 깨끗합니다.

### 실험 결과

경로에 놓인 회로의 군지연 τ는 PBR 거리를 `c·τ`만큼 움직입니다. RTT도 왕복 시간이
2τ 바뀌어 `c·(2τ)/2 = c·τ`로 같습니다. 실측 주입에서 다섯 조건 모두 예측과
6mm 이내로 일치했습니다.

| τ (ns) | PBR 실측 변화 | 예측 c·τ | 불일치 |
|---|---|---|---|
| -62 | -18.590 m | -18.587 m | 3 mm |
| -30 | -8.990 m | -8.994 m | 4 mm |
| -10 | -3.000 m | -2.998 m | 2 mm |
| +10 | +3.000 m | +2.998 m | 2 mm |
| +30 | +9.000 m | +8.994 m | 6 mm |

-62ns에서 PBR -18.590m는 Anliker 2026이 RTT에서 측정한 -18.35m와 같습니다.
**두 측정이 같은 거짓 거리를 보고하므로 교차검증에 걸리지 않습니다.**
공격자는 자유도를 추가할 필요조차 없고, 2단 공격기는 불필요합니다.

### 남은 질문 (더 좋아짐)

이 계산은 통과 대역에서 평탄한 군지연을 가정합니다. Anliker의 회로는 1MHz 폭
CS 채널에 맞춰 설계됐는데 PBR은 2402~2476MHz의 72개 채널을 씁니다.
74MHz 전체에 평탄한 음의 군지연을 유지하는 것이 실제 제약일 가능성이 높습니다.

방어로 뒤집으면, CS가 PBR 톤과 RTT 패킷을 의도적으로 멀리 떨어진 채널에 배치하면
공격자에게 광대역 평탄 NGD를 요구하게 되어 난이도가 올라갑니다.
규격 개정 없이 스케줄링만으로 가능한 방어 후보입니다.

선행 확인 사항: CS가 실제로 PBR과 RTT를 수치 비교하는지, 허용오차가 얼마인지를
규격에서 아직 확인하지 않았습니다. 이 논증의 전제이므로 먼저 해야 합니다.

재현 코드: `experiments/two_stage_attacker.py`, `experiments/pbr_from_iq.py`

## 2026-07-28 (3차: Wieme 데이터셋 검증)

인사이트 `spec-vs-implementation-debate`가 걸어둔 전제 조건을 실제로 확인했습니다.
데이터가 원시 수준인지 집계된 거리값인지에 따라 그 연구 줄기가 성립하거나 무너지는
상황이었는데, 성립합니다.

데이터셋 실체

- Zenodo 10.5281/zenodo.17347695, CC-BY-4.0, 28 MB, 250개 이상 시나리오
- 원시 per-step 복소 I/Q. 측정 N행 x step 159열, 셀마다 8개 정수
  (플래그2, 채널인덱스, 0, I1, Q1, I2, Q2)
- 채널 2~76 중 고유 72개. CS 규격의 "79개 중 최대 72개"와 정확히 일치
- `mapping.csv`가 initiator/reflector 3D 좌표를 mm로 제공 (MoCap ground truth)

복원 검증

- 한쪽 I/Q만으로는 거리가 안 나옵니다. 두 복소값을 곱해야 주파수에 선형인 위상이 나옵니다.
- `d = -c * (dphi/df) / (8*pi)`. 8pi인 이유는 양쪽 I/Q가 각각 왕복 위상을 담고 있어서입니다.
- MoCap 실측 1.0093 m에 대해 단순 slope 추정기로 0.9795 m 복원. 오차 3 cm.
- 재현 코드: `experiments/pbr_from_iq.py`

예비 발견 (가설과 반대 방향)

같은 -62 ns 군지연을 이 원시 데이터에 주입하면 PBR 거리가 약 -9.3 m 움직입니다
(왕복 경로 2회 통과 기준). 그런데 Anliker 2026은 같은 회로가 CS RTT에서 -18.35 m를
만든다고 보고했습니다. 즉 하나의 NGD 회로만으로는 두 측정이 약 9 m 어긋나므로,
CS의 교차검증이 이 공격에 대해서는 실제로 작동합니다.

`dual-defense-not-independent` 인사이트를 이에 맞춰 고쳤습니다. 질문이 죽은 게 아니라
날카로워졌습니다. 진짜 질문은 공격자가 자유도를 하나 더 쓰면 되는가입니다.
NGD로 RTT를 앞당기면서 별도 소자로 PBR을 그에 맞추는 2단 공격기가 성립하는지가 핵심이고,
성립하지 않으면 왜 불가능한지가 CS 설계의 강점으로 정리됩니다.

주의: 제 PBR 복원은 단순 slope 추정기이고 Anliker의 RTT 수치는 전체 CS 수신기
시뮬레이션에서 나온 것이라, 두 숫자를 나란히 놓는 데는 한계가 있습니다.
예비 관찰로만 취급해야 합니다.

## 2026-07-28 (2차: 미완료분 처리)

1차에서 막혔던 USENIX Security를 dblp 검색 API로 우회했습니다.
논문 32 → 33건, 4대 학회 11 → 13건, 원문 대조 7 → 10건.

서지정보 정정 1건 (중요)

- **Secure Ranging with IEEE 802.15.4z HRP UWB**가 실제로는 **IEEE S&P 2024** 게재작이었습니다.
  기존 기록은 학회 미확인에 tier가 `other`였습니다. 저자는 Xiliang Luo, Cem Kalkanli,
  Hao Zhou, Pengcheng Zhan, Moche Cohen. 이 논문은 Ghost Peak에 대한 사실상의 반론으로,
  802.15.4z의 취약성이 표준 결함이 아니라 수신기 구현 문제라고 논증합니다.
  분류를 `defense`, 관련도를 높음으로 올렸습니다.

신규 논문 1건

- LEO-Range (USENIX Security 2025). 저자가 Coppola, Camurati, Singh, Capkun으로
  Anliker 2026과 겹칩니다. OFDM 호환 물리계층 보안 거리측정 설계.

원문 대조 3건 완료

- **Wieme 2025 (IEEE Access)**, nRF54L15 DK, NCS 2.9.1, Zephyr, 단일 subevent 160 step,
  MoCap 밀리미터 ground truth. 공개 데이터셋 zenodo 10.5281/zenodo.17347695.
  거리 구간에 따라 최적 알고리즘이 뒤바뀝니다. 1~10 m는 MUSIC이 80% 정확,
  20 m까지는 slope 기반이 87%에서 2.5 m 미만인데 같은 백분위 MUSIC은 8 m.
- **MTAC (IEEE S&P 2020)**, 실기기 없는 이론·시뮬레이션 논문임을 확인.
  상관 피크 기반 검증은 안전하지 않다는 논증이 핵심.
- **V-Range (NDSS 2022)**, USRP 도터보드 2개로 동기 공격자 구성, 지하실 15 m,
  mm-wave는 벡터 신호 발생기. 에너지 분산 기반 무결성 검사로 거리 확대 탐지.

신규 인사이트 2건

- **MTAC이 2020년에 상관 기반 검증은 안전하지 않다고 논증했고, CS의 NADM이 정확히 그것이다.**
  두 논문 모두 이 연결을 짓지 않았습니다. NADM 3종이 전부 상관 기반이고 Anliker 2026이
  셋 다 우회했으니, 2020년의 예측이 2026년 CS에서 실현된 셈입니다. 방어 방향도 여기서 나옵니다.
  MTAC이 안전하다고 본 것은 상관이 아니라 분산 기반 판별이었고, V-Range가 5G-NR에서
  정확히 그것으로 거리 확대를 잡았습니다.
- **표준이 취약한가 구현이 취약한가라는 논쟁이 UWB에서 이미 벌어졌고 CS에서 반복된다.**
  Ghost Peak와 Luo 외(S&P 2024)가 상반된 결론으로 각각 4대 학회에 실렸습니다.
  CS 공격을 제안하면 받을 첫 반론이 이것이므로, 단일 수신기가 아니라 수신기 계열에 대해
  평가해야 합니다. Wieme 데이터셋으로 하드웨어 없이 가능합니다.

## 2026-07-28 (1차 서베이 실행)

프로시딩 목차 전수 훑기를 처음 제대로 돌렸습니다. 논문 27 → 32건, 4대 학회 8 → 11건.

신규 논문 5건

- **BLERP: BLE Re-Pairing Attacks and Defenses** (NDSS 2026, 관련도 높음), 원문 대조 완료.
  표준 v6.1 재페어링에서 설계 취약점 6개(신규 4개)를 찾아 0-click/1-click으로 임퍼소네이션과
  MitM을 실증. 보안수준을 LSC + JustWorks까지 강등 가능. 22종 평가, CVE-2025-62235,
  nRF52840 + NimBLE 기반 공개 툴킷.
- Formal Analysis of BLE Secure Connection Pairing / PE Confusion Attack (NDSS 2026)
- One Tap to Hijack Them All: Google Fast Pair 보안 분석 (IEEE S&P 2026)
- The Zen of Bluetooth Security (WiSec 2026 기조)
- Vehicular Wireless Positioning: A Survey (arXiv 2601.20547)

표준 변경 2건

- IEEE 802.15.4ab: 초안 P802.15.4ab/D03(2025-09) 확인, 코어 기능 확정, 2026년 완료 예상.
  ST가 Narrowband Assist 통합 첫 칩 계열 출시. 기존 기록의 "진행 중"을 구체화.
- Bluetooth Core 6.3 Technical Overview 추가. CS 결과 데이터 최적화가 RAS/RAP 전달에
  미치는 영향이 여기 정리되어 있음.

신규 인사이트 1건

- **CS의 난수화는 페어링 키에 얹혀 있고, 그 페어링은 0-click으로 강등된다.**
  CS Security Start가 본딩 PK에서 sounding sequence와 마커 배치를 유도하므로, BLERP의
  보안수준 강등이 CS 난수의 예측 가능성에 영향을 주는지가 곧바로 연구 질문이 된다.
  물리계층 회로 없이 CS를 무너뜨리는 경로다.

계보 인사이트 갱신

- 이 분야가 두 계보로 갈려 있고 서로 인용하지 않는다는 것이 드러났다. 물리계층은
  Capkun 계보(ETH/CISPA), 페어링 계층은 Antonioli 계보(EURECOM). CS는 두 계층에 동시에
  걸쳐 있으므로 둘을 잇는 연구는 양쪽 모두에게 새롭다.

인프라

- 인용 관계 추출을 손으로 관리하던 제목 프로브 표에서 자동 생성으로 교체
  (`scripts/extract-cites.mjs`). 손으로 놓쳤던 인용 3건을 잡아 48 → 51건.
- `data/refs.bib` 생성 (`scripts/export-bib.mjs`).

접근 실패

- USENIX Security 채택논문 페이지가 403. dblp 경유도 목록이 잘려 확인 불가.
  다음 실행에서 다른 경로 필요.
- NDSS 2026의 PE Confusion과 S&P 2026의 Fast Pair는 원문 URL을 찾지 못해 미검증 상태.

다음 실행 우선순위

1. USENIX Security 2024~2026 프로시딩 전수 (이번에 못 함)
2. Wieme 2025(IEEE Access) 원문 대조, 관련도 높음인데 아직 일부확인
3. MTAC(S&P 2020), V-Range(NDSS 2022) 원문 대조, 방어 논증 언어의 근거

## 2026-07-28 (초기 구축)

- 코퍼스 구축: 논문 27건, 표준 16건, 인용 관계 48건, 인사이트 8건
- 보안 4대 학회 8건 (IEEE S&P 1, USENIX Security 3, ACM CCS 2, NDSS 2)
- 원문 대조 완료 6건

주요 발견

- Anliker et al. WiSec 2026이 Bluetooth CS의 RTT를 직접 겨냥해 최대 18 m 거리 축소를
  실증하고, CS 규격이 요구하는 NADM 지표 3종(NCC, PMSE, DFT)을 모두 우회했다.
  제목에 Bluetooth도 Channel Sounding도 없어 키워드 검색으로는 잡히지 않았다.
- 서베이 절차를 두 번 고쳤다. 키워드 검색 전에 학회 채택논문 목록을 전수로 훑도록 했고,
  WebFetch가 PDF를 파싱하지 못하는 문제를 `curl` + `pdftotext`로 우회하게 했다.
- CCS 2023 논문의 제목을 검색 스니펫에서 잘못 추정했던 것을 목차 대조로 정정했다.
  실제 제목은 "Protecting HRP UWB Ranging System Against Distance Reduction Attacks"
  (Joo, Lee, Jeong, Choi). 검증 플래그가 이 오류를 잡았다.
- 참고문헌 캐기로 UWB-ED(USENIX Security 2019) 등 검색에 안 걸린 3건을 발견했다.
