# 대화형 제철 미식여행 에이전트 데이터 명세서

스키마 버전은 `1.0`이며, 이 문서는 2026년 11월 28일에 정리된 JSON 6개를 기준으로 작성했습니다. 대상 지역은 부산·강릉·여수·전주·안동·단양입니다.

## 파일 구성

| 파일 | 역할 | 현재 수록량 |
|---|---|---:|
| [01_core_knowledge.json](01_core_knowledge.json) | 기존 음식·지역·제철·출처 데이터. 월별 추천에 쓸 수 있는 검증 결과 포함 | 음식 69개, 제철 기록 194건, 지역 6곳, 지역–음식 연결 75건, 출처 88건, 검증 결과 65건 |
| [02_seasonal_evidence.json](02_seasonal_evidence.json) | 추가로 수집한 제철·산지·체험 근거 | 94건, 이 중 지역 제철 집계 대상 55건 |
| [03_restaurants.json](03_restaurants.json) | 지역 음식과 함께 조회할 음식점 후보 및 메뉴 근거 | 음식점 181곳, 메뉴 기록 210건 |
| [04_attractions.json](04_attractions.json) | 음식점 선택 후 조회할 관광지 후보 | 47곳 |
| [05_collection_index.json](05_collection_index.json) | 월×음식 분류별 제철 추천 지역 수 | 36개 조합 |
| [06_general_restaurants.json](06_general_restaurants.json) | 제철 추천이 부족할 때 사용할 일반 음식점 후보 | 6개 지역에 5곳씩 총 30곳 |

### 공통 필드와 값

| 항목 | 형식 | 해석 |
|---|---|---|
| `schema_version` | 문자열 | 데이터 구조의 버전. 현재 `"1.0"` |
| `compiled_at` | 문자열 `YYYY-MM-DD` | 파일을 정리한 날짜 |
| `region_scope` | 객체 `{지역 ID: 지역명}` | 6개 파일이 공유하는 지역 코드 |
| `by_region[]` | 객체 배열 | 02·03·04·06의 지역별 묶음. 각 묶음에 `region_id`, `region_name`, `count`, `records[]`가 있음 |
| `count` | 정수 | 해당 파일 또는 지역 묶음의 레코드 수 |
| `month`, `months[]` | 정수, 정수 배열 | 1~12월. 실제 방문일은 애플리케이션에서 별도로 관리 |
| 음식 `category` | 문자열 | `해산물`, `채소/나물`, `과일`. 관광지의 `category`에는 관광지 유형이 들어감 |

파일은 UTF-8로 읽습니다. 아래 명세의 `문자열 | null`은 키가 있으며 값이 비어 있을 수 있다는 뜻입니다. 배열이 `[]`이면 해당 항목에 연결된 값이 없습니다. ID와 행정구역 코드는 문자열로 다룹니다.

| 지역 ID | 지역명 |
|---|---|
| `busan` | 부산 |
| `gangneung` | 강릉 |
| `yeosu` | 여수 |
| `jeonju` | 전주 |
| `andong` | 안동 |
| `danyang` | 단양 |

## 01 · 핵심 지식

최상위 `categories`는 음식 분류 목록이고, `counts`는 각 배열의 행 수입니다. 음식의 주재료와 분류는 `ingredient`와 `category`에서 읽고, 제철·지역 설명은 `verified_seasonal_matches`에서 가져옵니다.

| 배열 | 식별 키 | 필드 |
|---|---|---|
| `foods[]` | `food_id` | `food_name`, `category`, `ingredient`, `doc_id`는 문자열. `aliases`는 문자열 배열. `taste`, `cooking_method`, `aquatic_type`은 문자열 또는 `null` |
| `food_seasons[]` | `season_id` 정수 | `food_id`, `season_type`, `reason`, `doc_id`, `evidence_status`는 문자열. `month`는 정수. `region_id`, `supporting_doc_id`는 문자열 또는 `null` |
| `regions[]` | `region_id` | `region_name`, `province`, `admin_code`, `description`, `doc_id`는 문자열. `aliases`는 문자열 배열 |
| `region_foods[]` | `region_id` + `food_id` | `evidence`, `relation_type`, `confidence`, `doc_id`, `legacy_doc_id`, `legacy_food_id`, `local_area`는 문자열. `rank`는 정수, `dietary_note`는 문자열 또는 `null` |
| `documents[]` | `doc_id` | `title`, `source_name`, `content`, `updated_at`, `source_status`는 문자열. `source_url`은 URL 문자열 또는 `null`, `published_at`은 날짜 문자열 또는 `null` |
| `verified_seasonal_matches[]` | `month` + `region_id` + `food_id` | `region_name`, `food_name`, `category`, `ingredient`, `relation_type`, `local_area`, `region_reason`, `season_type`, `season_reason`, `region_source_url`, `season_source_url`은 문자열. `rank`는 정수, `aquatic_type`과 `dietary_note`는 문자열 또는 `null`. `season_is_national`은 정수 `0` 또는 `1` |

