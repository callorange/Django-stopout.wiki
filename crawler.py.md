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

`get_episode_list` 함수를 제외하고 나머지는 자동으로 import되지 않습니다.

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
1. url: 읽어올 페이지 url
2. method: http method. 기본 'get'. 'get'이나 'post' 둘중 하나
3. param: 지정한 url에 액세스 할때 전달할 파라미터.

#### Example
```python
>>> from crawler import get_url
>>> get_url('http://comic.naver.com/webtoon/list.nhn','post',url_param={'titleId':704595})
...
>>> get_url('http://comic.naver.com/webtoon/list.nhn',url_param={'titleId':704595})
...
```

### 2. get_episode_list

지정한 웹툰 아이디, 페이지를 찾아서 에피소드 리스트를 반환한다.  
__all__에 지정되어있다.

#### Args:
```python
get_episode_list(webtoon_id, page=1)
```
1. webtoon_id: 읽어올 웹툰의 아이디
1. page: 읽어올 페이지. 기본 1페이지.
    1. 지정된 페이지가 없는 경우 빈 리스트를 반환

#### Example
```python
>>> from crawler import *
>>> # 네이버 웹툰 심심한 마왕 첫페이지 리스트 반환
>>> for episode in get_episode_list(374974):
>>>     print(episode)
```
![](crawler.py.img1.png "")

```python
>>> from crawler import *
>>> # 네이버 웹툰 심심한 마왕 100페이지 지정.(현재 최대 33페이지)
>>> for episode in get_episode_list(374974, 100):
>>>     print(episode)
```