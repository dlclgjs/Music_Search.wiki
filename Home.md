# Welcome to the Music Search Wiki!
====

찾고자 하는 음악의 정보를 입력하면 원하는 값을 받을 수 있습니다.

## Music Search

### Genius API
#### Genius API 사용법
##### Genius 사이트 접속
1. 아래의 웹사이트에 접속하여 회원 가입을 한다.
    - [Genius](https://genius.com/)

2. 회원 가입이 완료되었다면 홈페이지에서 밑으로 스크롤하여 아래 링크로 접속한다.
    - [Genius Developers](https://genius.com/developers)

##### API key 발급
1. Genius의 Developers에 접속했다면 가장 먼저 보이는 CREATE AN API CLIENT를 눌러 접속한다.
    - [Create an API Client](https://genius.com/api-clients/new)

2. 해당 사이트에 접속됐다면 아래의 정보를 입력하고 키를 발급받는다.
    - **APP NAME**:
    - **ICON URL**(선택):
    - **APP WEBSITE URL**:
    - **REDIRECT URL**(선택):

3. 키가 발급 됐다면 API Clients로 이동하여 CLIENT SECRET을 확인하고 복사하여 사용한다.
    - [API Clients](https://genius.com/api-clients)

### Dotenv
#### Dotenv 사용법
##### Dotenv 설치 방법
1. 다음 명령어를 명령 프롬프트나 터미널에 입력하여 `python-dotenv` 라이브러리를 설치합니다.
    ```
    pip install python-dotenv
    ```

##### .env 파일 생성 및 설정
1. 프로젝트 루트 디렉토리에 `.env` 파일을 생성합니다. 이 파일에 API 키를 추가합니다.
    ```
    GENIUS_API_KEY=your_actual_api_key
    ```

##### .env 파일을 .gitignore에 추가
1. 숨겨둔 API 키를 함께 git 하지 않기 위해 `.gitignore`에 추가합니다.

##### 코드에서 dotenv 사용
1. dotenv 라이브러리를 사용하여 `.env` 파일에서 환경 변수를 로드합니다. 기존 코드에서 직접 API 키를 사용하지 않고 환경 변수를 통해 가져오도록 수정합니다.
    ```python
    import os
    from dotenv import load_dotenv

    load_dotenv()
    GENIUS_API_KEY = os.getenv("GENIUS_API_KEY")

    if not GENIUS_API_KEY:
        raise ValueError("Genius API 키가 설정되지 않았습니다. 환경 변수 'GENIUS_API_KEY'를 설정하세요.")
    ```

### 코드 기능 설명
#### 음악 검색 애플리케이션
이 애플리케이션은 Tkinter를 사용하여 GUI 환경에서 작동하는 음악 검색 애플리케이션입니다. 사용자는 가사, 노래 제목, 또는 아티스트 이름으로 음악을 검색할 수 있습니다.

#### 주요 기능
1. **가사로 노래 검색**: 사용자가 입력한 가사로 노래를 검색합니다.
2. **노래 제목으로 검색**: 사용자가 입력한 노래 제목으로 노래를 검색합니다.
3. **아티스트로 검색**: 사용자가 입력한 아티스트 이름으로 해당 아티스트의 노래 목록을 검색합니다.
4. **검색 결과 초기화**: 검색 결과를 초기화하는 버튼을 제공합니다.

#### 코드 구조
- **검색 함수**: `search_song_by_lyrics`, `search_song_by_title`, `search_artist_by_name`, `get_songs_by_artist_id` 함수는 Genius API를 사용하여 데이터를 검색합니다.
- **Tkinter GUI**: `GeniusApp` 클래스는 Tkinter를 사용하여 GUI를 생성하고, 각 검색 탭과 결과 표시 영역을 포함합니다.

```python
import os
import requests
import tkinter as tk
from tkinter import ttk, messagebox
from dotenv import load_dotenv

load_dotenv()
GENIUS_API_BASE_URL = "https://api.genius.com"
GENIUS_API_KEY = os.getenv("GENIUS_API_KEY")

if not GENIUS_API_KEY:
    raise ValueError("Genius API 키가 설정되지 않았습니다. 환경 변수 'GENIUS_API_KEY'를 설정하세요.")

def search_song_by_lyrics(query):
    headers = {
        "Authorization": f"Bearer {GENIUS_API_KEY}"
    }
    search_url = f"{GENIUS_API_BASE_URL}/search"
    params = {
        "q": query
    }
    try:
        response = requests.get(search_url, headers=headers, params=params)
        response.raise_for_status()
        response_data = response.json()
        hits = response_data["response"]["hits"]
        songs = []
        for hit in hits:
            song_info = hit["result"]
            songs.append({
                "title": song_info["title"],
                "artist": song_info["primary_artist"]["name"]
            })
        return songs
    except requests.exceptions.RequestException as e:
        messagebox.showerror("Error", f"API 요청 중 오류가 발생했습니다: {e}")
        return None
    except ValueError as e:
        messagebox.showerror("Error", f"응답을 처리하는 중 오류가 발생했습니다: {e}")
        return None

def search_song_by_title(title):
    headers = {
        "Authorization": f"Bearer {GENIUS_API_KEY}"
    }
    search_url = f"{GENIUS_API_BASE_URL}/search"
    params = {
        "q": title
    }
    try:
        response = requests.get(search_url, headers=headers, params=params)
        response.raise_for_status()
        response_data = response.json()
        hits = response_data["response"]["hits"]
        songs = []
        for hit in hits:
            song_info = hit["result"]
            if title.lower() in song_info["title"].lower():
                songs.append({
                    "title": song_info["title"],
                    "artist": song_info["primary_artist"]["name"]
                })
        return songs
    except requests.exceptions.RequestException as e:
        messagebox.showerror("Error", f"API 요청 중 오류가 발생했습니다: {e}")
        return None
    except ValueError as e:
        messagebox.showerror("Error", f"응답을 처리하는 중 오류가 발생했습니다: {e}")
        return None

def search_artist_by_name(artist_name):
    headers = {
        "Authorization": f"Bearer {GENIUS_API_KEY}"
    }
    search_url = f"{GENIUS_API_BASE_URL}/search"
    params = {
        "q": artist_name
    }
    try:
        response = requests.get(search_url, headers=headers, params=params)
        response.raise_for_status()
        response_data = response.json()
        hits = response_data["response"]["hits"]
        artists = []
        for hit in hits:
            artist_info = hit["result"]["primary_artist"]
            artists.append({
                "name": artist_info["name"],
                "id": artist_info["id"]
            })
        return artists
    except requests.exceptions.RequestException as e:
        messagebox.showerror("Error", f"API 요청 중 오류가 발생했습니다: {e}")
        return None
    except ValueError as e:
        messagebox.showerror("Error", f"응답을 처리하는 중 오류가 발생했습니다: {e}")
        return None

def get_songs_by_artist_id(artist_id):
    headers = {
        "Authorization": f"Bearer {GENIUS_API_KEY}"
    }
    search_url = f"{GENIUS_API_BASE_URL}/artists/{artist_id}/songs"
    params = {
        "per_page": 10,
        "page": 1
    }
    try:
        response = requests.get(search_url, headers=headers, params=params)
        response.raise_for_status()
        response_data = response.json()
        songs = response_data["response"]["songs"]
        song_list = []
        for song in songs:
            song_list.append({
                "title": song["title"],
                "artist": song["primary_artist"]["name"]
            })
        return song_list
    except requests.exceptions.RequestException as e:
        messagebox.showerror("Error", f"API 요청 중 오류가 발생했습니다: {e}")
        return None
    except ValueError as e:
        messagebox.showerror("Error", f"응답을 처리하는 중 오류가 발생했습니다: {e}")
        return None

class GeniusApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Music Search App")
        self.geometry("600x500")
        self.create_widgets()

    def create_widgets(self):
        self.tab_control = ttk.Notebook(self)

        self.song_lyrics_tab = ttk.Frame(self.tab_control)
        self.song_title_tab = ttk.Frame(self.tab_control)
        self.artist_tab = ttk.Frame(self.tab_control)

        self.tab_control.add(self.song_lyrics_tab, text="가사로 노래 검색")
        self.tab_control.add(self.song_title_tab, text="노래 제목으로 검색")
        self.tab_control.add(self.artist_tab, text="아티스트로 검색")
        self.tab_control.pack(expand=1, fill="both")

        # 가사 검색 탭
        self.song_lyrics_label = ttk.Label(self.song_lyrics_tab, text="가사를 입력하세요")
        self.song_lyrics_label.grid(row=0, column=0, columnspan=2, pady=10)

        self.song_lyrics_entry = ttk.Entry(self.song_lyrics_tab, width=50)
        self.song_lyrics_entry.grid(row=1, column=0, columnspan=2, pady=10)

        self.song_lyrics_button = ttk.Button(self.song_lyrics_tab, text="검색", command=self.search_songs_by_lyrics)
        self.song_lyrics_button.grid(row=2, column=0, pady=10)

        self.song_lyrics_clear_button = ttk.Button(self.song_lyrics_tab, text="초기화", command=self.clear_lyrics_results)
        self.song_lyrics_clear_button.grid(row=2, column=1, pady=10)

        self.song_lyrics_result = tk.Text(self.song_lyrics_tab, wrap="word", height=15)
        self.song_lyrics_result.grid(row=3, column=0, columnspan=2, pady=10, sticky="nsew")

        self.song_lyrics_tab.rowconfigure(3, weight=1)
        self.song_lyrics_tab.columnconfigure(0, weight=1)
        self.song_lyrics_tab.columnconfigure(1, weight=1)

        # 노래 제목 검색 탭
        self.song_title_label = ttk.Label(self.song_title_tab, text="노래 제목을 입력하세요")
        self.song_title_label.grid(row=0, column=0, columnspan=2, pady=10)

        self.song_title_entry = ttk.Entry(self.song_title_tab, width=50)
        self.song_title_entry.grid(row=1, column=0, columnspan=2, pady=10)

        self.song_title_button = ttk.Button(self.song_title_tab, text="검색", command=self.search_songs_by_title)
        self.song_title_button.grid(row=2, column=0, pady=10)

        self.song_title_clear_button = ttk.Button(self.song_title_tab, text="초기화", command=self.clear_title_results)
        self.song_title_clear_button.grid(row=2, column=1, pady=10)

        self.song_title_result = tk.Text(self.song_title_tab, wrap="word", height=15)
        self.song_title_result.grid(row=3, column=0, columnspan=2, pady=10, sticky="nsew")

        self.song_title_tab.rowconfigure(3, weight=1)
        self.song_title_tab.columnconfigure(0, weight=1)
        self.song_title_tab.columnconfigure(1, weight=1)

        # 아티스트 검색 탭
        self.artist_label = ttk.Label(self.artist_tab, text="아티스트 이름을 입력하세요")
        self.artist_label.grid(row=0, column=0, columnspan=2, pady=10)

        self.artist_entry = ttk.Entry(self.artist_tab, width=50)
        self.artist_entry.grid(row=1, column=0, columnspan=2, pady=10)

        self.artist_button = ttk.Button(self.artist_tab, text="검색", command=self.search_artists)
        self.artist_button.grid(row=2, column=0, pady=10)

        self.artist_clear_button = ttk.Button(self.artist_tab, text="초기화", command=self.clear_artist_results)
        self.artist_clear_button.grid(row=2, column=1, pady=10)

        self.artist_result = tk.Text(self.artist_tab, wrap="word", height=15)
        self.artist_result.grid(row=3, column=0, columnspan=2, pady=10, sticky="nsew")

        self.artist_tab.rowconfigure(3, weight=1)
        self.artist_tab.columnconfigure(0, weight=1)
        self.artist_tab.columnconfigure(1, weight=1)

    def search_songs_by_lyrics(self):
        query = self.song_lyrics_entry.get().strip()
        if not query:
            messagebox.showwarning("Warning", "유효한 가사를 입력하세요.")
            return

        songs = search_song_by_lyrics(query)
        self.song_lyrics_result.delete(1.0, tk.END)

        if songs:
            for song in songs:
                self.song_lyrics_result.insert(tk.END, f"제목: {song['title']}, 아티스트: {song['artist']}\n")
        else:
            self.song_lyrics_result.insert(tk.END, "가사에 해당하는 노래를 찾지 못했습니다.")

    def search_songs_by_title(self):
        title = self.song_title_entry.get().strip()
        if not title:
            messagebox.showwarning("Warning", "유효한 노래 제목을 입력하세요.")
            return

        songs = search_song_by_title(title)
        self.song_title_result.delete(1.0, tk.END)

        if songs:
            for song in songs:
                self.song_title_result.insert(tk.END, f"제목: {song['title']}, 아티스트: {song['artist']}\n")
        else:
            self.song_title_result.insert(tk.END, "해당 제목의 노래를 찾지 못했습니다.")

    def search_artists(self):
        artist_name = self.artist_entry.get().strip()
        if not artist_name:
            messagebox.showwarning("Warning", "유효한 아티스트 이름을 입력하세요.")
            return

        artists = search_artist_by_name(artist_name)
        self.artist_result.delete(1.0, tk.END)

        if artists:
            for artist in artists:
                self.artist_result.insert(tk.END, f"이름: {artist['name']}\n")
                artist_songs = get_songs_by_artist_id(artist["id"])
                if artist_songs:
                    self.artist_result.insert(tk.END, "노래 목록:\n")
                    for song in artist_songs:
                        self.artist_result.insert(tk.END, f"  - 제목: {song['title']}, 아티스트: {song['artist']}\n")
        else:
            self.artist_result.insert(tk.END, "아티스트를 찾지 못했습니다.")

    def clear_lyrics_results(self):
        self.song_lyrics_entry.delete(0, tk.END)
        self.song_lyrics_result.delete(1.0, tk.END)

    def clear_title_results(self):
        self.song_title_entry.delete(0, tk.END)
        self.song_title_result.delete(1.0, tk.END)

    def clear_artist_results(self):
        self.artist_entry.delete(0, tk.END)
        self.artist_result.delete(1.0, tk.END)

if __name__ == "__main__":
    app = GeniusApp()
    app.mainloop()