- `food_seasons[].region_id = null`은 전국 단위 제철 근거입니다. 추천에는 검증 결과의 `region_id`를 사용하고, `season_is_national = 1`이면 전국 기준이 적용됐다고 설명합니다.
- `food_seasons[].evidence_status`와 `region_foods[].confidence`에는 `확인`, `이관`이 있습니다. 기본 추천은 `verified_seasonal_matches`를 조회합니다.
- `season_type`의 현재 값은 `ingredient_peak`(재료 제철), `official_recommendation`(공식 추천 시기), `official_month`(공식 월별 지정), `seasonal_preference`(계절 선호), `seasonal_custom`(계절 식문화)입니다. 검증 결과에서는 앞의 세 값이 사용됩니다.
- `relation_type`은 `산지`, `대표음식`, `향토음식`, `지역 식문화`, `지역 음식 후보`로 나뉩니다. 답변에서 산지와 지역 대표 메뉴는 근거에 적힌 관계대로 설명합니다.
- `해산물` 분류에는 `aquatic_type = "민물"`인 음식도 있습니다. 바다 해산물만 요청하는 경우 `aquatic_type = "바다"` 조건을 추가합니다.
- 분류 목록에 `과일`이 있으며, 현재 `foods[]`와 검증 결과에 등록된 과일은 0건입니다. 과일의 신규 근거는 02에서 조회합니다.
- `documents[].source_url`이 `null`인 6건은 프로젝트 원본 문서 기록입니다. 공개 답변에는 URL이 있는 출처를 사용합니다.

## 02 · 추가 제철 근거

`categories`는 음식 분류 목록입니다. 레코드는 `by_region[].records[]`에 있으며, 55건은 지역 제철 추천에, 나머지 39건은 체험·산지 등 관련 질문에 활용할 수 있습니다.

| 필드 | 형식 | 설명 |
|---|---|---|
| `evidence_id` | 문자열 | 개별 근거 ID |
| `region_id` | 문자열 | 근거를 적용한 지역 |
| `ingredient_name` | 문자열 | 출처에서 확인한 식재료 또는 음식 이름 |
| `category` | 문자열 | 음식 분류 |
| `exact_core_food_id` | 문자열 또는 `null` | 01과 정확히 연결된 경우 해당 `food_id`. 현재 94건 모두 `null` |
| `evidence_type` | 문자열 | 근거의 종류 |
| `months` | 정수 배열 | 출처가 뒷받침하는 월. `[]`이면 월 근거가 없음 |
| `timing_detail` | 문자열 또는 `null` | `6월 하순~9월`처럼 월 배열에서 생략되는 시기와 조건 |
| `counts_as_local_season_evidence` | 불리언 | `true`이면 05의 지역 제철 집계에 포함 |
| `evidence_summary` | 문자열 | 추천 답변에 활용할 근거 요약 |
| `source_urls` | 문자열 배열 | 확인 근거 URL |

| 집계 포함 여부 | 현재 `evidence_type` 값 |
|---|---|
| 포함 | `local_harvest`, `local_variety_harvest`, `production_area_and_harvest`, `local_catch`, `local_shipping_season`, `local_dish_recommendation`, `official_local_season_table` |
| 참고용 | `national_monthly_feature`, `official_weekly_feature`, `farm_harvest_experience`, `farm_experience_product`, `farm_harvest_observation`, `dated_local_shipping`, `production_area`, `wholesale_observation` |

월별 추천에 추가할 때는 `month in months`와 `counts_as_local_season_evidence == true`를 함께 확인합니다. `exact_core_food_id`가 비어 있는 행은 지역·품목 근거로 표시하고, 음식점 메뉴와 연결할 때 이름이나 식재료를 따로 검증합니다.

## 03 · 음식점 후보

