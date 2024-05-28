Welcome to the music search wiki!
====
찾고자 하는 음악의 정보를 입력하면 원하는 값을 받을 수 있습니다.
#Music Search

## 
### 커밋 시기
커밋은 언제하는지 적업봅시다.
### 커밋 메세지 컨벤션
# Genius API
## Genius API 사용법
### Genius 사이트 접속
1. 아래의 웹사이트에 접속하여 회원 가입을 한다.

https://genius.com/

2. 회원 가입이 완료되었다면 홈페이지에서 밑으로 스크롤하여 아래 링크로 접속한다

https://genius.com/developers
### API key 발급
1. https://genius.com/developers에 접속했다면 가장 먼저 보이는 CREATE AN API CLIENT를 눌러 접속한다.
https://genius.com/api-clients/new
2. 해당 사이트에 접속됐다면 아래의 정보를 입력하고 키를 발급받는다.

APP NAME: 

ICON URL(선택): 

APP WEBSITE URL: 

REDIRECT URL(선택):

3. 키가 발급 됐다면 API Clients로 이동하여 CLIENT SECRET을 확인하고 복사하여 사용한다.
https://genius.com/api-clients
 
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