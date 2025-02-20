# Git Branch Naming & Commit Message Guide 
## 1️⃣ Branch Naming Conventions 
✅ 브랜치 네이밍 규칙
| Type      | Naming Format |
|-----------|---------------------------|
| 기능 개발 | `feature/[작업폴더]-[작업내용]` |
| 버그 수정 | `bugfix/[작업폴더]-[작업내용]` |
| 리팩토링 | `refactor/[작업폴더]-[작업내용]` |
| 핫픽스 | `hotfix/[작업폴더]-[작업내용]` |

 📌 예시
- `feature/LoginPage-userAuthentication`
- `bugfix/ProfilePage-avatarUpload`
- `refactor/CartPage-codeOptimization`
- `hotfix/PaymentPage-criticalError`

---

## 2️⃣ Commit Message Conventions 
✅ 커밋 메시지 규칙
| Type        | Description |
|------------|----------------------------------------------------------|
| `feat`     | 새로운 기능 추가 |
| `fix`      | 버그 수정 |
| `docs`     | 문서 수정 (README, 주석 변경 포함) |
| `style`    | 코드 포맷 변경 (세미콜론 추가, 공백 수정 등) |
| `refactor` | 코드 리팩토링 (기능 변경 없이 코드 개선) |
| `test`     | 테스트 코드 추가 및 수정 |
| `chore`    | 패키지 매니저 수정, 기타 유지보수 작업 (`.gitignore` 등) |
| `design`   | CSS 및 UI 디자인 변경 |
| `rename`   | 파일 및 폴더명 수정 |
| `remove`   | 불필요한 파일 및 코드 삭제 |
| `!HOTFIX`  | 급하게 치명적인 버그 수정 |
| `setting`  | VSCode, Prettier, ESLint, TSConfig 등 설정 변경 |

📌 예시

- `git commit -m "feat: 회원가입 페이지에 이메일 인증 기능 추가 #12"`
- `git commit -m "fix: 로그인 페이지에서 비밀번호 입력 시 오류 해결 #24"`
- `git commit -m "refactor: 장바구니 기능 코드 리팩토링 #35"`
- `git commit -m "design: 프로필 페이지 UI 개선"`
- `git commit -m "docs: README에 프로젝트 설명 추가"`
- `git commit -m "setting: ESLint 설정 변경"`


---

## 3️⃣ Naming Conventions 
✅ 폴더 및 파일 네이밍 규칙
| Type         | Naming Convention |
|-------------|-----------------|
| 폴더명/파일명      | `camelCase` |
| 훅 파일명    | `use-` 접두어 사용 (예: `use-auth`, `use-fetch`) |
| 변수명       | `camelCase` |
| 컴포넌트명   | `PascalCase` |

---

## 4️⃣ BEM에서 자주 사용하는 형식적 용어
순서: `container` - `wrapper` - `box`
| 용어        | 설명 |
|------------|----------------|
| `container` | 가장 일반적인 레이아웃 컨테이너 |
| `wrapper` | 특정 요소를 감싸는 래퍼 역할 |
| `layout` | 페이지 레이아웃 정의 |
| `section` | 콘텐츠 영역을 구분할 때 사용 |
| `group` | 여러 개의 관련 요소를 묶을 때 사용 |
| `list` | 리스트 형태의 요소를 감싸는 블록 |
| `item` | 리스트 내부의 개별 요소 |
| `content` | 텍스트나 미디어를 감싸는 블록 |
| `header` | 상단 영역 또는 제목 |
| `footer` | 하단 영역 |
| `button` | 버튼 스타일을 지정할 때 사용 |
| `form` | 폼 요소를 감싸는 요소 |
| `field` | 폼 필드 요소 |
| `input` | 입력 필드 스타일 |
| `label` | 폼 요소의 레이블 |
| `error` | 오류 메시지 스타일링 |
| `overlay` | 모달, 팝업, 오버레이 요소 |

 📌 스타일 적용 규칙
- **컴포넌트 내부에서만 사용하는 스타일이면 컴포넌트명을 최상위 클래스로 사용 가능**
- **공통적인 스타일(레이아웃, 페이지 컨테이너 등)은 `container` 유지**

---

## 5️⃣ React 개발 컨벤션 
✅ 컴포넌트 선언 방식
```
export default const LoginPage = () => {
  return <div>Login Page</div>;
}
```

✅ 이벤트 핸들러 네이밍
```
function loginHandler() {
  console.log("Login clicked");
}
<button onClick={loginHandler}>Login</button>
```

✅ api 호출 함수 네이밍
방식: 앞에 get, post, put, delete등의 메서드를 붙이고 뒤에는 알아서
```
function getUser() {
  fetch(/api/user);
}
```

✅ **type** OR **interface**
- `type`: union, intersection, tuple, generic에만
- `interface`: props나 일반 타입


✅ 함수 선언 순서
1. **상태 관리 (`useState`)**
2. **핸들러 함수**
3. **`useEffect` 및 훅**
```
export default function UserProfile() {
  // 1. 상태 선언
  const [user, setUser] = useState(null);

  // 2. 핸들러 함수 선언
  function fetchUserHandler() {
    setUser({ name: "John Doe", age: 30 });
  }

  // 3. useEffect 사용
  useEffect(() => {
    fetchUserHandler();
  }, []);

  return <div>{user?.name}</div>;
}
```

---

