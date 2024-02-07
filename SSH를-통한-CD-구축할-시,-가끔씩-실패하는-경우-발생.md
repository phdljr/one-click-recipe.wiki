- 상황
    - SSH를 통해 CD를 구축
    - 하지만, 가끔씩 CD가 실패하는 경우가 발생

     ![Untitled (6)](https://github.com/phdljr/one-click-recipe/assets/141345981/c78bf0b3-2bdc-49a9-8b70-0bec4356aa9e)
        
    - 오류코드 137 → 메모리 부족 현상
    - 조언을 통해, SSH를 통해 배포할 시, 입출력 버퍼의 메모리 크기가 부족해서 발생하는 오류일 가능성이 있음
- 해결 방안
    - Docker와 Docker Hub를 통해 배포하는 방식 도입