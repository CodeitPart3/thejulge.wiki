# PostList

여러 개의 `Post`(공고 카드)를 리스트로 렌더링하는 컴포넌트입니다.

---

## ✅ Props

| 이름    | 타입         | 필수 | 설명 |
|---------|--------------|------|------|
| `posts` | `PostData[]`  | ✅    | 공고 데이터 배열 |

## ✅ `PostData` 타입 구조

| 필드명              | 타입    | 설명 |
|---------------------|---------|------|
| `id`                | string  | 공고 ID |
| `name`              | string  | 가게 이름 |
| `imageUrl`          | string  | 이미지 URL |
| `address1`          | string  | 가게 주소 |
| `link`              | string  | 공고 상세 페이지 링크 |
| `hourlyPay`         | number  | 현재 시급 |
| `originalHourlyPay` | number  | 기존 시급 (시급 변동률 계산용) |
| `startsAt`          | string  | 시작 시간 (ISO 형식) |
| `workhour`          | number  | 근무 시간 (단위: 시간) |
| `closed`            | boolean | 공고 마감 여부 |

---

## 🎨 렌더링 형태

- 공고 리스트를 2열(Grid)로 배치합니다.
- `xl`(1280px 이상) 화면에서는 3열(Grid)로 변경됩니다.
---

## 🧾 사용 예시
### [PC]
<img src="https://github.com/user-attachments/assets/70a31f57-1fa5-402e-91d7-db0cf0601d77" width="964"/>

### [tablet]
<img src="https://github.com/user-attachments/assets/ec62c4d1-70df-4728-9b07-fd03a1501e56" width="678"/>

### [mobile]
<img src="https://github.com/user-attachments/assets/17a058a4-92f3-4ab5-ae45-c85bed27b16c" width="351"/>

```tsx
import { PostList } from "./PostList";

const mockPosts = [
    {
      id: "1",
      hourlyPay: 15000,
      startsAt: "2023-06-02T15:00:00.000Z",
      workhour: 3,
      closed: true,
      name: "도토리식당",
      address1: "서울시 송파구",
      imageUrl: "https://images.unsplash.com/photo-1627308595229-7830a5c91f9f?auto=format&fit=crop&w=800&q=80",
      originalHourlyPay: 10000,
      link: "/notices/1",
    },
    {
      id: "2",
      hourlyPay: 13000,
      startsAt: "2026-06-03T10:00:00.000Z",
      workhour: 4,
      closed: false,
      name: "카페 블루베리",
      address1: "서울시 마포구",
      imageUrl:"https://images.unsplash.com/photo-1627308595229-7830a5c91f9f?auto=format&fit=crop&w=800&q=80",
      originalHourlyPay: 11000,
      link: "/notices/2",
    },
    {
      id: "3",
      hourlyPay: 12000,
      startsAt: "2026-06-05T18:30:00.000Z",
      workhour: 5,
      closed: false,
      name: "야식이네 치킨",
      address1: "서울시 관악구",
      imageUrl: "https://images.unsplash.com/photo-1627308595229-7830a5c91f9f?auto=format&fit=crop&w=800&q=80",
      originalHourlyPay: 10000,
      link: "/notices/3",
    },
    ...
  ];

<PostList posts={posts} />
