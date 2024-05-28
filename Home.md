Welcome to the music search wiki!
====
찾고자 하는 음악의 정보를 입력하면 원하는 값을 받을 수 있습니다.
#Music Search

## 
### 커밋 시기
커밋은 언제하는지 적업봅시다.
### 커밋 메세지 컨벤션
## 브랜칭
브랜칭은 어떻게 할까요
# Dotenv
## Dotenv 사용법
### Dotenv 설치 방법
1.다음 명령어를 명령 프롬포트나 터미널에 입력하여 python-dotenv 라이브러리를 설치합니다.
pip install python-dotenv
### .env 파일 생성 및 설정
1. 프로젝트 루트 디렉토리에 .env 파일을 생성합니다. 이 파일에 API 키를 추가합니다.
GENIUS_API_KEY=your_actual_api_key
### .env 파일을 .gitignore에 추가
1. 숨겨둔 API 키를 함께 git 하지 않기 위해 gitignore에 추가합니다.
### 코드에서 dotenv 사용
1. dotenv 라이브러리를 사용하여 .env 파일에서 환경 변수를 로드합니다. 기존 코드에서 직접 API 키를 사용하지 않고 환경 변수를 통해 가져오도록 수정합니다.

import os
from dotenv import load_dotenv

load_dotenv()
GENIUS_API_KEY = os.getenv("GENIUS_API_KEY")

if not GENIUS_API_KEY:
    raise ValueError("Genius API 키가 설정되지 않았습니다. 환경 변수 'GENIUS_API_KEY'를 설정하세요.")

#문서링크
[Test](?)