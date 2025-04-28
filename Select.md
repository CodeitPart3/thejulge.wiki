# Select

`Select` 컴포넌트입니다. 옵션 선택이 가능한 버튼 기반 드롭다운 UI를 제공합니다.

## 🛠️ Props

| Props 이름 | 타입 | 기본값 | 설명 |
| -- | -- | -- | -- |
| label | string(optional) | ❌ | 버튼과 함께 렌더링할 label 요소의 값을 전달 |
| options | { label: string; value: string }[] | ❌ | 드롭다운에 표시할 옵션 리스트 |
| value | string(optional) | ❌ | 현재 선택된 옵션의 value 값 |
| onValueChange | (value: string) => void(optional) | ❌ | 옵션 선택 시 호출할 콜백 함수 |
| placeholder | string(optional) | "선택" | 아무 값도 선택되지 않았을 때 버튼에 표시할 텍스트 |
| fullWidth | boolean(optional) | ❌ | 부모 요소 기준, 버튼 너비를 100%로 설정 |
| size | "lg" \| "sm" (optional) | "lg" | 버튼의 padding, 텍스트 크기를 제어 |
| className | string(optional) | ❌ | 버튼과 드롭다운을 감싸는 wrapper 요소에 추가할 className |
| 그 외 | ... | ... | 기본 button의 props를 모두 사용할 수 있음 |

## 🎨 UI 테스트
(아래 예시에 사용된 설정)
```tsx
const [selectedValue1, setSelectedValue1] = useState("");
const [selectedValue2, setSelectedValue2] = useState("");
const [selectedValue3, setSelectedValue3] = useState("");
const [selectedValue4, setSelectedValue4] = useState("");
const [selectedValue5, setSelectedValue5] = useState("");
const [selectedValue6, setSelectedValue6] = useState("");
const [selectedValue7, setSelectedValue7] = useState("");
const [selectedValue8, setSelectedValue8] = useState("");

const options = [
  { label: "옵션 1", value: "1" },
  { label: "옵션 2", value: "2" },
  { label: "옵션 3", value: "3" },
];
```

### 기본 사용 예시
```tsx
<Select
  placeholder="선택하세요"
  options={options}
  value={selectedValue1}
  onValueChange={setSelectedValue1}
/>
```
![image](https://github.com/user-attachments/assets/15bea571-68a7-4b6f-bfd2-888deef03944)
![image](https://github.com/user-attachments/assets/1bba0cc4-cc06-4d4e-bdc5-b749263046bd)
![image](https://github.com/user-attachments/assets/5c7a8d2f-caa3-4eb2-81ff-0bf95b0bbc1b)

### 다양한 사이즈
```tsx
<Select
  size="lg"
  placeholder="선택하세요"
  options={options}
  value={selectedValue2}
  onValueChange={setSelectedValue2}
/>
<Select
  size="sm"
  placeholder="선택하세요"
  options={options}
  value={selectedValue3}
  onValueChange={setSelectedValue3}
/>
```
![image](https://github.com/user-attachments/assets/194aba63-b64e-469d-aa1c-298fdc7be88f)
![image](https://github.com/user-attachments/assets/5f51f0e4-b86f-4760-88e4-db8797465b4c)

### 라벨 유무
```tsx
<Select
  label="옵션 선택"
  placeholder="선택하세요"
  options={options}
  value={selectedValue4}
  onValueChange={setSelectedValue4}
/>
<Select
  placeholder="선택하세요"
  options={options}
  value={selectedValue5}
  onValueChange={setSelectedValue5}
/>
```
![image](https://github.com/user-attachments/assets/b0d8160a-b5e7-4808-81a0-f695ec7e4de7)

### 가로 길이 지정
```tsx
<Select
  width={200}
  placeholder="선택하세요"
  options={options}
  value={selectedValue6}
  onValueChange={setSelectedValue6}
/>
<Select
  width={400}
  placeholder="선택하세요"
  options={options}
  value={selectedValue7}
  onValueChange={setSelectedValue7}
/>
```
![image](https://github.com/user-attachments/assets/0db5e75e-4565-4d66-ab51-8baf9865cf2b)

### fullWidth 적용
```tsx
<Select
  fullWidth
  placeholder="부모 너비 100%"
  options={options}
  value={selectedValue8}
  onValueChange={setSelectedValue8}
/>
```
![image](https://github.com/user-attachments/assets/40b263c8-9113-4d1e-aa3d-84c21d89cd7b)

### 기본 값 설정
```tsx
const [controlledValue, setControlledValue] = useState("2");

<Select
  value={controlledValue}
  onValueChange={setControlledValue}
  options={options}
/>
```
![image](https://github.com/user-attachments/assets/f818424f-f5c0-44c9-ac0b-e19417341b0f)

## 🔥 실제 서비스에서의 사용 방법
### 주소지 선택
```tsx
import { SeoulDistricts } from "../types";

export default function Example() {
  const seoulDistrictOptions = SeoulDistricts.map((district) => ({
    label: district,
    value: district,
  }));

  const [selectedAddress, setSelectedAddress] = useState<string | undefined>();

  return (
    <Select
      label="주소*"
      options={seoulDistrictOptions}
      value={selectedAddress}
      onValueChange={setSelectedAddress}
      width={472}
    />
  )
}
```
![image](https://github.com/user-attachments/assets/30753602-3c3a-4ee8-b407-12cdfb73ec33)
![image](https://github.com/user-attachments/assets/e3be6bb1-67bc-4123-a63e-e7fac9c8a348)

### 정렬기준 선택
```tsx
export default function Example() {
  const sortingOptions = [
    { label: "마감임박순", value: "time" },
    { label: "시급높은순", value: "pay" },
    { label: "시간적은순", value: "hour" },
    { label: "가나다순", value: "shop" },
  ];

  const [selectedSorting, setSelectedSorting] = useState<string>(sortingOptions[0]?.value);
  
  return (
    <Select
      options={sortingOptions}
      value={selectedSorting}
      onValueChange={setSelectedSorting}
      size="sm"
    />
  )
}
```
![image](https://github.com/user-attachments/assets/2c0ac095-2371-4e14-a875-3a48f9af83f7)
![image](https://github.com/user-attachments/assets/e3e40876-77f1-49cc-b4a9-dcff624a0677)

## ✅ 확인사항
- `value`와 `onValueChange`는 함께 사용하면 컨트롤드 컴포넌트처럼 동작합니다.
- `placeholder`는 value가 없는 경우에만 표시됩니다.
- 옵션 리스트는 반드시 `{ label, value }` 형태여야 합니다.
- 옵션창 외의 공간을 누르면 옵션창이 자동으로 닫힙니다.