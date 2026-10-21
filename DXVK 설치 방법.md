## 설치

1. [링크](https://github.com/doitsujin/dxvk/releases)에서 dxvk 다운로드
2. x32 폴더의 d3d9.dll을 left4dead2.exe 옆에 복사
3. -vulkan 실행 옵션 제거 (있으면 안됨)

## 옵션

dxvk.conf를 left4dead2.exe 옆에 복사합니다.  
옵션은 [DXVK 저장소의 dxvk.conf](https://github.com/doitsujin/dxvk/blob/master/dxvk.conf)를 참고해 필요한 줄만 추가합니다.  
그 링크의 옵션은 모두 주석 처리되어 있으므로, 옮겨 적을 때 # 기호를 지워야 적용됩니다.

## 동작 확인

left4dead2.exe 옆에 left4dead2_d3d9.log 파일이 생성되면 정상 동작하는 것입니다.

## 삭제

- left4dead2.exe 옆에 있는 d3d9.dll, left4dead2_d3d9.log, dxvk.conf 삭제
