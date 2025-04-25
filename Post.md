# Post

개별 공고를 렌더링하는 컴포넌트입니다. 

---

## ✅ Props

| 이름            | 타입    | 필수 | 설명 |
|-----------------|---------|------|------|
| `hourlyPay`     | number  | ✅    | 현재 시급 |
| `startsAt`      | string  | ✅    | 시작 시간 (ISO 형식) |
| `workhour`      | number  | ✅    | 근무 시간 (단위: 시간) |
| `closed`        | boolean | ✅    | 마감 여부 |
| `shop`          | object  | ✅    | 가게 정보 객체 |
| └ `name`        | string  | ✅    | 가게 이름 |
| └ `imageUrl`    | string  | ✅    | 이미지 URL |
| └ `address1`    | string  | ✅    | 가게 주소 |
| └ `originalHourlyPay` | number | ✅ | 기존 시급 (시급 변동률 계산에 사용) |
| └ `link`        | string  | ✅    | 상세 페이지로 이동할 링크 |

---

## 🎨 렌더링 상태

- 마감 공고 또는 지난 공고일 경우 `opacity-20` 처리 및 이미지 위 오버레이 표시
- 상승률에 따라 뱃지 색상 변화 (`red-20`, `red-30`, `red-40`)

---

## 🧾 예시
### [PC/Tablet과 mobile]
<img width="312" alt="image" src="https://github.com/user-attachments/assets/d87359cd-ddd7-4d54-a168-5573c8dd7fa7" />
<img width="171" alt="image" src="https://github.com/user-attachments/assets/9218b42f-d390-4682-bc1a-6fa1c766f100" />

```ts
<Post
  hourlyPay={15000}
  startsAt="2026-06-03T00:00:00"
  workhour={3}
  closed={false}
  shop={{
    name: "도토리식당",
    imageUrl: "/images/shop.png",
    address1: "서울시 송파구",
    originalHourlyPay: 10000,
    link: `/notices/123/employer`,
  }}
/>
```

### [지난 공고]
<img width="312" alt="image" src="https://github.com/user-attachments/assets/8a24d906-5558-4eec-842f-77475e2b9111" />

```ts
<Post
  hourlyPay={15000}
  startsAt="2023-06-03T00:00:00"
  workhour={3}
  closed={false}
  shop={{
    name: "도토리식당",
    imageUrl: "/images/shop.png",
    address1: "서울시 송파구",
    originalHourlyPay: 10000,
    link: `/notices/123/employer`,
  }}
/>
```

### [마감 공고]
<img width="312" alt="image" src="https://github.com/user-attachments/assets/09a6495f-952a-47a4-afb9-bc2db2112ace" />

```ts
<Post
  hourlyPay={15000}
  startsAt="2023-06-03T00:00:00"
  workhour={3}
  closed={true}
  shop={{
    name: "도토리식당",
    imageUrl: "/images/shop.png",
    address1: "서울시 송파구",
    originalHourlyPay: 10000,
    link: `/notices/123/employer`,
  }}
/>
```

