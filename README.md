<div align="center">

# SQL Study

**데이터 분석 실무에 필요한 SQL 문법과 쿼리 패턴을 문제 풀이로 정리하는 저장소**

![Solved](https://img.shields.io/badge/프로그래머스-31문제_풀이-2ea44f)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![DataCamp](https://img.shields.io/badge/DataCamp-SQL_트랙_학습_중-03EF62)

</div>

---

## 한눈에 보기

| | |
|---|---|
| **프로그래머스 SQL 고득점 Kit** | 31문제 풀이 · 채점 결과 전부 100점 |
| **풀이 기간** | 2026.11.25 ~ 2026.12.08 |
| **DataCamp** | Associate Data Analyst in SQL 트랙 학습 중 ([실습 기록](datacamp/README.md)) |
| **사용 DB** | MySQL (프로그래머스 기준) |

### 레벨별

```text
Lv.1  █████████░░░░░  9
Lv.2  ██████████████  14
Lv.3  ██░░░░░░░░░░░░  2
Lv.4  ██████░░░░░░░░  6
```

### 카테고리별

```text
SELECT          ██████░  6
SUM, MAX, MIN   ███████  7
IS NULL         ████░░░  4
GROUP BY        ███████  7
JOIN            ███████  7
```

---

## 대표 풀이

### 특정 기간동안 대여 가능한 자동차들의 대여비용 구하기 (Lv.4)

`JOIN`으로 할인 정책을 붙이고, `NOT IN` 서브쿼리로 대여 기간이 겹치는 차량을 제외했습니다.

```sql
SELECT C.CAR_ID,
       C.CAR_TYPE,
       ROUND(C.DAILY_FEE * 30 * (100 - P.DISCOUNT_RATE) / 100) AS FEE
FROM CAR_RENTAL_COMPANY_CAR AS C
INNER JOIN CAR_RENTAL_COMPANY_DISCOUNT_PLAN AS P
    ON C.CAR_TYPE = P.CAR_TYPE
WHERE C.CAR_TYPE IN ('세단', 'SUV')
  AND P.DURATION_TYPE = '30일 이상'
  AND C.CAR_ID NOT IN (
      SELECT CAR_ID
      FROM CAR_RENTAL_COMPANY_RENTAL_HISTORY
      WHERE START_DATE <= '2022-11-30'
        AND END_DATE >= '2022-11-01'
  )
HAVING FEE >= 500000 AND FEE < 2000000
ORDER BY FEE DESC, C.CAR_TYPE ASC, C.CAR_ID DESC;
```

### 주문량이 많은 아이스크림들 조회하기 (Lv.4)

`UNION ALL`로 상반기와 7월 주문을 합친 뒤 맛별로 `SUM`하고, 상위 3개를 뽑았습니다.

```sql
SELECT FLAVOR
FROM (
    SELECT FLAVOR, SUM(TOTAL_ORDER) AS TOTAL_ORDER
    FROM (
        SELECT FLAVOR, TOTAL_ORDER FROM FIRST_HALF
        UNION ALL
        SELECT FLAVOR, TOTAL_ORDER FROM JULY
    ) AS ALL_ORDERS
    GROUP BY FLAVOR
) AS SUMMED_ORDERS
ORDER BY TOTAL_ORDER DESC
LIMIT 3;
```

### 즐겨찾기가 가장 많은 식당 정보 출력하기 (Lv.3)

음식 종류별 최댓값을 서브쿼리로 구하고, 튜플 `IN`으로 해당 행을 찾았습니다.

```sql
SELECT FOOD_TYPE, REST_ID, REST_NAME, FAVORITES
FROM REST_INFO
WHERE (FOOD_TYPE, FAVORITES) IN (
    SELECT FOOD_TYPE, MAX(FAVORITES)
    FROM REST_INFO
    GROUP BY FOOD_TYPE
)
ORDER BY FOOD_TYPE DESC;
```

---

## 풀이 목차

문제 이름을 누르면 풀이와 문제 설명이 있는 폴더로 이동합니다.

<details>
<summary><b>SELECT</b> · 6문제</summary>

| 문제 | 레벨 | 핵심 문법 |
|---|:---:|---|
| [12세 이하인 여자 환자 목록 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/132201.%E2%80%8512%EC%84%B8%E2%80%85%EC%9D%B4%ED%95%98%EC%9D%B8%E2%80%85%EC%97%AC%EC%9E%90%E2%80%85%ED%99%98%EC%9E%90%E2%80%85%EB%AA%A9%EB%A1%9D%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.1 | `WHERE` 다중 조건, `COALESCE`로 NULL 대체 |
| [흉부외과 또는 일반외과 의사 목록 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/132203.%E2%80%85%ED%9D%89%EB%B6%80%EC%99%B8%EA%B3%BC%E2%80%85%EB%98%90%EB%8A%94%E2%80%85%EC%9D%BC%EB%B0%98%EC%99%B8%EA%B3%BC%E2%80%85%EC%9D%98%EC%82%AC%E2%80%85%EB%AA%A9%EB%A1%9D%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.1 | `IN`, 다중 정렬 |
| [인기있는 아이스크림](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/133024.%E2%80%85%EC%9D%B8%EA%B8%B0%EC%9E%88%EB%8A%94%E2%80%85%EC%95%84%EC%9D%B4%EC%8A%A4%ED%81%AC%EB%A6%BC) | Lv.1 | `ORDER BY` 다중 정렬 |
| [평균 일일 대여 요금 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/151136.%E2%80%85%ED%8F%89%EA%B7%A0%E2%80%85%EC%9D%BC%EC%9D%BC%E2%80%85%EB%8C%80%EC%97%AC%E2%80%85%EC%9A%94%EA%B8%88%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.1 | `AVG` + `ROUND`, `WHERE` 조건 |
| [3월에 태어난 여성 회원 목록 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/131120.%E2%80%853%EC%9B%94%EC%97%90%E2%80%85%ED%83%9C%EC%96%B4%EB%82%9C%E2%80%85%EC%97%AC%EC%84%B1%E2%80%85%ED%9A%8C%EC%9B%90%E2%80%85%EB%AA%A9%EB%A1%9D%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.2 | `MONTH()`, `IS NOT NULL` |
| [부모의 형질을 모두 가지는 대장균 찾기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/301647.%E2%80%85%EB%B6%80%EB%AA%A8%EC%9D%98%E2%80%85%ED%98%95%EC%A7%88%EC%9D%84%E2%80%85%EB%AA%A8%EB%91%90%E2%80%85%EA%B0%80%EC%A7%80%EB%8A%94%E2%80%85%EB%8C%80%EC%9E%A5%EA%B7%A0%E2%80%85%EC%B0%BE%EA%B8%B0) | Lv.2 | 셀프 `JOIN`, 비트 연산(`&`)으로 부모 형질 포함 여부 비교 |

</details>

<details>
<summary><b>SUM, MAX, MIN</b> · 7문제</summary>

| 문제 | 레벨 | 핵심 문법 |
|---|:---:|---|
| [최댓값 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/59415.%E2%80%85%EC%B5%9C%EB%8C%93%EA%B0%92%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.1 | `MAX`(날짜) |
| [가장 비싼 상품 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/131697.%E2%80%85%EA%B0%80%EC%9E%A5%E2%80%85%EB%B9%84%EC%8B%BC%E2%80%85%EC%83%81%ED%92%88%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.1 | `MAX` |
| [최솟값 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/59038.%E2%80%85%EC%B5%9C%EC%86%9F%EA%B0%92%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `MIN`(날짜) |
| [동물 수 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/59406.%E2%80%85%EB%8F%99%EB%AC%BC%E2%80%85%EC%88%98%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `COUNT(*)` |
| [중복 제거하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/59408.%E2%80%85%EC%A4%91%EB%B3%B5%E2%80%85%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B8%B0) | Lv.2 | `COUNT(DISTINCT ...)` |
| [가격이 제일 비싼 식품의 정보 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/131115.%E2%80%85%EA%B0%80%EA%B2%A9%EC%9D%B4%E2%80%85%EC%A0%9C%EC%9D%BC%E2%80%85%EB%B9%84%EC%8B%BC%E2%80%85%EC%8B%9D%ED%92%88%EC%9D%98%E2%80%85%EC%A0%95%EB%B3%B4%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.2 | `ORDER BY ... DESC` + `LIMIT 1` |
| [조건에 맞는 아이템들의 가격의 총합 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/273709.%E2%80%85%EC%A1%B0%EA%B1%B4%EC%97%90%E2%80%85%EB%A7%9E%EB%8A%94%E2%80%85%EC%95%84%EC%9D%B4%ED%85%9C%EB%93%A4%EC%9D%98%E2%80%85%EA%B0%80%EA%B2%A9%EC%9D%98%E2%80%85%EC%B4%9D%ED%95%A9%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `SUM` + `WHERE` |

</details>

<details>
<summary><b>IS NULL</b> · 4문제</summary>

| 문제 | 레벨 | 핵심 문법 |
|---|:---:|---|
| [이름이 없는 동물의 아이디](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/59039.%E2%80%85%EC%9D%B4%EB%A6%84%EC%9D%B4%E2%80%85%EC%97%86%EB%8A%94%E2%80%85%EB%8F%99%EB%AC%BC%EC%9D%98%E2%80%85%EC%95%84%EC%9D%B4%EB%94%94) | Lv.1 | `IS NULL` |
| [이름이 있는 동물의 아이디](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/59407.%E2%80%85%EC%9D%B4%EB%A6%84%EC%9D%B4%E2%80%85%EC%9E%88%EB%8A%94%E2%80%85%EB%8F%99%EB%AC%BC%EC%9D%98%E2%80%85%EC%95%84%EC%9D%B4%EB%94%94) | Lv.1 | `IS NOT NULL` |
| [경기도에 위치한 식품창고 목록 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/1/131114.%E2%80%85%EA%B2%BD%EA%B8%B0%EB%8F%84%EC%97%90%E2%80%85%EC%9C%84%EC%B9%98%ED%95%9C%E2%80%85%EC%8B%9D%ED%92%88%EC%B0%BD%EA%B3%A0%E2%80%85%EB%AA%A9%EB%A1%9D%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.1 | `LIKE` 접두 검색, `IFNULL` |
| [NULL 처리하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/59410.%E2%80%85NULL%E2%80%85%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0) | Lv.2 | `IFNULL`로 NULL 대체 |

</details>

<details>
<summary><b>GROUP BY</b> · 7문제</summary>

| 문제 | 레벨 | 핵심 문법 |
|---|:---:|---|
| [진료과별 총 예약 횟수 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/132202.%E2%80%85%EC%A7%84%EB%A3%8C%EA%B3%BC%EB%B3%84%E2%80%85%EC%B4%9D%E2%80%85%EC%98%88%EC%95%BD%E2%80%85%ED%9A%9F%EC%88%98%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.2 | `YEAR()`·`MONTH()` 조건, `GROUP BY` + `COUNT(*)` |
| [성분으로 구분한 아이스크림 총 주문량](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/133026.%E2%80%85%EC%84%B1%EB%B6%84%EC%9C%BC%EB%A1%9C%E2%80%85%EA%B5%AC%EB%B6%84%ED%95%9C%E2%80%85%EC%95%84%EC%9D%B4%EC%8A%A4%ED%81%AC%EB%A6%BC%E2%80%85%EC%B4%9D%E2%80%85%EC%A3%BC%EB%AC%B8%EB%9F%89) | Lv.2 | `JOIN ... USING` + `SUM`, `GROUP BY` |
| [자동차 종류 별 특정 옵션이 포함된 자동차 수 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/151137.%E2%80%85%EC%9E%90%EB%8F%99%EC%B0%A8%E2%80%85%EC%A2%85%EB%A5%98%E2%80%85%EB%B3%84%E2%80%85%ED%8A%B9%EC%A0%95%E2%80%85%EC%98%B5%EC%85%98%EC%9D%B4%E2%80%85%ED%8F%AC%ED%95%A8%EB%90%9C%E2%80%85%EC%9E%90%EB%8F%99%EC%B0%A8%E2%80%85%EC%88%98%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `LIKE` + `OR` 조건, `GROUP BY` |
| [월별 잡은 물고기 수 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/293260.%E2%80%85%EC%9B%94%EB%B3%84%E2%80%85%EC%9E%A1%EC%9D%80%E2%80%85%EB%AC%BC%EA%B3%A0%EA%B8%B0%E2%80%85%EC%88%98%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `MONTH()`로 월별 `GROUP BY` |
| [즐겨찾기가 가장 많은 식당 정보 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/3/131123.%E2%80%85%EC%A6%90%EA%B2%A8%EC%B0%BE%EA%B8%B0%EA%B0%80%E2%80%85%EA%B0%80%EC%9E%A5%E2%80%85%EB%A7%8E%EC%9D%80%E2%80%85%EC%8B%9D%EB%8B%B9%E2%80%85%EC%A0%95%EB%B3%B4%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.3 | 서브쿼리 + 튜플 `IN`으로 그룹별 최댓값 행 찾기 |
| [특정 조건을 만족하는 물고기별 수와 최대 길이 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/3/298519.%E2%80%85%ED%8A%B9%EC%A0%95%E2%80%85%EC%A1%B0%EA%B1%B4%EC%9D%84%E2%80%85%EB%A7%8C%EC%A1%B1%ED%95%98%EB%8A%94%E2%80%85%EB%AC%BC%EA%B3%A0%EA%B8%B0%EB%B3%84%E2%80%85%EC%88%98%EC%99%80%E2%80%85%EC%B5%9C%EB%8C%80%E2%80%85%EA%B8%B8%EC%9D%B4%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.3 | `HAVING` 조건, `IFNULL`로 결측 길이 대체 |
| [식품분류별 가장 비싼 식품의 정보 조회하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/131116.%E2%80%85%EC%8B%9D%ED%92%88%EB%B6%84%EB%A5%98%EB%B3%84%E2%80%85%EA%B0%80%EC%9E%A5%E2%80%85%EB%B9%84%EC%8B%BC%E2%80%85%EC%8B%9D%ED%92%88%EC%9D%98%E2%80%85%EC%A0%95%EB%B3%B4%E2%80%85%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | Lv.4 | 그룹별 최댓값 서브쿼리 + 튜플 `IN` |

</details>

<details>
<summary><b>JOIN</b> · 7문제</summary>

| 문제 | 레벨 | 핵심 문법 |
|---|:---:|---|
| [상품 별 오프라인 매출 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/131533.%E2%80%85%EC%83%81%ED%92%88%E2%80%85%EB%B3%84%E2%80%85%EC%98%A4%ED%94%84%EB%9D%BC%EC%9D%B8%E2%80%85%EB%A7%A4%EC%B6%9C%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.2 | `INNER JOIN`, `SUM(가격 * 수량)`, 다중 정렬 |
| [조건에 맞는 도서와 저자 리스트 출력하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/2/144854.%E2%80%85%EC%A1%B0%EA%B1%B4%EC%97%90%E2%80%85%EB%A7%9E%EB%8A%94%E2%80%85%EB%8F%84%EC%84%9C%EC%99%80%E2%80%85%EC%A0%80%EC%9E%90%E2%80%85%EB%A6%AC%EC%8A%A4%ED%8A%B8%E2%80%85%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) | Lv.2 | `JOIN ... USING`, `DATE_FORMAT` |
| [보호소에서 중성화한 동물](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/59045.%E2%80%85%EB%B3%B4%ED%98%B8%EC%86%8C%EC%97%90%EC%84%9C%E2%80%85%EC%A4%91%EC%84%B1%ED%99%94%ED%95%9C%E2%80%85%EB%8F%99%EB%AC%BC) | Lv.4 | `JOIN`, `LIKE`와 `OR`로 중성화 여부 비교 |
| [5월 식품들의 총매출 조회하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/131117.%E2%80%855%EC%9B%94%E2%80%85%EC%8B%9D%ED%92%88%EB%93%A4%EC%9D%98%E2%80%85%EC%B4%9D%EB%A7%A4%EC%B6%9C%E2%80%85%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | Lv.4 | 서브쿼리로 조인한 뒤 기간 조건, `SUM` + `GROUP BY` |
| [주문량이 많은 아이스크림들 조회하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/133027.%E2%80%85%EC%A3%BC%EB%AC%B8%EB%9F%89%EC%9D%B4%E2%80%85%EB%A7%8E%EC%9D%80%E2%80%85%EC%95%84%EC%9D%B4%EC%8A%A4%ED%81%AC%EB%A6%BC%EB%93%A4%E2%80%85%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | Lv.4 | `UNION ALL`로 두 테이블을 합친 뒤 `SUM`, `LIMIT 3` |
| [특정 기간동안 대여 가능한 자동차들의 대여비용 구하기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/157339.%E2%80%85%ED%8A%B9%EC%A0%95%E2%80%85%EA%B8%B0%EA%B0%84%EB%8F%99%EC%95%88%E2%80%85%EB%8C%80%EC%97%AC%E2%80%85%EA%B0%80%EB%8A%A5%ED%95%9C%E2%80%85%EC%9E%90%EB%8F%99%EC%B0%A8%EB%93%A4%EC%9D%98%E2%80%85%EB%8C%80%EC%97%AC%EB%B9%84%EC%9A%A9%E2%80%85%EA%B5%AC%ED%95%98%EA%B8%B0) | Lv.4 | `JOIN` + `NOT IN` 서브쿼리(대여 기간 겹침 제외), 할인율 계산, `HAVING` |
| [FrontEnd 개발자 찾기](%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%A8%B8%EC%8A%A4/4/276035.%E2%80%85FrontEnd%E2%80%85%EA%B0%9C%EB%B0%9C%EC%9E%90%E2%80%85%EC%B0%BE%EA%B8%B0) | Lv.4 | 비트 연산(`&`) 조건 `JOIN`, `DISTINCT` |

</details>

---

## 다루는 내용

| 주제 | 문법 |
|---|---|
| 조회·필터링·정렬 | `SELECT`, `WHERE`, `IN`, `LIKE`, `ORDER BY`, `LIMIT` |
| 집계 | `COUNT`, `SUM`, `MAX`, `MIN`, `AVG`, `ROUND`, `GROUP BY`, `HAVING` |
| 결측 처리 | `IS NULL`, `IS NOT NULL`, `IFNULL`, `COALESCE`, `DISTINCT` |
| 날짜 처리 | `YEAR()`, `MONTH()`, `DATE_FORMAT` |
| 조인·서브쿼리 | `INNER JOIN`, `USING`, 셀프 `JOIN`, 서브쿼리, 튜플 `IN`, `NOT IN`, `UNION ALL` |
| 기타 | 비트 연산(`&`)을 이용한 조건 비교 |

## 저장소 구조

```text
sql-study/
├── 프로그래머스/
│   └── {레벨}/{문제번호}. {문제 이름}/
│       ├── {문제 이름}.sql   # 제출한 풀이
│       └── README.md         # 문제 설명, 채점 결과
└── datacamp/                 # DataCamp 실습 쿼리와 기록
```

프로그래머스 풀이는 [BaekjoonHub](https://github.com/BaekjoonHub/BaekjoonHub)로 정답 제출 시 자동 커밋됩니다.

## 관련 프로젝트

- [맞춤형 주택청약 추천 DB](https://github.com/parkmyeonghun/housing-subscription-db) — 스키마 설계, 구간 조인, 윈도우 함수, CTE 기반 추천 쿼리
