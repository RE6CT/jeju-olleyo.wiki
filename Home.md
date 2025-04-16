🌊 공통으로 사용할 수 있는 코드 공유를 위한 페이지입니다.

<br>

## 🧩 컴포넌트

### 프로필 이미지 컴포넌트
- **위치**: `src/components/commons/profile-image.tsx`
- **이름**: `ProfileImage`
- **사용 방법**
```tsx
<ProfileImage image={user.profileImg} width={58} height={58} />
```
프로필 이미지를 띄우는 컴포넌트를 사용할 일이 자주 있을 것 같아 추가했습니다. 내부에서는 `image` 값이 `null`일 경우 디폴트 프로필 이미지를 띄우도록 구현했고 `object-cover`, `alt` 모두 넣어놨기 때문에 이미지, 높이, 너비만 전달해주면 됩니다.
자세한 내용은 코드 참고해주세요!

### 장소 이미지 컴포넌트
- **위치**: `src/components/commons/place-image.tsx`
- **이름**: `PlaceImage`
- **사용 방법**
```tsx
<PlaceImage image={place.image} title={place.title} />
```
이미지 문자열 `image`와 `alt`로 사용할 `title`을 전달해주면 됩니다. 반응형으로 구현할 일이 많을 것 같아 `width`, `height`를 받지 않고 `fill`로 지정했습니다.


<!-- 여기에 새로운 컴포넌트를 입력해주세요! -->

<br>

## 🎣 훅

### 지정된 요소의 외부를 클릭했을 때 콜백을 실행하는 커스텀 훅
- **위치**: `src/lib/hooks/use-click-outside.ts`
- **이름**: `useClickOutside`
- **사용 방법**
```tsx
useClickOutside([modalRef, buttonRef], setClose, isOpen);
```
첫 번째 인자로는 '내부'로 인식할 돔 요소의 `ref`, 두 번째 인자로는 콜백 함수, 새 번째 인자로는 훅 활성화 여부(`useEffect` 내부에서 의존성 배열에 들어갈 값)를 넣으면 됩니다.

### 토스트 메시지 커스텀 훅
- **위치**: `src/lib/hooks/use-custom-toast.ts`
- **이름**: `useCustomToast`
- **사용 방법**
```tsx
const { successToast } = useCustomToast();

const handleClick = () => {
  successToast('닉네임이 변경되었습니다.');
}
```

<!-- 여기에 새로운 훅을 입력해주세요! -->

<br>

## 🏷️ 타입

### 객체의 모든 키를 카멜 케이스로 변환하는 타입
- **위치**: `src/types/common.type.ts`
- **이름**: `CamelCaseObject<T>`
- **사용 방법**

예시: `plans` 테이블을 가져와서 camel case로 변환해 type으로 정의하기
```typescript
// src/app/types/schedule.type.ts

import { Database } from './supabase.type';
import { CamelCaseObject } from './common.type';

type PlansRow = Database['public']['Tables']['plans']['Row'];

// PlansRow를 CamelCase로 변환한 타입
export type Schedule = CamelCaseObject<PlansRow>;
```

<!-- 여기에 새로운 타입을 입력해주세요! -->

<br>

## 🔧 유틸리티

### api로 받은 데이터의 키 값을 카멜 케이스로 바꾸는 함수
- **위치**: `src/lib/utils/camelize.ts`
- **이름**: `camelize`
- **사용 방법**

```typescript
// ... api로 데이터를 받아오는 로직

const camelizedData = data ? camelize(data) : null;
return camelizedData;
```
`data`는 supabase 통신으로 받아온 데이터입니다.

<!-- 여기에 새로운 유틸리티를 입력해주세요! -->