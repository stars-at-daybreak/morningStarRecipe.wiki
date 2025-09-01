# Netlify 배포 완벽 가이드

## 목차
1. [[Netlify 소개](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#netlify-%EC%86%8C%EA%B0%9C)](#netlify-소개)
2. [[배포 방법](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%B0%B0%ED%8F%AC-%EB%B0%A9%EB%B2%95)](#배포-방법)
3. [[환경 변수 설정](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95)](#환경-변수-설정)
4. [[빌드 설정](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%B9%8C%EB%93%9C-%EC%84%A4%EC%A0%95)](#빌드-설정)
5. [[도메인 연결](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%97%B0%EA%B2%B0)](#도메인-연결)
6. [[HTTPS 설정](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#https-%EC%84%A4%EC%A0%95)](#https-설정)
7. [[리다이렉트 설정](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%A6%AC%EB%8B%A4%EC%9D%B4%EB%A0%89%ED%8A%B8-%EC%84%A4%EC%A0%95)](#리다이렉트-설정)
8. [[폼 처리](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%ED%8F%BC-%EC%B2%98%EB%A6%AC)](#폼-처리)
9. [[배포 최적화](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%B0%B0%ED%8F%AC-%EC%B5%9C%EC%A0%81%ED%99%94)](#배포-최적화)
10. [[문제 해결](https://claude.ai/chat/0076801d-f9e9-45b0-bb3e-9e15df727a85#%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)](#문제-해결)

## Netlify 소개

Netlify는 정적 웹사이트와 JAMstack 애플리케이션을 위한 클라우드 플랫폼입니다. Git 저장소와 연동하여 자동 배포, CDN, 폼 처리, 서버리스 함수 등의 기능을 제공합니다.

### 주요 특징
- **자동 배포**: Git push 시 자동으로 빌드 및 배포
- **전역 CDN**: 빠른 콘텐츠 전송
- **무료 HTTPS**: 자동 SSL 인증서 발급
- **프리뷰 배포**: Pull Request마다 미리보기 사이트 생성
- **폼 처리**: 서버 없이 폼 데이터 수집
- **서버리스 함수**: Edge Functions 지원

## 배포 방법

### 1. Git 연동 배포 (권장)

#### 1.1 저장소 준비
```bash
# 프로젝트 초기화
git init
git add .
git commit -m "Initial commit"
git remote add origin <저장소-URL>
git push -u origin main
```

#### 1.2 [Netlify](https://netlify.com/)에서 사이트 연결
1. [Netlify](https://netlify.com) 로그인
2. "New site from Git" 클릭
3. Git 제공업체 선택 (GitHub, GitLab, Bitbucket)
4. 저장소 선택
5. 빌드 설정 구성
6. "Deploy site" 클릭

### 2. 수동 배포

#### 2.1 드래그 앤 드롭
```bash
# 프로젝트 빌드
npm run build
# 또는
yarn build
```
빌드된 폴더를 Netlify 대시보드에 드래그 앤 드롭

#### 2.2 Netlify CLI 사용
```bash
# Netlify CLI 설치
npm install -g netlify-cli

# 로그인
netlify login

# 배포
netlify deploy

# 프로덕션 배포
netlify deploy --prod
```

## 환경 변수 설정

### 1. Netlify 대시보드에서 설정
1. Site settings → Environment variables
2. "Add a variable" 클릭
3. 키-값 쌍 입력

### 2. netlify.toml 파일 사용
```toml
[build.environment]
  NODE_VERSION = "18"
  NPM_VERSION = "9"

[context.production.environment]
  REACT_APP_API_URL = "https://api.example.com"

[context.deploy-preview.environment]
  REACT_APP_API_URL = "https://staging-api.example.com"
```

### 3. .env 파일 (주의: 민감한 정보 제외)
```bash
# .env
REACT_APP_PUBLIC_KEY=pk_123456
GATSBY_API_URL=https://api.example.com
```

## 빌드 설정

### 1. netlify.toml 설정 파일
```toml
[build]
  # 빌드 명령어
  command = "npm run build"
  # 배포할 폴더
  publish = "dist"
  # Functions 폴더
  functions = "netlify/functions"

[build.environment]
  NODE_VERSION = "18"

# 리다이렉트 설정
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

# 헤더 설정
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
```

### 2. 프레임워크별 설정

#### React (Create React App)
```toml
[build]
  command = "npm run build"
  publish = "build"
```



## 도메인 연결

### 1. 커스텀 도메인 추가
1. Site settings → Domain management
2. "Add custom domain" 클릭
3. 도메인 입력 및 확인

### 2. DNS 설정
#### A 레코드 방식
```
A    @    104.198.14.52
```

#### CNAME 방식 (서브도메인)
```
CNAME    www    your-site-name.netlify.app
```

### 3. 도메인 확인
```bash
# DNS 전파 확인
dig your-domain.com
nslookup your-domain.com
```

## HTTPS 설정

### 1. 자동 SSL 인증서
Netlify는 Let's Encrypt를 통해 자동으로 SSL 인증서를 발급합니다.

### 2. HTTPS 강제 설정
Site settings → HTTPS → "Force HTTPS" 활성화

### 3. HSTS 헤더 설정
```toml
[[headers]]
  for = "/*"
  [headers.values]
    Strict-Transport-Security = "max-age=31536000; includeSubDomains; preload"
```

## 리다이렉트 설정

### 1. _redirects 파일
```bash
# public/_redirects 파일 생성
/old-page    /new-page    301
/api/*       https://api.example.com/:splat    200
/*           /index.html  200
```

### 2. netlify.toml 설정
```toml
# SPA용 리다이렉트
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

# 특정 경로 리다이렉트
[[redirects]]
  from = "/old-path"
  to = "/new-path"
  status = 301

# API 프록시
[[redirects]]
  from = "/api/*"
  to = "https://api.example.com/:splat"
  status = 200
  force = true
```

### 3. 국가별 리다이렉트
```toml
[[redirects]]
  from = "/"
  to = "/ko"
  status = 302
  conditions = {Country = ["KR"]}

[[redirects]]
  from = "/"
  to = "/en"
  status = 302
```



### 3. 스팸 방지 (reCAPTCHA)
```html
<form name="contact" method="POST" data-netlify="true" data-netlify-recaptcha="true">
  <!-- 폼 필드들 -->
  <div data-netlify-recaptcha="true"></div>
  <button type="submit">Send</button>
</form>
```



### 4. Edge Functions
```javascript
// netlify/edge-functions/hello.js
export default async (request, context) => {
  return new Response("Hello from the edge!");
};

export const config = {
  path: "/edge-hello"
};
```

## 배포 최적화

### 1. 빌드 캐시 활용
```toml
[build]
  command = "npm ci && npm run build"
  publish = "dist"

[build.environment]
  # 캐시 설정
  NPM_CONFIG_CACHE = "/opt/build/cache/.npm"
```

### 2. 이미지 최적화
```toml
# Netlify Large Media 사용
[[plugins]]
  package = "netlify-plugin-gatsby"

[[plugins]]
  package = "@netlify/plugin-nextjs"
```

### 3. 번들 분석
```json
{
  "scripts": {
    "analyze": "npm run build && npx webpack-bundle-analyzer build/static/js/*.js"
  }
}
```

### 4. 성능 모니터링
```javascript
// 웹 바이탈 추적
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

## 문제 해결

### 1. 빌드 실패
```bash
# 로그 확인
netlify logs

# 로컬에서 빌드 테스트
npm run build

# 의존성 확인
npm ci
```

### 2. 환경 변수 문제
- 프론트엔드 환경 변수는 `REACT_APP_`, `GATSBY_`, `VUE_APP_` 등의 접두사 필요
- 민감한 정보는 서버리스 함수에서 처리

### 3. 404 에러 (SPA)
```toml
# netlify.toml에 추가
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### 4. CORS 문제
```javascript
// netlify/functions/api.js
exports.handler = async (event, context) => {
  return {
    statusCode: 200,
    headers: {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Headers": "Content-Type",
      "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE"
    },
    body: JSON.stringify({ message: "Hello" })
  };
};
```

### 5. 빌드 시간 최적화
- 불필요한 의존성 제거
- 캐시 활용
- 병렬 빌드 설정

```toml
[build.environment]
  NODE_OPTIONS = "--max_old_space_size=4096"
```

## 유용한 Netlify CLI 명령어

```bash
# 사이트 초기화
netlify init

# 개발 서버 실행 (함수 포함)
netlify dev

# 빌드 로그 확인
netlify build

# 환경 변수 확인
netlify env:list

# 함수 테스트
netlify functions:invoke function-name

# 사이트 정보 확인
netlify status

# 배포 롤백
netlify rollback
```

## 마치며

Netlify는 프론트엔드 개발자에게 매우 강력하고 편리한 배포 플랫폼입니다. 이 가이드를 참고하여 효율적인 배포 환경을 구축하시기 바랍니다. 추가 질문이나 특정 사용 사례에 대한 도움이 필요하시면 언제든 문의해 주세요!