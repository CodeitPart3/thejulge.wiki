# TextField

`Input` 컴포넌트와 `Textarea` 컴포넌트를 포함하는 컴포넌트입니다.

## Props

| Props 이름 | 타입 | 기본값 | 설명 |
|-----|-----|-----|-----|
| `as` | `"input" \| "textarea"`(optional) | `"input"` | 브라우저에 렌더링 될 요소를 지정 |
| `label` | `string` (optional) | ❌ | `as`요소와 함께 렌더링할 `label`요소의 값을 전달 |
| `prefix` | `ReactNode`(optional) | ❌ | `as` 요소 앞에 렌더링 할 요소를 전달 |
| `postfix` | `ReactNode`(optional) | ❌ | `as` 요소 뒤에 렌더링 할 요소를 전달 |
| `fullWidth` | `boolean`(optional) | ❌ | 부모 요소 기준, 가로 너비 전체를 사이즈로 지정 |
| `wrapperClassName` | `string`(optional) | ❌ | `as` 요소를 감싸는 wrapper 요소에 전달할 `className` |
| `size` | `"lg" \| "sm"`(optional) | `"lg"` | ❌ | `as` 요소의 padding 값을 제어하여 `TextField` 요소의 전체 크기를 제어 |
| `validateMessage` | `string`(optional) | ❌ | 유효성 검사 시, 나타낼 메시지를 전달 (전달 시, wrapper의 외곽선이 빨간색으로 변경) |
| 그 외 | ... | ... | 기본 `input`, `textarea`와 동일 |

## UI 테스트
<img width="743" alt="image" src="https://github.com/user-attachments/assets/4bf7f18a-4736-41e0-a3af-ef37a6dc25d2" />

## 사용 예시
<img width="743" alt="image" src="https://github.com/user-attachments/assets/5fc5ae49-ac67-41e0-9acd-22a33f1f5d7b" />

```ts
<TextField type="text" placeholder="입력" />

<TextField type="text" label="이메일" placeholder="입력" size="sm" />
```

<img width="743" alt="image" src="https://github.com/user-attachments/assets/cda0adf2-375c-4d3f-aa07-8e068d32855c" />

```ts
<TextField type="text" placeholder="입력" />

<TextField type="text" label="이메일" placeholder="입력" />
```

<img width="743" alt="image" src="https://github.com/user-attachments/assets/127a2313-6744-43e1-a107-c5a33703984b" />

```ts
<TextField type="text" placeholder="입력" />

<TextField
  type="password"
  label="비밀번호"
  placeholder="입력"
  validateMessage="비밀번호가 일치하지 않습니다."
/>
```

<img width="743" alt="image" src="https://github.com/user-attachments/assets/a70b7b82-e584-4373-9723-1f57019024b4" />

```ts
<TextField
  label="비밀번호"
  placeholder="입력"
  prefix={<Search />}
/>

<TextField
  label="시급*"
  placeholder="입력"
  postfix={<span>원</span>}
/>
```

<img width="743" alt="image" src="https://github.com/user-attachments/assets/f6e29015-cc32-4f9f-bf46-98f2fe43d9a4" />

```ts
<TextField
  label="시급*"
  placeholder="입력"
  postfix={<span>원</span>}
  fullWidth
/>

<TextField
  as="textarea"
  className="h-[5rem]"
  label="가게 설명"
  placeholder="입력"
/>
```