| 필드 | 형식 | 설명 |
|---|---|---|
| `restaurant_id`, `region_id` | 문자열 | 업소 식별자와 소속 지역 |
| `name`, `address` | 문자열 | 상호와 공개 주소 |
| `license_status` | 문자열 또는 `null` | 인허가 상태. 현재 전부 `null` |
| `menus[]` | 객체 배열 | 메뉴 근거. 14개 업소 기록은 빈 배열 |
| `menus[].name` | 문자열 | 출처에 적힌 메뉴명 또는 음식 분류명 |
| `menus[].evidence_type` | 문자열 | `tourism_menu`는 공개 메뉴의 기록, `listed_by_food_category`는 관광 목록의 음식 분류에 실린 기록 |
| `menus[].source_url` | 문자열 | 해당 메뉴의 출처 |
| `menus[].exact_core_food_ids` | 문자열 배열 | 지역 및 이름이 정확히 연결된 01의 음식 ID. 현재 210개 메뉴 중 7개에 값이 있음 |
| `source_urls` | 문자열 배열 | 업소 정보의 출처 |
| `detail` | 문자열 또는 `null` | 지역 목록 분류나 예약 조건 등 수집 시 함께 기록한 정보 |

`food_id`로 식당을 찾을 때는 **같은 `region_id`**에서 `menus[].exact_core_food_ids`에 해당 ID가 들어 있는지 확인합니다. 예를 들어 전주의 `jeonju_jeonju_bibimbap`은 교동석갈비·풍남문비빔밥·전주비빔소리에 연결됩니다. 메뉴 연결이 비어 있으면 메뉴명과 출처를 확인해 후보를 추가합니다.

단양의 중복 6건을 제거해 현재 단양 음식점은 102곳입니다. 방문일 영업 여부와 메뉴 판매 여부는 해당 업소에서 확인합니다.

## 04 · 관광지 후보

관광지 레코드는 `by_region[].records[]`에 있습니다.

| 필드 | 형식 | 설명 |
|---|---|---|
| `attraction_id`, `region_id` | 문자열 | 관광지 식별자와 소속 지역 |
| `name`, `category` | 문자열 | 관광지 이름과 유형. 예를 들어 `해변`, `역사·문화` |
| `address` | 문자열 | 지도나 길찾기에 전달할 공개 주소 |
| `address_role` | 문자열 | `published_location`은 공개 위치, `dolsan_boarding_location`은 돌산 케이블카 탑승지, `visitor_center`는 관광안내소 주소 |
| `source_url` | 문자열 | 관광지 정보 출처 |

식당을 선택한 뒤 같은 지역의 관광지를 우선 가져옵니다. 음식점과 관광지의 실제 거리·이동시간은 지도 또는 길찾기 함수에서 계산하고, 운영 정보는 방문일 기준으로 조회합니다.

## 05 · 월별 제철 추천 범위

`monthly_region_coverage`는 12개월×3개 음식 분류의 집계입니다. 한 조합은 `month`와 `category`로 찾습니다.

| `monthly_region_coverage[]` 필드 | 형식 | 설명 |
|---|---|---|
| `category`, `month` | 문자열, 정수 | 집계 대상 분류와 월 |
| `core_region_count` | 정수 | 01의 검증 결과로 확보한 서로 다른 지역 수 |
| `region_count_with_new_evidence` | 정수 | 01과 02의 집계 대상 근거를 합친 서로 다른 지역 수 |
| `regions` | 문자열 배열 | 해당 집계의 지역 ID 목록 |
| `meets_three_region_target` | 불리언 | 서로 다른 지역이 3곳 이상이면 `true` |

현재 3개 지역을 충족하는 달은 해산물 **2·8·10·11·12월**, 채소/나물 **4·5·6·8·10·11·12월**, 과일 **9월**입니다. 식당의 메뉴 판매 여부와 영업 여부는 이 집계 이후 확인합니다. 06의 연중 일반 음식점 범위는 06 안의 `monthly_coverage`에서 조회합니다.

## 06 · 일반 음식점

제철 후보가 부족하거나 사용자가 일반 음식점도 원하는 경우 사용하는 데이터입니다.

