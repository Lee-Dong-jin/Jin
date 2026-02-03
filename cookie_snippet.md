# 쿠키 코드 간략 예시

```html
<script>
  // 쿠키 설정 (name=value; 만료일 7일)
  const expires = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toUTCString();
  document.cookie = `sessionId=abc123; expires=${expires}; path=/`;

  // 쿠키 읽기
  const cookies = Object.fromEntries(
    document.cookie.split('; ').filter(Boolean).map(c => c.split('='))
  );
  console.log(cookies.sessionId);

  // 쿠키 삭제
  document.cookie = 'sessionId=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/';
</script>
```
