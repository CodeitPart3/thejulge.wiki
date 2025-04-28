# Toast

간단한 메시지를 보여주는 `Toast` 컴포넌트입니다.

---

## ✅ Props

| 이름        | 타입       | 기본값 | 설명                              |
|-------------|------------|------|-----------------------------------|
| `label`     | string |❌   | 표시할 텍스트                     |
| `className` | string (optional)   | ❌    | 추가 커스텀 스타일 클래스 (선택)  |

---

## 🎨 렌더링 형태

- 텍스트가 담긴 작은 박스 형태로 표시됩니다.

---

## 🧾 사용 예시
<img src="https://github.com/user-attachments/assets/40051a18-5eab-4160-baf8-743773700fc2"/>


```tsx
  <Toast label={"거절했어요."} />
```