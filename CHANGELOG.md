# APSSPMediationMintegral

`Mintegral` 미디에이션 어댑터 변경 이력

> **각 항목의 제목이 SPM 설치 시 입력하는 버전(태그)입니다.**
> SemVer 3자리 제약으로 어댑터 버전이 인코딩되어 발행됩니다. (`8.1.7.0` → `8010700.0.0`)

---

## 최소 요구사항

| 항목 | 요구 버전 |
|---|---|
| **APSSPSDK (코어)** | `3.4.0` 이상 |
| **iOS Deployment Target** | **`15.0` 이상** |
| Swift Tools | `5.9` 이상 |
| 네트워크 SDK | `MintegralAdSDK` |

**설치**

```swift
.package(url: "https://github.com/IGAWorksDev/ap-APSSPSDK-APSSPMediationMintegralAdapter-SPM.git",
         exact: "8010900.0.2")
```

> `Other Linker Flags` 에 **`-ObjC`** 추가 필수. 미설정 시 어댑터가 런타임에 인식되지 않습니다.

---

> **iOS 15 전환 안내 (2026-12-07)**
> APSSPSDK 3.4.5 부터 최소 iOS 가 15.0 으로 변경되었습니다.
> - APSSPSDK **3.4.5+** 사용 시 → **`.0.2`** 태그를 선택하세요.
> - APSSPSDK **3.4.4 이하** 사용 시 → 기존 **`.0.0`** / **`.0.1`** 태그를 그대로 사용하세요.
> - 이후 신규 네트워크 SDK 버전은 **`.0.0`** 태그로 배포되며, iOS 15 이상을 요구합니다.


## 8010900.0.2

MintegralAdSDK `8.1.9` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010900.0.0

MintegralAdSDK `8.1.9` 대응
어댑터 버전 `8.1.9.0`
APSSPSDK `3.4.0` 이상

2026-11-24

## 8010800.0.2

MintegralAdSDK `8.1.8` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010800.0.0

MintegralAdSDK `8.1.8` 대응
어댑터 버전 `8.1.8.0`
APSSPSDK `3.4.0` 이상

2026-11-24

## 8010700.0.2

MintegralAdSDK `8.1.7` 대응 · SPM 개별 배포 시작
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010700.0.1

MintegralAdSDK `8.1.7` 대응
어댑터 버전 `8.1.7.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010700.0.0

MintegralAdSDK `8.1.7` 대응 · SPM 개별 배포 시작
어댑터 버전 `8.1.7.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010600.0.2

MintegralAdSDK `8.1.6` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010600.0.1

MintegralAdSDK `8.1.6` 대응
어댑터 버전 `8.1.6.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010600.0.0

MintegralAdSDK `8.1.6` 대응
어댑터 버전 `8.1.6.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010500.0.2

MintegralAdSDK `8.1.5` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010500.0.1

MintegralAdSDK `8.1.5` 대응
어댑터 버전 `8.1.5.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010500.0.0

MintegralAdSDK `8.1.5` 대응
어댑터 버전 `8.1.5.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010400.0.2

MintegralAdSDK `8.1.4` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010400.0.1

MintegralAdSDK `8.1.4` 대응
어댑터 버전 `8.1.4.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010400.0.0

MintegralAdSDK `8.1.4` 대응
어댑터 버전 `8.1.4.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010300.0.2

MintegralAdSDK `8.1.3` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010300.0.1

MintegralAdSDK `8.1.3` 대응
어댑터 버전 `8.1.3.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010300.0.0

MintegralAdSDK `8.1.3` 대응
어댑터 버전 `8.1.3.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010200.0.2

MintegralAdSDK `8.1.2` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010200.0.1

MintegralAdSDK `8.1.2` 대응
어댑터 버전 `8.1.2.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010200.0.0

MintegralAdSDK `8.1.2` 대응
어댑터 버전 `8.1.2.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010100.0.2

MintegralAdSDK `8.1.1` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010100.0.1

MintegralAdSDK `8.1.1` 대응
어댑터 버전 `8.1.1.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010100.0.0

MintegralAdSDK `8.1.1` 대응
어댑터 버전 `8.1.1.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8010000.0.2

MintegralAdSDK `8.1.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8010000.0.1

MintegralAdSDK `8.1.0` 대응
어댑터 버전 `8.1.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8010000.0.0

MintegralAdSDK `8.1.0` 대응
어댑터 버전 `8.1.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000900.0.2

MintegralAdSDK `8.0.9` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000900.0.1

MintegralAdSDK `8.0.9` 대응
어댑터 버전 `8.0.9.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000900.0.0

MintegralAdSDK `8.0.9` 대응
어댑터 버전 `8.0.9.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000800.0.2

MintegralAdSDK `8.0.8` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000800.0.1

MintegralAdSDK `8.0.8` 대응
어댑터 버전 `8.0.8.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000800.0.0

MintegralAdSDK `8.0.8` 대응
어댑터 버전 `8.0.8.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000700.0.2

MintegralAdSDK `8.0.7` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000700.0.1

MintegralAdSDK `8.0.7` 대응
어댑터 버전 `8.0.7.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000700.0.0

MintegralAdSDK `8.0.7` 대응
어댑터 버전 `8.0.7.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000600.0.2

MintegralAdSDK `8.0.6` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000600.0.1

MintegralAdSDK `8.0.6` 대응
어댑터 버전 `8.0.6.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000600.0.0

MintegralAdSDK `8.0.6` 대응
어댑터 버전 `8.0.6.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000500.0.2

MintegralAdSDK `8.0.5` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000500.0.1

MintegralAdSDK `8.0.5` 대응
어댑터 버전 `8.0.5.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000500.0.0

MintegralAdSDK `8.0.5` 대응
어댑터 버전 `8.0.5.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000400.0.2

MintegralAdSDK `8.0.4` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000400.0.1

MintegralAdSDK `8.0.4` 대응
어댑터 버전 `8.0.4.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000400.0.0

MintegralAdSDK `8.0.4` 대응
어댑터 버전 `8.0.4.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000300.0.2

MintegralAdSDK `8.0.3` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000300.0.1

MintegralAdSDK `8.0.3` 대응
어댑터 버전 `8.0.3.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000300.0.0

MintegralAdSDK `8.0.3` 대응
어댑터 버전 `8.0.3.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000200.0.2

MintegralAdSDK `8.0.2` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000200.0.1

MintegralAdSDK `8.0.2` 대응
어댑터 버전 `8.0.2.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000200.0.0

MintegralAdSDK `8.0.2` 대응
어댑터 버전 `8.0.2.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000100.0.2

MintegralAdSDK `8.0.1` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000100.0.1

MintegralAdSDK `8.0.1` 대응
어댑터 버전 `8.0.1.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000100.0.0

MintegralAdSDK `8.0.1` 대응
어댑터 버전 `8.0.1.0`
APSSPSDK `3.4.0` 이상

2026-08-31

## 8000000.0.2

MintegralAdSDK `8.0.0` 대응
최소 iOS 15.0 (APSSPSDK 3.4.5+ 호환)
APSSPSDK `3.4.0` 이상

2026-12-07


## 8000000.0.1

MintegralAdSDK `8.0.0` 대응
어댑터 버전 `8.0.0.0`
APSSPSDK `3.4.0` 이상

2026-10-15

## 8000000.0.0

MintegralAdSDK `8.0.0` 대응
어댑터 버전 `8.0.0.0`
APSSPSDK `3.4.0` 이상

2026-08-31

