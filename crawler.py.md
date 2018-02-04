# crawler.py

패스트캠퍼스 웹개발 과정 [스탑아웃 과제](https://github.com/Fastcampus-WPS-7th/Tips/blob/master/stopout.md) 1번 구현체

## 모듈정보

### 사용모듈
1. re
2. [requests](http://docs.python-requests.org/en/master/)
3. [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#)
```python
import re
import requests
from bs4 import BeautifulSoup
```

### import시 주의사항

`get_episode_list` 함수를 제외하고 나머지는 자동으로 import되지 않는다.

```python
__all__ = [
    'get_episode_list',
]
```

***

## 함수

### 1. get_url

지정된 url의 응답 텍스트를 반환한다.

#### Args
```python
get_url(url, method='get', url_param='')
```
1. `url`: 읽어올 페이지 url
2. `method`: http method. 기본 'get'. 'get'이나 'post' 둘중 하나
3. `param`: 지정한 url에 액세스 할때 전달할 파라미터.

#### Example
```python
>>> from crawler import get_url
>>> get_url('http://comic.naver.com/webtoon/list.nhn','post',url_param={'titleId':704595})
...
>>> get_url('http://comic.naver.com/webtoon/list.nhn',url_param={'titleId':704595})
...
```



### 2. get_file

지정된 url의 파일을 로컬에 저장한다.

#### Args
```python
get_url(url, save_path, save_name)
```
1. `url`: 읽어올 url
2. `save_path`: 저장할 경로
3. `save_name`: 저장할 파일명

#### Example
```python
>>> from crawler import get_file
>>> get_file('http://comic.naver.com/webtoon/list.nhn', '/usr/.../home/', 'filename')
...
>>> get_file('http://comic.naver.com/webtoon/list.nhn', '/usr/.../home/', 'filename')
...
```




### 3. get_episode_list

지정한 웹툰 아이디, 페이지를 찾아서 에피소드 리스트를 반환한다.  
`__all__`에 지정되어있다.

#### Args:
```python
get_episode_list(webtoon_id, page=1)
```
1. `webtoon_id`: 읽어올 웹툰의 아이디
1. `page`: 읽어올 페이지. 기본 1페이지.
    1. 지정된 페이지가 웹툰 사이트에 없는 경우 빈 리스트를 반환

#### Example
```python
>>> from crawler import *
>>> # 네이버 웹툰 심심한 마왕 첫페이지 리스트 반환
>>> for episode in get_episode_list(374974):
>>>     print(episode)
```
![페이지를 지정안했을 경우](crawler.py.img1.png "페이지를 지정안했을 경우 1페이지 목록 반환")

```python
>>> from crawler import *
>>> # 네이버 웹툰 심심한 마왕 100페이지 지정.(현재 최대 33페이지)
>>> for episode in get_episode_list(374974, 100):
>>>     print(episode)
```
![지정한 페이지가 없는 페이지인 경우](crawler.py.img2.png "100페이지가 없어서 빈리스트 반환")

***

## 클래스

### Webtoon

웹툰 정보에 대한 클래스  
웹툰 페이지 파싱도 담당한다.

#### 1. 생성자

1. `webtoon_id`: 읽어올 웹툰의 고유번호
2. `page`: 에피소드 목록을 읽어올 페이지

```python
>>> from crawler import Webtoon
>>> a = Webtoon(374974, 1)
>>> print(a)
웹툰 : 심심한 마왕 - 평화로운(?) 마계에서 평화롭게(?) 살아가는 심심한 마왕의 심심하지만은 않은 이야기 (작가:김상민)
```

### 2. 웹툰 정보 관련 메소드
1. `webtoon_id`
    - 아이디 반환
1. `webtoon_thumbnail`
    - 썸네일 주소 반환
1. `webtoon_title`
    - 제목 반환
1. `webtoon_author`
    - 작가명 반환
1. `webtoon_description`
    - 웹툰 설명 반환
1. `info_refresh`
    - 웹툰 기본정보 갱신.
    - 기본정보 리턴시 자동으로 호출
1. `webtoon_url`
    - 현재 페이지 url주소를 반환

### 3. 에피소드 리스트 파싱 관련 메소드

1. `current_page`
    - 현재 페이지 번호를 반환/지정. 
1. `prev_page`
    - 이전 페이지 번호 반환. 없는 경우 0
1. `next_page`
    - 다음 페이지 번호 반환. 없는경우 current_page와 동일
1. `page_refreshed`
    - 현재 에피소드 목록 갱신 여부. True / False로 반환.
1. `get_toons()`
    - 현재 페이지의 에피소드 리스트(EpisodeData 클래스의 리스트)를 반환한다.  
1. `page_refresh()`
    - 현재 지정된 페이지의 에피소드 리스트를 갱신한다.
    - get_toons()에서 page_refreshed 여부에 따라 자동으로 호출.  
    - 현재 인스턴스를 리턴
1. `current_page_url`
    - 현재 페이지 url주소를 반환


### 4. Example

```python
>>> from crawler import Webtoon
>>> a = Webtoon(374974, 1)
>>> print(a)
웹툰 : 심심한 마왕 - 평화로운(?) 마계에서 평화롭게(?) 살아가는 심심한 마왕의 심심하지만은 않은 이야기 (작가:김상민)
>>> a.get_toons()
[<crawler.EpisodeData object at 0x104331be0>, <crawler.EpisodeData object at 0x104331b00>, <crawler.EpisodeData object at 0x104331cc0>, <crawler.EpisodeData object at 0x104331d68>, <crawler.EpisodeData object at 0x104331e10>, <crawler.EpisodeData object at 0x104331eb8>, <crawler.EpisodeData object at 0x104331f60>, <crawler.EpisodeData object at 0x10433a048>, <crawler.EpisodeData object at 0x10433a0f0>, <crawler.EpisodeData object at 0x10433a198>]
>>> a.current_page = 2
>>> a.page_refreshed
False
>>> a.page_refresh().page_refreshed
True
>>> a.get_toons()
[<crawler.EpisodeData object at 0x10451ce80>, <crawler.EpisodeData object at 0x10451cef0>, <crawler.EpisodeData object at 0x10451cf98>, <crawler.EpisodeData object at 0x104523080>, <crawler.EpisodeData object at 0x104523128>, <crawler.EpisodeData object at 0x1045231d0>, <crawler.EpisodeData object at 0x104523278>, <crawler.EpisodeData object at 0x104523320>, <crawler.EpisodeData object at 0x1045233c8>, <crawler.EpisodeData object at 0x104523470>]
>>> a.next_page
3
>>> a.prev_page
1
>>> for toon in a.get_toons():
...     print(toon)
...
317화 제목:5시즌 52화. 별점:9.97. 등록일:2017.11.18
316화 제목:5시즌 51화. 별점:9.96. 등록일:2017.11.11
315화 제목:5시즌 50화. 별점:9.97. 등록일:2017.11.04
314화 제목:5시즌 49화. 별점:9.97. 등록일:2017.10.28
313화 제목:5시즌 48화. 별점:9.98. 등록일:2017.10.21
312화 제목:5시즌 47화. 별점:9.98. 등록일:2017.10.14
311화 제목:5시즌 46화. 별점:9.96. 등록일:2017.10.07
310화 제목:5시즌 45화. 별점:9.98. 등록일:2017.09.30
309화 제목:5시즌 44화. 별점:9.91. 등록일:2017.09.23
308화 제목:5시즌 43화. 별점:9.67. 등록일:2017.09.16
```

### EpisodeData

웹툰 에피소드 정보에 대한 클래스  
에피소드 정보만 담는 클래스

#### 1. 생성자

1. `webtoon_id`: 웹툰의 고유번호
1. `episode_id`: 에피소드 번호
1. `url_thumbnail`: 썸네일 주소
1. `rating`: 평점
1. `created_date`: 해당 에피소드 등록일자

```python
>>> from crawler import EpisodeData
>>> a = EpisodeData(374974, 317, 'http://...', '5시즌 52화', '9.97', '2017.11.18')
>>> print(a)
317화 제목:5시즌 52화. 별점:9.97. 등록일:2017.11.18
```

#### 2. 추가 메소드

1. `episode_url`
    - 해당 에피소드의 url을 반환한다.

```python
>>> from crawler import EpisodeData
>>> a = EpisodeData(374974, 317, 'http://...', '5시즌 52화', '9.97', '2017.11.18')
>>> print(a.episode_url)
'http://comic.naver.com/webtoon/detail.nhn?titleId=374974&no=317'
```
