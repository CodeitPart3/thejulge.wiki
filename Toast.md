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
<img src="https://github.com/user-attachments/assets/cac019e7-c6cd-4c54-bda9-1c3fdcbfb6bc"/>

```tsx
function Page() {
  const { showToast } = useToastStore();

  const handleToastClick = () => {
    showToast("거절합니다."); 
  };
  return (
    <div>
      <div className="p-5">
        <Button onClick={handleToastClick} fullWidth className="py-[14px]">
          토스트 테스트 버튼
        </Button>
      </div>
    </div>
  );
}
```