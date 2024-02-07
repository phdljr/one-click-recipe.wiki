- 상황
    - 프론트는 HTTPS를, 백엔드는 HTTP를 사용하던 상황
    - HTTPS를 사용하는 경우, HTTP를 같이 사용할 때 오류가 발생
        
        ![Untitled (5)](https://github.com/phdljr/one-click-recipe/assets/141345981/ed1d73e2-6608-49b2-b81e-eeb14f8d78cb)
        
- 해결 방안
    - 백엔드에 인증서를 도입하여 HTTPS 도입
    - AWS의 Route53과 ACM, ELB 적용