| 최상위 필드 | 형식 | 설명 |
|---|---|---|
| `dataset_role` | 문자열 | 현재 `general_restaurant_fallback` |
| `seasonal_claim` | 불리언 | 데이터셋의 제철 주장 여부. 현재 `false` |
| `recommendation_policy` | 객체 | `trigger`, `region_selection`, `user_label`, `months_meaning`, `food_constraints`, `coverage_rule` 문자열 |
| `monthly_coverage[]` | 객체 배열 | `month` 정수, `eligible_region_ids` 문자열 배열, `eligible_region_count` 정수, `restaurant_counts` 객체, `meets_three_region_target` 불리언 |

| `by_region[].records[]` 필드 | 형식 | 설명 |
|---|---|---|
| `restaurant_id`, `region_id` | 문자열 | 업소 식별자와 소속 지역 |
| `name`, `address`, `cuisine` | 문자열 | 상호, 공개 주소, 음식 유형 |
| `menus[]` | 객체 배열 | `name` 문자열을 담은 메뉴 목록 |
| `recommendation_months` | 정수 배열 | 조회 가능한 월. 현재 30곳 모두 1~12월로 설정 |
| `license_status` | 문자열 또는 `null` | 인허가 상태. 현재 전부 `null` |
| `sources[]` | 객체 배열 | `publisher`와 `url` 문자열 |

현재 월마다 6개 지역에 각각 5곳이 있습니다. 추천 결과는 `recommendation_policy.user_label`의 **일반 음식점 추천**으로 표시합니다. `recommendation_months`는 검색 대상 월로 쓰고, 영업일·운영시간·당일 판매 메뉴는 방문일 기준으로 확인합니다. 특정 메뉴나 식이 조건은 출처에서 확인된 후보에만 적용합니다.

## 에이전트에서 연결하는 순서

1. **제철 지역 검색**은 01의 검증 결과와 02의 집계 대상 근거를 월·음식 분류로 조회합니다. 지역 ID로 중복을 없애고, 근거에 따라 추천 이유를 설명합니다.
2. **일반 미식 대안**이 필요하면 06에서 월과 사용자 조건에 맞는 후보를 찾습니다. 이미 제시한 지역을 건너뛰고, 출력 라벨은 `일반 음식점 추천`으로 표시합니다.
3. **식당 검색**은 선택된 지역에서 현재 추천 유형에 맞는 03 또는 06을 조회합니다. 03의 음식 ID 연결이 비어 있으면 메뉴 근거를 확인합니다.
4. **관광지 검색**은 04를 지역 ID로 조회하고, 실제 이동거리와 소요시간은 별도 함수로 구합니다.
5. **데이터 점검**은 05로 월별 제철 지역 수를 확인하고, 06의 월별 배열로 일반 음식점 지역 수를 확인합니다.

예를 들어 1월·해산물에서 05에 확인된 제철 추천 지역은 **여수 1곳**입니다. 사용자가 일반 미식 대안도 원하면 06에서 여수를 뺀 지역 중 조건에 맞는 곳을 제시하고 `일반 음식점 추천`으로 표시합니다. 9월·과일의 3개 지역은 02의 식재료 근거에 기반하므로, 음식점 제안 전에 메뉴 판매 근거를 따로 확인합니다.

### Python으로 6개 파일 불러오기

아래 코드는 README와 JSON이 같은 폴더에 있을 때 그 폴더를 작업 디렉터리로 삼아 실행합니다.

```python
import json
from pathlib import Path

data_dir = Path.cwd()
file_names = (
    "01_core_knowledge.json",
    "02_seasonal_evidence.json",
    "03_restaurants.json",
    "04_attractions.json",
    "05_collection_index.json",
    "06_general_restaurants.json",
)

# 각 파일에서 최상위 JSON 객체를 읽습니다.
data = {}
for file_name in file_names:
    with (data_dir / file_name).open(encoding="utf-8") as file:
        data[file_name] = json.load(file)

# 여행 월과 음식 분류에 해당하는 제철 추천 지역을 조회합니다.
travel_month = 9
food_category = "과일"
seasonal_index = data["05_collection_index.json"]["monthly_region_coverage"]
seasonal_region_ids = next(
    (row["regions"] for row in seasonal_index
     if row["month"] == travel_month and row["category"] == food_category),
    [],
)
region_scope = data["01_core_knowledge.json"]["region_scope"]
print([region_scope[region_id] for region_id in seasonal_region_ids])
```

이 예시의 출력은 `['jeonju', 'andong', 'danyang']`에 대응하는 지역명 `['전주', '안동', '단양']`입니다.
