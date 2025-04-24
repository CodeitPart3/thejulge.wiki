# TextField

`Input` 컴포넌트와 `Textarea` 컴포넌트를 포함하는 컴포넌트입니다.

## Props

| Props 이름 | 타입 | 기본값 | 설명 |
|-----|-----|-----|-----|
| `as` | `"input" | "textarea"`(optional) | `"input"` | 브라우저에 렌더링 될 요소를 지정 |
| `label` | `string` (optional) | ❌ | `as`요소와 함께 렌더링할 `label`요소의 값을 전달 |
| `prefix` | `ReactNode`(optional) | ❌ | `as` 요소 앞에 렌더링 할 요소를 전달 |
| `postfix` | `ReactNode`(optional) | ❌ | `as` 요소 뒤에 렌더링 할 요소를 전달 |
| `fullWidth` | `boolean`(optional) | ❌ | 부모 요소 기준, 가로 너비 전체를 사이즈로 지정 |
| `wrapperClassName` | `string`(optional) | ❌ | `as` 요소를 감싸는 wrapper 요소에 전달할 `className` |
| `size` | `"lg" | "sm"`(optional) | `"lg"` | ❌ | `as` 요소의 padding 값을 제어하여 `TextField` 요소의 전체 크기를 제어 |
| `validateMessage` | `string`(optional) | ❌ | 유효성 검사 시, 나타낼 메시지를 전달 (전달 시, wrapper의 외곽선이 빨간색으로 변경) |
| 그 외 | ... | ... | 기본 `input`, `textarea`와 동일 |

## UI 테스트
<img width="743" alt="image" src="https://github.com/user-attachments/assets/9db83548-e6c6-4ae5-bf3d-c9558bdeaff8" />



